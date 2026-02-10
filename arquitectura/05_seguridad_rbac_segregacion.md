# Modelo Tecnico de Seguridad (RBAC y Segregacion) - Baseline v1.0

**Base:** `docs/baseline_v1/analisis/05_roles_y_segregacion_funciones.md` y RN/RF vigentes.

**Principio rector:** Seguridad backend-first. La UI no es confiable. Toda excepcion queda auditada.

---

## 1. Catalogo de Roles Oficiales (Baseline)

| Clave | Descripcion | Area tipica | Modulos con acceso |
| --- | --- | --- | --- |
| REQ_USER | Solicitante de requisiciones | Areas operativas | Expediente (lectura propia), Procurement (requisicion) |
| REQ_AUTH | Autorizador de requisiciones | Direcciones de area | Procurement (aprobaciones), Expediente (lectura) |
| BUYER | Comprador institucional | Adquisiciones | Procurement, Expediente (lectura) |
| COMITE | Miembro de comite | Comite de compras | Procurement (fallo/actas), Expediente (lectura) |
| BUDGET | Presupuesto | Tesoreria/Hacienda | Presupuesto, Expediente (lectura) |
| LEGAL | Juridico | Direccion juridica | Procurement (contrato), Expediente (lectura) |
| STORE | Almacen | Almacen general | Inventario, Expediente (lectura) |
| PAYER | Pagador | Tesoreria/Finanzas | Pagos, Presupuesto (lectura), Expediente (lectura) |
| ADMIN | Sistemas | TI | Seguridad/Auditoria (config tecnica), sin permisos de negocio |
| AUDITOR | Auditor | OIC/Contraloria | Seguridad/Auditoria (lectura total), Expediente (lectura total) |

**Nota:** Cualquier autoridad de excepcion se implementa como permiso especial asignado a usuarios con rol **AUDITOR**, sin crear nuevos roles.

---

## 2. Catalogo de Permisos (permission catalog)

Formato: `MODULO.ACCION.SUBACCION`

| Permiso | Descripcion | Modulo dueño | Criticidad | Requiere auditoria |
| --- | --- | --- | --- | --- |
| EXPEDIENTE.CREATE | Crear expediente | Expediente | Alta | Si |
| EXPEDIENTE.READ | Consultar expediente | Expediente | Media | Si |
| EXPEDIENTE.DOCUMENT.ATTACH | Adjuntar documento | Expediente | Alta | Si |
| EXPEDIENTE.DOCUMENT.VALIDATE | Validar documento | Expediente | Alta | Si |
| PRESUPUESTO.CDP.RESERVE | Reservar CDP | Presupuesto | Alta | Si |
| PRESUPUESTO.CDP.COMMIT | Comprometer CDP | Presupuesto | Alta | Si |
| PRESUPUESTO.READ | Consultar presupuesto | Presupuesto | Media | Si |
| PROCUREMENT.REQ.CREATE | Crear requisicion | Procurement | Media | Si |
| PROCUREMENT.REQ.APPROVE | Aprobar requisicion | Procurement | Alta | Si |
| PROCUREMENT.PROC.START | Iniciar procedimiento | Procurement | Alta | Si |
| PROCUREMENT.MODALIDAD.DETERMINE | Determinar modalidad | Procurement | Alta | Si |
| PROCUREMENT.COTIZACION.REGISTRAR | Registrar cotizacion | Procurement | Media | Si |
| PROCUREMENT.COMPARATIVO.GENERAR | Generar comparativo | Procurement | Media | Si |
| PROCUREMENT.FALLO.EMITIR | Emitir fallo | Procurement | Alta | Si |
| PROCUREMENT.CONTRATO.FIRMAR | Formalizar contrato | Procurement | Alta | Si |
| INVENTARIO.ENTRADA.REGISTRAR | Registrar entrada | Inventario | Alta | Si |
| INVENTARIO.MOVIMIENTO.REGISTRAR | Registrar movimiento | Inventario | Media | Si |
| INVENTARIO.RESGUARDO.CREAR | Crear resguardo | Inventario | Alta | Si |
| PAGOS.SOLICITAR | Solicitar pago | Pagos | Alta | Si |
| PAGOS.CFDI.VALIDAR | Validar CFDI | Pagos | Alta | Si |
| PAGOS.EJECUTAR | Ejecutar pago | Pagos | Alta | Si |
| NORMATIVA.READ | Consultar normativa | Normativa | Media | Si |
| NORMATIVA.EDITAR | Editar parametros normativos | Normativa | Alta | Si |
| SEGURIDAD.ROLE.ASSIGN | Asignar roles | Seguridad/Auditoria | Alta | Si |
| SEGURIDAD.AUDIT.READ | Consultar audit log | Seguridad/Auditoria | Media | Si |
| SEGURIDAD.OVERRIDE | Autorizar excepcion controlada | Seguridad/Auditoria | Alta | Si |

---

## 3. Matriz Rol → Permisos

| Rol | Permisos permitidos | Permisos prohibidos |
| --- | --- | --- |
| REQ_USER | `PROCUREMENT.REQ.CREATE`, `EXPEDIENTE.READ` (propios) | Cualquier aprobacion, pagos, inventario, normativa |
| REQ_AUTH | `PROCUREMENT.REQ.APPROVE`, `EXPEDIENTE.READ` | Pagos, inventario, normativa |
| BUYER | `PROCUREMENT.PROC.START`, `PROCUREMENT.MODALIDAD.DETERMINE`, `PROCUREMENT.COTIZACION.REGISTRAR`, `PROCUREMENT.COMPARATIVO.GENERAR`, `EXPEDIENTE.READ` | Inventario, pagos, normativa |
| COMITE | `PROCUREMENT.FALLO.EMITIR`, `EXPEDIENTE.READ` | Presupuesto, pagos, inventario |
| BUDGET | `PRESUPUESTO.CDP.RESERVE`, `PRESUPUESTO.CDP.COMMIT`, `PRESUPUESTO.READ`, `EXPEDIENTE.READ` | Procurement (fallo/contrato), inventario, pagos |
| LEGAL | `PROCUREMENT.CONTRATO.FIRMAR`, `EXPEDIENTE.READ` | Pagos, inventario, presupuesto |
| STORE | `INVENTARIO.ENTRADA.REGISTRAR`, `INVENTARIO.MOVIMIENTO.REGISTRAR`, `INVENTARIO.RESGUARDO.CREAR`, `EXPEDIENTE.READ` | Pagos, compras, normativa |
| PAYER | `PAGOS.SOLICITAR`, `PAGOS.CFDI.VALIDAR`, `PAGOS.EJECUTAR`, `PRESUPUESTO.READ`, `EXPEDIENTE.READ` | Compras, inventario, normativa |
| ADMIN | `SEGURIDAD.ROLE.ASSIGN` (solo tecnico) | Permisos de negocio (compras, pagos, inventario) |
| AUDITOR | `SEGURIDAD.AUDIT.READ`, `EXPEDIENTE.READ` (total), `SEGURIDAD.OVERRIDE` (solo si autorizado) | Cambios de negocio, pagos, inventario |

---

## 4. Segregacion HARD (incompatibilidades)

| Condicion | Mensaje de error | Evento/alerta | Registro en audit_log |
| --- | --- | --- | --- |
| BUYER + STORE | "Incompatibilidad: compra y recepcion no pueden ser del mismo actor" | `AlertaEmitida` (severidad alta) | Si |
| STORE + PAYER | "Incompatibilidad: almacen y pago no pueden recaer en el mismo actor" | `AlertaEmitida` | Si |
| SOLICITANTE = PAGADOR | "Incompatibilidad: solicitante no puede ejecutar pago" | `AlertaEmitida` | Si |
| SOLICITANTE = AUTORIZADOR final | "Incompatibilidad: solicitante no puede autorizar" | `AlertaEmitida` | Si |
| BUYER = PROVEEDOR (conflicto de interes) | "Conflicto de interes detectado" | `AlertaEmitida` | Si |

**Regla tecnica:** si se detecta incompatibilidad, se bloquea transicion y se registra en `audit_log` con accion `BLOQUEO_SOD`.

---

## 5. Autorizacion por Estado (workflow guard)

**Guards por etapa (ejemplos minimos alineados a TO-BE y RN):**

- **Requisicion: BORRADOR -> PENDING_APPROVAL**
  - **Valida:** `REQ_USER` con `PROCUREMENT.REQ.CREATE`.
  - **Error bloqueante:** `ViolacionSegregacionFunciones` si actor es aprobador final.
  - **Evento:** `RequisicionCreada`.

- **Requisicion: PENDING_APPROVAL -> APPROVED**
  - **Valida:** `REQ_AUTH` con `PROCUREMENT.REQ.APPROVE`.
  - **Error:** `ViolacionSegregacionFunciones` si actor = solicitante.
  - **Evento:** `RequisicionAprobada` (auditado).

- **Procedimiento: INICIADO -> FALLO**
  - **Valida:** `COMITE` con `PROCUREMENT.FALLO.EMITIR` y `ExpedienteService.isComplete`.
  - **Error:** `ExpedienteIncompleto`, `DocumentoObligatorioFaltante`.
  - **Evento:** `FalloEmitido`.

- **Contrato: DRAFT -> ACTIVE**
  - **Valida:** `LEGAL` con `PROCUREMENT.CONTRATO.FIRMAR` y `PresupuestoService.commitCDP`.
  - **Error:** `CDPNoVigente`.
  - **Evento:** `ContratoFirmado`.

- **Inventario: ENTRADA**
  - **Valida:** `STORE` con `INVENTARIO.ENTRADA.REGISTRAR` y contrato vigente.
  - **Error:** `ContratoNoVigente`.
  - **Evento:** `EntradaRegistrada`.

- **Pago: SOLICITADO -> EJECUTADO**
  - **Valida:** `PAYER` con `PAGOS.EJECUTAR` y `ExpedienteService.isComplete`.
  - **Error:** `ExpedienteIncompleto`, `CFDIInvalido`.
  - **Evento:** `PagoEjecutado`.

---

## 6. Excepciones controladas (override)

**Mecanismo:**
- Solo usuarios con rol **AUDITOR** y permiso `SEGURIDAD.OVERRIDE`.
- Requiere motivo documentado.
- Genera `AlertaEmitida` y `AccionAuditada`.
- Marca el expediente con bandera de excepcion (campo de auditoria) sin modificar reglas.

**Reglas:**
- Solo aplica para desbloqueos excepcionales de pago o avance documental.
- No elimina evidencias ni documentos faltantes.

---

## 7. Auditoria de accesos criticos

**Accesos que siempre deben auditarse:**
- Visualizacion de CFDI y XML.
- Consulta de cuentas bancarias de proveedor.
- Edicion de parametros normativos.
- Emision de fallo.
- Autorizacion de pago.
- Descarga de documentos sensibles (contratos, actas, dictamenes).

**Registro obligatorio:** `audit_log` con accion `READ_SENSITIVE` o `CHANGE_CRITICAL`.

---

**Nota final:** Este modelo formaliza la seguridad institucional sin alterar roles ni reglas de la baseline v1.0.
