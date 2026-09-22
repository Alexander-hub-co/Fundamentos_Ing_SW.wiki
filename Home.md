# Parquivo

Sistema de gestión para parqueaderos.

**Fundamentos de Ingeniería de Software** · código 12946 · segundo semestre de 2026
Pontificia Universidad Javeriana — Bogotá

---

**Parquivo es una aplicación web para administrar parqueaderos.** Reemplaza la
libreta, la calculadora y el tarjetón de cartón con los que hoy trabaja la
mayoría de los parqueaderos pequeños y medianos del país.

Su objetivo es que todo el dinero que entra a un parqueadero quede registrado,
atribuido a alguien y explicable. Cada movimiento guarda copia de la tarifa y
del convenio que se le aplicaron, de modo que un cobro de hace un año puede
justificarse aunque la tarifa ya no exista.

Una sola instalación atiende a varios establecimientos a la vez, y cada uno
mantiene sus datos completamente separados de los demás.

---

## Navegación rápida

| Página | Qué encontrará |
|---|---|
| **[[Visión General del Proyecto]]** | Qué problema resuelve, para quién y hasta dónde llega |
| **[[Arquitectura y Diseño]]** | Cómo está organizado por dentro y por qué |
| **[[Componentes y Tecnologías]]** | Qué se usó y qué hace cada pieza |
| **[[DevOps y Automatización]]** | Ramas, pruebas y comprobaciones antes de integrar |
| **[[Diagramas del Sistema]]** | Contexto, datos, flujo de la taquilla y estados |
| **[[Gestión de Requerimientos]]** | Del requisito a la historia, al issue y a la tarea |
| **[[Métricas de Calidad]]** | Qué se mide y cuánto da hoy |

Los documentos de la entrega están en el repositorio: la
[especificación de requisitos](../blob/main/Docs/SRS/SRS-simplificado.md), las
[historias de usuario](../blob/main/Docs/Entrega-1/historias-de-usuario.md), los
[casos de uso](../blob/main/Docs/Entrega-1/casos-de-uso.md), el
[organigrama](../blob/main/Docs/Entrega-1/organigrama.md), el
[calendario](../blob/main/Docs/Entrega-1/calendario.md), el
[reporte gerencial](../blob/main/Docs/Entrega-1/reporte-gerencial.md), la
[hoja de ruta](../blob/main/Docs/Arquitectura/roadmap.md), las
[actas de reunión](../blob/main/Docs/Actas/) y la
[guía de uso](../blob/main/Docs/UserGuide/).

---

## Estado actual

| | |
|---|---|
| **Sprint en curso** | Sprint 2 — cierra el 14 de septiembre |
| **Entrega próxima** | Entrega 1, semana 7 |
| **Módulos especificados** | 5 de 5 |
| **Requisitos funcionales** | 194 |
| **Historias de usuario** | 51 |
| **Casos de uso** | 6 |
| **Actas de reunión** | 6 |
| **Pantallas diseñadas** | 26 |

### Qué está hecho

Los cinco módulos están especificados por completo: plataforma, configuración
del establecimiento, convenios, taquilla de vehículos y taquilla de bicicletas.
El Sprint 1 cerró con 18 de 18 puntos y dejó la especificación, las historias
de usuario con sus criterios de aceptación, los casos de uso y el modelo de
características.

### En qué se trabaja ahora

El Sprint 2: aislamiento entre establecimientos, autorización por rol,
autenticación y representación del dinero en enteros. Son 21 puntos y cierra el
14 de septiembre.

El aislamiento va primero por decisión del equipo: montar la frontera entre
establecimientos sobre un esquema que ya tiene movimientos y tarifas es el
trabajo que nunca se termina de hacer bien.

---

## Equipo

| Integrante | GitHub |
|---|---|
| Cristian Quevedo | [@CristianQ8907E](https://github.com/CristianQ8907E) |
| Sergio Alexander Lara Bonilla | [@Alexander-hub-co](https://github.com/Alexander-hub-co) |
| Jacob Riveros | [@JacobRiveros67](https://github.com/JacobRiveros67) |
| Santiago Arias | [@IngSantiArias](https://github.com/IngSantiArias) |

## Informacion de Intregrantes

**Docente:** Ing. Kerwin de Jesús Barros Somerson
