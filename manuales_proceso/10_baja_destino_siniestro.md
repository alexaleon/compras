# Manual de Proceso: Baja, Destino Final o Siniestro

**Nombre del Proceso**: Baja, Destino Final o Siniestro

**Objetivo**: Dar de baja bienes con dictamen y autorizacion, definiendo destino final o tratamiento por siniestro con trazabilidad total.

**Alcance**: Aplica a bienes patrimoniales y sensibles cuando se determina obsolescencia, perdida, dano o siniestro.

**Fundamento Legal**:
Ley federal: Ley General de Bienes Nacionales o normativa patrimonial equivalente aplicable.
Ley estatal: Ley estatal de bienes patrimoniales o normativa equivalente vigente.
Manual Administrativo: Manual administrativo interno en materia de control patrimonial y bajas.
CNUDMI/UNCITRAL: Referencias de buenas practicas de gestion de activos publicos, cuando aplique.

**Actores Involucrados**:
- Control patrimonial.
- Area usuaria.
- Comite o autoridad de baja.
- Asesoria juridica.
- Organo interno de control.

**Entradas del Proceso**:
- Solicitud de baja.
- Dictamen tecnico.
- Evidencia documental.
- Reporte de siniestro, si aplica.

**Salidas del Proceso**:
- Acta de baja o resolucion.
- Actualizacion de inventario y Kardex.
- Registro de destino final.

**Flujo General del Proceso**:
1. Se recibe solicitud de baja con evidencia.
2. Se emite dictamen tecnico.
3. Se valida la causal y el nivel de riesgo.
4. Se obtiene autorizacion institucional.
5. Se ejecuta la baja y destino final.
6. Se actualiza inventario y Kardex.

**Reglas de Negocio**:
- No existe baja sin dictamen y acta.
- Bien sensible requiere autorizacion reforzada.
- La evidencia debe conservarse.
- El destino final debe quedar documentado.

**Parametros Configurables**:
Los parametros se administran en `docs/08_capa_configuracion_normativa.md`.

| Nombre del parametro | Descripcion | Ejemplo |
| --- | --- | --- |
| causales_baja | Causales permitidas para baja | obsolescencia |
| nivel_autorizacion | Autoridad requerida para baja | nivel superior |
| tratamiento_siniestro | Reglas para siniestros | protocolo especial |
| destino_final | Opciones de destino final | disposicion controlada |
| evidencia_minima | Evidencia requerida | dictamen tecnico |

**Documentos Obligatorios**:
- Dictamen tecnico.
- Acta de baja o resolucion.
- Evidencia documental.
- Reporte de siniestro o denuncia, si aplica.

**Controles Antifraude**:
- Segregacion entre dictamen y autorizacion.
- Evidencia documental obligatoria.
- Alertas por bajas recurrentes en un area.

**Eventos de Auditoria**:
- Solicitud de baja.
- Emision de dictamen.
- Autorizacion y ejecucion.
- Registro de destino final.

**Escenarios Especiales**:
- Perdida o robo con denuncia.
- Bien sensible con control reforzado.
- Donacion o transferencia autorizada.

**Relacion con otros procesos**:
- Asignacion y Resguardo.
- Registro en Inventario.
- Auditoria, Alertas y Control Antifraude.

