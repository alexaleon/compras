# 👮 05. Roles y Segregación de Funciones

La **Segregación de Funciones** es un principio de control interno que evita que una sola persona tenga control total sobre una operación crítica (ej. Pedir, Comprar, Recibir y Pagar). El sistema debe imponer esto a nivel de permisos.

---

## 1. Matriz RACI de Roles Principales

| Rol en Sistema | Área Típica | Responsabilidades (C=Create, R=Read, A=Approve) |
|---|---|---|
| **REQ_USER** (Solicitante) | Áreas Operativas | C: Requisición. R: Estatus de sus pedidos. |
| **REQ_AUTH** (Autorizador) | Directores de Área | A: Aprobar Requisiciones de su área. |
| **BUYER** (Comprador) | Adquisiciones | C: Cotizaciones, Cuadros Comparativos. C: Licitaciones. |
| **COMITE** (Miembro Comité) | Comité de Compras | A: Fallos, Adjudicaciones, Excepciones. |
| **BUDGET** (Presupuesto) | Tesorería/Hacienda | A: Suficiencia Presupuestal (CDP). R: Reportes financieros. |
| **LEGAL** (Jurídico) | Dir. Jurídica | C: Contratos (Redacción). A: Validación legal de bases. |
| **STORE** (Almacén) | Almacén General | C: Entradas, Salidas. C/U: Inventarios. |
| **PAYER** (Pagador) | Tesorería/Finanzas | C: Pólizas de pago. A: Transferencias. |
| **ADMIN** (Sistemas) | Informática | Configuración técnica. NO debe tener permisos de negocio (no puede aprobar compras). |
| **AUDITOR** (Contraloría) | Órgano Interno | R: Acceso total de solo lectura a todo el historial y bitácoras. |

---

## 2. Reglas de Incompatibilidad (Segregación Hard-Coded)

El sistema validará que un usuario NO pueda tener combinaciones de roles peligrosas, o ejecutar pasos secuenciales incompatibles en el mismo expediente.

| Regla (Antipatrón) | Razón de Bloqueo |
|---|---|
| `BUYER` + `STORE` | Quien compra no puede recibir la mercancía (riesgo de compras fantasma). |
| `Use(Solicitante) == User(Pagador)` | Quien pide no puede autorizarse su propio pago. |
| `User(Comprador) == User(Proveedor)` | Conflicto de interés evidente (aunque el proveedor sea externo, se valida correos/relaciones). |
| `STORE` + `PAYER` | Quien custodia los bienes no puede tener acceso a la chequera. |

---

## 3. Flujo de Aprobación Jerárquica

El sistema soportará **niveles de autorización** basados en montos (Parametrizables):

* **Nivel 1 (Jefe Depto)**: Requisiciones < 100 UMA.
* **Nivel 2 (Director)**: Requisiciones < 1,000 UMA.
* **Nivel 3 (Secretario/Oficial Mayor)**: Requisiciones > 1,000 UMA.

La lógica de aprobación será un workflow dinámico definido en la `capa_configuracion_normativa`.

---

## 4. Auditoría (Bitácora)

Cada acción crítica genera un log inmutable (`AuditLog`):

* `Actor`: ID Usuario + IP.
* `Acción`: APROBAR, RECHAZAR, MODIFICAR.
* `Recurso`: ID Requisición/Contrato.
* `Snapshot`: Estado de los datos ANTES y DESPUÉS del cambio.
* `Timestamp`: Fecha/Hora exacta.

El rol **AUDITOR** tiene acceso a una vista especial para interrogar estos logs ("¿Quién autorizó este contrato y cuándo?").
