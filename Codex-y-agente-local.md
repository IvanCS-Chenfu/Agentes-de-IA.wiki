# 🛠️ Uso de IA y agentes — Codex y agente local

> Esta hoja convierte la ficha de tarea en dos prácticas: trabajar con Codex y preparar un agente local. La comparación se hará con casos equivalentes, datos ficticios y criterios explícitos.

⬅️ [Uso de IA y agentes](Uso-de-IA-y-agentes) · ➡️ [Decisión, automatización y evaluación](Evaluacion-y-automatizacion)

## 📑 Índice de esta hoja

- [5. Usar Codex para aprender y programar](#5-usar-codex-para-aprender-y-programar)

  - [5.1. Preparar tareas, contexto y límites](#51-preparar-tareas-contexto-y-límites)

  - [5.2. Revisar cambios, ejecutar pruebas y corregir](#52-revisar-cambios-ejecutar-pruebas-y-corregir)

  - [5.3. Codex en una tarea cotidiana documentada](#53-codex-en-una-tarea-cotidiana-documentada)

- [6. Instalar y usar un agente local](#6-instalar-y-usar-un-agente-local)

  - [6.1. Selección de modelo, runtime y agente](#61-selección-de-modelo-runtime-y-agente)

  - [6.2. Instalación y primera tarea controlada](#62-instalación-y-primera-tarea-controlada)

  - [6.3. Programación y vida cotidiana con el agente local](#63-programación-y-vida-cotidiana-con-el-agente-local)

## 5. Usar Codex para aprender y programar

Codex es un agente de programación que puede inspeccionar un proyecto y colaborar en cambios según el producto, modelo y permisos habilitados. La interfaz puede cambiar; al redactar la práctica se comprobará la documentación vigente. En todos los casos, el usuario sigue siendo responsable de definir el alcance y revisar las modificaciones.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    T["Tarea y criterios"] --> C["Contexto del proyecto"] --> A["Propuesta o cambio"] --> R["Diff y revisión"] --> P["Pruebas"] --> F["Resultado aceptado"]
    P -->|"falla"| C
    click T "#51-preparar-tareas-contexto-y-límites" "Definir tarea"
    click C "#51-preparar-tareas-contexto-y-límites" "Dar contexto"
    click A "#52-revisar-cambios-ejecutar-pruebas-y-corregir" "Cambio"
    click R "#52-revisar-cambios-ejecutar-pruebas-y-corregir" "Revisión"
    click P "#52-revisar-cambios-ejecutar-pruebas-y-corregir" "Pruebas"
    click F "#53-codex-en-una-tarea-cotidiana-documentada" "Artefacto verificable"
```

### 5.1. Preparar tareas, contexto y límites

Una tarea para Codex debe describir el resultado esperado, archivos o contexto pertinentes, límites y manera de comprobarlo. Si el repositorio tiene un archivo de instrucciones, Codex puede usarlo como contexto de trabajo; conviene mantenerlo específico y coherente con el alcance pedido.

#### Instrucción revisable

Una petición útil identifica: situación actual, cambio buscado, rutas afectadas si se conocen, restricciones técnicas/editoriales, comandos de comprobación y criterios para aceptar. Si el objetivo es exploratorio, se puede pedir primero un análisis sin editar.

El agente puede no tener el mismo acceso que el usuario. No debe suponerse acceso a internet, documentos privados, base de datos o interfaz si no está habilitado en esa sesión. Las instrucciones no conceden permisos fuera de la aplicación.

#### Alcance seguro

Empieza con un cambio acotado y pide que se explique qué archivos se tocarían. Antes de dejar ejecutar acciones, comprueba los permisos disponibles. Para aprendizaje, una rama o copia temporal reduce consecuencias accidentales; acciones externas o destructivas se reservan para después de revisar el plan y sus efectos.

#### TODO

> TODO — Ficha e instrucción: elegir un cambio pequeño en un proyecto de prueba, describir aceptación y restricciones, y comparar petición con diff. Enseñará a convertir una idea en trabajo revisable.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Pedir «mejora todo el proyecto». | Limitar el cambio, indicar objetivo y describir cómo aceptar. |
| Asumir que Codex conoce reglas no incluidas. | Seleccionar archivos pertinentes y reglas del repo. |
| Confiar en un comando que el agente dice haber ejecutado. | Revisar salida real en terminal o logs del producto. |
| Mezclar diagnóstico y cambios sin pedir límites. | Solicitar análisis antes de modificar cuando la causa no está clara. |

#### 💡 Resumen

Codex trabaja mejor con objetivos comprobables, contexto pertinente y límites. Antes de confiar en una explicación, verifica acceso y acciones realmente realizadas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Prompts y éxito](Uso-de-IA-y-agentes#21-prompts-y-criterios-de-éxito) | Aporta estructura para especificar la tarea. |
| [Harness y permisos](Uso-de-IA-y-agentes#42-harness-permisos-y-trazabilidad) | Sitúa los límites técnicos del agente. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI: Codex](https://developers.openai.com/learn/codex) | Productos, documentación y guías de uso de Codex; se revisará la página vigente antes de diseñar la práctica. |
| [OpenAI: Codex prompting guide](https://developers.openai.com/codex/prompting) | Recomendaciones para describir tareas de código y criterios. |

### 5.2. Revisar cambios, ejecutar pruebas y corregir

La respuesta textual de un agente no prueba que el cambio exista ni que resuelva la tarea. El diff muestra archivos modificados; las pruebas y ejecuciones permiten comprobar comportamientos observables. Una revisión eficaz comprueba también cambios inesperados y límites de la prueba.

#### Ciclo de revisión

1. Inspeccionar estado de Git y diff antes/después.
2. Leer los cambios, no solo el resumen del agente.
3. Ejecutar una prueba que reproduzca el fallo y una regresión relevante.
4. Comprobar formato, dependencias, rutas y efectos colaterales.
5. Si algo falla, conservar salida real, pedir un cambio acotado y repetir verificación.
6. Aceptar el cambio solo cuando los criterios iniciales se cumplan.

Una prueba puede pasar por coincidir accidentalmente con el comportamiento actual o por no cubrir el caso relevante. Debe revisarse qué observa realmente. Para un cambio de datos, conviene comparar totales; para interfaz, probar navegación y estados; para lógica, incluir límites y errores.

#### TODO

> TODO — Práctica de depuración: preparar un fallo reproducible, revisar propuesta/diff, ejecutar la prueba y corregir con una segunda iteración. Mostrará cómo la evidencia independiente de la explicación detecta un arreglo incompleto.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Aceptar porque el agente afirma «tests passed». | Verificar comando y salida real. |
| Revisar solo archivos que el usuario esperaba. | Comparar `git status` y diff completo. |
| Añadir prueba que solo codifica la implementación actual. | Derivar el test del requisito y comportamiento esperado. |
| Hacer cambios grandes para corregir un fallo local. | Pedir una modificación mínima y comprobar regresiones. |

#### 💡 Resumen

La aceptación se basa en diff, pruebas pertinentes y revisión de efectos. Los tests son evidencia limitada; hay que entender qué cubren y qué dejan fuera.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Harness y trazabilidad](Uso-de-IA-y-agentes#42-harness-permisos-y-trazabilidad) | Describe los límites y logs alrededor de la ejecución. |
| [Calidad y recursos](Evaluacion-y-automatizacion#81-calidad-tiempo-coste-y-uso-de-recursos) | Mide el resultado junto con tiempo e intervención. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Git documentation: `git diff`](https://git-scm.com/docs/git-diff) | Inspección de diferencias entre cambios. |
| [Python `unittest` documentation](https://docs.python.org/3/library/unittest.html) | Estructura y ejecución de pruebas unitarias en Python. |

### 5.3. Codex en una tarea cotidiana documentada

Los agentes de programación también pueden trabajar con documentos y datos, pero la interfaz debe darles acceso explícito y seguro. La práctica usa notas o gastos ficticios para crear un artefacto cuya corrección pueda verificarse por código o recuento independiente.

#### Flujo verificable

El lector prepara un conjunto pequeño y sintético, especifica campos de salida y solicita un resumen. La salida se compara con los datos originales: totales, cantidades de registros, decisiones citadas y elementos sin evidencia. Si un campo falta, se deja sin completar o se marca como desconocido.

Se guarda la petición, entradas, versión, herramientas usadas y resultado. No se incluyen datos personales ni cuentas reales. La misma entrada y rúbrica se usarán luego con el agente local, aunque se documenten diferencias de capacidades y acceso.

> TODO — Caso documentado: procesar notas o gastos ficticios, crear informe y contrastar números con cálculo independiente. Enseñará a combinar síntesis lingüística con verificación determinista.

> TODO — Vídeo opcional: guion para que el usuario muestre entrada ficticia, salida y dos verificaciones independientes. La grabación corresponderá al usuario.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Introducir datos personales reales por comodidad. | Usar corpus sintético de la práctica. |
| Aceptar cifras calculadas por prosa del modelo. | Recalcularlas con script o planilla. |
| No conservar la entrada que produjo el informe. | Guardar archivos ficticios y versión de prompt para reproducir. |
| Comparar resultados de herramientas con distinto acceso sin anotarlo. | Registrar fuentes, conectores e intervención humana. |

#### 💡 Resumen

Una tarea cotidiana puede evaluarse si se fija una entrada ficticia y se comprueba la salida. Los resultados numéricos deben validarse con un método determinista y conservarse condiciones de comparación.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Agente local en las mismas tareas](#63-programación-y-vida-cotidiana-con-el-agente-local) | Repite el caso con otro sistema y criterios compartidos. |
| [Privacidad y permisos](Evaluacion-y-automatizacion#82-privacidad-inyección-de-instrucciones-y-permisos) | Justifica usar datos ficticios y limitar accesos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI: Codex](https://developers.openai.com/learn/codex) | Capacidades del producto, a verificar con versión y acceso al ejecutar la práctica. |
| [Python `csv` documentation](https://docs.python.org/3/library/csv.html) | Lectura determinista de CSV para comprobación. |

### 💡 Ideas clave

- Encargo y criterios deben estar definidos antes de abrir Codex.
- El diff y las pruebas producen evidencia independiente de la explicación del agente.
- Una tarea cotidiana es evaluable cuando trabaja con datos de prueba y salida verificable.

## 6. Instalar y usar un agente local

Un modelo local puede ejecutarse en el propio ordenador mediante un **runtime** que carga pesos y expone una interfaz; un agente es otra capa que construye contexto y usa herramientas. El modelo no obtiene acceso al filesystem por instalarlo: el programa agente le ofrece herramientas y controla si las ejecuta.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    H["Hardware observado"] --> M["Modelo y cuantización"] --> R["Runtime/API local"] --> A["Agente y herramientas"] --> T["Tarea controlada"] --> E["Medición y revisión"]
    P["Permisos"] --> A
    click H "#61-selección-de-modelo-runtime-y-agente" "Hardware"
    click M "#61-selección-de-modelo-runtime-y-agente" "Elegir modelo"
    click R "#62-instalación-y-primera-tarea-controlada" "Runtime"
    click A "#62-instalación-y-primera-tarea-controlada" "Agente"
    click T "#63-programación-y-vida-cotidiana-con-el-agente-local" "Tareas"
    click E "#63-programación-y-vida-cotidiana-con-el-agente-local" "Evaluar"
    click P "#62-instalación-y-primera-tarea-controlada" "Permisos"
```

### 6.1. Selección de modelo, runtime y agente

La elección se basa en tarea, licencia, idioma, uso de herramientas, memoria, velocidad y mantenimiento. El modelo produce salidas; el runtime las calcula y puede ofrecer API; el agente aporta contexto, bucle y herramientas. Un proyecto puede sustituir el modelo sin cambiar toda su lógica si separa bien la interfaz.

#### Candidato y equipo disponible

La inspección de este portátil encontró Ubuntu 24.04, AMD Ryzen 7 5700U, aproximadamente 14 GiB de RAM visible y gráficos integrados AMD Lucienne; no apareció GPU dedicada. El backend debe poder funcionar por CPU. Ollama documenta aceleración Vulkan adicional, pero la GPU integrada concreta no figura en su lista ROCm; se verificará su comportamiento antes de contar con ella.

Como candidato inicial se propone **Qwen3.5 4B** servido por **Ollama**. La biblioteca de Ollama publica una variante de alrededor de 3,3–4,0 GB y la ficha del modelo describe capacidades de tool calling y uso de agentes. El archivo descargado no es el consumo total de memoria: contexto, runtime y otras aplicaciones también cuentan. El tag exacto y el modo de ejecución se fijarán en la práctica y se medirán; si produce presión de memoria se probará una variante menor o menos contexto.

Ollama almacena modelos en un directorio configurable con `OLLAMA_MODELS`. La carpeta compartida del proyecto será `repo/modelos/`; los arneses de `repo/uso-de-ia-y-agentes/Ejercicios/<apartado>/` llaman al servidor local por API y referencian el mismo nombre de modelo. Los pesos se excluyen de Git.

#### Criterios de elección

| Criterio | Pregunta a resolver |
|---|---|
| Licencia | ¿Permite el uso y redistribución previstos? |
| Modelo | ¿Idioma, tarea y tool calling son apropiados? |
| Memoria | ¿Pesos + contexto + runtime caben sin usar swap excesivo? |
| Runtime | ¿Soporta el formato y ofrece interfaz estable para el arnés? |
| Mantenimiento | ¿Cómo se fija versión, actualiza y elimina? |
| Seguridad | ¿Qué datos salen por red y quién controla herramientas? |

#### TODO

> TODO — Ficha de selección: medir RAM disponible, probar dos candidatos verificables, comprobar licencia y registrar decisión. Enseñará que el modelo «mejor» depende del uso y del presupuesto, no solo del benchmark.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Elegir por el nombre o ranking del modelo. | Probar casos de la tarea con un baseline y revisar licencia. |
| Confundir runtime con agente. | Separar servidor de inferencia de controlador y herramientas. |
| Considerar el tamaño de descarga como memoria requerida total. | Medir con contexto y aplicaciones reales. |
| Dar por hecho que la GPU integrada se usará. | Confirmar backend con herramienta de estado del runtime y registros. |

#### 💡 Resumen

El candidato debe satisfacer tarea, permisos, licencia y equipo. El diseño mantiene pesos en una carpeta compartida, ignorada por Git, y los arneses llaman a un endpoint local.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Hardware y memoria](Hardware-y-familias-de-modelos#51-cpu-gpu-ram-vram-y-transferencia-de-datos) | Explica por qué el archivo no representa el uso completo. |
| [Modelos locales](https://github.com/IvanCS-Chenfu/Agentes-de-IA/blob/main/repo/modelos/README.md) | Describe el almacén, candidato y TODO de instalación; la página se mantiene también en el repositorio de prácticas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ollama: Qwen3.5 library](https://ollama.com/library/qwen3.5) | Tamaños de variantes publicadas y método de ejecución. |
| [Qwen3.5-4B model card](https://huggingface.co/Qwen/Qwen3.5-4B) | Licencia, arquitectura y capacidades declaradas por sus autores; benchmarks son reportados por el equipo del modelo. |
| [Ollama FAQ: model storage](https://github.com/ollama/ollama/blob/main/docs/faq.mdx#where-are-models-stored) | Ruta y variable `OLLAMA_MODELS`. |
| [Ollama GPU support](https://github.com/ollama/ollama/blob/main/docs/gpu.mdx) | Backends AMD y soporte adicional Vulkan vigente al revisar. |

### 6.2. Instalación y primera tarea controlada

Instalar significa poner runtime y pesos a disposición; configurar el agente significa decidir qué contexto y herramientas recibirá. La práctica debe fijar versión y comprobar la ruta antes de dar acceso a datos o acciones.

#### Preparación del entorno

La guía reproducible incluirá sistema operativo, runtime y versión, modelo y cuantización, almacenamiento, contexto, API local y comandos para consultar estado y detener el servidor. No se almacenarán pesos en Git ni se usarán secretos. La guía comprobará licencia y origen del archivo antes de la descarga.

Se usará un directorio de prueba con datos ficticios y permisos limitados. Primera interacción: pregunta sin herramientas; después, lectura de un archivo permitido; por último, una escritura reversible solo si se aprueba y puede revisarse. Se registrará qué acciones fueron posibles.

#### Verificación y desinstalación

Se confirma identidad y tamaño del modelo, respuesta básica, memoria, backend y logs. Se mide el estado del servicio y se detiene el modelo para liberar RAM. La guía indicará cómo eliminar pesos y configuración sin borrar accidentalmente otros modelos ni datos del sistema.

#### TODO

> TODO — Instalación controlada: configurar `OLLAMA_MODELS` hacia `repo/modelos/almacen`, descargar el modelo aprobado, probar una petición local, registrar memoria/backend y retirar el modelo de forma reversible. La configuración exacta se definirá después de aprobar el diseño práctico.

> TODO — Prueba de lectura/escritura: leer un archivo ficticio y modificar una copia bajo confirmación; observar logs y diff. Enseñará permisos efectivos y recuperación.

> TODO — Vídeo opcional: guion para que el usuario muestre instalación, consulta y permisos en el sistema real, ocultando rutas o datos sensibles que no quiera compartir.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Seguir comandos de instalación sin revisar origen/versión. | Preferir documentación oficial y fijar versión cuando sea posible. |
| Exponer la API local a toda la red por comodidad. | Mantener loopback y verificar configuración de escucha. |
| Dar acceso real antes de probar lectura básica. | Usar carpeta ficticia, permisos mínimos y acciones reversibles. |
| Dejar pesos enormes dentro del historial Git. | Excluir almacén y confirmar `git status` antes de commit. |

#### 💡 Resumen

La instalación debe ser reproducible, acotada y reversible. Primero se comprueba inferencia sin herramientas; después se añade acceso controlado y se observa el efecto real.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [APIs y credenciales](Uso-de-IA-y-agentes#31-terminal-archivos-apis-y-credenciales) | Explica la llamada al servidor local y los límites de acceso. |
| [Privacidad e inyección](Evaluacion-y-automatizacion#82-privacidad-inyección-de-instrucciones-y-permisos) | Añade pruebas de contenido hostil y permisos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ollama API introduction](https://github.com/ollama/ollama/blob/main/docs/api/introduction.mdx) | Base local de API y diferencias con cloud. |
| [Ollama FAQ](https://github.com/ollama/ollama/blob/main/docs/faq.mdx) | Contexto, almacenamiento y variables del runtime. |
| [Qwen3.5-4B model card](https://huggingface.co/Qwen/Qwen3.5-4B) | Artefactos, licencia y configuración del modelo. |

### 6.3. Programación y vida cotidiana con el agente local

El agente local y Codex deben recibir tareas comparables, no necesariamente idénticas en herramientas o acceso. Se usa el mismo corpus ficticio, instrucciones base y rúbrica cuando sea posible; cualquier diferencia de entorno se registra para no atribuirla al modelo sin evidencia.

#### Escenarios

- **Programación:** explorar un proyecto pequeño, reproducir un fallo y proponer un cambio acotado. Se compara diff, pruebas y revisión humana.
- **Uso cotidiano:** sintetizar notas o un CSV ficticio. Se comprueban cifras, citas internas y elementos desconocidos.

El agente local puede ejecutar más lentamente, dar respuestas menos fiables o fallar en llamadas estructuradas. Esos resultados son parte del aprendizaje: se registran intervenciones, reintentos, herramientas y fallos, sin ocultarlos.

> TODO — Dos escenarios reproducibles: preparar repositorio de práctica y conjunto de datos ficticios con rúbrica común para Codex y agente local. Mostrará resultados comparables y diferencias de acceso.

> TODO — Registro de ejecución: guardar tiempo, recursos, acciones, intervención y fallos para alimentar la evaluación del apartado 8 y el Trabajo Final.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Usar tarea distinta en cada sistema. | Conservar el mismo objetivo, entrada y criterios; documentar diferencias inevitables. |
| Declarar ganador por una salida atractiva. | Aplicar rúbrica y verificación independiente a todos los casos. |
| Omitir reintentos e intervención humana. | Contabilizar acciones manuales y rondas hasta el resultado. |
| Confundir privacidad local con rendimiento o calidad. | Medir esas dimensiones por separado. |

#### 💡 Resumen

La comparación compartida requiere entradas, criterios y condiciones documentadas. Calidad, tiempo, recursos, acceso e intervención son dimensiones distintas.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Codex en tarea cotidiana](#53-codex-en-una-tarea-cotidiana-documentada) | Define el lado Codex de los casos compartidos. |
| [Evaluación del sistema](Evaluacion-y-automatizacion#81-calidad-tiempo-coste-y-uso-de-recursos) | Reúne mediciones y criterios comparativos. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ollama: tool support](https://ollama.com/blog/tool-support) | Interfaz de tool calling en aplicaciones Ollama; la ejecución depende del cliente. |
| [OpenAI Codex](https://developers.openai.com/learn/codex) | Producto y opciones de Codex a verificar en la versión usada. |

### 💡 Ideas clave

- El modelo local, runtime y agente son piezas distintas con permisos propios.
- Un modelo compartido permite que todos los arneses prueben la misma base y comparen cambios del sistema.
- La evaluación debe registrar diferencias de acceso, rendimiento e intervención humana.

---

## 🧭 Navegación

- ⬅️ [Uso de IA y agentes](Uso-de-IA-y-agentes)
- ➡️ [Decisión, automatización y evaluación](Evaluacion-y-automatizacion)
- 🏠 [Inicio de esta wiki](Home)
