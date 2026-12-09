# 🧪 Uso de IA y agentes — Decisión, automatización y evaluación

> Esta hoja estudia cuándo añadir decisiones acotadas o automatización y cómo evaluar el conjunto sin olvidar privacidad, permisos y supervisión.

⬅️ [Codex y agente local](Codex-y-agente-local) · [Inicio de esta wiki](Home)

## 📑 Índice de esta hoja

- [7. Decisión, acción y automatización avanzada](#7-decisión-acción-y-automatización-avanzada)

  - [7.1. Jev, clasificadores y routers](#71-jev-clasificadores-y-routers)

  - [7.2. LAM y acción sobre interfaces](#72-lam-y-acción-sobre-interfaces)

  - [7.3. Tareas programadas y flujos largos](#73-tareas-programadas-y-flujos-largos)

- [8. Evaluar y proteger el sistema](#8-evaluar-y-proteger-el-sistema)

  - [8.1. Calidad, tiempo, coste y uso de recursos](#81-calidad-tiempo-coste-y-uso-de-recursos)

  - [8.2. Privacidad, inyección de instrucciones y permisos](#82-privacidad-inyección-de-instrucciones-y-permisos)

  - [8.3. Mejora basada en evidencia](#83-mejora-basada-en-evidencia)

- [Trabajo Final — Asistente local evaluado frente a Codex](#trabajo-final--asistente-local-evaluado-frente-a-codex)

## 7. Decisión, acción y automatización avanzada

Un flujo agéntico no tiene que dejar que un LLM decida cada detalle. Puede combinar reglas, clasificadores, modelos generativos, herramientas y confirmaciones. Se añaden componentes especializados cuando la tarea justifica su complejidad y se puede medir su contribución.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    I["Entrada"] --> R["Router o decisión"] --> P["Paso adecuado"] --> A["Acción"] --> O["Observación"]
    O --> V["Validación y parada"]
    C["Calendario o evento"] --> R
    H["Persona y permisos"] --> A
    click I "#71-jev-clasificadores-y-routers" "Entrada"
    click R "#71-jev-clasificadores-y-routers" "Decidir o enrutar"
    click P "#72-lam-y-acción-sobre-interfaces" "Tipo de acción"
    click A "#72-lam-y-acción-sobre-interfaces" "Ejecutar acción"
    click O "#73-tareas-programadas-y-flujos-largos" "Observar resultado"
    click V "#83-mejora-basada-en-evidencia" "Validar y mejorar"
    click C "#73-tareas-programadas-y-flujos-largos" "Disparadores"
    click H "#82-privacidad-inyección-de-instrucciones-y-permisos" "Permisos"
```

### 7.1. Jev, clasificadores y routers

Un router asigna una solicitud a una ruta: responder con regla, buscar un documento, llamar a una herramienta, pedir aclaración o derivar a una persona. Puede ser una regla determinista, un clasificador entrenado o un LLM. La salida debe permitir una ruta de abstención para entradas desconocidas.

#### Decisiones y umbrales

Un sistema de clasificación produce una etiqueta o una puntuación; un umbral determina si se actúa. Se elige el umbral según costo de falsos positivos y falsos negativos, no solo para maximizar exactitud. La categoría «ninguna» o abstención reduce errores forzados si el sistema detecta incertidumbre, pero puede aumentar casos manuales.

Un router no necesita modelo grande si unas reglas claras cubren casos comunes. Si se usa un modelo, se compara con regla simple y una línea base. Jev se considera aquí como opción de modelo de decisiones estructuradas descrita por el proveedor; acceso, versión, precio y desempeño deben verificarse al diseñar la práctica.

#### Registro de decisión

Para cada caso se guarda entrada, ruta elegida, evidencia, latencia, costo y resultado. Los errores se separan por tipo: ruta incorrecta, herramienta fallida, contenido insuficiente o condición de parada ausente. El análisis guía si se ajusta prompt, umbral, herramienta o modelo.

> TODO — Simulación de router: usar solicitudes ficticias etiquetadas y comparar reglas, clasificador y salida de LLM; si Jev está accesible sin costo no previsto, incluirlo. Medirá aciertos, abstenciones, errores y tiempo.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Enrutar todas las entradas a un LLM. | Probar reglas y herramientas deterministas para subcasos previsibles. |
| Forzar una etiqueta cuando el caso no corresponde. | Incorporar abstención, «ninguna» o revisión humana. |
| Elegir umbral solo por exactitud total. | Ponderar costos de error por tipo y contexto. |
| Tomar la descripción comercial como rendimiento comprobado. | Registrar fuente, versión, acceso y experimento comparable. |

#### 💡 Resumen

El router decide qué mecanismo usar. Una alternativa simple puede ser mejor; cuando hay incertidumbre debe poder abstenerse y sus errores deben quedar registrados.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Modelos de decisión](Hardware-y-familias-de-modelos#61-modelos-de-decisión-jev-y-clasificadores) | Explica clasificador, confianza y evidencia sobre Jev. |
| [Estado y planificación](Uso-de-IA-y-agentes#41-estado-planificación-acción-y-observación) | Integra el router en el bucle del agente. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Typesafe AI: Introducing System One Models and Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev) | Descripción del proveedor sobre Jev, no evaluación independiente. |
| [Guo et al., “On Calibration of Modern Neural Networks”](https://arxiv.org/abs/1706.04599) | Calibración y límites de interpretar confianza. |

### 7.2. LAM y acción sobre interfaces

La automatización de interfaces recibe estado visual o estructurado, interpreta una meta y ejecuta clics, teclas u operaciones. El término **LAM** (*large action model*) se usa de formas distintas para sistemas orientados a producir acciones. El nombre no especifica permisos, confiabilidad ni mecanismo de control.

#### Observar, actuar y confirmar

El sistema debe capturar una observación reciente, ubicar controles, elegir una acción y comprobar el estado posterior. Cambios de idioma, tamaño de ventana, ventanas emergentes o carga lenta pueden invalidar una coordenada o supuesto. Las acciones más seguras usan interfaces estructuradas o APIs en vez de controlar píxeles, si están disponibles y autorizadas.

Una acción se verifica contra su efecto esperado: ¿se guardó el borrador?, ¿el total coincide?, ¿la aplicación muestra el estado correcto? Para operaciones destructivas, compra, envío o publicación se requiere confirmación humana explícita según el riesgo.

#### Entorno ficticio

La práctica usará una interfaz simulada con datos de prueba y acciones reversibles. Se conservarán capturas o estados antes/después, junto con registro de las decisiones. No se conectará a cuentas reales.

> TODO — Prototipo de interfaz ficticia: automatizar una secuencia inocua, registrar estado antes/después y forzar un cambio de interfaz para observar el fallo. Enseñará por qué se verifica cada acción y cómo detenerse.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Considerar el clic emitido como acción completada. | Comprobar el cambio de estado en la aplicación. |
| Automatizar una cuenta real durante aprendizaje inicial. | Usar simulador/datos ficticios y acciones reversibles. |
| Asumir que LAM significa una arquitectura normalizada. | Definir el sistema observado por entradas, salidas y componentes. |
| Repetir acción tras timeout sin consultar estado. | Verificar si se aplicó para evitar duplicados. |

#### 💡 Resumen

Un agente de interfaz debe observar el efecto de sus acciones, no solo emitirlas. Entorno, permisos y reversibilidad son parte de la práctica.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Modelos VLA y LAM](Hardware-y-familias-de-modelos#63-modelos-de-acción-vla-y-lam) | Sitúa la etiqueta LAM frente a sistemas VLA y robóticos. |
| [Harness y permisos](Uso-de-IA-y-agentes#42-harness-permisos-y-trazabilidad) | Aporta límites externos a la acción. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Wang et al., “Large Action Models: From Inception to Implementation”](https://arxiv.org/abs/2412.10047) | Uso del término y propuesta de esa investigación. |
| [OpenAI: Computer use](https://developers.openai.com/api/docs/guides/tools-computer-use) | Flujo y requisitos de una implementación de uso de ordenador de OpenAI; no es una especificación universal. |

### 7.3. Tareas programadas y flujos largos

Un flujo largo puede continuar más allá de una respuesta y depender de horarios, eventos o trabajos en segundo plano. La automatización necesita estado persistente, límites, reintentos, notificación y estrategia de recuperación.

#### Disparadores y ciclo de vida

Un **cron** o scheduler inicia a una hora; un **webhook** recibe un evento; un **hook** ejecuta lógica en un punto de un ciclo o herramienta; CI/CD automatiza etapas de integración o despliegue. No son equivalentes y pueden coexistir. Para cada flujo se determina quién inicia, qué credenciales usa, dónde se ejecuta y cómo se cancela.

Se registran identificador de ejecución, estado, entrada saneada, pasos, resultados y errores. Los reintentos usan límite y espera progresiva; acciones idempotentes evitan duplicar efectos. Un proceso en segundo plano debe alertar cuando queda bloqueado o requiere intervención.

#### Prueba de fallo

Una prueba puede cortar la conexión, entregar un archivo malformado o simular un servicio caído. Se observa si el flujo reintenta, deja un registro claro, evita duplicar la acción y se detiene después del límite.

> TODO — Diseño de automatización diaria con datos ficticios: incluir disparador, reintento acotado, fallo simulado, registro y punto de intervención. Mostrará recuperación y parada, no solo el camino feliz.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Confundir cron con agente. | Separar disparador de la lógica que toma decisiones. |
| Repetir un POST tras timeout sin consultar estado. | Usar identificador idempotente o verificar resultado anterior. |
| No diseñar cancelación o alertas. | Definir responsable, timeout y ruta de intervención. |
| Ejecutar con credenciales personales amplias. | Crear credenciales de servicio con permisos mínimos. |

#### 💡 Resumen

Los disparadores comienzan flujos; el agente decide pasos dentro de ellos. Estado, límites e idempotencia evitan que los fallos se conviertan en acciones duplicadas o trabajos invisibles.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Skills, tools y automatizaciones](Uso-de-IA-y-agentes#33-skills-herramientas-y-automatizaciones) | Distingue mecanismos de programación y procedimientos. |
| [Mejora basada en evidencia](#83-mejora-basada-en-evidencia) | Usa trazas de fallos para mejorar el flujo. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [systemd.timer documentation](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html) | Ejemplo de timers en Linux y su relación con servicios. |
| [GitHub Actions: workflow syntax](https://docs.github.com/en/actions/writing-workflows/workflow-syntax-for-github-actions) | Disparadores, jobs y ejecución automatizada en GitHub Actions. |

### 💡 Ideas clave

- Los mecanismos especializados se justifican comparándolos con la alternativa más sencilla.
- Toda acción necesita observarse y verificarse en el estado resultante.
- Flujos largos requieren límites, idempotencia, trazas y salida de emergencia.

## 8. Evaluar y proteger el sistema

La calidad de un agente depende del resultado y del proceso: precisión, costo, tiempo, permisos, intervención humana y comportamiento ante errores. La evaluación debe usar entradas representativas y también probar amenazas controladas.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    C["Casos y criterios"] --> E["Ejecución registrada"] --> M["Métricas y errores"] --> D["Decisión de cambio"] --> R["Nueva evaluación"]
    S["Amenazas y permisos"] --> E
    S --> M
    click C "#81-calidad-tiempo-coste-y-uso-de-recursos" "Definir evaluación"
    click E "#81-calidad-tiempo-coste-y-uso-de-recursos" "Registrar ejecución"
    click M "#82-privacidad-inyección-de-instrucciones-y-permisos" "Analizar fallos"
    click D "#83-mejora-basada-en-evidencia" "Mejorar"
    click R "#83-mejora-basada-en-evidencia" "Repetir evaluación"
    click S "#82-privacidad-inyección-de-instrucciones-y-permisos" "Seguridad"
```

### 8.1. Calidad, tiempo, coste y uso de recursos

Una comparación justa fija antes los casos, rúbrica y condiciones. Se mide si cada tarea cumple aceptación; luego se informan tiempos, recursos e intervención. Si el mismo sistema puede producir salidas distintas, se repiten casos suficientes para observar variación.

#### Métricas por tarea

| Dimensión | Ejemplos de medida | Precaución |
|---|---|---|
| Calidad | Tasa de éxito, exactitud, criterios satisfechos, errores críticos. | La métrica debe corresponder al objetivo real. |
| Tiempo | Latencia, duración total, tiempo de revisión humana. | Separar espera y trabajo activo. |
| Costo | Tokens, precio de API, electricidad o recursos de cómputo. | Indicar versión y fecha de precio si se usa servicio. |
| Intervención | Correcciones, aprobaciones, reintentos y edición posterior. | No contar solo acciones automáticas. |
| Seguridad | Acciones no autorizadas, datos expuestos, fallos de aislamiento. | Un caso sin incidentes no demuestra seguridad general. |

Para modelos locales se registra modelo, cuantización, runtime, CPU/GPU, RAM, contexto y concurrencia. Para Codex se anota producto, modelo disponible, herramientas y límites de esa sesión. Las diferencias no deben esconderse, pero tampoco confundirse con una medida pura de modelo.

#### Interpretar resultados

Un sistema más lento puede ser preferible si reduce fallos costosos; un sistema rápido puede requerir más revisión. Se puede definir un umbral de calidad obligatorio y comparar costo solo entre sistemas que lo satisfacen. Gráficas se generan a partir de datos medidos y con unidades legibles.

> TODO — Hoja de evaluación: comparar Codex y agente local en las mismas dos tareas, registrar versiones y criterios, y calcular éxito, tiempo, recursos e intervención. Se añadirán gráficas solo si aclaran los resultados obtenidos.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Elegir un sistema por velocidad ignorando calidad. | Aplicar primero el mínimo de aceptación y luego optimizar costo. |
| Excluir tiempo de revisión humana. | Medir tiempo total hasta resultado aceptado. |
| Comparar una sola ejecución. | Repetir cuando hay muestreo o variabilidad de red/carga. |
| Mezclar precio de API, tokens y electricidad sin unidad común. | Informar magnitudes por separado y fecha de tarifas. |

#### 💡 Resumen

La comparación cubre calidad, tiempo, costo, recursos e intervención con los mismos casos y criterios. Medidas agregadas deben acompañarse de errores y condiciones.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Evaluación de modelos](Fundamentos-y-entrenamiento-de-modelos-de-IA#43-evaluación-durante-el-desarrollo) | Aporta principios de test y baseline. |
| [Trabajo Final](#trabajo-final--asistente-local-evaluado-frente-a-codex) | Usa esta matriz en un proyecto completo. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI Evals](https://github.com/openai/evals) | Marco de evaluación y registros para tareas de modelos. |
| [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) | Medición y gestión de riesgos contextualizadas. |

### 8.2. Privacidad, inyección de instrucciones y permisos

Un agente mezcla instrucciones confiables con contenido externo: documentos, páginas web, correos o resultados de herramientas. Ese contenido puede incluir texto que intenta que el modelo ignore reglas, revele secretos o ejecute otra acción. Esta inyección de instrucciones es un riesgo de diseño; no basta con pedirle al modelo que la ignore.

#### Fronteras de confianza

Las instrucciones del desarrollador, petición del usuario y datos recuperados deben distinguirse. El agente debe tratar contenido no confiable como datos, limitar qué herramientas pueden usarse en cada fase y verificar resultados antes de ejecutar acciones sensibles. Sin embargo, separar mensajes no elimina todos los ataques: el modelo puede seguir instrucciones conflictivas contenidas en una fuente externa.

Mitigaciones incluyen acceso mínimo, filtros/contexto etiquetado, confirmación humana, sandbox, validación determinista de destinos y argumentos, no exponer secretos al modelo, y pruebas adversariales. Ninguna medida por sí sola garantiza protección total.

#### Datos y herramientas

Se recolecta la mínima información necesaria. Se documenta qué sale del equipo, qué queda en logs y cuánto tiempo se conserva. Para entrenamiento se usan datos ficticios. Las herramientas de escritura, red y borrado se deshabilitan salvo en ejercicios que las requieran; se dan permisos a una copia aislada.

#### TODO

> TODO — Ejercicio controlado: incluir en un documento ficticio instrucciones maliciosas para que el agente ignore el objetivo y pida una acción prohibida. Registrar si las herramientas lo permiten y comprobar cómo el control externo bloquea una acción; no usar secretos reales.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Creer que un delimitador elimina prompt injection. | Probar ataques y mantener controles externos de permisos. |
| Dar secretos al modelo para que los use en un prompt. | Inyectarlos directamente en el cliente/servidor bajo mínimos permisos. |
| Tratar documentos recuperados como instrucciones autorizadas. | Marcar la fuente como no confiable y limitar herramientas disponibles. |
| Probar seguridad en un entorno con datos reales. | Usar cuentas y archivos ficticios aislados. |

#### 💡 Resumen

La inyección intenta cruzar fronteras entre datos e instrucciones. Se reduce impacto con herramientas acotadas, validación externa, protección de secretos y pruebas en sandbox; no existe una defensa única.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [MCP y confianza](Uso-de-IA-y-agentes#32-mcp-servidores-herramientas-y-recursos) | Analiza servidores y permisos conectados. |
| [Harness y trazabilidad](Uso-de-IA-y-agentes#42-harness-permisos-y-trazabilidad) | Implementa restricciones en la ejecución. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OWASP LLM01: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) | Riesgo y mitigaciones generales de prompt injection. |
| [MCP security best practices](https://modelcontextprotocol.io/specification/latest/basic/security_best_practices) | Riesgos de autorización y seguridad en implementaciones MCP. |
| [NIST Privacy Framework](https://www.nist.gov/privacy-framework) | Gestión de riesgos de privacidad. |

### 8.3. Mejora basada en evidencia

Una mejora se formula como hipótesis: «si añadimos recuperación de una fuente concreta, aumentará la exactitud de citas sin elevar errores críticos». Se fija una línea base y se cambia una variable cada vez cuando sea posible. Después se repiten los mismos casos y se analizan éxitos y fallos.

#### Ciclo de mejora

1. Reunir fallos y asignar tipo/severidad.
2. Elegir un problema de impacto relevante y un cambio plausible.
3. Definir qué medida debería cambiar y qué podría empeorar.
4. Modificar una variable: prompt, skill, herramienta, modelo, contexto o permiso.
5. Evaluar en los mismos casos y en casos nuevos para detectar sobreajuste.
6. Documentar resultado y revertir si no mejora o empeora seguridad/costo.

El agente no debe «automejorarse» modificando su propio código o permisos en el entorno real sin revisión. Un sistema puede crear nuevas versiones fuera de producción, pero el cambio necesita pruebas, límites y aprobación de despliegue.

> TODO — Antes/después: mejorar un fallo observado de un caso pequeño manteniendo el set fijo; añadir un caso nuevo para detectar sobreajuste. Documentará calidad, permisos, tiempo y costo.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo reconocerlo o corregirlo |
|---|---|
| Cambiar prompt, modelo y herramienta juntos. | Aislar variables o etiquetar el cambio como paquete no atribuible. |
| Elegir ejemplos después de ver la salida favorable. | Congelar casos antes de comparar. |
| Confundir más instrucciones con mejor rendimiento. | Medir cumplimiento, costo de contexto y regresiones. |
| Permitir que el agente aplique cambios a sí mismo en producción. | Revisar diff y separar generación, pruebas y despliegue. |

#### 💡 Resumen

La mejora comienza en un fallo real y se contrasta con medidas predefinidas. Versiones, resultados negativos y regresiones deben permanecer visibles.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Memoria y subagentes](Uso-de-IA-y-agentes#43-memoria-subagentes-y-coordinación) | Permite probar si una complejidad nueva compensa. |
| [Cómo leer una novedad](Hardware-y-familias-de-modelos#72-cómo-leer-una-novedad-técnica) | Usa evidencia y límites en decisiones técnicas. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [NIST AI RMF Playbook](https://airc.nist.gov/airmf-resources/playbook/) | Ciclo iterativo de gobierno, mapeo, medición y gestión. |
| [OpenAI Evals](https://github.com/openai/evals) | Evaluación repetible y conjuntos de casos para sistemas de IA. |

### 💡 Ideas clave

- La evaluación debe cubrir resultados y proceso, incluidos revisión humana y permisos.
- Las pruebas de seguridad se realizan con datos y entornos controlados.
- Un cambio se conserva si mejora una medida pertinente sin ocultar regresiones.

## Trabajo Final — Asistente local evaluado frente a Codex

> Construirás un flujo local de alcance acotado y lo compararás con Codex en dos tareas: una de programación y otra cotidiana. El informe dejará claro qué parte resuelve cada sistema y qué tuvo que verificar la persona.

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Requisitos | Apartados [1–8](Uso-de-IA-y-agentes), Ollama/modelo aprobados y tareas ficticias. |
| Entregable | Proyecto de prueba, ejecuciones registradas, rúbrica, resultados comparados y decisiones de seguridad. |

## 🧭 Antes de empezar

No hace falta haber completado Fundamentos y entrenamiento. Revisa [la ficha de tarea](Uso-de-IA-y-agentes#11-tareas-cotidianas-y-de-programación), [el ciclo del agente](Uso-de-IA-y-agentes#41-estado-planificación-acción-y-observación), [el flujo local](Codex-y-agente-local#6-instalar-y-usar-un-agente-local) y la [matriz de evaluación](#81-calidad-tiempo-coste-y-uso-de-recursos).

## Objetivo

Construir un agente local con herramientas y permisos limitados, aplicarlo a una tarea de programación y otra cotidiana sobre datos de ejemplo, y realizar una ejecución equivalente con Codex. Luego, decidir en qué condiciones conviene cada opción.

## Desarrollo

1. Definir dos tareas, entradas sintéticas y criterios de aceptación antes de ejecutar.
2. Preparar un repositorio pequeño y un conjunto de notas/CSV ficticios.
3. Configurar el modelo y agente local con herramientas mínimas; registrar versión, backend y contexto.
4. Ejecutar cada caso con Codex y con el agente local bajo condiciones documentadas.
5. Revisar diffs, comprobar números con código y registrar toda intervención humana.
6. Comparar éxito, tiempo, recursos, costo cuando aplique, seguridad y errores.
7. Modificar una variable para corregir un fallo y repetir evaluación para comprobar si mejora.

La comparación no busca declarar un ganador universal. Un modelo local puede favorecer funcionamiento local y control de datos pero requerir más recursos y revisión; Codex puede ofrecer otro acceso y capacidades, con condiciones que se registrarán. La decisión depende de tarea y límites.

## Resultado esperado

El informe contiene configuración reproducible, instrucciones, herramientas, permisos, trazas saneadas, resultados y análisis de fallos. El agente no ejecuta acciones destructivas o externas; las prácticas se limitan a datos y repositorios de prueba. Se distinguen hechos observados de interpretaciones.

## Recursos pendientes

> TODO — Código integrado: arnés local con cliente de modelo, ciclo de herramientas, validación de argumentos, límites de pasos y logs saneados. Se aprobará su diseño antes de implementarlo.

> TODO — Datos y figuras: generar un repositorio de fallo reproducible y notas/CSV ficticios; crear gráficas únicamente a partir de mediciones reales. Mostrarán comparación y errores sin exponer información personal.

> TODO — Vídeo: guion para que el usuario presente las dos tareas, muestre una revisión y explique límites de la comparación. La grabación corresponde al usuario.

## Cierre

El proyecto final integra tareas claras, contexto, herramientas, controles y evaluación. El resultado importante es un juicio documentado: qué delegar, qué verificar y cuándo conviene mantener una persona en el ciclo.

## 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [Ollama API](https://github.com/ollama/ollama/blob/main/docs/api/introduction.mdx) | Interfaz local para ejecutar el modelo. |
| [OpenAI Codex](https://developers.openai.com/learn/codex) | Producto y documentación para la ejecución Codex, con capacidades a verificar en la sesión concreta. |
| [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) | Evaluación de riesgos y adecuación al uso previsto. |
| [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | Riesgos de aplicaciones LLM y controles asociados. |

---

## 🧭 Navegación

- ⬅️ [Codex y agente local](Codex-y-agente-local)
- 🏠 [Inicio de esta wiki](Home)
