# Manual de Proceso: Recepcion de Bienes y Servicios

**Nombre del Proceso**: Recepcion de Bienes y Servicios

**Objetivo**: Verificar la entrega conforme a contrato u orden, documentar la conformidad y habilitar el registro en inventario.

**Alcance**: Aplica a bienes y servicios adquiridos por cualquier modalidad de contratacion.

**Fundamento Legal**:
Ley federal: Ley de Adquisiciones, Arrendamientos y Servicios del Sector Publico y su Reglamento.
Ley estatal: Ley estatal de adquisiciones, arrendamientos y servicios del sector publico vigente.
Manual Administrativo: Manual administrativo interno en materia de adquisiciones y control patrimonial.
CNUDMI/UNCITRAL: Ley Modelo de la CNUDMI/UNCITRAL sobre Contratacion Publica como referencia de buenas practicas.

**Actores Involucrados**:
- Almacen o unidad receptora.
- Area tecnica usuaria.
- Area de compras.
- Control patrimonial.
- Proveedor.

**Entradas del Proceso**:
- Contrato u orden formalizada.
- Aviso de entrega del proveedor.
- Especificaciones tecnicas.
- Documentacion de soporte.

**Salidas del Proceso**:
- Acta de recepcion o conformidad.
- Registro de no conformidades.
- Habilitacion para registro en inventario.

**Flujo General del Proceso**:
1. Se agenda y prepara la recepcion.
2. Se verifica cantidad, calidad y especificaciones.
3. Se valida documentacion del proveedor.
4. Se documenta conformidad o incidencias.
5. Se emite acta de recepcion.
6. Se notifica a inventario y control patrimonial.

**Reglas de Negocio**:
- La recepcion debe ser documentada.
- Bienes sensibles requieren doble verificacion.
- Recepciones parciales deben quedar trazadas.
- No conformidades deben generar acciones correctivas.

**Parametros Configurables**:
Los parametros se administran en `docs/08_capa_configuracion_normativa.md`.

| Nombre del parametro | Descripcion | Ejemplo |
| --- | --- | --- |
| criterio_aceptacion | Reglas de aceptacion del bien o servicio | conformidad tecnica |
| plazo_revision | Ventana para verificar la recepcion | plazo corto |
| nivel_muestreo | Metodo de inspeccion aplicable | muestreo dirigido |
| doble_verificacion | Requerimiento para bienes sensibles | control reforzado |
| tolerancia_recepcion | Margen permitido en recepciones parciales | tolerancia baja |

**Documentos Obligatorios**:
- Acta de recepcion o conformidad.
- Reporte de inspeccion.
- Evidencia documental o fotografica.
- Notas de entrega o remision.

**Controles Antifraude**:
- Segregacion entre recepcion y autorizacion.
- Evidencia documental obligatoria.
- Registro de incidencias y rechazos.

**Eventos de Auditoria**:
- Aviso de entrega.
- Recepcion y verificacion.
- Emision de acta.
- Registro de no conformidad.

**Escenarios Especiales**:
- Entrega parcial o diferida.
- Recepcion en situacion de urgencia.
- Bienes sensibles o reservados.

**Relacion con otros procesos**:
- Contratacion y Formalizacion.
- Registro en Inventario.

