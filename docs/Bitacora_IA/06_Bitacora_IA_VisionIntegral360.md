# BITÁCORA DE USO DE IA · Visión Integral 360

**Grupo B:** Diana Bermeo · Camilo Fierro · Steven Vega · Lady Robalino
**Docente:** Mgtr. Jackson Masache · **Entrega final del DAS:** 27/11/2026

Formato de cada entrada (TDR): fecha, herramienta/modelo, objetivo, prompt, resumen de la respuesta, qué usamos, qué descartamos y por qué, verificación y error de la IA.

Esta bitácora reúne las consultas de apoyo utilizadas durante la elaboración de las secciones 1 a 6 del DAS. En cada registro distinguimos los aportes aprovechados, las propuestas descartadas, la verificación realizada sobre los documentos del proyecto y las correcciones incorporadas a partir de la retroalimentación docente. Los prompts se presentan en forma resumida, salvo cuando se conserva su texto original.
---

### IA-00 · 20/10/2026 · S2 – Propuesta de solución (sección 1 del DAS)

- **Integrante:** Diana Bermeo
- **Herramienta:** ChatGPT — GPT-6.
- **Objetivo:** Organizar la propuesta de solución e identificar los interesados del proyecto.
- **Prompt (resumen):** Explicamos que la cooperativa utiliza Redmine y un Excel online con datos de proyectos, iniciativas y requerimientos, y solicitamos orientación para estructurar el DAS e identificar otros interesados relevantes.
- **Respuesta de la IA:** Propuso una estructura con contexto, interesados, objetivos, alcance, requisitos funcionales y no funcionales, supuestos, visión de la solución y cronograma.
- **Qué usamos:** La organización de la propuesta, la matriz de interesados y la clasificación inicial de requisitos y supuestos.
- **Qué descartamos y por qué:** No incorporamos conexiones directas con GitLab y SonarQube, porque el alcance del prototipo se centra en Redmine y Excel y sus mecanismos de intercambio no están confirmados.
- **Verificación:** Contrastamos el contenido con el TDR, su Anexo B y la información de la reunión recogida en la sección inicial del DAS; diferenciamos datos conocidos de supuestos institucionales.
- **¿Error de la IA?:** No registramos un error puntual en esta consulta. Sí identificamos que cualquier integración o cargo no confirmado debía quedar explícitamente señalado como supuesto.
- **Decisión del grupo:** Utilizar la estructura propuesta, adaptándola al contexto real del reto y manteniendo los aspectos pendientes de validación.

---

### IA-01 · 25/10/2026 · S3 – Foro sobre trabajo colaborativo con Git (Opción C)

-**Integrante:** Steven
- **Herramienta:** ChatGPT – GPT-6.
- **Objetivo:** Saber si conviene trabajar con ramas individuales y Pull Requests en lugar de hacer cambios directamente en `main`.
- **Prompt:** "En Git, nuestro equipo no está trabajando directo en main, sino que usa ramas por cada integrante del equipo, por sus nombres, con Pull Request. Defiende una de las dos opciones para la etapa actual del proyecto (documentación del DAS) o si preferirías cambiar de opinión cuando empiece el desarrollo del código".
- **Respuesta:** Recomendó mantener ramas independientes y Pull Requests. Para cuando empiece la programación sugirió ramas por funcionalidad, revisiones de código y pruebas antes de integrar.
- **Qué usamos:** Seguir con ramas y Pull Requests, con `main` para las versiones finales y `develop` para integrar los avances.
- **Qué descartamos y por qué:** Cambiar ya a ramas por funcionalidad. Cada integrante tiene su rama y todavía estamos aprendiendo Git.
- **Verificación:** Se contrastó con la documentación oficial de Git (`git-merge`). Fuente: https://git-scm.com/docs/git-merge
- **¿Error de la IA?:** Omisión. No explicó cómo resolver conflictos ni aclaró que las ramas no los evitan todos.
- **Decisión del grupo:** Mantener ramas individuales y Pull Requests. Usar ramas por funcionalidad cuando empiece el desarrollo del código.

---

### IA-02 · 26/10/2026 · S3 – Actores y casos de uso

- **Integrante:** Diana Bermeo.
- **Herramienta:** ChatGPT – GPT-6.
- **Objetivo:** Identificar los actores y organizar los casos de uso de Visión Integral 360.
- **Prompt (resumen):** Orientación para los casos de uso, tomando como referencia CampusEats, manteniendo la primera versión del DAS y separando a los actores de los sistemas externos.
- **Respuesta (resumen):** Identificó a los usuarios del dashboard y a los sistemas externos (Redmine, Excel online). Propuso un catálogo de 11 casos de uso.
- **Qué usamos:** Los actores, el catálogo de 11 casos de uso y sus prioridades.
- **Qué descartamos y por qué:** Etiquetas innecesarias en los nombres de los actores. Las integraciones directas con GitLab y SonarQube, porque no están confirmadas.
- **Verificación:** Se contrastó con el DAS inicial, la entrevista y las indicaciones del docente.
- **¿Error de la IA?:** Omisión. Hubo que ajustarla para conservar los requisitos de la primera versión.
- **Decisión del grupo:** Conservar los actores y el catálogo de 11 casos de uso.

---

### IA-03 · 26/10/2026 · S3 – Diagrama de casos de uso UML

- **Integrante:** Diana Bermeo.
- **Herramienta:** ChatGPT – GPT-6.
- **Objetivo:** Representar los actores, los casos de uso y sus relaciones en PlantUML.
- **Prompt (resumen):** Cómo poner los actores fuera de la frontera y cómo usar «include» y «extend».
- **Respuesta (resumen):** Código PlantUML con los actores, los 11 casos de uso, la frontera y las relaciones.
- **Qué usamos:** La estructura del diagrama y el «include» de CU-01 a CU-04.
- **Qué descartamos y por qué:** En ese momento se descartó el «extend» entre CU-10 y CU-09 y se usó «include».
- **Verificación:** Se compararon las relaciones con el catálogo y con las especificaciones de CU-09 y CU-10.
- **¿Error de la IA?:** Omisión de coherencia entre la relación y la especificación.
- **Decisión del grupo:** «include» entre CU-09 y CU-10. **Corregido después (ver IA-08):** la versión final del DAS usa **CU-10 «extend» CU-09** (sección 2.2 y decisión P-2 de la vista de procesos), porque CU-10 solo se ejecuta si la evaluación está habilitada y esa versión de los datos no fue evaluada.

---

### IA-04 · 26/10/2026 · S3 – Revisión de especificaciones

- **Integrante:** Camilo Fierro
- **Herramienta:** ChatGPT – GPT-6.
- **Objetivo:** Revisar las especificaciones, sobre todo los flujos alternativos y las excepciones.
- **Prompt (resumen):** Cómo redactar precondiciones, postcondiciones, flujos y excepciones con el formato de CampusEats.
- **Respuesta (resumen):** Revisó CU-01, CU-09 y CU-10 y propuso ajustar los pasos, los puntos de inicio de los flujos alternativos y las excepciones.
- **Qué usamos:** La estructura de las tres especificaciones, el formato `E-01 (Paso X)` y los requisitos especiales medibles.
- **Qué descartamos y por qué:** Cambiar CU-10 por CU-05 entre los casos prioritarios. Se corrigió además una excepción que señalaba dos pasos.
- **Verificación:** Se comparó con CampusEats y con el Taller 2: flujos de 5 a 10 pasos, al menos dos flujos alternativos y requisitos medibles.
- **¿Error de la IA?:** Omisión. Algunos flujos no cumplían la estructura pedida.
- **Decisión del grupo:** Mantener CU-01, CU-09 y CU-10 como casos prioritarios.

---

### IA-05 · 26/10/2026 · S3 – Matriz de trazabilidad

- **Integrante:** Diana Bermeo.
- **Herramienta:** ChatGPT – GPT-6.
- **Objetivo:** Relacionar los objetivos específicos con los casos de uso.
- **Prompt (resumen):** Relacionar los casos de uso con los cinco objetivos de la primera versión y distinguir los objetivos de arquitectura de las funciones del sistema.
- **Respuesta (resumen):** Una matriz de objetivos y casos de uso, más una tabla con RF-01 a RF-08.
- **Qué usamos:** La matriz, sus justificaciones y la correspondencia con los RF.
- **Qué descartamos y por qué:** Objetivos nuevos. También se evitó tratar las actividades del DAS (stakeholders, vistas 4+1) como funciones del dashboard.
- **Verificación:** Se comparó con los objetivos de la primera versión y se revisó que cada objetivo tuviera al menos un caso de uso.
- **¿Error de la IA?:** Omisión. Algunos objetivos se cumplen con trabajo de arquitectura y no con funciones del sistema.
- **Decisión del grupo:** Mantener los cinco objetivos originales.

---

### IA-06 · 26/10/2026 · S3 – Preparación del PDF de entrega

- **Integrante:** Diana Bermeo.
- **Herramienta:** ChatGPT – GPT-6.
- **Objetivo:** Dar al documento de casos de uso el formato de entrega.
- **Prompt (resumen):** Pasar el Markdown del DAS a PDF con portada, diagrama UML, tablas y especificaciones.
- **Respuesta (resumen):** Estructuró el PDF con portada y los cinco apartados de la sección 2.
- **Qué usamos:** La organización, la portada y la presentación de las tablas.
- **Qué descartamos y por qué:** La primera versión del PDF, porque no incluía la imagen del diagrama UML.
- **Verificación:** Se revisó contra el Taller 2 que estuvieran la portada, los cinco apartados y el diagrama.
- **¿Error de la IA?:** Omisión. Faltaba el diagrama en la primera conversión.
- **Decisión del grupo:** Usar el PDF corregido, después de la revisión del equipo.

---

### IA-07 · (26/10–01/11/2026) · S4 – Vista lógica del dominio (sección 3)

- **Integrante:** Grupo B.
- **Herramienta:** ChatGPT — GPT-6.
- **Objetivo:** Identificar las clases del dominio a partir de escenarios y justificar sus relaciones y multiplicidades.
- **Prompt (resumen):** Solicitamos apoyo para distinguir clases, atributos y sistemas externos a partir de los escenarios de CU-01, CU-02, CU-09 y CU-10, y para representar un modelo conceptual con multiplicidades y tipos de negocio.
- **Respuesta de la IA:** Propuso una clasificación de candidatos mediante cinco preguntas y un diagrama inicial de clases con diccionario de datos y relaciones.
- **Qué usamos:** Los escenarios E-01 a E-04, las cinco preguntas, las **13 clases iniciales**, el uso de tipos de negocio y la decisión de permitir asociaciones opcionales cuando hay datos ambiguos.
- **Qué descartamos y por qué:** No modelamos como entidades a los actores, pantallas, controladores, tablas físicas ni sistemas externos como Redmine y Excel.
- **Verificación:** Contrastamos la propuesta con el diagrama y el diccionario de ENTREGA3; revisamos que cada relación incluyera multiplicidades y que las reglas de correspondencia ambigua estuvieran descritas.
- **¿Error de la IA?:** En la primera versión, la exclusividad de `ReferenciaOrigen` figuraba en el texto pero no quedó representada en el diagrama.
- **Decisión del grupo:** Incorporar `{xor}` en el diagrama corregido. Las clases `RegistroEvaluacion`, `Notificacion`, `IncidenciaSincronizacion` y `PerfilUsuario` se añadieron en la consolidación posterior, elevando el modelo a **17 clases**, sin cambiar el historial de la entrega original.
---

### IA-08 · Semana 5 (02–08/11/2026) · S5 – Vista de procesos (sección 4)

- **Integrante:** Grupo B.
- **Herramienta:** Asistencia de IA para análisis y diagramación.
- **Objetivo:** Representar los flujos de los casos de uso mediante diagramas de robustez y secuencia.
- **Prompt (resumen):** Consultamos cómo representar la interacción entre actor, borde, control y entidad para CU-01, CU-09 y CU-10, incluyendo fallos de las fuentes, correspondencias ambiguas y alertas duplicadas.
- **Respuesta de la IA:** Sugirió organizar mensajes y operaciones en diagramas de robustez y secuencia a partir de las especificaciones.
- **Qué usamos:** Los diagramas iniciales de **CU-01, CU-09 y CU-10**, el manejo de fallos de cada fuente y el control de unicidad de alertas.
- **Qué descartamos y por qué:** No consideramos una caída de una sola fuente como fallo total si la otra seguía disponible; tampoco generar alertas sin datos suficientes.
- **Verificación:** Comparamos los diagramas con los flujos alternativos y excepciones de ENTREGA4 y con la retroalimentación recibida.
- **¿Error de la IA?:** La propuesta inicial no representó adecuadamente el borde del Temporizador ni un mensaje asíncrono justificado; también faltó enlazar las operaciones de secuencia con el diagrama de clases.
- **Decisión del grupo:** Corregir los diagramas usando el borde `Planificador`, el mensaje asíncrono `encolarSincronizacion()` y una tabla de trazabilidad CU → secuencia → operaciones. En el DAS integrado ampliamos el modelado de tres a ocho casos y mantenemos las entidades separadas de pantallas, controles y adaptadores.

---

### IA-07 · Semana 4 (26/10–01/11/2026) — Vista lógica

- **Integrante:** Grupo B.
- **Herramienta:** ChatGPT — GPT-6.
- **Objetivo:** Identificar las clases del dominio a partir de escenarios y justificar sus relaciones y multiplicidades.
- **Prompt (resumen):** Solicitamos apoyo para distinguir clases, atributos y sistemas externos a partir de los escenarios de CU-01, CU-02, CU-09 y CU-10, y para representar un modelo conceptual con multiplicidades y tipos de negocio.
- **Respuesta de la IA:** Propuso una clasificación de candidatos mediante cinco preguntas y un diagrama inicial de clases con diccionario de datos y relaciones.
- **Qué usamos:** Los escenarios E-01 a E-04, las cinco preguntas, las **13 clases iniciales**, el uso de tipos de negocio y la decisión de permitir asociaciones opcionales cuando hay datos ambiguos.
- **Qué descartamos y por qué:** No modelamos como entidades a los actores, pantallas, controladores, tablas físicas ni sistemas externos como Redmine y Excel.
- **Verificación:** Contrastamos la propuesta con el diagrama y el diccionario de ENTREGA3; revisamos que cada relación incluyera multiplicidades y que las reglas de correspondencia ambigua estuvieran descritas.
- **¿Error de la IA?:** En la primera versión, la exclusividad de `ReferenciaOrigen` figuraba en el texto pero no quedó representada en el diagrama.
- **Decisión del grupo:** Incorporar `{xor}` en el diagrama corregido. Las clases `RegistroEvaluacion`, `Notificacion`, `IncidenciaSincronizacion` y `PerfilUsuario` se añadieron en la consolidación posterior, elevando el modelo a **17 clases**, sin cambiar el historial de la entrega original.

---

### IA-08 · Semana 5 (02–08/11/2026) — Vista de procesos

- **Integrante:** Grupo B.
- **Herramienta:** Asistencia de IA para análisis y diagramación.
- **Objetivo:** Representar los flujos de los casos de uso mediante diagramas de robustez y secuencia.
- **Prompt (resumen):** Consultamos cómo representar la interacción entre actor, borde, control y entidad para CU-01, CU-09 y CU-10, incluyendo fallos de las fuentes, correspondencias ambiguas y alertas duplicadas.
- **Respuesta de la IA:** Sugirió organizar mensajes y operaciones en diagramas de robustez y secuencia a partir de las especificaciones.
- **Qué usamos:** Los diagramas iniciales de **CU-01, CU-09 y CU-10**, el manejo de fallos de cada fuente y el control de unicidad de alertas.
- **Qué descartamos y por qué:** No consideramos una caída de una sola fuente como fallo total si la otra seguía disponible; tampoco generar alertas sin datos suficientes.
- **Verificación:** Comparamos los diagramas con los flujos alternativos y excepciones de ENTREGA4 y con la retroalimentación recibida.
- **¿Error de la IA?:** La propuesta inicial no representó adecuadamente el borde del Temporizador ni un mensaje asíncrono justificado; también faltó enlazar las operaciones de secuencia con el diagrama de clases.
- **Decisión del grupo:** Corregir los diagramas usando el borde `Planificador`, el mensaje asíncrono `encolarSincronizacion()` y una tabla de trazabilidad CU → secuencia → operaciones. En el DAS integrado ampliamos el modelado de tres a ocho casos y mantenemos las entidades separadas de pantallas, controles y adaptadores.

---

### IA-09 · 16/11/2026 · Semana 6 — Vista de desarrollo

- **Integrante:** Lady Robalino.
- **Herramienta:** Claude (chat).
- **Objetivo:** Revisar la organización de paquetes, dependencias, plataformas y carpetas del repositorio.
- **Prompt (resumen):** Compartimos los casos de uso, los diagramas de procesos, las clases y la estructura del repositorio para solicitar una propuesta de paquetes y dependencias.
- **Respuesta de la IA:** Propuso inicialmente nueve paquetes, once dependencias y una estructura de carpetas alineada con los paquetes.
- **Qué usamos:** La agrupación funcional, la separación de controles y adaptadores y el análisis de ciclos entre paquetes.
- **Qué descartamos y por qué:** Un paquete único de dominio que provocaba dependencias cíclicas y la organización de carpetas exclusivamente por tipo técnico.
- **Verificación:** En la revisión original se recorrieron las once dependencias y se compararon controles y adaptadores con sus paquetes; posteriormente contrastamos la clasificación con las observaciones del docente.
- **¿Error de la IA?:** La primera propuesta contenía un ciclo y una referencia incorrecta a la numeración del DAS.
- **Decisión del grupo:** Actualizar a **13 paquetes** con notación UML, situar `ControlIntegracion` en el dominio `Consolidación`, clasificar `Persistencia` y `Tareas programadas` como `«utilitario»` y unificar la plataforma en **React, Node.js 22/Express, BullMQ/Redis 7 y PostgreSQL 16**. Django/Celery se mantuvo únicamente como alternativa descartada.

---

### IA-10 · 23/11/2026 · Semana 7 — Vista de despliegue

- **Integrante:** Grupo B.
- **Herramienta:** Claude (Anthropic).
- **Objetivo:** Definir componentes, nodos de ejecución, artefactos, comunicaciones y medidas de seguridad de Visión Integral 360.
- **Prompt (resumen):** Solicitamos una propuesta de despliegue para React, Node.js y las integraciones con Redmine y Excel online, tomando como base las vistas anteriores e indicando puertos, protocolos, decisiones y supuestos.
- **Respuesta de la IA:** Propuso el dashboard, el backend, la cola y la base de datos; dos contenedores `api` y `worker` para la misma imagen del backend; Nginx; y tablas de conexiones y nodos.
- **Qué usamos:** La separación entre `api` y `worker`, las comunicaciones HTTPS 443, HTTP interno 3000, PostgreSQL 5432, Redis 6379 y SMTP 587; la lectura de Microsoft Graph desde el worker y las credenciales fuera del código fuente.
- **Qué descartamos y por qué:** La conexión directa de React con PostgreSQL, por el riesgo de saltarse los controles de permisos; la sincronización dentro del proceso de la API, porque competiría con las consultas; y la descarga manual habitual del Excel, porque dificulta la trazabilidad y la actualización.
- **Verificación:** Contrastamos el diagrama con las tablas de nodos y comunicaciones de ENTREGA6 y con la trazabilidad de paquetes del DAS integrado.
- **¿Error de la IA?:** La primera versión conservaba nombres antiguos y elementos ajenos al reto; además, varias etiquetas del diagrama de despliegue se superponían.
- **Decisión del grupo:** Unificar las tecnologías en todas las vistas, eliminar referencias ajenas al proyecto y presentar el despliegue con fondo claro y etiquetas legibles. Microsoft Graph y SMTP siguen sujetos a autorización institucional.

---

### IA-11 · 27/11/2026 · Semana 8 — Integración del DAS y presentación

- **Integrante:** Lady Robalino.
- **Herramienta:** Claude (chat).
- **Objetivo:** Preparar la exposición y comprobar que las seis vistas arquitectónicas siguieran el mismo recorrido.
- **Prompt (resumen):** Compartimos el DAS completo, la presentación y los diagramas para solicitar una explicación de las decisiones arquitectónicas y de las comunicaciones representadas.
- **Respuesta de la IA:** Elaboró una guía de exposición, una descripción de las conexiones y preguntas de repaso sobre componentes, puertos y seguridad.
- **Qué usamos:** El recorrido del caso **CU-02 – Consultar detalle de proyecto**, desde `VistaDetalleProyecto` y `ControlDetalleProyecto` hasta el backend Node.js/Express y PostgreSQL. También la explicación de Nginx como proxy inverso entre HTTPS 443 y HTTP interno 3000.
- **Qué descartamos y por qué:** Capturas que empleaban nombres antiguos (`DisparadorSincronizacion`, `Orquestación de integración`) y cualquier afirmación de redundancia o alta disponibilidad no contemplada en el diseño.
- **Verificación:** Contrastamos la guía con el vocabulario unificado del DAS, la tabla de comunicaciones y la presentación centrada en CU-02.
- **¿Error de la IA?:** Las propuestas de explicación podían reutilizar denominaciones antiguas; las sustituimos por `Planificador`, `Consolidación` e `Integración de fuentes`.
- **Decisión del grupo:** Defender CU-02 como caso de trazabilidad de punta a punta y utilizar la terminología vigente en todas las diapositivas.

---



