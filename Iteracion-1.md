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