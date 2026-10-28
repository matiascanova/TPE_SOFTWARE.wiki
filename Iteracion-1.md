# ADR-0001: Estilo C-lite: capas/hexagonal con tres desplegables

- **Estado:** Aceptado
- **Drivers de entrada:** [Análisis inicial y drivers](Analisis-Inicial-y-Drivers.md) (CU-01 a CU-04; QA-1, QA-2, QA-5, QA-6, QA-7, QA-8; R-2, R-6; CRN-1, CRN-3)

---

## 1. Contexto

Hay que fijar la estructura global de Trotamundos (CRN-1), porque condiciona broker, almacenamiento, despliegue y seguridad. El panel (2 M de usuarios activos semanales, picos ×10) se resuelve con caché y un read model (ADR-0004), así que la dificultad está en la ingesta: el correo de 15 M de cuentas (QA-7) y los eventos de proveedores heterogéneos llegan con picos impredecibles, deben alcanzar el panel en menos de 5 minutos con 99 % de recuperación tras una interrupción (QA-1, QA-5), sin que un proveedor defectuoso afecte a los demás (QA-8) y con un adaptador por proveedor (R-2). A la vez, el panel debe responder rápido también en picos (QA-2, QA-6) y la analítica debe quedar aislada del sistema operativo (CRN-3). Todo debe construirse en un plazo acotado y con código consistente con la arquitectura documentada, lo que hace de la viabilidad (R-6) un criterio de primer orden.

**Pregunta:** ¿Qué estilo arquitectónico general adopta Trotamundos?

---

## 2. Decisión

**Se elige C-lite: arquitectura en capas/hexagonal con tres desplegables (Panel API, ingesta y analítica), con la ingesta y el Panel API comunicados por un broker con log persistente y un outbox (ADR-0003, ADR-0002).**

- Cada desplegable se organiza en capas (presentación, aplicación, dominio e infraestructura): el dominio depende de puertos y la tecnología vive en infraestructura, con un adaptador por proveedor y por medio de transporte que traduce al modelo canónico (R-2).
- La ingesta es un solo artefacto con tres roles (receptor, workers y relay) que corren como procesos separados y escalan por separado, más un planificador de sondeo para el correo (Iteración 3).
- La analítica queda fuera del flujo de ingesta y del panel: no accede a la base operacional ni al log y trabaja sobre un almacén analítico propio, alimentado con una copia periódica (CRN-3).

**Incorpora:** de capas/N-tier, la organización interna en capas. De los microservicios, el buffer de entrada con replay por log persistente, el outbox transaccional, CQRS solo en el panel, circuit breaker, reintentos con backoff, cola de mensajes inválidos y el escalado independiente de la ingesta. **Difiere:** separar notificaciones y procesador de itinerarios en servicios propios, y la ingesta de correo de la de proveedores. Queda como evolución prevista sin reescritura, porque los límites internos ya son módulos con puertos.

### Alternativas descartadas

| Alternativa | Motivo |
|---|---|
| Capas / N-tier (capas lógicas estrictas desplegadas como tiers: web/API, workers y datos) | Es la más cercana, pero incumple QA-1, QA-5, QA-2 y QA-6/7. Sin log persistente ni outbox por defecto el replay es limitado y el 99 % de QA-5 difícil de garantizar. Panel, ingesta y analítica comparten modelo y base de escritura: las lecturas hacen joins sobre ese modelo y la presión de la ingesta llega a la base. Con un broker, un outbox y un read model pasa a ser C-lite, con un costo adicional pequeño. |
| Monolito modular (una aplicación con N réplicas, base con réplicas de lectura, Redis y cola simple) | Es la más simple y rápida de construir, pero incumple QA-1, QA-5 y QA-6: la ingesta compite con el panel por recursos, un despliegue defectuoso tira todo, no hay log para replay y se escala todo junto. |
| Microservicios, completos o híbrida de 5-6 servicios | Incumplen R-6: varios desplegables con contratos propios, consistencia eventual en todas partes, trazabilidad distribuida y, en la versión completa, service mesh, saga y multi-región. Un subconjunto implementado agrava la brecha entre arquitectura documentada y código, y su ventaja en QA-6 no se puede demostrar con un prototipo acotado. Los servicios que la híbrida separa de más (notificaciones, procesador de itinerarios, ingesta de correo y de proveedores) escalan con patrones de carga parecidos y los adaptadores ya aíslan colas, pools y circuit breaker dentro del worker (QA-8), así que separarlos suma costo de integración sin mejorar un QA. |
| Serverless (funciones disparadas por colas y webhooks, API Gateway y NoSQL gestionado) | Incumple R-6 y amenaza QA-2: acopla a un proveedor cloud, exige cuenta cloud para todo el grupo, arrastra riesgo de costos y los arranques en frío afectan la latencia (mitigable con concurrencia provisionada, a mayor costo). Es difícil de ejecutar y demostrar localmente. |

---

## 3. Consecuencias

**Positivas**

- Cobertura defendible de QA-1, QA-5, QA-6 y QA-7: buffer de entrada y de picos con replay, e ingesta escalable por separado.
- El código refleja la documentación casi uno a uno: tres desplegables, capas visibles y adaptadores por proveedor (R-2, R-6).
- Es implementable por un grupo con plazo acotado: tres desplegables y cuatro piezas de apoyo (base, broker, Redis y almacén analítico), ejecutables con docker-compose y proveedores simulados (R-6).
- La evolución a más servicios no es una reescritura (R-6, CRN-1).

**Negativas y riesgos aceptados**

| ID | Riesgo | Efecto | Mitigación |
|---|---|---|---|
| ES-1 | Radio de impacto mayor en la ingesta: un adaptador defectuoso puede afectar a los workers. | Puede interrumpir la integración con el resto de los proveedores (QA-8). | Aislamiento por adaptador dentro del worker: colas, pools y circuit breaker por proveedor (ADR-0002). |
| ES-2 | Fugas entre capas: el dominio termina dependiendo de infraestructura. | Se pierde la consistencia entre código y arquitectura documentada (R-6). | Reglas de dependencia verificadas en CI. |
| ES-3 | Base relacional compartida entre Panel API, workers y la copia hacia la analítica. | Cuello de botella de escritura a 15 M de cuentas (QA-7). | Read model separado para las lecturas (ADR-0004). Copia analítica desde una réplica o en ventanas controladas. Motor y particionado: decisión de almacenamiento posterior. |


# ADR-0002: Workers asíncronos de ingesta con outbox transaccional

- **Estado:** Aceptado
- **Drivers de entrada:** [Análisis inicial y drivers](Analisis-Inicial-y-Drivers.md) (CU-02, CU-03; QA-1, QA-5, QA-6, QA-7, QA-8, QA-12; R-2, R-6)

---

## 1. Contexto

Una notificación casi nunca trae la reserva completa: hay que consultar al proveedor o leer el correo, traducir al modelo canónico, guardar y avisar al Panel API (ADR-0004). Hacerlo dentro de la respuesta al proveedor incumple QA-1 (el cambio llega al panel en menos de 5 minutos, sin perderse) y obliga a escalar junto con las lecturas del panel, contra QA-6 y QA-7 (15 M de cuentas). Cada proveedor tiene su API (R-2), uno defectuoso no debe afectar a los demás (QA-8) y sumar trenes no debe tocar el núcleo (QA-12). Además, guardar en la base y publicar en el broker no comparten transacción: si una operación falla sin la otra, el panel no se entera de una reserva existente o muestra una que no existe (QA-1, QA-5). Todo debe poder implementarse en el plazo acotado (R-6). El ADR-0001 incorpora workers y outbox en C-lite y remite a este documento.

**Pregunta:** ¿Cómo se procesa cada notificación y cómo se garantiza que el panel se entere del cambio sin pérdidas ni invenciones?

---

## 2. Decisión

**Se eligen workers asíncronos que toman el trabajo del stream y viven en el artefacto de ingesta, guardan cada cambio y su evento en una sola transacción de la base ([outbox transaccional](https://microservices.io/patterns/data/transactional-outbox.html)), mientras un relay por polling publica los eventos pendientes en el stream de eventos (ADR-0003).**

- Cada proveedor y cada medio de transporte entra como un adaptador por puerto, con colas, pool de conexiones y circuit breaker propios.
- El guardado es idempotente por identificador de notificación o versión del proveedor, y el relay entrega al menos una vez.
- Al restablecerse la API de un proveedor, el adaptador reconcilia consultando lo pendiente o el estado actual.

**Incorpora:** aislamiento por proveedor dentro del worker, sin separar desplegables (ADR-0001). **Difiere:** captura de cambios y un servicio por proveedor, como evolución prevista.

### Alternativas descartadas

| Alternativa | Motivo |
|---|---|
| Procesar en el receptor, sin workers | Incumple QA-1, QA-6 y QA-8: el proveedor espera, ante una ráfaga el receptor se satura y un proveedor lento bloquea a los demás. |
| Workers con doble escritura, sin outbox | Incumple QA-1 y QA-5: si guarda y falla la publicación, el panel no se entera. Si publica y falla el guardado, muestra una reserva inexistente y el evento no se puede retirar. |
| Workers con outbox y captura de cambios (CDC) | Incumple R-6 hoy: suma un componente y depende del motor de base, aún no decidido. Queda como evolución: el relay publica por un puerto, así que pasar a CDC no toca a los workers. |
| Workers con transacción distribuida (2PC / XA) | Incumple QA-5: los brokers candidatos no participan en transacciones distribuidas y se acoplaría la disponibilidad de la base con la del broker. |

---

## 3. Consecuencias

**Positivas**

- La ingesta absorbe ráfagas y límites de los proveedores sin bloquear el receptor (QA-1, QA-6, QA-7).
- Ningún cambio se guarda sin su aviso ni se avisa sin guardarse: el panel recibe cada evento al menos una vez (QA-1, QA-5).
- Si el broker se cae, lo guardado no se pierde y el relay se pone al día al volver (QA-5, ADR-0003).
- La falla de un proveedor se degrada de forma local, y sumar un transporte o separar un proveedor en un servicio propio no toca el núcleo (QA-8, R-2, QA-12).
- Se implementa con una tabla y un proceso, sin depender de un motor de base ni de un broker concretos (R-6).

**Negativas y riesgos aceptados**

| ID | Riesgo | Efecto | Mitigación |
|---|---|---|---|
| W-1 | Un adaptador defectuoso sigue afectando a los workers. | Puede interrumpir la integración con otros proveedores (QA-8). | Colas, pools y circuit breaker por proveedor. |
| W-2 | Workers y Panel API comparten la base. | Cuello de botella de escritura (QA-6) y acoplamiento por esquema. | Cada módulo es dueño de sus tablas, read model separado (ADR-0004) y prueba de carga. |
| W-3 | El relay agrega latencia y puede detenerse. | Suma hasta un intervalo de demora a los 5 minutos de QA-1. Si se detiene, el panel deja de actualizarse sin que falle otro componente. | Intervalo corto y presupuesto por etapa (ADR-0003, BR-1), alerta por antigüedad de la fila pendiente más vieja, reinicio automático y outbox particionado por tiempo para descartar filas viejas. |

---

# ADR-0003: Broker con log persistente como conector de la ingesta

- **Estado:** Aceptado
- **Drivers de entrada:** [Análisis inicial y drivers](Analisis-Inicial-y-Drivers.md) (CU-01, CU-02, CU-03; QA-1, QA-4, QA-5, QA-6, QA-7; R-2, R-6)

---

## 1. Contexto

La ingesta recibe notificaciones push de proveedores de viaje y de correo, y además sondea el correo de forma programada. Un receptor las encola, los workers las procesan (ADR-0002) y un relay publica los eventos que consume el Panel API (ADR-0004), así que el broker cumple dos funciones: buffer de entrada (stream de trabajo) y conector hacia el panel (stream de eventos). Una disrupción masiva o una sincronización masiva de casillas generan picos que el proveedor espera ver respondidos rápido y que procesar no permite (QA-1, QA-6, QA-7). Tras la interrupción de un proveedor o del Panel API, el sistema debe ponerse al día sin perder lo recibido (QA-5), y la caída del broker no debe dejar al panel sin servicio (QA-4). Todo debe poder implementarse en el plazo acotado (R-6). El ADR-0001 incorpora el broker en C-lite y remite a este documento.

**Pregunta:** ¿Qué conector usa la ingesta: un log persistente u otra forma de comunicación?

---

## 2. Decisión

**Se elige un broker con log persistente como conector de la ingesta, con dos streams: uno de trabajo (receptor y planificador de sondeo → workers) y otro de eventos (relay → Panel API). Cada consumidor lleva su propio offset (su posición de lectura en el log).**

- La entrega es al menos una vez, con consumidores idempotentes y orden por clave: el viaje en el stream de eventos y la cuenta o reserva a la que refiere la notificación en el de trabajo (a definir en el contrato), sin orden global.
- Cada stream retiene sus mensajes al menos lo que dura la interrupción más larga que se quiera absorber (valor a definir) y deriva los mensajes inválidos y el trabajo con reintentos agotados a un stream separado, sin frenar el consumo. El log no es la fuente de verdad: lo es la base relacional.
- El dominio usa el broker detrás de un puerto de mensajería, y los desplegables se comunican entre sí solo por eventos.

### Alternativas descartadas

| Alternativa | Motivo |
|---|---|
| Base de datos como bus | Incumple QA-6 y QA-5: el polling de workers y panel compite con las escrituras de la ingesta en la base primaria, que pasa a ser el único camino de notificaciones y eventos. Las tablas crecen sin límite o se purgan, y se pierde el replay. |
| Cola durable simple (RabbitMQ clásico o similar) | Es la más cercana: cubre buffer, reintentos y aislamiento de inválidos. Pierde en QA-5 porque el mensaje se elimina al confirmarse: no hay replay para reprocesar un lote mal interpretado ni para reconstruir un read model corrupto, y un consumidor futuro no puede leer el historial. Hoy hay un solo consumidor por stream, así que la ventaja depende del replay (BR-4). Si no resulta necesario, es una alternativa válida y el puerto permite cambiar sin tocar el núcleo. |
| Plataforma de streaming completa (Kafka o servicio gestionado) | Incumple R-6: exige operar un cluster con particionado y ajuste de consumidores, y su ventaja (escala y disponibilidad del propio broker) no se puede demostrar con un prototipo acotado. Queda como evolución: el modelo de consumo (grupos y offsets) es el mismo y el puerto aísla el cambio en infraestructura. |

---

## 3. Consecuencias

**Positivas**

- Buffer de entrada, buffer hacia el panel, replay dentro de la retención y aislamiento de mensajes inválidos dan una cobertura defendible de QA-1 y QA-5.
- El receptor responde rápido a los proveedores y el procesamiento sigue su ritmo, respetando sus límites de uso con reintentos y backoff (QA-6, QA-7).
- Si el Panel API se cae, los eventos esperan en el log. Si el broker se cae, el panel sigue respondiendo desde el read model con la última versión conocida (QA-4).
- Los consumidores se pueden reiniciar, escalar o reconstruir sin coordinarse con los productores (QA-6).
- El código refleja la documentación: un puerto de publicación y uno de consumo por desplegable (R-6).

**Negativas y riesgos aceptados**

| ID | Riesgo | Efecto | Mitigación |
|---|---|---|---|
| BR-1 | Consistencia eventual y dos saltos entre la notificación y el panel. | Consume parte de los 5 minutos de QA-1 y, en el correo, de los 15 minutos de QA-7. | Medir el retraso de consumo de cada stream con alertas y repartir el presupuesto por etapa (receptor, trabajo, outbox, eventos, read model). |
| BR-2 | El log no recupera lo que el proveedor nunca entregó. | QA-5 no se cumple solo con el log. | Los adaptadores reconcilian con el proveedor (ADR-0002). El log garantiza que lo recibido no se pierde ni se procesa a medias. |
| BR-3 | El broker está en el camino de entrada y su caída detiene la ingesta. | El receptor no puede encolar notificaciones nuevas hasta que vuelva. El panel sigue sirviendo desde el read model (QA-4). | Broker gestionado o clusterizado y multi-AZ en producción. El receptor responde con error para que el proveedor reintente, y al volver se reconcilia (BR-2). |
| BR-4 | La ventaja del log sobre una cola depende de usar el replay. | Si no se usa, se paga un log sin necesitarlo. | El puerto de mensajería permite pasar a una cola durable sin tocar el núcleo. |

---

# ADR-0004: Read model del panel en una instancia PostgreSQL propia (CQRS)

- **Estado:** Aceptado
- **Drivers de entrada:** [Análisis inicial y drivers](Analisis-Inicial-y-Drivers.md) (CU-01, CU-04, CU-06; QA-1, QA-2, QA-3, QA-4, QA-6, QA-11; R-6; CRN-2)

---

## 1. Contexto

El panel concentra la mayor parte del tráfico: 2 M de usuarios activos semanales, con picos ×10, 800 ms de respuesta (QA-2) y 1,4 s hasta el primer contenido (QA-3). Esas lecturas deben escalar (QA-6) sin competir con las escrituras de la ingesta, y los cambios deben llegar al panel dentro de 5 minutos (QA-1). Los itinerarios compartidos deben respetar la lista de personas autorizadas (QA-11, CU-06) y el panel debe seguir sirviendo si fallan la base o el broker (QA-4). Todo eso pide un almacén de lectura separado, pero el equipo domina Java, PostgreSQL, C++ y Python (CRN-2) y el plazo es acotado (R-6): una tecnología fuera de esa lista solo se justifica si ninguna conocida cubre QA-2 y QA-6, y 800 ms no exige memoria. El ADR-0001 usa el read model como argumento frente a capas / N-tier, y los ADR-0002 y ADR-0003 asumen que el Panel API consume el stream de eventos para mantenerlo.

**Pregunta:** ¿Desde dónde lee el panel y cómo se mantiene esa copia al día con los eventos de la ingesta y con los cambios manuales (CU-04)?

---

## 2. Decisión

**Se elige una instancia PostgreSQL propia, separada de la base operacional (con almacenamiento y réplicas de lectura propios), como read model del panel, con un documento por viaje (columna JSON) y un índice por usuario. El Panel API la mantiene a partir de los eventos de la ingesta y de sus propios cambios manuales, y el panel lee de ella (CQRS solo en el panel). El dominio accede por un puerto (ADR-0001).**

- La base operacional es la fuente de verdad: toda entrada del read model se reconstruye desde ella, y el panel la reconstruye en la próxima lectura si falta.
- El Panel API actualiza el read model con cada evento, releyendo el estado actual de la base, y con sus cambios manuales. Reemplaza un documento solo si su versión nueva es mayor o igual a la guardada, en una sola operación atómica, de modo que duplicados y eventos fuera de orden no tienen efecto.
- En cada acceso a un itinerario compartido, el Panel API verifica que la persona esté en la lista del documento. Ante un cambio de permisos borra las entradas afectadas en lugar de actualizarlas.

**Incorpora:** del almacén clave-valor, el acceso por clave a un documento por viaje, sin joins en la lectura. **Difiere:** una caché en memoria delante del read model, solo si la prueba de carga no cumple QA-2, QA-3 o QA-6. Queda como evolución prevista sin reescritura, porque el puerto aísla el almacén.

### Alternativas descartadas

| Alternativa | Motivo |
|---|---|
| Sin read model (el panel lee de la base operacional) | Incumple QA-6 y QA-2: las lecturas hacen joins sobre el modelo de escritura y compiten con la ingesta en un único primario. No sostiene los picos ×10. |
| Tablas de lectura en la misma base operacional | Incumple QA-6 y QA-4: comparte instancia y primario con la ingesta, y si la base cae el panel cae con ella. Es la que menos suma, pero no aísla las lecturas. |
| Almacén clave-valor en memoria (Redis) | Incumple CRN-2 y R-6: es una tecnología fuera de lo que domina el equipo y exige dimensionar memoria y definir la expulsión de entradas. Una entrada expulsada obliga a reconstruirla desde la base, lo que reabre la dependencia de ella para servir (QA-4). Queda como evolución: caché delante del read model. |
| Base documental propia (MongoDB) | Cubre QA-4 igual que la instancia propia de PostgreSQL, pero incumple CRN-2 y R-6: es una tecnología nueva y un motor persistente más que operar. |

---

## 3. Consecuencias

**Positivas**

- Las lecturas del panel quedan aisladas de las escrituras de la ingesta, con instancia, réplicas y latencia propias (QA-2, QA-3, QA-6).
- No suma tecnologías nuevas para el equipo (CRN-2, R-6).
- Si el broker o la base operacional fallan, el panel sigue sirviendo la última versión conocida: el read model es durable y no depende de memoria ni de expulsión (QA-4).
- El stream de eventos tiene un uso concreto, y la reconstrucción desde la base cubre lo que quede fuera de la retención del log (QA-1, ADR-0003).
- El acceso por puerto permite cambiar de almacén o sumar una caché sin tocar el núcleo (R-6, ADR-0001).

**Negativas y riesgos aceptados**

| ID | Riesgo | Efecto | Mitigación |
|---|---|---|---|
| RM-1 | Read model con retraso y una lectura extra de la base por cada evento. | El cambio aparece después del evento y de esa lectura, y consume parte de los 5 minutos de QA-1. Suma presión de lectura sobre la base compartida. | Medir el retraso de consumo con alertas, agrupar eventos por viaje, leer por clave indexada y repartir el presupuesto por etapa (ADR-0003, BR-1). Réplica de lectura de la base operacional si hace falta. |
| RM-2 | Un read model en disco puede no sostener los picos ×10. | Latencia por encima de QA-2 y QA-3, y lecturas que no escalan (QA-6). | Documento por viaje con acceso por clave, réplicas de lectura propias y prueba de carga con picos ×10. Si no alcanza, caché en memoria delante. |
| RM-3 | Dos escritores del read model (eventos y cambios manuales). | Una versión vieja puede pisar a una nueva y mostrar un dato desactualizado (QA-1). | Relegada a futuros ADRs. |
| RM-4 | Permisos desactualizados en el read model. | Una persona a la que se quitó el acceso a un itinerario compartido podría verlo si falla la actualización (QA-11). | Borrar la entrada ante un cambio de permisos, con reintentos. Verificar la lista de personas en cada acceso y registrar los rechazos en la auditoría. |