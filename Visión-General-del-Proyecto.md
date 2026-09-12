# Visión general del proyecto

## El problema

Un parqueadero cobra por tiempo. Eso, que suena simple, se complica en cuanto se
mira de cerca:

- El precio cambia con el tipo de vehículo, y a veces con la hora.
- Hay clientes con acuerdos: el comercio de al lado sella el tique y la primera
  hora no se cobra; una empresa tiene quince carros y paga a fin de mes.
- El parqueadero cierra de noche, y hay que decidir si esas horas se cobran.
- Las bicicletas no tienen placa.
- Quien atiende cambia de turno, y al final del día hay que cuadrar la caja.
- Y si un cliente discute un cobro, alguien tiene que poder explicárselo.

La mayoría de los parqueaderos resuelve esto con una libreta y una calculadora.
El resultado es que nadie sabe con certeza cuánto entró, ni por qué.

## Qué hace Parquivo

Registra cada entrada y cada salida, calcula el cobro con las reglas que el
dueño declaró, y **guarda por qué cobró lo que cobró**.

Esa última parte es la que lo distingue. Cada movimiento almacena una copia de
la tarifa y del convenio que se le aplicaron en ese instante. Subir los precios
en marzo no altera ni un peso de lo cobrado en febrero, y un cobro de hace un
año se puede explicar aunque esa tarifa ya no exista.

## Para quién

| Rol | Quién es | Qué hace en el sistema |
|---|---|---|
| **Administrador general** | Quien opera la plataforma | Da de alta establecimientos y cuentas, suspende servicios |
| **Administrador de parqueadero** | El dueño o encargado | Configura tarifas, horarios, turnos y convenios; ve reportes. Además puede atender en taquilla |
| **Operario** | Quien atiende la caseta | Registra entradas y salidas, cobra, abre y cierra su turno |

## La escena que manda sobre el diseño

Un operario, de pie en una caseta, mirando de reojo entre el carro y la
pantalla, a veces con fila. Ésa es la situación real, y decide el producto:

- **Un solo campo.** No hay botón de «entrada» ni de «salida». Se escribe la
  placa y el sistema averigua cuál de las dos corresponde.
- **El tipo se deduce de la placa.** Si termina en dígito es carro; en letra,
  moto. Nadie elige nada.
- **El total viene con su desglose.** Un número que no se puede explicar es un
  problema con gente esperando.

## Alcance

### Dentro

Registro de entradas y salidas de vehículos y bicicletas · cálculo de cobros ·
tarifas versionadas por fecha · convenios y descuentos · horarios y capacidad ·
turnos y cuadre de caja · historial inmutable · correcciones auditadas ·
reportes por día, semana, mes y turno · gestión de cuentas por establecimiento.

### Fuera

Pasarela de pagos en línea · facturación electrónica · reconocimiento
automático de placas por cámara · aplicación móvil nativa.

Están fuera por decisión, no por olvido: son lo que el producto **no** necesita
para resolver el problema que se propuso.

## Los cinco módulos

| Módulo | Responsable | Qué cubre |
|---|---|---|
| **M1** Plataforma | Administrador general | Establecimientos, cuentas, roles y aislamiento |
| **M2** Configuración | Administrador de parqueadero | Tarifas, horarios, capacidad, equipo y turnos |
| **M3** Convenios | Administrador de parqueadero | Descuentos, su cálculo y su comprobación |
| **M4** Taquilla — vehículos | Operario | Entrada, salida, cobro y turnos |
| **M5** Taquilla — bicicletas | Operario | Recepción con ficha, devolución y cobro |

## Los principios que gobiernan las decisiones

1. **Aislamiento entre parqueaderos.** Ningún establecimiento ve los datos de
   otro, ni por accidente ni por error de programación.
2. **Cero valores quemados.** Ninguna tarifa ni horario está escrito en el
   código: todo se declara por establecimiento.
3. **La taquilla es la ruta crítica.** Cada añadido a esa pantalla hay que
   justificarlo.
4. **El historial no se toca.** Un movimiento cobrado no se edita ni se borra.
5. **Alcance deliberado.** Lo que no se necesita hoy, no se construye.
