# Manual de Proceso: Asignacion y Resguardo

**Nombre del Proceso**: Asignacion y Resguardo

**Objetivo**: Asignar bienes patrimoniales a personas o areas con resguardo documentado y responsabilidad definida.

**Alcance**: Aplica a bienes patrimoniales y sensibles registrados en inventario.

**Fundamento Legal**:
Ley federal: Ley General de Bienes Nacionales o normativa patrimonial equivalente aplicable.
Ley estatal: Ley estatal de bienes patrimoniales o normativa equivalente vigente.
Manual Administrativo: Manual administrativo interno en materia de control patrimonial y resguardos.
CNUDMI/UNCITRAL: Referencias de buenas practicas de gestion de activos publicos, cuando aplique.

**Actores Involucrados**:
- Control patrimonial.
- Area usuaria.
- Persona responsable.
- Almacen.

**Entradas del Proceso**:
- Registro de bien en inventario.
- Solicitud de asignacion.
- Autorizacion correspondiente.
- Documento de resguardo.

**Salidas del Proceso**:
- Resguardo firmado.
- Actualizacion del estado del bien.
- Registro de responsabilidad.

**Flujo General del Proceso**:
1. Se recibe solicitud de asignacion.
2. Se valida disponibilidad y autorizacion.
3. Se genera el documento de resguardo.
4. Se entrega el bien y se firma.
5. Se actualiza el estado y Kardex.

**Reglas de Negocio**:
- Ninguna asignacion sin resguardo firmado.
- Un bien tiene un responsable vigente.
- Transferencias requieren autorizacion.
- Bien sensible requiere doble validacion.

**Parametros Configurables**:
Los parametros se administran en `docs/08_capa_configuracion_normativa.md`.

| Nombre del parametro | Descripcion | Ejemplo |
| --- | --- | --- |
| vigencia_resguardo | Periodo de vigencia del resguardo | vigencia anual |
| nivel_autorizacion | Autoridad requerida para asignar | nivel directivo |
| evidencia_obligatoria | Evidencia requerida para entrega | evidencia fotografica |
| politica_transferencia | Reglas para transferir responsable | autorizacion previa |
| doble_validacion | Regla para bienes sensibles | control reforzado |

**Documentos Obligatorios**:
- Resguardo firmado.
- Acta de entrega.
- Oficio de asignacion, si aplica.
- Evidencias asociadas.

**Controles Antifraude**:
- Segregacion entre autorizacion y entrega.
- Evidencia obligatoria de entrega.
- Alertas por reasignaciones frecuentes.

**Eventos de Auditoria**:
- Creacion de resguardo.
- Firma de entrega.
- Transferencia o devolucion.
- Cambio de responsable.

**Escenarios Especiales**:
- Asignacion urgente por operacion critica.
- Responsable ausente o sustitucion temporal.
- Bien sensible en custodia especial.

**Relacion con otros procesos**:
- Registro en Inventario.
- Movimientos y Kardex.
- Baja, Destino Final o Siniestro.

