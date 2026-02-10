# 💰 03. Modelo Presupuestal y Suficiencia (Finance)

El control presupuestal es la columna vertebral de cualquier sistema gubernamental. A diferencia de la empresa privada (donde "si hay dinero en banco, se compra"), en gobierno **no se puede gastar ni un peso si no existe una partida presupuestal autorizada y con saldo disponible**, independientemente del flujo de efectivo.

---

## 1. Conceptos Clave

### A. Clasificador por Objeto del Gasto (COG / Partidas)

Es el catálogo estandarizado (nivel nacional/estatal) que define **en qué se gasta**.

* *Ejemplo*:
  * Capítulo 2000 (Materiales y Suministros)
  * Concepto 2100 (Materiales de Administración)
  * Partida 2111 (Materiales y útiles de oficina)

### B. Fuente de Financiamiento

Define **de dónde viene el dinero** (Recurso Fiscal, Federal, Propio, Ramo 33). Cada compra debe "etiquetarse" con su fuente para reportes de auditoría.

### C. Momentos Contables del Egreso (Ciclo de Vida)

El presupuesto no se gasta de golpe, pasa por etapas (Estados):

1. **Aprobado**: El presupuesto inicial del año (Decreto).
2. **Modificado**: Aprobado +/- Ampliaciones o Reducciones.
3. **Comprometido**: Dinero "apartado" legalmente porque ya hay un Contrato firmado (aunque no se haya entregado el bien).
4. **Devengado**: El proveedor ya entregó el bien/servicio a satisfacción y presentó factura. Ya existe la obligación de pago (Pasivo).
5. **Ejercido/Pagado**: Sale el dinero del banco.

---

## 2. Reglas de Suficiencia (Bloqueos)

### Regla de Oro: "Sin suficiencia no hay contratación"

El sistema debe implementar un **Pre-Validador Presupuestal** en dos puntos críticos:

#### Punto 1: Certificado de Disponibilidad (CDP) - Previo a Licitación

Al crear una Requisición, el sistema:

1. Suma el costo estimado de todos los ítems.
2. Agrupa por Partida Presupuestal.
3. Consulta `Saldo Disponible = Modificado - (Comprometido + Pre-Comprometido)`.
4. **Acción**:
    * Si hay saldo: **Reserva** el monto (Estado "Pre-Comprometido") y emite folio CDP.
    * Si NO hay saldo: **Bloquea** la requisición. "Fondos insuficientes en partida 2111".

#### Punto 2: Compromiso Definitivo - Firma de Contrato

Al adjudicar el contrato (que puede ser por un monto exacto, diferente al estimado):

1. Libera el monto "Pre-Comprometido" (CDP estimado).
2. Registra el monto real del Contrato como "Comprometido".
3. Ajusta el saldo disponible real.

---

## 3. Modelo de Datos

```mermaid
classDiagram
    class Presupuesto {
        año_ejercicio: int
        partida: string
        fuente_financiamiento: string
        monto_aprobado: decimal
        monto_modificado: decimal
        monto_comprometido: decimal
        monto_devengado: decimal
        monto_pagado: decimal
        +getDisponible()
    }

    class MovimientoPresupuestal {
        id: uuid
        tipo: AMPL, REDU, COMPROMISO, DEVENDO, PAGO
        monto: decimal
        fecha: datetime
        referencia_documento: string (ID contrato/factura)
    }

    Presupuesto "1" -- "*" MovimientoPresupuestal : registra
```

---

## 4. Validaciones para el ERP

| Validación | Mensaje de Error | Nivel |
|------------|------------------|-------|
| `item.precio * item.cantidad > partida.disponible` | "Insuficiencia presupuestal en la partida [X]. Saldo: $Y, Requerido: $Z." | **BLOQUEANTE** |
| `fecha_contrato > 31/Dic` (sin autorización plurianual) | "No se puede comprometer presupuesto fuera del ejercicio fiscal actual." | **BLOQUEANTE** |
| `partida_id` no corresponde a `tipo_bien` | "El bien 'Computadora' (Activo Fijo) no se puede comprar con la partida '2111' (Consumibles)." | **BLOQUEANTE** |

---

## 5. Integración con OpenProcurement

OpenProcurement tiene un concepto de `budget` dentro del `Tender`.

* **Adaptación**:
  * Mapear `Tender.budget.amount` a la validación de suficiencia.
  * Mapear `Tender.items.classification` a la partida presupuestal interna.
  * Usar la validación de OpenProcurement para asegurar que la suma de `Lots` no exceda el `budget` total.
