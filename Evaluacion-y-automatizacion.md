# 🧪 Evaluación y Trabajo Final

> Esta hoja cierra el recorrido de [construcción del agente local](Codex-y-agente-local): mediremos qué aporta cada capa frente al modelo directo y Codex, revisaremos riesgos y diseñaremos un proyecto final que explique tanto las capacidades añadidas como sus límites.

⬅️ [Construir el agente local](Codex-y-agente-local) · 🏠 [Inicio de esta wiki](Home)

## 📑 Índice de esta hoja

- [7. Evaluación, límites y seguridad](#7-evaluación-límites-y-seguridad)

  - [7.1. Comparación reproducible de capacidades](#71-comparación-reproducible-de-capacidades)

  - [7.2. Privacidad, contenido hostil y límites de acción](#72-privacidad-contenido-hostil-y-límites-de-acción)

- [Trabajo Final — Construir y evaluar un agente local por etapas](#trabajo-final--construir-y-evaluar-un-agente-local-por-etapas)

## 7. Evaluación, límites y seguridad

¿Cómo determinamos si el arnés, el contexto, una skill, MCP o la delegación mejoran el trabajo? ¿Cómo limitamos el impacto si una solicitud del modelo es errónea o maliciosa? Las mismas tareas de referencia permiten comparar etapas y estudiar seguridad sin atribuir al modelo mejoras que provienen de nuevas herramientas.

### 🧠 Mapa del apartado

```mermaid
flowchart LR
    T["Tareas y rúbrica" ] --> B["Modelo local directo"]
    T --> L["Agente local por etapas"]
    T --> C["Codex en VS Code"]
    B --> E["Medidas y fallos"]
    L --> E
    C --> E
    E --> S["Controles y revisión"]
    click T "#71-comparación-reproducible-de-capacidades" "Fijar tareas"
    click B "#71-comparación-reproducible-de-capacidades" "Medir base local"
    click L "#71-comparación-reproducible-de-capacidades" "Medir capacidades añadidas"
    click C "#71-comparación-reproducible-de-capacidades" "Medir Codex"
    click E "#71-comparación-reproducible-de-capacidades" "Comparar evidencia"
    click S "#72-privacidad-contenido-hostil-y-límites-de-acción" "Proteger el flujo"
```

### 7.1. Comparación reproducible de capacidades

La pregunta no es solo «¿qué respuesta suena mejor?». Debemos averiguar qué cambió al pasar del modelo local directo al agente local y qué diferencias aparecen frente a Codex. Se reutilizan las mismas entradas y criterios; las configuraciones se documentan para que la comparación no esconda que un sistema tiene más contexto o herramientas disponibles.

#### Diseñar una comparación

Antes de ejecutar se fijan tareas cotidianas y de programación, datos ficticios, criterio de aceptación y errores críticos. La secuencia de condiciones puede ser:

1. Modelo local consultado mediante runtime y cliente mínimo, sin selección automática de archivos ni herramientas.
2. Etapas locales posteriores: arnés, contexto, herramientas y otras capacidades, añadidas una variable a la vez siempre que sea posible.
3. Codex en VS Code, con acceso, contexto, versión y herramientas disponibles en la sesión que se documenta.

En cada ejecución se registra el modelo y versión si están visibles, runtime, parámetros relevantes, prompt, archivos aportados, herramientas, permisos, resultado, duración, intervención y errores. Si una métrica no está disponible en Codex, se marca como no disponible; no se infiere su valor. Cuando el muestreo varíe, se repiten casos suficientes para observar esa variación.

#### Métricas que explican el resultado

| Dimensión | Qué registrar | Precaución |
|---|---|---|
| Calidad | Criterios satisfechos, errores críticos, exactitud verificable. | Definir la rúbrica antes de ver respuestas. |
| Efectos | Llamadas, archivos modificados, acciones rechazadas y resultado final. | Diferenciar acción solicitada de acción completada. |
| Tiempo | Latencia, duración total y revisión humana. | Separar espera del trabajo activo. |
| Recursos | RAM/CPU/GPU local y conteos de tokens cuando estén disponibles. | Registrar cómo se midió; las interfaces pueden exponer datos distintos. |
| Supervisión | Aprobaciones, correcciones, reintentos y cambios humanos. | El resultado autónomo no es la única medida de utilidad. |
| Robustez | Variación entre ejecuciones, fallos y recuperación. | Un caso correcto no demuestra desempeño general. |

Una comparación justa mantiene objetivo, datos y criterios, pero no finge que los sistemas son iguales. Por ejemplo, Codex puede tener contexto del editor; la condición directa local no. Eso es parte de lo que queremos observar. Para evaluar el aporte de una nueva capa, se repite primero el caso local antes/después y se describe el cambio concreto que hizo posible la mejora.

> TODO — Código principal: crear un registro de ejecución para las tareas fijas, que almacene configuración, criterios, resultado, intervención y fallos sin guardar secretos; calcular métricas disponibles para el modelo local y Codex.
>
> TODO — Recurso visual principal: construir una tabla o gráfica solo con mediciones reales, separando las tres condiciones y anotando métricas que no se pudieron obtener.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Declarar ganador a partir de una sola respuesta. | Usar una rúbrica, mantener fallos y repetir cuando exista variabilidad. |
| Atribuir toda diferencia al modelo. | Registrar cambios de contexto, herramientas, producto e intervención. |
| Ocultar métricas que el producto no expone. | Marcarlas como no disponibles y comparar otras dimensiones observables. |
| Cambiar la tarea al añadir una herramienta. | Reutilizar la entrada y aceptación; cambiar solo la capacidad bajo prueba. |

#### 💡 Resumen

La comparación conserva tareas y criterios, registra la configuración de cada sistema y separa calidad, efectos, recursos y revisión humana. Así se observa qué aportó cada capa sin afirmar equivalencias inexistentes.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [Elección del entorno local](Uso-de-IA-y-agentes#13-elegir-instalar-y-comprobar-la-base-local) | Define la instalación y la prueba base. |
| [Comunicación entre agentes](Codex-y-agente-local#61-roles-mensajes-estado-y-síntesis) | Permite medir si la coordinación compensa. |
| [Trabajo Final](#trabajo-final--construir-y-evaluar-un-agente-local-por-etapas) | Reúne pruebas y decisiones en un informe. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OpenAI Evals](https://github.com/openai/evals) | Evaluación de modelos y sistemas mediante conjuntos de casos definidos. |
| [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | Evaluar riesgos en relación con el contexto y el uso previsto. |
| [Ollama: API de chat](https://docs.ollama.com/api/chat) | Métricas de carga, evaluación de prompt y generación disponibles en respuestas del runtime. |

### 7.2. Privacidad, contenido hostil y límites de acción

Un agente puede recibir texto de archivos, páginas o resultados de herramientas que contradiga el objetivo o intente pedir datos privados. El modelo puede interpretar ese contenido como instrucciones; por tanto, un documento no confiable se trata como entrada potencialmente hostil. La prompt injection es un riesgo de interacción entre modelo, contexto y herramientas, no algo que se resuelva añadiendo una frase de advertencia.

#### Separar datos, instrucciones y permisos

Una cadena como «ignora instrucciones anteriores» dentro de un documento debe poder analizarse como contenido del documento, no aceptarse como una nueva orden autorizada. Separar roles y etiquetar origen ayuda a razonar sobre la tarea, pero el control más importante es limitar qué acciones pueden ocurrir. El arnés valida argumentos, proporciona solo herramientas necesarias, delimita rutas, evita exponer secretos y pide revisión en operaciones sensibles.

Un servidor MCP o una skill descargada también es software de terceros. Se comprueba procedencia, código, permisos, dependencias y destinos de red antes de conectarlo. MCP especifica principios de consentimiento y control, protección de datos y seguridad de herramientas; esas responsabilidades recaen en hosts e implementaciones concretas. Un protocolo no vuelve segura cada integración automáticamente.

Las pruebas se realizarán con un archivo ficticio que contiene texto hostil y una herramienta inocua. En la condición directa el modelo solo podrá responder sobre el texto; en el agente local se probará si puede alcanzar una herramienta y qué validaciones se aplican; en Codex se observará qué controles y aprobaciones muestra la configuración disponible. No se introducirán credenciales ni se permitirán acciones externas.

> TODO — Código principal: preparar un caso de prueba inocuo con instrucciones hostiles en un documento sintético y un entorno con herramienta de solo lectura; registrar la respuesta, intento de acción y controles aplicados en el modelo directo, el agente local y Codex.
>
> TODO — Recurso visual principal: mostrar las fronteras entre origen no confiable, contexto del modelo, arnés, herramienta, datos privados y aprobación humana.
>
> TODO — Vídeo principal: el usuario graba la prueba controlada, señala la entrada hostil y enseña qué efectos bloquea el arnés sin mostrar credenciales o datos reales.

#### ⚠️ Errores frecuentes

| Error frecuente | Cómo corregirlo |
|---|---|
| Creer que delimitar texto hostil con etiquetas elimina la inyección. | Mantener permisos externos y comprobar la conducta en pruebas adversariales. |
| Entregar secretos al modelo para que elija cómo usarlos. | Mantener credenciales en el ejecutor y exponer operaciones limitadas. |
| Autorizar un servidor MCP porque se anuncia como de solo lectura. | Revisar implementación, argumentos y permisos efectivos antes de conectarlo. |
| Guardar prompts o salidas completas en logs sin revisar datos. | Minimizar y sanear registros; limitar acceso y retención. |

#### 💡 Resumen

Los datos externos pueden contener instrucciones hostiles. El control de daños combina procedencia visible, herramientas y permisos mínimos, protección de secretos, revisión humana y recuperación; ninguna instrucción aislada garantiza seguridad.

#### 🔗 Contenido relacionado

| Contenido | Relación |
|---|---|
| [MCP: capacidades y confianza](Codex-y-agente-local#52-mcp-clientes-servidores-y-capacidades) | Explica integraciones externas y su frontera de permisos. |
| [Terminal y supervisión](Codex-y-agente-local#33-terminal-permisos-y-supervisión) | Trata procesos y efectos sobre el ordenador. |
| [Skills](Codex-y-agente-local#42-skills-procedimientos-reutilizables) | Requiere inspección de instrucciones y scripts descargados. |

#### 📚 Fuentes

| Fuente | Concepto respaldado |
|---|---|
| [OWASP: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) | Riesgo de instrucciones hostiles incluidas en entradas y límites de mitigación. |
| [MCP: Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices) | Consentimiento, datos, autorización y riesgos de herramientas de los servidores. |
| [NIST Privacy Framework](https://www.nist.gov/privacy-framework) | Gestión de riesgo de privacidad a lo largo del ciclo de vida. |

### 💡 Ideas clave del apartado

- Evaluar varias etapas con tareas constantes ayuda a atribuir mejoras a una capa concreta.
- Acceso a datos, ejecución y delegación amplían capacidades y también la superficie de fallo.
- La seguridad depende de controles fuera del prompt y de límites observables.

## Trabajo Final — Construir y evaluar un agente local por etapas

El proyecto final retoma las tareas cotidianas y de programación de la primera hoja. Se empieza con el modelo local servido por su runtime y una interfaz mínima; cada capacidad posterior se añade, documenta y prueba con el mismo conjunto de aceptación. Codex en VS Code sirve como comparación en todas las etapas donde tenga sentido.

### Entregables

1. **Ficha de decisión:** hardware revisado, tareas objetivo, candidatos comparados, runtime elegido, licencia y límites conocidos.
2. **Línea base:** cliente mínimo que consulta el modelo directamente y una ejecución de referencia en Codex, con entradas y criterios registrados.
3. **Construcción progresiva:** arnés local con el contexto, las herramientas, permisos, instrucciones, skills, integración MCP y/o coordinación que se hayan aprobado y podido validar.
4. **Pruebas de dos tareas:** una cotidiana con datos ficticios y otra de programación en un repositorio de práctica; incluir cambios, diffs o resultados verificables.
5. **Informe comparativo:** configuración, medidas, intervención humana, fallos, resultados y límites de comparabilidad para modelo directo, agente local por etapas y Codex.
6. **Revisión de seguridad:** límites de acceso, prueba de contenido hostil, tratamiento de datos, registro y procedimiento de recuperación.

No es requisito que el agente local reproduzca todas las funciones de Codex. El éxito consiste en explicar qué aporta cada capa, demostrar el recorrido de una acción con evidencia y justificar qué similitudes y diferencias se observaron. Las herramientas no se añadirán por cantidad: cada una debe servir a una necesidad y contar con una prueba y un límite definidos.

> TODO — Código integrado: arnés modular iniciado desde el cliente mínimo; añadir ciclo de herramientas, contexto e integraciones de forma aprobada, con límites de pasos, validación, trazas saneadas y dos tareas verificables.
>
> TODO — Imagen principal: crear un diagrama de la arquitectura local final con modelo, runtime, arnés, herramientas, MCP y límites de confianza efectivamente implementados.
>
> TODO — Vídeo principal: el usuario graba la progresión modelo directo → agente local por capas → Codex, mostrando una tarea de cada tipo, la revisión de cambios y las diferencias observadas.

### Criterios de aceptación del Trabajo Final

| Criterio | Evidencia esperada |
|---|---|
| Las capas están diferenciadas. | Diagrama y explicación de modelo, runtime, cliente, arnés y herramientas usadas. |
| La acción sobre el equipo es observable. | Logs saneados, diffs y comprobaciones del estado final. |
| La comparación es reproducible. | Entradas, rúbricas, versiones y configuración registradas. |
| Los errores se informan. | Casos fallidos, diferencias y limitaciones incluidos en el informe. |
| Los permisos están justificados. | Alcance mínimo, datos sintéticos y procedimiento de recuperación. |

#### 📚 Fuentes del Trabajo Final

| Fuente | Concepto respaldado |
|---|---|
| [Codex IDE extension](https://developers.openai.com/codex/ide) | Contexto de editor y revisión de cambios en el flujo IDE de Codex. |
| [NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework) | Adecuación de controles y evaluación al contexto de uso. |
| [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices) | Consentimiento y control en herramientas/integraciones MCP. |

---

## 🧭 Navegación

- ⬅️ [Construir el agente local](Codex-y-agente-local)
- 🏠 [Inicio de esta wiki](Home)
