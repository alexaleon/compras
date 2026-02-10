# Modelo de Eventos y Auditoria (Baseline v1.0)

**Base:** Arquitectura Tecnica Nivel 7, Modelo de Datos Fisico y RN/RF vigentes.

**Principio rector:** Auditoria inmutable (append-only), eventos desacoplados y reglas antifraude minimas alineadas a RN/RF.

---

## 1. Catalogo oficial de eventos

| Evento | Emisor | Consumidor(es) | Cuando ocurre | Datos minimos (payload) | Severidad | BLOQUEA |
| --- | --- | --- | --- | --- | --- | --- |
| ExpedienteCreado | ExpedienteModule | SeguridadAuditoriaModule, ProcurementModule | Alta de expediente | expediente_id, modalidad, ejercicio_fiscal | Media | No |
| DocumentoCargado | ExpedienteModule | SeguridadAuditoriaModule, ExpedienteModule | Documento adjunto a expediente | expediente_id, documento_id, tipo_documento, etapa | Media | No |
| DocumentoValidado | ExpedienteModule | SeguridadAuditoriaModule | Validacion documental por etapa | expediente_id, tipo_documento, resultado | Media | No |
| CDPReservado | PresupuestoModule | ProcurementModule, SeguridadAuditoriaModule | Reserva presupuestal exitosa | expediente_id, cdp_id, partida_id, monto | Alta | Si |
| PresupuestoComprometido | PresupuestoModule | SeguridadAuditoriaModule | Compromiso definitivo al firmar contrato | expediente_id, cdp_id, monto_real | Alta | Si |
| ModalidadDeterminada | ProcurementModule | SeguridadAuditoriaModule | Determinacion de procedimiento | expediente_id, modalidad, monto_total | Media | No |
| FalloEmitido | ProcurementModule | ExpedienteModule, SeguridadAuditoriaModule | Fallo formal del procedimiento | expediente_id, procedimiento_id, proveedor_id | Alta | Si |
| ContratoFirmado | ProcurementModule | InventarioModule, PresupuestoModule, ExpedienteModule, SeguridadAuditoriaModule | Contrato firmado | expediente_id, contrato_id, proveedor_id, monto_total | Alta | Si |
| EntradaRegistrada | InventarioModule | ExpedienteModule, SeguridadAuditoriaModule | Entrada de bienes registrada | expediente_id, contrato_id, entrada_id | Media | No |
| ResguardoCreado | InventarioModule | SeguridadAuditoriaModule | Asignacion patrimonial | expediente_id, bien_id, responsable_id | Media | No |
| CFDIValidado | PagosModule | PresupuestoModule, SeguridadAuditoriaModule | CFDI validado correctamente | expediente_id, solicitud_pago_id, cfdi_uuid | Alta | Si |
| PagoSolicitado | PagosModule | ExpedienteModule, SeguridadAuditoriaModule | Solicitud de pago creada | expediente_id, solicitud_pago_id, monto | Alta | Si |
| PagoBloqueado | PagosModule | SeguridadAuditoriaModule | Pago bloqueado por incumplimiento | expediente_id, motivo | Alta | Si |
| PagoEjecutado | PagosModule | SeguridadAuditoriaModule | Pago ejecutado | expediente_id, solicitud_pago_id, monto | Alta | No |

---

## 2. Event Envelope estandar

**Formato unico para todos los eventos**

- `event_id` (uuid)
- `event_type` (string)
- `entity` (string: expediente, contrato, documento, etc.)
- `entity_id` (uuid)
- `expediente_id` (uuid, nullable)
- `actor_id` (uuid)
- `timestamp` (datetime)
- `correlation_id` (uuid)
- `causation_id` (uuid)
- `payload` (json)

**Reglas**
- `correlation_id` se fija al iniciar el expediente y se propaga.
- `causation_id` apunta al evento que lo origino.
- `payload` contiene solo datos minimos necesarios para auditoria y orquestacion.

---

## 3. Modelo de AuditLog (Bitacora)

**Acciones que generan audit log (minimo):**
- Creacion y actualizacion de expediente.
- Alta de documentos.
- Validaciones bloqueantes (rechazos y excepciones).
- Cambios de estatus en procedimiento, contrato, inventario y pagos.
- Actualizacion de parametros normativos.

**Campos obligatorios (tabla `audit_log`):**
- `entidad`, `entidad_id`
- `accion`
- `actor_id`
- `before` (jsonb)
- `after` (jsonb)
- `fecha`
- `audit_hash`

**Calculo de `audit_hash`:**
- Hash sobre la concatenacion deterministica de `entidad + entidad_id + accion + actor_id + fecha + before + after`.
- El hash se almacena y nunca se recalcula sobre cambios (append-only).

**Inmutabilidad:**
- **No** se permite `UPDATE` ni `DELETE` en `audit_log`.
- Solo inserciones (`INSERT`). Cualquier correccion se registra como nuevo evento.

---

## 4. Outbox Pattern

**Tabla:** `evento` (ya definida en modelo fisico).

**Estados:** `NEW`, `SENT`, `FAILED`, `RETRY`.

**Flujo:**
1. Transaccion de negocio inserta registro en `evento` con `status = NEW`.
2. Worker/dispatcher lee por `status = NEW` ordenado por `fecha`.
3. Publica evento y marca `SENT`.
4. Si falla, marca `FAILED` y programa `RETRY` con backoff.

**Reintentos y backoff:**
- Reintentos con backoff exponencial.
- Maximo de intentos configurable en normativa tecnica.

**Idempotencia en consumidores:**
- Cada consumidor guarda `event_id` procesado.
- Si recibe duplicado, se ignora.

---

## 5. Antifraude (minimo viable)

| Alerta | Regla (condicion) | Severidad | Expediente asociado | Bloquea |
| --- | --- | --- | --- | --- |
| Posible fraccionamiento | Multiples procedimientos con mismo proveedor, mismo concepto y periodo cercano con monto acumulado > umbral | Alta | Si | Si |
| Discrepancia contrato vs CFDI | CFDI validado con monto distinto a contrato/entrada | Alta | Si | Si |
| Violacion segregacion | Actor coincide con rol incompatible (comprar y recibir, pedir y pagar) | Alta | Si | Si |
| Documentos faltantes | Intento de avanzar etapa sin checklist completo | Alta | Si | Si |
| Avance fuera de etapa | Cambio de estatus no permitido por flujo TO-BE | Media | Si | Si |
| Proveedor inconsistente | RFC/razon social difiere entre padron y contrato | Media | Si | No |

**Nota:** Todas las alertas se registran en `alerta` y generan `AccionAuditada`.

---

## 6. Correlacion y reconstruccion de historia

**Por expediente_id**
- Obtener todos los registros de `audit_log`, `evento`, `expediente_documento`, `solicitud_pago`, `contrato`, `entrada_almacen`.
- Ordenar por `fecha`/`created_at`.
- Construir linea de tiempo completa del expediente.

**Por contrato_id**
- Consultar `contrato` y sus eventos, entradas y pagos asociados.
- Consolidar en timeline de contrato.

**Por proveedor_id**
- Consultar contratos, procedimientos y alertas asociadas.
- Construir historial de desempeno y cumplimiento.

**Uso en auditoria**
- El auditor puede reconstruir el estado del expediente en cualquier fecha usando `audit_log` y `evento`.
- Las versiones historicas no se editan; se encadenan via `correlation_id`.

---

**Nota final:** Este modelo garantiza trazabilidad completa, idempotencia y control antifraude sin introducir nuevas reglas fuera de la baseline v1.0.
