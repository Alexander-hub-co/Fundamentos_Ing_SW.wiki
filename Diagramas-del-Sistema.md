# Diagramas del sistema

## Contexto

Quién usa el sistema y con qué habla.

```mermaid
flowchart TB
    AG["Administrador general<br/>opera la plataforma"]
    AP["Administrador de parqueadero<br/>configura y supervisa"]
    OP["Operario<br/>atiende la taquilla"]

    SYS["<b>Parquivo</b><br/>Gestión de parqueaderos"]

    DB[("PostgreSQL<br/>aislamiento por fila")]
    IMP["Impresora térmica<br/>comprobantes"]

    AG --> SYS
    AP --> SYS
    OP --> SYS
    SYS --> DB
    SYS -.opcional.-> IMP
```

La impresora va con línea discontinua a propósito: si falla, el parqueadero
sigue operando y los comprobantes quedan en una lista de pendientes.

---

## Modelo de datos

Las entidades principales y cómo se relacionan.

```mermaid
erDiagram
    PARQUEADERO ||--o{ ASIGNACION : "tiene"
    USUARIO     ||--o{ ASIGNACION : "pertenece a"
    PARQUEADERO ||--o{ TARIFA : "declara"
    PARQUEADERO ||--o{ HORARIO : "declara"
    PARQUEADERO ||--o{ CAPACIDAD : "declara"
    PARQUEADERO ||--o{ CONVENIO : "acuerda"
    PARQUEADERO ||--o{ TURNO : "organiza"
    PARQUEADERO ||--o{ MOVIMIENTO : "registra"
    TURNO       ||--o{ SESION_TURNO : "se abre como"
    SESION_TURNO ||--o{ MOVIMIENTO : "atribuye"
    TIPO_VEHICULO ||--o{ TARIFA : "se cobra con"
    TIPO_VEHICULO ||--o{ MOVIMIENTO : "clasifica"
    CONVENIO    ||--o{ CONVENIO_PLACA : "cubre"
    MOVIMIENTO  ||--o{ CORRECCION : "puede corregirse con"

    PARQUEADERO {
        uuid id PK
        string nombre
        string codigo "inmutable"
        string estado
    }
    MOVIMIENTO {
        uuid id PK
        string placa_o_ficha
        timestamp entrada_en
        timestamp salida_en "nulo si sigue adentro"
        int importe "entero, en pesos"
        json tarifa_aplicada "copia"
        json convenio_aplicado "copia"
        string operario_entrada
        string operario_salida
    }
    TARIFA {
        uuid id PK
        string modelo "por minuto o por intervalo"
        int valor
        int tarifa_plena
        timestamp vigente_desde
        timestamp vigente_hasta "nulo si rige"
    }
```

Las dos columnas `json` del movimiento son la clave del sistema: guardan una
**copia** de las condiciones aplicadas, no una referencia. Por eso un cobro
viejo sigue siendo explicable.

---

## El flujo de la taquilla

Lo que ocurre cuando el operario escribe una placa.

```mermaid
sequenceDiagram
    actor OP as Operario
    participant UI as Taquilla
    participant DOM as Dominio
    participant DB as PostgreSQL

    OP->>UI: escribe la placa y pulsa Enter
    UI->>DOM: resolver(placa)
    DOM->>DB: ¿está adentro? (con el ámbito puesto)
    DB-->>DOM: movimiento abierto, o nada

    alt No está adentro
        DOM->>DB: tarifa vigente del tipo
        DOM-->>UI: ENTRADA · tipo y tarifa
        OP->>UI: confirma
        UI->>DOM: registrarEntrada
        DOM->>DB: crea el movimiento
        DOM-->>UI: comprobante
    else Ya está adentro
        DOM->>DB: convenios aplicables
        DOM->>DOM: calcular importe (función pura)
        DOM-->>UI: SALIDA · total y desglose
        OP->>UI: confirma el cobro
        UI->>DOM: registrarSalida
        DOM->>DB: cierra con copia de tarifa y convenio
        DOM-->>UI: comprobante
    end
```

---

## Estados de un movimiento

```mermaid
stateDiagram-v2
    [*] --> Abierto : se registra la entrada
    Abierto --> Cobrado : salida con cobro
    Abierto --> Cortesia : salida sin cobro, con motivo
    Cobrado --> Corregido : un administrador emite corrección
    Cortesia --> [*]
    Corregido --> [*]
    Cobrado --> [*]

    note right of Cobrado
        Inmutable: la base de datos
        impide editarlo o borrarlo
    end note
    note right of Corregido
        El original se conserva.
        La corrección va al lado.
    end note
```

---

## Estados de un establecimiento

```mermaid
stateDiagram-v2
    [*] --> Pendiente : alta
    Pendiente --> Activo : se confirma
    Activo --> Suspendido : falta de pago
    Suspendido --> Activo : reactivación
    Activo --> DadoDeBaja : baja lógica
    Suspendido --> DadoDeBaja : baja lógica
    DadoDeBaja --> [*]

    note right of Suspendido
        Modo restringido:
        no entran vehículos nuevos,
        pero los de adentro sí salen
    end note
```

La baja es **lógica**, nunca física: el historial se conserva.
