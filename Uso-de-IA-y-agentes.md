# 🛠️ Uso de IA y agentes

> Aprende a convertir tareas reales en encargos comprobables, dar contexto útil, conectar herramientas y comprender cómo un agente decide sus siguientes pasos. Este tema puede cursarse sin completar Fundamentos y entrenamiento.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Nivel | Inicial → avanzado; terminal y código se introducen cuando se necesitan. |
| Requisitos | Ninguno. Las nociones de modelo, producto, contexto y agente se explican aquí. |
| Resultado | Diseñar un flujo reproducible con controles, verificar el trabajo de Codex y construir posteriormente un agente local evaluado. |

## 🧭 Antes de leer

No necesitas conocer cómo se entrena un LLM. Basta con esta idea: un **modelo** transforma entradas en salidas; un **producto** incluye el modelo y su interfaz; un **agente** añade un programa que coordina pasos y herramientas; una **herramienta** ejecuta una operación concreta. El tema [Fundamentos y entrenamiento](Fundamentos-y-entrenamiento-de-modelos-de-IA) amplía esos conceptos y es una lectura opcional.

El hilo conductor será una tarea cotidiana y otra de programación, con datos ficticios. El modelo local candidato es compartido mediante Ollama y la carpeta `repo/modelos/`; el modelo exacto y el runtime se verificarán y aprobarán en la fase práctica. Los códigos de ejemplo integrados, figuras y vídeos completos se posponen y aparecen como TODO concretos.

## 📑 Índice maestro del tema

- [1. Elegir una tarea y una IA apropiada](#1-elegir-una-tarea-y-una-ia-apropiada)

  - [1.1. Tareas cotidianas y de programación](#11-tareas-cotidianas-y-de-programación)

  - [1.2. Modelo, producto, agente y modalidad de ejecución](#12-modelo-producto-agente-y-modalidad-de-ejecución)

- [2. Comunicarse y gestionar contexto](#2-comunicarse-y-gestionar-contexto)

  - [2.1. Prompts y criterios de éxito](#21-prompts-y-criterios-de-éxito)

  - [2.2. Tokens, ventana de contexto, archivos y recuperación](#22-tokens-ventana-de-contexto-archivos-y-recuperación)

  - [2.3. Proyectos, instrucciones persistentes y skills](#23-proyectos-instrucciones-persistentes-y-skills)

- [3. Herramientas y acceso a sistemas](#3-herramientas-y-acceso-a-sistemas)

  - [3.1. Terminal, archivos, APIs y credenciales](#31-terminal-archivos-apis-y-credenciales)

  - [3.2. MCP: servidores, herramientas y recursos](#32-mcp-servidores-herramientas-y-recursos)

  - [3.3. Skills, herramientas y automatizaciones](#33-skills-herramientas-y-automatizaciones)

- [4. Arquitectura de un agente](#4-arquitectura-de-un-agente)

  - [4.1. Estado, planificación, acción y observación](#41-estado-planificación-acción-y-observación)

  - [4.2. Harness, permisos y trazabilidad](#42-harness-permisos-y-trazabilidad)

  - [4.3. Memoria, subagentes y coordinación](#43-memoria-subagentes-y-coordinación)

- [5. Usar Codex para aprender y programar](Codex-y-agente-local#5-usar-codex-para-aprender-y-programar)

  - [5.1. Preparar tareas, contexto y límites](Codex-y-agente-local#51-preparar-tareas-contexto-y-límites)

  - [5.2. Revisar cambios, ejecutar pruebas y corregir](Codex-y-agente-local#52-revisar-cambios-ejecutar-pruebas-y-corregir)

  - [5.3. Codex en una tarea cotidiana documentada](Codex-y-agente-local#53-codex-en-una-tarea-cotidiana-documentada)

- [6. Instalar y usar un agente local](Codex-y-agente-local#6-instalar-y-usar-un-agente-local)

  - [6.1. Selección de modelo, runtime y agente](Codex-y-agente-local#61-selección-de-modelo-runtime-y-agente)

  - [6.2. Instalación y primera tarea controlada](Codex-y-agente-local#62-instalación-y-primera-tarea-controlada)

  - [6.3. Programación y vida cotidiana con el agente local](Codex-y-agente-local#63-programación-y-vida-cotidiana-con-el-agente-local)

- [7. Decisión, acción y automatización avanzada](Evaluacion-y-automatizacion#7-decisión-acción-y-automatización-avanzada)

  - [7.1. Jev, clasificadores y routers](Evaluacion-y-automatizacion#71-jev-clasificadores-y-routers)

  - [7.2. LAM y acción sobre interfaces](Evaluacion-y-automatizacion#72-lam-y-acción-sobre-interfaces)

  - [7.3. Tareas programadas y flujos largos](Evaluacion-y-automatizacion#73-tareas-programadas-y-flujos-largos)

- [8. Evaluar y proteger el sistema](Evaluacion-y-automatizacion#8-evaluar-y-proteger-el-sistema)

  - [8.1. Calidad, tiempo, coste y uso de recursos](Evaluacion-y-automatizacion#81-calidad-tiempo-coste-y-uso-de-recursos)

  - [8.2. Privacidad, inyección de instrucciones y permisos](Evaluacion-y-automatizacion#82-privacidad-inyección-de-instrucciones-y-permisos)

  - [8.3. Mejora basada en evidencia](Evaluacion-y-automatizacion#83-mejora-basada-en-evidencia)

- [Trabajo Final — Asistente local evaluado frente a Codex](Evaluacion-y-automatizacion#trabajo-final--asistente-local-evaluado-frente-a-codex)

## 🧭 Mapa del tema

```mermaid
flowchart LR
    T["Tarea y éxito"] --> C["Contexto e instrucciones"] --> H["Herramientas y permisos"] --> A["Bucle del agente"] --> V["Verificación"]
    V --> R["Medición y mejora"]
    P["Codex"] --> V
    L["Agente local"] --> H
    S["Seguridad y privacidad"] --> H
    S --> V
    click T "#1-elegir-una-tarea-y-una-ia-apropiada" "Elegir tarea"
    click C "#2-comunicarse-y-gestionar-contexto" "Contexto"
    click H "#3-herramientas-y-acceso-a-sistemas" "Herramientas"
    click A "#4-arquitectura-de-un-agente" "Arquitectura"
    click P "Codex-y-agente-local#5-usar-codex-para-aprender-y-programar" "Codex"
    click L "Codex-y-agente-local#6-instalar-y-usar-un-agente-local" "Agente local"
    click S "Evaluacion-y-automatizacion#82-privacidad-inyección-de-instrucciones-y-permisos" "Seguridad"
    click R "Evaluacion-y-automatizacion#8-evaluar-y-proteger-el-sistema" "Evaluación"
```

## 1. Elegir una tarea y una IA apropiada

Antes de escoger un modelo o instalar una herramienta, define el trabajo que quieres mejorar y cómo sabrás que ha salido bien. Una tarea pequeña y verificable hace más fácil comparar IA, código determinista, trabajo manual o un agente.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["Necesidad"] --> B["Entrada y resultado"] --> C["Restricciones y evidencia"] --> D["Solución adecuada"]
    D --> E["Criterio de aceptación"] --> B
    click A "#11-tareas-cotidianas-y-de-programación" "Tarea"
    click B "#11-tareas-cotidianas-y-de-programación" "Entrada y resultado"
    click C "#11-tareas-cotidianas-y-de-programación" "Restricciones"
    click D "#12-modelo-producto-agente-y-modalidad-de-ejecución" "Seleccionar solución"
    click E "#11-tareas-cotidianas-y-de-programación" "Criterios"
```

### 1.1. Tareas cotidianas y de programación

Una petición amplia como «ayúdame con mi trabajo» no define qué datos se procesan, qué resultado debe producirse ni cómo comprobarlo. Se convierte en una tarea al fijar entrada, transformación, salida, restricciones y criterio de aceptación.

#### Descomponer una tarea

Una ficha mínima puede incluir:

| Campo | Pregunta | Ejemplo cotidiano | Ejemplo de programación |
|---|---|---|---|
| Objetivo | ¿Qué resultado se necesita? | Resumir notas de una reunión. | Encontrar por qué falla una función. |
| Entrada | ¿Qué datos puede usar? | Notas ficticias en Markdown. | Repositorio y mensaje de error. |
| Salida | ¿Qué artefacto debe quedar? | Lista de decisiones y tareas. | Diagnóstico o cambio pequeño. |
| Restricciones | ¿Qué debe evitar? | No inventar responsables. | No modificar archivos fuera del módulo. |
| Aceptación | ¿Cómo se revisa? | Cada punto tiene evidencia en notas. | Reproducción del error y prueba que pasa. |

La tarea puede requerir comprensión de lenguaje, pero algunos pasos son deterministas: sumar cantidades, validar un esquema o comprobar un archivo suelen ser más fiables mediante código convencional. Un sistema combinado usa IA para interpretar casos ambiguos y herramientas deterministas para cálculos y validaciones.

#### Riesgo, privacidad y costo de error

Una actividad de bajo impacto permite experimentar con datos ficticios. Si una salida afecta a dinero, salud, empleo o acciones irreversibles, el umbral de revisión es mayor y quizá no convenga automatizar. La sensibilidad de datos también determina si se puede usar un servicio remoto o si se exige procesamiento local.

#### Ejemplo y TODO

En la tarea cotidiana de ordenar gastos ficticios, la IA puede clasificar descripciones; un programa debe sumar importes y contrastarlos con el total original. En la tarea de programación, la IA puede proponer un parche; una prueba reproduce el error y comprueba el cambio.

> TODO — Dos fichas de tarea: completar entrada, objetivo, restricciones, criterio de aceptación y datos permitidos para ambos casos. Se reutilizarán al comparar Codex y el agente local.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Elegir herramienta antes de definir el problema. | Escribir la ficha de tarea y comparar alternativas después. |
| Usar un prompt como criterio de éxito. | Definir un resultado externo que pueda inspeccionarse o medirse. |
| Dar datos reales innecesarios. | Sustituirlos por datos ficticios o minimizar y anonimizar la entrada. |
| Automatizar una decisión de alto impacto sin revisión. | Evaluar consecuencias y añadir supervisión o no automatizar. |

#### 💡 Resumen

Una tarea clara declara entrada, resultado, restricciones y aceptación. Para cada paso se elige IA o lógica determinista según ambigüedad, riesgo y posibilidad de verificar.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Prompts y criterios de éxito](#21-prompts-y-criterios-de-éxito) | Traduce la ficha a instrucciones para un modelo. |
| [Calidad y recursos](Evaluacion-y-automatizacion#81-calidad-tiempo-coste-y-uso-de-recursos) | Convierte la aceptación en comparación medible. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | Adecuación al contexto y análisis de riesgo según uso previsto. |
| [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | Riesgos de sistemas de aplicaciones basadas en LLM. |

### 1.2. Modelo, producto, agente y modalidad de ejecución

Para escoger una solución, conviene separar cuatro piezas. El **modelo** genera o clasifica según entradas; el **producto** integra el modelo con interfaz y servicios; el **agente** coordina acciones; el **runtime** ejecuta el modelo local o remoto. Un mismo modelo puede aparecer en productos y agentes diferentes.

#### Opciones de ejecución

| Opción | Ventajas típicas | Límites que hay que comprobar |
|---|---|---|
| Código determinista | Repetible, auditable y barato en tareas estructuradas. | Requiere reglas explícitas; no interpreta lenguaje abierto por sí solo. |
| Modelo en servicio remoto | Puede ofrecer capacidades altas sin hardware local. | Red, coste, privacidad, cuota y cambios del proveedor. |
| Modelo local | Permite operar sin enviar la inferencia a un servicio remoto y controlar versión. | Hardware, velocidad, mantenimiento y calidad pueden limitar la tarea. |
| Agente con herramientas | Puede consultar o modificar sistemas para cumplir un objetivo. | Añade permisos, errores de herramienta, costo de coordinación y riesgos. |

No todo problema necesita un agente. Si una sola llamada o una regla produce el resultado, un ciclo con herramientas añade complejidad sin beneficio. Los modelos locales tampoco garantizan privacidad completa si la aplicación usa telemetría, web o servicios externos; se debe revisar el flujo real de datos.

#### Selección práctica

Se comparan calidad mínima, latencia, costo, disponibilidad, privacidad, idioma, acceso a archivos y necesidad de herramientas. Se registra la versión del modelo y producto porque nombres iguales pueden cambiar entre versiones.

> TODO — Matriz de decisión: puntuar alternativas para las dos fichas de 1.1 y justificar por qué se usa modelo, código, servicio remoto o agente. Mostrará los compromisos en lugar de elegir por popularidad.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Llamar «agente» a cualquier chat. | Comprobar si el sistema selecciona/ejecuta acciones y recibe sus resultados. |
| Asumir que local equivale a privado por defecto. | Revisar red, logs, extensiones y servicios a los que accede el conjunto. |
| Instalar un modelo grande sin revisar memoria o tarea. | Estimar recursos y comprobar tamaño de contexto y runtime. |
| Usar un LLM para aritmética exacta sin validación. | Delegar operaciones deterministas a código y comprobar resultados. |

#### 💡 Resumen

Modelo, producto, agente y runtime son capas distintas. La opción adecuada minimiza complejidad y satisface calidad, privacidad, costo y capacidad de verificación del caso.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Selección de modelo, runtime y agente local](Codex-y-agente-local#61-selección-de-modelo-runtime-y-agente) | Desarrolla la comparación para este portátil. |
| [Modelo, objetivo, entrenamiento e inferencia](Fundamentos-y-entrenamiento-de-modelos-de-IA#12-modelo-objetivo-entrenamiento-e-inferencia) | Profundiza opcionalmente en qué es un modelo. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI: Agents guide](https://developers.openai.com/api/docs/guides/agents) | Componentes y patrones de construcción de agentes. |
| [Ollama API introduction](https://github.com/ollama/ollama/blob/main/docs/api/introduction.mdx) | Diferencia entre llamadas locales y acceso a modelos cloud en Ollama. |

### 💡 Ideas clave

- Empieza por el problema y la prueba de aceptación.
- Usa código determinista donde el resultado pueda definirse exactamente.
- Añadir herramientas y ciclos de agente amplía capacidades y también amplía superficie de fallo.

## 2. Comunicarse y gestionar contexto

Un modelo responde a la información que recibe y a la configuración del sistema. Una buena instrucción reduce ambigüedades, pero no crea evidencia ausente. El contexto incluye instrucciones, conversación, archivos recuperados y resultados de herramientas que se envían en una petición.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    G["Meta y éxito"] --> I["Instrucción"] --> C["Contexto pertinente"] --> R["Respuesta"] --> V["Verificación"]
    V --> I
    K["Conocimiento externo"] --> C
    click G "#21-prompts-y-criterios-de-éxito" "Meta"
    click I "#21-prompts-y-criterios-de-éxito" "Instrucción"
    click C "#22-tokens-ventana-de-contexto-archivos-y-recuperación" "Contexto"
    click K "#22-tokens-ventana-de-contexto-archivos-y-recuperación" "Recuperación"
    click R "#23-proyectos-instrucciones-persistentes-y-skills" "Respuesta y procedimientos"
    click V "#21-prompts-y-criterios-de-éxito" "Verificar"
```

### 2.1. Prompts y criterios de éxito

Un prompt es parte de la entrada que guía una generación. Las instrucciones eficaces especifican objetivo, material disponible, restricciones y formato. La claridad ayuda a reducir ambigüedad; no hace que datos contradictorios se vuelvan ciertos ni que el modelo compruebe por sí mismo la salida.

#### Componentes de una instrucción

1. **Objetivo:** una acción concreta («resume decisiones y tareas»).
2. **Contexto:** información necesaria y su procedencia.
3. **Restricciones:** límites («no atribuyas responsables si no figuran»).
4. **Salida:** estructura esperada, como campos o tabla.
5. **Verificación:** qué evidencia debe señalar y qué hacer si falta información.

Los ejemplos en el prompt pueden mostrar un formato o patrón, pero también inducir sesgo si solo representan casos simples. Las instrucciones en conflicto se resuelven según prioridad del producto/runtime; una práctica debe indicar qué mensaje tiene autoridad y no asumir que el modelo lo deduce.

#### Iteración controlada

Cuando una respuesta falla, anota el fallo observable y cambia una parte de la instrucción o del contexto. Mantener el mismo caso permite ver si la modificación resolvió ese error o produjo otros. Para una comparación, define antes de mirar resultados la rúbrica y las muestras.

#### TODO

> TODO — Comparación de prompts: ejecutar una versión ambigua y otra con objetivo, restricciones y evidencia sobre la misma tarea; puntuar ambas con rúbrica común. Enseñará qué mejora la especificación y qué errores persisten.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Añadir «sé preciso» sin decir cómo comprobarlo. | Definir condiciones observables o pedir referencias a la evidencia suministrada. |
| Cambiar prompt y datos simultáneamente. | Modificar una variable por iteración o registrar el cambio combinado. |
| Interpretar una buena estructura como corrección factual. | Verificar contenido y formato por separado. |
| Usar ejemplos que filtran la respuesta de prueba. | Mantener casos de evaluación separados de ejemplos proporcionados. |

#### 💡 Resumen

Un prompt define tarea y restricciones, pero la calidad depende también de datos, modelo y verificación. Iterar con ejemplos fijos permite atribuir mejor los cambios.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Fichas de tarea](#11-tareas-cotidianas-y-de-programación) | Proporcionan objetivo y criterios para el prompt. |
| [Mejora basada en evidencia](Evaluacion-y-automatizacion#83-mejora-basada-en-evidencia) | Usa fallos medidos para modificar el flujo. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI: prompting guide](https://platform.openai.com/docs/guides/prompt-engineering) | Estructuración e iteración de instrucciones en modelos de OpenAI; las recomendaciones deben verificarse para otros modelos. |
| [NIST AI RMF Playbook](https://airc.nist.gov/airmf-resources/playbook/) | Evaluación contextual de capacidades y límites. |

### 2.2. Tokens, ventana de contexto, archivos y recuperación

El modelo no recibe «todo lo que sabe la aplicación» automáticamente. El programa selecciona y envía un contexto con límite de tamaño. Una ventana larga permite incluir más material, pero no asegura que cada detalle se use correctamente.

#### Tokens y presupuesto

Tokens son unidades de texto del tokenizador del modelo; pueden ser palabras, partes, signos o espacios. La ventana de contexto suele cubrir instrucciones, historial, documentos y espacio reservado para respuesta. Si se excede el presupuesto, el sistema puede truncar, resumir o fallar; el comportamiento depende del producto.

La compactación resume historial y puede perder detalles. Una memoria persistente es otro mecanismo que guarda información para sesiones posteriores; debe aclararse qué se conserva, dónde y cómo se elimina.

#### Archivos y recuperación

Para pocos documentos, puede adjuntarse el contenido relevante. Para colecciones mayores, se indexan y recuperan fragmentos, a menudo con búsqueda léxica, vectorial o híbrida. El flujo típico es: parsear → fragmentar → indexar → buscar → seleccionar → añadir evidencia → generar. Cada etapa puede fallar: parseo incompleto, fragmento demasiado pequeño, ranking pobre o permiso incorrecto.

La respuesta debe permitir verificar qué fragmentos sustentan cada afirmación. Citar no equivale a estar respaldado: hay que comprobar que la cita existe, responde a la pregunta y no contradice otra fuente.

#### TODO

> TODO — Ejercicio con documentos ficticios: elegir fragmentos relevantes, generar una respuesta con referencias y contrastar cada afirmación con la fuente. Mostrará que la recuperación reduce búsquedas manuales, pero no garantiza una síntesis correcta.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Suponer que el chat recuerda todo sin reenviarlo. | Revisar el estado y la política de memoria del producto. |
| Aumentar contexto para resolver cualquier fallo. | Inspeccionar qué fragmento falta y si recuperación o instrucciones son mejores. |
| Tratar fragmento recuperado como evidencia suficiente. | Verificar contexto completo, fecha, fuente y afirmación respaldada. |
| Resumir hasta eliminar excepciones críticas. | Conservar referencias y comparar resumen con documento original. |

#### 💡 Resumen

Contexto es la información que llega al modelo en una ejecución; memoria es persistencia gestionada por el sistema. Recuperación selecciona material, pero las citas y conclusiones deben comprobarse.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Tokenización y embeddings](Fundamentos-y-entrenamiento-de-modelos-de-IA#31-tokenización-y-embeddings-de-texto) | Amplía qué representan tokens y embeddings. |
| [RAG y ajuste posterior](Fundamentos-y-entrenamiento-de-modelos-de-IA#42-ajuste-posterior-y-preferencias) | Distingue recuperación de actualización de parámetros. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Anthropic: Context windows](https://docs.anthropic.com/en/docs/build-with-claude/context-windows) | Componentes y límites de contexto en productos Anthropic. |
| [Lewis et al., “Retrieval-Augmented Generation”](https://arxiv.org/abs/2005.11401) | Arquitectura general que combina recuperación y generación. |

### 2.3. Proyectos, instrucciones persistentes y skills

Las instrucciones guardadas en un proyecto evitan repetir contexto estable, pero no otorgan acceso a sistemas ni ejecutan acciones. Una skill compatible suele empaquetar instrucciones y recursos reutilizables; su formato, descubrimiento y herramientas varían según el agente.

#### Qué conviene persistir

Puede ser útil guardar propósito del proyecto, convenciones, estructura de archivos, reglas de privacidad y modo de verificar cambios. Los datos temporales, secretos o información personal no deberían incluirse en instrucciones permanentes sin una necesidad clara.

Una skill describe un procedimiento reutilizable y cuándo aplicarlo. No es un modelo, un servidor MCP ni una herramienta por sí misma. Puede incluir scripts u otros recursos, pero estos solo funcionan si el agente puede acceder a ellos y su entorno los ejecuta.

#### Descubrimiento progresivo y mantenimiento

Un descriptor breve permite seleccionar una skill; el contenido detallado se lee cuando resulta pertinente. Conviene mantener nombres claros, instrucciones acotadas, entradas/salidas explícitas, ejemplos y versión. Probar con casos nuevos detecta instrucciones demasiado específicas o contradictorias.

#### TODO

> TODO — Diseñar una skill para una tarea cotidiana repetible, documentar cuándo se activa y probarla con casos no usados al escribirla. Enseñará a separar guía procedimental de datos y de capacidad de herramienta.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Esperar que una instrucción dé permiso o conectividad. | Comprobar configuración de herramientas y permisos fuera del texto. |
| Guardar secretos en archivos de instrucciones. | Usar gestor de secretos o variables de entorno protegidas. |
| Hacer una skill demasiado amplia. | Dividir por procedimiento y definir criterios de activación. |
| Suponer que toda plataforma implementa igual el formato. | Verificar soporte y rutas en documentación del agente elegido. |

#### 💡 Resumen

Las instrucciones persistentes fijan contexto estable; las skills empaquetan procedimientos. Ninguna sustituye herramientas configuradas, permisos reales ni evaluación de casos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Skills, tools y automatizaciones](#33-skills-herramientas-y-automatizaciones) | Compara procedimientos, acciones y disparadores. |
| [Harness y trazabilidad](#42-harness-permisos-y-trazabilidad) | Explica dónde se aplican reglas y permisos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Agent Skills specification](https://agentskills.io/specification) | Estructura interoperable de skills y metadatos. |
| [OpenAI: Skills in the API](https://developers.openai.com/api/docs/guides/tools-skills) | Uso de skills en la plataforma de OpenAI; la compatibilidad depende del producto. |

### 💡 Ideas clave

- La información útil debe seleccionarse, no volcarse sin criterio en el contexto.
- Memoria, archivos, recuperación y skills son mecanismos distintos.
- Las instrucciones repetibles mejoran consistencia solo si se comprueba su activación y resultado.

## 3. Herramientas y acceso a sistemas

Una respuesta de texto no modifica por sí sola el ordenador. Para leer o cambiar archivos, consultar una API o controlar una interfaz, una aplicación debe exponer una herramienta y ejecutar la operación con permisos. El modelo puede proponer una llamada; el programa decide si la acepta y cómo manejar su resultado.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    M["Modelo propone llamada"] --> S["Esquema y validación"] --> P["Permisos y política"] --> E["Ejecución"] --> O["Resultado observado"] --> M
    A["API/MCP/CLI"] --> E
    click M "#31-terminal-archivos-apis-y-credenciales" "Llamada propuesta"
    click S "#31-terminal-archivos-apis-y-credenciales" "Validar argumentos"
    click P "#32-mcp-servidores-herramientas-y-recursos" "Permisos"
    click E "#31-terminal-archivos-apis-y-credenciales" "Ejecutar herramienta"
    click O "#33-skills-herramientas-y-automatizaciones" "Observar resultado"
    click A "#32-mcp-servidores-herramientas-y-recursos" "MCP"
```

### 3.1. Terminal, archivos, APIs y credenciales

Una herramienta necesita un contrato: nombre, propósito, esquema de entradas, salida, errores y efectos secundarios. Una operación de lectura puede exponer datos; una escritura puede modificarlos. Antes de conectarla a un modelo, se prueba como función normal y se aplican validaciones deterministas.

#### CLI, archivos y HTTP

La terminal ejecuta programas con argumentos y entorno. Una API HTTP recibe solicitudes a una URL con método, encabezados y cuerpo; puede devolver datos o producir cambios. `GET` suele solicitar una representación; `POST` suele enviar datos o iniciar una acción, aunque el comportamiento exacto lo define cada API. Hay que revisar el contrato en su documentación.

La herramienta más segura tiene alcance estrecho: por ejemplo, leer solo archivos de una carpeta de ejemplo. Validar rutas evita traversal fuera de ese directorio; validar tipos y tamaños previene entradas inesperadas. Para escritura, se puede trabajar en una copia y revisar el diff.

#### Secretos y errores

Una API key permite acceso según permisos asociados. No debe escribirse en el código, logs, prompts ni repositorio. Variables de entorno pueden ayudar en ejercicios locales, pero hay que evitar imprimirlas y limitar permisos. En producción conviene un gestor de secretos.

La herramienta debe manejar timeout, códigos de estado, datos malformados y respuestas parciales. Un error debe ser legible para el agente sin revelar secretos. Registrar llamada, argumentos saneados, resultado y duración permite auditoría.

#### TODO

> TODO — Programa de solo lectura sobre datos ficticios: validar una entrada, leer un archivo permitido y devolver un resumen estructurado. Mostrará la diferencia entre describir una operación y ejecutarla, sin usar credenciales reales.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Dar acceso a toda la carpeta para una lectura pequeña. | Reducir el directorio, filtrar rutas y comprobar enlaces simbólicos. |
| Confiar en que el modelo valide argumentos. | Validarlos en el programa antes de ejecutar. |
| Guardar API keys en el prompt o el código. | Inyectarlas fuera del prompt y no registrarlas. |
| Reintentar una operación de escritura sin saber si se ejecutó. | Diseñar idempotencia o consultar estado antes de reintentar. |

#### 💡 Resumen

Herramientas son programas con entradas, salidas y efectos explícitos. El arnés valida argumentos, protege secretos y registra resultados; el modelo no sustituye esas garantías.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Harness y permisos](#42-harness-permisos-y-trazabilidad) | Añade sandbox y controles al entorno que ejecuta herramientas. |
| [MCP](#32-mcp-servidores-herramientas-y-recursos) | Estandariza el descubrimiento y uso de capacidades. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [MDN: HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods) | Semántica general de métodos HTTP y diferencias de uso. |
| [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html) | Gestión y exposición de secretos. |

### 3.2. MCP: servidores, herramientas y recursos

El Model Context Protocol (MCP) es un protocolo abierto para conectar aplicaciones de IA con fuentes de datos y herramientas. Un **host** integra la experiencia de IA; un **cliente** mantiene conexión con un servidor MCP; el **servidor** anuncia capacidades y atiende solicitudes conforme a la especificación.

#### Capacidades principales

- **Tools:** operaciones que el cliente puede presentar al modelo y ejecutar después de una decisión y controles apropiados.
- **Resources:** contenido que el servidor puede exponer para que la aplicación lo incorpore al contexto.
- **Prompts:** plantillas reutilizables que el servidor puede ofrecer al usuario o cliente.

El protocolo define intercambio y mensajes, no la calidad, seguridad ni permisos de negocio de cada servidor. Las capacidades pueden variar por versión y transporte. Antes de conectar una fuente hay que revisar quién la mantiene, qué datos recibe, qué operaciones expone y cómo se autentica.

#### Recorrido y autorización

La aplicación descubre capacidades, decide cuáles presentar y envía solicitudes. Una llamada de herramienta se valida y ejecuta según la política del cliente; la respuesta se devuelve al modelo como observación. Confirmación humana, autorización OAuth, límites de ámbito y registro dependen del cliente y del servidor. No todos los servidores pueden modificar sistemas; muchos son solo de lectura.

No se deben confundir MCP y una skill: MCP proporciona una interfaz protocolaria a capacidades externas; una skill es un paquete de instrucciones y recursos que orienta un procedimiento.

#### TODO

> TODO — Práctica con servidor MCP de prueba y solo lectura: inspeccionar capacidades, observar una solicitud y respuesta, y comprobar datos y permisos recibidos. Servirá para seguir el protocolo sin modificar servicios reales.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Creer que MCP define qué puede hacer el modelo por sí solo. | Separar protocolo, cliente, servidor, modelo y política de autorización. |
| Tratar cada herramienta anunciada como confiable. | Auditar proveedor, esquema, permisos y efectos. |
| Pensar que resource y tool son lo mismo. | Una expone/lee contenido; la otra representa una operación invocable según servidor. |
| Conectar servidores con credenciales amplias. | Reducir scopes y probar en entorno no productivo. |

#### 💡 Resumen

MCP permite descubrir e intercambiar capacidades entre aplicaciones y servidores. El protocolo no reemplaza el control de acceso, la verificación del servidor ni la aprobación de acciones.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Terminal y APIs](#31-terminal-archivos-apis-y-credenciales) | Explica la ejecución que un servidor puede encapsular. |
| [Skills, herramientas y automatizaciones](#33-skills-herramientas-y-automatizaciones) | Distingue interfaz protocolaria de procedimientos y disparadores. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [MCP specification](https://modelcontextprotocol.io/specification/latest) | Mensajes, roles, capacidades y transports del protocolo. |
| [MCP: security best practices](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices) | Recomendaciones de seguridad para implementación MCP. |

### 3.3. Skills, herramientas y automatizaciones

Una **skill** enseña cuándo y cómo seguir un procedimiento; una **tool** ejecuta una operación; una **automatización** arranca un flujo por evento o horario. Pueden combinarse: una skill describe generar un informe, una herramienta lee los datos y un planificador lo ejecuta cada mes.

#### Diferencias prácticas

| Mecanismo | Qué aporta | Ejemplo |
|---|---|---|
| Skill | Instrucciones reutilizables y recursos opcionales. | Pasos para preparar un informe con fuentes. |
| Tool/function | Operación ejecutable con argumentos y respuesta. | Leer un CSV y calcular suma. |
| Hook | Ejecuta lógica en un punto de un ciclo o herramienta específica. | Formatear antes de guardar. |
| Cron/scheduler | Dispara una ejecución según calendario. | Revisar un directorio cada noche. |
| Webhook | Notifica un evento a una URL configurada. | Iniciar flujo cuando llega una incidencia. |

Los nombres y capacidades de hooks dependen del producto; cron y webhooks son mecanismos de infraestructura, no necesariamente agentes. Un flujo programado debe definir idempotencia, reintentos, límites temporales, alertas, estado de ejecución y mecanismo para detenerlo.

#### TODO

> TODO — Tabla y flujo: clasificar escenarios según skill, herramienta, hook, cron o webhook y trazar disparador → ejecución → validación. Resolverá confusiones entre instrucciones y acciones.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Tratar una skill como si ejecutara su propio contenido. | Comprobar qué runtime carga scripts y tools. |
| Usar un agente cuando basta un cron y un script. | Elegir el mecanismo más simple que cumpla el objetivo. |
| Programar reintentos ilimitados. | Poner tope, backoff, alertas e idempotencia. |
| Asumir que hook tiene significado universal. | Consultar documentación del producto y versión. |

#### 💡 Resumen

Skills guían procedimientos, tools producen efectos y automatizaciones inician trabajos. Una arquitectura robusta delimita cada responsabilidad y define fallos y parada.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Skills persistentes](#23-proyectos-instrucciones-persistentes-y-skills) | Explica qué se incluye y cómo probar una skill. |
| [Tareas programadas y flujos largos](Evaluacion-y-automatizacion#73-tareas-programadas-y-flujos-largos) | Aplica estos disparadores en ejecuciones persistentes. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Agent Skills specification](https://agentskills.io/specification) | Formato de skill portable. |
| [Python `sched` documentation](https://docs.python.org/3/library/sched.html) | Ejemplo de scheduler determinista integrado en Python. |

### 💡 Ideas clave

- El modelo propone; el arnés valida y ejecuta.
- APIs, MCP y herramientas no son permisos automáticos: cada conexión necesita control propio.
- Procedimientos, operaciones y disparadores ocupan capas diferentes.

## 4. Arquitectura de un agente

Un agente añade control del flujo alrededor de un modelo: recibe una meta, observa estado, decide si responder o actuar, invoca herramientas y usa el resultado para el siguiente paso. No hay una única arquitectura universal; un bucle pequeño suele ser más fácil de observar y evaluar que un conjunto complejo de agentes.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    I["Objetivo y contexto"] --> M["Modelo propone paso"] --> D["Política y validación"] --> T["Tool ejecuta"] --> O["Observación"] --> M
    O -->|"objetivo cumplido"| F["Respuesta final"]
    D -->|"requiere aprobación"| H["Persona revisa"] --> D
    click I "#41-estado-planificación-acción-y-observación" "Objetivo y estado"
    click M "#41-estado-planificación-acción-y-observación" "Decisión"
    click D "#42-harness-permisos-y-trazabilidad" "Controles"
    click T "#42-harness-permisos-y-trazabilidad" "Herramienta"
    click O "#43-memoria-subagentes-y-coordinación" "Observación y memoria"
    click H "#42-harness-permisos-y-trazabilidad" "Supervisión"
    click F "#41-estado-planificación-acción-y-observación" "Finalizar"
```

### 4.1. Estado, planificación, acción y observación

Una conversación simple puede terminar con una respuesta. Un agente suele iterar porque el resultado de una acción modifica el estado disponible. Un ciclo conceptual es: definir objetivo → reunir contexto → decidir paso → validar → ejecutar → observar → evaluar parada.

#### Estado y objetivo

El estado es la información que el programa conserva para decidir el siguiente paso: petición, pasos hechos, resultados, errores y límites. El modelo puede resumirlo, pero el programa controla qué queda y qué se descarta. Objetivos vagos hacen difícil saber si se debe parar; por eso se expresan condiciones de término.

#### Planificación y ejecución

El modelo puede proponer una herramienta y argumentos. El agente verifica que la herramienta existe, que los argumentos cumplen el esquema y que la acción está autorizada. Después ejecuta la llamada y devuelve resultado al modelo. El modelo puede producir más pasos o una respuesta final.

Un ciclo debe tener límites de pasos, tokens, tiempo y costo. Una acción fallida no debe ocasionar reintentos interminables; el sistema puede pedir aclaración o escalar a una persona.

#### Ejemplo y TODO

Para resumir notas, el agente podría leer un archivo permitido, extraer decisiones y comprobar cada una contra las notas. Si no puede hallar evidencia de un responsable, marca el campo como desconocido en lugar de inventarlo.

> TODO — Diagrama de ejecución: seguir entradas, salidas y condición de parada de una tarea de 1.1, señalando dónde se valida y dónde se pide revisión humana.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Afirmar que el agente planifica de forma infalible. | Registrar y evaluar cada paso previsto y ejecutado. |
| No distinguir plan de acción realizada. | Mostrar estado y resultado de herramienta por separado. |
| Dejar bucle sin condición de parada. | Poner límite de iteraciones y criterio de éxito/abstención. |
| Usar errores de herramienta como verdad. | Verificar resultado, código de estado y consistencia con el objetivo. |

#### 💡 Resumen

El agente alterna decisiones y observaciones bajo un controlador. El programa define permisos, límites y condición de parada; el modelo aporta propuestas que deben validarse.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [MCP](#32-mcp-servidores-herramientas-y-recursos) | Una vía para descubrir herramientas externas. |
| [Harness y trazabilidad](#42-harness-permisos-y-trazabilidad) | Implementa controles alrededor de cada acción. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI: Agents guide](https://developers.openai.com/api/docs/guides/agents) | Bucle de agente, herramientas y handoffs en sistemas OpenAI. |
| [Yao et al., “ReAct: Synergizing Reasoning and Acting in Language Models”](https://arxiv.org/abs/2210.03629) | Patrón de alternar razonamiento textual y acciones observables. |

### 4.2. Harness, permisos y trazabilidad

El **harness** es el programa y entorno que conectan modelo, contexto, herramientas y controles. Define qué archivos son visibles, qué comandos se ejecutan, cómo se aplican permisos, cómo se observa el resultado y cuándo se necesita una persona. El modelo no debería tener más acceso del necesario para completar la tarea.

#### Aislamiento y privilegio mínimo

Un sandbox limita lectura/escritura, red, procesos y recursos. Las pruebas deben ejecutarse en una copia o workspace temporal. Los permisos se separan por acción: leer, escribir, borrar, ejecutar comandos, acceder a red. Operaciones destructivas o externas requieren confirmación explícita cuando corresponda.

Un prompt de «no hagas daño» no restringe técnicamente el acceso. La política debe imponerse fuera del modelo mediante el runtime, sistema operativo, credenciales acotadas y validaciones.

#### Trazas y recuperación

Una traza registra prompts relevantes (con secretos y datos sensibles saneados), llamadas, resultados, tiempos, errores y decisiones de autorización. Un diff permite revisar cambios; checkpoints o backups permiten restaurar. Las trazas también pueden introducir riesgo si contienen información sensible, por lo que su retención y acceso deben limitarse.

#### TODO

> TODO — Lista de controles aplicada a un repositorio ficticio: delimitar workspace, desactivar red innecesaria, revisar diff, ejecutar pruebas y simular recuperación. Mostrará el alcance real de cada permiso.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Confiar en el prompt como sandbox. | Verificar límites del sistema operativo/runtime. |
| Permitir acceso al HOME completo. | Crear workspace específico y limitar lecturas/escrituras. |
| Guardar traces sin saneamiento ni política de retención. | Filtrar secretos y definir duración, acceso y eliminación. |
| Ejecutar pruebas sobre producción. | Usar datos ficticios, staging o copia aislada. |

#### 💡 Resumen

El harness hace que las capacidades sean operables y controlables. El principio práctico es privilegio mínimo, aislamiento, revisión y trazabilidad útil pero segura.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Privacidad e inyección](Evaluacion-y-automatizacion#82-privacidad-inyección-de-instrucciones-y-permisos) | Analiza ataques y fronteras de confianza. |
| [Revisar cambios con Codex](Codex-y-agente-local#52-revisar-cambios-ejecutar-pruebas-y-corregir) | Usa diff y pruebas como controles prácticos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI Codex: security](https://developers.openai.com/codex/security) | Entorno, permisos y aprobaciones en Codex; las opciones dependen de la versión y plataforma. |
| [NIST SP 800-190: Application Container Security Guide](https://csrc.nist.gov/pubs/sp/800/190/final) | Aislamiento y consideraciones de contenedores como una capa posible. |

### 4.3. Memoria, subagentes y coordinación

La memoria guarda información para pasos posteriores; puede ser estado temporal de una ejecución o almacenamiento persistente entre sesiones. Los subagentes dividen tareas y producen resultados que un coordinador integra. Ambas técnicas añaden costo y posibles errores de sincronización.

#### Memoria explícita

Memoria de trabajo mantiene el estado de una ejecución, como archivos ya leídos. Memoria persistente conserva preferencias o resúmenes entre sesiones. Debe registrarse procedencia, caducidad, acceso y mecanismo de corrección/eliminación. Una memoria desactualizada puede causar errores repetidos.

#### Delegación y paralelismo

Dividir una tarea sirve cuando hay partes relativamente independientes y una interfaz clara entre ellas. Puede reducir tiempo de pared si hay paralelismo real, pero aumenta tokens, costo, necesidad de integración y riesgo de resultados contradictorios. Las tareas secuenciales o fuertemente acopladas suelen beneficiarse menos.

Un rol delegado necesita objetivo, datos permitidos, salida estructurada y criterio de aceptación. El coordinador valida resultados antes de usarlos.

#### TODO

> TODO — Comparación de una tarea individual y otra dividida en dos roles independientes; usar la misma rúbrica y registrar tiempo, calidad, duplicación y correcciones. Enseñará cuándo coordinar compensa su costo.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Guardar todos los detalles para siempre. | Definir qué información aporta valor, su caducidad y eliminación. |
| Suponer que más agentes mejoran toda tarea. | Comparar tasa de éxito y costo frente a un baseline individual. |
| Delegar sin contrato de salida. | Acordar estructura y evidencia antes de ejecutar. |
| Integrar resultados sin comprobarlos. | Validar consistencia y fuentes antes de actuar. |

#### 💡 Resumen

Memoria y subagentes son mecanismos de arquitectura, no capacidades gratuitas del modelo. Requieren controles de vigencia, privacidad, coordinación y medición comparativa.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Contexto y recuperación](#22-tokens-ventana-de-contexto-archivos-y-recuperación) | Explica el material que se envía al modelo y cómo se selecciona. |
| [Mejora basada en evidencia](Evaluacion-y-automatizacion#83-mejora-basada-en-evidencia) | Proporciona un método para decidir si la complejidad adicional ayuda. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI Agents SDK: sessions](https://openai.github.io/openai-agents-python/sessions/) | Estado conversacional y sesiones en una implementación concreta. |
| [OpenAI Agents SDK: handoffs](https://openai.github.io/openai-agents-python/handoffs/) | Delegación entre agentes en una implementación concreta. |

### 💡 Ideas clave

- El controlador y las herramientas definen la acción efectiva; el LLM solo forma parte del ciclo.
- Permisos, trazas y criterios de parada deben existir fuera de las instrucciones del modelo.
- Memoria y delegación se justifican con mejoras medidas, no por moda.

---

## ➡️ Continuar

- [Codex y agente local](Codex-y-agente-local) — prácticas de programación, tareas cotidianas y ejecución local.
- [Decisión, automatización y evaluación](Evaluacion-y-automatizacion) — medir resultados, proteger acciones y completar el Trabajo Final.
- [Inicio de esta wiki](Home)
