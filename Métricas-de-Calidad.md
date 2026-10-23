# Métricas de calidad

## Qué se mide

*Conteo del 23 de octubre de 2026.*

| Métrica | Valor | Cómo se obtiene |
|---|---|---|
| Casos de prueba escritos | **660** | Bloques `it` y `test` en `tests/` |
| Archivos de prueba | 82 | `ls tests/unit tests/integracion tests/aislamiento` |
| Errores de tipos | **0** | `npm run typecheck` |
| Errores de análisis estático | **0** | `npm run lint` |
| Dependencias de producción | **6** | `package.json` |
| Migraciones de base de datos | 20 | `src/db/migraciones/*.sql` |

## Qué verifica la integración continua

En cada *push* y *pull request*, [`.github/workflows/ci.yml`](https://github.com/Alexander-hub-co/Fundamentos_Ing_SW/blob/main/.github/workflows/ci.yml)
corre en orden: instalación, preparación de la base de pruebas, verificación de
tipos, análisis estático, la **puerta de aislamiento** (pruebas que comprueban
que un establecimiento no alcanza datos de otro), el resto de las pruebas y la
compilación. Los resultados están en la pestaña
[Actions](https://github.com/Alexander-hub-co/Fundamentos_Ing_SW/actions).

## Composición de la suite

| Clase | Archivos | Qué protege |
|---|---|---|
| **Aislamiento** | 17 | Que un establecimiento no alcance nada de otro |
| **Integración** | 40 | Reglas de negocio contra PostgreSQL real |
| **Unitarias** | 25 | Cálculos puros y forma de las pantallas |
| **Herramienta** | 1 | Que el propio andamiaje de pruebas no mienta |

Las de integración corren contra una base de datos **real**. Tardan unos tres
minutos, y es el precio de comprobar que las políticas de seguridad de
PostgreSQL hacen lo que se cree.

## Accesibilidad

Todos los colores de texto se verificaron con cálculo de luminancia contra su
fondo, en los dos temas del sistema.

| Comprobación | Exigido | Resultado |
|---|---|---|
| Texto sobre fondo | 4,5 : 1 | **Cumple en ambos temas** |
| Contorno de controles | 3 : 1 | **Cumple en ambos temas** |
| Operación completa con teclado | — | La taquilla se opera sin ratón |

El contraste importa más de lo habitual aquí: una caseta se atiende de noche,
con poca luz, y a veces con una pantalla vieja.

## Seguridad

| Control | Estado |
|---|---|
| Aislamiento impuesto por la base de datos | 13 tablas con políticas a nivel de fila |
| Permisos evaluados en el servidor | En cada operación, sin excepción |
| Contraseñas | Cifradas con hash de un solo sentido |
| Intentos de acceso fallidos | Demora creciente, con tope, sin bloqueo permanente |
| Uso del privilegio de plataforma | Registrado con motivo, cuenta y fecha |
| Datos personales | Se purgan a los 12 meses, conservando el cobro |

## Deuda técnica conocida

Se registra aquí en lugar de dejarla implícita:

| Punto | Estado |
|---|---|
| Impresión térmica del comprobante | El código está escrito; falta probarlo con la impresora |
| Pantallas de la plataforma | Usan el lenguaje visual anterior al rediseño |
| Aplicación en teléfono | Funciona, pero sin aplicar las maquetas móviles una por una |

## Definición de terminado

Una historia está terminada cuando:

- [ ] Cumple todos sus criterios de aceptación
- [ ] Tiene pruebas automatizadas de la lógica principal
- [ ] Pasa la verificación de tipos y el análisis estático
- [ ] Está integrada en `develop` mediante un pull request revisado
- [ ] Su documentación está actualizada

## Cómo comprobarlo

```bash
npx tsc --noEmit     # tipos
npx eslint src       # análisis estático
npx vitest run       # toda la suite de pruebas
npm run build        # compilación para producción
```

Las cuatro tienen que pasar antes de integrar cualquier rama.
