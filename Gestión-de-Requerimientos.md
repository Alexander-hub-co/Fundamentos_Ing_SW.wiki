# Gestión de requerimientos

## La cadena de trazabilidad

Todo requisito se puede seguir hasta el trabajo concreto que lo implementa, y al
revés: de cualquier tarea se puede subir hasta el requisito que la justifica.

```mermaid
flowchart LR
    N["Necesidad<br/>del negocio"] --> RF["Requisito<br/>funcional<br/><b>FR-xxx</b>"]
    RF --> HU["Historia<br/>de usuario<br/><b>HU-x.y.z</b>"]
    HU --> IS["Issue en<br/>GitHub"]
    IS --> TA["Tarea<br/><b>Txxx</b>"]
    TA --> PR["Prueba<br/>automatizada"]
    PR -.verifica.-> RF
```

## Los cuatro niveles

Se sigue la jerarquía vista en clase. Cada nivel agrupa al siguiente:

| Nivel | Horizonte | Cuántos | Dónde está |
|---|---|---|---|
| **Theme** | Meses | 5 | Los módulos M1 a M5 |
| **Epic** | Semanas | 20 | `Docs/Entrega-1/historias-de-usuario.md` |
| **User Story** | Días | 51 | `Docs/Entrega-1/historias-de-usuario.md` |
| **Task** | Horas | Se desglosan al planear cada sprint | `Docs/Planning/` |

## Los requisitos

**194 requisitos funcionales** y **14 no funcionales**, repartidos en cinco
módulos. Están en `Docs/SRS/SRS-simplificado.md`.

| Módulo | Requisitos funcionales |
|---|---|
| M1 · Plataforma y gestión de parqueaderos | 53 |
| M2 · Configuración del establecimiento | 68 |
| M3 · Convenios y descuentos | 20 |
| M4 · Taquilla — vehículos | 30 |
| M5 · Taquilla — bicicletas y fichas | 23 |

### Cómo se escriben

Un requisito funcional describe **una sola** cosa que el sistema debe hacer, en
voz activa, sin ambigüedad y de forma que se pueda comprobar:

> **El sistema debe** determinar, a partir de la placa escrita en el campo de la
> taquilla, si corresponde registrar una entrada o cobrar una salida.

Los no funcionales llevan además su **criterio de verificación**, que dice cómo
se demuestra que se cumple:

> **RNF-09** · El sistema debe presentar todos los textos con una relación de
> contraste mínima de 4,5:1 sobre su fondo.
> *Verificación:* cálculo de luminancia sobre cada par de colores de la paleta.

## Las historias de usuario

Todas en el formato acordado, con sus criterios de aceptación:

> **Como** operario de taquilla
> **quiero** registrar la entrada de un vehículo escribiendo únicamente su placa
> **para poder** atenderlo sin apartar la vista de la fila que espera.

Cada una cumple **INVEST**:

| Letra | Qué exige | Cómo se cumple aquí |
|---|---|---|
| **I**ndependent | Autocontenida | Cada historia se puede entregar sola |
| **N**egotiable | Captura la esencia | El detalle vive en los criterios, no en el título |
| **V**aluable | Entrega valor | Todas nombran el beneficio en el «para poder» |
| **E**stimable | Se puede estimar | Todas tienen puntos asignados |
| **S**mall | Cabe en 3 o 4 días | Ninguna abarca un módulo entero |
| **T**estable | Se puede probar | 116 criterios en Dado/Cuando/Entonces |

Los criterios de aceptación son la tercera C —*Confirmation*— y están escritos
de forma que sirven directamente como casos de prueba.

## Priorización

Se ordena por **valor, coste y riesgo**, buscando el equilibrio entre los tres.

| Prioridad | Significado | Criterio |
|---|---|---|
| **Alta** | P1 | Sin esto el parqueadero no puede operar |
| **Media** | P2 | El parqueadero opera, pero no se administra bien |
| **Baja** | P3 | Mejora la operación; se puede posponer |

La priorización **se revisa en cada iteración**, no se fija una vez al principio.

## Estimación

En **puntos de historia**, con escala de Fibonacci: 1, 2, 3, 5, 8, 13.

Los puntos miden esfuerzo relativo, no horas. Una historia de 8 puntos cuesta
aproximadamente el doble que una de 3, con independencia de quién la haga.

Las estimaciones son iniciales y se revisan en cada sesión de planeación,
mediante *planning poker*.

## Cómo se organiza el trabajo en GitHub

| Elemento | Para qué |
|---|---|
| **Etiqueta de módulo** | `M1 · plataforma` … `M5 · bicicletas` |
| **Etiqueta de prioridad** | `prioridad: alta` · `media` · `baja` |
| **Etiqueta de estimación** | `puntos: 1` … `puntos: 13` |
| **Etiqueta de tipo** | `Epica` · `Historia DU` · `Tasks` · `Pruebas` · `Diseño` |
| **Milestone** | El sprint al que pertenece |
| **Responsable** | Quién lo hace |

## Gestión del cambio

Un requisito puede cambiar. Lo que **no** cambia es el historial de lo que ya
ocurrió: si una tarifa se modifica, la versión anterior se conserva con su
periodo de vigencia, y los cobros hechos bajo ella mantienen su importe.

Esa regla —el historial es inmutable— es la que permite que los requisitos
evolucionen sin que el pasado deje de tener sentido.

---

## Estado al 23 de octubre de 2026

| | |
|---|---|
| Historias de usuario especificadas | 51, en [`historias-de-usuario.md`](https://github.com/Alexander-hub-co/Fundamentos_Ing_SW/blob/main/Docs/Entrega-1/historias-de-usuario.md) |
| Requisitos funcionales | 194 |
| Requisitos no funcionales | 14 |
| Especificación vigente | [SRS 1.1](https://github.com/Alexander-hub-co/Fundamentos_Ing_SW/blob/main/Docs/SRS/SRS-simplificado.md) |
| Tablero | [KAMBAN_FIS_2630_G#](https://github.com/users/Alexander-hub-co/projects/1) |

Las primeras historias del tablero (HU-001 a HU-010, issues #24 a #33) usan una
numeración distinta a la del documento. La
[tabla de equivalencias](https://github.com/Alexander-hub-co/Fundamentos_Ing_SW/blob/main/Docs/Entrega-1/historias-de-usuario.md#equivalencia-con-los-issues-de-github)
las relaciona. Las 39 historias del documento que no estaban en el tablero
tienen su *issue* (#125 a #163) en el milestone **Backlog**.

