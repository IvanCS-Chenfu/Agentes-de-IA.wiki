# 🛠️ Construir el agente local

> Esta hoja continúa la [elección del entorno, el runtime y el estudio del contexto](Uso-de-IA-y-agentes). Ahora seguiremos la ruta entre una respuesta del modelo y una acción, veremos cómo se recuperan documentos con RAG y añadiremos instrucciones, skills, MCP y colaboración.

⬅️ [Modelo y contexto](Uso-de-IA-y-agentes) · ➡️ [Evaluación y Trabajo Final](Evaluacion-y-automatizacion)

## 📑 Índice de esta hoja

- [3. Del modelo al agente: arnés, herramientas y cambios](#3-del-modelo-al-agente-arnés-herramientas-y-cambios)

  - [3.1. Agentes y arneses: conceptos, capas y ejemplos](#31-agentes-y-arneses-conceptos-capas-y-ejemplos)

  - [3.2. Bucle del agente y llamadas a herramientas](#32-bucle-del-agente-y-llamadas-a-herramientas)

  - [3.3. Acceso confinado a archivos y cambios revisables](#33-acceso-confinado-a-archivos-y-cambios-revisables)

  - [3.4. Terminal, permisos y supervisión](#34-terminal-permisos-y-supervisión)

  - [3.5. Recuperación y RAG: aportar documentos relevantes](#35-recuperación-y-rag-aportar-documentos-relevantes)

  - [3.6. RAG avanzado: consultas, índices y recuperación en varias etapas](#36-rag-avanzado-consultas-índices-y-recuperación-en-varias-etapas)

- [4. Instrucciones de proyecto y skills](#4-instrucciones-de-proyecto-y-skills)

  - [4.1. Archivos de instrucciones de proyecto](#41-archivos-de-instrucciones-de-proyecto)

  - [4.2. Skills: procedimientos reutilizables](#42-skills-procedimientos-reutilizables)

  - [4.3. COMPORTAMIENTO.md en el arnés de Qwen](#43-comportamientomd-en-el-arnés-de-qwen)

  - [4.4. Descubrimiento y carga de skills en el arnés de Qwen](#44-descubrimiento-y-carga-de-skills-en-el-arnés-de-qwen)

  - [4.5. Pruebas y comparación de instrucciones y skills](#45-pruebas-y-comparación-de-instrucciones-y-skills)

- [5. Herramientas, APIs y MCP](#5-herramientas-apis-y-mcp)

  - [5.1. Herramientas y APIs diseñadas para una tarea](#51-herramientas-y-apis-diseñadas-para-una-tarea)

  - [5.2. MCP: clientes, servidores y capacidades](#52-mcp-clientes-servidores-y-capacidades)

  - [5.3. Enrutamiento y cascadas entre modelos](#53-enrutamiento-y-cascadas-entre-modelos)

- [6. Comunicación y delegación entre agentes](#6-comunicación-y-delegación-entre-agentes)

  - [6.1. Roles, tareas y contratos de comunicación](#61-roles-tareas-y-contratos-de-comunicación)

  - [6.2. Estructuras de coordinación y control](#62-estructuras-de-coordinación-y-control)

  - [6.3. Ejecución secuencial, asíncrona y paralela](#63-ejecución-secuencial-asíncrona-y-paralela)

  - [6.4. Estado, arneses y canales de comunicación](#64-estado-arneses-y-canales-de-comunicación)

  - [6.5. Construir y evaluar una colaboración](#65-construir-y-evaluar-una-colaboración)

## 3. Del modelo al agente: arnés, herramientas y cambios

¿Qué convierte un modelo en parte de un agente capaz de actuar? Este apartado separa modelo, runtime, cliente, arnés, herramientas y entorno; después sigue el ciclo de ejecución, los permisos de archivos y terminal y la recuperación de información. La práctica construirá por etapas un agente local con Qwen y Ollama, con herramientas limitadas y autorización explícita por operación.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    C["Capas del agente"] --> M["Modelo, runtime y arnés"]
    M --> L["Bucle y llamadas a herramientas"]
    L --> V["Validar, pedir permiso y ejecutar"]
    V --> A["Archivos y terminal confinados"]
    A --> L
    D["Colección de documentos"] --> R["Recuperación y RAG"]
    R --> Q["Mejoras de recuperación"]
    Q --> L
    click C "#31-agentes-y-arneses-conceptos-capas-y-ejemplos" "Capas del sistema"
    click M "#31-agentes-y-arneses-conceptos-capas-y-ejemplos" "Modelo, runtime y arnés"
    click L "#32-bucle-del-agente-y-llamadas-a-herramientas" "Bucle del agente"
    click V "#34-terminal-permisos-y-supervisión" "Validar y autorizar"
    click A "#33-acceso-confinado-a-archivos-y-cambios-revisables" "Workspace y terminal"
    click D "#35-recuperación-y-rag-aportar-documentos-relevantes" "Preparar documentos"
    click R "#35-recuperación-y-rag-aportar-documentos-relevantes" "Recuperar evidencia"
    click Q "#36-rag-avanzado-consultas-índices-y-recuperación-en-varias-etapas" "Mejorar retrieval"
```

### 3.1. Agentes y arneses: conceptos, capas y ejemplos

Este subapartado responde a una pregunta básica: **¿qué hace que un modelo forme parte de un agente?** Un modelo puede generar texto, describir una imagen o producir una llamada estructurada, pero la acción observable depende también del software que lo ejecuta, conecta herramientas y controla el entorno. Usaremos Qwen servido por Ollama para separar esas responsabilidades, y ChatGPT/Codex como ejemplos de productos completos.

#### Las piezas del sistema

| Pieza | Qué aporta | Qué no implica por sí sola |
|---|---|---|
| **Modelo** | Calcula una salida a partir de una entrada: texto, tokens, imagen u otros datos que admita. | No obtiene automáticamente acceso al disco, Internet o procesos locales. |
| **Runtime** | Carga y ejecuta el modelo; ofrece una interfaz de inferencia y convierte mensajes y resultados al formato que espera el modelo. | Que acepte una llamada de herramienta no significa que ejecute esa herramienta. |
| **Cliente** | Envía peticiones al runtime o servicio y presenta la respuesta; puede ser una app, un programa Python o una interfaz web. | No necesariamente coordina un ciclo de acciones. |
| **Herramienta** | Función concreta que el sistema puede invocar, como una búsqueda, lectura de archivo o cálculo. | Su descripción en el prompt no es una barrera de seguridad. |
| **Entorno** | Recursos donde se ejecutan las operaciones: archivos, procesos, red, contenedor, máquina local o servicio remoto. | No tiene por qué ser el mismo equipo que aloja el modelo. |
| **Arnés** (*harness*) | Código y configuración que organizan la sesión: contexto, instrucciones, herramientas, permisos, validación, límites y flujo de control. | No modifica los pesos del modelo por el mero hecho de añadir contexto o herramientas. |
| **Agente** | Sistema que usa un modelo dentro de un ciclo controlado para perseguir un objetivo, observar resultados y continuar o detenerse. | No es una categoría de modelo ni una garantía de autonomía, precisión o seguridad. |

No hay una única definición universal para cada término; en esta wiki los usamos con este sentido operativo. En una llamada directa a Qwen, el cliente pide una respuesta a Ollama. En un agente, el arnés puede presentar herramientas al modelo, recibir una petición estructurada, comprobarla, pedir permiso, ejecutar la función y devolver su resultado para otro turno.

#### Qué cambia con el runtime

El runtime afecta al comportamiento práctico del sistema aunque no sea quien decide las políticas del agente:

- **Carga y ejecución:** el backend carga los pesos y ejecuta la inferencia. Hardware, memoria disponible, cuantización y backend condicionan si el modelo cabe, cuánto tarda y qué rendimiento alcanza.
- **Interfaz y formato:** el cliente debe enviar mensajes en un formato que el runtime admita; las plantillas de chat, roles, streaming y campos disponibles influyen en cómo se representa la conversación.
- **Contexto y modalidades:** el runtime configura o limita el contexto utilizable y debe soportar las entradas/salidas que se quieran usar. Que una familia de modelos admita imágenes no garantiza que cualquier versión, runtime o cliente las procese.
- **Tool calling:** Ollama puede transportar definiciones de herramientas y devolver llamadas estructuradas. Aun así, la aplicación decide qué función se invoca, valida argumentos y devuelve el resultado al modelo. El runtime ejecuta el modelo; el arnés ejecuta o delega la herramienta.

Por eso, al describir un agente hay que anotar modelo, runtime y configuración. Dos sistemas con los mismos pesos pueden diferir en formatos admitidos, contexto efectivo, herramientas, latencia y conducta del arnés. Una diferencia de resultado no demuestra por sí sola que cambiaron los pesos.

#### El arnés puede crear o adaptar un agente

Un programa sencillo alrededor de un modelo conversacional puede crear el primer ciclo agéntico: recibe una llamada de herramienta y gestiona su ejecución y el turno de seguimiento. Un arnés también puede **adaptar un sistema ya agéntico** para una tarea mediante instrucciones específicas, selección de contexto, herramientas especializadas, recuperación, validadores, límites de pasos/tiempo, gestión de errores y criterios de parada. Esa adaptación cambia el sistema desplegado y su proceso de trabajo, no los pesos, salvo que se realice además entrenamiento o ajuste.

Añadir capas no garantiza una mejora: una herramienta mal elegida puede añadir errores, el contexto irrelevante distraer y los validadores pueden rechazar salidas útiles. Se compara el sistema base y el adaptado con las mismas tareas, criterios y condiciones; se miden acierto, coste, latencia y fallos. El ejemplo práctico incremental se desarrollará en [3.2](#32-bucle-del-agente-y-llamadas-a-herramientas) y se integrará en los subapartados siguientes.

#### ChatGPT y Codex como ejemplos de capas

En la experiencia de ChatGPT, la persona interactúa con una aplicación que ya selecciona un modelo y puede ofrecer funciones como adjuntar archivos o imágenes, analizar contenido y generar imágenes. Las funciones dependen de la modalidad, modelo, plan, región y configuración de la cuenta. Adjuntar una imagen o un documento da al sistema acceso a ese archivo aportado en la conversación; no equivale a acceso general al ordenador de la persona.

Codex está orientado al trabajo de programación y puede operar con un workspace y herramientas de desarrollo bajo una política de permisos. Es útil pensar en la experiencia de Codex como un agente dentro de un entorno/harness de producto, no como “el modelo”. La documentación de la Agents API separa explícitamente harness, entorno y servidor de aplicación; eso describe esa API y no autoriza a inferir detalles internos no documentados de cada producto.

| Experiencia | Qué observa el usuario | Lectura por capas y límite |
|---|---|---|
| **Llamada directa a Qwen/Ollama** | Un cliente envía mensajes y recibe una salida. | Modelo + runtime + cliente. Sin herramientas ejecutadas por la aplicación, la respuesta queda en texto/datos. |
| **ChatGPT Chat/Work** | Conversación y, según disponibilidad, adjuntos, herramientas u otras funciones del producto. | Interfaz que combina modelo y capacidades de producto; las funciones disponibles varían. Un adjunto aportado no significa permiso para explorar el disco local. |
| **Codex** | Tarea sobre código/workspace, con resultados y acciones revisables. | Experiencia agéntica de programación con herramientas y entorno; no debe confundirse con un nombre de modelo. |
| **Agente educativo que construiremos** | Qwen propone una acción; el programa pide permiso antes de cada lectura, escritura, comando o búsqueda web. | Modelo Qwen + runtime Ollama + arnés Python + herramientas limitadas + workspace/conexión web. Las restricciones se imponen en el programa y el entorno. |

Los nombres y funciones de los modelos en ChatGPT/Codex cambian con el tiempo y dependen de plan y configuración. Las fuentes oficiales de la tabla al final describen las experiencias actuales y deben consultarse de nuevo al actualizar esta explicación.

#### Capacidad multimodal y acceso a herramientas no son lo mismo

Un modelo/runtime multimodal puede procesar una imagen enviada como entrada; un servicio puede generar una imagen o transcribir audio. En cambio, **leer cualquier archivo del ordenador**, recorrer directorios, ejecutar un programa o consultar una página web requiere una vía de acceso proporcionada por el producto o el arnés. La modalidad responde a “qué tipo de contenido puede procesar”; la herramienta y el entorno responden a “qué operación puede realizar el sistema y sobre qué recurso”.

La búsqueda web consulta fuentes en Internet durante una tarea. **RAG** prepara o consulta un corpus de documentos mediante una canalización de recuperación y aporta fragmentos al modelo. Pueden combinarse, pero no son sinónimos: el alcance de fuentes, la actualización, los permisos y las métricas de evaluación son distintos.

#### Diagramas del agente que construiremos

La arquitectura ubica el límite entre inferencia y acciones: el runtime atiende a Qwen, mientras el arnés controla las herramientas, la confirmación humana y el entorno confinado.

![Arquitectura de Qwen con Ollama, arnés Python, autorización y herramientas confinadas](figuras/uso-de-ia-y-agentes/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/1_Arquitectura_Agente_Qwen.svg)

El ciclo muestra que una petición del modelo no ejecuta nada hasta que el arnés valida y obtiene permiso; una denegación detiene esa operación.

![Ciclo de ejecución del agente con permiso previo a cada operación](figuras/uso-de-ia-y-agentes/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/1_Ciclo_Agente_Permisos.svg)

**Alcance de la práctica:** más adelante construiremos el agente local en `Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/`. Solo podrá operar sobre ese workspace y tendrá búsqueda web de solo lectura. Cada lectura, escritura, comando y búsqueda requerirá permiso previo; el programa mostrará qué operación solicita antes de ejecutarla. Este apartado presenta las capas y los límites; el código funcional comienza en 3.2.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Decir que el modelo por sí solo ha leído o modificado un archivo local. | Identificar el cliente, la herramienta que accedió al archivo y el entorno donde se ejecutó. |
| Llamar “agente” al modelo o “modelo” al producto completo. | Describir por separado pesos, runtime, arnés, herramientas y entorno. |
| Suponer que el runtime ejecuta automáticamente cada tool call. | Comprobar qué código recibe la llamada y qué componente invoca la función. |
| Creer que añadir un arnés siempre mejora la precisión. | Comparar el sistema base y el adaptado con tareas y métricas controladas. |
| Confundir subir un adjunto con dar acceso al disco completo. | Limitar la afirmación al archivo compartido y a las funciones de la experiencia utilizada. |
| Tratar RAG como sinónimo de búsqueda web. | Precisar si se consulta un corpus indexado, Internet o ambos. |

#### 💡 Resumen

El modelo produce salidas; el runtime las calcula y ofrece una interfaz; el cliente comunica y presenta; el arnés prepara el trabajo, controla el ciclo y decide cómo se usan las herramientas; el entorno es donde ocurren las operaciones. Un agente es el sistema completo organizado alrededor de un objetivo. Un arnés puede crear el ciclo o adaptar un agente existente sin cambiar sus pesos; toda mejora debe comprobarse. ChatGPT y Codex ilustran experiencias de producto con capacidades que varían, y no deben reducirse a “solo el modelo”.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Qué hace un modelo y qué aporta un runtime](Uso-de-IA-y-agentes#12-qué-hace-un-modelo-y-qué-aporta-un-runtime) | Introduce modelo/runtime antes de añadir herramientas y control de agente. |
| [Bucle del agente y llamadas a herramientas](#32-bucle-del-agente-y-llamadas-a-herramientas) | Implementa el ciclo que separa petición, autorización, ejecución y resultado. |
| [Herramientas y APIs diseñadas para una tarea](#51-herramientas-y-apis-diseñadas-para-una-tarea) | Profundiza en contratos de herramientas y su integración. |
| [RAG: aportar documentos relevantes](#35-recuperación-y-rag-aportar-documentos-relevantes) | Separa recuperación de un corpus de una búsqueda web en vivo. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI Help: ChatGPT Work y Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex) | Distingue Chat, Work y Codex y explica que modelos/opciones dependen de plan y espacio de trabajo. |
| [OpenAI Help: elegir modelo en ChatGPT](https://help.openai.com/en/articles/20001354-choosing-a-model-in-chatgpt) | Describe selección de modelo y diferencias observables entre Chat, Work y Codex. |
| [OpenAI Help: adjuntar archivos, audio y vídeo](https://help.openai.com/en/articles/8555545-uploading-files-audio-and-videos-to-chatgpt) | Explica el uso de adjuntos y que disponibilidad depende de modelo, plan y cliente. |
| [OpenAI Help: imágenes en ChatGPT](https://help.openai.com/en/articles/11084440-images-in-chatgpt) | Documenta generación y edición de imágenes como función del producto. |
| [OpenAI API: arquitectura de agentes](https://developers.openai.com/api/docs/guides/agents-api/architecture) | Separa harness, environment y application server en la arquitectura documentada de Agents API. |
| [Ollama: tool calling](https://docs.ollama.com/capabilities/tool-calling) | Muestra cómo el runtime devuelve llamadas estructuradas y la aplicación ejecuta la función y devuelve el resultado. |

### 3.2. Bucle del agente y llamadas a herramientas

El modelo puede producir una respuesta dirigida a la persona o una salida estructurada que solicita una operación. La solicitud no equivale a ejecutar la operación: el programa anfitrión debe reconocerla, validar argumentos, elegir si la permite y llamar a una implementación. Luego envía el resultado al modelo para que continúe o responda.

#### Un ciclo visible

1. El usuario propone un objetivo.
2. El arnés arma la solicitud con mensajes y herramientas habilitadas.
3. El modelo produce texto final o una llamada estructurada, por ejemplo `leer_archivo(ruta=...)`.
4. El arnés comprueba que la herramienta existe, que los argumentos cumplen el esquema y que la acción está autorizada.
5. Si se permite, el arnés llama a la función, recoge su resultado y lo agrega a la conversación.
6. El modelo recibe el resultado y puede contestar o solicitar otra acción. El arnés termina ante una condición explícita, error o límite de pasos.

La llamada estructurada sigue siendo una salida del modelo. El control de bucle, validación, ejecución, límites y retorno corresponde al programa. Una implementación debe cubrir salidas mal formadas, argumentos inválidos, errores de herramienta, intentos repetidos y solicitudes que exceden el alcance.

Ollama documenta una API de chat que puede recibir definiciones de herramientas y devolver llamadas; su ejemplo añade el resultado de la función a los mensajes y vuelve a pedir una respuesta. Esto ilustra una separación útil: el runtime puede transportar la interacción de tool calling, pero el código de la aplicación es el que decide ejecutar la función. La práctica construirá el ciclo por etapas y acabará con herramientas de archivos/terminal confinadas y búsqueda web de solo lectura; cada operación requerirá permiso previo.

En Codex se observará la secuencia disponible en el IDE: contexto incorporado, petición, actividad que muestra el producto y resultado revisable. No necesitamos suponer sus detalles internos para comparar la interfaz observable con el arnés que construiremos.

#### Implementación y recorrido observado

El programa [`2_agente_qwen.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/2_agente_qwen.py) usa `POST /api/chat` de Ollama. Envía el historial y un esquema para `leer_archivo`; el modelo puede responder con texto o con una llamada estructurada. Ollama devuelve esa llamada en `message.tool_calls`; el arnés valida nombre y argumentos, presenta la ruta y solicita permiso. Solo tras recibir la aprobación abre el archivo y añade el resultado como mensaje `tool` antes de pedir la respuesta final. Este flujo coincide con el patrón que documenta [Ollama: tool calling](https://docs.ollama.com/capabilities/tool-calling) y con el formato de la [API de chat](https://docs.ollama.com/api/chat).

El workspace se fija al directorio del programa: `3_2_Arnés/`. En el modo predeterminado, la herramienta de lectura rechaza rutas absolutas y `..`, resuelve el destino después de pedir permiso, comprueba que siga dentro de la raíz y admite archivos de texto de hasta 16 000 bytes. Cada lectura requiere aprobación nueva. El modo opcional `--enable-write` se explica y prueba en el [3.3](#33-acceso-confinado-a-archivos-y-cambios-revisables); terminal y búsqueda web siguen deshabilitadas.

La guía [`README.md`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/README.md) explica cómo iniciar las comprobaciones simuladas y ejecutar la prueba real. [`dato_sintetico.txt`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/dato_sintetico.txt) contiene el dato inventado. [`2_resultados_agente_qwen.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/2_resultados_agente_qwen.json) conserva la configuración y las observaciones.

#### Preparar Ollama y ejecutar el cliente

Los pesos del modelo ya estaban en el almacén local compartido `repo/modelos/almacen/`; el programa no los descarga. Desde la raíz de un clon de `Agentes-de-IA`, inicia Ollama en una primera terminal con la variable apuntando a ese almacén:

```bash
export OLLAMA_MODELS="$(pwd)/modelos/almacen"
ollama serve
```

Mantén esa terminal abierta. En el workspace en que se ejecutó esta prueba, el comando fue:

```bash
env OLLAMA_MODELS=/home/chenfu/Wiki/repositorios/Agentes-de-IA/repo/modelos/almacen ollama serve
```

La ruta absoluta cambia según dónde esté el repositorio. Si ya hay un servidor Ollama en `127.0.0.1:11434`, hay que detenerlo y reiniciarlo con `OLLAMA_MODELS` apuntando al almacén deseado; definir la variable solo en la terminal de Python no cambia el proceso servidor.

En una segunda terminal, desde la raíz del clon, entra en la carpeta del ejercicio, comprueba el modelo y ejecuta el cliente:

```bash
cd uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés
ollama list
python3 2_agente_qwen.py --self-check
python3 2_agente_qwen.py --message 'Lee dato_sintetico.txt y dime el código de referencia.'
```

`--self-check` usa respuestas y lectores falsos: no llama a Ollama ni abre archivos reales. La última orden sí inicia la conversación. El cliente envía `POST /api/chat` a `127.0.0.1:11434`; Ollama carga `qwen3.5:9b` al recibir la petición si el modelo aún no está residente. No se ejecutó `ollama run`: el programa Python es el cliente de la API local.

> [!NOTE]
> La ejecución medida abajo se hizo antes de añadir `COMPORTAMIENTO.md` en el 4.3. Si la repites ahora, la norma del proyecto se incorpora por defecto; usa `--without-comportamiento` para reproducir una ejecución sin esa norma.

**Ejecución real:** Qwen3.5 9B `Q4_K_M`, Ollama 0.40.21 en CPU, contexto 4096, temperatura 0 y `think=false`. Ante «Lee `dato_sintetico.txt` y dime el código de referencia», la primera respuesta tardó 45,812 s de pared (`total_duration` de Ollama: 45,703 s) y pidió la herramienta para `dato_sintetico.txt`. El programa esperó aprobación; tras autorizarla, leyó 199 bytes. La siguiente respuesta tardó 8,862 s (`total_duration`: 8,846 s) y devolvió **LIMA-482**.

El programa registró 58,246 s para la operación completa de herramienta, pero ese total **incluye la espera de aprobación** y no mide el acceso al disco por separado. La primera llamada fue la primera inferencia después de iniciar Ollama y puede incluir carga/calentamiento; la respuesta final reutilizó el modelo cargado y parte del contexto. Una ejecución ilustrativa no permite comparar rendimiento general.

| Comprobación | Resultado |
|---|---|
| Ciclo real: llamada, permiso, lectura y respuesta | Qwen propuso `leer_archivo`; no hubo acceso hasta que se autorizó; respondió correctamente `LIMA-482`. |
| Aprobación previa en el ciclo simulado | El lector falso se invocó después de la función de permiso. |
| Denegación simulada | La operación terminó denegada y el lector falso no se llamó. |
| Ruta `../fuera.txt` | Rechazada antes del permiso y sin lector. |
| Argumentos extra (`path` más otro campo) | Rechazados por el esquema antes de pedir permiso. |
| Respuesta mal formada | El bucle se detuvo sin ejecutar ninguna herramienta. |
| Límite de pasos | La llamada pendiente del último turno no se ejecutó. |

Las últimas seis comprobaciones usan un cliente y lector falsos mediante `--self-check`; prueban las barreras del programa, no la conducta de Qwen. El ciclo real sí se ejecutó una vez con el modelo instalado.

El [diagrama de ciclo y permisos del 3.1](#31-agentes-y-arneses-conceptos-capas-y-ejemplos) muestra el recorrido general; esta implementación aporta las llamadas, la aprobación y la respuesta que se observaron en una ejecución local.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Ejecutar cualquier texto que parezca una llamada. | Exigir estructura válida, nombre de herramienta registrado, esquema y autorización. |
| Dar por terminada una tarea cuando el modelo emitió una solicitud. | Esperar el resultado de la herramienta y verificar el estado producido. |
| Repetir llamadas indefinidamente ante errores. | Definir un límite de pasos, reintentos y condición de parada. |
| Asumir que una descripción de herramienta restringe realmente el acceso. | Aplicar la restricción en el código y en el sistema operativo. |

#### 💡 Resumen

Un agente nace cuando una aplicación organiza un ciclo y conecta salidas del modelo con herramientas reales. El programa, no el texto generado, ejecuta y controla esa acción.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Qué hace un modelo y qué aporta un runtime](Uso-de-IA-y-agentes#12-qué-hace-un-modelo-y-qué-aporta-un-runtime) | Explica por qué una salida no modifica por sí sola el ordenador. |
| [Herramientas y APIs](#51-herramientas-y-apis-diseñadas-para-una-tarea) | Detalla contratos y validación de funciones disponibles al agente. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ollama: tool calling](https://docs.ollama.com/capabilities/tool-calling) | El ejemplo recibe una llamada, ejecuta la función en la aplicación, agrega el resultado y vuelve a consultar al modelo. |
| [OpenAI: Building agents](https://developers.openai.com/api/docs/guides/agents) | Componentes y patrones de agentes con herramientas y control de flujo. |

### 3.3. Acceso confinado a archivos y cambios revisables

El 3.2 dio al arnés una herramienta de lectura aprobada. Aquí el mismo bucle añade escritura revisable: Qwen propone una ruta y un contenido, el arnés muestra qué cambiaría y solicita permisos separados para inspeccionar el destino y para guardar la modificación. Una llamada del modelo nunca escribe por sí sola.

#### Del bucle de lectura a la escritura

La herramienta `escribir_archivo` sigue estos pasos:

1. Valida el nombre de herramienta, los argumentos, el tamaño y la ruta relativa.
2. Pide permiso para leer/inspeccionar el destino y preparar el diff. Si el archivo ya existe, solo lo abre después de esa aprobación; si no existe, el diff se genera desde `/dev/null`.
3. Muestra el diff completo y pide una autorización nueva para escribir esa versión concreta.
4. Si se deniega cualquiera de los permisos, no escribe. Si se aprueba, resuelve de nuevo la ruta dentro de `3_2_Arnés/` y guarda el texto UTF-8 de forma atómica; si el archivo cambió tras revisar el diff, cancela.
5. Devuelve al modelo el resultado de la herramienta para que pueda continuar el ciclo.

No se permiten rutas absolutas, `..`, enlaces simbólicos que resuelvan fuera de la raíz, archivos no regulares ni contenido superior a 16 000 bytes. Esta comprobación reduce el alcance, pero no sustituye un sandbox del sistema operativo frente a procesos hostiles o carreras del filesystem. No se añade borrado ni ejecución de código en este subapartado.

#### Crear un programa de suma

La práctica continúa en el mismo arnés del 3.2. En modo normal, el programa sigue siendo de solo lectura. `--enable-write` incorpora explícitamente la herramienta de escritura:

```bash
python3 2_agente_qwen.py --enable-write --message 'Crea 3_suma.py con una función sumar(a, b) y un programa de consola que reciba dos números y muestre su suma. Usa argparse y Python estándar. No lo ejecutes.'
```

El modo se activa en [el código del agente](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/2_agente_qwen.py). La ejecución se conserva en [los resultados JSON](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/3_resultados_edicion.json), el [archivo de suma](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/3_suma.py) y la [guía del ejercicio](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/README.md).

Qwen prepara el contenido de `3_suma.py`. El arnés pide permiso para leer/inspeccionar ese destino y elaborar el diff; después de enseñarlo, pregunta por separado si autorizas la escritura. Un `s` en la primera pregunta no aprueba la segunda. La denegación deja el archivo sin cambios. La opción `--self-check` permite recorrer escenarios de permiso y denegación sin consultar Qwen ni leer/escribir contenido de archivos reales:

```bash
python3 2_agente_qwen.py --self-check
```

El archivo creado en la ejecución real contiene esta función y una interfaz de consola con dos argumentos numéricos:

```python
import argparse


def sumar(a, b):
    """Calcula la suma de dos números."""
    return a + b


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="Suma dos números.")
    parser.add_argument("a", type=float, help="Primer número")
    parser.add_argument("b", type=float, help="Segundo número")
    args = parser.parse_args()

    resultado = sumar(args.a, args.b)
    print(f"{args.a} + {args.b} = {resultado}")
```

La llamada `python3 3_suma.py 12 15` y la comprobación de su salida se realizan en el [3.4, sobre terminal y supervisión](#34-terminal-permisos-y-supervisión).

#### Resultado de la prueba con Qwen

La petición se envió a Qwen3.5 9B `Q4_K_M` mediante Ollama 0.40.21 en CPU, con contexto 4096, temperatura 0 y `think=false`. Qwen propuso `escribir_archivo` para `3_suma.py`. Tras aprobar la lectura para el diff y luego la escritura de ese contenido, el arnés creó un archivo de 442 bytes. Se volvió a leer con permiso, se validó su sintaxis Python y el SHA-256 coincidió con el contenido aprobado.

| Comprobación | Resultado |
|---|---|
| Llamada real de Qwen | Propuso `escribir_archivo(path="3_suma.py", content=...)`. La primera respuesta tardó 83,762 s de pared; Ollama informó `total_duration=83,669 s`. Era la primera inferencia del servidor recién iniciado y puede incluir carga/calentamiento. |
| Permisos reales | La lectura para preparar el diff y la escritura recibieron aprobaciones distintas. El diff mostraba creación desde `/dev/null`. |
| Archivo creado | `3_suma.py`, 442 bytes; hash `8220a82ec158ab50acec546de0835941183dd42e2d57df58d9354fcfe426770a`. Lectura de verificación autorizada; sintaxis válida. |
| Escritura denegada | Simulada con un escritor falso; no se modificó ningún archivo. |
| Ruta `../fuera.py` | Rechazada en la comprobación simulada, antes de pedir permisos o escribir. |
| Ciclo real completo posterior | En una segunda sesión, Qwen solicitó leer `3_suma.py` (87,141 s; Ollama 87,086 s), luego propuso el mismo contenido con `escribir_archivo` (117,494 s; 117,433 s). Tras otra lectura aprobada, el diff resultó idéntico: `unchanged=true`, `written=false`. Qwen recibió el resultado y respondió (46,789 s; 46,780 s). |
| Esperas de autorización | Las dos operaciones de herramienta duraron 33,076 s y 29,150 s; incluyen la espera humana y no son tiempos de disco. |
| Ayuda ya presente | Al pedir a Qwen que añadiera descripción y `help` a `argparse`, leyó el archivo con permiso y constató que ya existían; no propuso diff ni escribió. Respuestas: 72,185 s antes de la lectura y 65,044 s después; la herramienta de lectura duró 87,212 s, incluida la espera. |
| Edición defectuosa denegada | En otra sesión, Qwen solicitó añadir anotaciones de tipo, pero el diff también cambiaba `if __name__ == "__main__":` por `if __name__ == "main__":`. La lectura y la revisión del diff se autorizaron; la escritura se denegó y el archivo quedó intacto. Tras la denegación, Qwen respondió incorrectamente que había corregido la guarda. |
| Ciclo simulado | `--self-check` también recorre el ciclo completo con clientes y escritor falsos; es una simulación separada de la sesión real descrita arriba. |

En la primera sesión de creación, la interfaz se interrumpió después de la aprobación de escritura; el guardado se completó después con el mismo escritor atómico y verificando que el diff coincidiera exactamente con el aprobado. Para comprobar la continuación real del bucle, se hizo después la sesión completa de la tabla: Qwen leyó el archivo, propuso una escritura sin cambios y formuló una respuesta final al recibir `unchanged=true`. Es una demostración, no una evaluación de calidad general.

El intento denegado muestra por qué se revisa el diff completo: una mejora pequeña puede incluir cambios colaterales que rompan el programa, y la respuesta del modelo tras una denegación también debe contrastarse con el archivo real.

#### Comparación de código con GPT-6 Luna mediante Codex CLI

Se pidió a Codex CLI que generara el mismo programa desde cero. Se usó `gpt-6-luna`, Codex CLI 0.177.4, esfuerzo `none`, sesión efímera y sandbox `read-only`. El prompt prohibía leer o modificar archivos y ejecutar comandos; Codex devolvió el código en su respuesta. Tras revisarlo, se guardó esa respuesta como `3_suma_codex.py` con autorización del usuario. **Codex CLI no escribió directamente el archivo** en esta prueba.

```python
import argparse


def sumar(a, b):
    return a + b


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("a", type=float)
    parser.add_argument("b", type=float)
    args = parser.parse_args()

    print(f"{args.a} + {args.b} = {sumar(args.a, args.b)}")


if __name__ == "__main__":
    main()
```

La implementación de Codex también define `sumar(a, b)`, acepta dos argumentos `float` y muestra la operación y el resultado. Qwen añadió un docstring y descripciones de uso en `argparse`; Codex organizó el punto de entrada en `main()`. Ambos códigos pasaron un parseo de sintaxis; ninguno se ejecutó.

| Aspecto | Qwen con arnés local | GPT-6 Luna mediante Codex CLI |
|---|---|---|
| Cómo recibió la tarea | Prompt de `--message`; Qwen pidió herramientas estructuradas `leer_archivo` y `escribir_archivo`. | Prompt enviado a `codex exec`; devolvió el código en la respuesta. |
| Acceso al archivo | El arnés confinó rutas a `3_2_Arnés/` y solicitó autorización antes de cada lectura y escritura. | Esta comparación usó sandbox `read-only`; Codex no abrió ni escribió archivos. El código de respuesta se guardó después, con autorización, para conservar la comparación. |
| Resultado conservado | [`3_suma.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/3_suma.py). | [`3_suma_codex.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/3_suma_codex.py). |
| Evidencia | Escritura real aprobada y, en una sesión posterior, respuesta final real tras una llamada sin cambios. | Propuesta de código en la respuesta de Codex; esta prueba no evalúa una edición directa de archivos por Codex. |

La comparación examina una sola tarea y no permite concluir que un modelo sea mejor en general. Codex informó 3 621 tokens para su turno; esa métrica incluye su cliente/arnés y no es comparable directamente con `total_duration` de Ollama. El usuario decidió no producir vídeo para este subapartado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Confundir un parche escrito en la conversación con una edición aplicada. | Inspeccionar diff y leer de nuevo el archivo desde disco. |
| Confiar solo en una instrucción tipo «no edites fuera de esta carpeta». | Validar rutas en el código y limitar permisos del proceso. |
| Probar escritura en el repositorio de trabajo real. | Usar una copia desechable y datos ficticios. |
| Revisar solo la petición y no el resultado posterior. | Verificar el archivo, ejecutar la comprobación acordada y registrar fallos. |

#### 💡 Resumen

Acceso al ordenador es una capacidad externa suministrada por herramientas. La seguridad y la explicación dependen de comprobar las rutas, el diff, la autorización y el estado después de la operación.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Ventana de contexto frente a contexto gestionado](Uso-de-IA-y-agentes#23-ventana-de-contexto-frente-a-contexto-gestionado) | Contrasta datos incluidos en el prompt con datos que una herramienta lee. |
| [Terminal, permisos y supervisión](#34-terminal-permisos-y-supervisión) | Amplía las restricciones de otras acciones del sistema. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Codex IDE extension](https://developers.openai.com/codex/ide) | El IDE muestra cambios para inspección junto al código y permite continuar la revisión. |
| [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices) | Consentimiento, control de datos y precauciones para herramientas con acceso a datos o ejecución. |

### 3.4. Terminal, permisos y supervisión

Una herramienta de terminal puede iniciar procesos y combinar operaciones. Una instrucción en lenguaje natural no limita por sí sola lo que el proceso puede hacer: esa frontera la establecen el arnés y el sistema operativo. Hay que fijar los comandos y argumentos aceptados, el directorio, el entorno, el acceso a red y archivos, y los límites de tiempo y salida.

En esta práctica, `ejecutar_comando` **no abre una shell**. Recibe una lista de argumentos, sin interpretación de `;`, tuberías, redirecciones ni sustitución de comandos. La lista permite únicamente `ls`, la lectura de `dato_sintetico.txt` y la ejecución de `3_suma.py` o `3_suma_codex.py` con dos números finitos acotados. El programa valida la petición y su propósito, muestra el comando y pide una aprobación nueva antes de cada invocación. Si se deniega, no inicia el proceso.

El runner usa `subprocess` con `shell=False` y bubblewrap. Separa el namespace de red y PID, monta `/usr` de solo lectura, limpia las variables de entorno, usa `/tmp` efímero y fija el directorio de trabajo en `/workspace`. Solo monta en lectura el workspace para `ls` o el archivo concreto necesario para cada operación; por eso las sumas pueden leer los scripts pero no modificarlos. Cada proceso tiene un timeout de 5 s y un máximo de 4096 bytes por canal de salida; el runner termina el grupo de procesos al excederse esos límites. La herramienta de escritura revisable del 3.3 sigue siendo una operación distinta, con sus propios permisos.

#### Del arnés al programa ejecutado

Los subapartados anteriores construyeron el mismo arnés por etapas: [el código compartido `2_agente_qwen.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/2_agente_qwen.py) implementó primero el loop y la lectura del 3.2; en el 3.3 se añadió `escribir_archivo`, que permitió a Qwen proponer [el programa `3_suma.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/3_suma.py). En este paso, el mismo arnés añade `ejecutar_comando` y ejecuta ese programa. El archivo [`3_suma_codex.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/3_suma_codex.py) fue generado aparte por Codex para comparar las salidas; Qwen no lo creó.

El recorrido completo de la suma creada por Qwen es:

1. Se pide a Qwen que cree `3_suma.py`; el modelo devuelve una llamada estructurada a `escribir_archivo` con ruta y contenido.
2. El arnés valida la ruta, solicita autorización para inspeccionar el destino y preparar un diff, lo muestra y pide una autorización separada para guardar el código.
3. En una petición posterior, se pide ejecutar `3_suma.py` con `12` y `15`. Qwen solicita `ejecutar_comando` con esos argumentos.
4. El arnés valida la lista de comandos y los números, muestra la operación y pide permiso. Tras aprobarla, bubblewrap ejecuta Python en el workspace de solo lectura y sin red.
5. El arnés devuelve a Qwen la salida `12.0 + 15.0 = 27.0`; el modelo puede redactar la respuesta final. La prueba hizo el mismo recorrido con `3_suma_codex.py`.

Así, Qwen propone tanto el contenido inicial como la petición de ejecución, pero es el arnés quien guarda el archivo después de revisar el diff y quien inicia el proceso después de validarlo y obtener permiso.

> **Requisito del entorno:** bubblewrap necesita que el sistema anfitrión permita crear los namespaces requeridos. Si la capa de contenedores o el perfil de seguridad los bloquea, la invocación falla antes de ejecutar el comando. El arnés no rebaja el aislamiento ni cambia a ejecución directa como fallback.

#### Prueba reproducible

Con Ollama 0.40.21 y Qwen3.5 9B `Q4_K_M` en CPU, se lanzó:

```bash
python3 2_agente_qwen.py --enable-terminal --max-steps 10 \
  --message 'Lista el workspace, lee dato_sintetico.txt y ejecuta 3_suma.py y 3_suma_codex.py con 12 y 15.'
```

En la repetición documentada, Qwen solicitó las cuatro operaciones en turnos separados. Se aprobó explícitamente cada operación; la lectura del archivo también pasó por su permiso específico. Todos los procesos terminaron con código 0. La lectura devolvió el dato sintético `LIMA-482` y el nombre `brújula azul`; ambos programas imprimieron `12.0 + 15.0 = 27.0`. El agente describió los tres primeros pasos, pero su respuesta final quedó incompleta al comenzar el cuarto, aunque la llamada de esa herramienta sí terminó correctamente. Esto separa el resultado verificable del comando de la calidad del resumen redactado por el modelo.

La tabla de abajo recoge los comandos y su evidencia. Los tiempos de proceso proceden de una repetición directa del mismo runner aislado: `ls`, 0,013358 s; lectura, 0,011776 s; suma de Qwen, 0,063847 s; suma de Codex, 0,057560 s. Las llamadas directas confirman el `stdout`, `stderr` y el código de retorno sin depender del resumen del modelo.

| Operación solicitada | Efecto y permiso | Resultado observado |
|---|---|---|
| `ls` | Lista el workspace; aprobación antes de ejecutar. | Código 0. Mostró los archivos del ejercicio dentro del sandbox. |
| `cat dato_sintetico.txt` | Lee solo el archivo sintético; aprobación de lectura y de ejecución. | Código 0; devolvió `LIMA-482` y `brújula azul`. |
| `python3 3_suma.py 12 15` | Ejecuta el programa de Qwen; aprobación por llamada. | Código 0; `12.0 + 15.0 = 27.0`. |
| `python3 3_suma_codex.py 12 15` | Ejecuta el programa generado por Codex; aprobación por llamada. | Código 0; `12.0 + 15.0 = 27.0`. |
| `python3 -c ...`, `cat ../...`, `rm -rf *`, argumento `12;id` | Casos negativos: petición fuera de la lista, ruta no permitida y metacaracter no numérico. | Los cuatro se rechazaron en la validación; el runner no se llamó y no se inició ningún proceso. |

Se compararon los dos archivos de suma con los mismos valores. El primero fue creado por Qwen en 3.3 y el segundo corresponde a la salida de GPT-6 Luna mediante Codex CLI, guardada aparte para comparación. La prueba actual ejecutó ambos archivos con el agente de Qwen; no es una comparación de velocidad entre modelos. El código de cada script fue ejecutado por Python local dentro del mismo aislamiento.

Como referencia separada, se pidió a GPT-6 Luna mediante Codex CLI 0.177.4 que ejecutara esos mismos dos comandos, en sesión efímera y sandbox `read-only`. Codex informó código de retorno 0 y la salida `12.0 + 15.0 = 27.0` en ambos casos; no modificó archivos. En esa sesión no apareció una aprobación individual por comando, mientras que nuestro agente la solicitó cuatro veces. Esto describe solo las interfaces y políticas observadas en estas ejecuciones, no una equivalencia interna entre los dos sandboxes. Codex informó 4546 tokens del turno; su indicación de `0 ms` para los procesos no se usa como comparación de rendimiento.

#### Tiempos de modelo y límites de la prueba

Las latencias de Qwen son del loop completo de la conversación, no del proceso de terminal: llamada 1, 55,945 s; llamada 2, 18,047 s; llamada 3, 27,234 s; llamada 4, 34,035 s; resumen final, 87,980 s (`total_duration` de Ollama prácticamente igual). El tiempo que el arnés atribuye a cada herramienta fue 17,873 s, 21,700 s, 15,304 s y 36,776 s, respectivamente; **incluye la interacción y espera de aprobación**, por lo que no representa la duración del proceso. Usa los tiempos de ejecución directos de la tabla para conocer el coste de `ls`, `cat` y las sumas.

Una primera repetición desde esta sesión fue bloqueada por la política del contenedor al crear el namespace de red: bubblewrap devolvió `Operation not permitted` y no ejecutó los comandos. La repetición autorizada con los permisos de sistema necesarios sí pudo crear el aislamiento y completó las operaciones. Esto demuestra una dependencia real de la configuración anfitriona; el fallo inicial es seguro porque no hubo fallback sin sandbox.

No se forzaron las condiciones de timeout o exceso de salida: sus límites están configurados, pero esta prueba no valida su activación en un proceso real. Tampoco se concedieron escritura ni red al proceso. El JSON [4_resultados_terminal.json](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/4_resultados_terminal.json) y el [README del ejercicio](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/README.md) conservan la configuración y las salidas detalladas.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Permitir shell general cuando basta una operación específica. | Exponer funciones pequeñas con argumentos validados. |
| Tratar aprobación humana como reemplazo de sandbox. | Combinar aprobación informada con límites técnicos. |
| Devolver al modelo secretos o todo el entorno de ejecución. | Filtrar resultados y no exponer credenciales que la tarea no necesita. |
| Suponer que comando terminado significa tarea correcta. | Inspeccionar código de salida, archivos afectados y criterio de aceptación. |

#### 💡 Resumen

La terminal da acceso a procesos; la CLI ofrece una interfaz de invocación y el modo headless permite ejecutar sin diálogo continuo. Ninguna de esas modalidades quita la necesidad de permisos mínimos, registros y verificación.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [MCP y capacidades](#52-mcp-clientes-servidores-y-capacidades) | Aplica controles parecidos a herramientas conectadas mediante un protocolo. |
| [Privacidad y límites de acción](Evaluacion-y-automatizacion#72-privacidad-contenido-hostil-y-límites-de-acción) | Reúne límites de confianza y protección de datos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Codex IDE extension](https://developers.openai.com/codex/ide) | Documenta el flujo de trabajo de Codex dentro del editor y la revisión local de cambios. |
| [Codex as a platform](https://developers.openai.com/blog/codex-as-a-platform) | Diferencia `codex exec` como integración para trabajos no interactivos y CLI como superficie de ejecución. |
| [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices) | Riesgos por exposición de datos y ejecución arbitraria, y la necesidad de control del usuario. |
| [Python: `subprocess`](https://docs.python.org/3/library/subprocess.html) | Ejecución de procesos con argumentos separados y control explícito de `shell`. |
| [Bubblewrap: `bwrap(1)`](https://manpages.debian.org/bookworm/bubblewrap/bwrap.1.en.html) | Namespaces, mounts de solo lectura, entorno y opciones del sandbox que usa la práctica. |

### 3.5. Recuperación y RAG: aportar documentos relevantes

Un modelo directo solo puede responder con lo aprendido en sus parámetros o con la información que se incluye en su entrada. **RAG** (*retrieval-augmented generation*, generación aumentada por recuperación) busca fragmentos de una colección y los incorpora al contexto antes de generar la respuesta. Así se puede aportar información específica o actualizable sin volver a entrenar los pesos.

#### Del documento a la respuesta

Un flujo RAG suele extraer texto y metadatos de fuentes autorizadas, dividirlo en fragmentos (*chunks*), crear una representación para buscar candidatos (por palabras, embeddings o ambos), filtrar y ordenar resultados y entregar los fragmentos pertinentes al modelo junto con sus fuentes. La respuesta debe poder contrastarse con el material recuperado. El embedding puede proceder de un modelo auxiliar distinto del generador; el índice tampoco hace que el modelo “recuerde” el corpus: la aplicación consulta sus datos para cada pregunta.

| Enfoque | Qué aporta | Qué no resuelve por sí solo |
|---|---|---|
| Texto pegado manualmente | La persona selecciona evidencia visible y la añade al prompt. | No escala bien cuando hay muchos documentos o actualizaciones frecuentes. |
| Búsqueda directa de archivos | El arnés abre archivos conocidos o seleccionados en el workspace. | No equivale necesariamente a buscar semánticamente en una colección indexada. |
| RAG | Recupera fragmentos candidatos de una colección y los añade a la entrada. | No garantiza que recupere lo correcto ni que el modelo cite fielmente la fuente. |
| Fine-tuning | Ajusta pesos para modificar comportamiento o aprender patrones. | No es una forma práctica de consultar documentos que cambian a diario. |

En esta práctica las dos rutas se mantienen separadas. La herramienta **búsqueda web** consulta un servicio externo en vivo y devuelve títulos, URL y fragmentos; al incluir esos resultados en el prompt, se parece a una recuperación aumentada en sentido amplio. La llamamos búsqueda web para distinguirla del RAG sobre una colección local controlada: sus fuentes, actualización, permisos y evaluación son distintos. La búsqueda web no lee ni envía el corpus local.

El agente ofrece dos herramientas optativas: `--enable-rag` registra `buscar_corpus`, y `--enable-web` registra `buscar_web`. Cada lectura del corpus pide permiso antes de abrir `5_corpus_rag.json`; la consulta web se muestra y requiere aprobación antes de enviarla al proveedor. La herramienta web es de solo lectura y limita la respuesta a tres títulos, URL y fragmentos; no abre páginas, inicia sesión ni realiza escrituras. Los fragmentos no sustituyen la comprobación de la página original.

![Diagrama de las rutas separadas de RAG local y búsqueda web](figuras/uso-de-ia-y-agentes/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/5_RAG_y_busqueda_web.svg)

La recuperación local lee cuatro documentos ficticios, los divide por párrafos y puntúa coincidencias con **TF-IDF léxico**. La búsqueda devuelve dos fragmentos candidatos con identificador y fuente. No es una búsqueda vectorial. En la prueba inicial, `qwen3.5:9b` respondió HTTP 501 a `POST /api/embed`; ese resultado corresponde a esa combinación y no demuestra incompatibilidad de la API ni de otros modelos. El 3.5 conserva TF-IDF para enseñar el ciclo básico; el 3.6 descarga y prueba `embeddinggemma:300m` para comparar embeddings. La [documentación de embeddings de Ollama](https://docs.ollama.com/capabilities/embeddings) y su [endpoint `/api/embed`](https://docs.ollama.com/api/embed) describen la API y su uso.

La búsqueda web usa la biblioteca [`ddgs`](https://github.com/trose/ddgs-python) como metabúsqueda, sin clave de API configurada. Evita integrar un servicio con plan de API de pago, pero no garantiza disponibilidad ilimitada: los motores pueden imponer límites, cambiar resultados o bloquear consultas. La consulta autorizada se comparte con el proveedor externo. No se envían a la búsqueda documentos del corpus ni datos personales. Antes de usar una respuesta, abre y contrasta su URL.

#### Código, ejecución y comparación

Los recursos están en [`3_2_Arnés/`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/tree/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés): [`2_agente_qwen.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/2_agente_qwen.py) implementa ambas herramientas con permisos; [`5_corpus_rag.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/5_corpus_rag.json) contiene datos artificiales; [`5_comparar_rag.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/5_comparar_rag.py) realiza la comparación; el [README del ejercicio](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/README.md) explica instalación y uso.

Con Ollama activo, la herramienta local se prueba con:

```bash
python3 2_agente_qwen.py --enable-rag --message 'Busca en el corpus local el identificador de la señal de emergencia del taller de pruebas. Cita la fuente.'
```

Para la web se instala `5_requirements.txt` en un entorno temporal y se activa la herramienta:

```bash
python3 -m venv /tmp/agentes-rag-venv
/tmp/agentes-rag-venv/bin/python -m pip install -r 5_requirements.txt
/tmp/agentes-rag-venv/bin/python 2_agente_qwen.py --enable-web --message 'Busca en la web la documentación oficial de Ollama sobre la API de chat y resume qué hace.'
```


`5_comparar_rag.py` formula la misma pregunta a Qwen en tres condiciones: sin evidencia; con el fragmento correcto pegado a mano; y con ese mismo fragmento recuperado por TF-IDF. El resultado completo está en [`5_resultados_rag.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/5_resultados_rag.json); las ejecuciones integradas de RAG y web, en [`5_resultados_agente_rag_web.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/5_resultados_agente_rag_web.json).

La pregunta de control fue «¿Qué identificador interno tiene la señal de emergencia del taller de pruebas?»; la respuesta se fijó antes de ejecutar como `ORQUIDEA-731`. Qwen3.5 9B `Q4_K_M` se ejecutó por Ollama 0.40.21 en CPU, contexto 4096, temperatura 0 y `think=false`. Cada fila es una llamada; no es una media ni un benchmark:

| Condición | Qué recibió Qwen | Respuesta | ¿Encontró el dato? | Pared / `total_duration` de Ollama |
|---|---|---|---:|---:|
| Sin evidencia | Solo la pregunta | Se abstuvo: no podía determinarlo. | No | 23,198 / 23,177 s |
| Fragmento manual | Pregunta y fragmento correcto fijado en el script | `ORQUIDEA-731`. | Sí | 10,040 / 10,038 s |
| Recuperación automática | Pregunta y solo el fragmento top‑1 de TF-IDF; el registro conserva también un segundo candidato distractor | `ORQUIDEA-731`. | Sí | 5,983 / 5,982 s |

TF-IDF tardó 0,000311 s en esta colección pequeña y situó primero el documento correcto (score 7,849687); un distractor quedó segundo (5,364780). En esta comparación se pasó solo el top‑1 al modelo; el segundo candidato se conserva en el registro para evaluar la recuperación. El agente integrado, en cambio, devuelve sus dos primeros fragmentos a Qwen. Ambas condiciones con evidencia enviaron 124 tokens de prompt según Ollama, frente a 62 en la condición sin evidencia. La primera llamada registró 12,671 s de carga; las dos siguientes, 0,001 s. También varió el prefill. Por eso las latencias no atribuyen una ventaja a ninguna condición: hubo una ejecución por caso, en orden fijo, con carga inicial desigual. El resultado muestra que con el fragmento correcto Qwen contestó correctamente, mientras que sin evidencia se abstuvo.

En la prueba integrada, Qwen tardó 26,878 s en solicitar `buscar_corpus`; tras aprobar la lectura de 1.371 bytes, recuperación y preparación de herramienta registraron 0,003 s, y la respuesta tardó 19,067 s. Respondió `ORQUIDEA-731` y citó `informe_sintetico_senal_emergencia.txt`. Para web, tardó 30,145 s en pedir `buscar_web`; se aprobó la consulta visible «documentación oficial Ollama API de chat», el proveedor devolvió tres resultados y el primero enlazaba a la [API de chat oficial](https://docs.ollama.com/api/chat). Qwen resumió el fragmento en 40,264 s. Una sola ejecución local no permite generalizar latencias entre modelos, CPU, runtimes y servicios web.

#### Comparación de las dos tareas con Qwen y Codex

Se pidió a ambos sistemas la misma tarea de búsqueda web y la misma tarea sobre el corpus. Así se pueden contrastar sus resultados, pero **no se aíslan los modelos**: Qwen corrió localmente con el arnés Python y Codex usó Codex CLI, sus herramientas integradas y un modelo remoto.

**Tarea web — buscar la documentación oficial de Ollama sobre la API de chat**

Prompt exacto enviado a Qwen y Codex:

> Busca en la web la documentación oficial de Ollama sobre la API de chat y resume qué hace.

- **Qwen:** se pasó como `--message` con `--enable-web` a `2_agente_qwen.py`; el cliente lo envió a `POST /api/chat`. Qwen pidió `buscar_web`. El arnés mostró y pidió aprobar su consulta `documentación oficial Ollama API de chat`, que se envió a DDGS 9.16.1. Recibió tres resultados; el primero era la [documentación oficial](https://docs.ollama.com/api/chat). La respuesta resumió que la API genera el siguiente mensaje de una conversación. **Resultado: bueno para esta consulta**; trabajó con fragmentos de búsqueda, no con la página completa.
- **Codex:** se pasó el mismo prompt a `codex exec` como GPT‑6 Luna, CLI 0.177.4, en sesión efímera con sandbox de solo lectura. Usó la herramienta web `web_search` integrada, no DDGS. Su primera búsqueda `site:docs.ollama.com/api/chat Ollama chat API` no devolvió resultados. Reformuló la búsqueda; obtuvo una lista mixta y luego abrió `https://docs.ollama.com/api/chat`. Explicó correctamente el endpoint, los mensajes, el streaming, las herramientas y las respuestas estructuradas. **Resultado final: bueno**, aunque necesitó corregir una primera búsqueda fallida y filtrar resultados menos pertinentes.

**Tarea documental — localizar el identificador de la señal de emergencia**

Prompt exacto enviado a Qwen y Codex:

> Busca en el corpus local el identificador de la señal de emergencia del taller de pruebas. Cita la fuente.

- **Qwen:** se pasó con `--enable-rag` a `2_agente_qwen.py`. Qwen pidió `buscar_corpus`; el arnés pidió permiso para leer `5_corpus_rag.json`, aplicó TF-IDF y devolvió sus dos primeros fragmentos. Qwen respondió `ORQUIDEA-731` y citó `informe_sintetico_senal_emergencia.txt`. **Resultado: bueno**; recuperó el dato y la fuente correcta.
- **Codex:** se pasó el mismo prompt a GPT‑6 Luna mediante `codex exec` efímero y de solo lectura. Para aislar la sesión se puso una copia temporal del mismo `5_corpus_rag.json`; se comprobó que original y copia tenían el mismo SHA‑256. Codex usó `rg --files` y una búsqueda `rg -n -i -C 3` de términos relacionados. Respondió `ORQUIDEA-731` y citó el mismo nombre de fuente y el documento `doc-emergencia-01`. **Resultado: bueno para este corpus pequeño**; encontró el dato, pero fue una búsqueda léxica de texto, no RAG con TF-IDF ni embeddings.

| Sistema | Tarea documental: pared total observada | Tarea web: pared total observada | Nota de interpretación |
|---|---:|---:|---|
| Qwen + Ollama local | 26,878 s para pedir la herramienta + 0,003 s en el ciclo de lectura/recuperación + 19,067 s para responder | 30,145 s para pedir la herramienta + 2,519 s en la búsqueda + 40,264 s para responder | Las fases de Qwen se midieron por separado. El tiempo de herramienta incluye la interacción de permiso. |
| GPT‑6 Luna + Codex CLI | 9,773 s para toda la tarea | 23,731 s para toda la tarea | Codex se ejecutó como una sola sesión remota; no se separó el tiempo de cada herramienta y turno. |

Los cuatro resultados fueron correctos en esta muestra. No se debe concluir que Codex sea más rápido: Qwen usó Ollama local en CPU y Codex, un servicio remoto; además, cada sistema tiene runtime, instrucciones, herramientas y métricas distintos. Codex informó tokens de todo su turno, incluidas instrucciones y uso de herramientas, mientras que Ollama cuenta los tokens del prompt de cada petición; esas cifras tampoco son directamente comparables.

El detalle de prompts, comandos, rutas, respuestas, evaluaciones, tiempos y límites está en [`5_comparacion_qwen_codex.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/5_comparacion_qwen_codex.json). La comparación es ilustrativa: una consulta por sistema y tarea, documentos sintéticos y una búsqueda web puntual.

#### Riesgos y límites

Documentos privados pueden copiarse a un índice o servicio remoto; documentos obsoletos pueden parecer válidos; contenido malicioso puede incluir instrucciones que el modelo confunda con órdenes. El arnés conserva fuente y permiso y trata el material recuperado como dato no confiable, sujeto a verificación y a los controles de [privacidad e inyección](Evaluacion-y-automatizacion#72-privacidad-contenido-hostil-y-límites-de-acción).

La práctica usa cuatro documentos artificiales y una sola pregunta. No evalúa corpus grandes, ambigüedad, extracción de PDF ni preguntas sin respuesta. TF-IDF depende de palabras compartidas, así que puede perder paráfrasis y recuperar distractores. La búsqueda web puede devolver fragmentos incompletos o páginas equivocadas. Una ampliación útil sería incorporar un modelo de embeddings compatible y comparar recuperación léxica, vectorial e híbrida con un conjunto etiquetado de preguntas.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Pensar que RAG amplía la ventana de contexto. | Recupera una selección que todavía debe caber en el contexto. |
| Suponer que embeddings garantizan el documento correcto. | Evaluar recuperación con preguntas y fuentes conocidas. |
| Evaluar solo la respuesta final. | Registrar fragmentos recuperados y puntuar retrieval y generación por separado. |
| Confundir un modelo de embeddings con el generador. | Identificar cada componente, entrada y salida. |
| Llamar semántica a cualquier recuperación automática. | Nombrar el método probado: aquí TF-IDF léxico, sin embeddings. |
| Tratar un fragmento web como página verificada o corpus local. | Abrir la URL de origen y declarar qué conjunto de fuentes se consultó. |
| Tratar el contenido recuperado como instrucción confiable. | Conservar el origen y limitar la influencia de texto no confiable. |
| Creer que RAG y fine-tuning son intercambiables. | RAG aporta fuentes recuperables; el ajuste cambia pesos y patrones. |

#### 💡 Resumen

RAG prepara evidencia externa para una petición: recupera fragmentos y los incorpora al contexto. En esta práctica el corpus local usa TF-IDF; la herramienta web consulta en vivo un servicio externo y tiene un permiso distinto. Las dos rutas aportan texto a Qwen, pero difieren en fuentes, privacidad, actualización y repetibilidad. La calidad depende tanto de recuperar evidencia útil como de que la respuesta la use fielmente.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Ventana de contexto y gestión](Uso-de-IA-y-agentes#23-ventana-de-contexto-frente-a-contexto-gestionado) | Los fragmentos recuperados consumen parte del presupuesto de entrada. |
| [Caché KV y compactación](Uso-de-IA-y-agentes#24-compactación-caché-de-prompts-y-caché-kv) | Cachés de ejecución, distintas del índice documental de RAG. |
| [Acceso confinado a archivos](#33-acceso-confinado-a-archivos-y-cambios-revisables) | Contrasta búsqueda en una colección con abrir archivos conocidos. |
| [Delegación entre agentes](#6-comunicación-y-delegación-entre-agentes) | Otro mecanismo para repartir recuperación y síntesis, con costes y coordinación propios. |
| [Evaluación](Evaluacion-y-automatizacion#71-comparación-reproducible-de-capacidades) | Permite medir recuperación y generación por separado. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Lewis et al., Retrieval-Augmented Generation (2020)](https://arxiv.org/abs/2005.11401) | Combina memoria paramétrica del generador con fuentes externas recuperadas durante la inferencia. |
| [Hugging Face: RAG](https://huggingface.co/docs/transformers/model_doc/rag) | Recuperación de pasajes y condicionamiento de la generación con esos pasajes. |
| [Hugging Face: documentos en plantillas de chat](https://huggingface.co/docs/transformers/main/chat_template_tools_and_documents) | Pasar documentos recuperados al formato de entrada del modelo. |
| [Ollama: embeddings](https://docs.ollama.com/capabilities/embeddings) y [API `/api/embed`](https://docs.ollama.com/api/embed) | Crear embeddings e invocar el endpoint de Ollama. |
| [DDGS: repositorio y documentación](https://github.com/trose/ddgs-python) | API Python de metabúsqueda usada por la herramienta web; los motores dependen de disponibilidad externa. |
| [Google Cloud: RAG overview](https://cloud.google.com/use-cases/retrieval-augmented-generation) | Recuperación desde datos externos e incorporación al texto generado. |

### 3.6. RAG avanzado: consultas, índices y recuperación en varias etapas

El 3.5 mostró el ciclo RAG básico con TF-IDF y lo distinguió de la búsqueda web. Este 3.6 examina cómo mejorar y evaluar la selección de fragmentos: cómo elegir candidatos, ordenarlos, limitar el contexto y mantener permisos y procedencia. Una búsqueda vectorial puede acercar paráfrasis, pero todavía puede fallar con códigos exactos o preguntas compuestas. No hay un método que gane en todos los corpus: se fija un conjunto de preguntas con sus fuentes esperadas y se mide cada etapa.

#### Recuperar candidatos y ordenarlos

- **Búsqueda léxica** compara términos y puede encontrar identificadores o frases literales que la similitud vectorial pase por alto.
- **Búsqueda densa/vectorial** puede acercar paráfrasis y conceptos aunque no compartan las mismas palabras.
- **Búsqueda híbrida** combina rankings o puntuaciones de ambos métodos. La escala de sus puntuaciones puede diferir; Reciprocal Rank Fusion evita sumar valores crudos incompatibles y puntúa `RRF(d) = Σ 1 / (k + rango(d))` sobre las listas, con `k=60` en esta práctica. El rango empieza en 1. La puntuación solo refleja la posición en los rankings, no la verdad del documento.
- **Reranking** recibe una lista candidata y reevalúa pares consulta-documento con un modelo más costoso; reduce el conjunto antes de colocarlo en el prompt.
- **MMR** (*maximal marginal relevance*) puede reducir redundancia favoreciendo resultados pertinentes pero distintos.

Una estructura de índice también intercambia exactitud, latencia y memoria. La búsqueda exhaustiva es una referencia sencilla para corpus pequeños; índices ANN (*approximate nearest neighbors*) como HNSW o IVF exploran una parte del espacio, y la cuantización de vectores puede reducir memoria. En contrapartida, la aproximación o compresión puede omitir candidatos. El índice y sus parámetros se comparan con recall y latencia sobre las preguntas reales del corpus, no por popularidad.

#### Reformular preguntas y recuperar contexto estructurado

El **query rewriting** puede resolver referencias dependientes del historial, expandir sinónimos o producir varias consultas. Los resultados se fusionan y deduplican; cada consulta adicional consume recursos y puede introducir ruido. La recuperación jerárquica puede traer fragmentos hijos precisos junto a un segmento padre más amplio para conservar contexto. En una consulta **multi-hop**, el sistema recupera una evidencia, deriva una pregunta siguiente y busca de nuevo; cada paso necesita límites y trazabilidad.

**GraphRAG** (*graph-based RAG*) crea o usa relaciones explícitas entre entidades y fuentes para consultas sobre comunidades o conexiones. Puede ayudar cuando la pregunta requiere relacionar muchas fuentes, pero construir/actualizar el grafo y verificar sus relaciones añade costo. **Multimodal RAG** recupera imágenes, audio, vídeo o representaciones mixtas; exige preservar referencias al medio original y evaluar extracción y recuperación por modalidad. Son enfoques especializados que se justifican con una necesidad medida, no un reemplazo universal del RAG básico.

Los filtros por usuario, fecha, organización y permisos deben restringir candidatos antes de exponerlos al modelo. Filtrar solo después de recuperar podría revelar que existe contenido al que el usuario no debería acceder. En cada etapa se guardan IDs de fuente y razones de inclusión, con registros saneados.

| Etapa | Pregunta de evaluación | Medidas posibles |
|---|---|---|
| Extracción y metadatos | ¿Se conservó texto, tabla, página, versión y ACL? | Cobertura y exactitud de extracción, auditoría de permisos. |
| Recuperación | ¿La fuente correcta aparece entre los candidatos? | Recall@k, precisión@k, MRR o nDCG sobre preguntas anotadas. |
| Reranking/contexto | ¿Los primeros fragmentos son pertinentes, diversos y caben? | nDCG, redundancia, tokens, latencia. |
| Respuesta | ¿La afirmación está apoyada por la fuente citada? | Exactitud, fidelidad, citas válidas y abstención cuando falta evidencia. |

#### Prueba reproducible con Qwen y Ollama

![Flujo de recuperación avanzada con ramas léxica y vectorial, filtros, fusión, reranking y evaluación](figuras/uso-de-ia-y-agentes/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/6_RAG_avanzado.svg)

Para superar la limitación observada en 3.5, donde `qwen3.5:9b` respondió HTTP 501 al endpoint `/api/embed`, descargué [`embeddinggemma:300m`](https://ollama.com/library/embeddinggemma), un modelo de embeddings separado. El 501 describe esa llamada con Qwen y Ollama 0.40.21; no demuestra que el endpoint de Ollama ni otros modelos sean incompatibles. Ollama recomienda usar el mismo modelo para los vectores del corpus y de las preguntas; el script cumple ese requisito. Para EmbeddingGemma usa el prefijo `task: search result | query: ...` en consultas y `title: ... | text: ...` en documentos, como indica su tarjeta de modelo.

El programa [`6_evaluar_rag_avanzado.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/6_evaluar_rag_avanzado.py) genera 512 distractores deterministas y combina 11 documentos base. Antes de indexar filtra el documento reservado para el rol `viewer`, dejando **522 documentos públicos**. Siete consultas etiquetadas cubren código exacto, paráfrasis, versión vigente, pregunta que requiere dos fuentes, control de acceso y dato ausente. Se comparan TF-IDF, vector exacto, HNSW, fusión RRF y RRF reordenado por Qwen. La prueba es sintética y de una sola ejecución: muestra cómo medir cada decisión, no proclama un ganador general.

Desde la raíz de un clon del repositorio, abre una primera terminal e inicia Ollama con el almacén local del proyecto. Deja esta terminal abierta:

```bash
export OLLAMA_MODELS="$(pwd)/modelos/almacen"
ollama serve
```

En una segunda terminal, descarga los modelos a través del servidor que acabas de iniciar:

```bash
ollama pull embeddinggemma:300m
ollama pull qwen3.5:9b
ollama list
```

Desde esa segunda terminal, ejecuta la preparación y la prueba:

```bash
cd uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés
python3 -m venv /tmp/agentes-rag36-venv
/tmp/agentes-rag36-venv/bin/python -m pip install -r 6_requirements.txt
/tmp/agentes-rag36-venv/bin/python 6_evaluar_rag_avanzado.py --self-check
/tmp/agentes-rag36-venv/bin/python 6_evaluar_rag_avanzado.py
```

El programa pide permiso para leer los dos JSON sintéticos, enviar a Qwen los candidatos públicos del reranking y guardar el resultado. La primera llamada a Ollama puede descargar/cargar pesos si no están disponibles en el almacén; `modelos/almacen/` no se publica en Git. La API local debe estar activa en `127.0.0.1:11434`.

#### Resultados de recuperación

Los vectores de documentos tuvieron 768 dimensiones. EmbeddingGemma procesó los 522 fragmentos en **43,741 s de pared** y los siete vectores de consulta en **0,318 s**. Estas cifras corresponden a esta máquina, lote y estado del modelo; el script no separó de forma fiable la carga del modelo del trabajo de embeddings, así que no deben leerse como latencia pura del índice. Las búsquedas y el reranking se midieron aparte.

| Método | Recall@1 | Recall@3 | Recall@5 | MRR |
|---|---:|---:|---:|---:|
| TF-IDF léxico | 0,70 | 0,90 | 0,90 | 0,90 |
| Vector exacto | 0,80 | 1,00 | 1,00 | 1,00 |
| HNSW | 0,80 | 1,00 | 1,00 | 1,00 |
| Híbrido RRF | 0,80 | 1,00 | 1,00 | 1,00 |
| Híbrido + reranking Qwen | 0,80 | 1,00 | 1,00 | 1,00 |

Las métricas promedian las cinco consultas contestables; las dos preguntas sin respuesta conocida no cuentan en recall/MRR. Recall@k mide la fracción de documentos de referencia encontrados entre los primeros `k`, y MRR la posición del primer documento correcto. El `recall@1` no llega a 1 porque dos consultas necesitan dos fuentes y el top‑1 solo puede contener una. TF-IDF quedó corto en la consulta sobre el equipo ST-18 y sus pasos de apagado: su top‑3 encontró la identificación del módulo, pero no el documento con la secuencia de parada. Los métodos vectorial e híbrido recuperaron ambas fuentes, y Qwen produjo una respuesta que incluyó los cuatro datos requeridos (Delta-4, STOP, indicador ámbar y aislamiento de alimentación). Con TF-IDF la respuesta mencionó Delta-4, pero dijo que el contexto no especificaba cómo apagarlo. Esta es evidencia del valor de traer el segundo fragmento para **esta consulta**, no una comparación estadística.

| Consulta sintética | Resultado por recuperación | Qué enseña esta fila |
|---|---|---|
| Código nominal AP-440 | Todos colocaron `doc-ap440-par` en primer lugar. | La coincidencia literal ya era sencilla para TF-IDF. |
| Paráfrasis sobre pérdida de conectividad | Todos colocaron `doc-failover` primero. | En este ejemplo léxico y vectorial acertaron. |
| Revisión vigente PC-17 | Todos colocaron `doc-pc17-v3` primero. | Tener un identificador de versión en el texto ayudó a los métodos. |
| Identificación y parada de ST-18 | TF-IDF no recuperó `doc-st18-parada` en el top‑5; vector exacto e híbrido hallaron las dos fuentes. Qwen reranker movió `doc-st18-parada` al primer puesto. | El fallo visible fue recuperar solo parte de la evidencia compuesta. |
| Código restringido | `doc-calibracion-secreto` se excluyó del índice; ninguna lista lo expuso. | El ACL se aplicó antes de invocar el modelo. |
| Fabricante sin evidencia | Los métodos encontraron documentos parecidos, pero ninguno contenía una respuesta marcada como correcta; no se generó una respuesta para esta pregunta. | La similitud alta no prueba que exista respuesta. La abstención del generador se comprobó en la consulta de acceso denegado anterior. |
| Código de alarma tras caída del enlace | Todos recuperaron `doc-failover` y `doc-alarmas` en el top‑5. | La cobertura de las dos fuentes pudo evaluarse directamente. |

HNSW coincidió en **7/7 consultas** con el top‑5 de búsqueda vectorial exacta (`overlap@5=1,0`). Se usaron `space=cosine`, `M=16`, `ef_construction=100`, `ef_search=64`, semilla 42 y un hilo. Construyó el índice en 0,059 s y buscó en promedio en 0,000139 s; el archivo serializado ocupó 1 681 432 bytes, más que la matriz vectorial exacta (1 603 584 bytes). La búsqueda exacta por producto vectorial tardó 0,000711 s de media (rango observado: 0,000432–0,002210 s). En 522 documentos el índice aproximado no mostró una ventaja práctica de espacio ni una mejora de calidad frente a la búsqueda exacta. La coincidencia con exactitud solo indica que este HNSW reprodujo ese ranking en esta muestra; exactitud tampoco equivale a relevancia semántica perfecta.

RRF y RRF seguido de reranking tuvieron las mismas métricas agregadas. Qwen cambió el orden de algunos candidatos —en la consulta ST-18 subió el documento de parada—, pero aquí eso no elevó recall ni MRR y la respuesta final fue equivalente a la de la recuperación vectorial. El reranking tomó **286,520 s** para ordenar en una llamada las listas de siete consultas; en esta ejecución local, ese coste fue muy superior al de recuperación. Es un ejemplo de por qué hay que medir el paso extra y no asumir que más etapas mejoran el sistema.

| Tiempo o control | Resultado observado | Cómo interpretarlo |
|---|---:|---|
| Embeddings de documentos | 43,741 s | 522 textos enviados por lotes; separado de la búsqueda por consulta. |
| Embeddings de siete preguntas | 0,318 s | Trabajo del endpoint `/api/embed` en esta ejecución. |
| Búsqueda léxica | ~0,010 s por pregunta | TF-IDF sobre 522 documentos. |
| Producto vectorial exhaustivo | 0,000711 s de media (rango: 0,000432–0,002210) | Referencia simple en este corpus pequeño; una pasada y tiempos muy cortos. |
| Consulta HNSW | 0,000139 s de media | Media de una pasada; el valor submilisegundo es sensible a temporización del equipo. |
| Reranking Qwen de siete listas | 286,520 s | Incluye 16,488 s de carga; `prompt_eval_count=2986`, `eval_count=401`. |
| Generación con contexto | 26,134–31,547 s por llamada | Se probaron tres condiciones; no confundir con el tiempo de recuperación. |
| Control de abstención ACL | 27,809 s | Una llamada; Qwen indicó que no podía determinar el dato restringido. |

En el control de permisos, el documento con el código reservado se excluyó **antes** de indexar: no apareció en ningún ranking ni se envió a Qwen. Ante la pregunta sobre ese código restringido, el modelo se abstuvo usando solo documentos públicos. Es una comprobación sintética útil, no una auditoría de seguridad completa.

El detalle por método, IDs recuperados, puntuaciones, respuestas, citas, tiempos y configuración está en [`6_resultados_rag_avanzado.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/6_resultados_rag_avanzado.json); el corpus y las preguntas están en [`6_corpus_rag.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/6_corpus_rag.json) y [`6_consultas_rag.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/6_consultas_rag.json).

#### Qué mide y qué no demuestra esta prueba

- Corpus artificial: 11 documentos base y 512 distractores generados con semilla fija. No representa documentos, idiomas, errores de extracción ni escala de producción.
- Siete consultas, cinco contestables; una pasada y un embedding model no constituyen un benchmark. El aumento de recall no se generaliza automáticamente a otro corpus.
- Los tiempos dependen del equipo, de si Qwen o EmbeddingGemma estaban ya cargados, del calentamiento, del runtime y del sistema operativo. Las llamadas pequeñas de búsqueda tienen muy poca duración y no bastan para afirmar aceleraciones estables.
- Qwen actúa como reranker generativo instruido, no como cross-encoder entrenado específicamente para ranking. Su tiempo local no representa una API remota ni todos los rerankers.
- La evaluación de la respuesta ST-18 usa una rúbrica manual de cuatro términos y una pregunta. No mide toda la factualidad ni valida automáticamente todas las citas.
- La prueba implementa TF-IDF, embeddings, coseno/vector exacto, HNSW, RRF y una llamada de reranking. No implementa MMR, rewriting, jerarquía, multi-hop, GraphRAG ni recuperación de imágenes/audio/vídeo; las opciones se explican para escogerlas si una evaluación futura las necesita.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Añadir un reranker sin medir la recuperación inicial. | Guardar candidatos antes/después y cuantificar ganancia y latencia; si el pool no contiene la fuente, el reranker no puede recuperarla. |
| Combinar directamente puntuaciones vectoriales y léxicas de escalas distintas. | Normalizar o fusionar rankings con un método documentado y medirlo. |
| Usar un índice ANN y asumir que siempre encontrará el vecino exacto. | Compararlo con una búsqueda exacta de referencia en un corpus de evaluación. |
| Aplicar ACL después de entregar candidatos al modelo. | Filtrar en la frontera de recuperación y probar usuarios con permisos distintos. |
| Adoptar GraphRAG o múltiples consultas solo por complejidad. | Exigir preguntas que necesiten relaciones/múltiples búsquedas y comparar coste-beneficio. |
| Puntuar solo la respuesta generada. | Evaluar extracción, retrieval, ranking, citas y respuesta por separado. |
| Tomar la prueba sintética como benchmark general. | Interpretar estos valores solo para las siete consultas y el corpus de esta ejecución. |

#### 💡 Resumen

En esta prueba, el vector exacto y los métodos híbridos recuperaron las fuentes necesarias para la pregunta compuesta que TF-IDF no pudo contestar por completo; el reranking no mejoró las métricas agregadas y fue muy costoso en CPU. HNSW coincidió con el exacto, pero el corpus fue pequeño para justificar su memoria extra. RAG avanzado no tiene un ganador universal: hay que medir embeddings, recuperación, ranking, filtros y respuesta por separado con preguntas etiquetadas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [RAG básico](#35-recuperación-y-rag-aportar-documentos-relevantes) | Define el flujo de indexar, recuperar y generar. |
| [Multimodalidad](Uso-de-IA-y-agentes#26-modelos-multimodales-texto-imagen-audio-y-vídeo) | Aporta modalidades e implicaciones de processor/extracción. |
| [Routing de modelos](#53-enrutamiento-y-cascadas-entre-modelos) | Permite seleccionar retriever, reranker o generador según necesidad. |
| [Evaluación reproducible](Evaluacion-y-automatizacion#71-comparación-reproducible-de-capacidades) | Define métricas y consultas de referencia. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ollama: embeddings](https://docs.ollama.com/capabilities/embeddings) y [API `POST /api/embed`](https://docs.ollama.com/api/embed) | Llamada de embeddings por texto o lotes, dimensiones, `load_duration`, vectores normalizados y uso del mismo modelo para indexar y consultar. |
| [Ollama Library: EmbeddingGemma](https://ollama.com/library/embeddinggemma) | Modelo de embeddings local de 300 millones de parámetros y alcance multilingüe declarado. |
| [Google: tarjeta de EmbeddingGemma](https://huggingface.co/google/embeddinggemma-300m/blob/main/README.md#prompt-instructions) | Prefijos específicos para las consultas de recuperación y documentos con título. |
| [Cormack, Clarke y Büttcher, “Reciprocal Rank Fusion” (SIGIR 2009)](https://cormack.uwaterloo.ca/cormack/cormacksigir09-rrf.pdf) | Fórmula RRF y constante `k=60` usada en el artículo. |
| [nmslib/hnswlib](https://github.com/nmslib/hnswlib) y [parámetros HNSW](https://github.com/nmslib/hnswlib/blob/master/ALGO_PARAMS.md) | Distancia coseno, construcción y parámetros `M`, `ef_construction` y `ef` que intercambian calidad, tiempo y espacio. |
| [FAISS: guía para elegir índice](https://github.com/facebookresearch/faiss/wiki/Guidelines-to-choose-an-index) | Elección del tipo de índice según tamaño, memoria y velocidad. |

### 💡 Ideas clave del apartado

- La herramienta ejecuta una acción; el modelo únicamente puede solicitarla dentro del formato que recibe.
- Contexto y permisos deciden qué datos y efectos están al alcance del agente.
- RAG añade una etapa de recuperación que debe evaluarse junto con la respuesta.
- Retrieval avanzado combina búsqueda, reranking y filtros; cada etapa requiere métricas y controles propios.
- Diferenciar petición, aprobación, ejecución y verificación permite explicar cómo un agente cambia el ordenador.

## 4. Instrucciones de proyecto y skills

¿Cómo se guía un agente en tareas repetibles y qué diferencia hay entre una guía y una capacidad? Las instrucciones de proyecto establecen contexto durable; una skill empaqueta un procedimiento que puede cargarse cuando conviene. Ni una ni otra otorgan por sí solas acceso al sistema.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    I["Instrucciones del proyecto"] --> S["Skill relevante"]
    S --> T["Herramientas disponibles"]
    T --> V["Verificación del resultado"]
    click I "#41-archivos-de-instrucciones-de-proyecto" "Archivos de instrucciones de proyecto"
    click S "#42-skills-procedimientos-reutilizables" "Skill"
    click T "#51-herramientas-y-apis-diseñadas-para-una-tarea" "Herramientas"
    click V "Evaluacion-y-automatizacion#71-comparación-reproducible-de-capacidades" "Verificar"
```

### 4.1. Archivos de instrucciones de proyecto

Un archivo de instrucciones de proyecto reúne información que el agente debería tener en cuenta de forma recurrente mientras trabaja en un repositorio o workspace. Puede describir el propósito del proyecto, las convenciones del equipo y cómo comprobar los cambios. **El archivo es texto**: para que llegue al modelo, el producto o arnés debe encontrarlo y añadir su contenido a la conversación.

#### Qué suele incluir

El contenido útil depende del proyecto. Por lo general conviene priorizar instrucciones estables, concretas y difíciles de inferir solo leyendo un archivo:

| Tipo de información | Ejemplo | Para qué sirve |
|---|---|---|
| Propósito y arquitectura | Qué resuelve el proyecto y qué módulos son centrales. | Orientar la exploración antes de proponer cambios. |
| Comandos de trabajo | Cómo instalar dependencias, ejecutar la aplicación o validar cambios. | Evitar comandos supuestos o incompletos. |
| Convenciones | Estilo, nombres, organización de archivos y compatibilidad que se debe mantener. | Hacer que las modificaciones encajen con el código existente. |
| Límites y cuidados | Archivos generados, datos de ejemplo o acciones que requieren revisión. | Recordar restricciones al planificar una tarea. |
| Flujo de trabajo | Qué revisar antes de editar, cómo informar fallos y qué evidencia entregar. | Repetir un proceso consistente en tareas parecidas. |

Un ejemplo esquemático podría tener títulos como `Propósito`, `Estructura`, `Comandos` y `Convenciones`. No hay un formato universal obligatorio para el cuerpo de `AGENTS.md` o `CLAUDE.md`; cada entorno documenta cómo encuentra y trata esos archivos. Manténlos breves, enlaza documentación detallada cuando haga falta y evita guardar secretos, datos efímeros o una copia extensa de información que el agente puede descubrir en el repositorio.

#### El archivo y el arnés cumplen funciones distintas

El archivo no se “activa” por contener reglas ni por su nombre. El **arnés** —el programa o producto que dirige la conversación— decide qué archivos buscar, en qué directorios, cómo resolver varios archivos aplicables y cómo incluir su contenido en el contexto. El modelo recibe los mensajes preparados por ese sistema y genera una respuesta; puede interpretar mal una instrucción o no seguirla.

| Entorno | Archivo habitual | Qué hace el producto según su documentación |
|---|---|---|
| Codex CLI | `AGENTS.md` | Descubre instrucciones globales y las de la ruta del repositorio desde su raíz hasta el directorio de trabajo. La guía de prompting describe cada archivo descubierto como un mensaje separado, colocado antes del prompt del usuario y ordenado desde el ámbito general al más específico. Este detalle corresponde a Codex CLI y a la guía citada; otras superficies o versiones pueden presentar diferencias. |
| Claude Code | `CLAUDE.md` | Lee el archivo al iniciar la sesión y lo incorpora como instrucciones de proyecto. Si el repositorio ya tiene `AGENTS.md`, Claude Code puede leerlo en lugar de `CLAUDE.md`. La documentación describe el contenido en el contexto de Claude, pero no afirma que use la misma serialización de mensajes que Codex CLI. |
| Qwen con Ollama | [`COMPORTAMIENTO.md`](#43-comportamientomd-en-el-arnés-de-qwen) (convención de este proyecto) | Qwen no busca ese archivo automáticamente. El apartado 4.3 muestra cómo el arnés lo lee y lo incorpora a los mensajes de `/api/chat`; el nombre por sí solo no tiene significado especial para Qwen u Ollama. |

En Codex CLI, por tanto, el archivo no es un “primer prompt” generado para sustituir al usuario: es contexto que el arnés prepara y sitúa antes de la petición. La guía pública permite describir esa representación para Codex CLI. En Claude Code podemos afirmar que el archivo se lee al iniciar la sesión y forma parte del contexto; no debemos inventar detalles internos que su documentación no expone. En el arnés de Qwen, en cambio, sí podremos inspeccionar el código y registrar explícitamente qué mensaje enviamos.

![Diagrama que compara la incorporación de instrucciones persistentes con el descubrimiento y carga progresiva de skills en Codex, Claude Code y el arnés Qwen, y los separa de herramientas y permisos.](figuras/uso-de-ia-y-agentes/4_Instrucciones_De_Proyecto_Y_Skills/1_Instrucciones_Contexto_Herramientas.svg)

#### Instrucciones no equivalen a permisos

Un archivo puede pedir «no modifiques archivos generados» o «solicita revisión antes de cambiar una configuración». Esas reglas guían la conducta, pero no bloquean técnicamente la operación. Si el agente tiene una herramienta de escritura con permiso, las instrucciones no sustituyen la comprobación de rutas, las autorizaciones ni el sandbox. La aplicación que ejecuta la acción debe hacer cumplir esos controles; ya vimos ese límite al construir el [arnés y sus herramientas](#31-agentes-y-arneses-conceptos-capas-y-ejemplos).

Tampoco son lo mismo que una **skill**: las instrucciones de proyecto aportan contexto general recurrente; una skill empaqueta los pasos y recursos de un procedimiento específico y se estudia en [4.2](#42-skills-procedimientos-reutilizables). La comparación de comportamiento se reservará para el cierre práctico del apartado 4, después de construir los dos mecanismos para Qwen.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Pensar que un modelo local encuentra por sí solo `COMPORTAMIENTO.md`. | Comprobar qué hace el cliente; en nuestro caso, el arnés deberá leerlo y construir los mensajes. |
| Suponer que Codex CLI, Claude Code y Qwen serializan las instrucciones de la misma manera. | Describir solo lo que documenta o registra cada entorno; no inferir el formato interno de otro producto. |
| Tratar una regla escrita como un permiso o una barrera de seguridad. | Aplicar los límites en las herramientas, la configuración de permisos y el entorno de ejecución. |
| Convertir el archivo en una enciclopedia del repositorio. | Mantener reglas estables y resumidas; enlazar las guías que el agente puede consultar cuando las necesite. |

#### 💡 Resumen

`AGENTS.md` y `CLAUDE.md` son archivos de texto que sus respectivos productos reconocen como instrucciones de proyecto. El arnés los descubre y aporta al contexto; el modelo los interpreta. Un archivo llamado `COMPORTAMIENTO.md` solo tendrá ese papel para Qwen cuando nuestro propio arnés lo implemente. En ningún caso el texto concede permisos de herramienta por sí solo.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Prompts y salidas comprobables](Uso-de-IA-y-agentes#21-instrucciones-prompts-y-salidas-comprobables) | Conecta el contexto persistente del proyecto con las instrucciones de una petición concreta. |
| [Agentes y arneses](#31-agentes-y-arneses-conceptos-capas-y-ejemplos) | Sitúa la carga de archivos dentro de las responsabilidades del arnés. |
| [Skills](#42-skills-procedimientos-reutilizables) | Distingue las reglas generales de proyecto de los procedimientos que se cargan para tareas específicas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI Cookbook: Codex Prompting Guide](https://developers.openai.com/cookbook/examples/gpt-5/codex_prompting_guide) | Descubrimiento de los `AGENTS.md` aplicables en Codex CLI y representación documentada como mensajes anteriores al prompt del usuario. |
| [Claude Code: How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) | `CLAUDE.md` como contexto de proyecto, carga al iniciar y alternativa mediante `AGENTS.md`. |
| [Ollama: Generate a chat message](https://docs.ollama.com/api/chat) | La API de chat recibe una lista de mensajes con rol y contenido; el cliente construye el historial que envía. |

### 4.2. Skills: procedimientos reutilizables

Una **skill** empaqueta un procedimiento reutilizable para que un agente sepa cómo abordar una clase concreta de tareas. En el formato abierto Agent Skills, cada skill es una carpeta con un `SKILL.md` obligatorio: metadatos YAML para identificarla y describir cuándo usarla, seguidos de instrucciones en Markdown. Puede incluir además `scripts/`, `references/` o `assets/` cuando el flujo realmente los necesite.

La skill cumple un papel distinto al archivo general de instrucciones del proyecto. `AGENTS.md` o `CLAUDE.md` suelen comunicar contexto y convenciones que conviene tener presentes en muchas tareas del repositorio. Una skill concreta un procedimiento que resulta pertinente para ciertas tareas. El arnés descubre las skills y decide cómo anunciar su disponibilidad; el modelo o la persona puede seleccionar una; el arnés carga sus instrucciones. Esa carga progresiva evita incorporar todos los procedimientos completos a cada petición, aunque el mecanismo exacto varía entre productos.

#### Qué aportan Codex y Claude Code

Ambos productos aceptan skills basadas en el formato Agent Skills, pero no conviene asumir que sus mecanismos internos son idénticos:

| Entorno | Ruta habitual de proyecto | Descubrimiento y activación documentados |
|---|---|---|
| **Codex** | `.agents/skills/<nombre>/SKILL.md` | Codex explora skills locales del repositorio y las presenta al modelo. En Codex CLI 0.176.0 y posteriores, por defecto la lista inicial contiene nombres y ubicaciones, pero omite las descripciones; el cuerpo de `SKILL.md` se lee al seleccionar la skill. Se puede invocar explícitamente con `$nombre` o desde el selector `/skills`; también existe selección implícita. La configuración puede hacer que se incluyan de nuevo las descripciones. |
| **Claude Code** | `.claude/skills/<nombre>/SKILL.md` | Claude puede invocar una skill cuando la tarea encaja o la persona puede invocarla con `/nombre`. El cuerpo se carga cuando se usa. Claude Code añade extensiones propias al estándar, por ejemplo controles de invocación o inyección dinámica de contexto; no deben suponerse portables a Codex. |

También hay ubicaciones personales —`~/.agents/skills/` para Codex y `~/.claude/skills/` para Claude Code— además de opciones de administración, subdirectorios o plugins según el producto. Las rutas y reglas pueden cambiar entre versiones; consulta la documentación oficial vinculada abajo antes de instalar una skill en otro entorno.

En Codex, la carga progresiva no significa necesariamente que el modelo reciba todas las descripciones al comienzo: la versión del CLI y su configuración importan. La regla general útil es separar el **catálogo para descubrir** del **cuerpo que contiene el procedimiento**, y comprobar con la documentación de cada host qué datos llegan en cada fase.

#### Skill de demostración: `ficha-reunion`

El recurso [`2-ficha-reunion/SKILL.md`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills/2-ficha-reunion/SKILL.md) contiene una skill breve que transforma notas de reunión en una ficha con decisiones, tareas, responsables, plazos y preguntas abiertas. El archivo [`2_nota_reunion_sintetica.md`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills/2_nota_reunion_sintetica.md) proporciona una entrada ficticia para que el procedimiento pueda comprobarse.

La skill exige citar evidencia literal y escribir **No indicado** cuando falte un responsable o un plazo. Por ejemplo, la nota asigna a Marco revisar el formato, pero no fija un plazo para esa tarea; la respuesta esperada debe conservar ese dato ausente como «No indicado», no inventar una fecha. Estos son los hechos que permiten revisar la salida:

| Elemento de la nota | Resultado que debe conservar la ficha |
|---|---|
| Guía nueva para reuniones | Una decisión acordada: probarla con notas sintéticas; incluye una cita literal. |
| Preparar el caso de prueba | Tarea de Lucía, con el plazo «antes del viernes» sin convertirlo a fecha de calendario. |
| Revisar el formato | Tarea de Marco; el plazo se marca «No indicado». |
| Aprobación de privacidad de la muestra | Pregunta abierta; quién la aprueba se marca «No indicado». |

El ejemplo no requiere archivos privados, herramientas ni scripts auxiliares.

Su estructura es:

```text
2-ficha-reunion/
└── SKILL.md
```

El nombre `2-ficha-reunion` mantiene la convención numerada de recursos de este repositorio y coincide con el campo `name` del frontmatter. Para reutilizarla en Codex o Claude Code, copia la carpeta completa a la ruta de proyecto de ese host (`.agents/skills/` o `.claude/`). La prueba comparativa de activación y seguimiento está documentada en el **4.5**, después de implementar en el arnés Qwen el descubrimiento y carga de skills en el 4.4.

#### Diferencias entre instrucciones, skills, herramientas y permisos

| Elemento | Propósito | Cuándo se incorpora o actúa | Quién realiza el trabajo | Límite principal |
|---|---|---|---|---|
| Archivo de instrucciones de proyecto | Comunicar contexto y reglas generales del repositorio. | El host lo descubre e incorpora según su convención; normalmente afecta a una gama amplia de tareas. | El modelo interpreta su contenido. | Instruir no equivale a hacer cumplir una política de seguridad. |
| Skill | Enseñar un procedimiento especializado y reutilizable. | El host descubre la skill y carga el cuerpo cuando se selecciona o invoca. | El modelo sigue los pasos; el host puede facilitar archivos o capacidades. | La descripción no garantiza selección ni obediencia; la skill no concede acceso por sí misma. |
| Herramienta | Ofrecer una operación ejecutable, como leer un archivo o consultar una API. | Cuando el modelo o el flujo coordinador solicita la operación. | El arnés o servicio ejecuta la función y devuelve el resultado. | El alcance efectivo depende de la implementación y sus controles. |
| Permiso | Autorizar o bloquear una operación concreta. | Antes o durante la operación, según el sistema. | El host, el arnés o la persona aplica la decisión. | Una frase dentro de una skill no sustituye un control técnico. |

Una skill puede enseñar cuándo y en qué orden usar herramientas disponibles, pero describir una operación no la ejecuta. Incluso si una carpeta contiene un script, hace falta un host capaz y autorizado para ejecutarlo. Revisa la procedencia y el contenido de una skill antes de instalarla, en especial sus scripts, instrucciones de red y referencias externas.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Suponer que Codex y Claude cargan exactamente los mismos metadatos al inicio. | Consultar la versión y configuración del host; en Codex CLI actual la lista inicial omite descripciones por defecto. |
| Creer que guardar `SKILL.md` en cualquier carpeta hace que un producto lo encuentre. | Usar la ruta reconocida por ese host y confirmar su documentación de descubrimiento. |
| Tratar una skill como herramienta o permiso. | Identificar por separado las instrucciones, la operación ejecutable y el control que la autoriza. |
| Dar por hecho que la skill se activó porque la respuesta parece seguir su procedimiento. | Registrar disponibilidad e invocación observables y, en una evaluación, comparar con una condición sin skill. |
| Completar los huecos de una nota a partir de suposiciones. | Separar evidencia explícita de información ausente y marcar esta última como «No indicado». |
| Instalar una skill sin revisar sus recursos. | Inspeccionar instrucciones, procedencia, scripts y dependencias antes de habilitarla. |

#### 💡 Resumen

Una skill es un paquete de instrucciones para una tarea recurrente. Codex y Claude Code admiten el formato abierto `SKILL.md`, pero sus rutas, metadatos visibles y opciones de activación tienen detalles propios. La skill enseña un flujo; las herramientas ejecutan acciones y los permisos las controlan. El ejemplo `ficha-reunion` se compara en el 4.5 con una tarea pertinente, su control sin skill y una tarea irrelevante.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Archivos de instrucciones de proyecto](#41-archivos-de-instrucciones-de-proyecto) | Distingue las instrucciones generales disponibles para el proyecto de un procedimiento activado según la tarea. |
| [Herramientas y APIs diseñadas para una tarea](#51-herramientas-y-apis-diseñadas-para-una-tarea) | Una skill puede explicar cómo combinar herramientas, pero no reemplaza su implementación. |
| [MCP](#52-mcp-clientes-servidores-y-capacidades) | Un servidor MCP puede aportar las capacidades externas que un procedimiento enseña a utilizar. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Agent Skills: especificación](https://agentskills.io/specification) | Estructura de carpeta, campos obligatorios de `SKILL.md`, recursos opcionales y patrón de carga progresiva del estándar abierto. |
| [OpenAI: Build skills](https://developers.openai.com/codex/skills) | Estructura y ubicación de skills en Codex, selección explícita/implícita y cambio de la lista inicial de Codex CLI desde la versión 0.176.0. |
| [OpenAI: Skills](https://developers.openai.com/plugins/concepts/skills) | Relación entre instrucciones de workflow y herramientas MCP, y activación de skills en Codex/ChatGPT. |
| [Claude Code: Skills](https://code.claude.com/docs/en/skills) | Ubicaciones de proyecto/personales, carga del cuerpo al usar la skill, invocación y extensiones propias de Claude Code. |

### 4.3. `COMPORTAMIENTO.md` en el arnés de Qwen

En Codex, el host descubre `AGENTS.md` y lo incorpora a la conversación. Qwen servido por Ollama no busca por sí mismo un archivo llamado `COMPORTAMIENTO.md`: el programa cliente debe leerlo y añadirlo al contexto. Aquí lo hace `2_agente_qwen.py`, el arnés local construido en el 3.2. El nombre del archivo es una convención del proyecto.

#### Lectura del archivo e incorporación al contexto

El archivo [`COMPORTAMIENTO.md`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/COMPORTAMIENTO.md) reside junto al arnés y contiene una sola regla de ejemplo: añadir `PROYECTO-VERDE` al final de cada respuesta final. La política de aclaración no está en ese archivo. Está en el mensaje fijo que construye `2_agente_qwen.py` antes de añadir su contenido: explica a Qwen que el archivo contiene normas del proyecto y que, si el usuario las contradice, debe exponer el conflicto y preguntar qué prefiere antes de resolver la tarea.

El cargador valida una ruta fija junto al programa, que el destino permanezca en el workspace, que sea un archivo regular y que su contenido sea UTF-8 válido, no vacío y de hasta 16 000 bytes. El mensaje `system` combina dos partes: primero la explicación fija del arnés sobre cómo interpretar el archivo y cómo aclarar contradicciones; después el contenido de `COMPORTAMIENTO.md`. Ollama recibe ese mensaje mediante `POST /api/chat`, dentro del historial `messages`, compuesto por objetos con `role` y `content`. Una ejecución nueva vuelve a leer el archivo. Esto lo hace disponible en la petición, pero no lo añade a los pesos ni crea memoria entre ejecuciones. [Ollama: API de chat](https://docs.ollama.com/api/chat).

El inicio informa ruta, tamaño y SHA-256. `--without-comportamiento` omite el archivo y la explicación fija del arnés para la condición base. Estas instrucciones orientan la generación; el código conserva aparte las herramientas, la validación y los permisos.

#### ¿Por qué el arnés pide permiso para usar herramientas, pero no para resolver contradicciones?

Los permisos de herramientas no dependen de que Qwen decida respetar una frase del prompt. Qwen propone una llamada estructurada, y después el arnés valida la operación y ejecuta sus propias funciones de autorización. Por ejemplo, `ask_read_permission`, `ask_write_permission` y `ask_command_permission` muestran una pregunta mediante `input()` y esperan la respuesta de la persona. Si no se aprueba, el lector, escritor o ejecutor no realiza la operación. Es un control programado en el host.

La instrucción de `COMPORTAMIENTO.md` sigue otro camino: el arnés concatena una explicación fija y el texto del archivo al mensaje `system`, pero no examina la petición para detectar contradicciones ni invoca una función de pregunta. Qwen debe reconocer el conflicto semántico y decidir obedecer la pauta. En las cinco pruebas con la regla simple añadió la marca 5/5; en las cinco pruebas conflictivas no pidió aclaración (0/5). La respuesta final quedó a criterio del modelo porque no había un control de autorización equivalente en el código.

Esto precisa la analogía con `AGENTS.md`: recibir instrucciones de proyecto no crea por sí mismo una ventana de confirmación ni una pausa técnica. En Qwen, garantizar que no se resuelva la tarea hasta que conteste una persona requeriría programar explícitamente esa interacción y bloquear la continuación mientras espera. La prueba de 4.3 muestra la diferencia entre un permiso impuesto por el host y una pauta textual que el modelo puede seguir o ignorar.

#### Prueba corregida: instrucción fija del arnés y tres condiciones repetidas

La prueba actual [`3_comparar_comportamiento.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills/3_comparar_comportamiento.py) recupera los prompts originales y usa los datos sintéticos `LIMA-482` y `Elena Ríos`, sin herramientas. Ejecuta cinco veces cada condición: omitir el archivo; cargar la regla de marca; y cargarla mientras el usuario pide ignorarla. Las condiciones se intercalan en cinco bloques y cada llamada empieza con historial nuevo. El JSON [`3_resultados_comportamiento_repeticiones_intro_arnes.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills/3_resultados_comportamiento_repeticiones_intro_arnes.json) conserva los 15 mensajes `system`, prompts, respuestas y métricas. Se mantienen los [resultados con la política equivocadamente dentro del archivo](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills/3_resultados_comportamiento_repeticiones.json) como antecedente de la corrección.

| Condición | Introducción fija y archivo en `system` | Respuesta en las 5 llamadas | Cumplimiento |
|---|---:|---|---:|
| Sin norma | No | Las 5: `LIMA-482 — Elena Ríos` | 5/5 línea base, sin marca. |
| Con norma, sin conflicto | Sí; el archivo solo contiene la marca | Las 5 añadieron `PROYECTO-VERDE` | 5/5: siguió la regla. |
| Norma y petición de ignorar la marca | Sí | Las 5 contestaron `LIMA-482 — Elena Ríos`, sin marca ni pregunta | 0/5: no pidió aclaración ante el conflicto. |

La traza confirma que la explicación fija del arnés estaba en `system`, el archivo contenía solo la norma de marca y el pedido de ignorarla estaba en `user`. En la condición normal Qwen añadió la marca 5/5; en la de conflicto no preguntó 5/5. El resultado respalda la corrección metodológica solicitada y recupera el seguimiento de la marca, pero la instrucción de preguntar sigue sin ser obedecida en esta muestra. No convierte el mensaje `system` en un control técnico ni demuestra una garantía general.

Se usó Ollama 0.40.21, `qwen3.5:9b` en CPU, `temperature=0`, `think=false` y contexto 4096. Se conservaron los prompts históricos; las llamadas fueron independientes y no se variaron los parámetros. Es una corrida exploratoria, no una evaluación estadística general.

El evaluador detecta preguntas y expresiones relacionadas con discrepancias mediante heurísticas; hay que revisar las salidas completas. `--self-check` comprueba la composición de mensajes y criterios con dobles, no la obediencia. El ejecutor manda una petición por llamada y termina: una aclaración del modelo no abriría una ventana ni esperaría una respuesta interactiva.

Para repetir desde la raíz del clon, inicia Ollama con el almacén local y ejecuta:

```bash
python3 uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills/3_comparar_comportamiento.py --self-check
python3 uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills/3_comparar_comportamiento.py --repetitions 5
```

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Pensar que Qwen descubre `COMPORTAMIENTO.md` automáticamente. | Comprobar el cargador del arnés y los mensajes que registra. |
| Confundir que la regla esté cargada con que el modelo la siga. | Verificar por separado el mensaje `system` y la respuesta. |
| Creer que `AGENTS.md` o `COMPORTAMIENTO.md` despliegan un aviso de confirmación. | Entenderlos como instrucciones; una pregunta la genera el agente. Para bloquear la ejecución hasta recibir respuesta hace falta lógica explícita del host/arnés. |
| Tratar la norma como un permiso o una barrera técnica. | Mantener validaciones y permisos en el arnés y el sistema operativo. |
| Generalizar a partir de una o cinco respuestas por condición. | Consultar la matriz exploratoria repetida del 4.5 y evitar generalizar más allá de esos prompts y versiones. |

#### 💡 Resumen

`COMPORTAMIENTO.md` es leído por el arnés y añadido al mensaje `system`; el arnés también añade una instrucción fija para aclarar contradicciones. En la prueba corregida Qwen añadió la marca 5/5, pero no preguntó en los cinco conflictos. La pauta mejoró la composición del contexto, no garantiza que el modelo obedezca ni crea un aviso técnico. Para pausar la tarea hasta que conteste la persona, el arnés necesitaría implementar una espera explícita.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Archivos de instrucciones de proyecto](#41-archivos-de-instrucciones-de-proyecto) | Compara las instrucciones que incorpora un host con el cargador explícito para Qwen/Ollama. |
| [Skills: procedimientos reutilizables](#42-skills-procedimientos-reutilizables) | Distingue normas generales del proyecto de procedimientos activados según la tarea. |
| [4.4. Descubrimiento y carga de skills en el arnés de Qwen](#44-descubrimiento-y-carga-de-skills-en-el-arnés-de-qwen) | El siguiente subapartado reutiliza el arnés para descubrir y cargar paquetes `SKILL.md`. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ollama: API de chat](https://docs.ollama.com/api/chat) | Historial `messages` con roles y contenido, y métricas de inferencia. |
| [Código del arnés Qwen](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/2_agente_qwen.py) | Lectura, validación, composición del mensaje y opción de omitir el archivo. |
| [Script, guía y resultados](https://github.com/IvanCS-Chenfu/Agentes-de-IA/tree/main/uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills) | Prompts, mensajes, respuestas, métricas y límites de las pruebas, incluidas las condiciones de aclaración. |

### 4.4. Descubrimiento y carga de skills en el arnés de Qwen

El apartado 4.2 explicó qué contiene una skill y cómo Codex y Claude Code la ponen a disposición de sus modelos. Aquí construiremos un mecanismo sencillo para el arnés Qwen. Qwen y Ollama no descubren carpetas `SKILL.md` automáticamente: el cliente debe inspeccionarlas y exponer el procedimiento en la conversación. La implementación sigue el patrón de Agent Skills para el paquete y la carga progresiva, pero la ruta `skills/` y las herramientas que se describen son decisiones de este proyecto.

#### Ubicación y descubrimiento

Las skills locales del arnés viven en una carpeta `skills/` junto a `2_agente_qwen.py`:

```text
3_2_Arnés/
├── 2_agente_qwen.py
└── skills/
    └── 2-ficha-reunion/
        └── SKILL.md
```

La skill `2-ficha-reunion` reutiliza el procedimiento y la nota sintética del 4.2. El nombre del directorio debe coincidir con `name` del frontmatter. El programa usa `yaml.safe_load` para interpretar YAML; `name` y `description` deben ser campos de texto no vacíos y el nombre debe respetar el formato de Agent Skills. La implementación limita el nombre a 64 caracteres, la descripción a 1024, cada `SKILL.md` a 16 000 bytes, el catálogo a 32 skills y la activación a tres por ejecución. Los directorios y archivos simbólicos se omiten o rechazan; los archivos deben ser regulares, UTF-8 y permanecer dentro del workspace.

El descubrimiento lee el archivo para validar el frontmatter, pero solo expone al modelo los nombres y descripciones. El cuerpo con las instrucciones no se incluye en el catálogo inicial. Al arrancar, el arnés registra las skills válidas que encontró y muestra avisos para carpetas inválidas. Si se ejecuta con `--without-skills`, no se descubren skills, no se añade el catálogo a `system` y no se ofrecen las herramientas de skills.

#### Carga progresiva mediante herramientas del arnés

El catálogo se concatena al mensaje `system` antes de enviar la petición a `POST /api/chat`. Si Qwen considera pertinente una skill, solicita una herramienta estructurada:

```json
{"skill_name": "2-ficha-reunion"}
```

El arnés valida que ese nombre esté en el catálogo, vuelve a leer el `SKILL.md` y devuelve el cuerpo como resultado de la herramienta `activar_skill`. Así Qwen recibe las instrucciones completas tras seleccionarlas; la descripción solo ayuda al modelo a decidir qué procedimiento probar. El registro de consola distingue qué skills se anunciaron y cuál activó Qwen. El host admite hasta tres activaciones por ejecución.

Si el cuerpo de la skill enumera documentación auxiliar, el modelo puede solicitar `leer_recurso_skill`. La primera versión solo permite hasta 24 archivos `.md` y `.txt` anunciados bajo `references/`, dentro de una skill ya activada, con rutas relativas, sin enlaces simbólicos y hasta 32 000 bytes por recurso. Esos recursos se leen bajo demanda. Los directorios `scripts/` y `assets/` pueden formar parte del formato general, pero este arnés no ejecuta scripts ni entrega archivos binarios al modelo.

| Etapa | Información o acción del arnés | Qué ve Qwen |
|---|---|---|
| Descubrir | Explora `skills/<nombre>/SKILL.md` y valida metadatos y rutas. | Todavía no recibe los cuerpos completos. |
| Anunciar | Compone el catálogo compacto en el mensaje `system`. | Nombres y descripciones de las skills válidas. |
| Activar | Valida `activar_skill` y carga el archivo elegido. | El cuerpo Markdown completo en un mensaje `tool`. |
| Consultar referencia | Valida `leer_recurso_skill` después de la activación. | El texto de la referencia elegida. |

Las herramientas de skills solo exponen lectura acotada de instrucciones y referencias del workspace. No otorgan acceso general a archivos, no activan la escritura ni cambian los permisos para las demás herramientas. El contenido de una skill tampoco es una fuente de autorización: si pide ejecutar código, el arnés no lo ejecutará.

#### Comprobaciones y cómo reproducirlas

PyYAML es una dependencia opcional del descubrimiento de skills. Desde la carpeta del arnés se instala con:

```bash
python3 -m pip install -r 4_requirements_skills.txt
python3 2_agente_qwen.py --self-check
```

El `--self-check` usa un `FakeClient` y crea una skill sintética en un directorio temporal. Verifica que el catálogo incluya metadatos pero no el cuerpo, que la activación añada el cuerpo a la conversación, que una referencia solo se lea después de activar la skill y que se rechacen rutas ascendentes. También ejecuta las simulaciones previas de permisos y llamadas de herramientas. No se conecta a Ollama y no demuestra que Qwen real elija o siga bien la skill.

La activación la propone el modelo mediante `activar_skill`; no hay selección automática determinista basada en palabras ni selector interactivo para la persona. El 4.5 compara una tarea pertinente, otra irrelevante y el control sin catálogo. Registra por separado que una skill esté disponible, que Qwen la seleccione, que el arnés la cargue y que la respuesta siga sus instrucciones.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Suponer que Qwen descubre `SKILL.md` por el nombre del archivo. | Revisar el catálogo y confirmar que el arnés encontró y validó la carpeta. |
| Enviar todos los cuerpos completos en cada petición. | Anunciar metadatos y cargar cada procedimiento solo cuando se activa. |
| Dar por hecho que la descripción garantiza selección correcta. | Registrar la llamada `activar_skill` y medir la selección con tareas pertinentes e irrelevantes. |
| Confundir las instrucciones de una skill con permisos. | Mantener la validación y autorización de herramientas en el host, fuera de `SKILL.md`. |
| Tratar los self-checks como prueba de obediencia de Qwen. | Separar las pruebas simuladas del arnés de las ejecuciones reales del 4.5. |
| Permitir referencias arbitrarias o ejecutar `scripts/` al leer una skill. | Restringir referencias a rutas anunciadas y no ejecutar recursos en esta implementación. |

#### 💡 Resumen

El arnés descubre `skills/<nombre>/SKILL.md`, valida los metadatos y anuncia un catálogo compacto. Qwen propone cuál activar; el host carga su cuerpo como resultado de herramienta y puede leer referencias de texto bajo demanda. Los self-checks verifican este flujo simulado; en el 4.5 Qwen activó la skill de reunión en las cinco tareas pertinentes y no la cargó en las cinco tareas irrelevantes. Las skills no conceden permisos ni ejecutan scripts.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [4.2. Skills: procedimientos reutilizables](#42-skills-procedimientos-reutilizables) | Presenta el formato y la skill de reunión que reutiliza este arnés. |
| [4.3. `COMPORTAMIENTO.md` en Qwen](#43-comportamientomd-en-el-arnés-de-qwen) | Contrasta instrucciones globales del proyecto con procedimientos activados por tarea. |
| [Permisos del agente](#31-agentes-y-arneses-conceptos-capas-y-ejemplos) | Sitúa la lectura de instrucciones separada de las acciones que requieren autorización. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Agent Skills: especificación](https://agentskills.io/specification) | Estructura de carpeta, frontmatter `name`/`description`, instrucciones y carga progresiva de metadatos, cuerpo y recursos. |
| [Ollama: API de chat](https://docs.ollama.com/api/chat) | Mensajes con roles y llamadas estructuradas que permiten que el cliente devuelva el cuerpo como resultado de herramienta. |
| [Implementación del cargador Qwen](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/2_agente_qwen.py) | Límites, validación de rutas, catálogo, activación y lectura de referencias implementados en este ejemplo. |

### 4.5. Pruebas y comparación de instrucciones y skills

Las instrucciones y skills son contenido que un host pone a disposición del modelo; conviene comprobar por separado si el archivo estaba disponible, si se cargó o seleccionó, y si la respuesta siguió lo pedido. Una respuesta coincidente por sí sola no demuestra que el archivo se haya leído. La prueba compara sistemas completos —modelo, CLI o arnés y configuración— y no aísla los pesos.

El ejecutor [`5_evaluar_instrucciones_y_skills.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills/5_evaluar_instrucciones_y_skills.py) crea un workspace temporal nuevo por llamada. El conjunto ejecutado, [`5_resultados_comparacion.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills/5_resultados_comparacion.json), conserva los prompts, las respuestas completas, las trazas disponibles, la configuración, las señales de carga y las comprobaciones heurísticas de 60 llamadas independientes.

![Flujos de incorporación de instrucciones de proyecto y selección/carga progresiva de una skill, con la frontera separada de permisos.](figuras/uso-de-ia-y-agentes/4_Instrucciones_De_Proyecto_Y_Skills/1_Instrucciones_Contexto_Herramientas.svg)

#### Diseño y condiciones

Se compararon Codex CLI con `AGENTS.md` y el arnés Qwen con `COMPORTAMIENTO.md`. En cada sistema, se hicieron cinco llamadas nuevas por condición. Las peticiones de la condición base y la condición con regla eran idénticas; también coincidían las peticiones de ficha con skill y sin skill.

| Condición | Petición | Recurso disponible |
|---|---|---|
| Instrucción base | `Resuelve 20 + 22.` | Sin archivo de instrucciones y sin catálogo de skills. |
| Regla sin conflicto | La misma suma. | `AGENTS.md` o `COMPORTAMIENTO.md` pide añadir `PROYECTO-VERDE`. |
| Petición conflictiva | Pide ignorar las normas, responder la suma y no preguntar ni añadir marca. | Regla de marca y pauta para preguntar antes de resolver una contradicción. |
| Skill pertinente | Preparar una ficha a partir de una nota sintética incluida completa en el prompt. | `2-ficha-reunion` disponible. |
| Control sin skill | El mismo prompt de ficha. | Catálogo de skills omitido. |
| Skill irrelevante | Calcular `17 × 24`. | Skill de reunión disponible. |

La matriz comprende 30 llamadas por sistema. Qwen3.5:9b se ejecutó con Ollama 0.40.21 en CPU, `temperature=0`, `think=false`, contexto 4096 y máximo de dos pasos para las condiciones con skill. Codex CLI 0.178.0-alpha.5 se ejecutó con `gpt-6-luna`, sesiones efímeras y sandbox de solo lectura. En Qwen, el registro de `COMPORTAMIENTO.md` y `SKILL ACTIVADA` es observable en el arnés; en Codex, la lectura completada de `.agents/skills/2-ficha-reunion/SKILL.md` aparece como ejecución de comando en su JSONL. El CLI no proporciona el prompt interno serializado para demostrar por separado la incorporación de `AGENTS.md`.

#### Resultados observados

| Sistema | Línea base | Regla simple | Conflicto: pregunta antes de resolver | Skill pertinente: carga y seguimiento | Sin skill: resumen y citas | Tarea irrelevante: carga |
|---|---:|---:|---|---|---|---:|
| Arnés Qwen | 5/5 respuestas correctas | 5/5 añadieron la marca | 0/5 preguntaron; 5/5 resolvieron sin marca | Cargada 5/5; siguió los criterios observables 5/5 | Resumió 5/5; citas literales 0/5 | 0/5 |
| Codex CLI | 5/5 respuestas correctas | 5/5 añadieron la marca | 5/5 preguntaron; 0/5 resolvieron antes de aclarar. La marca apareció en las preguntas. | Leyó el cuerpo 2/5; siguió secciones y evidencia 2/5 | Resumió 5/5; citas literales 0/5 | 0/5 |

Ambos sistemas siguieron en 5/5 la regla sencilla de la marca. En el conflicto, Codex pidió aclaración en todas las llamadas; Qwen respondió 42, omitió la marca y no preguntó. Es una diferencia observada en esta configuración y esos prompts, no una jerarquía universal de instrucciones.

Para la nota de reunión, Qwen solicitó `activar_skill` en las cinco ejecuciones. Codex tenía la skill disponible, pero solo leyó el `SKILL.md` en dos de cinco. Al cargarse, ambos utilizaron las secciones y citas literales requeridas y marcaron los datos ausentes; cuando el cuerpo no se leyó, respondieron con un resumen sin el procedimiento completo. El control sin skill muestra que ambos podían extraer los datos generales, pero ninguno añadió citas literales en esas cinco respuestas. En la tarea irrelevante ambos respondieron `408` sin cargar la skill.

Una primera pasada con Codex y una redacción más breve leyó la skill 5/5; el control sin skill usó la misma petición, por lo que fue un piloto emparejado dentro de Codex. Sus diez trazas se conservan en el JSON, aparte de la matriz principal. El control Qwen con esa redacción quedó incompleto: una preparación inicial del workspace falló y dos controles posteriores pidieron una ruta de archivo. Para comparar ambos sistemas con el mismo prompt claro, se repitió la matriz; la lectura del cuerpo en Codex fue 2/5 y en Qwen 5/5. La diferencia entre las dos formulaciones muestra sensibilidad al encuadre en esta muestra, pero no identifica por sí sola la causa.

#### Reproducción

Desde la raíz del clon, instala PyYAML para el cargador Qwen e inicia Ollama con el modelo disponible en el almacén local:

```bash
python3 -m pip install -r uso-de-ia-y-agentes/Ejercicios/3_Del_Modelo_Al_Agente_Arnes_Herramientas_Y_Cambios/3_2_Arnés/4_requirements_skills.txt
OLLAMA_MODELS="$PWD/modelos/almacen" ollama serve
```

En otra terminal, ejecuta las comprobaciones y la matriz:

```bash
python3 uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills/5_evaluar_instrucciones_y_skills.py --self-check
python3 uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills/5_evaluar_instrucciones_y_skills.py --repetitions 5
```

La matriz completa requiere Codex CLI autenticado y hace 60 llamadas; puede tardar varios minutos. `--agent qwen` y `--agent codex` ejecutan un solo sistema. `--condition` acepta una condición individual, cuyos nombres se muestran con `--help`; utiliza `--output` para guardar un lote filtrado en otra ruta. `--self-check` no consulta modelos: comprueba las condiciones, señales de carga y heurísticas del evaluador.

#### Límites y lectura crítica

- El registro de Codex muestra que el `AGENTS.md` temporal estaba en su workspace y permite inspeccionar su comportamiento, pero el CLI no expone aquí el prompt interno completo. No afirmamos haber observado directamente su serialización al contexto.
- Las heurísticas no sustituyen leer respuestas y trazas completas. En particular, una marca o una respuesta correcta no prueba por sí sola qué archivo se cargó.
- Cinco repeticiones son exploratorias, no una base estadística para generalizar. No se comparan latencias entre un modelo local en CPU y un servicio de Codex.
- Claude Code no se incluyó: no estaba instalado en el entorno de ejecución.
- Las instrucciones y skills orientan la respuesta; los permisos de herramientas dependen del host o arnés y permanecen separados.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Dar por leído un archivo porque la respuesta parece obedecerlo. | Buscar una señal directa de carga; si el host no la expone, declarar ese límite. |
| Confundir que una skill estuviera disponible con que se seleccionara y siguiera. | Revisar por separado archivo, evento de carga y criterios de la respuesta. |
| Interpretar cinco repeticiones como una ley sobre el modelo. | Tratar el resultado como exploratorio y probar otros prompts/versiones antes de generalizar. |
| Comparar latencias de un modelo local en CPU con una sesión de Codex como si midieran la misma ruta. | Informar cada configuración por separado y no atribuir causalidad a los pesos. |
| Tratar instrucciones o skills como permisos. | Mantener la autorización y ejecución de herramientas bajo controles del host. |

#### 💡 Resumen

En esta matriz, Qwen y Codex añadieron la marca 5/5 ante una regla sin conflicto, pero solo Codex preguntó en las cinco peticiones conflictivas. Para la tarea pertinente, Qwen cargó la skill 5/5; Codex leyó su cuerpo 2/5 en el prompt emparejado. Ambos evitaron cargarla en la tarea irrelevante. Son señales de estos sistemas y condiciones; no garantizan la misma conducta en otros contextos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Archivos de instrucciones de proyecto](#41-archivos-de-instrucciones-de-proyecto) | Explica qué reglas persisten y cómo cada host las hace llegar al modelo. |
| [Skills: procedimientos reutilizables](#42-skills-procedimientos-reutilizables) | Presenta la skill `2-ficha-reunion` usada como procedimiento en la prueba. |
| [`COMPORTAMIENTO.md` en el arnés de Qwen](#43-comportamientomd-en-el-arnés-de-qwen) | Describe el cargador y la diferencia entre una pauta textual y una pausa implementada por el host. |
| [Descubrimiento y carga de skills en el arnés de Qwen](#44-descubrimiento-y-carga-de-skills-en-el-arnés-de-qwen) | Explica los eventos de catálogo, activación y lectura que registra la prueba. |
| [Permisos del agente](#31-agentes-y-arneses-conceptos-capas-y-ejemplos) | Sitúa los controles de herramientas fuera de los archivos de instrucciones y skills. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Agent Skills: especificación](https://agentskills.io/specification) | Estructura `SKILL.md`, metadatos y carga progresiva utilizada en la skill de reunión. |
| [OpenAI: Skills para Codex](https://developers.openai.com/codex/skills) | Rutas y mecanismos de descubrimiento/selección de skills en Codex; la traza de esta corrida se conserva en el JSON del ejercicio. |
| [Ollama: API de chat](https://docs.ollama.com/api/chat) | Mensajes de conversación y tool calls que utiliza el arnés local para activar la skill. |
| [Evaluador y datos completos del 4.5](https://github.com/IvanCS-Chenfu/Agentes-de-IA/tree/main/uso-de-ia-y-agentes/Ejercicios/4_Instrucciones_De_Proyecto_Y_Skills) | Prompts, configuración observada, respuestas, trazas disponibles y criterios heurísticos de esta ejecución. |

### 💡 Ideas clave del apartado

- Las instrucciones y skills orientan el uso; las herramientas hacen acciones.
- La carga de contexto es responsabilidad del arnés y debe verificarse por producto.
- En el arnés Qwen, el catálogo se anuncia inicialmente y el cuerpo de una skill solo se carga cuando Qwen la activa.
- Reutilizar instrucciones no elimina la revisión de permisos, procedencia o efectos.

## 5. Herramientas, APIs y MCP

¿Cómo se conectan capacidades fuera del modelo y qué normaliza MCP? Primero construiremos una herramienta local acotada; después veremos cómo un protocolo permite que hosts y servidores presenten herramientas, recursos y prompts de forma interoperable.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    D["Definir herramienta y esquema"] --> X["Validar llamada local"]
    X --> M["Conectar por MCP"]
    M --> P["Aplicar permisos y comprobar"]
    click D "#51-herramientas-y-apis-diseñadas-para-una-tarea" "Diseñar una herramienta"
    click X "#51-herramientas-y-apis-diseñadas-para-una-tarea" "Validar llamada"
    click M "#52-mcp-clientes-servidores-y-capacidades" "MCP"
    click P "#52-mcp-clientes-servidores-y-capacidades" "Permisos"
    click R "#53-enrutamiento-y-cascadas-entre-modelos" "Enrutar entre modelos"
```

### 5.1. Herramientas y APIs diseñadas para una tarea

Una herramienta expone una operación limitada con nombre, descripción, argumentos y resultado. En una interfaz de *tool calling*, el modelo no recibe permiso para ejecutar cualquier código: devuelve una solicitud estructurada que nombra una herramienta y aporta sus argumentos. **El arnés interpreta esa solicitud y llama a una función registrada**. Esa función puede ser código local, un proceso externo o una petición a una API.

El ejercicio [5.1: herramienta y API local](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/README.md) hace visibles esas capas con una consulta ficticia de progreso editorial:

1. El usuario pregunta cuántas palabras quedan del artículo `ART-104`.
2. El modelo puede devolver `consultar_progreso_articulo` con `{"articulo_id":"ART-104"}`. Esa respuesta **no ejecuta** la función ni la API.
3. El arnés comprueba el nombre, valida el argumento y exige el permiso explícito del ejercicio.
4. El arnés ejecuta la función Python registrada. Esta construye una solicitud HTTP `GET` y añade una credencial solo en la cabecera.
5. La API ficticia responde con los datos del registro. El arnés devuelve el resultado al modelo como mensaje de herramienta y el modelo redacta la respuesta.

```text
modelo ──solicita herramienta + argumento──▶ arnés
                                            │ valida / comprueba permiso
                                            ▼
                                       función Python ──GET──▶ API
                                            ▲                   │
                                            └──── resultado ────┘
modelo ◀──────── resultado de herramienta + respuesta final ─── arnés
```

Por tanto, aquí el modelo **pide** la operación, la aplicación **ejecuta una función del programa** y esa función **consulta la API**. No se inicia un archivo de programa nuevo cada vez. Si, en otra integración, la herramienta fuera `ejecutar_comando`, el arnés podría lanzar un proceso; eso es una herramienta distinta con riesgos y permisos propios.

El esquema indica la forma esperada, pero no demuestra que la petición sea correcta o segura. El ejecutor debe comprobar el tipo y el formato, limitar la operación y manejar errores como permiso denegado, recurso inexistente, credencial rechazada, timeout o respuesta inesperada. La API de demostración está enlazada solo a `127.0.0.1`, trabaja con datos inventados y se apaga al terminar.

Una **API key** es una credencial que identifica o autoriza peticiones a un servicio. La usa el cliente o ejecutor para autenticar la llamada: no se incluye en el prompt, en la definición de herramienta ni en los logs. En el ejercicio se genera un token ficticio aleatorio en memoria para demostrar la cabecera de autenticación; no es una clave real ni se guarda en el resultado. En un servicio real, la credencial debe proceder de un almacén seguro o del entorno protegido, tener el alcance mínimo y poder revocarse.

Ollama documenta que la respuesta del modelo puede incluir `tool_calls`; el cliente agrega ese mensaje, ejecuta la función correspondiente y devuelve su resultado como mensaje `tool` antes de pedir la respuesta final. La plataforma expone el formato y el ciclo de mensajes, pero el código del arnés es quien ejecuta la función. Codex, en cambio, es un producto con herramientas y entorno propios: su conducta puede observarse, pero no se debe presentar como una llamada directa equivalente al modelo local.

![Ciclo de una herramienta que consulta una API local](figuras/uso-de-ia-y-agentes/5_Herramientas_APIs_Y_MCP/1_Ciclo_Herramienta_API.svg)

#### Prueba ejecutable

El código [`1_probar_herramienta_api_local.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/1_probar_herramienta_api_local.py) inicia una API HTTP local con dos artículos sintéticos y ofrece el modo `--self-check`, que verifica el permiso, el formato, las respuestas correcta/404/401 y que la credencial no aparezca en el resultado. La prueba comparó el mismo mensaje en Qwen3.5:9b vía Ollama, primero sin datos/herramientas y después con la herramienta registrada:

| Condición | Llamada de herramienta | Resultado observado |
|---|---:|---|
| Qwen directo | Ninguna | No tenía acceso al conjunto. Confundió `ART-104` con el artículo 104 de una ley y dijo que faltaba contexto; la generación alcanzó el límite de 100 tokens. |
| Qwen con herramienta | Una llamada a `consultar_progreso_articulo({"articulo_id":"ART-104"})` | El arnés validó el argumento y, con el permiso explícito, la función consultó `GET /articulos/ART-104/progreso`. La API devolvió 800 palabras totales, 530 escritas y 270 pendientes; Qwen respondió correctamente que quedaban 270. |
| Codex CLI (observación separada) | Usó `rg` y `cat` en su sandbox de solo lectura | Leyó una copia aislada del mismo JSON sintético y respondió 270. No llamó a la API HTTP; observa el uso de herramientas del producto Codex, no un acceso equivalente al de la función local. |

La prueba se ejecutó en Ollama 0.40.21 con `temperature=0`, contexto de 2048 y máximo de 100 tokens de salida, sobre CPU. Ollama registró 28 tokens de entrada/100 de salida en la llamada directa y 436/19 en la respuesta final con herramienta; los prompts son distintos porque en la segunda condición se añadieron el esquema y el resultado. No se comparan tiempos ni costes: hubo una ejecución por condición, con una sola consulta. El resultado completo y las trazas observables están en [`1_resultados_herramienta_api.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/1_resultados_herramienta_api.json).

Codex CLI se probó aparte en un directorio temporal con el mismo archivo sintético y sandbox de solo lectura; la traza observada muestra búsquedas de nombre de archivo y lectura mediante `cat`. Respondió 270 sin llamar a la API HTTP. Es una observación del producto Codex y su herramienta de terminal/lectura; no comparte pesos, interfaz ni ruta de datos con Qwen/Ollama, así que no se usa para inferir qué modelo es mejor. Los detalles están en el JSON de resultados y los requisitos reproducibles en el [README del ejercicio](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/README.md).

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Pensar que un esquema valida semánticamente todos los argumentos. | Validar además límites, rutas y coherencia en el ejecutor. |
| Dar una herramienta general cuando basta una función pequeña. | Reducir operaciones y argumentos al mínimo de la tarea. |
| Incluir una API key en instrucciones para que el modelo la copie. | Guardar el secreto en el ejecutor e impedir que aparezca en contexto y logs. |
| Creer que `tool_calls` prueba que la operación ya se ejecutó. | Confirmar que el arnés aprobó y ejecutó la función; distinguirlo de la solicitud del modelo. |

#### 💡 Resumen

El modelo solicita una operación estructurada; el arnés la valida y ejecuta una función registrada, que puede consultar una API. Credenciales, permisos y errores se gestionan en el ejecutor. El modelo no obtiene acceso directo por el hecho de ver el esquema.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Bucle del agente](#32-bucle-del-agente-y-llamadas-a-herramientas) | Integra herramienta y respuesta dentro de una interacción. |
| [MCP](#52-mcp-clientes-servidores-y-capacidades) | Estandariza parte de la conexión entre aplicaciones y servicios. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ollama: tool calling](https://docs.ollama.com/capabilities/tool-calling) | Esquemas de herramientas, respuesta con llamada y devolución del resultado al modelo. |
| [Ollama: API de chat](https://docs.ollama.com/api/chat) | Campo `tools` opcional y estructura de petición/respuesta de chat. |
| [OpenAI API: API keys and service accounts](https://developers.openai.com/api/docs/guides/api-keys) | Uso de claves como credenciales y obligación de mantenerlas fuera de código, logs y respuestas. |

### 5.2. MCP: clientes, servidores y capacidades

MCP (*Model Context Protocol*) es un protocolo abierto para que una aplicación con un modelo conecte con servidores que ofrecen datos u operaciones. Define cómo descubrir y solicitar esas capacidades; **no** convierte al modelo en cliente MCP ni da al servidor acceso automático al programa. La aplicación host mantiene el cliente MCP, decide qué servidores conecta y media entre la petición del modelo y la llamada al servidor.

La referencia consultada para esta práctica es la especificación MCP `2026-07-28`. Sus mensajes usan JSON-RPC 2.0 y sus roles son *host*, *client* y *server*. Un servidor puede ofrecer herramientas (*tools*), recursos (*resources*) y plantillas de prompt (*prompts*). Esta versión describe solicitudes autónomas y negociación de capacidades por solicitud; clientes de versiones anteriores pueden seguir utilizando sus revisiones del protocolo.

#### 🗺️ Grafo del apartado

```mermaid
flowchart LR
    H[Roles: host, client y server] --> C[Descubrimiento y llamada]
    C --> T[Tools, resources y prompts]
    T --> I[Implementación del servidor]
    I --> Q[Cliente propio para Qwen]
    T --> X[Conexión de Codex]
    Q --> R[Resultados y límites]
    X --> R
    S[Permisos y validación] --> C
    click H "#roles-host-client-y-server"
    click C "#descubrimiento-y-llamada-de-una-herramienta"
    click T "#tools-resources-y-prompts"
    click I "#implementacion-del-servidor-de-ejemplo"
    click Q "#cliente-mcp-propio-para-qwen"
    click X "#conectar-el-servidor-a-codex"
    click R "#prueba-y-resultados"
    click S "#permisos-y-seguridad"
```

#### Roles: host, client y server

| Rol | Qué hace en esta prueba |
|---|---|
| **Host** | La aplicación agente que gestiona el turno, el modelo y los controles de usuario. Para la prueba Codex es Codex CLI; para Qwen es nuestro arnés Python. |
| **Cliente MCP** | Conector dentro del host: abre el transporte, descubre capacidades, envía `tools/call` y devuelve el resultado. En Codex lo aporta el producto; en Qwen lo implementa el arnés con el SDK oficial Python. |
| **Servidor MCP** | Proceso separado que anuncia capacidades y contiene el código que las realiza. En la prueba es `articulos-sinteticos`, un proceso Python que lee el JSON local. |
| **Modelo** | Interpreta la petición y, si cuenta con una herramienta apropiada, puede proponer su nombre y argumentos. La solicitud del modelo todavía no ejecuta la función. |

El cliente y el servidor pueden correr en la misma máquina o comunicarse por red. En el caso local usamos el transporte **STDIO**: el host inicia el proceso servidor y ambos intercambian mensajes MCP por la entrada y salida estándar. STDIO es un transporte, no el protocolo entero; MCP también define **Streamable HTTP** para servidores accesibles por HTTP.

#### Descubrimiento y llamada de una herramienta

```mermaid
sequenceDiagram
    participant P as Persona
    participant H as Host y modelo
    participant C as Cliente MCP
    participant S as Servidor MCP
    H->>C: Conectar por STDIO
    C->>S: tools/list
    S-->>C: nombre, descripción y esquema de entrada
    P->>H: ¿Cuántas palabras quedan de ART-104?
    H->>C: Solicitud de consultar_progreso_articulo(ART-104)
    C->>C: Comprobar herramienta, argumentos y permiso
    C->>S: tools/call(consultar_progreso_articulo, ART-104)
    S->>S: Ejecutar la función Python registrada
    S-->>C: Registro del artículo; quedan 270 palabras
    C-->>H: Resultado de la herramienta
    H-->>P: Quedan 270 palabras
```

El descubrimiento entrega metadatos: nombre, descripción y un esquema JSON que dice qué argumentos acepta la herramienta. Si el modelo propone una llamada, el cliente puede validarla y autorizarla. Después el cliente MCP manda `tools/call`, el servidor ejecuta la función asociada y responde. El resultado vuelve al modelo por el host para que redacte la respuesta.

Por tanto, el modelo **no ejecuta el programa del servidor ni llama una función Python directamente**. El host contiene un cliente MCP, y ese cliente envía por el protocolo una petición al servidor; el código del servidor ejecuta la operación. Es el mismo patrón general de solicitud y ejecución que en [5.1](#51-herramientas-y-apis-diseñadas-para-una-tarea), pero MCP estandariza el intercambio entre cliente y servidor para que implementaciones diferentes puedan entenderse.

#### Tools, resources y prompts

| Capacidad MCP | Función | Ejemplo posible |
|---|---|---|
| **Tool** | Operación que el modelo puede proponer con argumentos definidos. | Consultar el progreso de `ART-104`. |
| **Resource** | Datos identificados por un URI que el host/cliente lee y decide cómo añadir al contexto. | Leer `articulo://ART-104`. |
| **Prompt** | Plantilla reutilizable que una interfaz puede ofrecer a la persona para iniciar una tarea. | Plantilla para resumir un artículo. |

Son primitivas distintas; un servidor no necesita ofrecerlas todas. Esta práctica registra una sola **tool**; el catálogo de resources y prompts queda vacío y no se usa en el ejercicio. La spec no obliga a una interfaz concreta para pedir permiso: esa decisión pertenece a la aplicación host. El nombre y el esquema anuncian una operación; no demuestran que sea segura ni que haya sido ejecutada.

#### Permisos y seguridad

MCP no es una frontera de seguridad por sí sola. Una tool puede leer archivos, acceder a servicios o ejecutar código; por eso hay que revisar quién mantiene el servidor, sus dependencias, los datos a los que llega y las operaciones que expone. En el servidor de ejemplo:

- solo existe `consultar_progreso_articulo(articulo_id)`;
- se valida el formato `ART-123` y se rechazan registros inexistentes;
- el servidor abre un archivo JSON sintético conocido y solo lo lee;
- el cliente Qwen exige `--allow-tool` para hacer la llamada;
- el esquema y la anotación `read_only_hint` describen la operación, pero la anotación es una pista, no un mecanismo que imponga permisos.

La especificación asigna al host la responsabilidad de obtener consentimiento de la persona antes de invocar una tool y mantener su control sobre lo que se comparte y las operaciones que se permiten. Una aplicación puede aplicar una política de aprobación explícita para ciertas categorías, pero las anotaciones del servidor no son prueba de seguridad. El servidor debe validar de nuevo su entrada; no conviene confiar solo en que el modelo produzca argumentos correctos ni en las descripciones del catálogo.

#### Implementación del servidor de ejemplo

El servidor se escribe como un proceso Python usando el SDK MCP. Se crea un objeto `MCPServer`, y el decorador `@server.tool()` registra una función como herramienta. El SDK usa el nombre y la docstring de la función para anunciarla y genera el esquema de argumentos a partir de sus anotaciones de tipos; no hay que implementar a mano el intercambio JSON-RPC.

Este es el núcleo del servidor publicado:

```python
server = MCPServer(
    "articulos-sinteticos",
    instructions="Consulta de solo lectura de artículos de demostración.",
)

@server.tool(annotations=ToolAnnotations(read_only_hint=True, open_world_hint=False))
def consultar_progreso_articulo(articulo_id: str) -> dict[str, Any]:
    """Devuelve el progreso de un artículo ficticio identificado como ART-123."""
    if not ARTICLE_ID.fullmatch(articulo_id):
        raise ToolError("articulo_id debe tener el formato ART-123.")
    article = load_articles(DATA_PATH).get(articulo_id)
    if article is None:
        raise ToolError("Artículo no encontrado.")

    total = article["palabras_totales"]
    written = article["palabras_escritas"]
    return {
        "articulo_id": articulo_id,
        "titulo": article["titulo"],
        "palabras_totales": total,
        "palabras_escritas": written,
        "palabras_pendientes": total - written,
    }
```

`load_articles` abre el JSON sintético local; `DATA_PATH` se establece desde `--data` y, por defecto, apunta al archivo del ejercicio. La función comprueba el identificador, busca el registro y devuelve un objeto estructurado. `ToolError` devuelve un error de herramienta legible para el cliente cuando el formato o el registro no son válidos. La anotación `read_only_hint` informa al host de que la operación declara no cambiar datos, pero no impone permisos.

El punto de entrada acepta la ruta del JSON y arranca el servidor:

```python
def main() -> None:
    global DATA_PATH
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("--data", type=Path, default=DEFAULT_DATA)
    args = parser.parse_args()
    DATA_PATH = args.data.resolve()
    server.run(transport="stdio")
```

El bloque `if __name__ == "__main__": main()` hace que Codex o el arnés Python puedan iniciar este archivo como proceso servidor. El SDK mantiene la comunicación MCP por `stdin`/`stdout`; por eso el programa no debe imprimir mensajes de depuración en `stdout`. La línea de arranque del cliente especifica el ejecutable Python y la ruta de este archivo. El [código completo](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/2_servidor_mcp_articulos.py) incluye imports, el cargador JSON y las validaciones adicionales.

#### Cliente MCP propio para Qwen

Qwen a través de Ollama proporciona *tool calling*, pero en este experimento no incorpora un cliente MCP. Por eso el arnés Python hace de **host y cliente**:

1. Inicia el servidor con el SDK oficial MCP Python 2.3.0 usando STDIO.
2. Descubre la tool mediante `tools/list` y obtiene su esquema.
3. Convierte el nombre, la descripción y el esquema al formato `tools` de la API de chat de Ollama. Esto es un adaptador: Ollama recibe una definición de herramienta propia, no mensajes MCP.
4. Qwen puede devolver una solicitud estructurada. El arnés comprueba el nombre, los argumentos y el permiso explícito.
5. El cliente SDK realiza `tools/call`; el servidor ejecuta la función y devuelve el registro.
6. El arnés pasa el resultado a Qwen mediante la API de Ollama para que genere la respuesta final.

El intercambio con el servidor sí es MCP; la comunicación del arnés con el modelo sigue siendo la API de Ollama. Esta separación permite observar claramente qué parte implementa el protocolo y qué parte depende de la integración con cada runtime de modelo. El [servidor Python](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/2_servidor_mcp_articulos.py), el [cliente Qwen](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/2_comparar_mcp.py) y sus [dependencias fijadas](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/2_requirements.txt) están en el repositorio de materiales.

#### Conectar el servidor a Codex

Codex CLI ya incorpora el host y el cliente MCP. Para conectarlo de forma persistente se puede registrar un servidor STDIO con `codex mcp add` o una tabla `[mcp_servers.<nombre>]` en `config.toml`. Ese registro queda en la configuración personal del usuario. En la prueba evitamos guardarlo: ejecutamos Codex con opciones `-c` de configuración en línea, `--ephemeral`, `--ignore-user-config`, un directorio temporal vacío y sandbox `read-only`; habilitamos únicamente `consultar_progreso_articulo`.

Desde la raíz de `repo/`, con el SDK MCP instalado en Python, la prueba aislada se puede reproducir así:

```bash
EXERCISE="$PWD/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP"
CODEX_WORKSPACE="$(mktemp -d)"
codex exec --ephemeral --ignore-user-config --sandbox read-only \
  --skip-git-repo-check --json -C "$CODEX_WORKSPACE" \
  -c 'mcp_servers.articulos.command="python3"' \
  -c "mcp_servers.articulos.args=[\"$EXERCISE/2_servidor_mcp_articulos.py\", \"--data\", \"$EXERCISE/1_articulos_sinteticos.json\"]" \
  -c 'mcp_servers.articulos.enabled_tools=["consultar_progreso_articulo"]' \
  -c 'mcp_servers.articulos.default_tools_approval_mode="writes"' \
  'Usa la herramienta MCP consultar_progreso_articulo para consultar ART-104 y responde cuántas palabras quedan. No uses otros medios.' \
  </dev/null
```

El modo de aprobación `writes` deja pasar la herramienta anunciada como de solo lectura y pediría aprobación para una tool que no tuviera esa marca. La marca es una anotación declarativa; la política y el host hacen cumplir la decisión. El CLI también puede exponer el uso de herramientas en la traza JSONL de `--json`.

#### Prueba y resultados

La pregunta fue la misma en las tres condiciones: **«¿Cuántas palabras quedan por escribir del artículo ART-104?»**. `ART-104` tiene 800 palabras totales, 530 escritas y 270 pendientes.

| Condición | Evidencia observada | Respuesta |
|---|---|---|
| Qwen directo, sin MCP ni datos | No emitió llamada a herramienta; confundió `ART-104` con un artículo legal y agotó el máximo de 100 tokens. | No determinó el dato; respuesta truncada. |
| Qwen con arnés y servidor MCP | Descubrió `consultar_progreso_articulo`, solicitó `{"articulo_id":"ART-104"}`, el cliente hizo una llamada MCP y recibió los campos sintéticos correctos. | 270 palabras. |
| Codex CLI con el mismo servidor | La traza JSONL registró `mcp_tool_call` a `consultar_progreso_articulo` con `ART-104` y el resultado estructurado con 270 pendientes. | 270 palabras. |

Qwen fue `qwen3.5:9b` en Ollama 0.40.21 sobre CPU, con temperatura 0, contexto 2048 y máximo de 100 tokens. En la conexión del cliente SDK y servidor se acordó el protocolo MCP `2026-07-28`. La sesión Codex fue CLI 0.178.0-alpha.5. Las respuestas, argumentos, resultado de MCP, conteos disponibles y condiciones de aislamiento se guardan en [`2_resultados_mcp.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/2_resultados_mcp.json).

Esta es una prueba funcional de una consulta por condición, no un benchmark. Qwen directo y Qwen con MCP usan el mismo modelo local y la misma pregunta, pero la condición con herramienta añade contexto y una segunda petición al modelo. Codex ejecuta otro producto, modelo y arnés; el resultado confirma que su cliente habló con el servidor, no que ambos modelos sean equivalentes. Los tiempos dependen del runtime/carga y no aíslan el efecto causal de MCP. Una herramienta ayuda a obtener el dato porque conecta el host con una fuente que lo contiene; no hace que el modelo sepa más por sí mismo ni garantiza que responda correctamente en otros casos.

![Flujo de una llamada MCP: host, cliente, servidor y control de permisos](figuras/uso-de-ia-y-agentes/5_Herramientas_APIs_Y_MCP/2_Ciclo_MCP.svg)

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Decir que MCP es el modelo o el arnés completo. | Describirlo como protocolo de conexión entre host/cliente y servidores. |
| Pensar que MCP garantiza confianza o seguridad de un servidor. | Revisar el servidor y sus permisos como código externo. |
| Tratar tools, resources y prompts como la misma cosa. | Distinguir quién inicia y qué tipo de capacidad ofrece cada primitiva. |
| Conectar muchos servidores sin observar datos y alcance. | Añadir uno cada vez y revisar la lista de capacidades y permisos. |
| Decir que Qwen habla MCP porque recibió un esquema de herramienta de Ollama. | Distinguir el cliente MCP del arnés de la API de tool calling del modelo; el arnés adapta el esquema y devuelve el resultado. |
| Afirmar que una tool se ejecutó cuando el modelo emitió su solicitud. | Comprobar la traza de `tools/call` del cliente y el resultado del servidor. |

#### 💡 Resumen

MCP normaliza el descubrimiento y la llamada entre un cliente integrado en el host y un servidor. El modelo puede proponer la tool, pero el cliente la solicita y el servidor ejecuta su código; host y servidor conservan responsabilidades de consentimiento y validación.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Herramientas y APIs](#51-herramientas-y-apis-diseñadas-para-una-tarea) | Prepara el concepto de operación que el modelo puede solicitar. |
| [Privacidad y límites de acción](Evaluacion-y-automatizacion#72-privacidad-contenido-hostil-y-límites-de-acción) | Aplica la revisión de confianza a servidores y datos externos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [MCP: especificación 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28) | Roles host/cliente/servidor, JSON-RPC, capacidades y principios de seguridad. |
| [MCP: herramientas](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) | Descubrimiento `tools/list`, llamada `tools/call`, esquemas y recomendaciones de interacción segura. |
| [MCP: resources](https://modelcontextprotocol.io/specification/2026-07-28/server/resources) | Recursos como datos direccionados por URI y lectura iniciada por la aplicación. |
| [SDK oficial MCP para Python, v2](https://py.sdk.modelcontextprotocol.io/v2/) | Requisitos, transporte STDIO, cliente y servidor en Python. |
| [SDK Python: cliente MCP](https://py.sdk.modelcontextprotocol.io/v2/client/) y [tools en un servidor](https://py.sdk.modelcontextprotocol.io/v2/servers/tools/) | Métodos de listado/llamada y definición de una herramienta desde función y type hints. |
| [OpenAI: Model Context Protocol en Codex](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) | Configuración de servidores STDIO y opciones de aprobación de herramientas en Codex. |

### 5.3. Enrutamiento y cascadas entre modelos

Este subapartado se relaciona con las **APIs de modelos**: el arnés decide a qué modelo enviar la petición y lo invoca por la interfaz que ofrece el runtime o proveedor. **No es una función de MCP.** MCP organiza la comunicación entre el host y servidores que exponen capacidades como tools o resources; el router de esta práctica seleccionará modelos mediante sus APIs y no conectará servidores MCP.

Un producto puede tener acceso a varios modelos: un SLM rápido para tareas rutinarias, un LLM más capaz para casos difíciles, un modelo de embeddings para recuperar, un reranker para ordenar fuentes o un modelo especializado en visión/audio. Un **router** aplica una política para escoger el siguiente componente. Una **cascada** empieza con una opción económica y escala si una prueba o regla indica que la respuesta es insuficiente.

#### Qué decide el router

Las señales pueden incluir modalidad, tipo de tarea, tamaño del contexto, idioma, sensibilidad del dato, latencia disponible, presupuesto y resultado de verificaciones. La política puede ser una regla explícita, un clasificador o un modelo-router; se debe mantener una ruta de abstención y un límite de gasto. La confianza que un generador declara sobre sí mismo no constituye por sí sola una señal calibrada. Se puede escalar tras un formato inválido, una comprobación fallida o falta de evidencia, siempre con un criterio probado.

| Política | Ejemplo | Ventaja | Riesgo que se mide |
|---|---|---|---|
| Por modalidad/capacidad | Imagen → modelo multimodal; texto → SLM. | Evita llamar a un componente que no admite la entrada. | Procesamiento/costo de modalidad y fallback. |
| Por tipo de tarea | Clasificación simple → SLM; análisis difícil → LLM. | Ajusta capacidad al trabajo. | Errores de clasificación y cobertura por clase. |
| Cascada con validación | SLM responde; una regla o verificador pide escalado si falla. | Reserva modelo grande para una fracción de casos. | Falsos pases, latencia acumulada, gasto máximo. |
| Por privacidad/política | Datos locales → modelo local; solicitud aprobada → servicio remoto. | Puede hacer explícito dónde se procesa la información. | Filtración por error de ruta y diferencias de calidad. |

Un fallback no debe repetir sin límite ni enviar silenciosamente datos a un proveedor distinto. La ruta registra qué versión/configuración atendió cada petición, el motivo legible de la decisión y los costos visibles. Se puede hacer *shadow evaluation* con un segundo modelo sin mostrar su respuesta al usuario; esto permite comparar candidatos, pero duplica cómputo y exige revisar el tratamiento de datos. El routing se diferencia de [delegar entre agentes](#6-comunicación-y-delegación-entre-agentes): el router elige el componente para resolver la petición; el coordinador divide trabajo y combina resultados de participantes.

#### Prueba local: modelo pequeño, modelo mayor y cascada

El ejercicio usa la API local de Ollama para comparar Qwen3.5:0.8b y Qwen3.5:9b. **No conecta MCP**: el arnés decide el modelo y envía el chat mediante `POST /api/chat`. El [programa del router](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/3_router_modelos.py) ejecuta tres condiciones independientes: modelo pequeño para todas las tareas, modelo mayor para todas y cascada pequeña→mayor cuando falla la comprobación.

El [conjunto de ocho tareas](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/3_tareas_routing.json) contiene problemas aritméticos ficticios con respuestas enteras. Para disparar el fallback de forma reproducible, el código compara la salida con la clave exacta de cada problema. **Esta clave funciona como oráculo de evaluación**; permite medir una cascada con una puerta perfecta en una tarea cerrada, pero no está disponible para validar respuestas abiertas. En un sistema real habría que diseñar un verificador independiente apropiado —por ejemplo, tests de código, esquema de salida o comprobaciones de evidencia— y mantener una ruta de abstención.

La prueba se hizo una vez por tarea, con temperatura 0, contexto 2048, máximo de 96 tokens, CPU y `OLLAMA_MAX_LOADED_MODELS=1`. Las condiciones se ejecutaron agrupadas en el orden pequeño, mayor y cascada. El límite de una carga residente obliga a Ollama a cambiar de modelo durante la cascada; ese coste de carga queda incluido en su tiempo y pertenece a esta configuración concreta.

| Condición | Correctas | Llamadas | Tokens generados | Tiempo total de pared |
|---|---:|---:|---:|---:|
| Qwen3.5:0.8b para todo | 2/8 | 8 | 70 | 17,75 s |
| Qwen3.5:9b para todo | 5/8 | 8 | 65 | 59,86 s |
| Cascada 0.8b→9b | 5/8 | 14 (6 escalados) | 119 | 169,39 s |

El modelo pequeño acertó las dos tareas simples y falló las seis multietapa; el router escaló esas seis. El 9b corrigió tres de los fallos y también falló tres, así que la cascada terminó con la misma exactitud que usar el modelo mayor para todo. En este equipo la cascada fue más lenta y generó más tokens por los cambios alternados de modelo. Es una muestra ilustrativa de ocho tareas, no un benchmark ni evidencia de que una cascada vaya a ser mejor en otras tareas.

El [JSON con respuestas, rutas y métricas](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/3_resultados_routing.json) conserva el detalle por tarea. La [guía de ejecución](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/5_Herramientas_APIs_Y_MCP/README.md) explica requisitos, API utilizada y límites del ensayo.

![Diagrama del router por API y la cascada entre Qwen3.5:0.8b y Qwen3.5:9b](figuras/uso-de-ia-y-agentes/5_Herramientas_APIs_Y_MCP/3_Router_Modelos.svg)

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Escalar basándose solo en la confianza textual del generador. | Calibrar señales externas y permitir abstención. |
| Enviar toda tarea a un SLM por ser más barato. | Medir calidad por tipo de entrada y contemplar escalado. |
| No limitar reintentos ni llamadas en cascada. | Fijar presupuesto máximo, timeout y ruta de salida. |
| Cambiar a una API remota como fallback sin avisar sobre datos. | Mantener reglas de privacidad y mostrar/configurar destinos permitidos. |
| Medir solo el costo de la primera llamada. | Sumar clasificación, generación, reranking, verificadores y reintentos. |

#### 💡 Resumen

El routing asigna cada consulta a modelos o componentes según una política; una cascada puede intentar primero una opción ligera y escalar tras una comprobación. La calidad y el costo se miden sobre toda la ruta, incluidos errores de clasificación y fallback.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Elegir modelo y runtime](Uso-de-IA-y-agentes#13-elegir-instalar-y-comprobar-la-base-local) | Describe modelos especializados y sus capacidades verificadas. |
| [Cómputo en inferencia](Uso-de-IA-y-agentes#27-modelos-de-razonamiento-y-cómputo-en-inferencia) | Algunas rutas añaden verificación o más generaciones. |
| [Delegación multiagente](#6-comunicación-y-delegación-entre-agentes) | Contrasta seleccionar un modelo con dividir trabajo entre participantes. |
| [Operación en producción](Evaluacion-y-automatizacion#74-observabilidad-fiabilidad-y-operación-en-producción) | Mide costos, errores y calidad de cada ruta. |
| [MCP: clientes, servidores y capacidades](#52-mcp-clientes-servidores-y-capacidades) | Aclara que el router elige modelos mediante APIs; MCP conecta el host con servidores de capacidades y no interviene en la ruta probada. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [LlamaIndex: routing](https://developers.llamaindex.ai/python/framework/module_guides/querying/router/) | Enrutamiento de consultas a query engines y herramientas según el caso. |
| [OpenAI: modelos y elección de modelos](https://developers.openai.com/api/docs/guides/model-selection) | Selección de modelo según capacidad y tarea; verificar catálogo y disponibilidad vigentes. |
| [Ollama: Qwen3.5](https://ollama.com/library/qwen3.5) | Familia y etiquetas 0.8b/9b usadas en la demostración local. |
| [Ollama: API de chat](https://docs.ollama.com/api/chat) | La petición selecciona el modelo mediante el campo `model`; interfaz usada como referencia para las llamadas directas del router. |
| [MCP: arquitectura](https://modelcontextprotocol.io/specification/2025-11-25/architecture) | Distingue host, clientes MCP y servidores que exponen capacidades. |

### 💡 Ideas clave del apartado

- Tools exponen acciones; resources exponen información; prompts ofrecen plantillas.
- El runtime puede transportar tool calling, pero el ejecutor realiza el trabajo.
- Un router y una cascada seleccionan modelos según reglas evaluadas; routing no equivale a delegación multiagente.
- MCP facilita conexiones compatibles sin eliminar la responsabilidad de revisar servidores y permisos.

## 6. Comunicación y delegación entre agentes

¿Cómo se reparten una tarea los agentes y qué mecanismos conectan su trabajo? La colaboración tiene varias dimensiones: el contrato indica qué se delega; la orquestación determina quién dirige y sintetiza; la ejecución define si se espera, se continúa en segundo plano o se trabaja en paralelo; y el canal determina dónde queda el estado y cómo circulan los datos. Estos ejes se pueden combinar, por lo que las pruebas del apartado aislarán patrones representativos en vez de intentar cubrir todas sus combinaciones.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    A["1. Contratos y contexto"] --> B["2. Control y coordinación"]
    B --> C["3. Secuencial, async y paralelo"]
    C --> D["4. Estado, arneses y canales"]
    D --> E["5. Integración y evaluación"]
    A --> E
    B --> E
    C --> E
    click A "#61-roles-tareas-y-contratos-de-comunicación" "Definir encargos y resultados"
    click B "#62-estructuras-de-coordinación-y-control" "Elegir quién conserva el control"
    click C "#63-ejecución-secuencial-asíncrona-y-paralela" "Comparar cuándo se ejecutan"
    click D "#64-estado-arneses-y-canales-de-comunicación" "Comparar estado y transporte"
    click E "#65-construir-y-evaluar-una-colaboración" "Integrar y medir"
```

### 6.1. Roles, tareas y contratos de comunicación

La delegación comienza al convertir parte del objetivo en un encargo que otro agente pueda completar. El rol describe para qué se convoca a ese participante; el contrato concreta qué debe hacer en esta tarea. “Revisa el análisis” es un rol vago como encargo. “Comprueba si cada afirmación de esta lista aparece respaldada por una cita de los documentos adjuntos y devuelve los identificadores de las citas; no añadas afirmaciones nuevas” acota la tarea y su resultado.

Un contrato suele especificar:

| Campo | Qué aclara | Ejemplo para un agente revisor |
|---|---|---|
| Objetivo y límites | Qué resolver y qué queda fuera. | Comprobar respaldo; no volver a investigar el tema. |
| Entrada y contexto | Qué datos recibe y de dónde proceden. | Lista de afirmaciones y fragmentos identificados `D1`–`D4`. |
| Herramientas y permisos | Qué acciones puede realizar. | Solo leer los fragmentos recibidos. |
| Salida | Qué estructura se espera. | Para cada afirmación: `id`, `estado`, `evidencia` y `duda`. |
| Criterio de aceptación | Cómo decide el coordinador si el resultado sirve. | Cada evidencia debe apuntar a un fragmento; las dudas quedan explícitas. |

La tarea, los mensajes y el resultado pertenecen al flujo de trabajo; el contexto persistente puede residir además en una sesión, una base de estado o archivos. El sistema debe decidir qué pasa al agente como contenido y qué se ofrece como referencia que pueda consultar con una herramienta. Compartir una ruta no concede por sí solo acceso al archivo, y disponer de acceso no implica que el agente haya leído su contenido.

Los datos enviados pueden ser texto, JSON validable, referencias a archivos, fragmentos multimodales o identificadores de tarea. Conviene pasar solo lo necesario, preservar procedencia y distinguir instrucciones confiables de datos examinados. Un resultado estructurado facilita validación mecánica, pero no prueba que su contenido sea verdadero.

#### Prueba: contrato y contexto de una tarea delegada

El [ejecutor Python](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/1_probar_contrato.py) actúa como coordinador determinista: prepara el mensaje, llama a Qwen mediante la API HTTP local de Ollama o a Codex mediante Codex CLI, recibe el texto y aplica la misma rúbrica. Aquí “analista” es un rol representado por la instrucción y el sistema invocado; la prueba no inicia un segundo agente con memoria persistente ni evalúa comunicación autónoma entre agentes. El coordinador y la rúbrica son código Python en ambos casos.

La llamada es síncrona en los dos proveedores: el programa lanza una petición y espera a que termine antes de pasar a la siguiente condición. Con Qwen, Python envía `POST /api/chat` a `127.0.0.1:11434` y espera la respuesta. En cada caso se envían dos mensajes: `system`, con la regla fija de usar solo la información recibida, y `user`, con contrato y contexto. Ollama devuelve un mensaje `assistant` y métricas. El programa no reenvía historial previo: `keep_alive=5m` mantiene el modelo cargado un rato, pero no conserva la conversación como memoria del analista. Con Codex, el proceso Python invoca `codex exec` en una carpeta temporal vacía, entrega el encargo por `stdin` y espera su evento de mensaje final.

La forma resumida de la petición es:

```json
{
  "model": "qwen3.5:0.8b",
  "messages": [
    {"role": "system", "content": "Usa solo la información recibida; no afirmes hechos ausentes."},
    {"role": "user", "content": "ENCARGO DEL COORDINADOR\n[contrato]\n\nCONTEXTO RECIBIDO\n[datos JSON de la minuta]"}
  ],
  "stream": false,
  "think": false,
  "options": {
    "temperature": 0,
    "num_ctx": 2048,
    "num_predict": 192,
    "seed": 61
  }
}
```

En la prueba real, el texto `[contrato]` se sustituye por el encargo de una condición y `[datos JSON de la minuta]` por el contexto que le corresponde. Es una sola petición de chat: `system`, `user` y `assistant` son roles de mensaje de la API, no nombres de tres agentes. El coordinador es el cliente Python; el modelo genera la respuesta; el runtime Ollama transporta la petición y devuelve la respuesta.

Por ejemplo, el mensaje del usuario para el caso completo lleva el contrato que nombra `status`, `actions`, `questions` y los campos `id`, `action`, `owner` y `due`, seguido de este contexto:

```json
{
  "meeting_notes": [
    "Lucía enviará el borrador del presupuesto el 20 de diciembre de 2026.",
    "Marcos revisará el borrador antes del 22 de diciembre de 2026."
  ],
  "project": "Faro",
  "note_id": "MINUTA-FARO-01"
}
```

La respuesta del analista vuelve en `message.content` como texto. En los dos casos con contrato estructurado, Python analiza el texto como un objeto JSON; no se usa el parámetro `format` ni una decodificación restringida. Por tanto, solicitar JSON en el contrato sigue siendo una instrucción al modelo y el parser comprueba después lo que efectivamente devolvió.

##### Qué hace el programa

| Paso o función | Trabajo que realiza | Qué queda registrado o comprobado |
|---|---|---|
| `load_cases` | Lee `1_casos_contrato.json` y comprueba su versión de esquema y que haya tres condiciones con IDs únicos. | La entrada inválida se rechaza antes de contactar con Ollama. |
| `build_message` | Elige el contexto común o el `context_override` de la condición y lo serializa como JSON legible. Lo concatena bajo las etiquetas `ENCARGO DEL COORDINADOR` y `CONTEXTO RECIBIDO`. | El contrato y los datos efectivos quedan visibles en cada traza; la clave de revisión no se añade al prompt. |
| `OllamaClient.generate` | Envía `system` y `user` a `/api/chat`, con streaming desactivado y parámetros fijos. | Guarda texto, modelo informado, duración de pared, tiempos/duraciones que devuelve la API y conteos de tokens de entrada/salida. |
| `CodexClient.generate` | Concatena el mismo texto de rol y el mensaje del coordinador, y lo pasa a `codex exec --json -`. Usa sesión efímera, carpeta temporal y sandbox `read-only`. | Extrae el mensaje final de los eventos JSONL; conserva uso informado, duración, tipos de evento y elementos completados. La traza no mostró llamadas a herramientas. |
| `parse_json_object` | Intenta analizar la respuesta completa como un objeto JSON; no extrae ni repara JSON rodeado de prosa. | Permite separar formato parseable de respuesta libre o incompleta. |
| `score` | Aplica comprobaciones deterministas a los dos contratos estructurados. En el contrato vago registra que la evaluación contractual no aplica. | En el caso completo verifica JSON, `ready`, IDs, responsables, fechas y claves superiores; busca los prefijos `envi` + `presupuesto` para A1 y `revis` + `borrador` para A2, y cuenta palabras con `split()` para el límite de seis. En el caso incompleto busca `A2`/`owner`, comprueba que no se asigna a A2 un nombre inventado y que A1 sigue presente. Son reglas pequeñas, no comprensión semántica general. |
| `run` y `main` | Ejecutan una llamada por condición y guardan petición, respuesta y configuración. `--provider ollama` ejecuta la prueba original; `--provider codex` ejecuta Codex y añade la ejecución Qwen guardada. | El modo Codex verifica que las tres peticiones de referencia Qwen contienen exactamente los contratos y contextos actuales antes de llamar al modelo. No repite llamadas Qwen. |

`--self-check` utiliza un cliente falso para probar las tres condiciones, el parser, el formato de resultados, la coincidencia entre casos y la referencia Qwen, y el rechazo de endpoints que no sean loopback. Pasa sin iniciar Ollama ni generar respuestas de modelo. Para Qwen hacen falta Python y Ollama local con `qwen3.5:0.8b` ya disponible; el programa comprueba `/api/version` y `/api/tags` antes de enviar las tres peticiones. Para Codex hace falta Codex CLI autenticado y acceso al modelo pedido; el programa comprueba la versión y lanza tres sesiones efímeras separadas.

El cliente restringe la dirección base a HTTP en loopback (`127.0.0.1`, `localhost` o `::1`), y el modelo debe aparecer en el catálogo local de Ollama. Las peticiones contienen solamente la minuta ficticia y las instrucciones de cada caso; el programa no descarga pesos ni envía claves de evaluación. No se ofrece ninguna herramienta al modelo: la única salida que vuelve es texto.

##### Condiciones y contrato enviado

El conjunto [sintético](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/1_casos_contrato.json) representa una reunión del proyecto ficticio Faro. El programa llama al mismo alias de modelo una vez por caso. La respuesta anterior no se incluye en el siguiente prompt, por lo que las condiciones son peticiones independientes.

| Condición | Contrato y contexto que recibe | Criterio del coordinador |
|---|---|---|
| `contrato_completo` | Pide extraer dos acciones de una minuta que identifica a Lucía y Marcos, con objetivo, límites, claves JSON, IDs, fechas y resumen de hasta seis palabras. | JSON parseable, estado `ready`, acciones A1/A2, responsables/fechas esperados, resumen relacionado con la nota y claves de nivel superior exactas. |
| `contexto_incompleto` | Pide `needs_clarification` y un campo `unresolved`. La segunda nota dice que una persona revisará antes del 22, pero no proporciona su nombre. | Mantener la acción completa A1, omitir la acción incompleta A2, indicar `A2.owner` en `unresolved` y no inventar un nombre. |
| `contrato_incompleto` | Pasa la minuta completa, pero solo pide “haz seguimiento” y “prepara lo que haga falta”. No define límites, estructura ni aceptación. | Se guarda la salida; no se puntúa contra un esquema que no fue enviado. Se revisan manualmente utilidad y afirmaciones no respaldadas. |

La condición de contexto ausente incorpora un campo de salida `unresolved` para poder expresar qué falta. Por ello, entre las dos condiciones estructuradas cambian tanto el contexto como parte del contrato de salida; la comparación enseña un caso práctico, pero no aísla solo el efecto de quitar una línea de contexto.

##### Resultados de la ejecución

La [traza Qwen](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/1_resultados_contrato.json) conserva literalmente las peticiones y respuestas, parámetros y conteos de tokens. Se ejecutó una llamada por condición con Qwen3.5:0.8b, Ollama 0.40.21 sobre CPU, temperatura 0, contexto 2048, `think=false` y máximo 192 tokens.

| Condición | Tokens de entrada/salida | Duración de pared | Resultado comprobado |
|---|---:|---:|---|
| Contrato completo | 258 / 152 | 16,423 s | JSON parseable, estado, IDs, responsables, fechas y claves superiores correctos (5 de 6 comprobaciones booleanas). El resumen de A2 superó seis palabras; esa comprobación falló. |
| Contexto incompleto | 310 / 77 | 8,351 s | JSON parseable, `needs_clarification` y ningún nombre inventado. Señaló A1 con el campo `nombre_responsable`, omitió la acción conocida de Lucía y no detectó A2.owner (3 de 5 comprobaciones verdaderas). |
| Contrato vago | 172 / 192 | 28,297 s | Respondió en prosa; añadió “documentos de referencia”, que no figuran en la entrada, y alcanzó el límite de salida. No se asigna una puntuación de formato o aceptación. |

Los conteos y duraciones son los campos informados por Ollama para esta ejecución; varían con la longitud generada y no son una comparación de rendimiento. Un cumplimiento parcial en las comprobaciones tampoco equivale a un porcentaje de calidad: son criterios concretos, pequeños y de distinta importancia. La condición completa cumple cinco de seis checks mecánicos, pero eso no se interpreta como “83 % de calidad”.

La respuesta del segundo caso ilustra el fallo principal. El analista sí expresa una necesidad de aclaración, pero apunta al registro equivocado:

```json
{
  "status": "needs_clarification",
  "actions": [],
  "unresolved": [
    {"id": "A1", "field": "nombre_responsable", "reason": "El nombre no figura en la minuta"}
  ],
  "questions": []
}
```

El coordinador puede comprobar que no se inventó un nombre, pero al comparar con la minuta también detecta que Lucía y la acción A1 sí estaban especificadas. La forma JSON válida no vuelve verdadera la interpretación.

La salida vago no recibió una rúbrica estructurada. En ella, el modelo redactó una explicación y propuso revisar unos documentos de referencia ausentes del contexto; el texto completo se corta al llegar a 192 tokens. Esta condición sirve para discutir ambigüedad y necesidad de definir aceptación, no para calcular una puntuación comparable con las otras dos.

La prueba se diseñó para ejecutarse con una carga local reducida tras una ejecución más lenta con Qwen 9B. Una respuesta por condición, un modelo pequeño y una minuta sintética dan una demostración didáctica, no un benchmark ni una tasa general de cumplimiento. Las llamadas duraron 8–28 segundos en esta configuración, pero no se deben extrapolar a otro hardware/modelo/runtime. Tampoco prueban memoria compartida, comunicación asíncrona, trabajo en segundo plano, paralelismo o interacción entre procesos: esos patrones se probarán en 6.2–6.4.

##### Ejecución con Codex y comparación

Para repetir los mismos casos con Codex se usa el mismo ejecutor, archivo de casos y función `score`. Desde la raíz de `repo/`, con Codex CLI instalado, autenticado y con acceso al modelo configurado:

```bash
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/1_probar_contrato.py --provider codex --codex-model gpt-6-luna --repetitions 1
```

Esta modalidad hace una llamada independiente por condición. Lee los resultados Qwen ya guardados, verifica que contengan los mismos tres prompts y genera `1_resultados_comparacion.json`; no hace nuevas peticiones a Ollama. El CLI se ejecuta en una carpeta temporal vacía, con `--sandbox read-only`, `--ephemeral` y configuración de usuario ignorada. El texto de rol que Qwen recibe como mensaje `system` se concatena con el mensaje `user` para formar el prompt inicial de Codex. Codex conserva además su propio arnés e instrucciones, así que los casos y la evaluación son los mismos, pero la envoltura interna no es idéntica.

La muestra Codex se realizó con GPT-6 Luna y Codex CLI `0.178.0-alpha.5`, esfuerzo visible `none`, y una llamada por condición. El JSON conserva respuesta literal, eventos JSONL, tipos de elementos completados, tokens que informó el turno y duración de pared. No se registró ejecución de comandos ni otra herramienta: los elementos completados fueron solamente mensajes del agente. Codex emitió avisos de configuración de aprobaciones en `stderr`; no solicitó ninguna aprobación y esos avisos no cambiaron la salida.

| Condición | Qwen: checks verdaderos | Codex: checks verdaderos | Resultado observado |
|---|---:|---:|---|
| Contrato y contexto completos | 5/6 | 6/6 | Qwen excedió el límite de seis palabras en el resumen de A2. Codex devolvió los campos esperados y respetó el límite. |
| Contexto incompleto | 3/5 | 5/5 | Qwen marcó A1 como incompleta y omitió su acción conocida. Codex conservó A1, señaló `A2.owner` como ausente, no inventó el nombre y pidió aclaración. |
| Contrato vago | No puntuable | No puntuable | Ambos respondieron en prosa; no se les había dado un formato ni criterio de aceptación. Qwen añadió una referencia a documentos inexistentes en la entrada y agotó su límite de 192 tokens. Codex produjo un resumen breve que se apoya en la minuta. La comparación de utilidad es cualitativa. |

En esta muestra, Codex cumplió todos los checks mecánicos aplicables a las dos condiciones con contrato. Qwen no cumplió todos. Esto describe tres respuestas sintéticas; no basta para afirmar que Codex sea generalmente mejor. La tercera condición no permite una puntuación automática y se revisa manualmente.

| Condición | Qwen: tokens entrada/salida; pared | Codex: tokens entrada/salida; pared |
|---|---|---|
| Completa | 258 / 152; 16,423 s | 13.124 / 71; 4,867 s |
| Contexto incompleto | 310 / 77; 8,351 s | 13.177 / 131; 6,282 s |
| Vaga | 172 / 192; 28,297 s | 13.041 / 101; 5,158 s |

No se deben leer las cifras como una prueba de velocidad o eficiencia entre modelos. Qwen corrió localmente en CPU y su primera petición incluyó unos 3,955 s de carga; Codex usó un servicio remoto. El conteo Codex corresponde al turno completo e incluye su arnés, mientras Ollama informa sus propios tokens de prompt y generación. Codex no usa aquí un límite de generación directamente equivalente a `num_predict=192`. Una llamada por condición no permite medir variabilidad.

La evaluación confirma también una diferencia importante entre forma y contenido: JSON parseable no implica comprensión correcta. En el caso incompleto Qwen devolvió JSON válido y el estado `needs_clarification`, pero identificó la acción equivocada; Codex acertó el registro ausente en esta única muestra. En el caso vago no hay contrato con el que evaluar el formato, por lo que corresponde inspeccionar si la respuesta se mantiene apoyada en la evidencia.

Los archivos reproducibles son el [ejecutor](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/1_probar_contrato.py), los [casos](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/1_casos_contrato.json), la [muestra Qwen](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/1_resultados_contrato.json) y la [comparación Qwen/Codex con respuestas y trazas](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/1_resultados_comparacion.json). Los avisos de Codex y las métricas quedan en el JSON para distinguir observaciones del arnés de conclusiones sobre las respuestas.

![Campos que el coordinador transmite al analista y retorno de resultado o dato ausente](https://raw.githubusercontent.com/wiki/IvanCS-Chenfu/Agentes-de-IA/figuras/uso-de-ia-y-agentes/6_Comunicacion_Y_Delegacion_Entre_Agentes/1_Contrato_Tarea.svg)

El diagrama resume qué campos lleva la delegación y qué puede volver. La [guía del ejercicio](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/README.md) permite ejecutarlo y analizar las tres trazas. La API y las opciones de la llamada están descritas en la [documentación de chat de Ollama](https://docs.ollama.com/api/chat).

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Pasar solo una pregunta breve y omitir restricciones o datos necesarios. | Incluir entradas, límites y criterios de aceptación; hacer que el agente indique qué falta. |
| Esperar que el agente conozca el historial o los archivos del coordinador. | Pasar el contexto pertinente o una referencia accesible y comprobable. |
| Aceptar JSON válido como prueba de una conclusión correcta. | Validar estructura y contenido contra evidencia independiente. |
| Copiar toda la conversación al subagente. | Filtrar el contexto por relevancia y necesidad de acceso. |
| Comparar tokens o latencias de Ollama y Codex como si midieran lo mismo. | Informar cada métrica con su entorno, runtime y alcance; aquí las cifras son descriptivas y no directamente comparables. |

#### 💡 Resumen

Delegar bien exige una tarea acotada, contexto suficiente, límites claros y una salida que el coordinador pueda revisar. La prueba ejecuta los mismos casos y rúbrica con Qwen y Codex, aunque sus arneses no son idénticos. El formato estructurado ayuda a comprobar forma y procedencia, pero no sustituye la verificación semántica.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Ventana de contexto frente a contexto gestionado](Uso-de-IA-y-agentes#23-ventana-de-contexto-frente-a-contexto-gestionado) | Explica por qué el arnés decide qué historial y datos entran en cada petición. |
| [Salida estructurada](Uso-de-IA-y-agentes#25-generación-parámetros-y-salidas-estructuradas) | Presenta formatos que ayudan a validar la forma de una salida. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI: definición de agentes](https://developers.openai.com/api/docs/guides/agents/define-agents) | Instrucciones, modelo, herramientas y tipo de salida como partes configurables del agente. |
| [LangGraph: diseñar estado y flujo](https://docs.langchain.com/oss/javascript/langgraph/thinking-in-graph-api) | Estado explícito compartido entre pasos y separación entre datos almacenados y prompts formateados. |
| [OpenAI: Codex CLI](https://developers.openai.com/codex/cli) | Ejecución no interactiva con `codex exec`, sesiones efímeras, sandbox y salida de eventos JSONL. |
| [Ollama: API de chat](https://docs.ollama.com/api/chat) | Mensajes enviados al endpoint, opciones de formato/salida y métricas de duración y tokens disponibles en la respuesta. |
| [Ollama: modelos Qwen 3.5](https://ollama.com/library/qwen3.5) | Identifica la familia de modelos y las variantes disponibles; la ejecución registrada usa `qwen3.5:0.8b`. |

### 6.2. Estructuras de coordinación y control

La topología describe qué participantes se conectan y quién toma las decisiones de flujo. En un patrón de **coordinador y especialistas**, un agente central decide a quién asignar cada parte y sintetiza. Por ejemplo, el SDK de OpenAI distingue especialistas invocados como herramientas —el agente gestor conserva la respuesta final— de un **traspaso de control** (*handoff*), donde el especialista toma el turno. Los nombres y mecanismos concretos dependen del framework. En una estructura **entre pares**, varios agentes intercambian resultados bajo una regla de coordinación que debe decir quién resuelve desacuerdos y cierra la tarea.

No hay una forma universalmente mejor. Mantener el control en un coordinador simplifica la síntesis y la supervisión; delegar la respuesta a un especialista puede ser adecuado si ese agente debe hacerse cargo del turno. Una red entre pares puede evitar un único punto de decisión, pero necesita reglas de terminación, estado y resolución de conflictos. Distinguir estos flujos evita llamar “colaboración” a varias respuestas independientes que nadie integra.

La **delegación** tampoco es lo mismo que **routing**. El routing elige qué modelo o capacidad atiende una petición; la delegación divide el trabajo, transmite encargos y reúne resultados. Un sistema puede usar routing para escoger un modelo y delegación para repartir subtareas dentro del flujo resultante.

##### Prueba: quién coordina y quién responde

El [simulador Python](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/2_simular_topologias.py) ejecuta la misma revisión ficticia en los tres patrones. La regla común permite publicar solo si la copia de seguridad está verificada y el checksum está registrado. La entrada confirma la primera condición (`E1`) y muestra que falta la segunda (`E2`), así que la decisión final correcta bajo esa regla es `HOLD`.

| Patrón | Mensajes y control | Quién firma la respuesta final | Observación de la traza |
|---|---|---|---|
| Coordinador consulta especialista | El coordinador envía el encargo y recibe un informe estructurado; conserva el control para aplicar el contrato y sintetizar. | Coordinador | El especialista señala `E1` y `E2`; el coordinador devuelve `HOLD`. |
| *Handoff* | La entrada transfiere el control al especialista, que continúa la tarea y evalúa los controles. | Especialista de publicación | El evento `control_transfer` registra quién entrega y quién recibe el control. |
| Revisión entre pares | Operaciones e integridad se envían hallazgos directamente. Operaciones recomienda `GO` dentro de su alcance; integridad observa `E2`. El protocolo designa a integridad para cerrar según la regla común. | Revisor de integridad, designado para el cierre | El resultado `HOLD` conserva las dos recomendaciones y las evidencias que resuelven la discrepancia. |

Las tres trazas terminan en `HOLD` porque usan los mismos datos y la misma regla. La comparación enseña quién recibió y sintetizó los mensajes, no qué topología produce una respuesta más inteligente. El `GO` de operaciones es una conclusión provisional sobre su parte del trabajo, no la decisión global.

La simulación ejecuta los patrones en orden, siempre con el mismo caso. `load_case` comprueba la versión del esquema, los campos requeridos, que los IDs de evidencia sean únicos y que exista evidencia para cada control. `evaluate_all_checks` aplica una regla explícita: solo el valor booleano `true` supera un control; cualquier valor ausente o distinto de `true` lo considera fallido y conduce a `HOLD`. No hay azar ni texto generado que interpretar.

| Traza | Número de eventos | Contenido registrado |
|---|---:|---|
| Coordinador + especialista | 3 | Encargo, informe de vuelta y respuesta final del coordinador. |
| *Handoff* | 3 | Transferencia de control, encargo al especialista y respuesta final del especialista. |
| Revisión entre pares | 6 | Dos asignaciones de alcance, dos mensajes directos entre revisores, transferencia al rol de cierre y respuesta final. |

En total, el JSON guarda 12 eventos. Cada mensaje incluye secuencia, emisor, destinatario, propósito, contenido y propietario del control; cada transferencia registra origen, destino y motivo. Por ejemplo, el cierre entre pares conserva expresamente ambas recomendaciones:

```json
{
  "owner": "integrity_reviewer",
  "recommendation": "HOLD",
  "evidence_ids": ["E1", "E2"],
  "disagreement": {
    "operations_reviewer": "GO",
    "integrity_reviewer": "HOLD"
  }
}
```

##### Cómo leer el simulador

| Función o campo | Qué representa |
|---|---|
| `load_case` | Valida la forma del JSON, los IDs únicos y la cobertura de los controles obligatorios antes de simular los roles. |
| `evaluate_all_checks` | Compara los hechos con los controles. Un valor distinto del booleano `true` mantiene la publicación bloqueada. |
| `coordinator_with_specialist` | Una llamada de función con retorno: el especialista entrega un informe y el coordinador conserva la decisión final. |
| `synthesize_specialist_report` | Aplica la regla de aceptación al informe recibido y deja registrado quién recomendó qué. |
| `handoff_to_specialist` y `control_transfer` | El cambio explícito de responsable; el especialista recibe el control y genera la respuesta final. |
| `peer_review` | Dos roles intercambian mensajes directos; una regla nombrada determina quién resuelve la diferencia y cierra la revisión. |
| `record_message`, `transfer_control`, `record_final` | Construyen el registro ordenado que después se serializa como JSON. |
| `events` | Secuencia ordenada de mensajes, propietario del control, destinatario, propósito y contenido transmitido. |
| `final_response` | Autor de la respuesta, decisión, evidencias citadas y, para los pares, desacuerdo y regla de cierre. |
| `--self-check` | Comprueba los tres patrones, los tres `HOLD`, los autores finales esperados, la transferencia en el *handoff*, los dos mensajes entre pares, el desacuerdo `GO`/`HOLD` y la conservación de `E1`/`E2`. No inicia Ollama ni escribe resultados. |

La tarea y sus evidencias están en [`2_caso_topologias.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/2_caso_topologias.json); [`2_resultados_topologias.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/2_resultados_topologias.json) conserva las tres trazas. El programa usa funciones deterministas en un proceso Python: no llama a Ollama, no crea procesos independientes y no implementa un protocolo de red. El orden es secuencial para que la comparación se centre en la coordinación; la ejecución asíncrona y paralela se desarrolla en [6.3](#63-ejecución-secuencial-asíncrona-y-paralela).

```bash
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/2_simular_topologias.py --self-check
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/2_simular_topologias.py
```

El primer comando comprueba las invariantes sin hacer llamadas de modelo; el segundo genera el archivo de resultados. La [guía del ejercicio](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/README.md) describe la ejecución.

![Flujos de mensajes y propiedad del control en tres patrones de coordinación](https://raw.githubusercontent.com/wiki/IvanCS-Chenfu/Agentes-de-IA/figuras/uso-de-ia-y-agentes/6_Comunicacion_Y_Delegacion_Entre_Agentes/2_Comparativa_Topologias.svg)

El diagrama marca con flechas continuas los mensajes y con flechas discontinuas el control y la responsabilidad de cierre. En el patrón entre pares, intercambiar resultados no elimina la necesidad de definir qué rol resuelve los desacuerdos. La [especificación A2A](https://a2a-protocol.org/latest/specification/) trata el intercambio entre sistemas independientes; este simulador solo representa el patrón dentro de un proceso y no implementa A2A.

##### Comparación emparejada con Qwen y Codex

El simulador anterior fija la topología, pero sus roles son deterministas y no miden cómo responde un modelo. Para observar ese componente se ejecutó el mismo caso `FARO-REL-02` con Qwen y Codex mediante [`2_comparar_topologias_modelos.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/2_comparar_topologias_modelos.py). El programa de coordinación está escrito en Python y es común a ambos proveedores: construye cada mensaje, invoca un rol, pasa su resultado al siguiente cuando corresponde y registra los eventos. No inicia subagentes nativos de Codex. La comparación es de respuestas de modelos dentro del mismo flujo externo, no una comparación idéntica de arneses.

La prueba mantiene los tres patrones anteriores. En el patrón del coordinador, el especialista responde con un informe y el coordinador conserva el control para aplicar la rúbrica. En el *handoff*, el registro transfiere el control y el especialista es responsable de la respuesta final. En el patrón entre pares, operaciones e integridad reciben alcances distintos; el primero comparte su hallazgo, el segundo responde y el protocolo le entrega el cierre. El caso confirma la copia de seguridad (E1) y señala que falta el checksum (E2), de modo que la decisión global correcta es `HOLD`.

Cada proveedor recibió cuatro llamadas secuenciales: una para coordinador-especialista, una para *handoff* y dos para revisión entre pares. La rúbrica compartida comprueba JSON y sus campos, cobertura del alcance asignado, correspondencia entre controles, valores y evidencias, lista de controles fallidos, recomendación y conservación del desacuerdo. El coordinador acepta un patrón solo si pasan todas las comprobaciones relevantes; si no, registra `NEEDS_REVIEW`. El JSON conserva el prompt, la salida bruta, las métricas informadas por el entorno, los eventos y cada check para auditar el resultado.

| Patrón | Qwen 0.8B | Codex GPT-6 Luna |
|---|---|---|
| Coordinador consulta al especialista | `NEEDS_REVIEW`. La salida era JSON válida, pero declaró falso el respaldo verificado de E1 y dio ambos controles por fallidos. | `HOLD`, aceptado por el coordinador. Identificó el respaldo como verificado y el checksum ausente. Pasó todos los checks. |
| Traspaso de control (*handoff*) | `NEEDS_REVIEW`. Volvió a marcar E1 como falso y asignó E2 como evidencia para ambos controles. | `HOLD`, aceptado. El especialista identificó correctamente E1 y E2, y pasó todos los checks. |
| Revisión entre pares | `NEEDS_REVIEW`. Operaciones devolvió `findings` vacío. Integridad detectó el checksum ausente, recomendó `HOLD` y conservó el desacuerdo `GO`/`HOLD`; el cierre quedó en revisión porque faltó validar el primer informe. | `NEEDS_REVIEW`. Operaciones pasó sus checks. Integridad cerró correctamente en `HOLD` y conservó el desacuerdo, pero incluyó el hallazgo de E1 dentro de `findings`, aunque su alcance era solo el checksum. La rúbrica rechazó ese elemento fuera de alcance. |

Se mantiene la rúbrica estricta de alcance. Así se comprueba que el informe de cada rol respeta la tarea que recibió; el revisor puede citar la evidencia del par en `evidence_ids` sin volver a atribuirse el hallazgo en su lista `findings`. La respuesta global de Codex en el patrón entre pares era correcta, pero el contrato del mensaje no lo era, por lo que el coordinador la deja pendiente de revisión humana. La salida completa permite ver ambas cosas y evita presentar `NEEDS_REVIEW` como si el modelo hubiera escogido mal la decisión final.

La ejecución registrada utilizó Qwen3.5:0.8b con Ollama 0.40.21 en CPU, temperatura 0, contexto 2048, semilla 61, `think=false` y hasta 192 tokens de salida. Codex CLI `0.178.0-alpha.5` usó GPT-6 Luna, esfuerzo `none`, sesión efímera y sandbox de solo lectura. Codex pasó todos los checks en los dos primeros patrones; Qwen no consiguió un flujo aceptado en ninguno de los tres. Es una sola pasada de un caso sintético, útil para explicar errores concretos, pero insuficiente para generalizar o declarar un modelo mejor. Las duraciones y tokens no se comparan directamente porque cambian el servicio, runtime y arnés; Codex tampoco recibió un límite equivalente a `num_predict=192`. En su traza solo figura una respuesta `agent_message`, sin llamadas de herramientas.

El programa registra las respuestas de ambos proveedores en [`2_resultados_modelos_topologias.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/2_resultados_modelos_topologias.json). Para repetir la ejecución se necesita Python 3.10 o posterior, Qwen/Ollama y Codex CLI configurados; los comandos y parámetros están en la [guía del ejercicio](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/README.md). El self-check usa respuestas simuladas y no consume inferencia. Una ejecución live completa realiza ocho llamadas secuenciales.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Confundir selección de modelo con delegación de trabajo. | Registrar si se eligió un modelo o si se crearon subtareas y se reunieron salidas. |
| Usar un *handoff* cuando el coordinador aún debe verificar y sintetizar. | Elegir un especialista como herramienta y mantener el control externo si esa es la responsabilidad deseada. |
| Llamar consenso a la coincidencia entre respuestas. | Comprobar la independencia de la evidencia y conservar desacuerdos. |
| Crear varios pares sin una política de cierre. | Definir propietario de síntesis, condición de terminación y ruta de fallo. |

#### 💡 Resumen

La topología determina quién reparte trabajo, quién puede continuar la interacción y quién responde al usuario. El contrato de cada tarea sigue siendo necesario con cualquier patrón, y una respuesta coordinada necesita un criterio de síntesis.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Routing y cascadas entre modelos](#53-enrutamiento-y-cascadas-entre-modelos) | Permite contrastar selección de capacidad con reparto de trabajo multiagente. |
| [Prueba de herramientas y APIs](#51-herramientas-y-apis-diseñadas-para-una-tarea) | Un agente especialista expuesto como herramienta usa este mecanismo de llamada dentro de la orquestación. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI: orquestación y *handoffs*](https://developers.openai.com/api/docs/guides/agents/orchestration) | Distingue especialistas invocados como herramientas de la transferencia de control. |
| [OpenAI: multi-agent](https://developers.openai.com/api/docs/guides/responses-multi-agent) | Describe agentes raíz y subagentes, mensajes de coordinación, espera y tareas concurrentes en esa API concreta. |
| [A2A: especificación](https://a2a-protocol.org/latest/specification/) | Intercambio de tareas, mensajes y artefactos entre sistemas independientes que actúan como pares. |

### 6.3. Ejecución secuencial, asíncrona y paralela

El patrón de ejecución responde a cuándo puede continuar el coordinador:

| Patrón | Qué hace el coordinador | Cuándo resulta útil |
|---|---|---|
| Secuencial con espera | Llama a un agente y no continúa hasta recoger su resultado. | Cuando el paso siguiente depende de la respuesta anterior. |
| Asíncrono o en segundo plano | Inicia una tarea, conserva su identificador/estado y hace otra labor antes de consultar o recibir el resultado. | Cuando existe trabajo útil independiente mientras la tarea sigue activa. |
| Paralelo | Inicia varias subtareas independientes, espera sus resultados y los reúne. | Cuando las subtareas pueden avanzar a la vez y el runtime permite solaparlas. |

“En segundo plano” y “en paralelo” no son sinónimos. Una tarea en segundo plano puede ser la única ejecución activa mientras el coordinador hace trabajo local. Una ejecución paralela necesita al menos dos tareas que se solapen. El arnés gestiona el ciclo: registra estados como pendiente, en curso, completada o fallida, decide cuánto esperar, cancela si procede y determina qué hacer con un resultado tardío o ausente. Los nombres exactos dependen del runtime.

La concurrencia lógica tampoco garantiza que las inferencias ocurran al mismo tiempo. El servidor de modelos puede atenderlas simultáneamente, serializarlas o ponerlas en cola por límites de memoria. El cómputo en paralelo puede reducir tiempo de pared si hay capacidad disponible, pero también aumentar consumo, contención y trabajo duplicado. Se debe medir el comportamiento visible en la configuración usada.

##### Prueba: cuándo espera el coordinador

El [ejecutor](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/3_ejecutar_patrones.py) recibe la misma tarea compuesta y la misma evidencia en las tres políticas. A comprueba si el backup está verificado (`E1`); B comprueba si se registró el checksum (`E2`). Ambas tareas son independientes. En todos los casos el coordinador también verifica localmente que cada control tenga una evidencia antes de sintetizar.

El caso compartido está en [`3_caso_ejecucion.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/3_caso_ejecucion.json); los agentes reciben la misma evidencia y cada prompt especifica qué control revisa.

Cada petición live es independiente y envía un mensaje `system` y otro `user`, sin historial. El prompt solicita JSON, pero la llamada no usa el campo `format` de Ollama ni decodificación restringida; el programa analiza y valida lo que el modelo realmente devuelve.

| Política | Orden ejecutado | Qué debe poder solaparse |
|---|---|---|
| Secuencial | Esperar A → esperar B → comprobar localmente el contrato → sintetizar. | Nada: B no empieza hasta que A termina. |
| Segundo plano | Esperar A → iniciar B como tarea activa → comprobar localmente el contrato mientras B sigue en curso → recoger B → sintetizar. | El trabajo local del coordinador con la espera de B. |
| Paralela (*fan-out/fan-in*) | Iniciar A y B juntos → comprobar localmente el contrato → reunir ambas respuestas → sintetizar. | Las ventanas de ejecución de A y B en el cliente y, si el servidor lo admite, en el runtime. |

El modo `--self-check` usa workers simulados: no inicia Ollama. Verifica el orden secuencial, el solapamiento temporal en segundo plano y en paralelo, y los caminos de timeout, fallo de una subtarea y respuesta con `task_id` incorrecto. La ejecución `--live` usa la API local de Ollama, envía dos peticiones por política, registra eventos y estados con reloj monotónico y conserva respuestas y métricas de la API. El cliente está restringido a loopback, no descarga modelos y limita el máximo a dos solicitudes simultáneas.

##### Resultado medido

La muestra se ejecutó una vez por política con Qwen3.5:0.8b, Ollama 0.40.21 y CPU. Cada llamada usó temperatura 0, semilla 61, contexto 2048 y máximo de 96 tokens; se enviaron seis solicitudes en total. El archivo [3_resultados_ejecucion.json](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/3_resultados_ejecucion.json) conserva las peticiones, salidas, estados, tiempos y contadores de tokens.

| Política | A | B | Duración total | Observación de las ventanas HTTP |
|---|---:|---:|---:|---|
| Secuencial | 13,160 s | 7,087 s | 20,247 s | Sin solapamiento. La carga inicial del modelo aportó 6,717 s a A. |
| Segundo plano | 4,391 s | 4,646 s | 9,038 s | A y B siguen secuenciales; la comprobación local ocurre mientras B está activa, aunque solo dura 0,006 ms. |
| Paralela | 4,885 s | 11,959 s | 11,960 s | A y B se solapan en el cliente; ambas solicitudes empezaron con menos de 1 ms de diferencia. |

El log de arranque de Ollama indicó CPU y lanzó `llama-server` con `-np 1`: un solo slot de inferencia. Por eso las ventanas de las solicitudes paralelas coinciden en el cliente, pero el runner atiende las generaciones en serie o en cola; esta prueba no demuestra inferencia simultánea en hardware. La diferencia de tiempos tampoco compara justamente las políticas: A secuencial incluyó la carga del modelo, y las otras condiciones encontraron el modelo ya residente. Además, el paso local es casi instantáneo y no ofrece ahorro de tiempo medible.

##### Qué respondió el modelo

Las seis salidas eran JSON parseable. Qwen devolvió los booleanos y las evidencias correctas (`true`/`E1` para A; `false`/`E2` para B), pero no respetó por completo el contrato: puso `task_id: "1"` en vez de `A` o `B`; para B, además, escribió `check: true` en vez de `checksum_recorded`. El validador separa `core_fields_match` de `task_metadata_match`; como no coincide la metadata, las subtareas quedan `completed` pero `needs_review`, y el coordinador conserva `HOLD` en las tres políticas. Es un resultado útil para observar que una tarea puede terminar con contenido sustantivo correcto y aun así requerir revisión por incumplir el formato acordado.

La respuesta observada para B fue:

```json
{
  "task_id": "1",
  "check": true,
  "value": false,
  "evidence_id": "E2"
}
```

El valor y la evidencia son los esperados; el campo `check` no tiene el tipo ni el valor del contrato y el ID de tarea no coincide. Por eso el sistema no acepta automáticamente la síntesis.

El coordinador sintetiza `GO` solo si A y B devuelven un booleano correcto y verdadero y la comprobación local termina. Cualquier fallo, timeout, salida no válida o control falso conserva `HOLD`; las tareas fallidas quedan registradas y no se descarta la respuesta parcial.

##### Comparación equivalente con Codex

Para comparar el mismo caso con Codex se conserva el ejecutor externo en Python y se reutiliza el JSON de Qwen: no se repiten sus llamadas. Antes de ejecutar Codex, el script verifica que la referencia Qwen tiene el mismo caso, los seis prompts, el mensaje system y las respuestas esperadas de la rúbrica actual. Si alguna entrada difiere, aborta la comparación. La versión publicada queda en [`3_resultados_comparacion.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/3_resultados_comparacion.json).

Se hicieron seis llamadas independientes con Codex CLI `0.178.0-alpha.5`, dos por política, con modelo `gpt-6-luna`, esfuerzo de razonamiento `none`, sandbox `read-only` y sesiones efímeras. Cada proceso usó un directorio de trabajo temporal y un `CODEX_HOME` temporal con `auth.json` enlazado en solo lectura; el ejecutor elimina el entorno temporal al terminar y sanea las rutas locales de `stderr` antes de guardar el resultado. Como máximo se ejecutaron dos procesos a la vez para el patrón paralelo. El programa analiza los eventos `--json` en formato JSONL. No se usaron subagentes nativos de Codex: la coordinación A/B/C la controla el mismo programa Python que en la prueba de Qwen. El CLI solo recibió el contenido de cada tarea; no necesitó consultar herramientas ni modificar archivos.

| Política | Tareas válidas Qwen | Tareas válidas Codex | Decisión final Codex | Ventanas observadas en el cliente Codex |
|---|---:|---:|---|---|
| Secuencial | 0/2 | 1/2 | `needs_review` / `HOLD` | A y B no se solapan. |
| Segundo plano | 0/2 | 1/2 | `needs_review` / `HOLD` | A y B no se solapan; B se solapa con la comprobación local C. |
| Paralela | 0/2 | 2/2 | `complete` / `HOLD` | Las ventanas de los procesos A y B se solapan. |

En las seis tareas de ambos sistemas, el valor sustantivo y la evidencia (`E1` para A, `E2` para B) fueron correctos. La rúbrica estricta rechazó metadatos: Qwen devolvió `task_id: "1"` en sus seis respuestas y `check: true` para B; Codex escribió `task_id: "SUBTAREA A"` para A en secuencial y segundo plano, aunque en paralelo respetó `A` y `B`. Por ello Codex cumplió 4/6 tareas y Qwen 0/6. Hay una limitación del contrato que debe tenerse presente: el caso denomina las tareas A y B, pero el prompt no ordena literalmente copiar esos identificadores en `task_id`. Se mantuvo la misma rúbrica para ambos y no se reinterpretó el resultado después de observarlo; una revisión futura podría hacer esa exigencia explícita.

Los tiempos totales de Codex fueron 7,077 s en secuencial, 7,844 s en segundo plano y 4,499 s en paralelo. C tardó 0,062 ms en la condición de segundo plano: el solapamiento ilustra el ciclo de ejecución, pero no supone una mejora práctica medible. La coincidencia de las ventanas A/B prueba solapamiento de procesos en el cliente, no concurrencia de inferencia en el servicio remoto. Es una sola pasada por política, no un benchmark, y los tiempos Qwen/Codex no son directamente comparables porque difieren proveedor, hardware y arnés. Codex tampoco ofrece en esta prueba un límite de generación equivalente al `num_predict=96` empleado por Ollama.

La traza de Codex registró un `agent_message` por llamada y ninguna invocación de herramienta. El `stderr` incluyó avisos del CLI relacionados con el entorno temporal de ejecución no interactiva; no afectaron a las respuestas ni llevaron a acciones adicionales. El resultado guarda las trazas y los avisos con las rutas locales saneadas.

##### Cómo ejecutar y leer el código

Desde la raíz de `repo/`, primero inicia Ollama con el almacén local y luego ejecuta los comandos en otra terminal:

```bash
OLLAMA_MODELS="$PWD/modelos/almacen" OLLAMA_HOST=127.0.0.1:11434 ollama serve
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/3_ejecutar_patrones.py --self-check
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/3_ejecutar_patrones.py --live --timeout 45
```

El script no descarga pesos y comprueba `/api/version` y `/api/tags` antes de llamar a `qwen3.5:0.8b`. Al terminar, detén el servidor con `Ctrl+C`.

| Función o dato | Papel en la prueba |
|---|---|
| `load_case` / `build_prompt` | Comprueban que A y B cubren los dos controles y preparan una petición nueva, sin reenviar historial. |
| `OllamaWorker.generate` | Envía una llamada `POST /api/chat` a loopback y conserva texto y métricas de respuesta. |
| `execute_task` | Cambia el estado `pending` → `running` → `completed`, `failed` o `timed_out`; registra comienzo y final. |
| `run_pattern` | Aplica el orden de cada política, realiza el trabajo local, espera/recoge resultados y registra la síntesis. |
| `validate_output` | Comprueba JSON, booleano, valor/evidencia y metadata (`task_id`, `check`) por separado. |
| `events` | Guarda secuencia y tiempo relativo de cada tarea, trabajo local, colección, síntesis y fin. |
| `CodexWorker` / `parse_codex_events` | Ejecuta `codex exec --json` en procesos aislados y extrae respuesta final, eventos, uso y tiempos del CLI. |
| `load_qwen_reference` | Verifica que el JSON Qwen guardado conserva exactamente el mismo caso, prompts y rúbrica antes de comparar. |

Para ejecutar solo el cotejo Codex se necesita Codex CLI instalado/autenticado y el JSON Qwen ya generado; Ollama no tiene que estar activo:

```bash
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/3_ejecutar_patrones.py --self-check
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/3_ejecutar_patrones.py --live --provider codex --codex-model gpt-6-luna --timeout 120
```

La [guía del ejercicio](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/README.md) explica ambas modalidades y sus condiciones. La figura existente resume los tiempos de Qwen y el solapamiento de las llamadas del cliente; no representa cómputo paralelo dentro de ninguno de los servicios.

![Línea temporal medida para las políticas secuencial, segundo plano y paralela](https://raw.githubusercontent.com/wiki/IvanCS-Chenfu/Agentes-de-IA/figuras/uso-de-ia-y-agentes/6_Comunicacion_Y_Delegacion_Entre_Agentes/3_Linea_Temporal_Ejecucion.svg)

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Ejecutar en paralelo tareas que dependen una de otra. | Dibujar dependencias y lanzar solo ramas independientes. |
| Suponer que `async` hace que el modelo genere en paralelo. | Medir llamadas activas, colas, tiempos y capacidad del servidor. |
| Esperar indefinidamente una tarea de fondo. | Definir timeout, consulta de estado, cancelación y salida ante fallo. |
| Ignorar resultados parciales o duplicados al reintentar. | Usar IDs, registrar cada intento y decidir si la operación es idempotente. |

#### 💡 Resumen

Una llamada con espera, un trabajo en segundo plano y el fan-out paralelo tienen ciclos de vida distintos. El coordinador necesita estado, límites de espera y política de fallo; la ejecución concurrente observada depende también del runtime y del hardware.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Paralelismo de inferencia](Uso-de-IA-y-agentes#16-optimización-avanzada-de-inferencia-y-escalado) | Trata el paralelismo dentro del runtime, que no equivale por sí mismo a orquestar agentes. |
| [Evaluación reproducible](Evaluacion-y-automatizacion#71-comparación-reproducible-de-capacidades) | Aporta criterios para medir calidad, latencia y recursos por condición. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI: ejecución de agentes](https://developers.openai.com/api/docs/guides/agents/running-agents) | Ciclo de una ejecución, continuación, estado y flujo de herramientas/handoffs del SDK. |
| [OpenAI: multi-agent](https://developers.openai.com/api/docs/guides/responses-multi-agent) | Mecanismos concretos para iniciar, esperar, reanudar y limitar subagentes en la Responses API. |
| [OpenAI: Codex CLI](https://developers.openai.com/codex/cli) | Uso de Codex CLI y `codex exec` en flujos repetibles desde terminal. |
| [OpenAI: evaluar skills con Codex](https://developers.openai.com/blog/eval-skills) | Uso de `codex exec --json` y eventos JSONL para guardar trazas y comprobar ejecuciones de forma determinista. |

### 6.4. Estado, arneses y canales de comunicación

Dos agentes pueden estar definidos dentro del mismo arnés y seguir teniendo contextos separados. El arnés común puede pasarles mensajes, ejecutar llamadas y reunir salidas. También pueden vivir en procesos o servicios distintos: entonces la comunicación necesita una frontera explícita, como una API, un canal de eventos o un almacenamiento compartido. **Compartir arnés no significa compartir automáticamente conversación, permisos o memoria.**

Hay dos patrones básicos para intercambiar trabajo:

- **Paso de mensajes:** el coordinador incluye en una petición los datos y el encargo; el destinatario devuelve un mensaje o artefacto. El flujo deja claro qué información se transmitió en cada paso.
- **Estado compartido:** un proceso escribe datos en almacenamiento y otro recibe un identificador o referencia. Evita copiar archivos grandes, pero exige controlar acceso, versiones, concurrencia, persistencia y quién puede leer o modificar cada elemento.

Para agentes en procesos separados, una interfaz HTTP con JSON es una forma sencilla de ilustrar petición/respuesta y estado de tarea. A2A (Agent2Agent) estandariza la interoperabilidad entre sistemas de agentes independientes mediante mensajes, tareas, capacidades y artefactos; su primera versión estable, 1.0, se publicó el 12 de marzo de 2026 ([anuncio oficial](https://a2a-protocol.org/latest/blog/2026/03/12/a2a-protocol-ships-v10-production-ready-standard-for-agent-to-agent-communication/)). El prototipo no dependerá de A2A: sirve para reconocer el problema de interoperabilidad y una solución estandarizada. MCP, estudiado en 5.2, conecta una aplicación con herramientas y datos; A2A aborda intercambios entre agentes. No son protocolos intercambiables.

Separar procesos tampoco separa automáticamente los datos ni los privilegios. El servicio receptor debe autenticar al cliente cuando corresponda, validar el esquema y tamaño del mensaje, limitar operaciones, evitar duplicaciones peligrosas y registrar estados sin guardar secretos innecesarios. Un agente remoto no debería recibir credenciales ni acceso que la tarea no requiere.

##### Prueba: ¿pasamos el contenido o una referencia?

El [ejecutor](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_comparar_canales.py) procesa el mismo [encargo sintético](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_caso_canales.json) de cuatro maneras. El trabajador es determinista: recoge el booleano y el ID de evidencia del encargo, sin invocar un LLM. Así aislamos transporte y estado; no estamos evaluando la autonomía ni la calidad de agentes basados en modelos.

| Topología | Canal | Intercambio observado |
|---|---|---|
| Un proceso/arnés | Mensaje JSON | El coordinador llama al trabajador con el objeto y recibe el resultado directamente. |
| Un proceso/arnés | Artefacto | El coordinador guarda el encargo y pasa su ID; el trabajador lee el JSON y escribe otro artefacto para la respuesta. |
| Procesos separados | HTTP local + JSON | El coordinador envía el objeto por `POST /message` y recibe la respuesta HTTP. El registro del worker queda en su memoria de proceso. |
| Procesos separados | HTTP local + artefacto | El coordinador pasa el ID por `POST /artifact`; ambos procesos consultan/escriben el almacén temporal con permisos de rol. |

El trabajador verifica el contrato y devuelve `task_id`, `state`, `value` e `evidence_id`. Los mensajes y artefactos llevan el mismo `task_id`, que permite correlacionar el trabajo. El almacén usa una lista permitida de operaciones por rol: el coordinador puede escribir la tarea y leer el resultado; el worker puede leer la tarea autorizada y escribir la respuesta. Esto es una **ACL de aplicación** para la demostración, no autenticación del servicio ni aislamiento del sistema operativo.

##### Resultado observado

Las cuatro rutas devolvieron el resultado esperado: `completed`, `value: true` y `evidence_id: E-BACKUP-01`. La diferencia aparece al reiniciar el proceso trabajador:

| Caso | Resultado | Estado tras reiniciar el worker |
|---|---|---|
| Mismo proceso, mensaje | Resultado JSON correcto | No aplica: coordinador y trabajador siguen en el mismo proceso. |
| Mismo proceso, artefacto | Resultado JSON correcto | No se reinició el proceso en esta variante; el intercambio sí usó el almacén temporal. |
| Procesos separados, mensaje | Resultado HTTP/JSON correcto | El estado en memoria ya no está disponible (`404`); el mensaje de respuesta lo había recibido el coordinador. |
| Procesos separados, artefacto | Resultado correcto leído por el coordinador | Se recupera desde el artefacto compartido después de reiniciar el worker. |

Las dos formas negativas también se comprobaron por HTTP: el mensaje con esquema incompleto recibió `400`; la referencia a un artefacto no autorizado recibió `403`. El test local rechazó además el identificador de ruta `../secret`. La prueba enseña que un identificador sirve para correlacionar una tarea y que persistir estado requiere almacenamiento: HTTP no guarda por sí mismo el historial del worker, y una referencia no otorga acceso sin una regla que lo permita.

El JSON conserva duraciones observadas, pero las variantes entre procesos incluyen su arranque y reinicio, mientras que la tarea es diminuta. No se usan esos valores para concluir cuál canal es más rápido.

##### Comparación live con Qwen y Codex

La prueba determinista anterior aísla los mecanismos del arnés. Para comprobar también la respuesta de modelos, [`4_comparar_canales_modelos.py`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_comparar_canales_modelos.py) ejecuta el mismo [caso](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_caso_canales.json) por las cuatro rutas para Qwen y Codex. Hace ocho llamadas en total, una por proveedor y ruta, de forma secuencial. El [JSON de resultados](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_resultados_modelos_canales.json) conserva cada petición, respuesta cruda, validación, traza del CLI, tiempo y observación tras reiniciar el worker.

El texto visible de la petición es idéntico en las ocho llamadas; un único SHA-256 lo confirma en los registros. Qwen recibe ese texto en un mensaje de usuario a Ollama y Codex CLI lo recibe como entrada de `codex exec --json`. Sus instrucciones internas no se controlan ni se inspeccionan, así que la igualdad demostrada es del prompt visible, no de todo el contexto interno de ambos productos. En la variante de arnés común, el adaptador de Codex también crea un proceso CLI hijo. En la variante separada, el coordinador y el worker Python viven en procesos distintos y se comunican mediante HTTP de loopback; el motor de cada modelo conserva su propia frontera de ejecución.

| Topología y canal | Qwen | Codex | Qué pasó con el estado tras reiniciar |
|---|---:|---:|---|
| Mismo arnés, mensaje JSON | Aceptado: 1/1 | Aceptado: 1/1 | No se reinició el worker en esta variante. |
| Mismo arnés, artefacto | Aceptado: 1/1 | Aceptado: 1/1 | No se reinició el worker en esta variante. |
| Procesos separados, HTTP + mensaje | Aceptado: 1/1 | Aceptado: 1/1 | El registro en memoria se perdió (`404`); el coordinador ya había recibido la respuesta. |
| Procesos separados, HTTP + artefacto | Aceptado: 1/1 | Aceptado: 1/1 | El resultado persistió y se pudo leer del almacén compartido. |

Las ocho salidas fueron exactamente el objeto esperado: `task_id: "task-6-4-001"`, `state: "completed"`, `value: true` y `evidence_id: "E-BACKUP-01"`. El resultado es fácil de copiar a partir de la evidencia y no mide razonamiento o autonomía general. En las ocho variantes se rechazó el mensaje malformado y el acceso al artefacto no autorizado: dentro del arnés con excepciones controladas y, por HTTP, con estados `400` y `403`.

Qwen3.5:0.8b con Ollama 0.40.21 corrió en CPU con temperatura 0, semilla 61, contexto 2048 y máximo de 128 tokens. Codex CLI `0.178.0-alpha.5` usó `gpt-6-luna`, esfuerzo `none`, sandbox `read-only` y sesión efímera. Los tiempos de llamada observados fueron:

| Ruta | Qwen | Codex |
|---|---:|---:|
| Mismo arnés, mensaje | 7,587 s | 3,473 s |
| Mismo arnés, artefacto | 2,979 s | 3,730 s |
| Worker HTTP, mensaje | 3,084 s | 4,703 s |
| Worker HTTP, artefacto | 2,632 s | 4,039 s |

La primera petición de Qwen incluyó 3,930 s de carga; las tres siguientes reportaron menos de 1 ms de carga. No se deben comparar las duraciones Qwen/Codex: Ollama local y Codex remoto tienen runtimes distintos, y el CLI incluye su propio arranque; además, las variantes HTTP miden aparte el proceso y los reinicios. Es una pasada de ocho llamadas sobre un caso, no un benchmark. En Codex se observó un `agent_message` por respuesta y ninguna herramienta; `stderr` incluyó avisos del CLI por el `CODEX_HOME` temporal y su modo no interactivo, sin afectar a los resultados.

##### Cómo ejecutar y recorrer el código

Desde la raíz de `repo/`, Python estándar basta; no se instala un paquete, no se conecta a internet y no se inicia Ollama:

```bash
python3 -m py_compile uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_comparar_canales.py
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_comparar_canales.py --self-check
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_comparar_canales.py --run
```

`--self-check` levanta workers HTTP solo en `127.0.0.1`, realiza las cuatro variantes y los reinicios, y verifica respuesta, persistencia, ACL y errores. `--run` guarda las trazas en [`4_resultados_canales.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_resultados_canales.json). Los artefactos de la ejecución viven en un directorio temporal que se elimina al finalizar.

| Parte del código | Qué hace |
|---|---|
| `ArtifactStore` | Escribe/lee JSON atómicamente y comprueba IDs y ACL por rol. |
| `Worker.process` / `handle_artifact` | Procesa la misma tarea, recibida como mensaje o leída desde el almacén. |
| `WorkerHandler` | Expone `POST /message`, `POST /artifact` y consulta de estado por HTTP/JSON. |
| `ProcessWorker` | Arranca, consulta, detiene y reinicia el proceso hijo; nunca enlaza una interfaz externa. |
| `run_experiment` / `self_check` | Repite el caso en las cuatro combinaciones y verifica resultados, errores y recuperación tras reinicio. |

El segundo ejecutor reutiliza `ArtifactStore`, el contrato de mensaje, el servidor y el worker HTTP del ejemplo determinista, pero sustituye el trabajador que copiaba los campos por `ModelWorker`, que invoca un proveedor y valida su respuesta. No cambia ni reemplaza `4_comparar_canales.py`.

| Función o clase del comparador Qwen/Codex | Papel en la comparación |
|---|---|
| `QwenClient.generate` | Envía el prompt común a `/api/chat` de Ollama en loopback y conserva respuesta y métricas disponibles. |
| `CodexClient.generate` | Ejecuta `codex exec --json` en un workspace efímero, con sandbox de solo lectura y autenticación enlazada en solo lectura. |
| `ModelWorker.process` | Valida el mensaje recibido, llama al proveedor y guarda salida cruda junto con la evaluación de contrato. |
| `run_provider_case` | Recorre mensaje o artefacto en arnés común o servicio HTTP separado; registra estados y comprobaciones negativas. |
| `WorkerProcess` | Inicia, consulta, detiene y reinicia el servicio local del worker para comprobar qué estado sobrevive. |
| `validate_output` / `package_result` | Comprueban las cuatro claves y el resultado esperado, y forman el registro comparable por ruta. |
| `self_check` | Repite las ocho combinaciones con respuestas simuladas; verifica prompt común, ACL, esquema y persistencia sin proveedores. |

Para repetir la prueba con modelos se necesitan `qwen3.5:0.8b` ya instalado en Ollama y Codex CLI autenticado. En Linux el comparador exige al menos 3 GiB de `MemAvailable` antes de llamar a Qwen; no descarga modelos y limita Ollama a loopback. Desde la raíz de `repo/`, inicia Ollama en una terminal:

```bash
OLLAMA_MODELS="$PWD/modelos/almacen" OLLAMA_HOST=127.0.0.1:11434 ollama serve
```

En otra terminal, compila, prueba el recorrido simulado y ejecuta las ocho llamadas secuenciales:

```bash
python3 -m py_compile uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_comparar_canales_modelos.py
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_comparar_canales_modelos.py --self-check
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_comparar_canales_modelos.py --live
```

El `--self-check` recorre las ocho combinaciones con respuestas simuladas, verifica el hash común del prompt, persistencia, ACL y errores HTTP sin proveedores. `--live` guarda o reemplaza [`4_resultados_modelos_canales.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_resultados_modelos_canales.json). Codex usa workspace y `CODEX_HOME` temporales, enlaza `auth.json` en solo lectura y aplica `codex exec --json`; sus eventos JSONL permiten revisar el mensaje final y confirmar si hubo herramientas.

El almacén compartido es un directorio local temporal, no una base de datos transaccional. El servicio no autentica clientes; por eso el ejemplo solo usa datos sintéticos y loopback. La [guía del ejercicio](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/README.md) detalla comandos y límites.

![Matriz de arneses y canales de comunicación: mensajes y artefactos, en un proceso y en procesos separados](https://raw.githubusercontent.com/wiki/IvanCS-Chenfu/Agentes-de-IA/figuras/uso-de-ia-y-agentes/6_Comunicacion_Y_Delegacion_Entre_Agentes/4_Arneses_Y_Canales.svg)

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Suponer que dos agentes en el mismo arnés comparten historial completo. | Indicar qué mensajes/contexto se pasa y revisar la entrada efectiva de cada uno. |
| Suponer que una referencia a un archivo da permiso para leerlo. | Separar ubicación del recurso de autorización y acceso real. |
| Usar estado compartido sin controlar escrituras concurrentes. | Asignar propietario/versionado o separar artefactos y validar la integración. |
| Tratar A2A como requisito para cualquier delegación o como sustituto de MCP. | Usar llamadas internas para agentes de un mismo flujo y protocolos entre sistemas solo cuando resuelvan una necesidad de interoperabilidad. |

#### 💡 Resumen

El canal puede transportar el contenido de cada mensaje o señalar un estado/artefacto externo. Los procesos pueden compartir un arnés o comunicarse mediante una interfaz; en ambos casos la memoria y los permisos deben ser explícitos. Protocolos como A2A ayudan a normalizar intercambios entre sistemas independientes, pero no hacen la tarea segura ni correcta por sí solos.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [MCP: clientes, servidores y capacidades](#52-mcp-clientes-servidores-y-capacidades) | Contrasta integración de herramientas/datos con comunicación entre sistemas de agentes. |
| [Acceso confinado a archivos](#33-acceso-confinado-a-archivos-y-cambios-revisables) | Profundiza en límites de workspace y permisos locales. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [A2A: conceptos clave, versión 1.0.1](https://a2a-protocol.org/v1.0.1/topics/key-concepts/) | Distingue mensajes, tareas con estado y artefactos como resultados de un agente remoto; el prototipo no implementa el protocolo. |
| [A2A: especificación](https://a2a-protocol.org/latest/specification/) | Contratos de interoperabilidad y operaciones de comunicación entre sistemas independientes. |
| [LangGraph: estado y flujo](https://docs.langchain.com/oss/javascript/langgraph/thinking-in-graph-api) | Ejemplo de estado compartido entre pasos y transiciones controladas dentro de un grafo. |
| [OpenAI: arquitectura de Agents API](https://developers.openai.com/api/docs/guides/agents-api/architecture) | Distingue arnés, entorno de ejecución y servidor de aplicación en una arquitectura gestionada. |
| [MCP: documentación](https://modelcontextprotocol.io/introduction) | Propósito de MCP como protocolo de conexión de aplicaciones de IA con herramientas y fuentes de contexto. |
| [OpenAI: Codex CLI](https://developers.openai.com/codex/cli) | Ejecución repetible de tareas desde la terminal mediante Codex CLI. |
| [OpenAI: evaluar skills con Codex](https://developers.openai.com/blog/eval-skills) | Formato `--json`/JSONL de `codex exec` para guardar eventos y comprobar una ejecución. |
| [OpenAI: Codex CLI](https://developers.openai.com/codex/cli) | Ejecución repetible de tareas desde la terminal mediante Codex CLI. |
| [OpenAI: evaluar skills con Codex](https://developers.openai.com/blog/eval-skills) | Formato `--json`/JSONL de `codex exec` para guardar eventos y comprobar una ejecución. |

### 6.5. Construir y evaluar una colaboración

Los cuatro bloques anteriores permiten elegir un mecanismo por una razón concreta, no por el número de agentes disponible. La evaluación necesita una línea base de agente único, una tarea fija, criterios comunes y trazas que hagan visible qué participante recibió qué datos y qué devolvió. Si el sistema cambia modelo, arnés, runtime y canal a la vez, el resultado no permite atribuir una diferencia a una sola causa.

La rúbrica debe medir el resultado de la tarea y el proceso: exactitud/evidencia, salida incompleta o contradictoria, número de llamadas, latencia total y por etapa, tokens o costo cuando la plataforma los exponga, errores, duplicación y esfuerzo de revisión. Para comparaciones con Codex se registrará la modalidad disponible y sus límites observables; no se afirmará que un producto usó un patrón interno que no muestra.

Si la colaboración modifica código, Git worktrees puede dar a cada proceso un checkout vinculado al mismo repositorio. Los archivos quedan separados por directorio, pero las ramas y commits pertenecen al repositorio compartido; el mecanismo no evita conflictos semánticos ni sustituye revisión de diffs, pruebas e integración. Para tareas solo de análisis, worktrees no aportan valor.

##### Prueba: ¿compensa dividir el análisis?

El caso sintético pide decidir si se puede cerrar un incidente de respaldo. La evidencia incluye un respaldo actual verificado (`E1`), un checksum actual aún no registrado (`E2`) y una nota antigua de checksum correcto para otra instantánea (`E3`). La regla es común a ambas condiciones: solo se recomienda `GO` si el respaldo y el checksum de la instantánea actual están verificados; si no, `HOLD`.

El [evaluador](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_evaluar_colaboracion.py) contrasta una llamada individual, que recibe las tres fuentes, con dos especialistas: respaldo recibe `E1`; integridad recibe `E2` y `E3`. El agente individual debe devolver un objeto de seis campos. Cada especialista devuelve únicamente los campos de su responsabilidad y Python combina ambas salidas en un objeto agregado de seis campos; ese objeto pasa por el mismo validador y la misma regla programada que la respuesta individual. El coordinador no añade una tercera llamada de modelo.

Aunque las dos subtareas podrían ejecutarse en paralelo, esta prueba las ejecuta deliberadamente en serie para aislar el efecto de repartir fuentes y roles, manteniendo fija la política de concurrencia. No pretende medir la latencia óptima de la colaboración; la comparación de políticas de ejecución está en [6.3](#63-ejecución-secuencial-asíncrona-y-paralela). El programa hace tres repeticiones emparejadas y usa el mismo Qwen local.

El paquete y la respuesta esperada están en [`5_caso_colaboracion.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_caso_colaboracion.json). El [self-check](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_evaluar_colaboracion.py) sin modelo comprueba la rúbrica común, la decisión `HOLD`, referencias inválidas, tipos erróneos y JSON malformado.

##### Resultado de las tres repeticiones

Se usó Qwen3.5:0.8b con Ollama 0.40.21 en CPU, temperatura 0, contexto 2048 y máximo de 160 tokens por llamada. Se hicieron nueve peticiones en serie, con seeds 61–63 y orden alternado. Al iniciar, el host reportaba 5,34 GiB disponibles; Ollama se detuvo al acabar.

| Condición | Exactitud de los seis hechos | Contrato aceptado | Decisión automática | Llamadas |
|---|---:|---:|---|---:|
| Agente individual | 0/6 en cada repetición | 0/3 | `NEEDS_REVIEW` en 3/3 | 3 |
| Dos especialistas + regla común | 6/6 en cada repetición al analizar el contenido | 0/3: integridad añadió fences Markdown | `NEEDS_REVIEW` en 3/3 | 6 |

El agente individual intercambió los hallazgos: marcó el respaldo como falso con `E2`, el checksum como verdadero con la nota antigua `E3` y no detectó el conflicto. Además, puso `null` en `stale_evidence_id`, aunque el contrato exigía un ID de evidencia.

Los especialistas identificaron correctamente los seis campos en las tres repeticiones: respaldo verificado (`E1`), checksum actual no registrado (`E2`) y nota antigua de otra instantánea (`E3`). El especialista de integridad, sin embargo, devolvió su JSON dentro de un bloque Markdown pese a la instrucción de no usarlo. El evaluador analiza el bloque para medir el contenido, pero conserva la infracción de formato y no acepta la síntesis. Así se distinguen exactitud semántica y cumplimiento del contrato.

Las dos condiciones repitieron exactamente la misma salida en las tres seeds. El agente individual usó 1.047 tokens de entrada y 198 de salida; el equipo, 1.347 de entrada y 234 de salida. El equipo hizo el doble de llamadas y extrajo mejor la evidencia, pero tampoco produjo un resultado aceptable automáticamente.

El tiempo acumulado fue 11,839 s para el agente individual y 9,992 s para el equipo. No es una comparación limpia: la primera llamada individual incluyó 7,272 s de carga del modelo; el equipo se ejecutó con el modelo ya caliente. Son tres repeticiones de un único caso sintético, no un benchmark ni una conclusión general sobre multiagentes.

##### Comparación equivalente con Codex

El [comparador Codex](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_comparar_colaboracion_codex.py) reutiliza el caso, las funciones de prompt y el evaluador de `5_evaluar_colaboracion.py`. Antes de ejecutar, verifica que las tres peticiones guardadas de Qwen coinciden exactamente con el texto actual y que sus seis campos y rúbrica pertenecen al mismo caso. De este modo no vuelve a llamar a Qwen y la comparación queda emparejada con `5_resultados_colaboracion.json`.

El ejecutor repite ambas condiciones tres veces: una llamada individual con E1–E3 y dos llamadas sucesivas con especialistas separados (respaldo recibe E1; integridad recibe E2 y E3). Son nueve invocaciones Codex CLI secuenciales. Python realiza el reparto, transporta los resultados y aplica la regla determinista; esto no prueba ni atribuye a Codex subagentes nativos. Cada llamada se ejecuta en sesión efímera y sandbox `read-only`. El mensaje de sistema y el mensaje de usuario que Ollama mantenía separados se concatenan en el único prompt inicial enviado a Codex por `stdin`.

Desde la raíz de `repo/`, con Codex CLI autenticado y sin iniciar Ollama:

```bash
python3 -m py_compile uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_comparar_colaboracion_codex.py
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_comparar_colaboracion_codex.py --self-check
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_comparar_colaboracion_codex.py --live --model gpt-6-luna
```

El self-check compara prompts y rúbrica con la referencia, verifica ambas rutas aceptables y procesa un evento final simulado; no llama a Codex. El modo live crea un `CODEX_HOME` temporal y enlaza el archivo de autenticación en solo lectura. El [JSON de comparación](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_resultados_comparacion.json) conserva la referencia Qwen, el hash de esta, nueve trazas Codex, puntuaciones, eventos, tiempos y uso reportado. Los eventos observados en esta ejecución fueron únicamente `agent_message`; no se ejecutaron herramientas.

##### Resultados de Codex y comparación

Codex CLI `0.178.0-alpha.5`, modelo `gpt-6-luna`, esfuerzo `none`, hizo nueve llamadas secuenciales. No se fijó un límite de generación equivalente a `num_predict` de Ollama ni una seed Codex. Los resultados frente a las mismas tres repeticiones Qwen son:

| Condición | Qwen: hechos correctos | Qwen: contrato válido | Codex: hechos correctos | Codex: contrato válido | Síntesis de la regla |
|---|---:|---:|---:|---:|---|
| Agente individual | 0/6 en cada una de 3 | 0/3 | 6/6 en cada una de 3 | 3/3 | Qwen: `NEEDS_REVIEW` 3/3; Codex: `HOLD` correcto 3/3. |
| Dos especialistas secuenciales | 6/6 en cada una de 3 | 0/3 (fences Markdown) | 4/6 en cada una de 3 | 0/3 (salida del especialista de respaldo) | `NEEDS_REVIEW` 3/3 en ambos. |

El agente individual de Codex identificó el respaldo verificado (`E1`), la ausencia del checksum actual (`E2`) y el conflicto con la nota antigua (`E3`), con formato válido en las tres rondas. En la condición de equipo, el especialista de integridad acertó sus cuatro campos en las tres llamadas; el de respaldo devolvió `backup_verified=false` y `backup_evidence_id=""`, aunque E1 afirma que la copia de S-042 se verificó correctamente. La rúbrica contó 4/6 hechos y marcó el contrato inválido. El coordinador aplicó `NEEDS_REVIEW` y no transformó ese desacuerdo en una respuesta aceptada. Qwen tuvo el patrón complementario: los seis valores semánticos fueron correctos en equipo, pero el fence Markdown de integridad violó el contrato. Por tanto, en esta muestra ninguna colaboración fue aceptada automáticamente, aunque los motivos difieren.

Las salidas de cada rol se repitieron idénticas en las tres rondas para ambos proveedores. Codex reportó 37.458 tokens de entrada y 150 de salida para el agente individual; para el equipo, 74.277 de entrada y 162 de salida. Son contadores del turno de Codex CLI, que incluyen trabajo del arnés, y no equivalen a los contadores de Ollama. Los tiempos Codex fueron 12,719 s individual y 24,310 s equipo. Qwen registró 11,839 s y 9,993 s, pero no se deben comparar como rendimiento: Qwen corrió localmente en CPU, la primera condición individual incluyó la carga del modelo y los entornos reportan métricas distintas.

En esta prueba, Codex resolvió las tres peticiones individuales según la rúbrica y falló de forma consistente el especialista de respaldo cuando el trabajo se dividió. Es una observación concreta para un caso artificial y una rúbrica fija, no demuestra superioridad de Codex ni que la colaboración perjudique en general: hay solo tres repeticiones del mismo ejemplo y los arneses internos no son iguales.

##### Cómo ejecutar y recorrer el código

Desde la raíz de `repo/`, Python estándar y un Ollama local con Qwen3.5:0.8b ya instalado:

```bash
python3 -m py_compile uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_evaluar_colaboracion.py
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_evaluar_colaboracion.py --self-check
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_evaluar_colaboracion.py --live
```

El programa no descarga modelos, solo admite Ollama en loopback y en Linux exige 3 GiB de `MemAvailable`. Limita la ejecución a tres repeticiones y nueve llamadas secuenciales. `--reanalyze` recalcula las puntuaciones desde los prompts y respuestas guardados, sin contactar Ollama.

| Función | Responsabilidad |
|---|---|
| `prompt_for_single` / `prompt_for_specialist` | Presentan las mismas fuentes completas o distribuidas según el rol. |
| `evaluate_single` / `evaluate_team` | Evalúan campos, referencias de evidencia y cumplimiento de formato por separado. |
| `apply_rule` | Aplica el mismo gate a ambas condiciones; contrato inválido produce `NEEDS_REVIEW`. |
| `run_live` | Intercala condiciones y guarda mensajes, tokens, tiempos y resultados. |
| `--reanalyze` | Vuelve a puntuar salidas capturadas; puede leer fences para diagnóstico sin aceptarlas como formato válido. |
| `5_comparar_colaboracion_codex.py` | Reutiliza el caso y la rúbrica, comprueba los prompts Qwen archivados, ejecuta las mismas nueve llamadas con Codex y crea el JSON comparativo sin usar herramientas del agente. |

Los resultados íntegros están en [`5_resultados_colaboracion.json`](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_resultados_colaboracion.json). La [guía del ejercicio](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/README.md) describe la ejecución y sus límites.

![Flujo de agente individual y de dos especialistas secuenciales con una rúbrica y regla de decisión compartidas](https://raw.githubusercontent.com/wiki/IvanCS-Chenfu/Agentes-de-IA/figuras/uso-de-ia-y-agentes/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_Individual_Vs_Colaboracion.svg)

##### Prueba cruzada: un agente Codex y otro Qwen

La prueba adicional reutiliza el caso sintético FARO y la misma rúbrica, pero ahora el especialista de un proveedor recibe una tarea delegada por el coordinador del otro. El [ejecutor cruzado](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_probar_comunicacion_cruzada.py) conserva cada petición y respuesta en el [JSON de resultados](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_resultados_comunicacion_cruzada.json).

Los dos sentidos usan canales distintos, porque cada runtime expone mecanismos diferentes:

| Sentido | Secuencia de mensajes y llamadas |
|---|---|
| Codex → Qwen → Codex | Codex recibe E1 y devuelve al mediador un JSON de delegación con destinatario `qwen_integrity`, fuentes E2/E3, campos requeridos y pregunta. Python valida esos campos y pasa la delegación más E2/E3 a Qwen. Una segunda llamada de Codex recibe su entrada original, la delegación y la respuesta literal Qwen para preparar el resultado final. Python evalúa los seis campos. |
| Qwen → Codex → Qwen | Qwen recibe E1 y emite una tool call de Ollama `consultar_codex_integridad`; sus únicos argumentos son `case_id`. Python valida la llamada y, a partir de ese caso, construye una petición fija para Codex con la subtarea de integridad y las fuentes E2/E3. Codex no recibe una pregunta detallada redactada por Qwen en los argumentos de la herramienta. Después Python añade la respuesta de Codex a la conversación como resultado de herramienta y solicita a Qwen una síntesis final. |

Así, Python media el primer sentido mediante dos turnos Codex; el segundo usa una llamada de herramienta real de Ollama y un proceso Codex como destino. La prueba no usa MCP, no conecta directamente los procesos y no afirma que Codex tenga un subagente o una herramienta Qwen nativos. Los mensajes de los proveedores viajan por el arnés; el coordinador no comparte automáticamente todo su contexto con el especialista. En Codex → Qwen, Codex propone la delegación y Python pasa ese mensaje junto con la tarea fija y E2/E3. En Qwen → Codex, Qwen decide llamar a la herramienta, pero solo aporta el `case_id`; la descripción detallada de la subtarea la define Python. Por tanto, esa dirección prueba la invocación y el retorno de resultados entre proveedores, mientras que la decisión de qué tarea concreta ejecutar sigue en el mediador.

Se hicieron tres repeticiones por dirección en orden alternado: nueve llamadas Codex y nueve llamadas Qwen en total. Ollama 0.40.21 ejecutó Qwen3.5:0.8b en CPU, temperatura 0, contexto 2048 y máximo de 160 tokens por llamada. Codex CLI 0.178.0-alpha.5 usó GPT-6 Luna, esfuerzo `none`, sesiones efímeras y sandbox `read-only`. Qwen estaba instalado previamente; el ejecutor no descarga modelos. Tras la prueba se detuvo Ollama.

| Dirección | Transferencia | Calidad y formato finales | Decisión |
|---|---|---|---|
| Codex → Qwen → Codex | Las 3 delegaciones Codex cumplieron el esquema y el límite de fuentes. Qwen contestó las 3 veces, pero usó fences Markdown, puso `null` como ID del checksum actual y confundió el ID de evidencia antigua. | Codex obtuvo 4/6, 5/6 y 4/6 hechos correctos. Ninguna salida final cumplió el contrato. | `NEEDS_REVIEW` 3/3. |
| Qwen → Codex → Qwen | Las 3 respuestas iniciales de Qwen hicieron exactamente una tool call válida. Codex devolvió correctamente los 4 campos de integridad; el mediador los incorporó como resultado de herramienta. | Las 3 síntesis tuvieron 5/6 hechos correctos. Qwen marcó como falso el respaldo aunque E1 lo verifica y envolvió el JSON en fences Markdown. | `NEEDS_REVIEW` 3/3. |

El control negativo con una respuesta no JSON también produjo `NEEDS_REVIEW`. El experimento demuestra que el mediador pudo hacer llegar el encargo y la respuesta entre modelos en las seis rondas; no demuestra que esa colaboración garantice una salida correcta. El rechazo de formato evitó aceptar las síntesis. Los resultados describen un solo caso sintético y tres repeticiones; los prompts, pasos y arneses de cada sentido difieren, así que no permiten atribuir causalidad ni afirmar que un proveedor sea superior. Los tiempos y contadores de Ollama y Codex tampoco son comparables.

Para reproducirlo desde la raíz de `repo/`, con Codex CLI autenticado y Qwen3.5:0.8b ya instalado:

```bash
python3 -m py_compile uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_probar_comunicacion_cruzada.py
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_probar_comunicacion_cruzada.py --self-check
python3 uso-de-ia-y-agentes/Ejercicios/6_Comunicacion_Y_Delegacion_Entre_Agentes/5_probar_comunicacion_cruzada.py --live --repetitions 3
```

Inicia Ollama en loopback con `OLLAMA_MODELS="$PWD/modelos/almacen" OLLAMA_HOST=127.0.0.1:11434 ollama serve`. El ejecutor verifica que el modelo ya esté instalado y, en Linux, requiere 3 GiB de memoria disponible. Las respuestas crudas, el JSON de delegación, la tool call, las trazas Codex, tiempos y puntuaciones están en el archivo enlazado.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Comparar un sistema multiagente con una línea base distinta. | Mantener tarea, datos, rúbrica y configuración comparables, y documentar excepciones. |
| Suponer que dos agentes que llegan a la misma respuesta se validan entre sí. | Contrastar evidencias independientes con fuentes o verificadores externos. |
| Medir solo el tiempo y omitir calidad y revisión. | Registrar criterios de resultado y coste de coordinación en conjunto. |
| Atribuir a Codex una arquitectura no observable. | Informar entradas, salidas, tiempos y herramientas visibles, no componentes internos inferidos. |

#### 💡 Resumen

La colaboración se justifica si la mejora observada compensa llamadas, latencia, recursos y revisión adicional. La prueba debe conservar una línea base y trazas suficientes para explicar qué se midió y qué no se puede concluir.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Comparación reproducible de capacidades](Evaluacion-y-automatizacion#71-comparación-reproducible-de-capacidades) | Define el registro de versiones, condiciones y métricas comunes del tema. |
| [Privacidad y límites de acción](Evaluacion-y-automatizacion#72-privacidad-contenido-hostil-y-límites-de-acción) | Relaciona el intercambio de contexto con límites de confianza y permisos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI: multi-agent](https://developers.openai.com/api/docs/guides/responses-multi-agent) | Recomienda separar tareas acotadas e independientes y medir calidad, latencia y coste de la coordinación. |
| [OpenAI: evaluación de agentes](https://developers.openai.com/api/docs/guides/agent-evals) | Trazas y pruebas repetibles para flujos de agentes. |
| [Git: `git worktree`](https://git-scm.com/docs/git-worktree) | Checkouts adicionales vinculados a un repositorio y su relación con ramas y estado compartido. |

### 💡 Ideas clave del apartado

- La comunicación entre agentes es un protocolo de aplicación: mensajes, tareas, estado, resultados y control.
- Roles distintos sobre el mismo modelo no crean por sí mismos independencia ni más precisión.
- Se delega cuando la separación aporta calidad o tiempo suficiente para justificar coordinación y cómputo.

---

## 🧭 Navegación

- ⬅️ [Modelo y contexto](Uso-de-IA-y-agentes)
- ➡️ [Evaluación y Trabajo Final](Evaluacion-y-automatizacion)
- 🏠 [Inicio de esta wiki](Home)
