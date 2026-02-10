# 📋 08. Pre-Requerimientos Funcionales por Módulo

Este documento traduce las Reglas de Negocio (RN) y modelos definidos en una estructura orientada a **Módulos de Desarrollo**. Sirve como puente directo para la creación de Historias de Usuario y Tickets de JIRA.

---

## 🔹 Módulo 1: Gestión Presupuestal (Finance)

**Reglas Relacionadas**: `RN-GEN-01`, `RN-PRE-01`, `RN-PRE-02`, `RN-PRE-03`.

### Requerimientos Funcionales

1. **Carga de Presupuesto (Decreto)**
    * El sistema debe permitir cargar el presupuesto aprobado anual (Excel/CSV) validando estructura programática (Partidas).
2. **Validación de Suficiencia (CDP)**
    * Al crear una Requisición, el sistema debe consultar el saldo disponible de la partida.
    * **CRÍTICO**: Si `saldo < monto`, debe bloquear la operación (RN-PRE-01).
3. **Compromiso Presupuestal**
    * Al aprobarse un Contrato, el sistema debe mover el monto de "Pre-Comprometido" a "Comprometido".

---

## 🔹 Módulo 2: Requisiciones y Planeación

**Reglas Relacionadas**: `RN-GEN-04`, `RN-CON-01`.

### Requerimientos Funcionales

1. **Creación de Requisición**
    * El usuario debe seleccionar ítems del Catálogo Único.
    * **Validación**: Todos los ítems deben tener la misma familia CPV (RN-CON-01).
2. **Flujo de Aprobación**
    * Implementar workflow configurable (Jefe Depto -> Director -> Presupuesto).
    * **Segregación**: El usuario que crea NO puede ser quien aprueba finalmente (RN-GEN-04).

---

## 🔹 Módulo 3: Licitaciones y Contratos (Procurement)

**Reglas Relacionadas**: `RN-GEN-02`, `RN-CON-02`, `RN-CON-03`, `RN-CON-04`.

### Requerimientos Funcionales

1. **Determinación de Modalidad**
    * El sistema debe sugerir la modalidad (Directa/Invitación/Pública) basándose en el monto total y la configuración de UMA vigente (RN-GEN-02).
2. **Control de Plazos**
    * Al publicar una convocatoria, validar que la fecha de fallo cumpla los días mínimos de ley (RN-CON-02).
3. **Evaluación de Ofertas**
    * Permitir carga de propuestas Técnicas y Económicas.
    * Bloquear apertura de propuesta Económica si la Técnica fue rechazada (RN-CON-04).
4. **Expediente Digital**
    * Cada paso del flujo debe exigir la carga de los documentos obligatorios (Bases, Actas, Fallo) antes de avanzar.

---

## 🔹 Módulo 4: Almacén e Inventarios (Assets)

**Reglas Relacionadas**: `RN-INV-01`, `RN-INV-02`, `RN-INV-03`.

### Requerimientos Funcionales

1. **Recepción de Bienes**
    * Solo permitir entradas referenciando una Orden de Compra/Contrato válido (RN-INV-01).
    * Validar que la cantidad recibida no exceda la contratada.
2. **Distinción Consumo vs Activo**
    * Si el ítem es Capítulo 5000 (Instrumental), forzar flujo de "Alta de Activo Fijo".
    * Si es Capítulo 2000 (Consumible), ingresar a stock general.
3. **Alta Patrimonial**
    * Generar Número de Inventario y Etiqueta QR para cada activo individual (RN-INV-02).
4. **Resguardo Digital**
    * Permitir asignar un activo a un empleado. Generar PDF de resguardo para firma (RN-INV-03).

---

## 🔹 Módulo 5: Cuentas por Pagar (Payments)

**Reglas Relacionadas**: `RN-EXP-01`.

### Requerimientos Funcionales

1. **Validación de Expediente para Pago**
    * Antes de generar la Póliza de Cheque/Transferencia, ejecutar el "Checklist de Integridad" (RN-EXP-01).
    * Si faltan documentos (Fianza, Factura, Entrada), bloquear el pago.
2. **Registro del Gasto (Devengado)**
    * Al validar la Factura y la Entrada, registrar el momento contable "Devengado" en el presupuesto.

---

## 🔹 Módulo 6: Administración y Configuración

**Reglas Relacionadas**: `RN-GEN-03`.

### Requerimientos Funcionales

1. **Panel Normativo**
    * Interfaz para editar valores UMA, IVAs y Rangos de Montos (Solo rol Normativo).
2. **Bitácora de Auditoría**
    * Registrar todos los cambios de estado y ediciones de configuración (RN-GEN-03).
    * Vista de solo lectura para auditores.
