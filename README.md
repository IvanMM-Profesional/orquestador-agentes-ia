# OCP · Orquestador de agentes de IA con supervisión humana

> *Orquestador en servidor propio que coordina varios agentes de IA, con aprobación humana en cada paso, registro completo de cambios y vuelta atrás.*
> *Código privado; este repositorio documenta la arquitectura, los controles y los resultados de las pruebas.*

![Demostración: plan propuesto, aprobación humana y cola de tareas](docs/demo.gif)

**Qué problema resuelve**

Los asistentes de IA que cambian archivos suelen trabajar directamente sobre el material real: ves el resultado, no el plan.
Cuesta saber qué cambió, por qué y con qué modelo, y si ese modelo se queda sin cuota el trabajo se para.
OCP pone un coordinador, una cola y dos aprobaciones humanas entre la petición y el proyecto.

**Código privado. Demostración disponible bajo petición.**

---

## Vídeo

[▶ Ver la demostración completa (53 s)](https://ivanmm-profesional.github.io/orquestador-agentes-ia/docs/video/orquestador-agentes-ia.mp4) · [MP4 en el repositorio](docs/video/orquestador-agentes-ia.mp4)

## Capturas

| | |
|---|---|
| ![Pedir y plan propuesto](docs/capturas/01-pedir-y-plan-propuesto.png) | ![Tarea en marcha](docs/capturas/02-cola-tarea-en-marcha.png) |
| *Pides con tus palabras y el coordinador propone un plan por pasos; nada se hace hasta que lo apruebas.* | *La tarea aprobada, en marcha en la cola, con sus fases y lo que va haciendo el agente en directo.* |
| ![Informe para revisar](docs/capturas/03-informe-lista-para-revisar.png) | ![Revisión del cambio](docs/capturas/04-revision-del-cambio-diff.png) |
| *Al terminar, un informe en lenguaje llano (qué hizo, archivos, pruebas, motor) espera tu revisión.* | *«Ver cambios» enseña las diferencias exactas antes de tocar el proyecto real.* |
| ![Dada por buena y registro](docs/capturas/05-dada-por-buena-y-registro.png) | |
| *Tras «Dar por bueno», el cambio se guarda y la historia de la tarea queda registrada paso a paso.* | |

Capturas y vídeo en modo demostración, con datos inventados y sin llamar a modelos reales: el plan sale de un guion y la ejecución del agente está simulada. Las diferencias, la revisión, «Dar por bueno» y el registro son los reales del panel.

## Cómo funciona

- **Pides con tus palabras**, por escrito o por voz. El coordinador lee el proyecto, sin cambiar nada, y propone un plan.
- **Supervisión humana 1:** el plan no se ejecuta hasta que lo apruebas («Hazlo ahora» o «Cuando puedas»), o lo editas.
- **Ejecución aislada:**
  - la tarea entra en una cola persistente con prioridades;
  - un agente de código la hace en una rama aparte, pasa las pruebas del proyecto y deja un informe;
  - se puede seguir en directo y parar.
- **Supervisión humana 2:** revisas las diferencias y solo al pulsar «Dar por bueno» se guarda en el proyecto. Cada tarea deja su historia y se puede volver atrás.
- **Varios motores por papel:** cada papel (coordinador, código, tareas ligeras) tiene un orden de modelos. Si uno se queda sin cuota o sin sesión, pasa al siguiente y avisa.
- **Equipos propios:** servidor propio y uso desde el navegador. Los datos van aparte del código y una guardia de seguridad revisa cada herramienta que usa el agente.

## Resumen

Sistema propio para delegar tareas a agentes de IA de forma controlada. El usuario describe la tarea con sus palabras, por escrito o por voz, y un agente coordinador prepara un plan. Tras la aprobación del usuario, un agente de trabajo lo ejecuta en una copia aislada del proyecto, y ningún cambio se aplica hasta que el usuario lo da por bueno.

El sistema se ejecuta en un servidor propio siempre encendido y se usa desde el navegador del ordenador o del móvil. Está en uso diario. La versión actual es la 3.1.2.

## Arquitectura

```mermaid
flowchart LR
    U[Usuario<br/>navegador PC / móvil] --> P[Panel web]
    P --> C[Coordinador<br/>planifica y conversa]
    C --> Q[(Cola de tareas)]
    Q --> A1[Agente de código]
    Q --> A2[Agente ligero]
    Q --> W[Equipo de trabajo<br/>modelos locales y voz]
    A1 --> S[Copia aislada<br/>del proyecto]
    A2 --> S
    W --> S
    S --> R[Revisión del cambio<br/>diferencias]
    R --> H{Aprobación<br/>humana}
    H -- Dar por bueno --> M[Proyecto real]
    H -- Rechazar --> D[Descartar]
    C -. registro .-> L[(Registro de auditoría<br/>y copias)]
    A1 -. registro .-> L
    R -. registro .-> L

    subgraph Servidor propio
        P
        C
        Q
    end
```

- **Panel web:** interfaz para pedir tareas, revisar planes y cambios, y aprobar o rechazar. Funciona en el ordenador y en el móvil.
- **Coordinador:** recibe la petición, la convierte en un plan y la deja en la cola.
- **Cola de tareas:** persistente. Cada tarea tiene un estado: pendiente de aprobación, en curso, en revisión, aceptada o descartada.
- **Agentes:** ejecutan el plan en una copia aislada. El motor de cada papel se elige por prioridad y disponibilidad.
- **Equipo de trabajo:** recoge de la cola las tareas que requieren recursos locales: GPU, modelos locales o datos que no deben salir del equipo.

## Supervisión humana y control

| Control | Cómo se aplica |
|---|---|
| Aprobación del plan | Ninguna tarea se ejecuta sin que el usuario apruebe el plan. |
| Aprobación del resultado | El cambio se revisa como lista de diferencias y solo se aplica tras «dar por bueno». |
| Publicación automática | Desactivada por defecto. Las notas que el sistema genera por sí mismo también requieren visto bueno. |
| Guardias sobre herramientas | Cada uso de herramienta por parte de un agente pasa por un control en dos capas basado en reglas de seguridad configurables. |
| Archivos protegidos | Los cambios en archivos sensibles del propio sistema solo los aplica una persona, de forma manual. |
| Aislamiento | Los agentes trabajan en un entorno restringido y su salida se filtra antes de entregarse. |
| Registro | Hay registros de actividad, las diferencias de cada tarea y un registro por versión con cada cambio de sistema y su forma de deshacerlo. |
| Copias y vuelta atrás | Copias diarias con retención, copia previa a cada actualización y etiquetas de versión en el control de versiones. |
| Separación de datos | Los datos de uso se guardan aparte del código, con historial propio. |

## Calidad y pruebas

- **Batería automática:** alrededor de 100 pruebas funcionales, unas 35 pruebas de interfaz en navegador con Playwright y una batería específica del instalador.
- **Resultados de la versión 3.1.2:**

| Entorno | Pasan | Fallan | Omitidas |
|---|---|---|---|
| Equipo de trabajo (Windows) | 87 | 0 | 11 |
| Servidor | 82 | 0 | 16 |
| Instalador | 142 | 0 | — |

- **Pruebas de instalación limpia** en un entorno aislado de Windows (Windows Sandbox).
- **Pruebas trampa con claves señuelo** para comprobar que los agentes no filtran información.
- **Revisión independiente de la versión 3.1.2:** cuatro rondas, hasta no quedar incidencias graves ni medias abiertas.
- **Informe de cierre por versión:** cada versión se cierra con un informe y un registro de cambios.

## Tecnologías

- **Lenguajes:** Python (núcleo y servicios), JavaScript, HTML y CSS (panel), PowerShell y bash (despliegue).
- **Servicios:** servidor HTTP propio sobre la biblioteca estándar de Python y servicios del sistema en Linux.
- **Modelos de IA:** Claude y Claude Code, modelos de OpenAI y Google, y modelos locales a través de Ollama.
- **Voz:** reconocimiento con Whisper y síntesis con Piper, ambos en local.
- **Pruebas:** pytest y Playwright.
- **Instalador:** PyInstaller e Inno Setup.
- **Infraestructura:** Raspberry Pi 5 como servidor y un equipo Windows como equipo de trabajo.

## Estado

**Versión 3.1.2, desplegada y en uso diario.**

Pendiente:
- Validar en real el encendido remoto del equipo de trabajo.
- Ampliar el catálogo de aplicaciones gestionadas.
- Formalizar la política de minimización de datos hacia modelos externos.

El código es privado. Este repositorio documenta la arquitectura, los controles y los resultados de las pruebas.

## Contacto

Iván Miura Márquez · Barcelona
[LinkedIn](https://www.linkedin.com/in/iv%C3%A1n-miura-m%C3%A1rquez-92314843b) · Más proyectos en [github.com/IvanMM-Profesional](https://github.com/IvanMM-Profesional)

© 2026 Iván Miura Márquez. Todos los derechos reservados.
