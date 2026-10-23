# Arquitectura y diseño

## En una frase

Aplicación web con la lógica de negocio en el servidor, persistencia en base de
datos relacional, y el aislamiento entre clientes impuesto **por la base de
datos**, no por el código.

## Las capas

| Capa | Responsabilidad | Qué **no** hace |
|---|---|---|
| **Interfaz** | Dibujar pantallas y recoger lo que la persona escribe | No decide si una operación está permitida |
| **Dominio** | Las reglas del negocio: cobrar, validar, autorizar | No sabe cómo se dibuja nada |
| **Datos** | Guardar y recuperar, con el ámbito puesto | No contiene reglas de negocio |

La separación es estricta en una dirección concreta: **la interfaz nunca decide
sobre permisos**. Puede esconder un botón por comodidad, pero la decisión de si
la operación ocurre se toma en el dominio, del lado del servidor.

## El aislamiento entre establecimientos

Es la decisión de arquitectura más importante del sistema y la más cara de
revertir, así que se construyó primero.

### El problema

Cuando muchos clientes comparten una base de datos, el riesgo no es que alguien
ataque: es que un programador escriba una consulta y **se le olvide** el «…donde
el parqueadero sea el mío». Ese olvido no produce ningún error. Simplemente
devuelve los datos de todo el mundo.

### La solución: tres roles y dos puertas

La protección vive en PostgreSQL, con seguridad a nivel de fila forzada. Trece
tablas llevan políticas que filtran por establecimiento antes de devolver nada.

| Rol de PostgreSQL | Para qué | ¿Puede saltarse el filtro? |
|---|---|---|
| `app_tenant` | Todo lo que hace un establecimiento | **No** |
| `app_platform` | El administrador general | Sí, y sólo él |
| `app_migrator` | Cambiar la estructura de las tablas | Sólo en migraciones |

Y para llegar a los datos hay **exactamente dos puertas**, ninguna otra:

- **`conAmbito(parqueaderoId, …)`** — abre una transacción con el
  establecimiento fijado. Si una consulta olvida el filtro, la base lo aplica
  igualmente.
- **`comoPlataforma(privilegio, …)`** — la puerta del administrador general.
  Cada uso queda registrado con su motivo, así que el privilegio deja rastro.

La consecuencia práctica: **el olvido deja de ser posible**. Aunque alguien
escriba mañana una consulta descuidada, la base devuelve sólo lo del
establecimiento en curso.

### Cómo se comprueba

Diecisiete archivos de pruebas están dedicados únicamente a esto. El patrón es
siempre el mismo: se crean dos establecimientos, A y B, y se comprueba que A no
alcanza absolutamente nada de B.

Y algo que importa más de lo que parece: **pedir un dato de otro establecimiento
responde exactamente igual que pedir uno inexistente**. Si respondiera distinto,
se podría averiguar qué existe probando identificadores.

## Autorización

Los permisos se declaran como datos en un único módulo, no dispersos en
condicionales por las pantallas. Añadir una operación obliga a declarar quién
puede ejecutarla: olvidarse produce un **error de compilación**, no un agujero
silencioso.

Existe una sola operación delegable —corregir un cobro cerrado—. Un
administrador puede autorizar a una persona concreta, y queda registrado que él
la autorizó. La lista de operaciones delegables es cerrada: una delegación que
no figure en ella no concede nada, por mucho que alguien inserte la fila.

## El historial es inmutable

Un movimiento con fecha de salida no se edita ni se borra. Lo impone la base de
datos con disparadores, no la buena voluntad del programador: ni siquiera la
aplicación puede modificarlo.

Si hubo un error de cobro, se emite una **corrección** que se guarda al lado,
con el importe corregido, el motivo y quién la autorizó. Los reportes usan el
importe corregido; el original sigue ahí.

El código legible del establecimiento también es inmutable de por vida, con su
propio disparador, porque aparece impreso en tiques ya entregados.

## Decisiones de diseño y su razón

| Decisión | Por qué |
|---|---|
| La tarifa se **copia** dentro del movimiento al cobrar | Subir precios no altera lo ya cobrado, y un cobro viejo se puede explicar |
| Los importes son **enteros** en pesos, nunca decimales | Los errores de punto flotante en dinero se acumulan en silencio |
| Las fechas se interpretan en la zona de Colombia | Un cobro de las 21:00 debe caer en el día correcto al cuadrar la caja |
| Cada movimiento guarda **quién hizo cada extremo** | Una entrada y su salida pueden ser de turnos distintos |
| El cálculo del cobro es una **función pura** | Se puede probar sin base de datos y da siempre el mismo resultado |

---

## Diseño de la solución (Entrega 2)

Resumen del [SDD](https://github.com/Alexander-hub-co/Fundamentos_Ing_SW/blob/main/Docs/Entrega-2/SDD.md).

**Estilo.** Capas —presentación, dominio y acceso a datos— con
Modelo-Vista-Controlador en la presentación: la vista son los componentes React,
el controlador las *Server Actions* (`acciones.ts`) y el modelo los módulos de
`src/dominio/` y `src/db/`.

**Decisiones de arquitectura.**

| Decisión | Motivo |
|---|---|
| El aislamiento entre establecimientos lo garantiza PostgreSQL con RLS | Un error en el código no puede filtrar datos de otro parqueadero |
| Tres roles de base de datos | La aplicación en marcha nunca usa el rol dueño del esquema |
| El cobro se guarda como copia dentro del movimiento | Un cambio de tarifa no altera lo ya cobrado |
| La impresión sale del navegador de la caseta | El servidor no alcanza una impresora con dirección privada del local |

**Patrones.**

| Patrón | Dónde |
|---|---|
| Strategy | Los tres modelos de tarifa: por minuto, por intervalo y primera hora y fracción |
| Singleton | El pool de conexiones a PostgreSQL (`src/db/pools.ts`) |
| GRASP Controlador | Las *Server Actions* reciben los eventos y los delegan al dominio |
| GRASP Experto | `Movimiento` sabe si está adentro y cuánto lleva; `Tarifa`, si está vigente |
| GRASP Bajo acoplamiento | La taquilla depende de la interfaz de cálculo del cobro, no de su implementación |

