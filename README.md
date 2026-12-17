# Orquestador de agentes de IA con supervisión humana

> *A self-hosted orchestrator that coordinates several AI agents, with human approval at every step, full change logging and rollback.*
> *Private codebase; this repository documents the architecture, controls and test results.*

**Código privado. Demostración disponible bajo petición.**

---

## Resumen

Sistema propio para delegar tareas a agentes de IA de forma controlada. El usuario describe la tarea con sus palabras, por escrito o por voz, y un agente coordinador prepara un plan. Tras la aprobación del usuario, un agente de trabajo lo ejecuta en una copia aislada del proyecto, y ningún cambio se aplica hasta que el usuario lo da por bueno.

El sistema se ejecuta en un servidor propio siempre encendido y se usa desde el navegador del ordenador o del móvil. Está en uso diario. La versión actual es la 3.1.2.

## Problema

Los asistentes de IA que modifican archivos o ejecutan acciones suelen trabajar directamente sobre el material real. Eso plantea tres problemas:

- **Falta de control previo:** el usuario ve el resultado, no el plan.
- **Falta de trazabilidad:** es difícil saber qué cambió, por qué y con qué modelo.
- **Dependencia de un único proveedor:** si el modelo se queda sin cuota o sin sesión, el trabajo se detiene.

## Solución

- **Varios agentes coordinados, con papeles separados:** un coordinador planifica y conversa, un agente de código ejecuta y un agente ligero se ocupa de tareas menores. Cada papel tiene una lista ordenada de modelos. Si el primero no está disponible, el sistema pasa al siguiente y avisa.
- **Aprobación humana en cada paso:** plan → aprobación → ejecución aislada → revisión del cambio → «dar por bueno». Nada se aplica al material real sin las dos aprobaciones.
- **Registro y deshacer:**
  - cada tarea deja su diferencia de cambios (diff);
  - cada versión del sistema mantiene un registro de cambios de configuración con su instrucción de vuelta atrás;
  - hay copias de seguridad diarias con retención;
  - el instalador vuelve atrás solo si una actualización falla.
- **Ejecución aislada:** los agentes trabajan en una copia o rama aparte, dentro de un entorno restringido, y su salida pasa un filtro antes de llegar al usuario.
- **Despliegue en servidor propio:**
  - el coordinador vive en un equipo de bajo consumo siempre encendido;
  - un equipo de trabajo con GPU se encarga de las tareas pesadas (modelos locales, transcripción de voz) cuando está disponible;
  - la comunicación entre ambos va por una red privada cifrada.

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
    S --> R[Revisión del cambio<br/>diff]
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
| Aprobación del resultado | El cambio se revisa como diferencia (diff) y solo se aplica tras «dar por bueno». |
| Publicación automática | Desactivada por defecto. Las notas que el sistema genera por sí mismo también requieren visto bueno. |
| Guardias sobre herramientas | Cada uso de herramienta por parte de un agente pasa por un control en dos capas basado en reglas de seguridad configurables. |
| Archivos protegidos | Los cambios en archivos sensibles del propio sistema solo los aplica una persona, de forma manual. |
| Aislamiento | Los agentes trabajan en un entorno restringido y su salida se filtra antes de entregarse. |
| Registro | Hay registros de actividad, el diff de cada tarea y un registro por versión con cada cambio de sistema y su forma de deshacerlo. |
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

## Tecnología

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
[LinkedIn](https://www.linkedin.com/in/iv%C3%A1n-miura-m%C3%A1rquez-92314843b) · ivanmiuramarquez@gmail.com

© 2026 Iván Miura Márquez. Todos los derechos reservados.
