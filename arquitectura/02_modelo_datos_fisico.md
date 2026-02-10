# Modelo de Datos Fisico (PostgreSQL) - Baseline v1.0

**Origen:** `docs/baseline_v1/` y `docs/baseline_v1/arquitectura/01_arquitectura_tecnica.md`.

**Reglas:** No se agregan entidades nuevas. Se traduce exactamente la arquitectura definida a modelo fisico.

---

**1. Convenciones de Base de Datos**

- **Naming**: `snake_case` para tablas y columnas.
- **Esquema**: `public` (sin multi-schema en v1.0).
- **PK**: `uuid` en todas las tablas (`id uuid PK`).
- **FK**: sufijo `_id` con `ON UPDATE RESTRICT` y `ON DELETE RESTRICT`.
- **Estados**: uso de `status` (no hard delete). No se elimina informacion; se cancela o inactiva.
- **Soft delete**: no se utiliza. Se usa `status` + bitacora.
- **Auditoria obligatoria** en tablas criticas:
  - `created_at`, `created_by`
  - `updated_at`, `updated_by`
  - `status`
  - `audit_hash`
- **JSONB** permitido solo en:
  - `documento.metadata`
  - `audit_log.before`, `audit_log.after`
  - `parametro_normativo.config`
  - `evento.payload`
  - `conciliacion_pago.detalle`

---

**2. Tablas por Modulo**

## 2.1 ExpedienteModule

### Tabla: `expediente`
- **Campos**
  - `id uuid PK`
  - `folio varchar UNIQUE NOT NULL`
  - `modalidad varchar NOT NULL`
  - `etapa varchar NOT NULL`
  - `status varchar NOT NULL`
  - `ejercicio_fiscal int NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `updated_at timestamp`
  - `updated_by uuid`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_expediente_modalidad`, `idx_expediente_etapa`
- **Constraints**: `UNIQUE(folio)`

### Tabla: `documento`
- **Campos**
  - `id uuid PK`
  - `tipo_documento varchar NOT NULL`
  - `titulo varchar NOT NULL`
  - `mime_type varchar NOT NULL`
  - `uri varchar NOT NULL`
  - `hash_sha256 varchar NOT NULL`
  - `firmado boolean NOT NULL DEFAULT false`
  - `publico boolean NOT NULL DEFAULT false`
  - `metadata jsonb`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `updated_at timestamp`
  - `updated_by uuid`
  - `status varchar NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_documento_tipo`, `idx_documento_hash`
- **Constraints**: `CHECK (length(hash_sha256) >= 32)`

### Tabla: `expediente_documento`
- **Campos**
  - `id uuid PK`
  - `expediente_id uuid FK -> expediente.id NOT NULL`
  - `documento_id uuid FK -> documento.id NOT NULL`
  - `tipo_documento varchar NOT NULL` (denormalizado para constraint)
  - `etapa varchar NOT NULL`
  - `modalidad varchar NOT NULL`
  - `obligatorio boolean NOT NULL`
  - `estado_validacion varchar NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_exp_doc_expediente`, `idx_exp_doc_tipo`
- **Constraints**: `UNIQUE(expediente_id, modalidad, etapa, tipo_documento)`

### Tabla: `checklist_documental`
- **Campos**
  - `id uuid PK`
  - `expediente_id uuid FK -> expediente.id NOT NULL`
  - `modalidad varchar NOT NULL`
  - `etapa varchar NOT NULL`
  - `tipo_documento varchar NOT NULL`
  - `requerido boolean NOT NULL`
  - `cumplido boolean NOT NULL DEFAULT false`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_checklist_expediente`
- **Constraints**: `UNIQUE(expediente_id, modalidad, etapa, tipo_documento)`

## 2.2 PresupuestoModule

### Tabla: `partida`
- **Campos**
  - `id uuid PK`
  - `clave varchar NOT NULL`
  - `descripcion varchar NOT NULL`
  - `capitulo varchar`
  - `concepto varchar`
  - `ejercicio int NOT NULL`
  - `vigente boolean NOT NULL DEFAULT true`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_partida_ejercicio`
- **Constraints**: `UNIQUE(clave, ejercicio)`

### Tabla: `presupuesto`
- **Campos**
  - `id uuid PK`
  - `ejercicio int NOT NULL`
  - `partida_id uuid FK -> partida.id NOT NULL`
  - `fuente_financiamiento varchar NOT NULL`
  - `monto_aprobado numeric(18,2) NOT NULL`
  - `monto_modificado numeric(18,2) NOT NULL`
  - `monto_comprometido numeric(18,2) NOT NULL`
  - `monto_devengado numeric(18,2) NOT NULL`
  - `monto_pagado numeric(18,2) NOT NULL`
  - `status varchar NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `updated_at timestamp`
  - `updated_by uuid`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_presupuesto_ejercicio`, `idx_presupuesto_partida`
- **Constraints**: `CHECK (monto_aprobado >= 0)`

### Tabla: `cdp`
- **Campos**
  - `id uuid PK`
  - `expediente_id uuid FK -> expediente.id NOT NULL`
  - `presupuesto_id uuid FK -> presupuesto.id NOT NULL`
  - `folio varchar NOT NULL`
  - `monto_reservado numeric(18,2) NOT NULL`
  - `status varchar NOT NULL`
  - `fecha_emision date NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_cdp_expediente`, `idx_cdp_presupuesto`
- **Constraints**: `UNIQUE(folio)`

### Tabla: `movimiento_presupuestal`
- **Campos**
  - `id uuid PK`
  - `presupuesto_id uuid FK -> presupuesto.id NOT NULL`
  - `cdp_id uuid FK -> cdp.id`
  - `tipo varchar NOT NULL`
  - `monto numeric(18,2) NOT NULL`
  - `referencia_documento varchar`
  - `fecha timestamp NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_mov_presupuesto`, `idx_mov_tipo`
- **Constraints**: `CHECK (monto >= 0)`

## 2.3 ProcurementModule

### Tabla: `requisicion`
- **Campos**
  - `id uuid PK`
  - `expediente_id uuid FK -> expediente.id NOT NULL`
  - `area_solicitante varchar NOT NULL`
  - `justificacion text NOT NULL`
  - `monto_estimado numeric(18,2) NOT NULL`
  - `status varchar NOT NULL`
  - `fecha_requisicion date NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_req_expediente`
- **Constraints**: `UNIQUE(expediente_id)`

### Tabla: `procedimiento`
- **Campos**
  - `id uuid PK`
  - `expediente_id uuid FK -> expediente.id NOT NULL`
  - `modalidad varchar NOT NULL`
  - `status varchar NOT NULL`
  - `monto_estimado numeric(18,2) NOT NULL`
  - `monto_total numeric(18,2)`
  - `fecha_inicio date NOT NULL`
  - `fecha_fallo date`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_proc_expediente`, `idx_proc_modalidad`

### Tabla: `proveedor`
- **Campos**
  - `id uuid PK`
  - `rfc varchar NOT NULL`
  - `razon_social varchar NOT NULL`
  - `padron_id varchar`
  - `status varchar NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_proveedor_rfc`
- **Constraints**: `UNIQUE(rfc)`
**Nota RN-30/RN-31 (KPIs):** Los indicadores de desempeno se calculan de forma dinamica desde `evento` y `audit_log`. No se persisten como columnas en `proveedor`. Si se requiere explotacion analitica, se documenta como vista o materialized view sin nuevas tablas ni campos.

### Tabla: `cotizacion`
- **Campos**
  - `id uuid PK`
  - `procedimiento_id uuid FK -> procedimiento.id NOT NULL`
  - `proveedor_id uuid FK -> proveedor.id NOT NULL`
  - `documento_id uuid FK -> documento.id`
  - `monto numeric(18,2) NOT NULL`
  - `moneda varchar NOT NULL`
  - `fecha date NOT NULL`
  - `status varchar NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_cot_proc`, `idx_cot_prov`

### Tabla: `comparativo`
- **Campos**
  - `id uuid PK`
  - `procedimiento_id uuid FK -> procedimiento.id NOT NULL`
  - `resultado jsonb`
  - `fecha date NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_comp_proc`

### Tabla: `contrato`
- **Campos**
  - `id uuid PK`
  - `procedimiento_id uuid FK -> procedimiento.id NOT NULL`
  - `proveedor_id uuid FK -> proveedor.id NOT NULL`
  - `expediente_id uuid FK -> expediente.id NOT NULL`
  - `folio varchar NOT NULL`
  - `monto_total numeric(18,2) NOT NULL`
  - `status varchar NOT NULL`
  - `fecha_firma date NOT NULL`
  - `vigencia_inicio date`
  - `vigencia_fin date`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_contrato_proc`, `idx_contrato_expediente`
- **Constraints**: `UNIQUE(folio)`

## 2.4 InventarioModule

### Tabla: `almacen`
- **Campos**
  - `id uuid PK`
  - `nombre varchar NOT NULL`
  - `ubicacion varchar`
  - `responsable_id uuid FK -> usuario.id`
  - `status varchar NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`

### Tabla: `bien`
- **Campos**
  - `id uuid PK`
  - `contrato_id uuid FK -> contrato.id NOT NULL`
  - `descripcion varchar NOT NULL`
  - `tipo_bien varchar NOT NULL` (consumible | patrimonial | sensible)
  - `numero_serie varchar`
  - `identificador_inventario varchar`
  - `estado varchar NOT NULL`
  - `valor_historico numeric(18,2)`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_bien_contrato`, `idx_bien_tipo`
- **Constraints**: `UNIQUE(identificador_inventario)` (cuando aplique)

### Tabla: `entrada_almacen`
- **Campos**
  - `id uuid PK`
  - `contrato_id uuid FK -> contrato.id NOT NULL`
  - `expediente_id uuid FK -> expediente.id NOT NULL`
  - `fecha date NOT NULL`
  - `status varchar NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_entrada_contrato`

### Tabla: `movimiento_inventario`
- **Campos**
  - `id uuid PK`
  - `bien_id uuid FK -> bien.id NOT NULL`
  - `almacen_origen_id uuid FK -> almacen.id`
  - `almacen_destino_id uuid FK -> almacen.id`
  - `tipo_movimiento varchar NOT NULL`
  - `fecha timestamp NOT NULL`
  - `motivo text`
  - `actor_id uuid NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_mov_bien`, `idx_mov_tipo`

### Tabla: `resguardo`
- **Campos**
  - `id uuid PK`
  - `bien_id uuid FK -> bien.id NOT NULL`
  - `responsable_id uuid FK -> usuario.id NOT NULL`
  - `fecha_asignacion date NOT NULL`
  - `fecha_termino date`
  - `status varchar NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_resguardo_bien`, `idx_resguardo_resp`
- **Constraints**: `UNIQUE(bien_id, status)` (para status activo)

## 2.5 PagosModule

### Tabla: `solicitud_pago`
- **Campos**
  - `id uuid PK`
  - `expediente_id uuid FK -> expediente.id NOT NULL`
  - `contrato_id uuid FK -> contrato.id NOT NULL`
  - `monto numeric(18,2) NOT NULL`
  - `status varchar NOT NULL`
  - `fecha_solicitud date NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_pago_expediente`, `idx_pago_contrato`

### Tabla: `cfdi`
- **Campos**
  - `id uuid PK`
  - `solicitud_pago_id uuid FK -> solicitud_pago.id NOT NULL`
  - `uuid_fiscal varchar NOT NULL`
  - `xml_uri varchar NOT NULL`
  - `pdf_uri varchar NOT NULL`
  - `validado boolean NOT NULL DEFAULT false`
  - `fecha_validacion timestamp`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_cfdi_uuid`
- **Constraints**: `UNIQUE(uuid_fiscal)`

### Tabla: `conciliacion_pago`
- **Campos**
  - `id uuid PK`
  - `solicitud_pago_id uuid FK -> solicitud_pago.id NOT NULL`
  - `resultado varchar NOT NULL`
  - `detalle jsonb`
  - `fecha timestamp NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`

**Nota PagoEjecutado:** El evento `PagoEjecutado` corresponde al cambio de `status` en `solicitud_pago`. No existe entidad ni tabla adicional de pagos.

## 2.6 NormativaModule

### Tabla: `parametro_normativo`
- **Campos**
  - `id uuid PK`
  - `clave varchar NOT NULL`
  - `ejercicio int NOT NULL`
  - `valor varchar NOT NULL`
  - `tipo varchar NOT NULL`
  - `vigencia_inicio date`
  - `vigencia_fin date`
  - `config jsonb`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_param_clave`, `idx_param_ejercicio`
- **Constraints**: `UNIQUE(clave, ejercicio)`

### Tabla: `umbral_modalidad`
- **Campos**
  - `id uuid PK`
  - `ejercicio int NOT NULL`
  - `modalidad varchar NOT NULL`
  - `monto_min numeric(18,2) NOT NULL`
  - `monto_max numeric(18,2)`
  - `requiere_comite boolean NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_umbral_modalidad`

### Tabla: `regla_documento`
- **Campos**
  - `id uuid PK`
  - `modalidad varchar NOT NULL`
  - `etapa varchar NOT NULL`
  - `tipo_documento varchar NOT NULL`
  - `obligatorio boolean NOT NULL`
  - `condicion jsonb`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_regla_doc`
- **Constraints**: `UNIQUE(modalidad, etapa, tipo_documento)`

## 2.7 SeguridadAuditoriaModule

### Tabla: `usuario`
- **Campos**
  - `id uuid PK`
  - `usuario varchar NOT NULL`
  - `nombre varchar NOT NULL`
  - `email varchar`
  - `status varchar NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_usuario_usuario`
- **Constraints**: `UNIQUE(usuario)`

### Tabla: `rol`
- **Campos**
  - `id uuid PK`
  - `clave varchar NOT NULL`
  - `descripcion varchar`
  - `created_at timestamp NOT NULL`
  - `created_by uuid`
  - `audit_hash varchar NOT NULL`
- **Constraints**: `UNIQUE(clave)`

### Tabla: `usuario_rol`
- **Campos**
  - `id uuid PK`
  - `usuario_id uuid FK -> usuario.id NOT NULL`
  - `rol_id uuid FK -> rol.id NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid`
- **Constraints**: `UNIQUE(usuario_id, rol_id)`

### Tabla: `audit_log`
- **Campos**
  - `id uuid PK`
  - `entidad varchar NOT NULL`
  - `entidad_id uuid NOT NULL`
  - `accion varchar NOT NULL`
  - `actor_id uuid NOT NULL`
  - `before jsonb`
  - `after jsonb`
  - `fecha timestamp NOT NULL`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_audit_entidad`, `idx_audit_actor`

### Tabla: `alerta`
- **Campos**
  - `id uuid PK`
  - `expediente_id uuid FK -> expediente.id NOT NULL`
  - `tipo varchar NOT NULL`
  - `severidad varchar NOT NULL`
  - `motivo text NOT NULL`
  - `status varchar NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid NOT NULL`
  - `audit_hash varchar NOT NULL`

### Tabla: `evento`
- **Campos**
  - `id uuid PK`
  - `tipo varchar NOT NULL` (event_type)
  - `entidad varchar NOT NULL`
  - `entidad_id uuid NOT NULL`
  - `expediente_id uuid` (nullable)
  - `actor_id uuid NOT NULL`
  - `correlation_id uuid NOT NULL`
  - `causation_id uuid`
  - `schema_version varchar NOT NULL`
  - `event_version varchar NOT NULL`
  - `payload jsonb NOT NULL`
  - `status varchar NOT NULL`
  - `attempt_count int NOT NULL`
  - `next_retry_at timestamp`
  - `fecha timestamp NOT NULL`
  - `created_at timestamp NOT NULL`
  - `created_by uuid`
  - `audit_hash varchar NOT NULL`
- **Indices**: `idx_evento_tipo`, `idx_evento_status`
**Nota:** Los campos de envelope se almacenan como columnas en `evento`. El `payload` contiene solo datos de negocio.

---

**3. Relaciones entre tablas**

- **1-1**
  - `expediente` -> `requisicion` (UNIQUE en `requisicion.expediente_id`).
- **1-N**
  - `expediente` -> `procedimiento`, `expediente_documento`, `checklist_documental`, `solicitud_pago`, `alerta`, `audit_log`.
  - `procedimiento` -> `cotizacion`, `comparativo`, `contrato`.
  - `contrato` -> `bien`, `entrada_almacen`, `solicitud_pago`.
  - `presupuesto` -> `cdp`, `movimiento_presupuestal`.
- **N-N**
  - `usuario` <-> `rol` via `usuario_rol`.

```mermaid
erDiagram
    expediente ||--|| requisicion : inicia
    expediente ||--o{ procedimiento : rige
    expediente ||--o{ expediente_documento : integra
    expediente ||--o{ checklist_documental : valida
    expediente ||--o{ solicitud_pago : soporta
    expediente ||--o{ alerta : genera

    documento ||--o{ expediente_documento : adjunta

    procedimiento ||--o{ cotizacion : recibe
    procedimiento ||--o{ comparativo : consolida
    procedimiento ||--o{ contrato : formaliza

    proveedor ||--o{ cotizacion : emite
    proveedor ||--o{ contrato : firma

    contrato ||--o{ bien : origina
    contrato ||--o{ entrada_almacen : habilita
    contrato ||--o{ solicitud_pago : respalda

    bien ||--o{ movimiento_inventario : registra
    bien ||--o{ resguardo : asigna

    presupuesto ||--o{ cdp : reserva
    presupuesto ||--o{ movimiento_presupuestal : registra

    usuario ||--o{ usuario_rol : asigna
    rol ||--o{ usuario_rol : asigna

    expediente ||--o{ audit_log : audita
    expediente ||--o{ evento : notifica
```

**Relaciones obligatorias vs opcionales**
- Obligatoria: `contrato.procedimiento_id`, `contrato.expediente_id`, `entrada_almacen.contrato_id`, `solicitud_pago.expediente_id`, `cdp.expediente_id`.
- Opcional: `cotizacion.documento_id`, `movimiento_inventario.almacen_origen_id`, `movimiento_inventario.almacen_destino_id`.

---

**4. Reglas de integridad clave**

| Regla | Implementacion fisica |
| --- | --- |
| No pago sin expediente completo | **Trigger** en `solicitud_pago` valida `checklist_documental.cumplido = true` para etapa pago. Si no cumple -> error. |
| No entrada sin contrato | **FK NOT NULL** en `entrada_almacen.contrato_id` + **trigger** que valida `contrato.status = 'active'`. |
| No contrato sin CDP | **Trigger** en `contrato` valida existencia de `cdp` vigente asociado a `expediente_id`. |
| No resguardo sin activo | **FK NOT NULL** en `resguardo.bien_id` + **trigger** valida `bien.tipo_bien = 'patrimonial'` y `bien.estado = 'en_almacen'`. |
| No duplicidad de documentos por tipo/modalidad | **UNIQUE(expediente_id, modalidad, etapa, tipo_documento)** en `expediente_documento`. |
| No CFDI duplicado | **UNIQUE(uuid_fiscal)** en `cfdi`. |

**Justificacion:** Las reglas transversales y bloqueantes (RN-42, RN-54, RN-56, RN-57) requieren triggers o validacion de aplicacion porque involucran multiples tablas y estados. Se prioriza integridad en BD para evitar bypass por integraciones externas.

---

**Nota final:** Este modelo fisico refleja estrictamente la linea base v1.0, sin alteraciones de reglas ni flujo.
