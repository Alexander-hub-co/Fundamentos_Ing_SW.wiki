# DevOps y automatización

## Flujo de ramas

```
main ──────────────●─────────────────●────────►  versión estable
                   ▲                 ▲
develop ───●───────┴───●─────────────┴───────►  integración
           ▲           ▲
feature/  ─┴───────    ┴──────                  una por funcionalidad
```

| Rama | Para qué | Reglas |
|---|---|---|
| `main` | Versión estable | Sólo recibe fusiones desde `develop` |
| `develop` | Integración del trabajo en curso | Recibe las ramas de funcionalidad |
| `feature/<nombre>` | Una funcionalidad concreta | Sale de `develop` y vuelve a ella |

**Nunca** se hace commit directo sobre `main` ni sobre `develop`.

### El ciclo de trabajo

```bash
git checkout develop
git pull                                  # traer lo del equipo
git checkout -b feature/mi-funcionalidad  # crear la rama
# … trabajar …
git add .
git commit -m "feat: descripción de qué cambia y por qué"
git push -u origin feature/mi-funcionalidad
# … abrir pull request hacia develop …
```

## Los mensajes de commit

Un mensaje dice **qué cambió y por qué**, no sólo qué archivos se tocaron. El
«por qué» es la memoria del proyecto: dentro de un año explicará por qué algo
está hecho como está, y evitará que alguien lo «arregle» rompiendo el motivo.

Se usa un prefijo que clasifica el cambio:

| Prefijo | Cuándo |
|---|---|
| `feat` | Una funcionalidad nueva |
| `fix` | Corrección de un fallo |
| `docs` | Sólo documentación |
| `test` | Sólo pruebas |
| `refactor` | Reorganización sin cambio de comportamiento |

## Comprobaciones antes de integrar

Cuatro, y las cuatro tienen que pasar:

```bash
npx tsc --noEmit     # verificación de tipos
npx eslint src       # análisis estático
npx vitest run       # la suite completa de pruebas
npm run build        # compilación para producción
```

## La suite de pruebas

| Clase | Archivos | Qué comprueba |
|---|---|---|
| **Aislamiento** | 17 | Que un establecimiento no alcance nada de otro |
| **Integración** | 40 | Reglas de negocio contra PostgreSQL real |
| **Unitarias** | 25 | Cálculos puros y forma de las pantallas |
| **Herramienta** | 1 | Que el propio andamiaje de pruebas no mienta |

**Las pruebas de integración corren contra PostgreSQL de verdad**, no contra una
imitación. Es más lento —la suite completa tarda unos tres minutos— pero es la
única manera de comprobar que las políticas de seguridad de la base hacen lo que
se cree que hacen.

### Pruebas de guardia

Algunas existen por errores ya cometidos. Una comprueba que ningún estilo
escrito dentro de un elemento tape una regla de la hoja de estilos: es un fallo
que rompió cuatro pantallas antes de que esa prueba existiera, y que no producía
ningún error visible.

## Base de datos

Las migraciones están versionadas y se aplican en orden. Se ejecutan con un rol
propio de PostgreSQL, distinto del que usa la aplicación en marcha: así una
aplicación comprometida no puede alterar la estructura de las tablas.

```bash
bash Script/crear-roles.sh   # crea los tres roles de PostgreSQL
npm run migrar               # aplica las migraciones pendientes
```

## Gestión del trabajo

- **Tablero:** [KAMBAN_FIS_2630_G#](https://github.com/users/Alexander-hub-co/projects/1)
- **Issues** etiquetados por módulo, prioridad y estimación en puntos
- **Sprints** de dos semanas, registrados como *milestones*
- **Ceremonias** documentadas en `Docs/`: dailys, planning, review y retrospective
