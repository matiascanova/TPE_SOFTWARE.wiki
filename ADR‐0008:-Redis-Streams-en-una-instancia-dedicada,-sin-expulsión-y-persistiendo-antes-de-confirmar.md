# ADR-0008: Redis Streams en una instancia dedicada, sin expulsión y persistiendo antes de confirmar

- **Estado:** Propuesto
- **Drivers de entrada:** Analisis-Inicial-y-Drivers.md e Iteracion-1.md. CU-01, CU-02, CU-03. Otros: QA-1, QA-5, QA-6, R-6, CRN-2, CRN-6.
- **ADR relacionados:** ADR-0003 (broker), ADR-0004 (read model), ADR-0007 (contrato de mensajes), ADR-0008 (tabiques y apartados).

---

## 1. Contexto

El ADR-0003 eligió un broker con log persistente, pero dejó abierta la tecnología (Redis Streams o RabbitMQ Streams) y pidió revisar si el replay justifica un log frente a una cola (BR-4). El ADR-0008 necesita un contador de entregas para agotar un mensaje aunque el worker se caiga, y un único consumidor activo por partición. El receptor responde al proveedor cuando el broker confirma (ADR-0007): si el broker confirma algo que no persistió, una caída lo pierde (QA-5), y persistir antes de confirmar suma demora (QA-1). Guardar en memoria limita lo que se retiene con 15 M de cuentas (QA-6), y guardar en disco no. El grupo no tiene experiencia con ninguna de las dos tecnologías (CRN-2), el plazo es acotado (R-6) y el broker está en el camino de entrada de la ingesta (CRN-6).

**Pregunta:** ¿Qué tecnología implementa el broker con log persistente?

---

## 2. Decisión

**Se elige T1: Redis Streams en una instancia dedicada, que no expulsa datos y que persiste cada mensaje antes de confirmarlo.**

- La instancia usa `noeviction`: si se llena, la escritura falla y el proveedor reintenta, sin pérdida silenciosa.
- Cada mensaje se escribe en disco antes de confirmarse (`appendfsync always`), y en producción se espera además la confirmación de una réplica (`WAIT`).
- Un arriendo con vencimiento asegura un consumidor por partición, y si el worker cae otro reclama sus pendientes con `XAUTOCLAIM` (Redis 6.2 o posterior).

### Alternativas descartadas

| Alternativa | Motivo |
|---|---|
| T3. RabbitMQ Streams | Retiene en disco, pero no cuenta entregas, así que el contador del ADR-0008 habría que llevarlo con código propio (R-6). Queda como evolución si la memoria no alcanza (QA-6): el broker está detrás del puerto (ADR-0003) y cambiarlo no afecta al resto. |
| T4. Cola durable (RabbitMQ *quorum*) | Elimina el replay que el diseño usa para reprocesar apartados y retener el trabajo de un proveedor pausado (ADR-0008) y para releer eventos (ADR-0004). Así se cierra BR-4: el log se mantiene. |

---

## 3. Consecuencias

**Positivas**

- El contador de entregas y la reclamación de pendientes son nativos y sostienen el ADR-0008.
- Lo que se confirma al proveedor está persistido, y un broker lleno rechaza en lugar de perder en silencio (QA-5, CRN-6).
- Suma una sola tecnología nueva, detrás del puerto de mensajería (R-6, ADR-0003).

**Negativas y riesgos aceptados (máximo 5)**

| ID | Riesgo | Efecto | Mitigación |
|---|---|---|---|
| BK-1 | Los mensajes viven en memoria y Redis recorta aunque haya mensajes pendientes | El correo a escala puede no entrar en una instancia (QA-6), y una interrupción más larga que la retención pierde mensajes (QA-5) | Retención por stream, alertas de memoria y evolución a RabbitMQ Streams |
| BK-2 | Persistir antes de confirmar reduce el rendimiento, y la réplica de Redis es asíncrona | Más demora en el receptor (QA-1), y un failover puede perder unos pocos mensajes (QA-5) | Medir en la prueba de carga y esperar la réplica |
| BK-3 | Los arriendos por partición son código propio | Dos consumidores en una partición rompen el orden (ADR-0002) | La idempotencia del ADR-0007 protege el resultado; pruebas de caída de workers |
| BK-4 | El grupo no tiene experiencia con Redis | Más esfuerzo de aprendizaje y riesgo de configurar mal la persistencia (R-6, QA-5) | Prueba temprana del broker en el prototipo, con caídas y reentregas, y chequeo de la configuración al arrancar |