# Métricas de calidad

## Qué se mide

| Métrica | Valor actual | Cómo se obtiene |
|---|---|---|
| Pruebas automatizadas | **712** | `npx vitest run` |
| Archivos de prueba | 83 | |
| Líneas de aplicación | 26 902 | |
| Líneas de prueba | 13 261 | |
| Proporción prueba / código | **1 : 2** | |
| Errores de tipos | **0** | `npx tsc --noEmit` |
| Errores de análisis estático | **0** | `npx eslint src` |
| Dependencias de producción | **6** | |
| Migraciones de base de datos | 20 | |

La proporción de una línea de prueba por cada dos de aplicación no es casual:
por este código pasa el dinero que cobra un parqueadero.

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
npx vitest run       # las 712 pruebas
npm run build        # compilación para producción
```

Las cuatro tienen que pasar antes de integrar cualquier rama.
