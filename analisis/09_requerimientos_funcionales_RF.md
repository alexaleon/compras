# 📋 09. Requerimientos Funcionales (RF) - Sistema Unificado de Abastecimiento

Este documento formaliza las reglas de negocio y procesos definidos en el análisis TO-BE, traduciéndolos en **Requerimientos Funcionales (RF)** específicos, medibles y auditables para el desarrollo del sistema.

---

## 🔹 Módulo 1: Gestión Presupuestal

Este módulo es la base del control financiero. Ningún proceso de gasto puede iniciar sin suficiencia validada aquí.

### RF-PRE-01: Carga de Presupuesto Aprobado (Decreto)

* **Actor**: Director de Presupuesto.
* **Precondiciones**: El Decreto de Egresos ha sido aprobado y el archivo CSV/Excel está listo con la estructura programática oficial.
* **Flujo Normal**:
    1. El actor sube el archivo de presupuesto inicial.
    2. El sistema valida que cada línea corresponda a una Partida (COG) y Fuente de Financiamiento válidas.
    3. El sistema carga los montos iniciales en el estado `APROBADO`.
* **Validaciones**: Estructura de cuentas contables (`RN-PRE-02`).
* **Bloqueo**: Si el archivo contiene partidas inexistentes, rechazar la carga completa.
* **Eventos**: `PRESUPUESTO_CARGADO` (Bitácora con hash del archivo).
* **Resultado**: El presupuesto está disponible para ser ejercido.

### RF-PRE-02: Validación de Suficiencia y Reserva (CDP)

* **Actor**: Sistema (Automático) / Usuario Solicitante.
* **Precondiciones**: Existe una Requisición en estado "Por Autorizar".
* **Flujo Normal**:
    1. El sistema agrupa los montos de la Requisición por Partida Presupuestal.
    2. Consulta el `Saldo Disponible` de cada partida.
    3. Si hay saldo, genera un folio de **CDP (Certificado de Disponibilidad Presupuestal)** y cambia el estado del monto a `PRE-COMPROMETIDO`.
* **Validaciones**: `RN-PRE-01` (No contrato sin suficiencia).
* **Bloqueo**: **[CRÍTICO]** Si `Saldo < Monto Requerido`, el sistema **NUNCA** permite avanzar. Muestra error: "Insuficiencia en partida X".
* **Eventos**: `RESERVA_GENERADA` (Folio CDP).
* **Resultado**: La requisición tiene fondos apartados y puede pasar a Compras.

### RF-PRE-03: Compromiso Presupuestal Definitivo

* **Actor**: Sistema (Trigger al firmar Contrato).
* **Precondiciones**: Contrato firmado y CDP previo.
* **Flujo Normal**:
    1. El sistema libera la reserva del CDP (monto estimado).
    2. El sistema registra el monto exacto del contrato como `COMPROMETIDO`.
    3. Ajusta el saldo disponible real.
* **Validaciones**: `RN-PRE-03` (Momentos Contables).
* **Eventos**: `PRESUPUESTO_COMPROMETIDO`.
* **Resultado**: El compromiso legal se refleja en la contabilidad.

---

## 🔹 Módulo 2: Requisiciones y Planeación

Interfaz para que las áreas operativas soliciten bienes/servicios.

### RF-REQ-01: Creación de Requisición Estructurada

* **Actor**: Usuario Operativo (Solicitante).
* **Precondiciones**: Usuario activo en el sistema.
* **Flujo Normal**:
    1. Actor selecciona "Nueva Requisición".
    2. Agrega ítems buscando únicamente en el **Catálogo Único de Bienes**.
    3. Define cantidades y justificación.
* **Validaciones**:
  * `RN-CON-01`: Todos los ítems deben compartir familia CPV (4 dígitos).
  * `RN-PRE-02`: Cada ítem debe tener partida presupuestal asociada.
* **Bloqueo**: Impedir guardar si hay mezcla de familias CPV incompatibles.
* **Eventos**: `REQ_CREATED`.
* **Resultado**: Requisición en estado `BORRADOR`.

### RF-REQ-02: Flujo de Aprobación Jerárquica

* **Actor**: Jefe de Área / Director.
* **Precondiciones**: Requisición en estado `PENDING_APPROVAL`.
* **Flujo Normal**:
    1. Actor recibe notificación.
    2. Revisa detalle y presiona "Autorizar".
    3. Sistema solicita firma electrónica (o contraseña segura).
* **Validaciones**: `RN-GEN-04` (Segregación: El aprobador NO puede ser el mismo usuario que el solicitante).
* **Bloqueo**: Si `User(Solicitante) == User(Aprobador)`, mostrar error de permisos.
* **Eventos**: `REQ_APPROVED`.
* **Resultado**: Requisición lista para validación presupuestal.

---

## 🔹 Módulo 3: Licitaciones y Contratos

Gestión del procedimiento de contratación (Procurement).

### RF-CON-01: Determinación Automática de Modalidad

* **Actor**: Comprador / Sistema.
* **Precondiciones**: Requisición con CDP aprobado.
* **Flujo Normal**:
    1. Comprador inicia proceso de compra.
    2. Sistema calcula el monto total estimado.
    3. Sistema consulta `configuracion_normativa` (Tabla Umbrales UMA).
    4. Sistema pre-selecciona: "Adjudicación Directa", "Invitación a 3" o "Licitación Pública".
* **Validaciones**: `RN-GEN-02` (Umbrales UMA).
* **Resultado**: Procedimiento creado con la modalidad legalmente correcta.

### RF-CON-02: Control de Plazos de Ley

* **Actor**: Sistema.
* **Precondiciones**: Publicación de Convocatoria.
* **Flujo Normal**:
    1. Al intentar publicar, el sistema calcula `Días = Fecha_Fallo - Fecha_Publicacion`.
    2. Compara contra parámetro `DEADLINE_LIC_NAC` (ej. 15 días).
* **Validaciones**: `RN-CON-02`.
* **Bloqueo**: Si los días son menores al mínimo legal, impedir publicación.
* **Resultado**: Cronograma legalmente válido.

### RF-CON-03: Evaluación de Propuestas (Sobres Cerrados)

* **Actor**: Comité de Compras.
* **Precondiciones**: Ofertas recibidas.
* **Flujo Normal**:
    1. Comité evalúa propuestas **Técnicas**.
    2. Registra resultado: `APROBADO` o `RECHAZADO`.
    3. Solo para las `APROBADAS`, el sistema habilita el botón "Abrir Económica".
* **Validaciones**: `RN-CON-04` (Descalificación Técnica).
* **Bloqueo**: Impedir acceso a montos económicos de proveedores rechazados técnicamente.
* **Eventos**: `SOBRE_ECONOMICO_ABIERTO`.
* **Resultado**: Cuadro comparativo generado solo con proveedores válidos.

---

## 🔹 Módulo 4: Expediente Digital

El repositorio legal y de auditoría.

### RF-EXP-01: Integración Automática del Expediente

* **Actor**: Sistema.
* **Precondiciones**: Creación de cualquier documento del flujo (Bases, Acta, Fallo).
* **Flujo Normal**:
    1. Al generarse o subirse un documento, el sistema lo asocia al `ExpedienteID`.
    2. Calcula Hash SHA-256 del archivo.
    3. Verifica si el documento es requisito para la etapa actual.
* **Validaciones**: Integridad de archivo y virus scan.
* **Resultado**: Documento indexado e inmutable.

### RF-EXP-02: Publicidad de Información (Transparencia)

* **Actor**: Sistema (Job Automático).
* **Precondiciones**: Documento cargado marcado como `es_publico = true`.
* **Flujo Normal**:
    1. Detectar documento público nuevo.
    2. Publicar metadata y URL en el Portal de Transparencia (API pública).
* **Validaciones**: `RN-EXP-02`.
* **Resultado**: Cumplimiento de obligaciones de transparencia en tiempo real.

---

## 🔹 Módulo 5: Almacén e Inventarios

Control de entradas y distinción Patrimonial.

### RF-INV-01: Recepción contra Contrato (Blind Receiving)

* **Actor**: Almacenista.
* **Precondiciones**: Contrato activo y mercancía física en puerta.
* **Flujo Normal**:
    1. Actor escanea/ingresa folio de Contrato.
    2. Sistema muestra partidas pendientes de entrega.
    3. Actor ingresa cantidad recibida.
* **Validaciones**:
  * `RN-INV-01`: No recibir sin contrato.
  * Cantidad recibida <= Cantidad pendiente (con % tolerancia configurada).
* **Bloqueo**: Rechazar entrada si excede la cantidad contratada.
* **Eventos**: `ENTRADA_ALMACEN_CREADA`.
* **Resultado**: Movimiento de entrada registrado; stock actualizado o activo en tránsito.

### RF-INV-02: Alta y Etiquetado de Activo Fijo

* **Actor**: Control Patrimonial.
* **Precondiciones**: Entrada de almacén de un bien Capítulo 5000 (Instrumental).
* **Flujo Normal**:
    1. Sistema detecta que el bien es Inventariable.
    2. Solicita captura de: Serie, Marca, Modelo.
    3. Genera `Numero Inventario` único.
    4. Imprime etiqueta QR.
* **Validaciones**: `RN-INV-02`.
* **Bloqueo**: No permitir cerrar la entrada si faltan números de serie.
* **Resultado**: Bien individualizado en el padrón de activos.

### RF-INV-03: Asignación de Resguardo

* **Actor**: Control Patrimonial.
* **Precondiciones**: Activo Fijo en estatus `EN_ALMACEN`.
* **Flujo Normal**:
    1. Seleccionar Activo.
    2. Seleccionar Empleado (desde catálogo RH).
    3. Generar "Vale de Resguardo".
    4. Cargar Vale firmado.
* **Validaciones**: `RN-INV-03` (Unicidad de resguardo).
* **Resultado**: Activo cambia de estado a `ASIGNADO`, responsabilidad transferida al empleado.

---

## 🔹 Módulo 6: Cuentas por Pagar

El último paso de control antes de la salida de dinero.

### RF-PAY-01: Validación Integral para Trámite de Pago

* **Actor**: Analista Financiero.
* **Precondiciones**: Solicitud de pago de factura.
* **Flujo Normal**:
    1. Actor selecciona Factura a pagar.
    2. Sistema ejecuta **Checklist de Integridad del Expediente** (`RN-EXP-01`).
        * ¿Existe Contrato? SI.
        * ¿Existe Fianza (si aplica)? SI.
        * ¿Existe Entrada Almacén / Acta E-R firmada? SI.
        * ¿Existe Factura Validada (SAT)? SI.
    3. Si todo es OK, permite generar la Póliza de Egreso.
* **Bloqueo**: **[CRÍTICO]** Si falta CUALQUIER documento obligatorio, el botón de "Gestionar Pago" se deshabilita.
* **Validaciones**: `RN-EXP-01`.
* **Resultado**: Póliza generada y presupuesto ejercido.

---

## 🔹 Módulo 7: Administración y Configuración

### RF-ADM-01: Gestión de Parámetros Normativos

* **Actor**: Administrador Funcional (Normatividad).
* **Precondiciones**: Rol con permiso `CONFIG_NORMATIVA`.
* **Flujo Normal**:
    1. Acceder a Panel de Configuración.
    2. Actualizar valores de UMA, Año Fiscal, o umbrales de actuación.
* **Validaciones**: Registrar usuario, fecha y valor anterior/nuevo.
* **Eventos**: `CONFIG_CHANGE` (Auditoría).
* **Resultado**: El sistema actualiza sus cálculos globales inmediantamente.

---

## 🔹 Módulo 8: Auditoría y Control

### RF-AUD-01: Consulta de Bitácora (Audit Log)

* **Actor**: Auditor Interno.
* **Precondiciones**: Rol de Solo Lectura.
* **Flujo Normal**:
    1. Entrar a visor de Auditoría.
    2. Filtrar por Expediente, Usuario o Fecha.
    3. Ver historial cronológico inmutable de acciones.
* **Validaciones**: `RN-GEN-03`.
* **Resultado**: Trazabilidad completa de operaciones.
