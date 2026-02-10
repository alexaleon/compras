# Roadmap Tecnico Oficial y Bootstrap Minimo Viable (Baseline v1.0)

**Base:** Linea base documental v1.0 y arquitectura aprobada.

**Objetivo:** Iniciar desarrollo ordenado, sin desvio de alcance ni ruptura de RN/RF.

---

## 1. Roadmap tecnico por fases

### Fase 0: Preparacion
- **Objetivo:** Asegurar condiciones de arranque, control de versiones, ambientes y reglas de gobierno.
- **Modulos incluidos:** Seguridad/Auditoria (solo estructura), Normativa (solo lectura), Expediente (solo estructura).
- **Entregables tecnicos:**
  - Repositorio bootstrap con estructura oficial.
  - Linea base documentada y versionada.
  - Politicas de ramas y commits.
  - Esqueleto de modulos (sin logica de negocio).
- **Criterios de salida (DoD):**
  - Estructura aprobada por PMO/contraloria.
  - Baseline v1.0 referenciada en README del repo.

### Fase 1: Nucleo
- **Objetivo:** Control documental y suficiencia presupuestal operando con auditoria.
- **Modulos incluidos:** Expediente, Presupuesto, Normativa, Seguridad/Auditoria.
- **Entregables tecnicos:**
  - Modelo de datos fisico implementado para modulos nucleo.
  - Contratos basicos entre modulos (Expediente/Presupuesto/Normativa).
  - Eventos: ExpedienteCreado, DocumentoCargado, CDPReservado.
  - Bitacora audit_log operando.
- **Criterios de salida (DoD):**
  - Se puede crear expediente, adjuntar documento y reservar CDP con auditoria.
  - Reglas RN-03, RN-12, RN-42 activas.

### Fase 2: Procurement
- **Objetivo:** Procedimiento de contratacion controlado por modalidad.
- **Modulos incluidos:** Procurement + integracion con Expediente/Presupuesto/Normativa.
- **Entregables tecnicos:**
  - Procedimiento y contratos basicos.
  - Validacion de modalidad y requisitos documentales por etapa.
  - Eventos: ModalidadDeterminada, FalloEmitido, ContratoFirmado.
- **Criterios de salida (DoD):**
  - Flujo legal de adquisicion completo sin pago.
  - Checklist documental bloqueante por modalidad.

### Fase 3: Inventario
- **Objetivo:** Control de entradas, movimientos y resguardos.
- **Modulos incluidos:** Inventario + integracion con Procurement/Expediente.
- **Entregables tecnicos:**
  - Registro de entradas y movimientos.
  - Resguardos patrimoniales.
  - Eventos: EntradaRegistrada, ResguardoCreado.
- **Criterios de salida (DoD):**
  - No hay entrada sin contrato.
  - Resguardo obligatorio para bienes patrimoniales.

### Fase 4: Pagos
- **Objetivo:** Validacion de expediente completo y CFDI antes de pago.
- **Modulos incluidos:** Pagos + integracion con Expediente/Presupuesto.
- **Entregables tecnicos:**
  - Solicitud de pago y validacion de CFDI.
  - Bloqueo por expediente incompleto.
  - Eventos: PagoSolicitado, CFDIValidado, PagoBloqueado, PagoEjecutado.
- **Criterios de salida (DoD):**
  - No se ejecuta pago sin expediente completo.
  - Auditoria de validaciones y bloqueos.

### Fase 5: Integraciones
- **Objetivo:** Integraciones externas y transparencia.
- **Modulos incluidos:** Conectores con contabilidad, transparencia y facturacion.
- **Entregables tecnicos:**
  - Conectores de intercambio de datos.
  - Publicacion de informacion conforme a normativa.
- **Criterios de salida (DoD):**
  - Interfaces externas documentadas y auditadas.
  - Sin duplicidad de captura.

---

## 2. Bootstrap del repositorio

**Estructura inicial (alto nivel):**
- `/docs/baseline_v1/` (linea base oficial)
- `/core/` (backend, frontend, database)
- `/tools/` (scripts internos)
- `/infra/` (configuracion de despliegue y ambientes)
- `/tests/` (pruebas de regresion y auditoria)

**Convenciones:**
- Documentacion no se edita fuera de `baseline_v1`.
- Cambios nuevos entran en `/docs/propuestas/` (si aplica) y pasan por control.

**Versionado:**
- Tags por fase: `v1.0-f0`, `v1.0-f1`, etc.

**Ramas:**
- `main`: linea base estable.
- `develop`: desarrollo activo.
- `release/*`: liberaciones por fase.

**Politica de commits:**
- Commits pequenos, trazables y con referencia a RN/RF.
- Mensajes: `RN-XX: descripcion corta` o `RF-XX: descripcion corta`.

---

## 3. Bootstrap del backend

**Modulos iniciales:**
- ExpedienteModule
- PresupuestoModule
- NormativaModule
- SeguridadAuditoriaModule

**Contratos a implementar primero:**
- `ExpedienteService.createExpediente`
- `ExpedienteService.attachDocumento`
- `ExpedienteService.isComplete`
- `PresupuestoService.reserveCDP`
- `NormativaService.getParametro`
- `SeguridadService.validarSegregacion`
- `AuditoriaService.registrarAccion`

**Eventos iniciales:**
- ExpedienteCreado
- DocumentoCargado
- CDPReservado

**Migraciones minimas:**
- Tablas: expediente, documento, expediente_documento, checklist_documental
- Tablas: presupuesto, partida, cdp, movimiento_presupuestal
- Tablas: usuario, rol, usuario_rol, audit_log, alerta, evento

---

## 4. Riesgos tecnicos iniciales

| Riesgo | Mitigacion | Senal temprana |
| --- | --- | --- |
| Deriva de reglas RN/RF | Bloqueo de cambios sin CR formal | Cambios sin referencia a RN/RF |
| Ambiguedad en normativa anual | Capa normativa obligatoria y versionada | Parametros hardcoded en codigo |
| Bypass de auditoria | AuditLog obligatorio en transiciones | Eventos sin audit_log asociado |
| Acoplamiento entre modulos | Contratos estrictos y pruebas de integracion | Llamadas directas entre modulos |
| Sobrecarga inicial | Faseo tecnico estricto | Intento de implementar todo en Fase 1 |

---

## 5. Preparacion para proveedor (si aplica)

**Se entrega:**
- Linea base documental v1.0.
- Arquitectura tecnica, modelo de datos, contratos entre modulos.
- Matriz de seguridad y eventos.

**No se entrega:**
- Codigo fuente en desarrollo.
- Acceso directo a BD productiva.

**Validacion de entregables:**
- Checklist por fase con RN/RF asociados.
- Evidencias de cumplimiento en audit_log y eventos.

**Prevencion de vendor lock-in:**
- Contratos y eventos definidos por el cliente.
- Datos en PostgreSQL con exportacion estandar.
- Documentacion de procesos obligatoria en cada entrega.

---

**Nota final:** Este roadmap y bootstrap garantizan un inicio controlado, defendible y alineado a la baseline v1.0.
