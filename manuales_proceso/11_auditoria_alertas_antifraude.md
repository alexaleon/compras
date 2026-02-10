# Manual de Proceso: Auditoria, Alertas y Control Antifraude

**Nombre del Proceso**: Auditoria, Alertas y Control Antifraude

**Objetivo**: Detectar, prevenir y corregir irregularidades mediante bitacoras inmutables, alertas y revisiones sistematicas.

**Alcance**: Transversal a todos los procesos del ERP.

**Fundamento Legal**:
Ley federal: Ley General de Responsabilidades Administrativas y normativa de control interno aplicable.
Ley estatal: Ley de Responsabilidades Administrativas del Estado y normativa local vigente.
Manual Administrativo: Manual administrativo interno de control interno, auditoria y gestion de riesgos.
CNUDMI/UNCITRAL: Buenas practicas de integridad y transparencia en contratacion publica.

**Actores Involucrados**:
- Organo interno de control.
- Auditoria interna.
- Area de sistemas.
- Areas usuarias.
- Alta direccion.

**Entradas del Proceso**:
- Bitacoras de auditoria.
- Documentos y evidencias de procesos.
- Reglas de antifraude configuradas.
- Reportes de incidentes.

**Salidas del Proceso**:
- Alertas y casos de investigacion.
- Reportes de cumplimiento.
- Acciones correctivas y preventivas.

**Flujo General del Proceso**:
1. Se capturan eventos de auditoria de forma automatica.
2. Se aplican reglas de deteccion y correlacion.
3. Se generan alertas y se asignan responsables.
4. Se investiga y documenta el caso.
5. Se resuelve y se registran acciones correctivas.
6. Se actualizan reglas y controles.

**Reglas de Negocio**:
- La bitacora es inmutable y no editable.
- Toda alerta debe cerrarse con evidencia.
- Segregacion de funciones obligatoria.
- Bien sensible requiere doble validacion y mayor vigilancia.

**Parametros Configurables**:
Los parametros se administran en `docs/08_capa_configuracion_normativa.md`.

| Nombre del parametro | Descripcion | Ejemplo |
| --- | --- | --- |
| umbral_alerta | Condicion que detona alerta | patron anomalo |
| nivel_severidad | Clasificacion de riesgo | severidad alta |
| periodicidad_revision | Frecuencia de revision de alertas | revision semanal |
| regla_correlacion | Reglas de correlacion de eventos | correlacion de roles |
| tiempo_respuesta | Ventana para atender alertas | respuesta prioritaria |

**Documentos Obligatorios**:
- Plan de auditoria.
- Reportes de hallazgos.
- Evidencias de cierre.
- Registro de acciones correctivas.

**Controles Antifraude**:
- Segregacion estricta de funciones.
- Doble validacion en operaciones criticas.
- Alertas por concentracion de movimientos.
- Revisiones aleatorias y dirigidas.

**Eventos de Auditoria**:
- Generacion de alerta.
- Apertura de caso.
- Cierre y dictamen.
- Actualizacion de reglas.

**Escenarios Especiales**:
- Incidente de seguridad o fuga de informacion.
- Auditoria extraordinaria.
- Investigacion por denuncia interna.

**Relacion con otros procesos**:
- Planeacion de Necesidades.
- Programa Anual de Adquisiciones.
- Investigacion de Mercado.
- Seleccion del Procedimiento de Contratacion.
- Licitacion, Invitacion o Adjudicacion Directa.
- Contratacion y Formalizacion.
- Recepcion de Bienes y Servicios.
- Registro en Inventario.
- Asignacion y Resguardo.
- Baja, Destino Final o Siniestro.

