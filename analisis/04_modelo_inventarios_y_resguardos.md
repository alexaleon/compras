# 📦 04. Modelo de Inventarios y Resguardos (Patrimonio)

En gobierno, el inventario se divide legalmente en dos mundos distintos:

1. **Bienes de Consumo (Almacén)**: Papelería, limpieza, toner. Se consumen y desaparecen contablemente al entregarse al usuari, (Gasto).
2. **Bienes Instrumentales (Activo Fijo / Patrimonio)**: Computadoras, vehículos, mobiliario. NO desaparecen; se deprecian y deben estar siempre **resguardados** bajo la responsabilidad de un servidor público.

---

## 1. El Proceso de Alta (Entrada)

La entrada al almacén no es solo logística, es **Fiscal y Patrimonial**.

### Flujo de Recepción

1. **Arribo**: Proveedor llega con Bienes + Factura/Remisión.
2. **Verificación**: Almacenista coteja vs Contrato/Pedido.
    * *Regla*: No se recibe nada que no esté en un Contrato aprobado.
    * *Regla*: No se recibe más cantidad de la pactada (salvo tolerancia configurada 0%).
3. **Clasificación Automática (Engine)**:
    * El sistema revisa la Partida Presupuestal y el Costo Unitario.
    * Si el bien supera el umbral de capitalización (ej. > 70 UMA) O es de una partida de Activo Fijo (Capítulo 5000) -> **Se marca como INVENTARIABLE**.
    * Si es Capítulo 2000 -> **Se marca como CONSUMIBLE**.

---

## 2. Gestión de Activos Fijos (Patrimonio)

Para los bienes marcados como **INVENTARIABLES**:

1. **Emisión de Placa/Etiqueta**:
    * Generación de `Numero Inventario` único (ej. `S-2024-PC-001`).
    * Generación de código QR.
2. **Resguardo Individual (Asignación)**:
    * El bien no puede quedarse "en el limbo". Debe asignarse a un **Resguardante** (Empleado).
    * Se genera el **Vale de Resguardo** (PDF) que el empleado firma.
    * **Responsabilidad**: El empleado es administrativamente responsable de cuidar el bien.

---

## 3. Modelo de Datos de Inventario

```mermaid
classDiagram
    class Bien {
        id: uuid
        descripcion: string
        numero_serie: string
        tipo: INSTRUMENTAL | CONSUMO
        estado: NUEVO | BUENO | MALO | BAJA
        valor_historico: decimal
    }

    class InventarioPatrimonial {
        numero_inventario: unique string
        activo_fijo_id: int (Contabilidad)
        poliza_alta: string
    }

    class Resguardo {
        id: uuid
        empleado_id: uuid
        fecha_asignacion: datetime
        ubicacion_fisica: string
        firma_digital: blob
    }

    Bien <|-- InventarioPatrimonial
    Bien -- Resguardo : "tiene responsable"
    Contrato -- Bien : "origen"
```

---

## 4. Actas e Incidencias

### Acta Entrega-Recepción (E-R)

Documento legal donde el Proveedor entrega y el Gobierno recibe.

* Debe firmarse por: Proveedor, Almacén, Área Usuaria (Validador Técnico).
* Es requisito indispensable para el Pago.

### Bajas (Desincorporación)

Un bien no se borra. Se da de **Baja**.

* **Causas**: Obsolescencia, Robo, Daño irreparable.
* **Requisito**: Dictamen Técnico + Denuncia (en caso de robo) + Acta de Comité de Bajas.
* **Acción Sistema**: Cambia estado a `BAJA_DEFINITIVA`. Mantiene historial.

---

## 5. Reglas de Negocio Específicas

| Regla | Descripción |
|-------|-------------|
| **No Resguardo sin Empleado Activo** | No se puede asignar un bien a un empleado que esté marcado como "Baja" en RH. |
| **No Salida sin Vale** | Consumibles: No salen del almacén sin un "Vale de Salida" solicitado por un jefe de área. |
| **Inventario Físico Anual** | El sistema debe permitir "Cierres de Inventario" donde se escanea QRs para verificar existencia real vs sistema. |
| **Integridad Serie** | El número de serie es obligatorio para Activos Fijos (Computadores, Autos). Si no tiene, se marca "S/N". |
