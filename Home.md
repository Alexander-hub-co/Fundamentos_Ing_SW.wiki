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
| **Sprint en curso** | Sprint 3 — cierra el 28 de septiembre |
| **Sprints cerrados** | 2 de 5, con 39 de 39 puntos |
| **Velocidad medida** | 19,5 puntos por sprint |
| **Entrega próxima** | Entrega 1, semana 7 |
| **Módulos especificados** | 5 de 5 |
| **Requisitos funcionales** | 194 |
| **Historias de usuario** | 51 |
| **Casos de uso** | 6 |
| **Actas de reunión** | 6 |
| **Pantallas diseñadas** | 26 |

### Qué está hecho

Los cinco módulos están especificados por completo. Van dos sprints cerrados,
los dos con todo lo comprometido entregado:

- **Sprint 1 · 18 de 18 puntos.** Especificación de requisitos, 51 historias de
  usuario con sus criterios de aceptación, casos de uso, modelo de
  características y modelo de datos.
- **Sprint 2 · 21 de 21 puntos.** Aislamiento entre establecimientos verificado
  en la base de datos, autorización por rol en el servidor, inicio de sesión con
  cambio de contraseña obligatorio, e importes en enteros.

El código fuente ya está en el repositorio, junto con las veintitrés capturas
del sistema funcionando.

### En qué se trabaja ahora

**El Sprint 3**, que cierra el 28 de septiembre: registro de entrada de
vehículos, clasificación del tipo según la placa, rechazo de entradas duplicadas
y bloqueo de edición de los movimientos cerrados. Son 24 puntos.

Es el primer sprint que se compromete por encima de la velocidad medida, que es
de 19,5. Se sostuvo porque las cuatro historias son del mismo bloque y se apoyan
entre sí, y se dejó decidido de antemano qué se recorta si no alcanza.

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

### Cristian Quevedo

Perfil

Soy Cristian Quevedo, estudiante de cuarto semestre de Ingeniería de Sistemas en la Pontificia Universidad Javeriana, en Bogotá, Colombia. Mi graduación está prevista para 2028.
Me interesa el desarrollo de software y la creación de productos tecnológicos. Mis principales áreas de interés son la inteligencia artificial, el desarrollo web y móvil, los videojuegos, las bases de datos y el emprendimiento. Me caracterizo por ser una persona creativa, curiosa y emprendedora.
Formación académica
Actualmente curso Ingeniería de Sistemas en la Pontificia Universidad Javeriana. Durante mi formación he trabajado diferentes áreas de la informática, incluyendo programación, programación orientada a objetos, estructuras de datos, bases de datos, complejidad algorítmica y análisis y diseño de software.
Entre las áreas académicas que más me han interesado se encuentran Bases de Datos y Análisis y Diseño de Software (ADS), especialmente por su relación con la construcción y estructuración de sistemas.

Tecnologías

Cuento con un nivel intermedio en C++, Java, Python, JavaScript, TypeScript, HTML, CSS, React, Next.js, SQL, PostgreSQL, Git, GitHub y Linux.
Mi experiencia se centra principalmente en el desarrollo de aplicaciones y sistemas que integran interfaces, lógica de negocio y bases de datos.

Proyectos

Parquivo 

Parquivo es un sistema para la gestión y administración de parqueaderos. Permite controlar procesos como el registro de vehículos, entradas y salidas, cálculo de tarifas, gestión de usuarios y operadores, movimientos y jornadas de trabajo.
El sistema está diseñado para adaptarse a diferentes establecimientos y actualmente opera en su versión final.

Mblok

Mblok es una aplicación para la gestión de finanzas personales. Permite organizar ingresos, gastos y préstamos, ofreciendo una forma sencilla de centralizar y consultar esta información.

Actualmente se encuentra operativo.

Oria

Oria es un proyecto de asistente personal y académico basado en inteligencia artificial. Su propuesta consiste en adaptar la planificación y las recomendaciones a las preferencias y condiciones de cada usuario.
Entre sus funciones planteadas se encuentran la organización académica, planificación de horarios, recordatorios, gestión de actividades y recomendaciones personalizadas.

Actualmente se encuentra en etapa de desarrollo inicial.

CQS Labs

Soy el fundador de CQS Labs, una iniciativa dedicada al desarrollo de software y la creación de productos tecnológicos.
CQS Labs representa mi proyecto de emprendimiento dentro del área de software y reúne tanto el desarrollo de productos propios como la creación de soluciones tecnológicas para necesidades específicas.

Objetivos

A corto plazo, busco fortalecer mis conocimientos técnicos y desarrollar proyectos cada vez más completos.
A mediano plazo, quiero ampliar mi experiencia en el desarrollo de productos de software y continuar creando soluciones que puedan utilizarse en escenarios reales.
A largo plazo, mi principal objetivo es consolidar CQS Labs como una empresa de software y desarrollar productos tecnológicos propios.

### Jacob Riveros

Perfil

Soy Jacob Riveros, estudiante de cuarto semestre de Ingeniería de Sistemas en la Pontificia Universidad Javeriana, en Bogotá, Colombia. Mi graduación está prevista para 2028.
Me interesa el diseño, la creación de agentes de IA, el modelado de sistemas de automatización, las bases de datos y el desarrollo web. Me caracterizo por ser una persona carismática, amable y emprendedora.
**Formación académica**

Actualmente curso Ingeniería de Sistemas en la Pontificia Universidad Javeriana. Durante mi formación he trabajado en modelado de redes, programación, programación orientada a objetos, estructuras de datos, bases de datos y análisis y diseño de software.

Entre las áreas académicas que más me han interesado se encuentran Estructuras de Datos, Análisis y Diseño de Software y Bases de Datos, ya que siento que me guían hacia la ocupación futura que desearía tener.

Tecnologías

Cuento con un nivel intermedio en Java, C++, C, JavaScript, R, HTML, SQL, Git, GitHub y Linux.

Mi experiencia se centra principalmente en el entrenamiento de IA generativa, y en el desarrollo y diseño web.

Proyectos

Trankis

He participado en Trankis, una IA psicóloga que sirve para ayudar a las personas y a compañías.

Joyería Bezalel

Una joyería que ayudé a crear y cuya página web administro actualmente.

Objetivos

A corto plazo, busco mejorar mis habilidades como ingeniero de sistemas, aprendiendo y entendiendo las áreas esenciales de la ingeniería de sistemas para poder aplicarlas en el futuro.

A mediano plazo, quiero aplicar los conocimientos adquiridos a los modelos de IA, desarrollar más proyectos e involucrarme en otros para aportar el mayor potencial y colaboración posibles.

A largo plazo, mi objetivo es ser Gerente General de Infinitum SCI Tech, una empresa familiar de tecnología e inteligencia artificial, en caso de que sea necesario.

### Sergio Lara

Perfil

Soy Sergio Alexander Lara Bonilla, estudiante de cuarto semestre de Ingeniería de Sistemas en la Pontificia Universidad Javeriana, en Bogotá, Colombia. Mi graduación está prevista para 2028.
Me interesa la robotica , la creación de agentes de IA, el modelado de sistemas de automatización y algoritmos computacionales, las bases de datos y el desarrollo web. Me caracterizo por ser una persona competitiva, social y objetiva

**Formación académica**

Actualmente curso Ingeniería de Sistemas en la Pontificia Universidad Javeriana. Durante mi formación he trabajado en modelado de redes y bases de Datos, programación, programación orientada a objetos, estructuras de datos, bases de datos y análisis y diseño de software.

Entre las áreas académicas que más me han interesado se encuentran Estructuras de Datos, Análisis y Diseño de Software, Bases de Datos y matematicas 

Tecnologías

Cuento con un nivel intermedio en Java, C++, C, JavaScript, HTML, SQL, Git, Linux, Python, Micropython, ROS.

Mi experiencia se centra principalmente en el  desarrollo y diseño web y aplicaciones.

Proyectos

appConductores: Aplicacion dedicada a conductores y dueños de carros para la gestion finaciera
Nasa Space Challenge
Objetivos

A corto plazo, busco mejorar mis habilidades como ingeniero de sistemas, aprendiendo y entendiendo las áreas esenciales de la ingeniería de sistemas para poder aplicarlas en el futuro.
A mediano plazo, quiero aplicar los conocimientos adquiridos a los modelos de IA, desarrollar más proyectos e involucrarme en otros para aportar el mayor potencial y colaboración posibles.
A largo plazo, mi objetivo es ser Gerente General de Infinitum SCI Tech, una empresa familiar de tecnología e inteligencia artificial, en caso de que sea necesario.

**Docente:** Ing. Kerwin de Jesús Barros Somerson
