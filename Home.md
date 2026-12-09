# 🤖 Agentes de IA

> Aprende cómo se entrenan los modelos de IA y cómo se usan dentro de productos, herramientas y agentes. Esta wiki parte de cero y avanza hasta sistemas locales, evaluación y lectura crítica de investigación.

Esta primera versión desarrolla los dos temas del repositorio. La revisión de contenido y el desarrollo de los recursos prácticos comenzarán por **Uso de IA y agentes**. En **Fundamentos y entrenamiento de modelos de IA** queda disponible desde ahora la explicación teórica; sus prácticas se mantienen pendientes.

## 🎯 Qué encontrarás

| Bloque | Tema | Qué aprenderás | Nivel |
|---|---|---|---|
| 🧠 Modelos | [Fundamentos y entrenamiento de modelos de IA](Fundamentos-y-entrenamiento-de-modelos-de-IA) | Qué aprende un modelo, cómo funciona un LLM, cómo se entrena y evalúa, qué límites impone el hardware y en qué se diferencian familias de modelos. | Inicial → avanzado |
| 🛠️ Uso y agentes | [Uso de IA y agentes](Uso-de-IA-y-agentes) | Cómo elegir una IA, preparar contexto, añadir herramientas, diseñar agentes, usar Codex y construir una alternativa local con controles y evaluación. | Inicial → avanzado |

## 🧭 Mapa global de conocimiento

```mermaid
flowchart LR
    M["Modelo: datos, parámetros y aprendizaje"] --> A["Aplicación: contexto y herramientas"]
    A --> G["Agente: estado, acción y observación"]
    G --> E["Evaluación y controles"]
    click M "Fundamentos-y-entrenamiento-de-modelos-de-IA" "Abrir fundamentos y entrenamiento"
    click A "Uso-de-IA-y-agentes" "Abrir uso de IA y agentes"
    click G "Uso-de-IA-y-agentes#4-arquitectura-de-un-agente" "Abrir arquitectura de agentes"
```

El primer tema explica los modelos y sus límites. El segundo se puede leer de forma independiente: introduce dentro de su propia ruta las distinciones mínimas que necesita y enlaza al primero como ampliación, no como requisito.

## 📚 Ruta de lectura

1. [Qué aprende una IA](Fundamentos-y-entrenamiento-de-modelos-de-IA#1-qué-aprende-una-ia) → sigue datos, objetivos y parámetros.
2. [Anatomía de un LLM](Fundamentos-y-entrenamiento-de-modelos-de-IA#3-anatomía-de-un-llm) → conecta texto, representaciones y generación.
3. [Elegir una tarea y una IA apropiada](Uso-de-IA-y-agentes#1-elegir-una-tarea-y-una-ia-apropiada) → comienza el itinerario práctico de uso.
4. [Arquitectura de un agente](Uso-de-IA-y-agentes#4-arquitectura-de-un-agente) → comprende el ciclo de herramientas y observación.
5. Continúa por [Codex y agente local](Codex-y-agente-local), después por [Decisión, automatización y evaluación](Evaluacion-y-automatizacion).

## 🗂️ Hojas disponibles

| Hoja | Contenido | Nivel |
|---|---|---|
| [Fundamentos y entrenamiento de modelos de IA](Fundamentos-y-entrenamiento-de-modelos-de-IA) | Apartados 1–4: aprendizaje, matemáticas, LLM y entrenamiento. | Inicial → avanzado |
| [Hardware y familias de modelos](Hardware-y-familias-de-modelos) | Apartados 5–7 y Trabajo Final: recursos locales, modelos especializados, límites y lectura crítica. | Intermedio → avanzado |
| [Uso de IA y agentes](Uso-de-IA-y-agentes) | Apartados 1–4: tareas, contexto, herramientas y arquitectura de agentes. | Inicial → avanzado |
| [Codex y agente local](Codex-y-agente-local) | Apartados 5–6: trabajo con Codex y puesta en marcha de un agente local. | Inicial → avanzado |
| [Decisión, automatización y evaluación](Evaluacion-y-automatizacion) | Apartados 7–8 y Trabajo Final: decisión, automatización, calidad y seguridad. | Intermedio → avanzado |

## 🧪 Prácticas y recursos

Los ejercicios, códigos integrados, figuras y vídeos completos se desarrollarán después de revisar esta versión, subapartado por subapartado. Cada TODO de las hojas indica qué recurso queda pendiente y qué idea debe ayudar a comprobar.

El itinerario práctico comenzará por **Uso de IA y agentes**. El tema de fundamentos ya está explicado en esta primera versión, pero sus recursos prácticos quedarán en TODO mientras avanzamos por el tema 2.

## 🔗 Conexiones

- [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) — se enlazarán los contenidos de Python, Git y pruebas cuando estén disponibles y validados.
- [Visión por Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki) — posible conexión con percepción visual y sistemas multimodales.
- [ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki) y [Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki) — rutas de ampliación para agentes físicos y simulación.

## 🌐 Accesos

- 🏠 [Wiki principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
- 💻 [Repositorio](https://github.com/IvanCS-Chenfu/Agentes-de-IA)
- 🧭 [Inicio de esta wiki](Home)
