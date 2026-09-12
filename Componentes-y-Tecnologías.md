# Componentes y tecnologías

## La pila

| Capa | Herramienta | Por qué ésa |
|---|---|---|
| Lenguaje | **TypeScript** | Los errores de tipo salen al compilar, no delante de un cliente |
| Interfaz | **React 19** | Estándar de la industria; se puede contratar quien lo mantenga |
| Servidor | **Next.js 16** (App Router) | La página se arma en el servidor: llega dibujada y sin parpadeo |
| Base de datos | **PostgreSQL** | Es la que sabe aislar inquilinos de verdad, con seguridad a nivel de fila |
| Acceso a datos | **Drizzle ORM** | Consultas con tipos verificados; nada de SQL suelto en cadenas de texto |
| Autenticación | **better-auth** | Autenticación probada, sin inventar criptografía propia |
| Pruebas | **Vitest** | Rápido, y corre contra una base de datos real |

## Seis dependencias, y es a propósito

El proyecto tiene **seis** dependencias de producción. No hay librería de
componentes, ni de estilos, ni de gráficos.

Cada librería añadida es código ajeno que hay que mantener, actualizar y
auditar. Lo que aquí se escribió a medida —los controles, el sistema de estilos,
los gráficos de los reportes— son unas dos mil líneas, menos de lo que pesaría
cualquiera de esas dependencias, y sin la deuda de seguir su ritmo de versiones.

## Mapa de componentes

```
src/
├── app/          La interfaz: 26 pantallas y sus componentes
│   ├── (auth)/            Acceso y cambio de contraseña
│   ├── (establecimiento)/ Taquilla, configuración, reportes
│   └── (plataforma)/      Panel del administrador general
│
├── dominio/      Las reglas del negocio, en 19 áreas
│   ├── taquilla/     Resolver una placa, registrar, cobrar
│   ├── tarifas/      Declarar, versionar y calcular
│   ├── convenios/    Descuentos y su aplicación
│   ├── cobro/        El motor de cálculo, puro
│   ├── turnos/       Declaración y sesiones de turno
│   ├── cuentas/      Personas, roles y delegaciones
│   ├── reportes/     Agregaciones por período y por turno
│   └── …
│
├── db/           Esquema, migraciones y aislamiento
│   ├── esquema/      Las 17 tablas
│   ├── migraciones/  20 migraciones versionadas
│   └── ambito.ts     Las dos puertas de acceso a datos
│
└── lib/          Sesión, autorización y apariencia
```

## Las piezas que conviene conocer

### El motor de cobro

Vive en `dominio/cobro` y es una **función pura**: recibe una permanencia, una
tarifa y unos convenios, y devuelve un importe con su desglose. No toca la base
de datos ni lee el reloj por su cuenta.

Eso permite probar los bordes —el cambio de jornada, la medianoche, el tope de
tarifa plena— sin montar nada, y garantiza que el mismo caso dé siempre el mismo
resultado.

### El resolutor de la taquilla

En `dominio/taquilla`. Recibe lo que la persona escribió y decide qué significa:
una placa que no está adentro es una entrada; una que sí está es una salida; un
número corto es una ficha de bicicleta. Todo el comportamiento de «un solo
campo» sale de aquí.

### Las dos puertas de datos

En `db/ambito.ts`. Son las únicas formas de llegar a la base, y están explicadas
en [[Arquitectura y Diseño]].

## Modelo de datos

Diecisiete tablas. Las principales:

| Tabla | Qué guarda |
|---|---|
| `parqueadero` | El establecimiento: nombre, código legible, ciudad, estado |
| `usuario` / `asignacion` | Las personas y a qué parqueadero pertenecen, con qué rol |
| `tipo_vehiculo` | Automóvil, motocicleta, bicicleta |
| `tarifa` | Versionada por fechas |
| `horario` / `capacidad` | Cuándo abre y cuántos cupos tiene |
| `turno` / `sesion_turno` | El turno declarado, y cada vez que alguien lo abre |
| `convenio` | Los descuentos acordados, con sus placas o su sello |
| `movimiento` | Cada entrada y cada salida. El corazón del historial |
| `correccion` | Los arreglos a un cobro cerrado, al lado del original |
| `auditoria` | Quién hizo qué, cuándo y desde qué privilegio |

## Requisitos de ejecución

- **Node.js 20** o superior
- **PostgreSQL 16** o superior
- **npm**

El sistema funciona sin conexión a ningún servicio externo durante la atención
en taquilla: el cálculo del cobro se resuelve con datos locales.
