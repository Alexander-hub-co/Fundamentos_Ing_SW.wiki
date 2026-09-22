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
### Santiago Arias

Perfil

Soy Santiago Arias, estudiante de cuarto semestre (de un total de ocho) de Ingeniería de Sistemas en la Pontificia Universidad Javeriana, en Bogotá, Colombia.
Mis áreas de interés están centradas en infraestructura, redes, sistemas Linux, IoT y ciberseguridad. Me caracterizo por ser una persona metódica y orientada a la práctica: prefiero construir y configurar sistemas reales antes que trabajar en el diseño o modelado abstracto de software.

Formación académica

Actualmente curso Ingeniería de Sistemas en la Pontificia Universidad Javeriana. Durante mi formación he trabajado en áreas como estructuras de datos (C++), arquitectura de computadores, redes y programación orientada a objetos.
Fuera del pénsum, estoy construyendo mi propia ruta de especialización en ciberseguridad: CCNA → Security+ → GICSP, con un enfoque particular en seguridad OT/IoT y sistemas embebidos.

Tecnologías

Cuento con experiencia práctica en Linux (Debian, Kali), redes (routing/switching, VPN con Tailscale), C++, administración de servidores (Samba/NAS, Pi-hole), virtualización (VirtualBox) y herramientas de pentesting ético (Nmap, Hydra, hping3, Metasploitable 2).

Proyectos

Home Lab de Ciberseguridad e Infraestructura

Diseñé y monté un laboratorio personal compuesto por un servidor Debian headless y una máquina de ataque con Kali Linux, pensado para practicar administración de infraestructura y conceptos de pentesting en un entorno controlado y legal.
En el servidor configuré Pi-hole, Tailscale y Samba/NAS, además de máquinas virtuales con VirtualBox. En el lado ofensivo, trabajé con Nmap, Hydra y hping3 contra mi propio servidor, y usé Metasploitable 2 como objetivo de práctica.
Actualmente en desarrollo continuo, ampliando el laboratorio con nuevas prácticas de auditoría inalámbrica (ESP32 Marauder) y hardening del servidor.

Objetivos

A corto plazo, busco consolidar mi certificación CCNA y profundizar en administración de sistemas Linux e infraestructura de redes.
A mediano plazo, quiero avanzar en Security+ y GICSP, ampliando mi experiencia hacia seguridad de sistemas OT/IoT
A largo plazo, mi objetivo es especializarme en seguridad de infraestructura crítica y sistemas embebidos.

**Docente:** Ing. Kerwin de Jesús Barros Somerson
