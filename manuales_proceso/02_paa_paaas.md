# Manual de Proceso: Programa Anual de Adquisiciones (PAA/PAAAS)

**Nombre del Proceso**: Programa Anual de Adquisiciones (PAA/PAAAS)

**Objetivo**: Consolidar, calendarizar y autorizar la programacion anual de adquisiciones con versionado normativo y trazabilidad.

**Alcance**: Aplica a todas las unidades administrativas y areas que generen requerimientos de bienes o servicios.

**Fundamento Legal**:
Ley federal: Ley de Adquisiciones, Arrendamientos y Servicios del Sector Publico y su Reglamento.
Ley estatal: Ley estatal de adquisiciones, arrendamientos y servicios del sector publico vigente.
Manual Administrativo: Manual administrativo interno en materia de adquisiciones y control patrimonial.
CNUDMI/UNCITRAL: Ley Modelo de la CNUDMI/UNCITRAL sobre Contratacion Publica como referencia de buenas practicas.

**Actores Involucrados**:
- Planeacion y presupuesto.
- Area de compras.
- Unidades administrativas.
- Organo interno de control.
- Autoridad aprobadora institucional.

**Entradas del Proceso**:
- Necesidades consolidadas y dictaminadas.
- Politicas de adquisicion vigentes.
- Lineamientos presupuestales.
- Clasificacion de bienes por riesgo.

**Salidas del Proceso**:
- PAA/PAAAS aprobado.
- Versiones publicadas y justificadas.
- Calendario institucional de adquisiciones.

**Flujo General del Proceso**:
1. Se integran necesidades dictaminadas.
2. Se validan prioridades y alineacion presupuestal.
3. Se asigna modalidad tentativa por tipo de bien y riesgo.
4. Se somete a aprobacion institucional.
5. Se publica la version vigente.
6. Se gestionan cambios con justificacion y versionado.

**Reglas de Negocio**:
- Todo cambio requiere justificacion documentada.
- El PAA/PAAAS es base de los procesos de contratacion.
- La version vigente debe estar disponible para auditoria.
- Las adquisiciones fuera del PAA requieren excepcion justificada.

**Parametros Configurables**:
Los parametros se administran en `docs/08_capa_configuracion_normativa.md`.

| Nombre del parametro | Descripcion | Ejemplo |
| --- | --- | --- |
| periodo_vigencia_paa | Define la vigencia del programa | periodo anual |
| criterio_actualizacion | Condiciones para actualizar el PAA | cambio presupuestal |
| autoridad_aprobadora | Nivel de aprobacion requerido | nivel directivo |
| modalidad_tentativa | Reglas para sugerir modalidad | criterio por riesgo |
| modalidades_habilitadas | Modalidades permitidas en el ejercicio | licitacion activa |
| periodicidad_revision | Frecuencia de revision del PAA | revision trimestral |

**Documentos Obligatorios**:
- PAA/PAAAS.
- Acta o resolucion de aprobacion.
- Justificaciones de cambios.
- Publicacion institucional.

**Controles Antifraude**:
- Versionado obligatorio y trazable.
- Alertas por cambios recurrentes.
- Segregacion entre proponente y aprobador.

**Eventos de Auditoria**:
- Creacion y aprobacion de version.
- Modificacion del programa.
- Publicacion o cancelacion de version.

**Escenarios Especiales**:
- Emergencia o contingencia institucional.
- Reasignaciones presupuestales.
- Incorporacion de bienes sensibles.

**Relacion con otros procesos**:
- Planeacion de Necesidades.
- Investigacion de Mercado.
- Seleccion del Procedimiento de Contratacion.

