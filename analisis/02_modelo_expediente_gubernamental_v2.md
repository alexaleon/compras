# 📂 02. Modelo de Expediente Gubernamental (Expediente Único) - v2

El **Expediente Único** es la entidad central para la auditoría y trazabilidad. A diferencia de un sistema comercial donde la "Orden de Compra" es el centro, en Contrataciones Públicas el centro es el **Procedimiento/Expediente**, que agrupa toda la evidencia desde la planeación hasta el pago y cierre.

---

## 1. Reglas de Vida del Expediente (Lifecycle)

El expediente es el "alma" administrativa del proceso. Estas reglas garantizan su utilidad para auditoría:

### A. Supremacía sobre el Contrato

* El Contrato es solo *una parte* del Expediente. El Expediente nace **antes** (Planeación) y muere **después** (Auditoría/Cierre) del contrato.
* **Regla**: `Expediente.status != 'CLOSED'` hasta que `Contrato.status == 'LIQUIDATED'` Y `Garantias.status == 'RELEASED'`.

### B. Inmutabilidad y Persistencia

* **No Eliminación**: Un expediente, una vez creado y con folio asignado (ej. `EXP-2024-005`), **NO** se puede eliminar de la base de datos bajo ninguna circunstancia.
* **Cancelación**: Si el procedimiento se cancela, el Expediente cambia a estado `CANCELLED` pero preserva todos los documentos cargados hasta ese momento como evidencia de la cancelación.

### C. Fuente Única de Verdad (SSOT)

* Para efectos de Auditoría, **solo vale lo que está en el Expediente**.
* Correos electrónicos, whatsapps o papeles en escritorios no existen.
* **Regla**: El sistema debe bloquear cualquier pago si el documento soporte (ej. Factura, Acta E-R) no está cargado e indexado en el Expediente Digital.

---

## 2. Estructura del Expediente

El Expediente no es un solo documento, es un **contenedor lógico** que agrupa:

### A. Fase Planeación

1. **Requisición Firmada**: Solicitud del área usuaria.
2. **Suficiencia Presupuestal (CDP)**: Garantía de fondos.
3. **Investigación de Mercado**: Cotizaciones previas (mínimo 3).
4. **Dictamen de Procedencia**: Justificación de la modalidad (Licitación vs Adjudicación Directa).

### B. Fase Contratación (Licitación/Adjudicación)

5. **Bases / Convocatoria**: Reglas del juego.
2. **Actas**: Junta de Aclaraciones, Presentación de Propuestas, Fallo.
3. **Propuestas**: Técnica y Económica de los participantes.
4. **Contrato / Pedido**: Instrumento jurídico formalizado.
5. **Garantías**: Fianzas de cumplimiento y vicios ocultos.

### C. Fase Ejecución

10. **Acta Entrega-Recepción**: Evidencia de que el bien/servicio se recibió a satisfacción.
2. **Entrada a Almacén**: Nota de entrada al inventario (si aplica).
3. **Factura (CFDI)**: Y validación fiscal (SAT).
4. **CLC / Póliza de Cheque**: Evidencia del pago (Egreso).

---

## 3. Matriz de Documentos Obligatorios (Checklist)

El sistema debe validar la **completitud del expediente** antes de permitir ciertos pasos críticos (como el Pago).

| Documento | Adjudicación Directa | Invitación a 3 | Licitación Pública | Bloqueo Sistema |
|-----------|----------------------|----------------|--------------------|-----------------|
| Requisición + CDP | SI | SI | SI | Impide publicar Contrato |
| Cotizaciones (Estudio) | SI (1-3) | SI (3) | SI (Estudio) | Impide publicar Contrato |
| Convocatoria / Bases | NO | SI (Invitación) | SI (Pública) | - |
| Actas de Junta/Apertura | NO | SI | SI | Impide emitir Fallo |
| Fallo / Dictamen | SI (Dictamen) | SI (Fallo) | SI (Fallo) | Impide crear Contrato |
| Contrato Firmado | SI | SI | SI | Impide Entrada Almacén |
| Fianza Cumplimiento | Opcional (según monto) | SI | SI | Impide Trámite Pago |
| Alta Almacén / Acta E-R | SI | SI | SI | Impide Trámite Pago |
| Factura Validada | SI | SI | SI | Impide Trámite Pago |

---

## 4. Validaciones de Integridad (Lógica Dura)

1. **Bloqueo de Pago (No Pay without File)**:
    * *Regla*: Si `Expediente.getMissingDocuments().length > 0`, la API de Pagos rechaza la transacción.
    * *Excepción*: Solo el perfil `AUDITOR` con permiso `SEGURIDAD.OVERRIDE` puede autorizar una excepción temporal ("Pago por Instrucción Superior"), quedando registrado irrevocablemente en bitácora.

2. **Cadena de Dependencia**:
    * **NO Contrato** sin Suficiencia Presupuestal.
    * **NO Inventario** (Entrada) sin Contrato Firmado.
    * **NO Pago** sin Inventario (Entrada/Acta E-R).

3. **Versión Única Pública**:
    * Los ciudadanos ven la última versión aprobada de los documentos públicos.
    * Los auditores ven el historial completo de versiones (borradores, correcciones).

---

## 5. Implementación en Sistema

* **Módulo**: `GestorDocumentalModule`
* **Almacenamiento**: S3 / MinIO (compatible con API S3).
* **Base de Datos**: Tabla `expedientes`, `documentos_expediente`, `tipos_documento`.
