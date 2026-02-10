# Manual de Proceso: Planeacion de Necesidades

**Nombre del Proceso**: Planeacion de Necesidades

**Objetivo**: Identificar, justificar y priorizar necesidades de bienes y servicios con trazabilidad, separacion de funciones y alineacion presupuestal.

**Alcance**: Aplica a todas las unidades administrativas y areas usuarias para bienes consumibles, patrimoniales y sensibles.

**Fundamento Legal**:
Ley federal: Ley de Adquisiciones, Arrendamientos y Servicios del Sector Publico y su Reglamento.
Ley estatal: Ley estatal de adquisiciones, arrendamientos y servicios del sector publico vigente.
Manual Administrativo: Manual administrativo interno en materia de adquisiciones y control patrimonial.
CNUDMI/UNCITRAL: Ley Modelo de la CNUDMI/UNCITRAL sobre Contratacion Publica como referencia de buenas practicas.

**Actores Involucrados**:
- Area solicitante.
- Unidad administrativa.
- Planeacion y presupuesto.
- Area de compras.
- Almacen y control patrimonial.
- Organo interno de control.

**Entradas del Proceso**:
- Solicitudes de necesidad por area.
- Inventario actual y consumo historico.
- Planes operativos y prioridades institucionales.
- Clasificacion de bienes por riesgo.
- Lineamientos presupuestales vigentes.

**Salidas del Proceso**:
- Matriz consolidada de necesidades.
- Justificacion tecnica y operativa.
- Priorizacion por riesgo e impacto.
- Insumos para PAA/PAAAS.

**Flujo General del Proceso**:
1. El area usuaria registra la necesidad con justificacion.
2. Se valida disponibilidad en inventario y alternativas.
3. Se clasifica el bien por riesgo y naturaleza.
4. Se consolida y prioriza en la unidad administrativa.
5. Se valida alineacion presupuestal.
6. Se emite dictamen y aprobacion de planeacion.
7. Se registra para integracion al PAA/PAAAS.

**Reglas de Negocio**:
- Toda necesidad debe estar documentada y justificada.
- No se duplican solicitudes sin validacion.
- La clasificacion de riesgo define nivel de control posterior.
- Solicitante y validador no pueden ser la misma persona.
- Las necesidades fuera de planeacion requieren justificacion reforzada.

**Parametros Configurables**:
Los parametros se administran en `docs/08_capa_configuracion_normativa.md`.

| Nombre del parametro | Descripcion | Ejemplo |
| --- | --- | --- |
| criterio_prioridad | Define reglas de priorizacion institucional | prioridad alta |
| umbral_criticidad | Dispara control reforzado por riesgo | riesgo elevado |
| periodo_planeacion | Ventana de planeacion institucional | periodo anual |
| metodo_estimacion | Metodo permitido para estimar necesidades | consumo historico |
| nivel_autorizacion | Autoridad minima para validar necesidades | nivel directivo |

**Documentos Obligatorios**:
- Solicitud de necesidad.
- Justificacion tecnica.
- Analisis de inventario disponible.
- Dictamen de planeacion.

**Controles Antifraude**:
- Validacion cruzada con inventario real.
- Deteccion de solicitudes duplicadas.
- Segregacion entre solicitante y aprobador.
- Registro de cambios y versionado.

**Eventos de Auditoria**:
- Creacion de solicitud.
- Cambio de prioridad o clasificacion.
- Aprobacion o rechazo.
- Integracion al PAA/PAAAS.

**Escenarios Especiales**:
- Urgencia operativa o de seguridad.
- Cambios presupuestales no previstos.
- Requerimientos por contingencia.

**Relacion con otros procesos**:
- Programa Anual de Adquisiciones.
- Investigacion de Mercado.
- Seleccion del Procedimiento de Contratacion.

