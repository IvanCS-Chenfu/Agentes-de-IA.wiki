# 🤖 Agentes de IA

> Aprende fundamentos de los modelos de IA y cómo se usan sus modelos LLM y SLM actuales. En el tema 2 partirás de una consulta local directa, estudiarás generación, contexto, modalidades y servicio, y añadirás recuperación y capacidades de agente paso a paso, comparándolo con Codex en VS Code.

Esta primera versión desarrolla los dos temas del repositorio. El tema **Uso de IA y agentes** explica qué aportan el runtime, el servicio y el arnés a un modelo local, cómo se controla la generación, qué cambia con modelos multimodales y cómo se recuperan documentos con RAG, además de herramientas, skills y MCP. Sus recursos prácticos se realizarán progresivamente después de revisar el texto. **Fundamentos y entrenamiento de modelos de IA** mantiene su explicación teórica y deja sus prácticas pendientes.

## 🎯 Qué encontrarás

| Bloque | Tema | Qué aprenderás | Nivel |
|---|---|---|---|
| 🧠 Modelos | [Fundamentos y entrenamiento de modelos de IA](Fundamentos-y-entrenamiento-de-modelos-de-IA) | Qué aprende un modelo, cómo funciona un LLM, cómo se entrena y evalúa, qué límites impone el hardware y en qué se diferencian familias de modelos. | Inicial → avanzado |
| 🛠️ Uso y agentes | [Uso de IA y agentes](Uso-de-IA-y-agentes) | Elegir y servir modelos locales; comprender generación, formatos estructurados, multimodalidad, memoria y cachés; añadir recuperación RAG, herramientas y agentes, comparándolos con Codex en VS Code. | Inicial → avanzado |

## 🧭 Mapa global de conocimiento

```mermaid
flowchart LR
    M["Modelo: pesos y generación"] --> R["Runtime: ejecutar el modelo"]
    R --> S["Servidor y API de inferencia"]
    S --> A["Arnés: contexto y ciclo de agente"]
    A --> G["Recuperación y RAG"]
    G --> H["Herramientas: efectos sobre sistemas"]
    H --> E["Comparación, evaluación y controles"]
    click M "Fundamentos-y-entrenamiento-de-modelos-de-IA" "Abrir fundamentos y entrenamiento"
    click R "Uso-de-IA-y-agentes#12-qué-hace-un-modelo-y-qué-aporta-un-runtime" "Entender el runtime"
    click S "Uso-de-IA-y-agentes#15-servir-un-modelo-apis-streaming-y-rendimiento" "Servir el modelo"
    click A "Codex-y-agente-local#3-del-modelo-al-agente-arnés-herramientas-y-cambios" "Construir el arnés"
    click G "Codex-y-agente-local#34-recuperación-y-rag-aportar-documentos-relevantes" "Recuperar documentos con RAG"
    click H "Codex-y-agente-local#5-herramientas-apis-y-mcp" "Conectar herramientas"
    click E "Evaluacion-y-automatizacion#7-evaluación-límites-y-seguridad" "Evaluar y proteger"
```

El primer tema explica los modelos y sus límites. El segundo se puede leer de forma independiente: introduce dentro de su propia ruta las distinciones mínimas que necesita y enlaza al primero como ampliación, no como requisito.

## 📚 Ruta de lectura

1. [Qué aprende una IA](Fundamentos-y-entrenamiento-de-modelos-de-IA#1-qué-aprende-una-ia) → sigue datos, objetivos y parámetros.
2. [Anatomía de un LLM](Fundamentos-y-entrenamiento-de-modelos-de-IA#3-anatomía-de-un-llm) → conecta texto, representaciones y generación.
3. [Elegir e instalar el entorno local](Uso-de-IA-y-agentes#1-elegir-e-instalar-el-entorno-local) → parte del hardware y las tareas.
4. [Prompts, tokens y contexto](Uso-de-IA-y-agentes#2-prompts-tokens-y-ventana-de-contexto) → sigue los mensajes hasta la generación, conoce parámetros, formatos estructurados, multimodalidad y cachés.
5. Sigue por [Construir el agente local](Codex-y-agente-local) y [Evaluación y Trabajo Final](Evaluacion-y-automatizacion), que también cubre automatización y CI/CD.

## 🗂️ Hojas disponibles

| Hoja | Contenido | Nivel |
|---|---|---|
| [Fundamentos y entrenamiento de modelos de IA](Fundamentos-y-entrenamiento-de-modelos-de-IA) | Apartados 1–4: aprendizaje, matemáticas, LLM y entrenamiento. | Inicial → avanzado |
| [Hardware y familias de modelos](Hardware-y-familias-de-modelos) | Apartados 5–7 y Trabajo Final: recursos locales, modelos especializados, límites y lectura crítica. | Intermedio → avanzado |
| [Uso de IA y agentes](Uso-de-IA-y-agentes) | Apartados 1–2: hardware, modelo/runtime, servicio, memoria; prompts, tokenización, parámetros de generación, salidas estructuradas, multimodalidad y cachés. | Inicial → avanzado |
| [Construir el agente local](Codex-y-agente-local) | Apartados 3–6: arnés, RAG, archivos/terminal, Projects, skills, herramientas, API keys, MCP y comunicación multiagente. | Inicial → avanzado |
| [Evaluación y Trabajo Final](Evaluacion-y-automatizacion) | Apartado 7 y Trabajo Final: evaluación de generación, recuperación y servicio; seguridad frente a inyección de herramientas y automatización con hooks, cronjobs y CI/CD. | Intermedio → avanzado |

## 🧪 Prácticas y recursos

Los ejercicios, códigos integrados, figuras y vídeos completos se desarrollarán subapartado por subapartado después de aceptar la primera versión del tema 2. Cada TODO indica qué recurso se preparará y qué idea debe ayudar a comprobar.

El itinerario práctico comenzará por **Uso de IA y agentes**: primero se elegirá e instalará el modelo/runtime tras revisar hardware y tareas; luego se añadirá cada capacidad local de manera gradual. El tema de fundamentos ya está explicado en esta versión, pero sus recursos prácticos quedarán en TODO mientras avanzamos por el tema 2.

## 🔗 Conexiones

- [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) — se enlazarán los contenidos de Python, Git y pruebas cuando estén disponibles y validados.
- [Visión por Computador](https://github.com/IvanCS-Chenfu/Vision-por-Computador/wiki) — posible conexión con percepción visual y sistemas multimodales.
- [ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki) y [Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki) — rutas de ampliación para agentes físicos y simulación.

## 🌐 Accesos

- 🏠 [Wiki principal](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/wiki)
- 💻 [Repositorio](https://github.com/IvanCS-Chenfu/Agentes-de-IA)
- 🧭 [Inicio de esta wiki](Home)
