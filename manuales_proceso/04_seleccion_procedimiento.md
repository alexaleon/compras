# Manual de Proceso: Seleccion del Procedimiento de Contratacion

**Nombre del Proceso**: Seleccion del Procedimiento de Contratacion

**Objetivo**: Determinar la modalidad de contratacion aplicable con base en umbrales configurables, riesgo y condiciones de mercado.

**Alcance**: Aplica a todas las adquisiciones y servicios sujetos a contratacion.

**Fundamento Legal**:
Ley federal: Ley de Adquisiciones, Arrendamientos y Servicios del Sector Publico y su Reglamento.
Ley estatal: Ley estatal de adquisiciones, arrendamientos y servicios del sector publico vigente.
Manual Administrativo: Manual administrativo interno en materia de adquisiciones y control patrimonial.
CNUDMI/UNCITRAL: Ley Modelo de la CNUDMI/UNCITRAL sobre Contratacion Publica como referencia de buenas practicas.

**Actores Involucrados**:
- Area de compras.
- Area tecnica usuaria.
- Asesoria juridica.
- Organo interno de control.

**Entradas del Proceso**:
- Informe de investigacion de mercado.
- Necesidad validada y PAA/PAAAS vigente.
- Clasificacion de bien y nivel de riesgo.
- Lineamientos normativos vigentes.

**Salidas del Proceso**:
- Dictamen de procedencia y modalidad.
- Justificacion de excepciones, si aplica.

**Flujo General del Proceso**:
1. Se revisa el requerimiento y su clasificacion.
2. Se aplican umbrales y reglas configurables.
3. Se evalua si procede excepcion.
4. Se emite dictamen de modalidad.
5. Se aprueba por la autoridad correspondiente.

**Reglas de Negocio**:
- La modalidad debe estar justificada y documentada.
- Las excepciones requieren evidencia adicional.
- Solicitante y aprobador no pueden ser la misma persona.
- Los bienes sensibles requieren control reforzado.
- Las modalidades habilitadas se determinan por la capa de configuracion normativa.

**Parametros Configurables**:
Los parametros se administran en `docs/08_capa_configuracion_normativa.md`.

| Nombre del parametro | Descripcion | Ejemplo |
| --- | --- | --- |
| umbral_licitacion | Umbral para procedimiento abierto | umbral alto |
| umbral_invitacion | Umbral para invitacion restringida | umbral medio |
| criterio_excepcion | Condiciones para excepcion | proveedor unico |
| nivel_aprobacion | Autoridad para aprobar excepciones | nivel directivo |
| factor_riesgo | Factor que eleva el control | riesgo elevado |
| modalidad_permitida | Modalidades habilitadas por normativa | licitacion activa |
| habilitar_acuerdo_marco | Activa acuerdos marco | habilitado |
| habilitar_dialogo_competitivo | Activa dialogo competitivo | habilitado |
| habilitar_subasta_electronica | Activa subasta electronica | habilitado |
| habilitar_contratacion_urgencia | Activa contratacion por urgencia | habilitado |
| habilitar_contratacion_estrategica | Activa contratacion estrategica | habilitado |

**Documentos Obligatorios**:
- Dictamen de procedencia.
- Justificacion de modalidad.
- Aprobacion institucional.

**Controles Antifraude**:
- Validacion automatica contra umbrales.
- Registro de excepciones y su causa.
- Segregacion entre analisis y aprobacion.

**Eventos de Auditoria**:
- Seleccion de modalidad.
- Emision de dictamen.
- Aprobacion de excepcion.

**Escenarios Especiales**:
- Urgencia operativa o seguridad.
- Mercado con proveedor unico.
- Contrataciones reservadas.
- Modalidades habilitadas por normativa vigente.

**Relacion con otros procesos**:
- Investigacion de Mercado.
- Licitacion, Invitacion o Adjudicacion Directa.
- Contratacion y Formalizacion.

