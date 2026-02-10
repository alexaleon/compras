# Arquitectura Tecnica Oficial (Nivel 7) - Baseline v1.0

**Base normativa y funcional:** Documentos de `docs/baseline_v1/`.

**Principio rector:** La arquitectura implementa exactamente la linea base v1.0 sin alterar reglas ni flujo TO-BE.

---

**1. Arquitectura logica por capas**

| Capa | Responsabilidad | Artefactos principales |
| --- | --- | --- |
| Presentacion | Interfaz de usuario institucional, paneles operativos, consulta y captura. | Web App gubernamental. |
| API Gateway | Exposicion controlada de APIs, ruteo y politicas de acceso. | Gateway REST con versionado. |
| Backend (Core) | Dominio, reglas RN, workflows, validaciones, orquestacion. | Modulos institucionales. |
| Persistencia | Datos transaccionales, auditoria, documentos, eventos. | PostgreSQL, MinIO/S3. |
| Infraestructura | Cache, colas, monitoreo, seguridad, despliegue. | Redis, observabilidad, CI/CD. |

```mermaid
graph TD
    UI[Presentacion] --> APIGW[API Gateway]
    APIGW --> CORE[Backend Core]
    CORE --> DB[(PostgreSQL)]
    CORE --> OBJ[(MinIO/S3)]
    CORE --> CACHE[(Redis)]
    CORE --> EVT[(Outbox/Event Bus)]
    CORE --> AUDIT[(AuditLog)]
```

**Justificacion tecnica**: Separa responsabilidades institucionales y asegura trazabilidad, control y auditabilidad por capa.

---

**2. Modulos tecnicos (1:1 con baseline)**

| Modulo | Responsabilidad | RN que implementa | Entidades principales | Eventos emitidos | Dependencias |
| --- | --- | --- | --- | --- | --- |
| ExpedienteModule | Expediente unico, gestion documental, completitud por modalidad. | RN-12, RN-13, RN-42, RN-54, RN-57 | Expediente, Documento, Checklist, Evidencia | ExpedienteCreado, DocumentoCargado, ExpedienteCompleto | NormativaModule, SeguridadAuditoriaModule |
| PresupuestoModule | Suficiencia, clasificacion contable y vigencia de partidas. | RN-03, RN-18, RN-19, RN-44 | Presupuesto, CDP, Partida, MovimientoPresupuestal | CDPReservado, PresupuestoComprometido | NormativaModule, SeguridadAuditoriaModule |
| ProcurementModule | Requisiciones, procedimiento, proveedores, comparativos, contrato. | RN-01, RN-02, RN-04, RN-05, RN-06, RN-07, RN-08, RN-09, RN-10, RN-11, RN-28, RN-29, RN-30, RN-31, RN-43, RN-45, RN-46, RN-47, RN-48, RN-49, RN-50, RN-51, RN-52, RN-53 | Requisicion, Procedimiento, Proveedor, Cotizacion, Comparativo, Contrato | ProcedimientoIniciado, ProveedorValidado, FalloEmitido, ContratoFirmado | PresupuestoModule, ExpedienteModule, NormativaModule |
| InventarioModule | Entradas, existencias, activos, movimientos, resguardos. | RN-14, RN-15, RN-16, RN-17, RN-54, RN-55 | Bien, Entrada, MovimientoInventario, Resguardo, Almacen | EntradaRegistrada, MovimientoRegistrado, ResguardoCreado | ExpedienteModule, ProcurementModule |
| PagosModule | Validacion de expediente para pago, conciliacion de CFDI. | RN-20, RN-32, RN-56 | SolicitudPago, CFDI, ConciliacionPago | PagoSolicitado, CFDIValidado, PagoBloqueado | ExpedienteModule, PresupuestoModule |
| NormativaModule | Parametros y umbrales configurables por ejercicio. | RN-04, RN-05, RN-18, RN-19, RN-42, RN-57 | ParametroNormativo, UmbralModalidad, ReglaDocumento | ParametroActualizado | SeguridadAuditoriaModule |
| SeguridadAuditoriaModule | RBAC, segregacion, bitacora, auditoria. | RN-22, RN-23, RN-25, RN-33, RN-40 | Usuario, Rol, AuditLog, Alerta | AccionAuditada, AlertaEmitida | Todos los modulos |

**Justificacion tecnica**: Modulos alineados a funciones institucionales, reducen acoplamiento y permiten licitacion por fases.

---

**3. Modelo de datos fisico (PostgreSQL)**

**Convenciones**
- Nombres en `snake_case`.
- PK como `uuid`.
- FKs con sufijo `_id`.
- Campos de auditoria en todas las tablas criticas.

**Campos de auditoria base**
- `created_at`, `created_by`
- `updated_at`, `updated_by`
- `status`
- `audit_hash` (hash del registro para trazabilidad)

**Uso de JSONB**
- `documento.metadata` para metadatos firmados y sellos.
- `audit_log.before` y `audit_log.after`.
- `parametro_normativo.config` para valores parametrizados.
- `evento.payload` para eventos de dominio.

**Tablas por modulo (resumen)**

| Modulo | Tablas | PK/FK clave | Campos criticos |
| --- | --- | --- | --- |
| ExpedienteModule | `expediente`, `expediente_documento`, `documento`, `checklist_documental` | `expediente.id`, `documento.id`, `expediente_documento.expediente_id` | `folio`, `modalidad`, `etapa`, `completo` |
| PresupuestoModule | `presupuesto`, `partida`, `cdp`, `movimiento_presupuestal` | `presupuesto.id`, `cdp.expediente_id`, `movimiento_presupuestal.presupuesto_id` | `ejercicio`, `monto_aprobado`, `monto_comprometido` |
| ProcurementModule | `requisicion`, `procedimiento`, `proveedor`, `cotizacion`, `comparativo`, `contrato` | `procedimiento.expediente_id`, `contrato.procedimiento_id` | `modalidad`, `monto_total`, `estatus` |
| InventarioModule | `bien`, `entrada_almacen`, `movimiento_inventario`, `resguardo`, `almacen` | `bien.contrato_id`, `movimiento_inventario.bien_id` | `serie`, `tipo_bien`, `estado` |
| PagosModule | `solicitud_pago`, `cfdi`, `conciliacion_pago` | `solicitud_pago.expediente_id`, `cfdi.solicitud_pago_id` | `monto`, `estatus_validacion` |
| NormativaModule | `parametro_normativo`, `umbral_modalidad`, `regla_documento` | `parametro_normativo.ejercicio` | `clave`, `valor`, `vigencia` |
| SeguridadAuditoriaModule | `usuario`, `rol`, `usuario_rol`, `audit_log`, `alerta` | `audit_log.entidad_id`, `alerta.expediente_id` | `accion`, `severidad`, `motivo` |

```mermaid
erDiagram
    expediente ||--o{ expediente_documento : contiene
    documento ||--o{ expediente_documento : adjunta
    expediente ||--o{ procedimiento : rige
    procedimiento ||--o{ contrato : formaliza
    procedimiento ||--o{ requisicion : inicia
    proveedor ||--o{ cotizacion : emite
    comparativo ||--o{ cotizacion : consolida
    contrato ||--o{ bien : origina
    bien ||--o{ movimiento_inventario : registra
    bien ||--o{ resguardo : asigna
    expediente ||--o{ solicitud_pago : soporta
    solicitud_pago ||--o{ cfdi : valida
    presupuesto ||--o{ cdp : reserva
    cdp ||--o{ movimiento_presupuestal : genera
    parametro_normativo ||--o{ umbral_modalidad : define
    expediente ||--o{ audit_log : audita
```

**Justificacion tecnica**: El modelo prioriza trazabilidad y control institucional, con FKs que reflejan el flujo TO-BE.

---

**4. Contratos entre modulos (interfaces)**

| Interface | Input | Output | Errores bloqueantes | Eventos |
| --- | --- | --- | --- | --- |
| `PresupuestoService.reserveCDP(expediente_id, monto)` | expediente_id, monto | cdp_id | InsuficienciaPresupuestal | CDPReservado |
| `PresupuestoService.commitCDP(cdp_id, monto_real)` | cdp_id, monto_real | movimiento_id | CDPNoVigente | PresupuestoComprometido |
| `ExpedienteService.isComplete(expediente_id, etapa)` | expediente_id, etapa | boolean | ExpedienteIncompleto | ExpedienteCompleto |
| `ProcurementService.determinarModalidad(expediente_id, monto)` | expediente_id, monto | modalidad | UmbralNoVigente | ModalidadDeterminada |
| `InventarioService.registrarEntrada(contrato_id, items)` | contrato_id, items | entrada_id | ContratoNoVigente | EntradaRegistrada |
| `PagosService.validarPago(expediente_id, cfdi_id)` | expediente_id, cfdi_id | ok | ExpedienteIncompleto, CFDIInvalido | PagoBloqueado o CFDIValidado |
| `NormativaService.getParametro(clave, ejercicio)` | clave, ejercicio | valor | ParametroNoDisponible | ParametroConsultado |
| `AuditoriaService.registrarAccion(actor_id, entidad, antes, despues)` | actor_id, entidad, before, after | audit_id | - | AccionAuditada |

**Justificacion tecnica**: Interfaces desacoplan modulos y garantizan reglas bloqueantes en el backend.

---

**5. Arquitectura de eventos y bitacora**

**Eventos de dominio (append-only)**
- `RequisicionCreada`
- `CDPReservado`
- `ProcedimientoIniciado`
- `FalloEmitido`
- `ContratoFirmado`
- `EntradaRegistrada`
- `ResguardoCreado`
- `CFDIValidado`
- `PagoBloqueado`
- `DocumentoCargado`

**Eventos bloqueantes**
- `InsuficienciaPresupuestal`
- `ExpedienteIncompleto`
- `CFDIInvalido`

**AuditLog unificado**
- Tabla `audit_log` con `before` y `after` en JSONB.
- Registro por cada cambio de estado, aprobacion y excepcion.

**Integracion antifraude basica**
- Regla de incompatibilidad de roles (RN-40).
- Alertas por fraccionamiento (RN-06).
- Alertas por discrepancia documental (RN-24, RN-33).

**Justificacion tecnica**: Los eventos permiten reconstruir trazabilidad completa sin modificar el flujo TO-BE.

---

**6. Seguridad y segregacion (backend-first)**

**RBAC por modulo**
- Reglas de rol definidas en `docs/baseline_v1/analisis/05_roles_y_segregacion_funciones.md`.
- Verificacion obligatoria en backend para cada transicion de estado.

**Reglas de incompatibilidad (hard)**
- Compra, recepcion y pago no pueden recaer en el mismo actor.
- Comprador no puede ser almacenista ni pagador.
- Solicitante no puede autorizar ni pagar.

**Excepciones auditadas**
- Toda excepcion requiere registro en `audit_log` con motivo y autorizador.

**Justificacion tecnica**: Asegura cumplimiento de RN-22, RN-23, RN-25 y RN-40.

---

**7. Infraestructura base**

**Stack recomendado**
- Backend: NestJS (arquitectura limpia, modular, pruebas).
- Base de datos: PostgreSQL.
- Documentos: MinIO/S3.
- Cache y colas: Redis.
- Migraciones: herramienta integrada (TypeORM/Prisma migrations).
- Versionado: Git con tags por linea base.

**Justificacion tecnica**: Stack alineado a requisitos institucionales, auditabilidad y escalabilidad por fases.

---

**8. Roadmap tecnico por fases**

| Fase | Alcance | Modulos |
| --- | --- | --- |
| Fase 1 | Nucleo documental y suficiencia | Expediente, Presupuesto, Normativa, Seguridad/Auditoria |
| Fase 2 | Contratacion y proveedores | Procurement |
| Fase 3 | Almacen e inventarios | Inventario |
| Fase 4 | Pago y conciliacion | Pagos |
| Fase 5 | Integraciones externas | Transparencia, contabilidad, facturacion |

**Justificacion tecnica**: La secuencia respeta el flujo TO-BE y reduce riesgo institucional.
