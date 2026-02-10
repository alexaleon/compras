# Contratos Formales entre Modulos (Baseline v1.0)

**Base:** Arquitectura Tecnica Nivel 7, Modelo de Datos Fisico y Reglas RN/RF en `docs/baseline_v1/`.

**Principio rector:** Interfaces propias, desacopladas y orientadas a dominio. No hay reutilizacion de codigo legacy ni OpenProcurement.

---

## 1. Interfaces publicas por modulo

### ExpedienteModule

**1) Nombre:** `ExpedienteService.createExpediente`
- **Modulo dueño:** ExpedienteModule
- **Responsabilidad:** Crear expediente unico con folio y modalidad.
- **Firma logica:** `createExpediente(areas, modalidad, ejercicio_fiscal) -> expediente_id`
- **Errores BLOQUEANTES:** `ParametroNormativoNoDisponible`, `ViolacionSegregacionFunciones`
- **Eventos emitidos:** `ExpedienteCreado`
- **RN/RF relacionadas:** RN-12, RN-42, RF-EXP-01

**2) Nombre:** `ExpedienteService.attachDocumento`
- **Modulo dueño:** ExpedienteModule
- **Responsabilidad:** Asociar documento al expediente y validar unicidad por tipo/modalidad/etapa.
- **Firma logica:** `attachDocumento(expediente_id, documento, tipo_documento, etapa, modalidad) -> documento_id`
- **Errores BLOQUEANTES:** `DocumentoObligatorioFaltante` (si reemplaza), `ExpedienteIncompleto` (si etapa invalida)
- **Eventos emitidos:** `DocumentoCargado`, `ExpedienteActualizado`
- **RN/RF relacionadas:** RN-12, RN-42, RN-57, RF-EXP-01

**3) Nombre:** `ExpedienteService.isComplete`
- **Modulo dueño:** ExpedienteModule
- **Responsabilidad:** Determinar si el expediente cumple checklist documental por etapa y modalidad.
- **Firma logica:** `isComplete(expediente_id, etapa) -> boolean`
- **Errores BLOQUEANTES:** `ExpedienteIncompleto` (cuando se use como precondicion)
- **Eventos emitidos:** `ExpedienteCompleto` (cuando aplica)
- **RN/RF relacionadas:** RN-42, RN-57, RF-EXP-01

**4) Nombre:** `ExpedienteService.getChecklist`
- **Modulo dueño:** ExpedienteModule
- **Responsabilidad:** Obtener checklist documental vigente segun normativa.
- **Firma logica:** `getChecklist(expediente_id, etapa, modalidad) -> lista_requisitos`
- **Errores BLOQUEANTES:** `ParametroNormativoNoDisponible`
- **Eventos emitidos:** -
- **RN/RF relacionadas:** RN-42, RN-57

---

### PresupuestoModule

**1) Nombre:** `PresupuestoService.reserveCDP`
- **Modulo dueño:** PresupuestoModule
- **Responsabilidad:** Reservar suficiencia presupuestal (CDP).
- **Firma logica:** `reserveCDP(expediente_id, partida_id, monto) -> cdp_id`
- **Errores BLOQUEANTES:** `InsuficienciaPresupuestal`, `ParametroNormativoNoDisponible`
- **Eventos emitidos:** `CDPReservado`
- **RN/RF relacionadas:** RN-03, RN-18, RN-19, RF-PRE-02

**2) Nombre:** `PresupuestoService.commitCDP`
- **Modulo dueño:** PresupuestoModule
- **Responsabilidad:** Convertir reserva en compromiso definitivo al firmar contrato.
- **Firma logica:** `commitCDP(cdp_id, monto_real) -> movimiento_id`
- **Errores BLOQUEANTES:** `CDPNoVigente`
- **Eventos emitidos:** `PresupuestoComprometido`
- **RN/RF relacionadas:** RN-03, RN-18, RF-PRE-03

**3) Nombre:** `PresupuestoService.validatePartida`
- **Modulo dueño:** PresupuestoModule
- **Responsabilidad:** Validar que la partida exista y este vigente.
- **Firma logica:** `validatePartida(partida_id, ejercicio) -> ok`
- **Errores BLOQUEANTES:** `PartidaNoVigente`
- **Eventos emitidos:** -
- **RN/RF relacionadas:** RN-18, RN-19

---

### ProcurementModule

**1) Nombre:** `ProcurementService.createRequisicion`
- **Modulo dueño:** ProcurementModule
- **Responsabilidad:** Crear requisicion y normalizar datos estandarizados.
- **Firma logica:** `createRequisicion(expediente_id, items, justificacion) -> requisicion_id`
- **Errores BLOQUEANTES:** `ParametroNormativoNoDisponible`
- **Eventos emitidos:** `RequisicionCreada`
- **RN/RF relacionadas:** RN-01, RN-28, RF-REQ-01

**2) Nombre:** `ProcurementService.determineModalidad`
- **Modulo dueño:** ProcurementModule
- **Responsabilidad:** Determinar modalidad segun umbrales vigentes.
- **Firma logica:** `determineModalidad(expediente_id, monto_total) -> modalidad`
- **Errores BLOQUEANTES:** `ParametroNormativoNoDisponible`
- **Eventos emitidos:** `ModalidadDeterminada`
- **RN/RF relacionadas:** RN-04, RN-05, RF-CON-01

**3) Nombre:** `ProcurementService.registerCotizacion`
- **Modulo dueño:** ProcurementModule
- **Responsabilidad:** Registrar cotizacion vinculada a proveedor y procedimiento.
- **Firma logica:** `registerCotizacion(procedimiento_id, proveedor_id, monto, documento_id) -> cotizacion_id`
- **Errores BLOQUEANTES:** `ProveedorNoRegistrado`
- **Eventos emitidos:** `CotizacionRegistrada`
- **RN/RF relacionadas:** RN-07, RN-09, RN-11

**4) Nombre:** `ProcurementService.emitirFallo`
- **Modulo dueño:** ProcurementModule
- **Responsabilidad:** Emitir fallo formal del procedimiento.
- **Firma logica:** `emitirFallo(procedimiento_id, proveedor_id) -> fallo_id`
- **Errores BLOQUEANTES:** `ExpedienteIncompleto`, `DocumentoObligatorioFaltante`
- **Eventos emitidos:** `FalloEmitido`
- **RN/RF relacionadas:** RN-42, RN-49, RN-50, RN-51, RN-52

**5) Nombre:** `ProcurementService.firmarContrato`
- **Modulo dueño:** ProcurementModule
- **Responsabilidad:** Formalizar contrato una vez cumplidos requisitos.
- **Firma logica:** `firmarContrato(procedimiento_id, proveedor_id, monto_total) -> contrato_id`
- **Errores BLOQUEANTES:** `CDPNoVigente`, `ExpedienteIncompleto`
- **Eventos emitidos:** `ContratoFirmado`
- **RN/RF relacionadas:** RN-53, RN-54, RN-56, RF-CON-02

---

### InventarioModule

**1) Nombre:** `InventarioService.registrarEntrada`
- **Modulo dueño:** InventarioModule
- **Responsabilidad:** Registrar entrada de bienes contra contrato.
- **Firma logica:** `registrarEntrada(contrato_id, items_recibidos) -> entrada_id`
- **Errores BLOQUEANTES:** `ContratoNoVigente`, `DocumentoObligatorioFaltante`
- **Eventos emitidos:** `EntradaRegistrada`
- **RN/RF relacionadas:** RN-54, RN-16, RF-INV-01

**2) Nombre:** `InventarioService.registrarMovimiento`
- **Modulo dueño:** InventarioModule
- **Responsabilidad:** Registrar movimiento de inventario.
- **Firma logica:** `registrarMovimiento(bien_id, tipo_movimiento, motivo) -> movimiento_id`
- **Errores BLOQUEANTES:** `MovimientoNoPermitido`
- **Eventos emitidos:** `MovimientoRegistrado`
- **RN/RF relacionadas:** RN-17

**3) Nombre:** `InventarioService.crearResguardo`
- **Modulo dueño:** InventarioModule
- **Responsabilidad:** Crear resguardo patrimonial.
- **Firma logica:** `crearResguardo(bien_id, responsable_id) -> resguardo_id`
- **Errores BLOQUEANTES:** `ActivoNoDisponible`, `ViolacionSegregacionFunciones`
- **Eventos emitidos:** `ResguardoCreado`
- **RN/RF relacionadas:** RN-55, RF-INV-03

---

### PagosModule

**1) Nombre:** `PagosService.solicitarPago`
- **Modulo dueño:** PagosModule
- **Responsabilidad:** Iniciar solicitud de pago y validar expediente.
- **Firma logica:** `solicitarPago(expediente_id, contrato_id, monto) -> solicitud_pago_id`
- **Errores BLOQUEANTES:** `ExpedienteIncompleto`
- **Eventos emitidos:** `PagoSolicitado`
- **RN/RF relacionadas:** RN-20, RN-42, RF-EXP-01

**2) Nombre:** `PagosService.validarCFDI`
- **Modulo dueño:** PagosModule
- **Responsabilidad:** Validar CFDI y conciliar con contrato/entrada.
- **Firma logica:** `validarCFDI(solicitud_pago_id, cfdi_uuid) -> ok`
- **Errores BLOQUEANTES:** `CFDIInvalido`
- **Eventos emitidos:** `CFDIValidado`, `PagoBloqueado`
- **RN/RF relacionadas:** RN-32, RN-56

---

### NormativaModule

**1) Nombre:** `NormativaService.getParametro`
- **Modulo dueño:** NormativaModule
- **Responsabilidad:** Consultar parametro vigente.
- **Firma logica:** `getParametro(clave, ejercicio) -> valor`
- **Errores BLOQUEANTES:** `ParametroNormativoNoDisponible`
- **Eventos emitidos:** -
- **RN/RF relacionadas:** RN-04, RN-05, RN-18, RN-19

**2) Nombre:** `NormativaService.getReglasDocumentales`
- **Modulo dueño:** NormativaModule
- **Responsabilidad:** Obtener reglas de documentos obligatorios por modalidad/etapa.
- **Firma logica:** `getReglasDocumentales(modalidad, etapa, ejercicio) -> lista_reglas`
- **Errores BLOQUEANTES:** `ParametroNormativoNoDisponible`
- **Eventos emitidos:** -
- **RN/RF relacionadas:** RN-42, RN-57

---

### SeguridadAuditoriaModule

**1) Nombre:** `AuditoriaService.registrarAccion`
- **Modulo dueño:** SeguridadAuditoriaModule
- **Responsabilidad:** Registrar bitacora inmutable.
- **Firma logica:** `registrarAccion(actor_id, entidad, entidad_id, antes, despues, motivo) -> audit_id`
- **Errores BLOQUEANTES:** -
- **Eventos emitidos:** `AccionAuditada`
- **RN/RF relacionadas:** RN-22, RN-23

**2) Nombre:** `SeguridadService.validarSegregacion`
- **Modulo dueño:** SeguridadAuditoriaModule
- **Responsabilidad:** Validar incompatibilidad de roles antes de transiciones criticas.
- **Firma logica:** `validarSegregacion(actor_id, expediente_id, accion) -> ok`
- **Errores BLOQUEANTES:** `ViolacionSegregacionFunciones`
- **Eventos emitidos:** `AlertaEmitida`
- **RN/RF relacionadas:** RN-40

---

## 2. Reglas de dependencia (Hard Rules)

- **PagosModule** solo consulta **ExpedienteModule** y **PresupuestoModule**. No consume Inventario.
- **InventarioModule** no consulta **PagosModule**.
- **ProcurementModule** no escribe en Inventario; solo emite eventos de contrato.
- **NormativaModule** no depende de modulos de negocio; es fuente unidireccional.
- **SeguridadAuditoriaModule** es transversal y pasivo: escucha eventos y registra auditoria.

---

## 3. Matriz de consumo de modulos

| Modulo | Consume | Expone |
| --- | --- | --- |
| ExpedienteModule | NormativaModule, SeguridadAuditoriaModule | ExpedienteService.* |
| PresupuestoModule | NormativaModule, SeguridadAuditoriaModule | PresupuestoService.* |
| ProcurementModule | ExpedienteModule, PresupuestoModule, NormativaModule, SeguridadAuditoriaModule | ProcurementService.* |
| InventarioModule | ProcurementModule (solo contrato_id), ExpedienteModule, SeguridadAuditoriaModule | InventarioService.* |
| PagosModule | ExpedienteModule, PresupuestoModule, SeguridadAuditoriaModule | PagosService.* |
| NormativaModule | - | NormativaService.* |
| SeguridadAuditoriaModule | Eventos de todos los modulos | AuditoriaService.*, SeguridadService.* |

---

## 4. Catalogo de errores transversales

| Error | Severidad | Bloquea flujo | Genera auditoria |
| --- | --- | --- | --- |
| InsuficienciaPresupuestal | Alta | Si | Si |
| ExpedienteIncompleto | Alta | Si | Si |
| ContratoNoVigente | Alta | Si | Si |
| DocumentoObligatorioFaltante | Alta | Si | Si |
| CFDIInvalido | Alta | Si | Si |
| ViolacionSegregacionFunciones | Alta | Si | Si |
| ParametroNormativoNoDisponible | Alta | Si | Si |
| CDPNoVigente | Alta | Si | Si |
| ProveedorNoRegistrado | Media | Si | Si |
| MovimientoNoPermitido | Media | Si | Si |
| ActivoNoDisponible | Media | Si | Si |
| PartidaNoVigente | Media | Si | Si |

---

## 5. Eventos de dominio (cross-modulo)

| Evento | Cuando se emite | Lo consume | Tipo |
| --- | --- | --- | --- |
| ExpedienteCreado | Alta de expediente | Auditoria, Procurement | Informativo |
| DocumentoCargado | Documento adjunto a expediente | Auditoria, Expediente | Informativo |
| CDPReservado | Reserva presupuestal exitosa | Procurement, Auditoria | Bloqueante (precondicion) |
| ModalidadDeterminada | Determinacion de procedimiento | Procurement, Auditoria | Informativo |
| FalloEmitido | Emision de fallo | Procurement, Expediente | Bloqueante (precondicion) |
| ContratoFirmado | Firma de contrato | Inventario, Presupuesto, Expediente | Bloqueante (precondicion) |
| EntradaRegistrada | Recepcion de bienes | Inventario, Expediente | Informativo |
| ResguardoCreado | Asignacion patrimonial | Inventario, Auditoria | Informativo |
| CFDIValidado | Validacion fiscal exitosa | Pagos, Presupuesto | Bloqueante (precondicion) |
| PagoBloqueado | Bloqueo por falta de requisitos | Pagos, Auditoria | Bloqueante |
| AccionAuditada | Registro de bitacora | Auditoria | Informativo |
| AlertaEmitida | Regla de riesgo activada | Auditoria, Seguridad | Informativo |

---

**Nota final:** Estos contratos constituyen la unica interfaz formal entre modulos para la linea base v1.0. Su implementacion debe respetar las reglas RN/RF sin modificaciones.
