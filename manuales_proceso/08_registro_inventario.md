# Manual de Proceso: Registro en Inventario

**Nombre del Proceso**: Registro en Inventario

**Objetivo**: Registrar bienes recibidos en el inventario institucional, asignar ubicacion, generar Kardex y habilitar el control patrimonial.

**Alcance**: Aplica a bienes consumibles, patrimoniales y sensibles recibidos por contratacion o transferencia.

**Fundamento Legal**:
Ley federal: Ley General de Bienes Nacionales o normativa patrimonial equivalente aplicable.
Ley estatal: Ley estatal de bienes patrimoniales o normativa equivalente vigente.
Manual Administrativo: Manual administrativo interno en materia de control patrimonial e inventarios.
CNUDMI/UNCITRAL: Referencias de buenas practicas de gestion de activos publicos, cuando aplique.

**Actores Involucrados**:
- Almacen.
- Control patrimonial.
- Area tecnica usuaria.
- Organo interno de control.

**Entradas del Proceso**:
- Acta de recepcion.
- Documentacion del bien.
- Clasificacion por riesgo.
- Ubicaciones de almacen.

**Salidas del Proceso**:
- Alta en inventario.
- Etiqueta y codigo institucional.
- Kardex inicial.
- Estado del bien definido.

**Flujo General del Proceso**:
1. Se verifica la recepcion y documentacion.
2. Se clasifica el bien por riesgo.
3. Se crea el registro en inventario.
4. Se asigna ubicacion y se etiqueta.
5. Se genera el Kardex inicial.
6. Se notifica disponibilidad para asignacion o uso.

**Reglas de Negocio**:
- Todo bien debe tener identificador unico.
- Los bienes serializados se registran por unidad.
- No se permiten registros duplicados.
- Bienes sensibles requieren custodia reforzada.

**Parametros Configurables**:
Los parametros se administran en `docs/08_capa_configuracion_normativa.md`.

| Nombre del parametro | Descripcion | Ejemplo |
| --- | --- | --- |
| formato_codigo | Estructura del codigo institucional | prefijo institucional |
| politica_etiquetado | Reglas de etiquetado y colocacion | etiqueta visible |
| estructura_ubicaciones | Niveles permitidos de ubicacion | almacen zona estante |
| validacion_series | Regla de validacion de serie | validacion estricta |
| estado_inicial | Estado por tipo de bien | en almacen |

**Documentos Obligatorios**:
- Acta de recepcion.
- Registro de inventario.
- Etiqueta o identificador.
- Evidencia documental.

**Controles Antifraude**:
- Validacion de series y duplicidades.
- Segregacion entre registro y autorizacion.
- Evidencia obligatoria para cambios de estado.

**Eventos de Auditoria**:
- Alta de bien.
- Asignacion de ubicacion.
- Cambio de estado.
- Correccion de registro.

**Escenarios Especiales**:
- Bien sin numero de serie.
- Bien en comodato o prestamo.
- Bien sensible con reserva de informacion.

**Relacion con otros procesos**:
- Recepcion de Bienes y Servicios.
- Asignacion y Resguardo.
- Movimientos y Kardex.

