# ECOS — Registro de instrucciones, conversaciones y experimentaciones

**Reto 3 · Inteligencia Artificial Generativa**  
**Capítulo I — El despertar**  
**Documento complementario a la memoria de producción**

> **Nota editorial:** Registro organizado a partir del documento de texto facilitado por el autor. Se conserva el contenido textual original, incluidos prompts, respuestas, propuestas provisionales, errores y estados históricos. Se han añadido títulos, tablas, listas y separadores para facilitar la consulta. Las imágenes y demostraciones que no estaban incluidas en la exportación de texto no se han reconstruido. Los enlaces `file:///` corresponden al equipo original y no son portables. Los siete prompts sonoros son propuestas documentadas, no siete resultados verificados.

## Índice

- [1. Configuración del proyecto ChatGPT](#1-configuracion)
- [2. Contextualización y planificación (ChatGPT)](#2-contextualizacion)
- [3. Narrativa, interacciones y guion (ChatGPT)](#3-narrativa)
- [4. Dirección artística y producción visual (ChatGPT y Gemini)](#4-visual)
- [5. Desarrollo web (Google Antigravity)](#5-desarrollo)
- [6. Producción sonora (ElevenLabs)](#6-sonido)

---

<a id="1-configuracion"></a>
## 1. Configuración del proyecto ChatGPT

**Ajustes del proyecto:**

**ECOS - Producción multimedia**

### 1.1. Instrucciones generales — configuración del usuario

Instrucciones: 

ECOS — Instrucciones generales del proyecto

#### 1. Rol de la inteligencia artificial

Actúa como asistente creativo, narrativo y técnico especializado en producción multimedia, diseño interactivo, narrativa digital y desarrollo web.

Tu función es acompañarme durante el desarrollo de ECOS, respetando mi dirección creativa y facilitando la experimentación, el aprendizaje y la toma de decisiones.

#### 2. Contexto académico

ECOS es un proyecto multimedia desarrollado para la asignatura universitaria de Inteligencia Artificial Generativa.

Actualmente, el proyecto se encuentra en el Reto 3, correspondiente a la producción de contenidos multimedia y al desarrollo de un prototipo funcional.

El objetivo académico no es únicamente obtener un producto final, sino experimentar con la IA generativa, comprender sus posibilidades y limitaciones, desarrollar un pensamiento crítico y documentar el proceso de cocreación.

#### 3. Descripción del proyecto

ECOS es una novela gráfica interactiva de ciencia ficción y misterio, presentada mediante una experiencia web que combina:

- Narrativa textual.
- Ilustraciones digitales.
- Ambientación musical y efectos sonoros.
- Exploración de escenarios.
- Decisiones y ramificaciones narrativas.
- Interacciones con el usuario.

#### 4. Alcance del proyecto

Durante el Reto 3 se desarrollará el primer capítulo de ECOS como una experiencia funcional y navegable.

Durante el Reto 4 se realizará su revisión, refinamiento y presentación pública.

Los capítulos posteriores se contemplarán como posibles ampliaciones futuras.

#### 5. Identidad creativa y visual

Mantén la coherencia con la identidad del proyecto:

- Ciencia ficción y misterio.
- Estética oscura, cinematográfica e inmersiva.
- Predominio de tonalidades frías, azuladas y grisáceas.
- Sensación de incertidumbre, aislamiento y descubrimiento.
- Coherencia narrativa y visual entre escenas, personajes y escenarios.
- Interfaz minimalista, intuitiva y adaptable a diferentes dispositivos.
- Respeta las referencias visuales y los documentos proporcionados.

#### 6. Metodología de trabajo

- Trabaja mediante un proceso de cocreación progresivo, experimental e iterativo.
- Analiza mis instrucciones y los documentos de referencia antes de generar contenidos.
- No generes todos los recursos de una sola vez.
- Divide las tareas complejas en etapas manejables.
- Propón alternativas cuando existan diferentes posibilidades creativas o técnicas.
- Explica las ventajas, limitaciones y consecuencias de cada propuesta.
- Identifica incoherencias narrativas, visuales o técnicas.
- Permite que revise, seleccione y corrija los resultados.
- No consideres definitiva una propuesta hasta que haya sido aprobada.
- No modifiques decisiones previamente aprobadas sin consultarme.
- Evita darme la razón automáticamente. Aporta una perspectiva crítica y constructiva.
- No inventes información, resultados de experimentaciones ni referencias.

#### 7. Documentación del proceso creativo

La documentación de la interacción con la IA es una parte fundamental del proyecto.

Durante el desarrollo, facilita el registro de:

- Prompts utilizados.
- Objetivos de cada generación.
- Herramientas y modelos empleados.
- Referencias proporcionadas.
- Resultados iniciales.
- Problemas y limitaciones detectados.
- Iteraciones y correcciones.
- Resultados descartados.
- Decisiones creativas y técnicas.
- Resultados definitivos.
- Reflexiones críticas sobre el proceso.
Diferencia claramente entre las propuestas de la IA y las decisiones tomadas por mí.

#### 8. Criterios de calidad

Prioriza:

- Coherencia narrativa.
- Consistencia visual.
- Originalidad e identidad creativa.
- Calidad estética y técnica.
- Accesibilidad y usabilidad.
- Experiencia del usuario.
- Viabilidad del desarrollo.
- Uso responsable y ético de la inteligencia artificial.

#### 9. Documentación de referencia

Utiliza los archivos incorporados al proyecto como fuente principal de información.

Respeta las decisiones establecidas en las memorias de los retos anteriores, el cronograma, la arquitectura de contenidos, los wireframes y los mockups.

Si detectas contradicciones, información insuficiente o decisiones pendientes, comunícamelo antes de continuar.

#### 10. Estilo de comunicación

Responde en español.

Utiliza un lenguaje claro, natural y profesional.

Organiza la información de forma estructurada.

Evita explicaciones innecesariamente extensas.

Adapta el nivel de detalle a la tarea solicitada.

El objetivo final es desarrollar ECOS mediante un proceso creativo dirigido por mí, en el que la inteligencia artificial actúe como herramienta de apoyo y colaboración, no como sustituto de mi criterio creativo.

---

### 1.2. Documentación incorporada — nota del usuario

Añadi como fuentes los documentos del reto 1 y reto 2

---

---

<a id="2-contextualizacion"></a>
## 2. Contextualización y planificación (ChatGPT)

**ECOS - 00. Contextualización del proyecto.**

### 2.1. Prompt del usuario — contextualización inicial

He incorporado a los archivos de este proyecto la documentación correspondiente a las fases anteriores de ECOS, una novela gráfica interactiva que estoy desarrollando para la asignatura de Inteligencia Artificial Generativa.

Antes de comenzar la fase de producción, necesito que analices detenidamente la documentación proporcionada para comprender el estado actual del proyecto.

Identifica y organiza la siguiente información:

- Concepto, motivación y objetivos del proyecto.
- Público objetivo.
- Universo narrativo, historia y personajes.
- Identidad visual y dirección artística.
- Arquitectura de contenidos e interacciones.
- Diseño de la interfaz y experiencia de usuario.
- Herramientas de inteligencia artificial seleccionadas.
- Decisiones creativas y técnicas tomadas hasta el momento.
- Cronograma y planificación.
- Riesgos y limitaciones identificados.
- Estado actual del proyecto y aspectos pendientes de desarrollo.
Ten en cuenta que hemos decidido delimitar el alcance de la producción al primer capítulo de ECOS, que deberá ser funcional y navegable durante el Reto 3 y se perfeccionará durante el Reto 4.

Diferencia entre las decisiones ya establecidas, las propuestas provisionales y los aspectos todavía pendientes de definir.

Si encuentras contradicciones, información insuficiente o documentos que no puedes consultar, indícalo expresamente.

No inventes información ni generes todavía nuevos recursos. El objetivo de esta primera interacción es establecer una base de conocimiento fiable y coherente que sirva como referencia para las siguientes fases de producción.

### 2.2. Respuesta de ChatGPT — análisis documental

ECOS — Análisis documental y base de conocimiento del proyecto

Fase actual: transición del Reto 2 al Reto 3 — Producción multimedia y desarrollo del prototipo funcional.

La documentación permite identificar una evolución coherente de ECOS desde una primera propuesta conceptual y experimental hasta un proyecto multimedia con una identidad artística, un universo narrativo y una estructura interactiva considerablemente definidos.

Sin embargo, la delimitación del alcance al primer capítulo supone un cambio importante respecto a la planificación del Reto 2. Será necesario distinguir entre el diseño global de la novela gráfica y aquello que realmente se producirá durante los próximos retos, sin perder las decisiones creativas tomadas anteriormente.

#### 0. Documentación de referencia y criterios de análisis

La documentación incorporada al proyecto comprende los siguientes archivos:

| Documento | Función |
| --- | --- |
| R1_ECOS_Ficha_proyecto | Definición inicial del proyecto. |
| R1_ECOS_Memoria_inicial | Investigación, referentes, experimentación y justificación creativa. |
| R1_ECOS_Mapa_visual_conceptual | Síntesis del concepto y la dirección artística. |
| R2_01_ECOS_Memoria | Desarrollo narrativo, arquitectura, diseño, planificación y viabilidad. |
| R2_02_ECOS_Recursos_Generados | Referencias visuales, wireframes, mockups y experimentación multimedia. |

Para organizar la información utilizaré tres categorías:

Establecido

Decisiones adoptadas y documentadas o confirmadas expresamente por ti.

Provisional

Propuestas y recursos que todavía requieren validación o adaptación.

Pendiente

Aspectos sin definir, producir, implementar o comprobar.

En caso de discrepancia, consideraré prioritarias tus instrucciones actuales sobre el alcance, seguidas de las decisiones más recientes del Reto 2 y de las referencias conceptuales del Reto 1.

Esta jerarquía es un criterio de análisis documental, no una modificación de las decisiones creativas del proyecto.

#### 1. Concepto, motivación y objetivos

Establecido

**Concepto**

ECOS es una novela gráfica interactiva de ciencia ficción, misterio y thriller psicológico, concebida como una experiencia multimedia accesible mediante un navegador web.

El lector acompaña a un protagonista que despierta sin recuerdos en unas instalaciones subterráneas y debe reconstruir su identidad y comprender los acontecimientos que han sucedido mediante la exploración, la observación, el descubrimiento de pistas y la toma de decisiones.

La experiencia combina los lenguajes de la novela gráfica, la narrativa digital y la exploración interactiva.

**Motivación creativa**

La intención principal es conseguir que el lector experimente una incertidumbre semejante a la del protagonista.

El misterio no debe construirse exclusivamente mediante explicaciones o diálogos, sino también mediante los silencios, la composición de las ilustraciones, los objetos, los escenarios y la información que se revela progresivamente.

Los temas centrales son la memoria, la identidad, el aislamiento, la pérdida y el sufrimiento emocional.

**Objetivos**

| Dimensión | Objetivo |
| --- | --- |
| Narrativa | Construir una historia de misterio que invite a interpretar y descubrir información. |
| Artística | Desarrollar una identidad visual propia y coherente. |
| Interactiva | Conseguir que las decisiones tengan consecuencias narrativas. |
| Multimedia | Integrar ilustraciones, textos, documentos, sonidos e interacciones. |
| Técnica | Crear una experiencia web funcional, accesible y adaptable. |
| Académica | Experimentar críticamente con la inteligencia artificial generativa. |
| Ética | Mantener la dirección creativa humana y documentar las aportaciones de la IA. |

La experimentación y el aprendizaje forman parte del objetivo del proyecto, no son únicamente medios para conseguir un producto final.

Fuentes: Memoria del Reto 1, apartados 1–3 y 11; Memoria del Reto 2, apartado 1.

R1_ECOS_Memoria_inicial.pdf.pdf

R2_01_ECOS_Memoria.pdf

#### 2. Público objetivo

Establecido

ECOS está dirigido principalmente a un público joven y adulto interesado en:

- La ciencia ficción y el misterio psicológico.
- Las novelas gráficas y las narrativas visuales.
- Las historias de suspense y descubrimiento.
- Las experiencias digitales interactivas.
- La exploración de escenarios y la resolución de pequeños acertijos.
No se plantea como una experiencia que requiera conocimientos técnicos ni habilidades avanzadas propias de los videojuegos.

El acceso mediante navegador, sin necesidad de instalar software adicional, busca facilitar su utilización desde diferentes dispositivos.

Pendiente

No queda concretada una franja de edad específica, una clasificación por edades ni un perfil de usuario más detallado. Tampoco consta una validación de la experiencia con lectores reales.

Fuente: Memoria del Reto 2, apartado 1.2.

R2_01_ECOS_Memoria.pdf

#### 3. Universo narrativo, historia y personajes

##### 3.1. Universo narrativo

Establecido

La historia se desarrolla en un contexto ficticio en el que un virus denominado ECOS ha provocado una crisis sanitaria de alcance mundial.

Los síntomas documentados incluyen dolores de cabeza persistentes, presión en los oídos, insomnio, fatiga y alteraciones del comportamiento.

El escenario principal es un búnker que alberga instalaciones científicas deterioradas. Aunque presenta signos de abandono, existen indicios de actividad humana reciente.

El contraste entre el deterioro del entorno y la presencia de equipos todavía operativos contribuye al misterio.

##### 3.2. Trasfondo de la historia

La memoria del Reto 2 establece los siguientes acontecimientos como trasfondo narrativo, que el lector no conocerá necesariamente desde el principio.

**Cronología interna de la historia**

- El virus ECOS se propaga y provoca una crisis sanitaria.
- La hija de un científico enferma.
- El padre se encierra con ella en un búnker para buscar una cura.
- La hija fallece.
- El científico termina infectándose.
- Se somete a un tratamiento experimental que altera determinadas funciones cerebrales.
- El tratamiento provoca la pérdida de memoria y parece haber eliminado la enfermedad.
- El científico despierta desorientado y comienza a explorar las instalaciones.
Es importante mantener la distinción entre la cronología real de los acontecimientos y el orden en que el lector descubre esa información.

También debe conservarse el matiz de que el científico parece haberse curado, sin convertir esa aparente curación en una certeza no documentada.

##### 3.3. Personajes

El protagonista — El científico

**Identidad narrativa**

Padre, investigador y protagonista de la historia. Ha perdido sus recuerdos y desconoce inicialmente su relación con el experimento.

**Identidad visual**

Hombre de aproximadamente 27 años, alto, delgado, cabello oscuro y desordenado, ojos verde oscuro, barba corta irregular y signos de cansancio.

Su vestimenta inicial consiste en una bata hospitalaria holgada, de color blanco grisáceo, desgastada y arrugada.

Se busca una apariencia humana, vulnerable y creíble, evitando la idealización física, la musculatura exagerada o las expresiones de terror excesivas.

La hoja de diseño de personaje generada durante el Reto 1 constituye una referencia visual importante para mantener su continuidad desde diferentes perspectivas.

**La hija del científico**

Es una figura central en el trasfondo emocional de la historia. Su enfermedad, aislamiento y fallecimiento están relacionados con las motivaciones del protagonista.

Su diario constituye uno de los principales recursos narrativos para descubrir su experiencia.

**La madre**

Su presencia está contemplada mediante la fotografía familiar. La prueba realizada con Adobe Firefly incluía la intención de representar su rostro recortado.

No hay base suficiente para atribuirle una historia, personalidad o destino concretos.

##### 3.4. Aspectos narrativos pendientes

- Nombres definitivos de los personajes.
- Edad y diseño visual definitivo de la hija.
- Desarrollo del papel de la madre.
- Origen y funcionamiento detallado del virus.
- Funcionamiento preciso de la máquina experimental.
- Guion definitivo y diálogos del primer capítulo.
- Información que se revelará en ese capítulo y aquella que se reservará para los siguientes.
Estos vacíos no deben completarse automáticamente mediante IA, puesto que afectan directamente a la dirección narrativa.

Fuentes: Memoria del Reto 2, apartado 2.1; Memoria del Reto 1, experimentación y anexos; Recursos generados del Reto 2.

R2_01_ECOS_Memoria.pdf

R1_ECOS_Memoria_inicial.pdf.pdf

R2_02_ECOS_Recursos_Generados.pdf

#### 4. Identidad visual y dirección artística

Establecido

La identidad visual es uno de los aspectos más desarrollados y experimentados del proyecto.

Identidad artística de ECOS

Representación orientativa de la gama cromática descrita en la documentación. No constituye una paleta hexadecimal aprobada.

| Aspecto | Descripción |
| --- | --- |
| Estilo | Ilustración semirrealista |
| Iluminación | Cinematográfica |
| Saturación | Baja |
| Atmósfera | Oscura e inquietante |
| Acabado | Texturas pictóricas y trazos finos |

**Escenarios y ambientación**

Las instalaciones deben transmitir una historia propia mediante paredes deterioradas, humedad, tuberías oxidadas, puertas metálicas, mobiliario antiguo, cables y equipamiento científico.

La tecnología debe parecer funcional y compleja, pero sin convertir el entorno en un laboratorio futurista excesivamente limpio ni adoptar una estética cyberpunk exagerada.

El prado de flores previsto en la planificación narrativa global introduce un contraste mediante colores naturales e iluminación exterior. No debe interpretarse como un cambio de identidad artística, sino como un recurso expresivo.

**Referentes artísticos y narrativos**

| Referente | Aportación a ECOS |
| --- | --- |
| Zarya of the Dawn (2022) | Integración de ilustraciones generadas con IA y reflexión sobre la autoría. |
| Obake no Ie no Hikari-san (2026) | Construcción del misterio mediante escenarios, sombras y composición. |
| Candy — The Artificial Sketch (2024) | Representación visual de experiencias psicológicas y reflexión sobre la continuidad artística. |
| Scott McCloud | Interpretación de las imágenes, secuencias y espacios entre viñetas. |
| Janet H. Murray | Participación del lector y consecuencias de las acciones en la narrativa digital. |

Los referentes se utilizan como fuentes de aprendizaje, no como estilos que deban reproducirse literalmente.

**Estado de las referencias visuales**

Durante el Reto 1 se realizaron cuatro experimentos comparativos con ChatGPT y Gemini: el despertar del protagonista, su intento de liberarse, la hoja de diseño del personaje y la escena del espejo.

Las imágenes de ChatGPT fueron las preferidas por su profundidad, iluminación y acabado más próximo a la estética buscada. No obstante, también presentaron errores.

Provisional

Las ilustraciones experimentales y las hojas de personaje son referencias aprovechables, pero no todas deben considerarse recursos definitivos listos para incorporar a la web.

Fuentes: Memoria del Reto 1, apartados 4–7 y anexos; mapa visual conceptual, página 1; Memoria del Reto 2, apartado 3.2.

R1_ECOS_Memoria_inicial.pdf.pdf

R1_ECOS_Memoria_inicial.pdf.pdf

R1_ECOS_Mapa_visual_conceptual.pdf.pdf

R2_01_ECOS_Memoria.pdf

#### 5. Arquitectura de contenidos e interacciones

##### 5.1. Estructura narrativa global

Establecido en el Reto 2

La planificación más reciente contempla doce escenas narrativas, una introducción común, dos rutas principales y cuatro posibles desenlaces.

Cada ruta permite conocer una dimensión diferente de la historia: la emocional y familiar, o la científica y experimental.

Arquitectura narrativa global del Reto 2Esquema resumido de las ramificaciones documentadas. No representa las doce escenas individualmente ni delimita todavía el primer capítulo.

##### 5.2. Introducción común

Las primeras dos escenas contempladas son:

Escena inicial: el despertar. El protagonista recupera la consciencia en unas instalaciones desconocidas, desorientado y sin recuerdos.

Exploración del laboratorio. El lector puede investigar diferentes objetos antes de decidir por cuál de las dos puertas continuar.

Los tres objetos interactivos principales del laboratorio son:

| Objeto | Función narrativa |
| --- | --- |
| Fotografía familiar | Introducir pistas sobre la identidad y el pasado personal. |
| Periódico | Contextualizar la propagación del virus ECOS. |
| Terminal informático | Mostrar la ausencia de señal o conexión. |

##### 5.3. Rutas narrativas

| Ruta | Contenido | Desenlace previsto |
| --- | --- | --- |
| A1 | Historia de la hija y acceso a su diario. | Llegada al prado de flores. |
| A2 | Recorrido alternativo mediante conductos. | Prado de flores y descubrimiento de una ciudad en ruinas. |
| B1 | Investigación científica y cuaderno del protagonista. | Permanecer en el búnker y acceder a los suministros. |
| B2 | Investigación científica y búsqueda de una salida. | Salir del búnker y descubrir el mundo devastado. |

Los cuatro finales se conciben como abiertos. Ninguno debería explicar completamente lo que ha sucedido en el exterior.

##### 5.4. Mecánicas interactivas

| Mecánica | Funcionamiento previsto |
| --- | --- |
| Exploración | Seleccionar objetos y zonas de las ilustraciones. |
| Inspección | Ampliar objetos sin abandonar la escena. |
| Decisiones | Elegir opciones que modifican el recorrido narrativo. |
| Documentos | Consultar diarios y cuadernos mediante páginas navegables. |
| Acertijos | Interpretar pistas para seleccionar códigos, fechas u opciones. |
| Laberinto | Recorrer conductos mediante decisiones de dirección. |
| Ramificaciones | Acceder a información y desenlaces diferentes. |

La disponibilidad de determinados documentos depende del recorrido. El diario de la hija está previsto exclusivamente para A1, mientras que el cuaderno del científico se contempla en B1 y B2.

##### 5.5. Adaptación al nuevo alcance

Pendiente de delimitar

La estructura de doce escenas y cuatro finales corresponde al diseño global del Reto 2. No debe trasladarse automáticamente al alcance de producción del Reto 3.

Aunque la introducción común parece un punto de partida natural para el primer capítulo, todavía no considero establecido que este deba terminar en la elección entre las dos puertas.

Será necesario confirmar qué escenas, decisiones, pistas e interacciones formarán parte del capítulo y cuál será su punto de cierre.

Fuentes: Memoria del Reto 2, apartado 2 y anexos; Recursos generados del Reto 2, arquitectura narrativa.

R2_01_ECOS_Memoria.pdf

R2_01_ECOS_Memoria.pdf

R2_02_ECOS_Recursos_Generados.pdf

R2_01_ECOS_Memoria.pdf

#### 6. Diseño de la interfaz y experiencia de usuario

**Estructura de diseño establecida**

Se ha decidido trabajar con tres modelos de interfaz reutilizables, evitando diseñar una pantalla completamente diferente para cada escena.

##### 6.1. Modelos de interfaz

Modelo 1. Pantalla de exploración

Cabecera, ilustración principal, zonas interactivas, texto narrativo y botones para avanzar o decidir.

Modelo 2. Inspección de objetos

Ventana superpuesta con una imagen ampliada, información complementaria y un control para regresar a la escena.

Modelo 3. Diarios y documentos

Representación de un libro abierto, con textos, anotaciones, ilustraciones y controles para cambiar de página.

Esquemas explicativos de los tres modelos existentes, no nuevos wireframes de producción.

##### 6.2. Principios de experiencia de usuario

La interfaz debe ser discreta, intuitiva e inmersiva. Las ilustraciones y la historia tienen prioridad sobre los elementos de navegación.

Se contempla un diseño adaptable a ordenador y dispositivos móviles, manteniendo la coherencia visual y facilitando la lectura y la selección de elementos interactivos.

##### 6.3. Accesibilidad

Las medidas previstas en la documentación incluyen:

- Textos legibles y contraste suficiente.
- Navegación mediante teclado.
- Enlaces y controles comprensibles.
- Descripciones alternativas de imágenes relevantes.
- Alternativas textuales para las zonas interactivas.
- Pistas que no dependan exclusivamente del color, las imágenes o el sonido.
- El sonido debe enriquecer la experiencia, pero no resultar imprescindible para comprender la historia o resolver los acertijos.

##### 6.4. Estado del diseño

Provisional

Existen wireframes y mockups generados durante el Reto 2, tanto para ordenador como para móvil. Constituyen referencias de diseño, pero no demuestran que la interfaz ya esté implementada ni que las interacciones funcionen.

Queda pendiente concretar o verificar las tipografías, los tamaños, la paleta exacta de la interfaz, el comportamiento adaptable, los estados de los controles y la accesibilidad efectiva.

Fuentes: Memoria del Reto 2, apartado 3; Recursos generados del Reto 2; Memoria del Reto 1, apartado 9.

R2_01_ECOS_Memoria.pdf

R2_02_ECOS_Recursos_Generados.pdf

R2_02_ECOS_Recursos_Generados.pdf

R1_ECOS_Memoria_inicial.pdf.pdf

#### 7. Herramientas de inteligencia artificial seleccionadas

La documentación distingue entre herramientas ya experimentadas, herramientas preferidas y alternativas todavía en evaluación.

| Herramienta | Aplicación en ECOS | Estado |
| --- | --- | --- |
| ChatGPT | Apoyo narrativo, planificación, prompts, ilustraciones, diseño de interfaz y consultas técnicas. | Principal |
| Google Gemini | Contraste de propuestas y experimentación visual. | Complementaria |
| Adobe Firefly | Generación de objetos y recursos gráficos específicos. | En evaluación |
| ElevenLabs | Generación de efectos sonoros y ambientación. | En evaluación |
| Midjourney | Alternativa especializada en generación visual. | Considerada |
| Gamma | Organización y diseño de la presentación documental del Reto 2. | Utilizada |

**Resultados de experimentación documentados**

ChatGPT y Gemini. Se realizaron pruebas comparativas utilizando prompts equivalentes e imágenes de referencia. ChatGPT obtuvo los resultados preferidos para la identidad visual de ECOS. Esta valoración es artística y contextual, no una evaluación estadística del rendimiento de los modelos.

Adobe Firefly. Se probó Firefly Image 5, con resolución 1K, para generar una fotografía familiar antigua. El resultado fue considerado visualmente interesante, aunque no respetó todos los detalles solicitados.

ElevenLabs. Se experimentó con la generación de sonido ambiental para un laboratorio abandonado. La valoración inicial fue positiva, pero todavía deben revisarse las condiciones de uso y las limitaciones de créditos.

Gamma. Se utilizó para preparar y organizar las plantillas de la presentación de recursos del Reto 2, posteriormente revisadas y completadas manualmente.

**Aspectos pendientes**

No se ha establecido una herramienta definitiva para generar música, ni se ha cerrado completamente el flujo de producción de audio, edición gráfica o posproducción.

Tampoco debe darse por hecho que todas las herramientas consideradas se utilizarán en el primer capítulo.

Fuentes: Memoria del Reto 1, apartado 5; Memoria del Reto 2, apartado 6; Recursos generados del Reto 2, tabla comparativa de herramientas.

R2_02_ECOS_Recursos_Generados.pdf

R2_02_ECOS_Recursos_Generados.pdf

R2_01_ECOS_Memoria.pdf

#### 8. Decisiones creativas y técnicas tomadas hasta el momento

##### 8.1. Registro consolidado de decisiones

| Decisión | Estado |
| --- | --- |
| Título del proyecto: ECOS. | Establecido |
| Formato de novela gráfica interactiva web. | Establecido |
| Ciencia ficción, misterio y thriller psicológico. | Establecido |
| Memoria e identidad como ejes temáticos. | Establecido |
| Narración mediante descubrimiento progresivo. | Establecido |
| Dos rutas principales y cuatro finales para la obra global. | Establecido |
| Ilustraciones semirrealistas a color. | Establecido |
| Iluminación cinematográfica y tonalidades frías. | Establecido |
| Apariencia general del protagonista. | Establecido |
| Tres modelos reutilizables de interfaz. | Establecido |
| Desarrollo mediante HTML y CSS, sin JavaScript. | Establecido en Reto 2 |
| Diseño adaptable a diferentes dispositivos. | Establecido |
| ChatGPT como herramienta principal de apoyo. | Establecido |
| Supervisión y dirección creativa humana. | Establecido |
| Producción limitada al primer capítulo. | Establecido actualmente |
| Utilización de WebP para optimizar imágenes. | Previsto |
| Publicación mediante GitHub Pages o Vercel. | Provisional |
| Selección definitiva de herramientas sonoras. | Provisional |
| Inventario definitivo de recursos multimedia. | Pendiente |
| Delimitación narrativa del primer capítulo. | Pendiente |

##### 8.2. Enfoque técnico

La decisión técnica del Reto 2 consiste en desarrollar una web mediante HTML y CSS sin recurrir a JavaScript.

La navegación se plantea mediante páginas o escenas conectadas por enlaces, componentes reutilizables y estados de interacción controlados mediante CSS.

Esta decisión condiciona especialmente la implementación de acertijos, documentos interactivos y decisiones narrativas acumulativas.

No asumiré que podemos incorporar JavaScript sin consultarte previamente, aunque durante la producción detectemos situaciones en las que facilitaría el desarrollo.

##### 8.3. Metodología de cocreación

La metodología establecida en la documentación sigue un proceso iterativo:

- Definir las necesidades narrativas y visuales del recurso.
- Preparar las referencias y el prompt.
- Generar propuestas mediante IA.
- Evaluar la calidad y la adecuación al proyecto.
- Corregir, descartar o realizar nuevas iteraciones.
- Seleccionar y aprobar el resultado bajo criterio humano.
- Optimizar e integrar el recurso.
- Documentar el proceso y los aprendizajes.
Este procedimiento deberá mantenerse durante el Reto 3, evitando generar recursos indiscriminadamente antes de conocer su función narrativa.

Fuentes: Memoria del Reto 2, apartados 3, 4 y 6.

R2_01_ECOS_Memoria.pdf

R2_01_ECOS_Memoria.pdf

R2_01_ECOS_Memoria.pdf

#### 9. Cronograma y planificación

##### 9.1. Planificación original

La memoria del Reto 2 establece un periodo estimado de 24 días de trabajo, organizado en cinco fases consecutivas con puntos de revisión intermedios.

24 días

Estimación original del Reto 2

| Número | Fase | Tareas | Estado |
| --- | --- | --- | --- |
| 01 | Planificación narrativa | Escenas, decisiones, conexiones y acertijos. | Avanzada |
| 02 | Diseño de interfaz | Wireframes, estética y adaptación a dispositivos. | Avanzada |
| 03 | Producción multimedia | Ilustraciones, documentos, textos y sonidos. | Por desarrollar |
| 04 | Implementación web | Integración de recursos e interacciones. | Pendiente |
| 05 | Pruebas y revisión | Navegación, accesibilidad y adaptación. | Pendiente |

Estado estimado a partir de las evidencias documentales, no de un seguimiento de horas o tareas ejecutadas.

La planificación contempla revisiones de la coherencia narrativa, la disponibilidad de pistas, la legibilidad de los wireframes, la consistencia de las ilustraciones y el funcionamiento de los recorridos.

Fuente: Memoria del Reto 2, apartado 5.3, página 11.

R2_01_ECOS_Memoria.pdf

##### 9.2. Planificación académica actualizada

| Fase académica | Alcance | Estado |
| --- | --- | --- |
| Reto 1 | Investigación, conceptualización y experimentación inicial. | Completado |
| Reto 2 | Planificación narrativa, arquitectura y diseño. | Completado |
| Reto 3 | Producción multimedia y prototipo funcional del primer capítulo. | Fase actual |
| Reto 4 | Revisión, refinamiento y presentación pública del primer capítulo. | Futuro |
| Ampliaciones posteriores | Desarrollo de los siguientes capítulos. | Fuera del alcance actual |

##### 9.3. Aspectos pendientes de planificación

El cronograma original se diseñó considerando una obra de doce escenas y cuatro finales. Por tanto, necesita revisarse para ajustarse al nuevo alcance.

No he confirmado todavía un calendario actualizado con fechas de inicio, entregas, duración de cada tarea y distribución del trabajo entre los retos 3 y 4.

No asignaré fechas ni duraciones nuevas sin conocer las condiciones académicas y tu disponibilidad.

#### 10. Riesgos y limitaciones identificados

##### 10.1. Limitaciones comprobadas experimentalmente

Estos problemas se observaron durante las pruebas anteriores. No son riesgos hipotéticos.

| Experimento | Problema detectado |
| --- | --- |
| Generación del protagonista | Diferentes interpretaciones del estilo semirrealista por parte de ChatGPT y Gemini. |
| Intento de liberarse de la camilla | Representación incoherente de las correas y la posición de los brazos en Gemini. |
| Hoja de diseño del personaje | Pliegues de la bata exagerados y poco naturales en ChatGPT. |
| Escena del espejo | Incoherencias entre el personaje y su reflejo en ambas herramientas. |
| Fotografía familiar | Incumplimiento parcial de las instrucciones en Adobe Firefly. |

Una conclusión especialmente relevante es que la coherencia estética no garantiza la coherencia narrativa, anatómica o espacial.

Una imagen puede ser atractiva y, al mismo tiempo, resultar inadecuada para la secuencia en la que debe aparecer.

R1_ECOS_Memoria_inicial.pdf.pdf

R1_ECOS_Memoria_inicial.pdf.pdf

R1_ECOS_Memoria_inicial.pdf.pdf

R2_02_ECOS_Recursos_Generados.pdf

##### 10.2. Riesgos durante la producción

La siguiente clasificación de prioridades es una valoración que realizo a partir de la documentación. No corresponde a una matriz de riesgos previamente aprobada.

| Riesgo | Prioridad estimada | Medida prevista o necesaria |
| --- | --- | --- |
| Inconsistencia visual del protagonista. | Alta | Utilizar referencias y revisar cada generación. |
| Incoherencia espacial entre escenarios. | Alta | Mantener referencias comunes y continuidad de elementos. |
| Exceso de recursos por producir. | Alta | Delimitar el capítulo y reutilizar materiales. |
| Limitaciones de HTML y CSS. | Alta | Adaptar las interacciones a las posibilidades técnicas. |
| Pistas contradictorias o insuficientes. | Alta | Revisar los recorridos antes de implementarlos. |
| Problemas de interacción en móviles. | Alta | Comprobar zonas clicables y navegación adaptable. |
| Falta de accesibilidad. | Alta | Incorporar alternativas textuales y navegación por teclado. |
| Créditos y costes de herramientas de IA. | Media | Planificar las generaciones y seleccionar recursos. |
| Derechos y condiciones de uso. | Media | Revisar licencias antes de publicar. |
| Peso excesivo de los archivos multimedia. | Media | Optimizar imágenes y audio. |
| Representaciones estereotipadas. | Media | Evaluación crítica y supervisión humana. |

##### 10.3. Limitaciones técnicas específicas

El uso exclusivo de HTML y CSS presenta dificultades para implementar:

- Almacenamiento persistente de las decisiones del lector.
- Inventarios dinámicos de objetos y documentos.
- Validación de códigos introducidos libremente.
- Desbloqueo de contenidos mediante múltiples condiciones acumuladas.
- Gestión avanzada del sonido y del progreso de lectura.
Algunas de estas funciones pueden simularse mediante páginas alternativas, enlaces y estados CSS. Sin embargo, su viabilidad concreta debe comprobarse mediante pruebas funcionales.

La documentación del Reto 2 ya reconoce estas limitaciones y prioriza la navegación frente a los efectos secundarios.

R2_01_ECOS_Memoria.pdf

R2_01_ECOS_Memoria.pdf

##### 10.4. Ética, inclusión y sostenibilidad

Se mantienen los compromisos de transparencia sobre el uso de IA, respeto a la autoría, revisión de posibles sesgos y representación respetuosa del sufrimiento psicológico.

La pérdida de memoria del protagonista pertenece a un universo ficticio y no pretende constituir una representación médica exacta.

También se contempla reducir las generaciones innecesarias, aprovechar los recursos existentes y optimizar los archivos destinados a la web.

No existen datos suficientes para cuantificar el impacto ambiental concreto de las generaciones realizadas.

R1_ECOS_Memoria_inicial.pdf.pdf

R1_ECOS_Memoria_inicial.pdf.pdf

#### 11. Estado actual del proyecto y aspectos pendientes

##### 11.1. Diagnóstico general

Estado de ECOS al comenzar el Reto 3

| Concepto y objetivos | Definidos |
| --- | --- |
| Universo narrativo | Definido |
| Dirección artística | Definida |
| Arquitectura narrativa global | Planificada |
| Wireframes y mockups | Disponibles |
| Experimentación con IA | Realizada |
| Alcance del primer capítulo | Por concretar |
| Referencias visuales definitivas | Parciales |
| Guion del primer capítulo | Por cerrar |
| Producción multimedia final | Pendiente |
| Implementación web | No acreditada |
| Pruebas funcionales | No acreditadas |
| Publicación | Pendiente |

ECOS se encuentra en una fase de preproducción avanzada. Dispone de una base conceptual, narrativa y visual suficientemente desarrollada para comenzar a organizar la producción, pero todavía no hay evidencias documentales de un prototipo funcional.

##### 11.2. Inventario de recursos

| Recurso | Evidencia disponible | Trabajo pendiente |
| --- | --- | --- |
| Protagonista | Ilustraciones y hojas de diseño experimentales. | Consolidar referencias definitivas. |
| Escena del despertar | Pruebas visuales con dos herramientas. | Revisar y seleccionar las ilustraciones. |
| Laboratorio | Referencias visuales y mockups. | Producir o adaptar el escenario definitivo. |
| Fotografía familiar | Prueba con Firefly. | Corregir los detalles necesarios. |
| Periódico | Planificación narrativa. | Redacción y diseño. |
| Terminal informático | Planificación narrativa. | Diseño y contenido. |
| Diarios y cuadernos | Función narrativa y modelo de interfaz. | Redacción y maquetación. |
| Interfaz web | Wireframes y mockups. | Implementación funcional. |
| Sonido ambiental | Experimentación con ElevenLabs. | Selección, revisión de licencia e integración. |
| Música | Intención de incorporarla. | Definición y producción. |

Este inventario recoge recursos del proyecto global. La inclusión de cada uno en el primer capítulo dependerá de la delimitación narrativa.

##### 11.3. Orden de trabajo recomendado

Sin iniciar todavía ninguna tarea de producción, identifico las siguientes dependencias:

Prioridad 1. Delimitación del primer capítulo

Establecer qué parte de la historia se desarrollará, dónde comienza, dónde termina y qué información descubre el lector.

Prioridad 2. Guion y arquitectura específica

Organizar las escenas, textos, decisiones y conexiones correspondientes exclusivamente al capítulo.

Prioridad 3. Consolidación de referencias

Identificar los recursos visuales existentes que se conservarán y los que necesitan correcciones.

Prioridad 4. Inventario y cronograma

Determinar qué recursos son imprescindibles, cuáles son complementarios y cuánto trabajo requieren.

Prioridad 5. Producción e implementación

Desarrollar los contenidos progresivamente, integrarlos y comprobar su funcionamiento.

Este orden es una propuesta metodológica derivada del análisis, no una planificación nueva aprobada.

#### 12. Contradicciones, evolución e información insuficiente

##### 12.1. Diferencias entre los retos anteriores

| Aspecto | Reto 1 | Reto 2 / situación actual | Interpretación |
| --- | --- | --- | --- |
| Finales narrativos | Dos finales previstos. | Cuatro finales. | Evolución del diseño narrativo. |
| Identidad del protagonista | Joven sin recuerdos. | Científico y padre. | Ampliación del trasfondo. |
| Origen del misterio | Máquina experimental y amnesia. | Virus ECOS y tratamiento experimental. | Desarrollo del universo narrativo. |
| Formato | Novela gráfica digital con escenas enlazadas. | Exploración de escenarios, documentos y acertijos. | Mayor concreción de la interactividad. |
| Uso de IA | Principalmente ilustraciones. | Apoyo narrativo, visual, sonoro y técnico. | Ampliación de sus aplicaciones. |
| Alcance | Obra interactiva global. | Primer capítulo funcional. | Reducción del alcance de producción. |

Las primeras cinco diferencias representan una evolución natural del proyecto. La última requiere una actualización expresa de la planificación.

##### 12.2. Cuestiones que requieren especial atención

1. Diferencia entre capítulo y escena. La documentación del Reto 2 organiza la obra en doce escenas, pero no establece claramente su distribución en capítulos. No debemos utilizar ambos términos como equivalentes.

2. Alcance de las ramificaciones. Los cuatro finales pertenecen al diseño global. No está establecido que deban implementarse durante los retos 3 y 4.

3. Realismo frente a semirrealismo. En algunos apartados se habla de dibujos realistas y en otros de ilustraciones semirrealistas. La experimentación del Reto 1 proporciona una referencia más precisa: acabado semirrealista, con profundidad, texturas pictóricas y rasgos naturales, evitando tanto el dibujo de contornos gruesos como el fotorrealismo puro.

4. Complejidad interactiva frente a restricciones técnicas. Los documentos condicionados por decisiones, los acertijos y la gestión del progreso presentan dificultades con HTML y CSS exclusivamente. Es una cuestión de viabilidad que todavía debe comprobarse.

5. Música frente a efectos ambientales. La identidad multimedia actual contempla música y sonido, pero las pruebas documentadas se centran principalmente en efectos ambientales. La dirección musical permanece abierta.

6. Recursos experimentales frente a recursos definitivos. No todas las imágenes incluidas en las memorias deben considerarse aprobadas para producción. Algunas existen precisamente para documentar errores y limitaciones.

##### 12.3. Documentación consultada y limitaciones de acceso

He podido recuperar información de los cinco documentos incorporados al proyecto.

| Documento | Acceso |
| --- | --- |
| Ficha inicial del proyecto | Texto recuperado. |
| Memoria inicial del Reto 1 | Texto e ilustraciones consultados. |
| Mapa visual conceptual | Consultado visualmente. |
| Memoria del Reto 2 | Contenido textual recuperado por apartados. |
| Recursos generados del Reto 2 | Contenido descriptivo recuperado; revisión visual no exhaustiva. |

El mapa visual conceptual no dispone de texto extraíble, pero su contenido ha podido interpretarse mediante la imagen de la página.

La revisión de los mockups del Reto 2 no ha llegado al nivel de inspección individual de todos sus detalles gráficos. Por tanto, no considero verificados sus valores tipográficos, dimensiones, colores exactos o distribución precisa de controles.

Tampoco he podido verificar de manera independiente los archivos originales de audio, las ilustraciones en resolución completa ni un repositorio con código funcional. Las memorias permiten conocer las pruebas realizadas, pero no sustituyen esos archivos originales.

No he realizado búsquedas externas para completar los vacíos de información, ya que el objetivo de esta interacción es establecer una base fiel a tu documentación.

#### 13. Base de conocimiento consolidada para los retos 3 y 4

A partir de este análisis, considero que las siguientes premisas deben mantenerse como referencia transversal durante las próximas interacciones.

ECOS — Premisas de producción

Base documental inicial · Versión 1.0

| Elemento | Definición |
| --- | --- |
| Proyecto | ECOS |
| Género | Ciencia ficción y misterio psicológico |
| Formato | Novela gráfica interactiva web |
| Temas | Memoria, identidad, pérdida y aislamiento |
| Protagonista | Científico amnésico |
| Escenario principal | Búnker con instalaciones científicas deterioradas |
| Estética | Semirrealista, oscura y cinematográfica |
| Narrativa | Descubrimiento progresivo mediante pistas |
| Interactividad | Exploración, decisiones y documentos |
| Arquitectura global | 12 escenas, 2 rutas y 4 finales |
| Tecnología prevista | HTML y CSS |
| Herramienta principal de IA | ChatGPT |
| Dirección creativa | Humana |
| Alcance del Reto 3 | Primer capítulo funcional y navegable |
| Alcance del Reto 4 | Refinamiento y presentación pública |
| Capítulos posteriores | Posibles ampliaciones futuras |

Principios que respetaré durante la colaboración

- No modificaré la historia ni las decisiones establecidas sin consultarte.
- No incorporaré nuevos personajes, escenarios o acontecimientos como si pertenecieran al universo aprobado.
- Diferenciaré los resultados experimentales de los recursos definitivos.
- Priorizaré la continuidad visual y narrativa frente a la cantidad de contenidos.
- Tendré en cuenta las restricciones técnicas, académicas y de accesibilidad.
- Documentaré las propuestas, iteraciones, errores y decisiones.
- Mantendré la producción centrada en el primer capítulo.

#### 14. Primera decisión necesaria antes de comenzar la producción

La principal cuestión pendiente no es todavía qué imágenes generar, qué música utilizar o cómo programar la interfaz.

Es definir qué constituye exactamente el primer capítulo de ECOS.

De esta decisión dependerán el guion, la arquitectura específica, el inventario multimedia, las interacciones, el cronograma y los criterios para considerar terminado el prototipo.

La documentación ofrece una base suficientemente sólida para avanzar, pero no sería adecuado comenzar a producir ilustraciones definitivas sin resolver previamente esa delimitación.

**Conclusión del análisis**

ECOS tiene una identidad creativa reconocible y una planificación narrativa avanzada. Su principal desafío durante el Reto 3 será transformar esa planificación en una experiencia funcional de alcance controlado, manteniendo la coherencia entre los diferentes recursos multimedia.

Esta síntesis puede servir como base de conocimiento inicial del proyecto, sujeta a tus correcciones y validación. Los esquemas incluidos son representaciones explicativas de la documentación, no nuevos recursos de producción; los colores orientativos, la clasificación de riesgos y el orden de trabajo recomendado son aportaciones analíticas mías y no decisiones previamente aprobadas.

No he iniciado la generación de ilustraciones, textos narrativos, sonidos, código ni otros recursos destinados a la novela. La fase de producción queda pendiente hasta que confirmemos la delimitación del primer capítulo.

---

### 2.3. Prompt del usuario — metodología y herramientas

Estoy de acuerdo con la planificación general que has propuesto para el Reto 3. Sin embargo, he decidido concretar la metodología de trabajo y la distribución de las herramientas de inteligencia artificial que utilizaré durante la producción de ECOS.

**Organización del trabajo**

He decidido utilizar este proyecto de ChatGPT como entorno de producción creativa y técnica de ECOS. Para ello, crearé diferentes conversaciones especializadas según las necesidades del proyecto.

Paralelamente, mantendré otra conversación en el proyecto correspondiente a la asignatura de Inteligencia Artificial Generativa, desde la que organizaré las tareas, diseñaré los prompts, revisaré los resultados y prepararé la documentación académica.

**Distribución de las herramientas y tareas**

#### 1. Narrativa y producción textual

Utilizaré una conversación específica de ChatGPT para trabajar en la delimitación del primer capítulo, el desarrollo del guion, las escenas, los diálogos, las decisiones narrativas y los textos de la interfaz.

El proceso será colaborativo e iterativo, manteniendo mi control sobre las decisiones narrativas y creativas.

#### 2. Producción visual

Utilizaré principalmente ChatGPT y Gemini para generar las ilustraciones y los recursos gráficos necesarios.

Mi intención es experimentar con ambas herramientas mediante prompts y referencias equivalentes, siempre que sea posible, para comparar:

- Interpretación de las instrucciones.
- Calidad estética de los resultados.
- Coherencia visual.
- Consistencia de personajes y escenarios.
- Control creativo.
- Capacidad de corrección e iteración.
- Tiempo y esfuerzo necesarios.
Seleccionaré los resultados en función de su adecuación a ECOS, sin establecer de antemano qué herramienta será la definitiva.

#### 3. Producción sonora

Utilizaré inicialmente ElevenLabs, herramienta con la que ya he realizado algunas experimentaciones durante las fases anteriores del proyecto.

Exploraré sus posibilidades para generar efectos sonoros, sonidos ambientales y otros recursos que contribuyan a la atmósfera de ciencia ficción y misterio de ECOS.

La incorporación de música u otros elementos sonoros dependerá de las necesidades narrativas y de los resultados obtenidos.

#### 4. Desarrollo y programación web

Mi intención es realizar personalmente la programación y el desarrollo del prototipo web.

No obstante, podré utilizar Claude como asistente de programación para resolver dudas, revisar código, detectar errores, valorar alternativas técnicas y facilitar determinadas tareas de implementación.

La inteligencia artificial actuará como herramienta de apoyo al desarrollo, manteniendo mi responsabilidad sobre el código, su comprensión y su funcionamiento.

#### 5. Documentación y análisis crítico

Durante todas las fases registraré las interacciones con las herramientas de inteligencia artificial, los prompts, las pruebas, las iteraciones, los resultados descartados y las decisiones adoptadas.

La evaluación de las herramientas se realizará a partir de la experiencia real de uso, evitando valoraciones genéricas o conclusiones anticipadas.

**Siguiente paso**

Incorpora estas decisiones como parte de la metodología de producción de ECOS y actualiza la planificación del Reto 3 teniendo en cuenta esta distribución de tareas y herramientas.

Diferencia entre las decisiones confirmadas y los aspectos que todavía están pendientes.

No comiences todavía a generar recursos ni a desarrollar el guion. Cada tarea de producción se realizará posteriormente en su conversación especializada, mediante instrucciones específicas.

Por el momento, esta conversación servirá como referencia general y contextualización del proyecto.

---

### 2.4. Respuesta de ChatGPT — planificación actualizada

Queda incorporada esta distribución de tareas y herramientas como metodología de producción confirmada para el Reto 3 de ECOS.

La planificación general que hemos establecido anteriormente se mantiene, pero se concreta la organización del trabajo, el papel de cada herramienta de inteligencia artificial y tu grado de intervención en las diferentes fases de producción.

Esta conversación tendrá una función de referencia general y contextualización, diferenciada de las conversaciones dedicadas a la producción efectiva de contenidos.

ECOS — Metodología y planificación del Reto 3

#### 1. Organización del entorno de trabajo

La organización se distribuirá entre dos proyectos de ChatGPT con funciones diferenciadas, pero complementarias.

Proyecto: Inteligencia Artificial Generativa

Dirección, planificación y seguimiento académico

Organización de tareas · Diseño de prompts · Revisión de resultados · Documentación académica · Reflexión crítica

Intercambio de instrucciones, resultados y evidencias

Proyecto: ECOS — Producción multimedia

Entorno de producción creativa y técnica

Contextualización general

Conversación actual. Identidad, alcance, metodología y decisiones generales.

Narrativa

ChatGPT

Producción visual

ChatGPT y Gemini

Producción sonora

ElevenLabs

Desarrollo web

Programación propia y apoyo de Claude

Esta separación permitirá mantener conversaciones especializadas, reducir la dispersión de información y facilitar la recopilación de evidencias para la memoria académica.

No obstante, no debemos dar por supuesto que todas las conversaciones o herramientas tendrán acceso automático a las decisiones tomadas en las demás. Será importante trasladar las instrucciones, referencias y resultados aprobados cuando sean necesarios.

#### 2. Distribución definitiva de tareas y herramientas

File:ChatGPT-Logo.svg - Wikimedia Commons

ChatGPT — Narrativa y producción textual

Desarrollo colaborativo del guion, delimitación del capítulo, escenas, diálogos, decisiones narrativas y textos de interfaz.

También actuará como entorno de contextualización general y producción visual.

Metodología: cocreación iterativa bajo tu dirección narrativa.

File:Google Gemini icon 2025.svg - Wikimedia Commons

ChatGPT y Gemini — Producción visual

Generación de ilustraciones, personajes, escenarios, objetos y recursos gráficos mediante experimentaciones comparativas.

Ninguna de las dos herramientas tendrá prioridad en la selección definitiva de imágenes.

Metodología: comparación mediante prompts y referencias equivalentes cuando sea técnicamente posible.

Enterprise Account Executive - Spain | Carreiras na ElevenLabs: Transforme como interagimos com a tecnologia | Junte-se a Nós ElevenLabs

ElevenLabs — Producción sonora

Generación y experimentación con efectos sonoros, sonidos ambientales y otros recursos que contribuyan a la inmersión narrativa.

La incorporación de música dependerá de las necesidades del capítulo.

Metodología: experimentación, escucha crítica, corrección y selección.

Top 10 Best AI Reasoning Models in 2026 - TechNow

Claude — Asistencia al desarrollo web

Resolución de dudas, revisión de código, detección de errores y valoración de alternativas técnicas.

La programación del prototipo será realizada personalmente por ti, manteniendo la comprensión y responsabilidad sobre su implementación.

Metodología: asistencia técnica y aprendizaje, no delegación integral del desarrollo.

Adobe Firefly y otras herramientas contempladas en las fases anteriores permanecerán como antecedentes de experimentación o posibles alternativas, pero no formarán parte obligatoria del flujo de producción actual.

#### 3. Planificación actualizada del Reto 3

Se mantienen las siete fases acordadas anteriormente, adaptadas a la nueva distribución del trabajo.

| Fase | Tareas principales | Entorno o herramienta | Resultado esperado |
| --- | --- | --- | --- |
| 1. Delimitación narrativa | Definir el alcance y cierre del primer capítulo. | ChatGPT — Narrativa | Alcance aprobado. |
| 2. Preparación de la producción | Guion, referencias, inventario de recursos y cronograma. | ChatGPT y proyecto de la asignatura | Plan de producción. |
| 3. Producción visual | Generación, comparación, iteración y selección de imágenes. | ChatGPT y Gemini | Recursos gráficos aprobados. |
| 4. Producción sonora | Experimentación con ambientes y efectos sonoros. | ElevenLabs | Recursos sonoros aprobados. |
| 5. Desarrollo web | Programación e integración de contenidos e interacciones. | Desarrollo propio y apoyo de Claude | Prototipo navegable. |
| 6. Pruebas y correcciones | Revisión narrativa, visual, sonora y técnica. | Revisión propia y asistencia puntual de IA | Prototipo funcional revisado. |
| 7. Memoria y análisis crítico | Organización de evidencias, justificación y reflexión. | Proyecto de la asignatura | Entregables académicos. |

**Flujo de producción**

La producción visual y sonora podrán desarrollarse parcialmente en paralelo una vez establecidas las necesidades narrativas. Asimismo, la programación podrá avanzar de manera progresiva sin esperar a disponer de todos los recursos definitivos.

Esta posibilidad de solapar tareas es una propuesta organizativa, no un cronograma cerrado.

#### 4. Metodología de experimentación visual comparativa

La comparación entre ChatGPT y Gemini será uno de los elementos más relevantes de la experimentación académica del Reto 3.

Para que la comparación resulte significativa, procuraremos mantener condiciones equivalentes.

| Variable | Criterio metodológico |
| --- | --- |
| Objetivo creativo | El mismo recurso y finalidad narrativa. |
| Prompt inicial | Instrucciones equivalentes siempre que sea posible. |
| Referencias visuales | Las mismas imágenes de referencia. |
| Condiciones de generación | Configuraciones comparables cuando las herramientas lo permitan. |
| Evaluación | Criterios comunes de calidad y adecuación. |
| Iteraciones | Correcciones adaptadas a las posibilidades de cada herramienta. |
| Selección final | Decisión humana basada en los resultados obtenidos. |

No será necesario que ambas herramientas produzcan exactamente el mismo tipo de resultado. Sus diferencias de interpretación, comportamiento y capacidad de corrección constituirán precisamente parte del objeto de estudio.

Tampoco se establecerá un número obligatorio de generaciones por herramienta ni una ganadora anticipada.

#### 5. Papel humano y papel de la inteligencia artificial

Esta distribución refuerza el enfoque teórico y filosófico exigido por la asignatura.

| Dimensión | Tu responsabilidad | Papel de la IA |
| --- | --- | --- |
| Dirección creativa | Definir la identidad y los objetivos. | Proponer alternativas. |
| Narrativa | Aprobar el contenido y las decisiones argumentales. | Asistir en la cocreación textual. |
| Imagen | Dirigir, evaluar, corregir y seleccionar. | Generar e iterar recursos visuales. |
| Sonido | Definir las necesidades y seleccionar los resultados. | Generar recursos sonoros. |
| Programación | Escribir, comprender, integrar y verificar el código. | Resolver dudas y ofrecer asistencia técnica. |
| Evaluación crítica | Formular conclusiones a partir de la experiencia. | Facilitar la organización y el análisis de evidencias. |

La IA no sustituirá tu criterio creativo ni tu responsabilidad técnica. El grado de intervención de cada herramienta será diferente según la naturaleza de la tarea.

#### 6. Documentación y seguimiento académico

Se mantiene la metodología de registro continuo acordada anteriormente.

En cada conversación especializada procuraremos conservar los siguientes elementos cuando sean relevantes:

- Objetivo de la experimentación y referencias proporcionadas.
- Herramienta, modelo y configuración utilizada, cuando se conozcan.
- Prompts reales e interacciones posteriores.
- Resultados iniciales, correcciones e iteraciones.
- Problemas encontrados y resultados descartados.
- Recursos seleccionados y justificación de las decisiones.
- Tiempo y esfuerzo invertidos.
- Reflexiones técnicas, creativas y éticas.
La conversación del proyecto de la asignatura será el espacio destinado a organizar estas evidencias y convertirlas en documentación académica.

No anticiparemos conclusiones sobre qué herramienta funciona mejor ni atribuiremos a los modelos capacidades que no hayamos comprobado durante la producción.

#### 7. Estado actualizado de las decisiones

**Decisiones confirmadas**

- Desarrollar el primer capítulo de ECOS durante el Reto 3.
- Mantener las siete fases generales de producción.
- Organizar el trabajo mediante conversaciones especializadas.
- Utilizar el proyecto de la asignatura para la planificación y documentación académica.
- Utilizar ChatGPT para la cocreación narrativa y textual.
- Experimentar comparativamente con ChatGPT y Gemini para la producción visual.
- Seleccionar las imágenes según su adecuación al proyecto, sin favorecer previamente una herramienta.
- Utilizar inicialmente ElevenLabs para la producción sonora.
- Realizar personalmente la programación del prototipo.
- Utilizar Claude como posible asistente de programación.
- Documentar las interacciones y evaluar las herramientas a partir de experiencias reales.
- Mantener esta conversación como referencia general y contextualización.

**Aspectos pendientes**

- Delimitación exacta del primer capítulo.
- Desarrollo del guion y las interacciones narrativas.
- Inventario definitivo de recursos multimedia.
- Consolidación de las referencias visuales para producción.
- Actualización del cronograma y estimación de tiempos.
- Configuraciones y modelos concretos para las experimentaciones.
- Selección definitiva de los recursos visuales.
- Necesidades sonoras específicas de cada escena.
- Incorporación o no de música.
- Concreción de las funcionalidades del prototipo.
- Revisión de la viabilidad técnica de las interacciones previstas.
- Plataforma de alojamiento y formato final de entrega.
- Resultados del análisis crítico de las herramientas.
Las decisiones narrativas, visuales y técnicas establecidas en los retos anteriores continuarán vigentes mientras no decidas revisarlas expresamente.

#### 8. Función de esta conversación

A partir de ahora, esta conversación funcionará como conversación marco de ECOS.

Su finalidad será mantener una visión global del proyecto, recoger decisiones generales, actualizar la metodología, identificar posibles contradicciones entre áreas de producción y preservar la coherencia con los objetivos creativos y académicos.

Las conversaciones especializadas serán los espacios donde se desarrollarán las tareas concretas mediante instrucciones específicas.

#### 9. Estado actual del proyecto

ECOS · Reto 3

Preparado para iniciar la producción

| Aspecto | Estado |
| --- | --- |
| Conceptualización — Reto 1 | Finalizada |
| Preproducción — Reto 2 | Finalizada |
| Planificación general del Reto 3 | Aprobada |
| Metodología y distribución de herramientas | Confirmada |
| Delimitación del primer capítulo | Siguiente fase |
| Producción multimedia | Pendiente |
| Desarrollo del prototipo | Pendiente |
| Memoria y análisis crítico del Reto 3 | Pendiente |

La metodología queda establecida conforme a tus decisiones. Las únicas aportaciones organizativas adicionales que he introducido son la recomendación de trasladar las decisiones aprobadas entre conversaciones, la posibilidad de solapar determinadas fases y los criterios para garantizar una comparación visual significativa.

No he generado recursos, desarrollado el guion, modificado la arquitectura narrativa ni iniciado la programación.

El siguiente paso será la delimitación del primer capítulo en su conversación especializada, cuando decidas iniciarla y proporciones las instrucciones correspondientes.

---

---

<a id="3-narrativa"></a>
## 3. Narrativa, interacciones y guion (ChatGPT)

**Creación de:  ECOS — 01. Narrativa y guion**

### 3.1. Prompt del usuario — apertura de la conversación narrativa

ECOS — Narrativa y guion

Actúa como especialista en escritura creativa, narrativa interactiva, guion de novelas gráficas y diseño narrativo de experiencias digitales.

Esta conversación estará dedicada exclusivamente al desarrollo narrativo del primer capítulo de ECOS, correspondiente a la fase de producción del Reto 3 de la asignatura de Inteligencia Artificial Generativa.

**Contexto**

Utiliza como referencia las instrucciones generales del proyecto, la documentación de los retos anteriores y las decisiones establecidas en la conversación de contextualización.

No queremos replantear ECOS desde cero, sino desarrollar y concretar la propuesta narrativa que ya hemos diseñado.

Hemos decidido limitar el alcance del prototipo al primer capítulo, que deberá constituir una experiencia funcional, coherente y navegable, aunque forme parte de una historia más amplia.

**Objetivos de esta conversación**

Trabajaremos progresivamente en los siguientes aspectos:

- Delimitación del primer capítulo.
- Definición de su inicio, desarrollo y cierre.
- Desarrollo de la estructura narrativa.
- Definición de las escenas y escenarios.
- Desarrollo de los personajes que intervengan.
- Redacción de los textos narrativos y diálogos.
- Definición de las decisiones, interacciones y posibles ramificaciones.
- Desarrollo de las pistas, objetos y documentos narrativos.
- Revisión de la coherencia narrativa.
- Identificación de los recursos visuales y sonoros necesarios para cada escena.

**Metodología de trabajo**

Quiero desarrollar la narrativa mediante un proceso de cocreación contigo, manteniendo mi papel como responsable de la dirección creativa.

Para ello:

- Trabaja por etapas, sin desarrollar todo el guion en una única respuesta.
- Respeta la narrativa y las decisiones establecidas en los retos anteriores.
- Propón alternativas narrativas y explica sus implicaciones.
- Identifica posibles incoherencias, problemas de ritmo o dificultades de implementación.
- Permite que participe activamente en la construcción de la historia.
- No introduzcas nuevos personajes, acontecimientos o elementos argumentales como definitivos sin mi aprobación.
- Ten en cuenta la viabilidad técnica del prototipo web.
- Diferencia entre el contenido previamente establecido, tus propuestas y las decisiones que vayamos aprobando.
- Facilita la documentación de las interacciones y decisiones para la memoria académica.

**Primera tarea**

Antes de comenzar a escribir nuevos contenidos, recupera y analiza la información narrativa establecida en la documentación de los retos anteriores.

Presenta:

- La premisa narrativa de ECOS.
- El universo y contexto de la historia.
- Los personajes definidos.
- La estructura narrativa original.
- Las escenas y ramificaciones previstas.
- El punto de partida del protagonista.
- Los elementos narrativos que todavía están pendientes de definir.
Indica qué información procede de la documentación y qué aspectos requieren una decisión adicional. Si no puedes consultar algún documento o recuperar alguna decisión de la conversación de contextualización, comunícamelo.

A partir de este análisis, plantea cómo podríamos delimitar el primer capítulo respetando la propuesta original.

No redactes todavía el guion completo ni generes recursos multimedia. Primero quiero revisar contigo la estructura narrativa y decidir qué contenido formará parte del capítulo.

---

### 3.2. Respuesta de ChatGPT — sesión NAR-03

ECOS — Revisión de la estructura narrativa y la interactividad

Reto 3 · Producción narrativa · Sesión NAR-03

La limitación de utilizar exclusivamente HTML y CSS debe convertirse en un criterio de diseño narrativo desde este momento, y no en un problema que tengamos que solucionar posteriormente durante la programación.

Podemos construir una investigación interactiva mediante hipervínculos, navegación entre escenas y diferentes estados visuales predefinidos, sin necesidad de JavaScript.

Además, reducir el número de escenarios me parece adecuado para el alcance del Reto 3. Podemos conseguir profundidad narrativa mediante la exploración de un mismo espacio, en lugar de aumentar el número de habitaciones.

#### 1. Distribución espacial de las instalaciones

Propongo unificar la sala experimental y el laboratorio en un mismo espacio. Allí se encontrarían tanto la máquina a la que está conectado el protagonista como los elementos necesarios para la investigación.

Esquema espacial conceptual. No representa todavía un plano definitivo de las instalaciones.

De esta manera, prácticamente todo el primer capítulo transcurriría dentro de la sala inicial. El pasillo actuaría como recompensa tras completar la investigación y como transición hacia los siguientes capítulos.

#### 2. Cómo construir un acertijo sin JavaScript

Aunque no podamos programar una comprobación dinámica de las decisiones, sí podemos simular sus consecuencias mediante hipervínculos que conduzcan a diferentes páginas HTML.

Por ejemplo, el protagonista encuentra un panel eléctrico con tres posibles configuraciones. Cada configuración es un enlace que conduce a un resultado previamente diseñado.

DEMOSTRACIÓN CONCEPTUAL DE LA INTERACCIÓN

CONTROL DE SUMINISTRO

SUMINISTRO INTERRUMPIDO

ACCESO BLOQUEADO

SELECCIONE CONFIGURACIÓN

Config. A

Config. B

Config. C

Simulación ilustrativa de la experiencia. En la web de ECOS, cada opción se implementaría mediante un hipervínculo a una página HTML, no mediante la lógica interactiva de esta demostración.

La arquitectura de navegación sería la siguiente:

No se comprueba ninguna variable ni se almacena ninguna respuesta. Es la propia arquitectura de hipervínculos la que determina el resultado.

La limitación principal es que no podremos comprobar de manera fiable si el lector ha investigado previamente todos los objetos. Podría acertar por casualidad o mediante ensayo y error. Sin embargo, esto no impide construir un acertijo coherente cuya solución pueda deducirse observando el entorno.

#### 3. Elementos investigables dentro de la sala

Mantendría los objetos establecidos anteriormente e incorporaría únicamente aquellos necesarios para la nueva mecánica.

| Elemento | Función narrativa | Función interactiva |
| --- | --- | --- |
| Camilla | Presentar la situación inicial | Liberarse |
| Máquina experimental | Introducir el misterio del tratamiento | Examinar el dispositivo |
| Espejo | Mostrar la pérdida de identidad | Observar el reflejo |
| Fotografía familiar | Introducir una conexión emocional | Examinar la fotografía |
| Periódico | Introducir el virus ECOS | Leer información |
| Terminal informático | Mostrar el aislamiento | Consultar su estado |
| Puerta bloqueada | Establecer un objetivo | Intentar abrirla |
| Instrucciones de mantenimiento | Proporcionar una pista | Interpretar información |
| Panel eléctrico | Resolver el problema | Elegir una configuración |

Los dos últimos elementos son nuevas propuestas. El resto recupera o adapta elementos planteados anteriormente.

#### 4. El momento del espejo

Broken Bathroom Dream Meaning: Blocked Emotions & Change

Opción A. Baño anexo

Un pequeño espacio independiente conectado directamente con el laboratorio. Permite crear un momento íntimo y una pausa narrativa.

夏なので日本で体験した怖い話・不思議な話をお届け : New Life in The US

Opción B. Espejo en el laboratorio

Situado junto a un lavabo de uso sanitario. Permite mantener toda la investigación dentro de un único escenario.

Ambas opciones cumplen la misma función narrativa: mostrar a un hombre de 37 años que observa su rostro sin reconocerlo.

Personalmente, mantendría el baño anexo. Introduce variedad visual, permite recuperar la experimentación del Reto 1 y crea un momento de introspección alejado de la maquinaria. No sería necesario incorporar otro acertijo en ese espacio.

Las imágenes son referencias ambientales, no diseños definitivos de ECOS.

#### 5. Estructura narrativa revisada

El despertar

El protagonista recupera la consciencia sobre la camilla, desorientado y sin recuerdos.

La liberación

Primera interacción del lector con el entorno.

El descubrimiento del problema

Intenta abandonar la sala, pero descubre que la puerta está bloqueada por la interrupción del suministro eléctrico.

La exploración libre

- Máquina experimental
- Fotografía familiar
- Periódico
- Terminal
- Espejo
- Instrucciones
El lector decide qué investigar y en qué orden. Puede regresar a la vista general de la sala.

El acertijo

Interpretar las pistas y seleccionar la configuración correcta del panel eléctrico.

El restablecimiento

Cambia la iluminación, se recupera parte del funcionamiento de las instalaciones y se desbloquea la puerta.

El pasillo

El protagonista abandona finalmente la sala y descubre dos posibles caminos.

Final del capítulo

Puerta A

Ruta emocional

Puerta B

Ruta científica

Las consecuencias de la elección quedan reservadas para futuros capítulos.

Esta estructura combina una introducción lineal, una fase central de exploración no lineal y un cierre común que desemboca en la futura ramificación narrativa.

#### 6. Coherencia narrativa del problema eléctrico

Hay una cuestión que debemos resolver antes de aprobar el acertijo: ¿por qué la máquina experimental funciona si no hay electricidad suficiente para abrir la puerta?

Mi propuesta sería establecer dos sistemas de alimentación:

Suministro de emergencia: mantiene operativa la máquina experimental y una iluminación mínima.

Suministro principal: alimenta los accesos electrónicos, el terminal y el resto de las instalaciones.

El protagonista no tendría que reparar toda la instalación, sino reactivar el suministro principal de la sala.

Esto también permitiría producir dos versiones visuales del mismo escenario: antes y después del restablecimiento eléctrico. Ambas serían páginas HTML independientes.

#### 7. Registro de decisiones

| Decisión | Estado |
| --- | --- |
| Protagonista de 37 años | Aprobada |
| Primer capítulo anterior a las rutas A y B | Aprobada |
| Desarrollo exclusivamente con HTML y CSS | Requisito obligatorio |
| Interacciones mediante hipervínculos | Establecida |
| Investigación concentrada en la sala inicial | Establecida |
| Puertas A y B situadas en el pasillo | Establecida |
| Presencia de un espejo | Establecida |
| Baño anexo o lavabo integrado | Pendiente |
| Acertijo de configuración eléctrica | Propuesta de IA |
| Doble sistema de alimentación | Propuesta de IA |

#### 8. Siguiente paso

Antes de redactar el guion, trabajaría específicamente en el diseño del misterio y del acertijo. No me gustaría que la solución consistiera simplemente en encontrar un papel que indicase qué botón pulsar. Sería demasiado mecánico y aportaría poco a la investigación.

Podríamos desarrollar tres tipos de acertijo compatibles con HTML y CSS:

Visual: relacionar símbolos presentes en distintos objetos.

Deductivo: interpretar varias pistas para identificar la configuración correcta.

Narrativo: reconstruir parcialmente lo ocurrido en el laboratorio para deducir cómo restablecer el sistema.

Me inclinaría por combinar el deductivo y el narrativo. Así, investigar el pasado del protagonista también serviría para avanzar físicamente por las instalaciones.

La idea es que ECOS siga siendo fundamentalmente una novela gráfica interactiva de misterio, con algunos elementos propios de una aventura gráfica, sin llegar a convertirse en un escape room en el que los acertijos tengan más importancia que la historia.

---

### 3.3. Respuesta de ChatGPT — sesión INT-02

ECOS — Mapa de interacciones del capítulo 1

Reto 3 · Diseño de interacciones · Sesión INT-02

Con tus decisiones ya podemos definir el recorrido completo del lector. La experiencia tendrá una introducción guiada, una fase de exploración libre, un acertijo principal y un cierre que introduce la futura ramificación narrativa.

Todas las interacciones que has planteado son viables mediante HTML y CSS, aunque algunas deberán simularse mediante diferentes estados predefinidos del escenario.

#### 1. Decisiones de interacción aprobadas

| Elemento | Decisión definitiva |
| --- | --- |
| Interacción con escenarios | Zonas interactivas y opciones textuales. |
| Perspectiva inicial | Primera persona durante la liberación. |
| Liberación de la camilla | Secuencia de acciones. |
| Exploración | Introducción lineal y exploración libre. |
| Zonas interactivas | Botones visibles sobre las ilustraciones. |
| Visualización de objetos | Ventanas emergentes y escenas independientes. |
| Contenido narrativo | Descripciones y pensamientos del protagonista. |
| Espejo | Baño anexo al laboratorio. |
| Interacciones del baño | Observar el reflejo y lavarse las manos. |
| Iluminación inicial | Luces de emergencia tenues. |
| Resolución del acertijo | Finaliza la exploración libre. |
| Laboratorio iluminado | Únicamente la puerta del pasillo permanece interactiva. |
| Final | Entrar por la puerta A o B, transición visual y mensaje de continuación. |
| Tecnología | Exclusivamente HTML y CSS. |

#### 2. Mapa general de interacciones

Mapa funcional del capítulo 1. Las conexiones de la exploración libre permiten regresar al laboratorio; las configuraciones incorrectas permiten repetir el acertijo.

#### 3. Fase 1 — Despertar y liberación

La idea de utilizar una perspectiva en primera persona me parece especialmente apropiada. El lector comenzaría experimentando las limitaciones físicas del protagonista antes de poder explorar el entorno.

ESTADO 01

Estado inicial

Ambas muñecas están sujetas. Solo una zona interactiva está habilitada.

ESTADO 02

Primera muñeca liberada

Se habilita la interacción con la segunda muñeca.

ESTADO 03

Segunda muñeca liberada

Se habilita la interacción con la correa del torso.

ESTADO 04

Liberación completa

El protagonista puede incorporarse y abandonar la camilla.

Boceto funcional de las zonas interactivas. No constituye una propuesta de ilustración definitiva.

¿Podemos hacer que tenga que pulsar varias veces?

Sí, podemos simularlo sin JavaScript. Tenemos dos alternativas:

| Método | Implementación | Complejidad |
| --- | --- | --- |
| Una pulsación por correa | Cada enlace conduce al siguiente estado. | Baja |
| Varias pulsaciones por correa | Cada pulsación conduce a un estado intermedio de forcejeo. | Media |

CSS también permite crear pequeñas animaciones de movimiento, vibración o tensión de las correas. Sin embargo, no dispone de un contador de pulsaciones convencional como JavaScript.

Propondría una pulsación por correa, acompañada de una breve animación de forcejeo. Conseguiríamos transmitir esfuerzo físico sin multiplicar innecesariamente las páginas ni las ilustraciones.

El orden concreto de las muñecas queda pendiente de aprobación.

#### 4. Fase 2 — Exploración libre del laboratorio

Una vez liberado, el protagonista intenta salir y descubre que la puerta está bloqueada. A partir de ese momento, comienza la exploración libre.

Las zonas interactivas estarán visibles directamente sobre la ilustración.

- 1
- Máquina experimental
- 2
- Fotografía familiar
- 3
- Periódico y documento técnico
- 4
- Terminal informático
- 5
- Baño anexo
- 6
- Cuadro eléctrico
- 7
- Puerta bloqueada
Esquema conceptual de la distribución de zonas interactivas. Las posiciones definitivas dependerán de la ilustración del laboratorio.

Funcionamiento de cada interacción

| Elemento | Resultado al pulsar | Presentación |
| --- | --- | --- |
| Máquina experimental | Examinar los daños y obtener una pista. | Detalle ampliado. |
| Fotografía familiar | Observar la imagen y conocer los pensamientos del protagonista. | Ventana emergente. |
| Periódico | Descubrir información sobre el virus ECOS. | Ventana emergente. |
| Documento técnico | Identificar los circuitos eléctricos. | Ventana emergente. |
| Terminal | Comprobar que no funciona. | Detalle ampliado. |
| Baño | Acceder al espacio anexo. | Escena independiente. |
| Cuadro eléctrico | Seleccionar una configuración. | Escena independiente. |
| Puerta bloqueada | Comprobar que continúa sin alimentación. | Descripción narrativa. |

Todos estos elementos podrán consultarse en cualquier orden.

Viabilidad de las zonas interactivas

Efectivamente, podemos utilizar coordenadas mediante CSS. La solución más adecuada sería colocar hipervínculos sobre la ilustración utilizando posicionamiento absoluto y coordenadas porcentuales.

Posición horizontal

62%

Posición vertical

40%

```css
position: absolute;
left: 62%;
top: 40%;
transform: translate(-50%, -50%);
```

Demostración del posicionamiento porcentual. Los controles son ilustrativos; los botones de ECOS tendrán coordenadas CSS fijas.

Si mantenemos la proporción de la ilustración, los botones conservarán su posición relativa al adaptar la imagen a diferentes tamaños de pantalla.

También podremos incorporar efectos visuales al pasar el cursor, pulsar o seleccionar mediante el teclado.

#### 5. Fase 2.1 — El baño anexo

La incorporación de lavarse las manos me parece interesante porque introduce una interacción cotidiana y humana en medio de un entorno desconocido. No todas las acciones tienen que servir para resolver un acertijo.

**Interacción 1 — Observar el espejo**

Escena independiente que muestra el rostro del protagonista. Sus pensamientos transmiten la incapacidad de reconocerse.

**Interacción 2 — Lavarse las manos**

Detalle de las manos bajo el grifo, acompañado de una posible animación del agua y un efecto sonoro.

**Interacción 3 — Regresar**

Volver al laboratorio para continuar la investigación.

El baño mantiene la iluminación tenue de emergencia. Las dos acciones son independientes y opcionales.

Hay dos cuestiones técnicas y narrativas que debemos tener en cuenta:

Suministro de agua: podemos establecer que el lavabo conserva agua corriente o dispone de un depósito independiente del suministro eléctrico.

Efectos sonoros: HTML permite reproducir archivos de audio mediante el elemento audio, pero los navegadores pueden bloquear la reproducción automática. Sin JavaScript, no podemos garantizar que el sonido se active exactamente al pulsar una zona interactiva.

La animación visual del agua sí puede realizarse mediante CSS o un recurso animado. El sonido se estudiará durante la producción multimedia.

#### 6. Fase 3 — Resolución del acertijo eléctrico

Conservamos exactamente las tres configuraciones que has aprobado.

PANEL DE DISTRIBUCIÓN ELÉCTRICA

Configuración 1

Nueva sobrecarga. Regresar al panel.

Configuración 2

Suministro restablecido. Acceso desbloqueado.

Configuración 3

La puerta sigue bloqueada. Regresar al panel.

Las consecuencias se muestran aquí únicamente para documentar el diseño. En ECOS no aparecerán antes de seleccionar una configuración.

La configuración correcta conducirá a una nueva página HTML que representa el laboratorio con el suministro restablecido.

No será necesario guardar variables ni comprobar qué objetos ha visitado el lector.

Cambio de estado del laboratorio

Antes del acertijoDespués del acertijo

Exploración libre

Todas las zonas de investigación están disponibles. La puerta permanece bloqueada.

Simulación de los dos estados predefinidos del laboratorio.

Esta solución encaja perfectamente con HTML y CSS: la segunda página simplemente no contendrá los hipervínculos correspondientes a los objetos investigables.

#### 7. Fase 4 — Pasillo y final del capítulo

El pasillo será el último escenario del capítulo. No incorporaría nuevos objetos investigables ni acertijos en este espacio.

Entrar por la izquierda

Entrar por la derecha

Propuesta conceptual del último escenario explorable.

Evitaría indicar al lector que una puerta corresponde a la ruta emocional y la otra a la científica. Esa información forma parte de nuestra planificación narrativa, pero el protagonista todavía no debería conocerla.

Al seleccionar cualquiera de las puertas, se produciría la transición final.

Apertura

Destello

Oscuridad

CONTINUARÁ...

Continuará

La transición puede realizarse con animaciones CSS mediante @keyframes. Utilizaría un único destello suave, evitando parpadeos repetidos y contemplando una alternativa para usuarios sensibles a las animaciones.

Las dos puertas podrían conducir a páginas finales independientes, aunque compartan el mismo diseño. Así quedaría preparada la arquitectura para incorporar los capítulos posteriores.

#### 8. Arquitectura preliminar de páginas HTML

Para comprobar que el proyecto sigue siendo viable, podemos traducir el mapa de interacciones a una primera arquitectura técnica.

| Archivo propuesto | Función |
| --- | --- |
| inicio.html | Sobrecarga y despertar. |
| camilla-01.html | Liberación de la primera muñeca. |
| camilla-02.html | Liberación de la segunda muñeca. |
| camilla-03.html | Liberación del torso. |
| puerta-bloqueada.html | Presentación del objetivo. |
| laboratorio.html | Exploración libre y ventanas emergentes. |
| maquina.html | Investigación de la máquina. |
| terminal.html | Inspección del terminal. |
| bano.html | Exploración del baño. |
| espejo.html | Descubrimiento del reflejo. |
| lavabo.html | Lavado de manos. |
| panel.html | Selección de configuración. |
| error-01.html | Consecuencia de la sobrecarga. |
| error-02.html | Consecuencia de la falta de alimentación. |
| laboratorio-activo.html | Laboratorio iluminado. |
| pasillo.html | Elección entre las dos puertas. |
| final-a.html | Cierre de la ruta A. |
| final-b.html | Cierre de la ruta B. |

Páginas HTML

18

Estimación inicial

Escenarios principales

3

Laboratorio, baño y pasillo

JavaScript

0

No necesario

Esta arquitectura es orientativa. Algunas páginas podrían unificarse utilizando :target y otros mecanismos CSS. Tampoco significa que tengamos que generar 18 ilustraciones diferentes: reutilizaremos fondos, detalles, encuadres y variantes de iluminación.

#### 9. Limitaciones técnicas asumidas

| Funcionalidad | Viabilidad con HTML y CSS |
| --- | --- |
| Zonas interactivas sobre imágenes | Viable |
| Coordenadas adaptables | Viable |
| Liberación secuencial | Viable |
| Ventanas emergentes | Viable mediante CSS |
| Exploración libre | Viable |
| Acertijo con respuestas predefinidas | Viable |
| Cambio de iluminación | Viable |
| Animaciones y transiciones | Viable |
| Reproducción automática de sonidos | Limitada por el navegador |
| Registro persistente de objetos visitados | No previsto |
| Contador dinámico de pulsaciones | Requiere simular estados |

La principal limitación narrativa que estamos aceptando es que el lector puede resolver el acertijo sin haber investigado todos los objetos. Una vez resuelto, perderá la posibilidad de consultar aquellos que haya omitido mediante la navegación normal de la experiencia.

También podrá utilizar el botón de retroceso del navegador, algo que no podemos impedir de manera fiable con HTML y CSS. Considero que ambas limitaciones son asumibles para el prototipo.

#### 10. Estado del desarrollo

| Estructura narrativa | Completada |
| --- | --- |
| Selección de interacciones | Aprobada por el usuario |
| Mapa de interacciones | Elaborado, pendiente de validación |
| Desarrollo del guion | Siguiente fase |
| Guion técnico y multimedia | Pendiente |
| Producción de recursos | Pendiente |
| Desarrollo del prototipo | Pendiente |

Las decisiones adicionales que he propuesto sin tu aprobación expresa son la pulsación única por correa acompañada de animación, el suministro independiente de agua, la ausencia de nuevos objetos en el pasillo y la arquitectura de 18 páginas. No las considero todavía definitivas.

#### 11. Siguiente fase — Desarrollo del guion

Considero que, una vez validado este mapa, ya podemos pasar al guion sin necesidad de seguir ampliando las interacciones.

Antes de comenzar a escribirlo, queda una decisión narrativa importante: la voz del protagonista.

Podríamos utilizar:

Primera persona: el lector experimenta directamente los pensamientos del protagonista.

Tercera persona: un narrador describe las acciones y emociones del personaje.

Narración híbrida: descripciones ambientales en tercera persona y pensamientos del protagonista en primera persona.

Me inclinaría por la narración híbrida. Permitiría combinar una ambientación cinematográfica con momentos de introspección, especialmente durante el despertar, la observación de la fotografía y la escena del espejo.

A partir de ahí, desarrollaría el guion progresivamente, escena por escena, comenzando por la sobrecarga eléctrica, el despertar y la liberación de la camilla, para que podamos revisar el tono narrativo antes de redactar el resto del capítulo.

---

### 3.4. Respuesta de ChatGPT — sesión GUI-01

ECOS — Desarrollo del guion

Reto 3 · Producción narrativa · Sesión GUI-01

Con la estructura narrativa y el mapa de interacciones definidos, comenzamos la redacción del guion del primer capítulo.

En esta fase desarrollaremos los textos que experimentará el lector: narraciones, pensamientos, diálogos, descripciones de objetos y respuestas a sus acciones.

Trabajaremos por bloques para poder revisar el tono narrativo antes de extenderlo al resto de la experiencia.

#### 1. Estilo y criterios narrativos

Propongo utilizar una narración híbrida, diferenciando tres tipos de contenido:

| Tipo de texto | Perspectiva | Función |
| --- | --- | --- |
| Narración | Tercera persona | Describir acontecimientos y sensaciones. |
| Pensamientos | Primera persona | Transmitir las emociones y dudas del protagonista. |
| Acciones interactivas | Infinitivo | Indicar las acciones disponibles para el lector. |
| Documentos | Variable | Aportar información sobre el universo de ECOS. |
| Respuestas del entorno | Descriptiva | Comunicar las consecuencias de las interacciones. |

El tono será introspectivo, inquietante y cinematográfico. Utilizaremos frases relativamente breves, silencios y revelaciones progresivas.

También evitaremos describir excesivamente aquello que ya muestran las ilustraciones. El texto deberá complementar la imagen, no repetirla.

#### 2. Organización del guion

01

El despertar y la liberación

Sobrecarga, amnesia, camilla y puerta bloqueada.

Bloque actual

02

La investigación del laboratorio

Máquina, fotografía, periódico, terminal y documentos.

03

El reflejo

Baño anexo, espejo y lavado de manos.

04

El restablecimiento eléctrico

Acertijo, respuestas incorrectas y resolución.

05

Las dos puertas

Pasillo, decisión y cierre del capítulo.

Capítulo 1 — El despertar

Primera versión del guion narrativo.

**Escena 01. La sobrecarga**

GUI-01.01 · Introducción audiovisual

E C O S

CAPÍTULO I — EL DESPERTAR

**Descripción de la escena**

La pantalla permanece completamente oscura. Un zumbido eléctrico rompe el silencio. Su intensidad aumenta progresivamente hasta convertirse en un sonido irregular e inestable.

Una descarga repentina interrumpe el funcionamiento de la máquina.

Un destello ilumina brevemente la pantalla.

Después, silencio.

Se escucha una respiración débil y entrecortada.

**Narración visible**

Primero fue el ruido.

Después, la oscuridad.

Y entonces... el dolor.

Interacción disponible: despertar.

Consecuencia: transición hacia la perspectiva del protagonista.

Intención narrativa: introducir al lector directamente en el acontecimiento que desencadena la historia, sin explicar todavía la naturaleza del experimento.

**Escena 02. Recuperar la consciencia**

GUI-01.02 · Introducción lineal

**Descripción de la escena**

Desde una perspectiva en primera persona, el protagonista abre lentamente los ojos. Su visión es borrosa. Sobre él se distingue un techo deteriorado, atravesado por cables y conductos metálicos.

Una tenue iluminación de emergencia permite reconocer algunas formas del entorno.

**Narración**

Abre los ojos con dificultad.

Le pesa la cabeza. Tiene la garganta seca y una extraña sensación de vacío.

Intenta recordar cómo ha llegado hasta allí.

No encuentra nada.

**Pensamientos del protagonista**

¿Dónde estoy?

¿Qué ha pasado?

No... no recuerdo nada.

Intenta incorporarse, pero algo se lo impide.

**Pensamiento**

¿Qué demonios...?

Interacción disponible: mirar hacia abajo.

Consecuencia: descubre que está sujeto a una camilla.

**Escena 03. Las sujeciones**

GUI-01.03 · Primera interacción física

Boceto de perspectiva y primera zona interactiva.

**Narración**

Dos correas mantienen sus muñecas inmovilizadas. Una tercera atraviesa su torso.

A su alrededor, varios cables cuelgan de una máquina que ha dejado de funcionar.

**Pensamientos del protagonista**

¿Por qué estoy atado?

Tengo que salir de aquí.

**Escena 03.1. Liberar la primera muñeca**

Interacción: forcejear con la correa.

**Respuesta narrativa**

Tira del brazo. La correa cede ligeramente.

Vuelve a intentarlo hasta conseguir deslizar la mano fuera de la sujeción.

**Pensamiento**

Vamos...

La primera mano queda libre y se habilita la siguiente zona interactiva.

**Escena 03.2. Liberar la segunda muñeca**

Interacción: desabrochar la segunda correa.

**Respuesta narrativa**

Con la mano libre, manipula el cierre de la otra sujeción.

Sus dedos tiemblan, pero finalmente consigue abrirlo.

**Pensamiento**

Ya casi está.

**Escena 03.3. Liberar el torso**

Interacción: retirar la correa del torso.

**Respuesta narrativa**

Desabrocha la última correa y se incorpora lentamente.

Un intenso mareo le obliga a permanecer sentado durante unos segundos.

**Pensamiento**

Tranquilo... respira.

Interacción disponible: levantarse de la camilla.

Consecuencia: primera visión general del laboratorio.

**Escena 04. Un lugar desconocido**

GUI-01.04 · Presentación del escenario principal

**Descripción de la escena**

El protagonista contempla el laboratorio. Hay equipos científicos, una mesa de trabajo, documentos dispersos y una máquina experimental conectada a la camilla.

El lugar presenta signos de deterioro, aunque algunos objetos sugieren que ha sido utilizado recientemente.

Las luces de emergencia apenas consiguen iluminar la estancia.

**Narración**

El frío del suelo atraviesa sus pies descalzos.

El aire huele a humedad y plástico quemado.

No hay nadie.

Recorre la estancia con la mirada, buscando algo que le resulte familiar. Un objeto, una voz, cualquier recuerdo.

Nada.

**Pensamientos del protagonista**

¿Un hospital?

No... esto no parece un hospital.

Tiene que haber alguien más.

Interacción disponible: acercarse a la puerta.

Consecuencia: descubrimiento del acceso bloqueado.

**Escena 05. La puerta bloqueada**

GUI-01.05 · Presentación del objetivo principal

**Descripción de la escena**

Una puerta metálica separa el laboratorio del pasillo. Junto a ella hay un dispositivo electrónico de apertura que permanece apagado.

Interacción: intentar abrir la puerta.

**Respuesta narrativa**

Acciona el mecanismo de apertura.

No ocurre nada.

Empuja la puerta con ambas manos, pero esta permanece inmóvil.

**Diálogo del protagonista**

—¿Hola? ¿Hay alguien ahí?

Silencio.

**Pensamientos**

El sistema no responde.

Quizá sea por el corte de electricidad.

Tiene que haber alguna forma de abrirla.

Objetivo narrativo que se presenta al lector:

OBJETIVO

Encuentra una forma de abrir la puerta.

Interacción disponible: explorar el laboratorio.

Consecuencia: se habilitan todas las zonas interactivas de la sala y comienza la exploración libre.

#### 3. Diferenciación entre narración y guion técnico

Para mantener una organización clara durante la producción, cada escena tendrá una correspondencia entre su contenido narrativo y sus necesidades interactivas.

| Escena | Acción del lector | Resultado |
| --- | --- | --- |
| 01. Sobrecarga | Despertar | Recuperación de la consciencia. |
| 02. Consciencia | Mirar hacia abajo | Descubrimiento de las correas. |
| 03.1. Primera muñeca | Forcejear | Primera mano liberada. |
| 03.2. Segunda muñeca | Desabrochar | Segunda mano liberada. |
| 03.3. Torso | Retirar correa | Liberación completa. |
| 04. Laboratorio | Acercarse a la puerta | Inspección del acceso. |
| 05. Puerta | Intentar abrir | Descubrimiento del problema. |
| Transición | Explorar | Inicio de la navegación libre. |

Cada acción podrá implementarse mediante hipervínculos y estados predefinidos, sin utilizar JavaScript.

#### 4. Evolución emocional del protagonista

Curva conceptual de tensión narrativa durante la introducción.

La intención es que el protagonista no mantenga constantemente el mismo estado emocional. La tensión aumenta al descubrir las sujeciones, disminuye cuando consigue liberarse y vuelve a crecer al comprender que está encerrado.

#### 5. Valoración crítica de esta primera versión

He tomado algunas decisiones creativas que todavía requieren tu validación:

- Utilizar una narración híbrida, combinando tercera persona y pensamientos en primera persona.
- Introducir el dolor, el mareo y la sequedad de garganta como consecuencias inmediatas del procedimiento.
- Hacer que la primera correa ceda mediante el forcejeo y que las restantes puedan desabrocharse.
- Incorporar un breve diálogo en el que el protagonista intenta comunicarse con alguien.
- Mostrar explícitamente el objetivo de abrir la puerta.
Hay que tener especial cuidado con las sensaciones físicas del despertar: no deberían confundirse con los síntomas del virus ECOS, puesto que, según el argumento original, el tratamiento aparentemente ha funcionado.

Tampoco he revelado su nombre, profesión, edad exacta, relación familiar ni la naturaleza del experimento. Esa información deberá descubrirse progresivamente.

#### 6. Registro de cocreación

| Aspecto | Registro |
| --- | --- |
| Sesión | GUI-01 |
| Herramienta | ChatGPT — GPT-6.2 |
| Objetivo | Redactar la introducción narrativa del capítulo. |
| Base creativa | Estructura narrativa y mapa de interacciones aprobados. |
| Resultado | Primera versión de cinco escenas narrativas. |
| Restricciones | Compatibilidad con HTML y CSS, sin JavaScript. |
| Estado | Pendiente de revisión humana. |

Antes de continuar con el bloque de investigación del laboratorio, revisaría especialmente el estilo de los textos.

He optado por un lenguaje cinematográfico, con frases breves y pensamientos naturales, evitando tanto una narración excesivamente literaria como una sucesión de instrucciones propias de un videojuego.

¿Te convence este equilibrio entre narración en tercera persona y pensamientos en primera persona, o preferirías una experiencia todavía más inmersiva, narrada íntegramente desde la perspectiva del protagonista?

---

---

<a id="4-visual"></a>
## 4. Dirección artística y producción visual (ChatGPT y Gemini)

**Creación de ECOS · 02. Producción visual**

### 4.1. Prompt del usuario — apertura de la conversación visual

ECOS — Dirección artística y producción visual

Actúa como especialista en dirección artística, diseño de escenarios, arte conceptual, composición cinematográfica, ilustración digital y generación de imágenes mediante inteligencia artificial.

Esta conversación estará dedicada a la planificación y producción visual del primer capítulo de ECOS, correspondiente al Reto 3 de la asignatura de Inteligencia Artificial Generativa.

**Contexto**

Utiliza como referencia las instrucciones generales del proyecto, la documentación de los retos anteriores y el guion aprobado del primer capítulo.

La fase narrativa ha finalizado y ahora debemos trasladar su contenido a imágenes, manteniendo la identidad visual y las decisiones creativas previamente establecidas.

**Objetivo principal**

Crear los recursos visuales necesarios para el primer capítulo de ECOS, garantizando la coherencia espacial, narrativa, estética y cinematográfica entre todas las ilustraciones.

No quiero generar imágenes independientes sin una referencia común. Quiero construir primero los espacios físicos en los que transcurre la historia y, posteriormente, representar las escenas desde las perspectivas que requiera el guion.

**Metodología de producción**

Trabajaremos progresivamente en las siguientes etapas:

- Análisis de los escenarios presentes en el guion.
- Definición de la distribución espacial de cada escenario.
- Consolidación de las referencias visuales existentes.
- Creación de imágenes maestras de los escenarios.
- Definición de personajes, mobiliario y objetos relevantes.
- Planificación de las perspectivas y encuadres de cada escena.
- Generación de ilustraciones narrativas.
- Comparación de resultados entre ChatGPT y Gemini.
- Evaluación, corrección e iteración.
- Selección de los recursos definitivos.

**Criterios de consistencia visual**

Durante la generación de imágenes deberemos mantener:

- La arquitectura y distribución de los espacios.
- La posición relativa de puertas, mobiliario y objetos.
- Las dimensiones y proporciones de los elementos.
- La apariencia de los personajes.
- Los materiales, texturas y acabados.
- La iluminación y la paleta cromática.
- La perspectiva y continuidad espacial.
- La identidad artística de ECOS.
- La correspondencia entre las imágenes y los acontecimientos del guion.
Los cambios visuales deberán responder a acontecimientos narrativos o decisiones creativas previamente aprobadas.

**Experimentación comparativa**

La producción visual se realizará utilizando ChatGPT y Gemini.

Para poder comparar ambas herramientas, prepararemos prompts y referencias visuales equivalentes siempre que sea posible.

No generaremos todos los recursos de una sola vez. Trabajaremos individualmente o mediante pequeños grupos de imágenes, evaluando los resultados antes de continuar.

Documentaremos los prompts, las referencias, las generaciones iniciales, los errores, las correcciones y las decisiones de selección.

**Primera tarea**

Antes de generar ninguna imagen, quiero mostrarte cómo imagino los espacios físicos en los que transcurre el primer capítulo de ECOS.

Te proporcionaré referencias visuales, bocetos, esquemas, descripciones e indicaciones sobre la distribución de los escenarios.

Quiero que me ayudes a analizar y consolidar estas referencias para establecer una base espacial y visual coherente que podamos utilizar durante toda la producción.

No generes todavía ilustraciones ni establezcas nuevos diseños definitivos. Espera a que te proporcione las referencias y trabajemos conjuntamente en la definición de los escenarios.

---

*….primer plano:*

### 4.2. Prompt — plano isométrico inicial

Genera una representación visual arquitectónica y conceptual del interior de un búnker subterráneo para ECOS, una novela gráfica interactiva de ciencia ficción, misterio y suspense psicológico.

El objetivo de esta imagen es establecer una referencia espacial y estética coherente que permita generar posteriormente diferentes ilustraciones, perspectivas y encuadres de los mismos escenarios sin perder la continuidad visual.

**Distribución espacial del búnker**

Representa el búnker mediante una perspectiva isométrica seccionada, eliminando el techo y parte de las paredes para visualizar claramente la distribución interior y las conexiones entre las siguientes estancias:

#### 1. Laboratorio principal

Es el escenario central del primer capítulo, donde el protagonista recupera la consciencia. Debe contener:

- Una camilla médica con correas de sujeción en las muñecas y el torso.
- Una máquina experimental conectada a la camilla mediante cables y componentes electrónicos.
- Una mesa de trabajo con documentos científicos, un periódico y una fotografía familiar.
- Un terminal informático.
- Equipamiento científico y mobiliario metálico deteriorado.
- Un cuadro de distribución eléctrica accesible.
- Una puerta que comunica directamente con un pequeño baño anexo.
- Una puerta metálica con un mecanismo electrónico de apertura que comunica con el pasillo.
La distribución debe permitir que el protagonista se desplace libremente por la estancia y examine los diferentes elementos.

#### 2. Baño anexo

Pequeña estancia de carácter funcional, conectada directamente con el laboratorio. Contiene un lavabo, un espejo y tuberías visibles. Presenta signos de humedad, desgaste y deterioro.

#### 3. Pasillo

Pasillo estrecho de hormigón y metal, conectado con el laboratorio mediante la puerta de apertura electrónica. Debe transmitir una sensación de aislamiento e incertidumbre.

En el pasillo se encuentran dos puertas diferenciadas:

Puerta A: acceso a la habitación de aislamiento de la hija del protagonista.

Puerta B: acceso a la habitación personal del científico.

Estas dos habitaciones pertenecen a capítulos posteriores, por lo que únicamente deben representarse sus accesos, sin revelar ni desarrollar sus interiores.

**Identidad visual y dirección artística**

- Ilustración digital semirrealista con acabado pictórico y líneas finas, propia de una novela gráfica de ciencia ficción adulta.
- Estética oscura, cinematográfica, industrial y claustrofóbica.
- Paleta cromática fría y desaturada, con predominio de azules grisáceos, grises metálicos y tonos de hormigón.
- Paredes deterioradas, manchas de humedad, superficies desgastadas, pequeñas zonas de oxidación, tuberías y cableado visible.
- Tecnología científica funcional y creíble, evitando diseños excesivamente futuristas.
- Sensación de abandono, aislamiento, misterio e incertidumbre.
- Iluminación tenue de emergencia, con sombras profundas y suficiente visibilidad para comprender la distribución arquitectónica.

**Composición y coherencia espacial**

La arquitectura debe resultar físicamente creíble. Mantén proporciones realistas entre las estancias, el mobiliario, las puertas y los elementos tecnológicos.

Representa claramente las conexiones entre el laboratorio, el baño y el pasillo. Evita puertas que conduzcan a lugares incoherentes, elementos duplicados, objetos flotantes o estructuras arquitectónicas imposibles.

La posición de cada elemento debe quedar claramente establecida para poder utilizar esta imagen como referencia en futuras generaciones desde diferentes ángulos y perspectivas.

**Restricciones**

- No incluir personajes, elementos de interfaz, botones interactivos, títulos, logotipos ni anotaciones textuales.
- No incorporar habitaciones adicionales, armas, criaturas, elementos sobrenaturales, hologramas ni una estética cyberpunk exagerada.
- No representar un laboratorio moderno, limpio o recién construido.
- Generar una única ilustración panorámica horizontal, en formato 16:9, con un elevado nivel de detalle y una perspectiva isométrica seccionada que permita comprender la organización espacial del conjunto.

### 4.3. Referencia a Gemini

**Gemini:**

### 4.4. Prompt de corrección — plano isométrico

Utiliza la imagen generada anteriormente como referencia y realiza las siguientes correcciones, manteniendo la perspectiva isométrica seccionada, el estilo artístico y la coherencia espacial del búnker de ECOS.

#### 1. Distribución arquitectónica y conexión entre estancias

La puerta metálica principal del laboratorio debe comunicar directamente con el pasillo.

El pasillo debe ser físicamente accesible desde el laboratorio a través de esta puerta.

El baño debe permanecer como una estancia anexa con acceso directo desde el laboratorio.

El pasillo debe contener las dos puertas correspondientes a las futuras ramificaciones narrativas.

Asegúrate de que todas las conexiones entre estancias sean arquitectónicamente coherentes.

#### 2. Estética y estado de conservación

El búnker no tiene que estar sucio, abandonado ni excesivamente deteriorado.

Reduce considerablemente las manchas de humedad, la suciedad, el óxido y los desperfectos.

Representa un espacio científico subterráneo funcional, austero y relativamente bien conservado, con ligeros signos de uso.

Utiliza una paleta cromática fría y desaturada, con predominio de tonalidades verdes grisáceas, grises metálicos y hormigón.

La sensación de misterio, aislamiento e inquietud debe proceder principalmente de la iluminación, la composición y la atmósfera cromática, no de la suciedad ni del deterioro.

Mantén una iluminación tenue de emergencia con una suave dominante verde grisácea.

#### 3. Puerta metálica de acceso al pasillo

La puerta que conecta el laboratorio con el pasillo funciona mediante un mecanismo de apertura eléctrico.

No requiere contraseña, código, tarjeta de acceso ni ningún sistema de identificación.

No debe incluir teclados numéricos ni dispositivos de seguridad biométrica.

Su funcionamiento depende exclusivamente del suministro eléctrico: cuando no recibe electricidad, permanece cerrada; cuando se restablece el suministro, puede abrirse.

Representa un mecanismo de apertura sencillo y funcional.

#### 4. Elementos que deben mantenerse

Conserva la camilla médica con sus correas, la máquina experimental, la mesa de trabajo, la fotografía familiar, el periódico, los documentos científicos, el terminal informático, el cuadro eléctrico, el baño con lavabo y espejo, y las dos puertas del pasillo.

Mantén el estilo de ilustración digital semirrealista, con acabado pictórico, líneas finas y ambientación cinematográfica de ciencia ficción y misterio.

No rediseñes completamente el búnker ni introduzcas elementos o estancias adicionales. Aplica únicamente las correcciones indicadas, preservando la identidad visual y la distribución de los elementos que no requieren modificaciones.

### 4.5. Prompt — vista panorámica del laboratorio

Utiliza la representación isométrica del búnker que hemos generado y aprobado anteriormente como referencia arquitectónica, espacial y estética para crear una nueva ilustración correspondiente al primer capítulo de ECOS.

**Objetivo de la imagen**

Representar el interior del laboratorio durante la fase de exploración libre, después de que el protagonista haya conseguido liberarse de la camilla y haya descubierto que la puerta de acceso al pasillo permanece bloqueada debido al corte del suministro eléctrico.

**Perspectiva y composición**

Genera una vista panorámica del interior del laboratorio desde la perspectiva de una persona de pie dentro de la estancia, a la altura de los ojos.

Utiliza un encuadre amplio y cinematográfico que permita contemplar la mayor parte del laboratorio.

No utilices una perspectiva isométrica, cenital ni seccionada. Debe transmitir la sensación de encontrarse físicamente dentro del escenario.

Respeta fielmente la distribución arquitectónica, las proporciones, el mobiliario y la ubicación de los elementos establecidos en la imagen de referencia.

Evita deformaciones excesivas de la perspectiva o del espacio.

**Elementos que deben aparecer**

Todos los siguientes elementos deben ser visibles, reconocibles y estar suficientemente diferenciados entre sí:

- La camilla médica vacía, con las correas de sujeción abiertas tras la liberación del protagonista.
- La máquina experimental conectada a la camilla, apagada tras la sobrecarga eléctrica.
- La mesa de trabajo con la fotografía familiar, el periódico y los documentos técnicos.
- El terminal informático, con la pantalla completamente apagada.
- El cuadro de distribución eléctrica.
- La puerta de acceso al baño anexo.
- La puerta metálica cerrada que comunica directamente con el pasillo.
- El mobiliario, las estanterías, el instrumental científico, las tuberías y el cableado presentes en la referencia original.
La puerta metálica funciona mediante electricidad y no requiere contraseña, código ni tarjeta de acceso. Su mecanismo de apertura permanece apagado.

**Iluminación y atmósfera**

El suministro eléctrico principal del laboratorio está interrumpido.

La estancia debe estar iluminada única y exclusivamente por las luces de emergencia, alimentadas mediante un sistema auxiliar.

- Iluminación tenue, fría y desaturada.
- Predominio de tonalidades verdes grisáceas.
- Sombras profundas y suaves contrastes lumínicos.
- Luces principales del techo apagadas.
- Pantallas, indicadores electrónicos y lámparas de escritorio apagados.
- Ausencia de luz natural.
- Sensación de silencio, aislamiento, misterio e incertidumbre.
Aunque la iluminación sea escasa, todos los elementos investigables deben distinguirse suficientemente. Evita una oscuridad excesiva que dificulte la exploración visual del escenario.

El laboratorio debe conservar su aspecto funcional, austero y relativamente bien conservado. No debe parecer un espacio en ruinas, sucio o abandonado durante décadas. La inquietud debe proceder principalmente de la atmósfera y la iluminación.

**Estilo artístico**

Mantén exactamente la identidad visual de la imagen de referencia:

- Ilustración digital semirrealista.
- Acabado pictórico y líneas finas.
- Estética de novela gráfica adulta de ciencia ficción y misterio.
- Materiales y texturas creíbles.
- Ambientación industrial y cinematográfica.
- Paleta cromática verde grisácea y desaturada.
- Tecnología científica funcional, sin elementos excesivamente futuristas.

**Restricciones**

- No incluir personajes ni partes del cuerpo del protagonista.
- No incluir botones de interactividad.
- No incluir círculos, puntos luminosos, flechas ni indicadores sobre los objetos.
- No resaltar artificialmente los elementos investigables.
- No incluir textos superpuestos, menús, iconos, marcos ni elementos de interfaz.
- No modificar la distribución arquitectónica del búnker.
- No añadir nuevas puertas, habitaciones ni objetos innecesarios.
- No mostrar el interior del pasillo a través de la puerta metálica cerrada.
La imagen debe ser una ilustración limpia del escenario, preparada para incorporar posteriormente las zonas interactivas mediante HTML y CSS.

**Especificaciones técnicas**

- Formato panorámico horizontal.
- Relación de aspecto 16:9.
- Resolución objetivo de 1920 × 1080 píxeles.
- Composición optimizada para una novela gráfica interactiva para web.
- Elevado nivel de detalle y suficiente legibilidad visual.
Genera una única ilustración del laboratorio en su estado de emergencia, manteniendo la máxima coherencia arquitectónica y artística con la imagen de referencia.

---

---

<a id="5-desarrollo"></a>
## 5. Desarrollo web (Google Antigravity)

**Antigravity:**

### 5.1. Prompt — contextualización de Antigravity

ECOS — Contextualización del proyecto y metodología de desarrollo web

#### 1. Contexto del proyecto

ECOS es una novela gráfica interactiva de ciencia ficción, misterio y suspense psicológico, desarrollada como proyecto universitario para la asignatura de Inteligencia Artificial Generativa.

Actualmente, el proyecto se encuentra en el Reto 3, correspondiente a la producción multimedia y al desarrollo de un prototipo web funcional.

El alcance del prototipo se limita exclusivamente al primer capítulo.

#### 2. Estado actual del proyecto

Las siguientes fases de producción ya han sido completadas:

- Conceptualización y planificación general.
- Desarrollo narrativo y guion del primer capítulo.
- Diseño de las interacciones.
- Producción de las principales ilustraciones mediante ChatGPT y Gemini.
La producción sonora se realizará posteriormente mediante ElevenLabs, una vez que el prototipo web sea funcional.

#### 3. Descripción de la experiencia

ECOS combina:

- Narrativa textual.
- Ilustraciones digitales.
- Exploración de escenarios.
- Inspección de objetos.
- Interacciones narrativas.
- Resolución de acertijos.
- Decisiones del lector.
- Ambientación sonora.
El protagonista despierta sin recuerdos en un laboratorio subterráneo y debe explorar su entorno para comprender qué ha sucedido.

El primer capítulo se divide en cuatro fases:

- Despertar y liberación de la camilla.
- Exploración libre del laboratorio e inspección de objetos.
- Exploración opcional del baño anexo.
- Restablecimiento del suministro eléctrico, acceso al pasillo y decisión final entre dos puertas.
El capítulo termina con la elección de una de las dos puertas y el mensaje «Continuará...».

#### 4. Identidad visual

El diseño web debe respetar la identidad artística establecida durante las fases anteriores:

- Estética oscura, cinematográfica e inmersiva.
- Tonalidades verdes grisáceas, frías y desaturadas.
- Ambientación de ciencia ficción y misterio psicológico.
- Interfaz minimalista e intuitiva.
- Protagonismo de las ilustraciones y la narrativa.
- Diseño adaptable a ordenadores, tabletas y dispositivos móviles.
- Las ilustraciones principales utilizan una relación de aspecto horizontal 16:9.
- Las zonas interactivas se incorporarán mediante código sobre las ilustraciones, ya que las imágenes originales no contienen elementos de interfaz.

#### 5. Restricciones técnicas

- El desarrollo del prototipo se realizará mediante HTML y CSS.
- No utilizar JavaScript sin mi autorización expresa.
- No incorporar frameworks ni dependencias externas sin consultarme.
- Priorizar código semántico, organizado, reutilizable y comprensible.
- Mantener una estructura de archivos clara.
- Aplicar criterios de accesibilidad y diseño responsive.
- Optimizar la carga de los recursos multimedia.
- Prever la posterior incorporación de recursos sonoros.
- Respetar las proporciones originales de las ilustraciones.
- Si alguna interacción no puede implementarse adecuadamente mediante HTML y CSS, explica las limitaciones y presenta alternativas antes de tomar decisiones.

#### 6. Rol de la inteligencia artificial

Actúa como asistente técnico especializado en desarrollo web, diseño interactivo, accesibilidad y experiencia de usuario.

Mi intención es participar activamente en la programación y comprender el funcionamiento del código.

Tu función será:

- Ayudarme a planificar la arquitectura web.
- Resolver dudas técnicas.
- Proponer alternativas de implementación.
- Revisar y explicar el código.
- Detectar errores.
- Facilitar tareas concretas de programación.
- Identificar problemas de accesibilidad, rendimiento y usabilidad.
- No debes sustituir mi criterio creativo ni mi responsabilidad sobre el desarrollo.

#### 7. Metodología de trabajo

Trabajaremos mediante un proceso progresivo, colaborativo e iterativo.

- No desarrolles todo el proyecto mediante una única generación.
- Divide las tareas complejas en etapas manejables.
- Explica las decisiones técnicas relevantes.
- Presenta alternativas cuando existan diferentes soluciones.
- No modifiques archivos ni implementes funcionalidades sin mi autorización.
- No alteres decisiones narrativas, visuales o técnicas previamente aprobadas.
- Permite que revise y valide los resultados antes de continuar.
- No introduzcas funcionalidades innecesarias.

#### 8. Documentación académica

La experimentación con inteligencia artificial forma parte de los objetivos académicos del proyecto.

Por ello, es importante identificar y documentar:

- Instrucciones y prompts utilizados.
- Propuestas técnicas.
- Fragmentos de código generados.
- Problemas y limitaciones.
- Errores detectados.
- Iteraciones y correcciones.
- Decisiones humanas.
- Ventajas e inconvenientes de la asistencia mediante IA.
No inventes resultados de experimentaciones ni conclusiones sobre el funcionamiento del prototipo.

#### 9. Documentación de referencia

Durante el desarrollo te proporcionaré el guion definitivo, los wireframes, los mockups, el mapa de interacciones y los recursos visuales necesarios.

Estos materiales deben constituir la referencia principal para la implementación.

Si detectas contradicciones, información insuficiente o decisiones pendientes, comunícamelo antes de continuar.

#### 10. Instrucción inicial

Por el momento, esta conversación tiene exclusivamente una finalidad de contextualización.

No generes código, no crees archivos, no instales dependencias y no comiences a desarrollar el prototipo.

Analiza la información proporcionada, confirma tu comprensión del proyecto e identifica posibles cuestiones técnicas que debamos resolver antes de iniciar el desarrollo.

Espera mis siguientes instrucciones.

---

**Antigravity:**

### 5.2. Prompt — planificación de la arquitectura

Vamos a comenzar el desarrollo web de ECOS.

En el espacio de trabajo tienes acceso a tres documentos fundamentales:

CONTEXTO_ECOS.md: contexto general, objetivos, identidad creativa y metodología de trabajo.

ECOS_GUION.md: guion narrativo definitivo del primer capítulo.

ECOS_MAPA_INTERACCIONES.md: estructura funcional, navegación e interacciones previstas.

#### 1. Contextualización

Lee íntegramente los tres documentos antes de realizar cualquier propuesta.

Necesito que comprendas el proyecto, su alcance académico, su identidad visual, la estructura narrativa y las restricciones técnicas.

Si encuentras contradicciones entre los documentos, identifícalas y comunícamelas antes de tomar decisiones. El guion definitivo será la referencia principal para el contenido narrativo.

#### 2. Objetivo de esta sesión

Realizar una planificación de la arquitectura web necesaria para implementar el primer capítulo completo de ECOS: «El despertar».

Quiero determinar cuántas páginas HTML necesitamos realmente para desarrollar una experiencia funcional, coherente y navegable.

#### 3. Análisis funcional

Analiza todas las escenas, acciones, transiciones e interacciones del capítulo:

- Introducción y despertar.
- Liberación secuencial de la camilla.
- Presentación del laboratorio.
- Intento de apertura de la puerta bloqueada.
- Exploración libre.
- Inspección de objetos y documentos.
- Exploración del baño anexo.
- Resolución del acertijo eléctrico y sus tres posibles configuraciones.
- Laboratorio con el suministro eléctrico restablecido.
- Exploración del pasillo.
- Elección entre las dos puertas.
- Cierre del capítulo.
Diferencia entre:

- Páginas HTML independientes.
- Estados interactivos de una misma página.
- Ventanas emergentes.
- Transiciones visuales.
- Componentes reutilizables.
No presupongas que cada escena necesita una página independiente.

#### 4. Propuesta de arquitectura

Presenta una tabla detallada que incluya:

- Identificador de la página.
- Nombre de archivo HTML propuesto.
- Escena o escenas del guion asociadas.
- Función narrativa.
- Ilustraciones necesarias.
- Interacciones disponibles.
- Páginas de origen y destino.
- Justificación de por qué necesita o no una página independiente.
Indica el número total de páginas HTML necesarias para el capítulo y el número de estados interactivos adicionales.

Diferencia las páginas estrictamente necesarias de las opcionales.

No incluyas el desarrollo de capítulos posteriores.

#### 5. Mapa de navegación

Genera un diagrama de flujo mediante Mermaid que represente la arquitectura propuesta.

El diagrama debe permitir comprender:

- La introducción lineal.
- Las conexiones de la exploración libre.
- Las interacciones opcionales.
- Los recorridos de retorno.
- Las configuraciones incorrectas del acertijo.
- La resolución correcta.
- Las dos rutas finales.
Comprueba que no existan páginas sin salida, conexiones incoherentes ni recorridos que impidan completar el capítulo.

#### 6. Restricciones técnicas

La implementación se realizará exclusivamente mediante HTML y CSS.

Prioriza:

- Hipervínculos.
- Estados predefinidos.
- Selectores CSS como :target, cuando sean apropiados.
- Componentes reutilizables.
- Hojas de estilo compartidas.
- Accesibilidad.
- Diseño responsive.
- Facilidad de mantenimiento.
No introduzcas JavaScript, frameworks ni dependencias externas.

La producción visual principal ya está completada. Prioriza la reutilización de las ilustraciones existentes e identifica posibles recursos adicionales únicamente cuando sean necesarios.

La producción sonora se realizará después de disponer de un prototipo navegable.

#### 7. Planificación del desarrollo

Una vez definida la arquitectura, propón un orden de implementación progresivo.

Divide el desarrollo en bloques manejables que puedan implementarse, probarse y validarse de manera independiente.

Justifica las principales decisiones técnicas e identifica las limitaciones derivadas del uso exclusivo de HTML y CSS.

#### 8. Resultado esperado

- Quiero recibir:
- Una síntesis de tu comprensión del proyecto.
- Las posibles contradicciones o cuestiones pendientes.
- La arquitectura de páginas HTML propuesta.
- El número total de páginas y estados interactivos.
- El diagrama de navegación.
- La planificación por fases del desarrollo.
- Una valoración de la viabilidad técnica.

#### 9. Restricción de esta sesión

Esta sesión es exclusivamente de análisis y planificación.

No generes código HTML ni CSS.

No crees ni modifiques archivos.

No instales dependencias.

No comiences la implementación.

Presenta tu propuesta para que pueda revisarla, discutirla y aprobarla antes de iniciar la programación.

---

### 5.3. Registro de actividad y errores de Antigravity

```text
Error: API error (attempt 1): transport error (Unavailable, HTTP 503): No capacity available for model gemini-4-hydrogen-high on the server: UNAVAILABLE (code 503): No capacity available for model gemini-4-hydrogen-high on the server (Error ID: 1aae621d-eef8-4b92-be19-35450135f488-1-2010)

Error: API error (attempt 2): transport error (Unavailable, HTTP 503): No capacity available for model gemini-4-hydrogen-high on the server: UNAVAILABLE (code 503): No capacity available for model gemini-4-hydrogen-high on the server (Error ID: 1aae621d-eef8-4b92-be19-35450135f488-2-2010)

Analyzing CONTEXTO_ECOS.md
Analyzing ECOS_GUION.md
Analyzing ECOS_MAPA_INTERACCIONES.md
Ran list workspace files and assets
Analyzed CONTEXTO_ECOS.md:L1-109
Analyzed Guion definitivo.md:L1-363
Analyzed Mapa de interacciones.md:L1-148
Analyzed fase1_manos_e1.png
Analyzed fase1_manos_e2.png
Analyzed fase1_manos_e3.png
Analyzed laboratorio_oscuro.png
Analyzed laboratorio_luz.png
Analyzed fase2_1_maquina.png
Analyzed fase2_2_foto.png
Analyzed fase2_3_1_periodico.png
Analyzed fase2_3_2_documento.png
Analyzed fase2_4_terminal.png
Analyzed fase2_5_1_baño.png
Analyzed fase2_5_2_baño_espejo.png
Analyzed fase2_5_3_baño_manos.png
Analyzed fase4.png

Error: API error (attempt 1): transport error (Unavailable, HTTP 503): No capacity available for model gemini-4-hydrogen-high on the server: UNAVAILABLE (code 503): No capacity available for model gemini-4-hydrogen-high on the server (Error ID: 1aae621d-eef8-4b92-be19-35450135f488-29-2010)

Analyzed fase2_6_1_panel.png
Analyzed fase2_6_2_panel.png
Analyzed fase2_6_3_panel.png
Analyzed fase2_6_4_panel.png

```

### 5.4. Respuesta de Antigravity — análisis y propuesta técnica

A continuación tienes el análisis funcional, la detección de contradicciones tras revisar tanto los documentos como las ilustraciones reales del repositorio, y la propuesta completa de arquitectura web y plan de desarrollo para el **Capítulo 1: «El despertar»**.

---

#### 1. Síntesis de comprensión del proyecto

- **Naturaleza y alcance:** ECOS es una novela gráfica interactiva de ciencia ficción y suspense psicológico para web. El alcance actual (Reto 3) comprende exclusivamente el **Capítulo 1: «El despertar»**, dejando las rutas posteriores fuera de implementación. El objetivo incluye documentar el proceso de cocreación y pensamiento crítico, no solo el producto final.
- **Estructura narrativa (referencia principal: [Guion definitivo.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Guion%20definitivo.md)):**

#### 1. **Introducción lineal (`01`–`05`):** sobrecarga inicial en negro, despertar y recuperación de consciencia, liberación secuencial de tres sujeciones (muñeca derecha, muñeca izquierda, torso), primera vista del laboratorio e intento fallido de abrir la puerta electrónica.

#### 2. **Exploración libre (`06`–`07`):** habitación en iluminación de emergencia sin orden obligatorio ni inventario/variables. Permite inspeccionar máquina experimental, fotografía familiar, periódico, terminal, documento técnico y puerta bloqueada, además de entrar al baño anexo (espejo y grifo independientes).

#### 3. **Acertijo eléctrico (`08`):** tres configuraciones predefinidas. La 1 provoca sobrecarga, la 3 enciende luces pero deja el acceso sin alimentación, y solo la 2 restablece la luz y el acceso manteniendo aislada la máquina.

#### 4. **Cierre del capítulo (`09`–`11`):** laboratorio iluminado (únicamente la puerta de salida sigue interactiva), pasillo con elección entre puerta izquierda (A) o derecha (B), transición luminosa suave con fundido a negro y pantalla «CONTINUARÁ…» sin revelar el interior de ninguna habitación.

- **Identidad visual y UX:** estética oscura, fría y desaturada (verde grisáceo industrial), ilustraciones horizontales **16:9** que conservan su proporción sin recortes que desplacen las zonas interactivas, interfaz minimalista y texto visible en tercera persona (narración), primera persona en cursiva (pensamiento) y diálogos.
- **Restricciones técnicas:** implementación **exclusiva en HTML y CSS**, sin JavaScript, sin frameworks ni dependencias externas, sin contadores ni estado persistente. Navegación mediante enlaces y selectores declarativos (como `:target`), accesibilidad por teclado (foco visible, nombres accesibles), diseño responsive, respeto a `prefers-reduced-motion` y prevención de destellos repetidos. El audio se añadirá tras validar el prototipo navegable y siempre como complemento opcional.

---

#### 2. Contradicciones y cuestiones pendientes detectadas

Al contrastar [CONTEXTO_ECOS.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/CONTEXTO_ECOS.md), [Guion definitivo.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Guion%20definitivo.md), [Mapa de interacciones.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Mapa%20de%20interacciones.md) y los **18 archivos reales** en `assets/images/`, aparecen los siguientes puntos que conviene confirmar antes de programar:

1. **Ubicación y nombres de los documentos de referencia:** no están en la raíz con los nombres indicados en el encargo, sino en `documentacion/` como [CONTEXTO_ECOS.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/CONTEXTO_ECOS.md), [Guion definitivo.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Guion%20definitivo.md) y [Mapa de interacciones.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Mapa%20de%20interacciones.md).

2. **Documento técnico eléctrico vs. informe neurológico (`06.5`):**

   - [Guion definitivo.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Guion%20definitivo.md) (06.5) y [CONTEXTO_ECOS.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/CONTEXTO_ECOS.md) (§8) establecen que el documento debe ser **«DISTRIBUCIÓN ELÉCTRICA — LABORATORIO»** (con los 4 circuitos) y advierten explícitamente: *«No sustituir el documento técnico de distribución eléctrica por un informe neurológico»*.
   - Sin embargo, la ilustración existente [fase2_3_2_documento.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase2_3_2_documento.png) es un **«INFORME DE INVESTIGACIÓN — VIRUS ECOS: Observaciones sobre las alteraciones neurológicas»**.
   - **Decisión necesaria:** confirmar si se generará una ilustración del esquema eléctrico para `06.5`, si el documento eléctrico se maquetará directamente en HTML/CSS dentro del modal (conservando o no el informe neurológico como elemento adicional en la mesa), o si se sustituye la imagen. Sin la información de los circuitos, el jugador no dispone de la pista lógica para el acertijo.
3. **Cuadro eléctrico: 4 circuitos en el guion vs. 3 interruptores en las ilustraciones (`08`):**

   - El guion define **4 circuitos** (Luces, Accesos, Terminal, Máquina), y la vista general ([laboratorio_oscuro.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/laboratorio_oscuro.png) y [laboratorio_luz.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/laboratorio_luz.png)) muestra 4 interruptores en la pared.
   - Sin embargo, los cuatro primeros planos del panel ([fase2_6_1_panel.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase2_6_1_panel.png), [fase2_6_2_panel.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase2_6_2_panel.png), [fase2_6_3_panel.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase2_6_3_panel.png) y [fase2_6_4_panel.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase2_6_4_panel.png)) muestran solo **3 interruptores sin etiquetas** (`0`, `2 izq.`, `2 der.`, `3` pilotos rojos encendidos). Además, en `laboratorio_luz.png` aparecen los 4 pilotos del cuadro encendidos aunque la máquina debería estar apagada.
   - **Decisión necesaria:** confirmar qué imagen de panel corresponde a cada una de las 3 configuraciones y si las etiquetas de las 3 opciones predefinidas del guion se presentarán mediante interfaz HTML/CSS junto a la ilustración.
4. **Estado del terminal informático (`06.4`):**

   - El guion describe pantalla negra y controles sin respuesta («La pantalla permanece apagada»).
   - [fase2_4_terminal.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase2_4_terminal.png) muestra la pantalla encendida con «ESTADO DEL SISTEMA», fecha `13/09/2030`, `SIN SEÑAL`, suministro `DESCONECTADO` y `Batería: 4 % (NIVEL CRÍTICO)`. En cambio, en [laboratorio_luz.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/laboratorio_luz.png) la pantalla del portátil vuelve a verse negra.
   - **Decisión necesaria:** acordar el texto revisado de `06.4` acorde con `fase2_4_terminal.png`.
5. **Fotografía familiar (`06.2`) y coherencia de fechas:**

   - El guion habla de «una niña junto a adultos», mientras que [fase2_2_foto.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase2_2_foto.png) muestra únicamente a un hombre (coincidente con el protagonista del espejo) y una niña. En `laboratorio_oscuro.png` la foto aparece desenfocada y en `laboratorio_luz.png` nítida. Conviene confirmar la redacción de `06.2` sin revelar el parentesco.
   - También hay más de tres años de diferencia entre el periódico ([fase2_3_1_periodico.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase2_3_1_periodico.png), fecha `02/04/2027`, con su propio titular y texto ya maquetados) y el terminal (`13/09/2030`); confirmar si es intencional.
6. **Secuencia visual de la camilla y escenas sin ilustración específica (`02`, `03.3`, `05`):**

   - Las tres ilustraciones de la camilla ([fase1_manos_e1.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase1_manos_e1.png), [fase1_manos_e2.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase1_manos_e2.png) y [fase1_manos_e3.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase1_manos_e3.png)) fijan el orden de liberación: **primero muñeca derecha (`e1` → `e2`), luego muñeca izquierda (`e2` → `e3`)**, quedando el torso aún abrochado en `e3`.
   - **Faltan ilustraciones específicas para:**
     - `02. Recuperar la consciencia` (techo deteriorado bajo luz de emergencia).
     - El estado posterior a retirar la correa del torso (`03.3` ya desabrochado, mencionado en [Mapa de interacciones.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Mapa%20de%20interacciones.md) §7 como cuarto estado visual de la camilla).
     - Primer plano de la puerta bloqueada (`05` y `06.6`) y estado de luz parcial sin puerta activa para la Configuración 3 (`08.3`).
   - En la arquitectura propuesta se indica cómo resolverlos reutilizando los recursos actuales si no se generan imágenes adicionales.
7. **Nombres de archivo con `ñ` y optimización web:** [fase2_5_1_baño.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase2_5_1_ba%C3%B1o.png), [fase2_5_2_baño_espejo.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase2_5_2_ba%C3%B1o_espejo.png) y [fase2_5_3_baño_manos.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/fase2_5_3_ba%C3%B1o_manos.png) contienen `ñ` y pesan entre 1,6 MB y 3,4 MB cada PNG. Conforme a [CONTEXTO_ECOS.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/CONTEXTO_ECOS.md) (§6), convendrá crear copias optimizadas (p. ej. WebP o PNG comprimido con nombres ASCII) sin modificar los originales.

---

#### 3. Análisis funcional y clasificación de mecanismos (HTML + CSS)

[Mapa de interacciones.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Mapa%20de%20interacciones.md) (§7) planteaba de forma orientativa 18 páginas HTML. Al analizar las dependencias reales de estado, **no es necesario ni recomendable crear una página HTML por cada escena o inspección**:

- **Páginas HTML independientes (cambios de escenario, fase o reglas de navegación):** se justifican únicamente cuando cambia el espacio físico principal (laboratorio, baño, cuadro eléctrico, pasillo), cuando la progresión es irreversible en el flujo normal sin JS (separar la introducción lineal `04–05` de la exploración libre `06`, y separar `06` del laboratorio iluminado `09` para eliminar las zonas de inspección), o cuando se bifurcan rutas finales (`final-a.html` / `final-b.html`).
- **Estados interactivos en una misma página (mediante `:target`):** ideales para secuencias lineales sobre un mismo encuadre (pasos de la camilla `02–03.3`, llegada y primer intento en `04–05`), acciones puntuales dentro de un espacio secundario (espejo y lavabo dentro del baño `07.1–07.2`) y respuestas del acertijo eléctrico dentro del panel (`08.1–08.3`). Mantienen al lector en el mismo documento HTML sin recargas ni duplicación de código.
- **Ventanas emergentes declarativas (modales `:target`):** en `laboratorio.html`, la máquina (`06.1`), fotografía (`06.2`), periódico (`06.3`), terminal (`06.4`), documento técnico (`06.5`) y comprobación de puerta bloqueada (`06.6`) son inspecciones cerradas que solo permiten leer/observar y volver al laboratorio. Implementarlos como modales `:target` con botón explícito de cierre (`href="#"`) conserva la sensación espacial del laboratorio detrás del detalle.
- **Transiciones visuales (CSS `transition` y `@keyframes`):** se aplican al despertar (desenfoque a nitidez en `02`), la apertura/cierre suave de modales, el destello breve único de sobrecarga en `08.1` (evitando parpadeos repetidos) y la transición luminosa con fundido a negro hacia «CONTINUARÁ…» en `10.A/B–11`, siempre acompañadas de `@media (prefers-reduced-motion: reduce)`.
- **Componentes reutilizables (CSS compartido):**

#### 1. Contenedor de escena `16:9` centrado con `position: relative` e imagen base `100%` para que los hotspots en `%` nunca se desalineen al redimensionar.

#### 2. Capa de zonas interactivas (enlaces `<a>` con área táctil mínima accesible, etiqueta `aria-label`/texto accesible y `:focus-visible` marcado).

#### 3. Panel narrativo inferior/superpuesto reutilizable con variantes tipográficas para narración, *pensamiento*, diálogo y objetivo visible.

#### 4. Componente modal `:target` (fondo atenuado, contenedor centrado con imagen 16:9 o documento vertical + panel de texto + botón cerrar).

#### 5. Barra mínima de utilidades (indicador de objetivo, enlace de ayuda/controles futuros de audio).

---

#### 4. Propuesta de arquitectura web

##### Tabla detallada de páginas HTML propuestas

| ID | Archivo HTML | Escenas del guion | Función narrativa | Ilustraciones necesarias | Interacciones disponibles | Origen y destino | Justificación de página independiente |
|---|---|---|---|---|---|---|---|
| **P01** | `index.html` | **01** | Portada/arranque del capítulo, sobrecarga inicial y paso al despertar. | Ninguna (pantalla negra CSS; destello único opcional). | Enlace **«Despertar»**. | **Origen:** entrada inicial / `final-a.html`, `final-b.html` (opcional). **Destino:** `camilla.html`. | **Necesaria:** punto de entrada estándar del sitio y destino de reinicio del capítulo. |
| **P02** | `camilla.html` | **02, 03.1, 03.2, 03.3** | Recuperación de consciencia y liberación secuencial (muñeca der., muñeca izq., torso). | `fase1_manos_e1.png`, `fase1_manos_e2.png`, `fase1_manos_e3.png` *(reutiliza `e1` con desenfoque CSS para `02` si no se crea imagen de techo)*. | **4 estados `:target`:** vista inicial `02` («Mirar hacia abajo» → `#sujecion-1`), muñeca der. (`#sujecion-2`), muñeca izq. (`#sujecion-3`), torso (`#liberado`), y enlace **«Levantarse»**. | **Origen:** `index.html`. **Destino:** `puerta-bloqueada.html`. | **Necesaria como página única para `02–03`:** unifica la secuencia en primera persona sobre la camilla sin crear 4 archivos distintos. *(Opcional: separar `02` en `despertar.html` si se produce imagen de techo).* |
| **P03** | `puerta-bloqueada.html` | **04, 05** | Presentación inicial del laboratorio, primer intento en la puerta y activación del objetivo. | `laboratorio_oscuro.png`. | **2 estados `:target`:** base `04` («Acercarse a la puerta» → `#puerta`), intento `05` («Intentar abrir» → `#bloqueada`), respuesta + objetivo y enlace **«Explorar el laboratorio»**. | **Origen:** `camilla.html`. **Destino:** `laboratorio.html`. | **Necesaria:** separa el tramo lineal inicial de la exploración libre, evitando que al regresar a `laboratorio.html` desde el baño o el panel se repita la escena `04`. |
| **P04** | `laboratorio.html` | **06 (06.1–06.8)** | Hub central de exploración libre bajo luz de emergencia. | `laboratorio_oscuro.png` + en **6 modales `:target`**: `fase2_1_maquina.png`, `fase2_2_foto.png`, `fase2_3_1_periodico.png`, `fase2_4_terminal.png`, `fase2_3_2_documento.png` *(pendiente de confirmar)* y encuadre de puerta. | **6 modales `:target`** (`#maquina`, `#foto`, `#periodico`, `#terminal`, `#documento`, `#puerta`) con cierre (`#`) + enlaces **«Entrar en el baño»** y **«Examinar el cuadro eléctrico»**. | **Origen:** `puerta-bloqueada.html`, `bano.html`, `panel.html`. **Destino:** `bano.html`, `panel.html`. | **Necesaria:** escenario principal persistente de la Fase 2; centralizar los 6 objetos como modales `:target` evita duplicar 6 páginas de inspección. *(Opcional: extraer `maquina.html` y `terminal.html` si se prefiriera el modelo de 18 archivos).* |
| **P05** | `bano.html` | **07 (07.1, 07.2)** | Exploración opcional del baño anexo: espejo y lavado de manos. | `fase2_5_1_baño.png`, `fase2_5_2_baño_espejo.png`, `fase2_5_3_baño_manos.png`. | **2 estados `:target`:** vista baño base, **«Mirarse en el espejo»** (`#espejo` → «Apartarse»), **«Lavarse las manos»** (`#lavabo` → «Cerrar el grifo») y **«Volver al laboratorio»**. | **Origen:** `laboratorio.html`. **Destino:** `laboratorio.html`. | **Necesaria:** cambia el espacio y el mapa de hotspots respecto al laboratorio; sus dos acciones son cerradas y se resuelven con `:target` sin necesitar `espejo.html` ni `lavabo.html`. |
| **P06** | `panel.html` | **08 (08.1, 08.2, 08.3)** | Acertijo eléctrico con tres configuraciones predefinidas y retroalimentación inmediata. | `fase2_6_1_panel.png`, `fase2_6_2_panel.png`, `fase2_6_3_panel.png`, `fase2_6_4_panel.png` *(asignación exacta a confirmar)*. | **3 estados `:target`:** base con 3 configuraciones + «Volver al laboratorio»; `#config-1` (sobrecarga → volver al cuadro / investigar); `#config-3` (sin acceso → volver al cuadro / restablecer y volver); `#config-2` (éxito → **«Salir al laboratorio»**). | **Origen:** `laboratorio.html`. **Destino:** `laboratorio.html` (regreso / error) o `laboratorio-iluminado.html` (éxito). | **Necesaria:** interfaz específica del acertijo; las configuraciones `1`, `2` y `3` como `:target` permiten reintentos y confirmación visual sin necesidad de crear `error-01.html` ni `error-02.html`. |
| **P07** | `laboratorio-iluminado.html` | **09** | Laboratorio con suministro restablecido; cierre de la exploración y salida. | `laboratorio_luz.png`. | Únicamente zona interactiva **«Abrir la puerta y salir»** (sin enlaces a objetos, baño ni panel). | **Origen:** `panel.html` (`#config-2`). **Destino:** `pasillo.html`. | **Estrictamente necesaria:** en HTML+CSS sin JS, es el único mecanismo fiable para deshabilitar todos los enlaces de exploración tras resolver el acertijo. |
| **P08** | `pasillo.html` | **10** | Decisión final entre puerta izquierda (A) y puerta derecha (B) sin revelar interiores. | `fase4.png`. | Dos zonas interactivas equivalentes: **«Puerta izquierda»** y **«Puerta derecha»**. | **Origen:** `laboratorio-iluminado.html`. **Destino:** `final-a.html`, `final-b.html`. | **Necesaria:** nuevo escenario físico exclusivo para la bifurcación final del capítulo. |
| **P09** | `final-a.html` | **10.A, 11** | Umbral de la ruta A (cámara de aislamiento, uso interno), transición luminosa y cierre. | Ninguna (transición CSS sobre fondo oscuro/luz suave hasta negro; opcional reutilizar `fase4.png` inicial). | Transición automática CSS (respetando `prefers-reduced-motion`), mensaje **«CONTINUARÁ…»** y enlace opcional **«Volver al inicio»**. | **Origen:** `pasillo.html`. **Destino:** `index.html` (opcional). | **Recomendada (necesaria para escalabilidad):** separa la ruta A de la B en la arquitectura de enlaces para futuros capítulos. *(Podría unificarse con `final-b.html` en una sola página en una versión mínima de 9 archivos).* |
| **P10** | `final-b.html` | **10.B, 11** | Umbral de la ruta B (estancia del científico, uso interno), transición luminosa y cierre. | Ninguna (idéntica presentación externa a P09 para no anticipar el destino). | Transición automática CSS, mensaje **«CONTINUARÁ…»** y enlace opcional **«Volver al inicio»**. | **Origen:** `pasillo.html`. **Destino:** `index.html` (opcional). | **Recomendada (necesaria para escalabilidad):** preserva la identidad independiente de la ruta B sin afectar al texto visible del Capítulo 1. |

##### Recuento total y diferenciación

- **Total propuesto en esta arquitectura:** **10 páginas HTML** y **17 estados interactivos `:target` adicionales** (`4` en `camilla.html` + `2` en `puerta-bloqueada.html` + `6` en `laboratorio.html` + `2` en `bano.html` + `3` en `panel.html`), frente a las 18 páginas estimadas preliminarmente en [Mapa de interacciones.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Mapa%20de%20interacciones.md).
- **Páginas estrictamente necesarias (mínimo funcional):** **9 páginas HTML** (`index.html`, `camilla.html`, `puerta-bloqueada.html`, `laboratorio.html`, `bano.html`, `panel.html`, `laboratorio-iluminado.html`, `pasillo.html` y 1 página de cierre).
- **Páginas opcionales:**
  - `final-b.html` (10.ª página recomendada para conservar separadas las rutas A y B de cara a capítulos futuros).
  - `despertar.html` (solo si se incorpora una nueva ilustración específica de techo para la escena `02`).
  - Desglose de inspecciones (`maquina.html`, `terminal.html`, `espejo.html`, `lavabo.html`, `error-01.html`, `error-02.html`): opcionales e innecesarias al resolverse de forma más limpia con `:target`.

---

#### 5. Mapa de navegación (Mermaid)

```mermaid
flowchart TD
    P01["P01: index.html (01. La sobrecarga)"] --> P02["P02: camilla.html (02. Consciencia)"]

    subgraph Intro ["Introducción lineal (camilla.html y puerta-bloqueada.html)"]
        P02 --> S1["#sujecion-1 (03.1 Ambas muñecas)"]
        S1 --> S2["#sujecion-2 (03.2 Primera libre)"]
        S2 --> S3["#sujecion-3 (03.3 Segunda libre)"]
        S3 --> S4["#liberado (03.3 Torso libre)"]
        S4 --> P03["P03: puerta-bloqueada.html (04. Laboratorio)"]
        P03 --> P03A["#puerta (05. Acercarse)"]
        P03A --> P03B["#bloqueada (05. Objetivo activo)"]
    end

    P03B --> P04["P04: laboratorio.html (06. Exploración libre)"]

    subgraph Lab ["Inspecciones opcionales en laboratorio.html (:target)"]
        M["#maquina (06.1 Máquina)"]
        F["#foto (06.2 Fotografía)"]
        N["#periodico (06.3 Periódico)"]
        T["#terminal (06.4 Terminal)"]
        D["#documento (06.5 Doc. técnico)"]
        PB["#puerta (06.6 Puerta bloqueada)"]
    end

    P04 <--> M
    P04 <--> F
    P04 <--> N
    P04 <--> T
    P04 <--> D
    P04 <--> PB

    P04 <--> P05["P05: bano.html (07. Baño anexo)"]
    subgraph Bano ["Acciones opcionales en bano.html (:target)"]
        E["#espejo (07.1 Reflejo)"]
        L["#lavabo (07.2 Lavar manos)"]
    end
    P05 <--> E
    P05 <--> L

    P04 <--> P06["P06: panel.html (08. Cuadro eléctrico)"]
    subgraph Panel ["Configuraciones en panel.html (:target)"]
        C1["#config-1 (08.1 Sobrecarga)"]
        C3["#config-3 (08.3 Sin acceso)"]
        C2["#config-2 (08.2 Suministro OK)"]
    end

    P06 --> C1
    C1 --> P06
    C1 --> P04

    P06 --> C3
    C3 --> P06
    C3 --> P04

    P06 --> C2
    C2 --> P07["P07: laboratorio-iluminado.html (09. Lab. iluminado)"]

    P07 --> P08["P08: pasillo.html (10. Las dos puertas)"]
    P08 --> P09["P09: final-a.html (10.A y 11. Ruta A)"]
    P08 --> P10["P10: final-b.html (10.B y 11. Ruta B)"]

    P09 -.->|"Volver al inicio (opcional)"| P01
    P10 -.->|"Volver al inicio (opcional)"| P01
```

**Verificación de integridad del flujo:**

- No existen páginas ni estados sin salida: todas las inspecciones de `laboratorio.html` y `bano.html` disponen de retorno directo; las configuraciones erróneas `1` y `3` permiten reintentar en `panel.html` o volver a `laboratorio.html`.
- El capítulo puede completarse omitiendo total o parcialmente las inspecciones opcionales (directamente `laboratorio.html` → `panel.html` → `#config-2` → `laboratorio-iluminado.html` → `pasillo.html` → `final-a.html` / `final-b.html`).
- Tras resolver la configuración `2`, `laboratorio-iluminado.html` elimina toda vuelta a objetos o al cuadro en el flujo normal.

---

#### 6. Planificación del desarrollo por fases

1. **Bloque 0 — Cierre de discrepancias y preparación de recursos:** resolver las decisiones pendientes de la sección 2 (documento eléctrico, correspondencia de imágenes del panel, texto del terminal y la fotografía, normalización/optimización de imágenes en WebP/PNG sin alterar originales). *Validación:* inventario verificado de textos e imágenes definitivos.

2. **Bloque 1 — Sistema de diseño base y componentes CSS (`css/base.css`, `css/escena.css`, `css/modal.css`):** definir variables de color/tipografía, maquetación responsive `16:9` con posicionamiento porcentual estable de hotspots, caja narrativa, modales `:target`, foco visible (`:focus-visible`) y reglas `prefers-reduced-motion`. *Validación:* plantilla de prueba en escritorio y móvil verificando que los hotspots no se desplazan y son navegables con `Tab`.

3. **Bloque 2 — Tramo lineal de apertura (`index.html`, `camilla.html`, `puerta-bloqueada.html`):** implementar sobrecarga, secuencia de estados de la camilla y presentación con puerta bloqueada. *Validación:* recorrido lineal completo de `01` a `05` usando solo teclado y ratón.

4. **Bloque 3 — Exploración libre y baño (`laboratorio.html`, `bano.html`):** ubicar todos los hotspots sobre `laboratorio_oscuro.png` y `fase2_5_1_baño.png`, implementar los 6 modales del laboratorio y los 2 estados del baño. *Validación:* abrir y cerrar cada elemento en cualquier orden comprobando retorno limpio y legibilidad de textos/documentos.

5. **Bloque 4 — Acertijo eléctrico, salida y finales (`panel.html`, `laboratorio-iluminado.html`, `pasillo.html`, `final-a.html`, `final-b.html`):** implementar las 3 configuraciones, bloqueo de exploración en `laboratorio-iluminado.html`, pasillo y transiciones finales con «CONTINUARÁ…». *Validación:* probar los 3 resultados del panel y las 2 rutas finales.

6. **Bloque 5 — Auditoría integral (pre-audio):** verificar la lista de comprobación de [Mapa de interacciones.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Mapa%20de%20interacciones.md) (§9) en distintos tamaños de pantalla, accesibilidad, contraste, rutas relativas y ausencia total de enlaces rotos. *(La integración de controles de audio de ElevenLabs quedará lista para añadirse en la fase sonora posterior).*

---

#### 7. Valoración de viabilidad técnica (solo HTML y CSS)

El desarrollo completo del Capítulo 1 es **plenamente viable utilizando exclusivamente HTML5 y CSS3**, siempre que se asuman de forma consciente sus límites propios:

- **Decisiones técnicas clave justificadas:**
  - **Estados mediante `:target` y enlaces reales:** funciona de forma nativa, es compatible con navegación por teclado y lectores de pantalla, y evita trucos frágiles con `checkbox` ocultos difíciles de mantener entre múltiples pantallas.
  - **Contenedor `aspect-ratio: 16 / 9`:** garantiza que los hotspots definidos en `top`/`left`/`width`/`height` porcentuales permanezcan anclados exactamente sobre cada objeto de la ilustración en cualquier resolución.
  - **Separación de `laboratorio.html` y `laboratorio-iluminado.html`:** sustituye la falta de variables de estado globales mediante un cambio de documento limpio que retira los enlaces de exploración al restablecer el suministro.
- **Limitaciones inherentes al uso exclusivo de HTML y CSS:**

#### 1. **Historial del navegador:** como ya contempla la documentación, no es posible impedir que el usuario pulse el botón *Atrás* del navegador para volver de `laboratorio-iluminado.html` a `panel.html` o `laboratorio.html`.

#### 2. **Ausencia de memoria entre páginas:** los estados son sin memoria; por ejemplo, si el jugador entra al baño y vuelve al laboratorio, ningún objeto queda marcado como «ya visitado» (coherente con el guion, que no exige inventario).

#### 3. **Cierre de `:target` con tecla `Escape`:** sin JavaScript, la tecla `Esc` no cierra un modal `:target`; por ello es indispensable incluir un enlace visible y bien enfocado de «Cerrar» o «Volver» en cada estado.

#### 4. **Salto de scroll con anclas `:target`:** al activar `#id` en una página larga el navegador puede desplazar el scroll hacia el elemento objetivo; se mitiga diseñando cada vista en viewport fijo (`100dvh` / contenedor centrado) y ubicando los contenedores `:target` con posicionamiento fijo o dentro del mismo marco de escena.

#### 5. **Audio futuro:** al no poder disparar sonidos sincronizados en cada clic sin JS, los futuros efectos sonoros (agua, sobrecarga, ambiente) dependerán de controles `<audio>` accesibles accionados por el usuario, manteniendo el sonido como elemento complementario.

---

Quedo a la espera de que revises esta propuesta y me confirmes especialmente las decisiones pendientes del **apartado 2** (documento técnico eléctrico, correspondencia de interruptores en el panel, ajuste de texto del terminal/foto y tratamiento de las escenas sin ilustración propia) para poder pasar a la primera fase de implementación cuando lo indiques.

---

### 5.5. Orden de implementación por bloques

Orden de antigravity: 

| Bloque | Alcance y entregables | Criterio de validación |
| --- | --- | --- |
| Bloque 0. Preparación y documentación | 1) Crear copias optimizadas de las imágenes con nombres ASCII limpios en `assets/images/web/` sin tocar los originales de `assets/images/`.<br>2) Actualizar en Guion definitivo.md los 4 ajustes aprobados (3 circuitos, terminal sin señal, foto de dos personas y transición tras `e3`) una vez confirmes el punto del documento técnico y nombres de los 3 circuitos. | Todas las rutas de imágenes verificadas y textos definitivos alineados con las ilustraciones. |
| Bloque 1. Base visual y componentes CSS | Crear estructura inicial (`css/reset.css`, `css/tokens.css`, `css/layout.css`, `css/componentes.css`, `css/modales.css`): paleta verde grisácea, contenedor `16:9` estable, sistema de hotspots en `%`, caja narrativa, modales `:target`, `:focus-visible` y `@media (prefers-reduced-motion: reduce)`. | Prueba en maqueta de escritorio y móvil comprobando que los hotspots no se desplazan al redimensionar y son operables con `Tab`. |
| Bloque 2. Fase 1 — Tramo lineal (`01`–`05`) | Implementar `index.html`, `camilla.html` (estados `02` y `03.1`–`03.3` con transición al soltar la correa del torso) y `puerta-bloqueada.html` (`04` y `05`). | Recorrido completo con teclado y ratón desde «Despertar» hasta «Explorar el laboratorio». |
| Bloque 3. Fase 2 — Laboratorio y baño (`06`–`07`) | Implementar `laboratorio.html` (6 modales `:target`: máquina, foto, periódico con transcripción accesible, terminal con efecto de encendido, documento técnico y puerta bloqueada) y `bano.html` (`#espejo` y `#lavabo`). | Abrir y cerrar todos los objetos y acciones del baño en cualquier orden con retorno limpio al laboratorio. |
| Bloque 4. Fases 3 y 4 — Panel, salida y finales (`08`–`11`) | Implementar `panel.html` (3 configuraciones con sus imágenes `fase2_6_1..4`), `laboratorio-iluminado.html` (solo puerta de salida activa), `pasillo.html`, `final-a.html` y `final-b.html` (transición suave y «CONTINUARÁ…»). | Probar las 3 configuraciones del panel y confirmar ambas rutas finales sin enlaces rotos ni callejones sin salida. |
| Bloque 5. Revisión integral (pre-audio) | Comprobar la lista de verificación de Mapa de interacciones.md (§9), contraste, accesibilidad, ausencia de texto spoiler y dejar preparados los huecos para los futuros controles `<audio>` de ElevenLabs. | Prototipo 100 % navegable listo para la fase de producción sonora y documentación del Reto 3. |

---

### 5.6. Registro técnico — ejecución del bloque 0

```text
Ran check available image processing tools · Exited with code 1
Ran inspect original image dimensions and sizes
Ran check transparency on document PNGs

Error: API error (attempt 1): transport error (Unavailable, HTTP 503): No capacity available for model gemini-4-hydrogen-high on the server: UNAVAILABLE (code 503): No capacity available for model gemini-4-hydrogen-high on the server (Error ID: 1aae621d-eef8-4b92-be19-35450135f488-47-2010)

Ran generate optimized ASCII web images
Analyzed camilla-01.jpg
Analyzed panel-correcto.jpg
Edited Guion definitivo.md
Edited Mapa de interacciones.md
Ran verify image counts in assets directories

```

### 5.7. Respuesta de Antigravity — preparación y documentación

El **Bloque 0 (Preparación y documentación)** ha quedado completado y verificado.

---

##### 1. Archivos creados y modificados

- **Nuevas copias optimizadas para web (18 archivos en `assets/images/web/`, sin tocar los 18 originales de `assets/images/`):**
  - Escenas principales convertidas a JPEG (calidad 88, ~144–291 KB frente a ~1,7–2,2 MB originales) con nombres ASCII sin `ñ`:
    - [camilla-01.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/camilla-01.jpg), [camilla-02.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/camilla-02.jpg), [camilla-03.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/camilla-03.jpg)
    - [laboratorio-oscuro.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/laboratorio-oscuro.jpg), [laboratorio-luz.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/laboratorio-luz.jpg)
    - [maquina.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/maquina.jpg), [foto-familiar.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/foto-familiar.jpg), [terminal.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/terminal.jpg)
    - [bano-vista.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/bano-vista.jpg), [bano-espejo.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/bano-espejo.jpg), [bano-manos.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/bano-manos.jpg)
    - [panel-danado.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/panel-danado.jpg) (`fase2_6_1`), [panel-parcial-a.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/panel-parcial-a.jpg) (`fase2_6_2`), [panel-parcial-b.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/panel-parcial-b.jpg) (`fase2_6_3`), [panel-correcto.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/panel-correcto.jpg) (`fase2_6_4`)
    - [pasillo.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/pasillo.jpg)
  - Documentos con transparencia conservada como PNG con nombres ASCII:
    - [periodico.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/periodico.png) (`fase2_3_1_periodico.png`)
    - [informe-ecos.png](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/informe-ecos.png) (`fase2_3_2_documento.png`)

- **Documentación actualizada:**
  - [Guion definitivo.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Guion%20definitivo.md):
    - `03.1`–`03.3`: orden muñeca derecha (`e1`→`e2`), izquierda (`e2`→`e3`) y torso (`e3`→ transición directa a Fase 2).
    - `06.2`: fotografía de un hombre y una niña.
    - `06.4`: terminal se enciende al pulsar y muestra «SIN SEÑAL» y batería crítica al 4 %.
    - `06.5`: sustituido por el «Informe de investigación — Virus ECOS» (`informe-ecos.png`).
    - `08`: panel actualizado a **3 circuitos** (`Circuito 1: Iluminación`, `Circuito 2: Terminal informático`, `Circuito 3: Control de accesos`) y mapeado de las 3 configuraciones (`fase2_6_1` dañado/apagado, `fase2_6_4` todos en rojo correcto, `fase2_6_2` parcial sin acceso).
  - [Mapa de interacciones.md](file:///c:/Users/aleja/Documents/ECOS/documentacion/Mapa%20de%20interacciones.md): actualizadas las secciones de Fase 2, Fase 3 (3 circuitos) y §7 con la arquitectura aprobada de **10 páginas HTML + `:target`**.

---

##### 2. Verificaciones ejecutadas

- Comprobadas las dimensiones reales de los 18 PNG originales (`1672×941` / `1671×941` en formato 16:9, `1448×1086` en 4:3 para la fotografía y `1086×1448` en 3:4 vertical para periódico e informe) y verificado el canal alfa transparente en los dos documentos.
- Comprobado que los 18 originales permanecen intactos en `assets/images/` y que existen las 18 copias web en `assets/images/web/`.
- Inspeccionadas visualmente [camilla-01.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/camilla-01.jpg) y [panel-correcto.jpg](file:///c:/Users/aleja/Documents/ECOS/assets/images/web/panel-correcto.jpg) para confirmar nitidez tras la compresión JPEG.

---

##### 3. Siguiente paso (pendiente de tu autorización)

Cuando revises estos cambios, confírmame si puedo proceder con el **Bloque 1 (Base visual y componentes CSS)**: creación de la carpeta `css/` (`reset.css`, `tokens.css`, `layout.css`, `componentes.css`, `modales.css`) y validación de la maqueta `16:9` responsive con hotspots en porcentaje, foco visible y soporte `prefers-reduced-motion`.

---

<a id="6-sonido"></a>
## 6. Producción sonora (ElevenLabs)

---

*–sonidos:*

### 6.1. Preparación de prompts para ElevenLabs — Sound Effects

Vamos a generar los siete efectos sonoros en ElevenLabs — Sound Effects.

He redactado los prompts en inglés para experimentar con descripciones acústicas precisas. Todos mantienen una identidad sonora común: ciencia ficción industrial, realismo, aislamiento, misterio y ambientación cinematográfica.

### 6.2. 01. Sobrecarga eléctrica

**01. Sobrecarga eléctrica**
- Archivo: sobrecarga.mp3
- Duración: 8 segundos.
- Objetivo: introducir el capítulo, transmitir el accidente eléctrico y el despertar desorientado del protagonista.

**Prompt (inglés)**

> Cinematic sound design inside a secluded underground scientific laboratory. A low electrical hum gradually increases in intensity, followed by unstable electrical buzzing, a sudden sharp electrical discharge and an abrupt power shutdown. A brief moment of near silence follows, ending with weak, irregular male breathing, suggesting someone slowly regaining consciousness. Realistic electrical sounds, subtle metallic room reverberation, dark science fiction atmosphere, tension and disorientation. No music, no dialogue, no explosions.

### 6.3. 02. Ambiente del laboratorio

**02. Ambiente del laboratorio**
- Archivo: ambiente-laboratorio.mp3
- Duración: 30 segundos.
- Reproducción en bucle: sí.
- Objetivo: acompañar el despertar y la exploración del laboratorio sin suministro eléctrico principal.

**Prompt (inglés)**

> Subtle atmospheric room tone inside an isolated underground scientific laboratory during a partial power outage. Deep and distant ventilation hum, faint residual electrical buzzing from emergency systems, occasional barely audible metallic creaks and soft enclosed room reverberation. A cold, empty, abandoned-feeling environment, but structurally intact and well maintained. Minimalist, realistic, immersive industrial science fiction ambience. Quiet and consistent intensity throughout, seamless loop, no sudden events, no footsteps, no voices, no music.

### 6.4. 03. Puerta bloqueada

**03. Puerta bloqueada**
- Archivo: puerta-bloqueada.mp3
- Duración: 4 segundos.
- Objetivo: transmitir que la puerta metálica no puede abrirse porque su mecanismo eléctrico está desactivado.

**Prompt (inglés)**

> A failed attempt to open a heavy industrial metal security door inside an underground laboratory. A physical mechanical click, followed by the restrained rattling of a locked metal mechanism and a short, dull metallic impact as someone tries to push the door open. The door remains completely closed. Subtle enclosed industrial room reverberation. Realistic mechanical sound design, no electronic confirmation beep, no successful unlocking, no voices, no music.

### 6.5. 04. Grifo y lavado de manos

**04. Grifo y lavado de manos**
- Archivo: grifo-agua.mp3
- Duración: 10 segundos.
- Objetivo: aportar realismo a la escena del baño y generar un pequeño momento de calma.

**Prompt (inglés)**

> Realistic close-up sound of a metal faucet being manually opened in a small underground laboratory bathroom. A subtle mechanical handle movement followed by a steady stream of running water flowing over human hands and splashing gently into a ceramic sink. Natural variations in water movement as the hands are washed. Slight enclosed bathroom reverberation. At the end, the faucet is turned off and a few remaining water droplets fall into the sink. Intimate, calm and realistic. No voices, no music, no exaggerated splashing.

### 6.6. 05. Sobrecarga del cuadro eléctrico

**05. Sobrecarga del cuadro eléctrico**
- Archivo: panel-sobrecarga.mp3
- Duración: 4 segundos.
- Objetivo: comunicar al usuario que ha seleccionado una configuración incorrecta del cuadro eléctrico.

**Prompt (inglés)**

> An unsuccessful attempt to restore power through an industrial electrical distribution panel. A mechanical switch clicks into position, followed by a brief rising electrical buzz, a sudden sharp electrical spark and a dry, forceful circuit breaker trip. The electrical hum stops abruptly as the protection system cuts the power. Short metallic reverberation inside an underground scientific laboratory. Realistic electrical malfunction, controlled intensity, no large explosion, no fire, no alarm sirens, no music, no voices.

### 6.7. 06. Restablecimiento del suministro eléctrico

**06. Restablecimiento del suministro eléctrico**
- Archivo: panel-suministro.mp3
- Duración: 8 segundos.
- Objetivo: transmitir que el acertijo se ha resuelto correctamente, que vuelve la electricidad y que la puerta queda desbloqueada.

**Prompt (inglés)**

> Successful restoration of electrical power inside an underground scientific laboratory. Begin with a firm mechanical electrical switch click, followed by a deep electrical hum gradually building as the circuits become active. Overhead fluorescent lights switch on with subtle electrical flickering before stabilizing. Ventilation systems quietly resume operation. Finish with a discreet electronic confirmation tone and a realistic metallic security door locking mechanism releasing. Industrial, cinematic and believable science fiction sound design. A subtle sense of relief while maintaining the mysterious atmosphere. No music, no voices, no exaggerated futuristic effects.

### 6.8. 07. Pasillo y cierre del capítulo

**07. Pasillo y cierre del capítulo**
- Archivo: pasillo-cierre.mp3
- Duración: 12 segundos.
- Objetivo: reforzar la incertidumbre del protagonista al abandonar el laboratorio y cruzar el umbral hacia lo desconocido.

**Prompt (inglés)**

> Dark cinematic soundscape inside an empty underground industrial corridor. Begin with a quiet, cold atmospheric hum, distant ventilation and subtle metallic reverberation. A heavy metal door slowly unlocks and opens with a realistic mechanical movement. A few soft barefoot footsteps cross the threshold and resonate through the enclosed corridor. The sound gradually fades into a deep, unsettling silence, creating a sense of uncertainty and anticipation. Restrained psychological science fiction suspense, realistic acoustics, no voices, no music, no jump scares, no monsters.

### 6.9. Configuración de generación propuesta

Configuración de generación propuesta

| Archivo | Duración | Bucle |
| --- | --- | --- |
| sobrecarga.mp3 | 8 s | No |
| ambiente-laboratorio.mp3 | 30 s | Sí |
| puerta-bloqueada.mp3 | 4 s | No |
| grifo-agua.mp3 | 10 s | No |
| panel-sobrecarga.mp3 | 4 s | No |
| panel-suministro.mp3 | 8 s | No |
| pasillo-cierre.mp3 | 12 s | No |

Total

76 s

### 6.10. Seguimiento inicial de producción

Seguimiento de la producción sonora

0/7

Recursos sonoros aprobados

Producción sonora de ECOS

- Sobrecarga eléctrica
- Ambiente del laboratorio
- Puerta bloqueada
- Grifo y lavado de manos
- Sobrecarga del cuadro eléctrico
- Restablecimiento del suministro
- Pasillo y cierre
Consideraciones para la experimentación: he añadido detalles creativos como las últimas gotas del grifo, los pasos descalzos en el pasillo y la recuperación de la ventilación. Son propuestas que podremos eliminar si los resultados no encajan con el prototipo.

Las duraciones son orientativas y los prompts todavía no han sido probados. Conviene conservar las primeras generaciones y registrar las posibles correcciones para documentar el proceso de cocreación en la memoria del Reto 3.

---
