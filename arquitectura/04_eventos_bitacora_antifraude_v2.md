# Refinamiento del Modelo de Eventos y Auditoria (v2)

**Base:** `docs/baseline_v1/arquitectura/04_eventos_bitacora_antifraude.md`.

**Alcance:** Ajustes puntuales de claridad y robustez tecnica sin alterar RN/RF ni el flujo TO-BE.

---

## Cambios aplicados (v2)

1. **Semantica de bloqueo en eventos**
   - Se reemplaza la columna **BLOQUEA** por **ES_PRECONDICION** para aclarar que el bloqueo ocurre por validaciones de negocio, no por el evento en si.

2. **Event Envelope**
   - Se agregan campos `schema_version` y `event_version` para versionado de envelope y payload.
   - Justificacion: facilita evolucion controlada sin romper consumidores.

3. **Outbox Pattern**
   - Se agregan `attempt_count` y `next_retry_at` para backoff controlado y trazabilidad de reintentos.
   - Justificacion: robustez operativa y observabilidad.

4. **AuditLog**
   - Se explicita el uso de `{}` en `before` para creaciones.
   - Se aclara que cancelacion/inactivacion se registra como cambio de `status` (nuevo registro, no update).
   - Se refuerza la prohibicion tecnica de UPDATE/DELETE.

5. **Antifraude**
   - Se precisa el punto del flujo donde se evalua cada alerta y si bloquea o solo notifica.

6. **Correlacion y reconstruccion**
   - Se formaliza el uso de `correlation_id` y `causation_id` para reconstruccion forense y trazabilidad legal.

7. **Persistencia de metadatos de eventos**
   - Se explicita que `schema_version`, `event_version`, `correlation_id`, `causation_id`, `actor_id`, `attempt_count` y `next_retry_at` se almacenan como columnas en `evento`.
   - Justificacion: facilita auditoria, consultas y reintentos sin depender del payload.

---

## 1. Catalogo oficial de eventos (semantica ajustada)

| Evento | Emisor | Consumidor(es) | Cuando ocurre | Datos minimos (payload) | Severidad | ES_PRECONDICION |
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
| PagoEjecutado | PagosModule | SeguridadAuditoriaModule | Cambio de `status` en `solicitud_pago` a estado de pago | expediente_id, solicitud_pago_id, monto | Alta | No |

**Nota:** **ES_PRECONDICION = Si** indica que la validacion asociada es obligatoria antes de avanzar. El evento no bloquea por si mismo.

---

## 2. Event Envelope estandar (robustecido)

**Formato unico para todos los eventos**

- `event_id` (uuid)
- `event_type` (string)
- `event_version` (string, version del payload)
- `schema_version` (string, version del envelope)
- `entity` (string: expediente, contrato, documento, etc.)
- `entity_id` (uuid)
- `expediente_id` (uuid, nullable)
- `actor_id` (uuid)
- `timestamp` (datetime)
- `correlation_id` (uuid)
- `causation_id` (uuid)
- `payload` (json)

**Reglas**
- `schema_version` permite evolucionar el envelope sin romper consumidores.
- `event_version` controla cambios compatibles del payload.
- `correlation_id` se fija al iniciar el expediente y se propaga.
- `causation_id` apunta al evento inmediato que origina el actual.
**Persistencia:** Los campos del envelope se almacenan como columnas en `evento`. El `payload` contiene solo datos de negocio.

---

## 3. AuditLog (consistencia reforzada)

**Creaciones:**
- `before = {}` y `after` contiene el estado inicial completo.

**Cancelacion/Inactivacion:**
- Se registra como **nuevo** audit log con cambio de `status` (ej. `ACTIVE -> CANCELLED`).
- No se realiza UPDATE sobre registros previos.

**Inmutabilidad tecnica:**
- `audit_log` acepta solo `INSERT`.
- Cualquier correccion se registra como nuevo evento y nuevo audit log.

---

## 4. Outbox Pattern (operabilidad reforzada)

**Campos operativos adicionales en `evento`:**
- `attempt_count` (int)
- `next_retry_at` (timestamp)

**Uso:**
- `attempt_count` incrementa en cada reintento fallido.
- `next_retry_at` define el siguiente intento segun backoff exponencial.
- Los consumidores registran `event_id` procesados para idempotencia.

---

## 5. Antifraude (precision operativa)

| Alerta | Regla (condicion) | Punto de evaluacion | Severidad | Expediente asociado | Bloquea |
| --- | --- | --- | --- | --- | --- |
| Posible fraccionamiento | Multiples procedimientos con mismo proveedor, mismo concepto y periodo cercano con monto acumulado > umbral | Antes de emitir fallo / contrato | Alta | Si | Si |
| Discrepancia contrato vs CFDI | CFDI validado con monto distinto a contrato/entrada | Validacion de CFDI | Alta | Si | Si |
| Violacion segregacion | Actor coincide con rol incompatible | Transiciones criticas (fallo, contrato, pago) | Alta | Si | Si |
| Documentos faltantes | Intento de avanzar etapa sin checklist completo | Cambio de etapa | Alta | Si | Si |
| Avance fuera de etapa | Cambio de estatus no permitido por flujo TO-BE | Cambio de estatus | Media | Si | Si |
| Proveedor inconsistente | RFC/razon social difiere entre padron y contrato | Firma de contrato | Media | Si | No |

---

## 6. Correlacion y reconstruccion (trazabilidad legal)

- **`correlation_id`**: identificador transversal del expediente. Se propaga en todos los eventos del mismo expediente y permite reconstruir la secuencia completa.
- **`causation_id`**: enlaza causalmente el evento con su origen inmediato, habilitando auditoria forense (cadena de causa).

**Reconstruccion historica:**
- La linea de tiempo se ordena por `timestamp` y se valida con la cadena `correlation_id` + `causation_id`.
- Permite demostrar la secuencia legal de actos sin depender de la UI o de logs de aplicacion.

---

**Nota final:** Estos refinamientos fortalecen implementacion e integridad sin alterar la baseline v1.0.
