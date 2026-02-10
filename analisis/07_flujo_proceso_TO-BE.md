# 🔄 07. Mapa de Flujo del Proceso (TO-BE)

Flujo End-to-End del Sistema Unificado, desde que surge la necesidad hasta que se paga.

---

## Diagrama del Proceso General

```mermaid
graph TD
    %% FASE PLANEACION
    A[Inicio: Necesidad Detectada] --> B{¿Hay Presupuesto?}
    B -- NO --> C[Solicitar Ampliación / Rechazar]
    C --> Z[Fin]
    B -- SI --> D[Crear Requisición]
    D --> E[Autorización Jerárquica]
    E --> F[Reserva Presupuestal (Pre-CDP)]

    %% FASE CONTRATACION
    F --> G{Definir Modalidad}
    G -- "Monto < Umbral Menor" --> H[Adjudicación Directa]
    G -- "Monto Medio" --> I[Invitación a 3]
    G -- "Monto Alto" --> J[Licitación Pública]
    
    H --> K[Cotización Única]
    I --> L[Comparativo de 3]
    J --> M[Proceso Licitatorio Completo]
    
    K --> N[Adjudicación / Fallo]
    L --> N
    M --> N

    %% FASE FORMALIZACION
    N --> O[Firma de Contrato]
    O --> P[Registro de Fianzas]
    P --> Q[Compromiso Presupuestal (CDP Definitivo)]

    %% FASE EJECUCION
    Q --> R[Entrega de Bienes/Servicios]
    R --> S[Recepción Almacén / Acta E-R]
    S --> T{¿Es Inventariable?}
    T -- SI --> U[Alta Patrimonio y Etiquetado]
    T -- NO --> V[Consumo Inmediato]
    
    U --> W[Validación de Factura (Fiscal+Admin)]
    V --> W
    
    W --> X[Devengado y Trámite Pago]
    X --> Y[Pago (Dispersión)]
    Y --> Z[Fin: Cierre Expediente]
```

---

## Descripción de Etapas y Estados

### 1. Etapa de Requisición (`REQ`)

* **Draft**: Usuario capturando.
* **Pending_Auth**: Esperando firma del jefe.
* **Approved**: Autorizada por área usuaria.
* **Budget_Allocated**: Tiene fondos reservados (Pre-CDP).
* **In_Process**: Ya fue tomada por el área de Compras.

### 2. Etapa de Procedimiento (`TENDER`)

*Basado en OpenProcurement*

* **Active.Enquiries**: Periodo de dudas.
* **Active.Tendering**: Recepción de ofertas.
* **Active.Auction**: Subasta (si aplica).
* **Active.Qualification**: Evaluando propuestas.
* **Active.Awarded**: Ganador seleccionado (Fallo emitido).

### 3. Etapa de Contrato (`CONTRACT`)

* **Draft**: Redacción jurídica.
* **Pending_Signature**: Esperando firma proveedor/funcionario.
* **Active**: Firmado y vigente.
* **Terminated**: Concluido (natural o anticipado).

### 4. Etapa de Logística (`LOGISTICS`)

* **Pending_Delivery**: Esperando entrega.
* **Received**: Recibido en almacén (preliminar).
* **Accepted**: Aceptado técnicamente (Acta E-R firmada).
* **Rejected**: Devolución por defecto.

### 5. Etapa Financiera (`FINANCE`)

* **Payable**: Factura validada y expediente completo.
* **Paid**: Transferencia realizada.

---

## Puntos de Control Críticos (Gatekeepers)

1. **Gate P1 (Presupuesto)**: Entre `Draft` y `Approved`. Sin dinero no pasa.
2. **Gate P2 (Fallo)**: Entre `Tender` y `Contract`. No contrato sin fallo legal.
3. **Gate P3 (Recepción)**: Entre `Contract` y `Payable`. No pago sin evidencia de recepción (`Acta E-R`).
4. **Gate P4 (Patrimonio)**: Entre `Received` y `Accepted`. Si es Activo Fijo, no se acepta hasta que tenga etiqueta de inventario.

---

Este flujo garantiza que el ciclo administrativo cumpla con la normativa y cierre las brechas comunes de corrupción o desorden administrativo.
