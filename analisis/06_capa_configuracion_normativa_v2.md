# ⚙️ 06. Capa de Configuración Normativa - v2

Para evitar la obsolescencia técnica ante cambios legislativos, los valores legales **NO** deben programarse fijos en el código (hardcoded). Se debe implementar una capa de configuración gestionada por administradores funcionales.

---

## 1. Gobernanza de la Configuración Normativa

Es crucial definir **QUIÉN** mantiene estos valores para evitar riesgos de auditoría.

### Responsabilidad Administrativa (NORMATIVA/JURÍDICA)

* **Dueño de la Configuración**: Dirección de Normatividad / Dirección Administrativa.
* **Responsabilidad**:
  * Actualizar el valor de la UMA cada Febrero.
  * Cargar los nuevos montos de actuación (umbrales) cuando se publique el PEF/Presupuesto Estatal.
  * Definir qué documentos son obligatorios según nuevas circulares.
* **Acción en Sistema**: Tienen un panel de control específico (`/admin/normativa`) para editar estos valores.

### Responsabilidad Técnica (TI/SISTEMAS)

* **Rol de TI**: Proveer la plataforma y asegurar que las reglas consuman los valores configurados.
* **Límite**: TI **NO** decide ni captura el valor de la UMA ni los topes de licitación. TI no es responsable de errores en estos montos.
* **Seguridad**: El sistema debe impedir que TI modifique estos valores directamente en BD sin dejar rastro (Bitácora de DB Admin).

---

## 2. Parámetros Económicos Anuales

Estos valores cambian cada año (generalmente en Febrero).

| Clave Param | Nombre | Valor Ejemplo (2024) | Uso | Editado Por |
|---|---|---|---|---|
| `UMA_DIARIA` | Unidad de Medida y Act. Díaria | $108.57 MXN | Cálculo de multas. | Admin Funcional |
| `UMA_MENSUAL` | UMA Mensual | $3,300.53 MXN | Umbrales de contratos. | Admin Funcional |
| `IVA_GRAL` | Tasa IVA General | 0.16 | Cálculo de impuestos. | Admin Funcional |

---

## 3. Umbrales de Procedimiento (Montos de Actuación)

Define qué procedimiento usar según el monto total (sin IVA).

*Tabla de Configuración: `normativa_umbrales_contratacion`*

| Ejercicio | Modalidad | Mínimo (MXN) | Máximo (MXN) | Requiere Comité |
|---|---|---|---|---|
| 2024 | Adjudicación Directa | $0.00 | $240,000.00 | NO |
| 2024 | Invitación a 3 Personas | $240,001.00 | $1,500,000.00 | SI |
| 2024 | Licitación Pública | $1,500,001.00 | ∞ | SI |

*Lógica del Sistema*:
`SELECT modalidad FROM normativa_umbrales WHERE monto >= min AND monto <= max AND ejercicio = CURRENT_YEAR`

---

## 4. Plazos Legales (Deadlines)

Configuración de tiempos mínimos para validar la **Regla RN-CON-02**.

| Clave | Descripción | Días (Naturales/Hábiles) | Valor |
|---|---|---|---|
| `DEADLINE_LIC_NAC` | Plazo Mínimo Licitación Nacional | Naturales | 15 |
| `DEADLINE_LIC_INT` | Plazo Mínimo Licitación Internacional | Naturales | 20 |
| `DEADLINE_FALLO` | Plazo para emitir fallo post-apertura | Naturales | 20 |
| `DEADLINE_PAGO` | Plazo máx para pago a proveedores | Naturales | 20 |

---

## 5. Tipos de Documentos y Obligatoriedad

Matriz dinámica que alimenta la **Regla RN-EXP-01**.

*Tablas: `catalogo_documentos` y `config_documentos_procedimiento`*

* **Documento**: "Fianza de Cumplimiento".
* **Configuración**:
  * Modalidad: `LICITACION_PUBLICA` -> Obligatorio: `TRUE`.
  * Modalidad: `ADJUDICACION_DIRECTA` -> Obligatorio: `CONDITIONAL` (condición: `monto > 500 UMA`).

---

## 6. Implementación (Strategy Pattern)

En el Backend (NestJS), se utiliza un servicio inyectable que consulta esta configuración en caliente (con caché corto).

```typescript
// NormativaService
async getModalidad(monto: number): Promise<ModalidadEnum> {
   // Consulta la configuración vigente, no usa constantes
   const config = await this.repo.findConfig(new Date().year);
   
   if (monto <= config.directa_max) return ModalidadEnum.DIRECTA;
   if (monto <= config.invitacion_max) return ModalidadEnum.INVITACION_3;
   return ModalidadEnum.LICITACION;
}
```
