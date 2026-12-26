---
tipo: documento_directivo
id: DOC-004
aliases:
  - DOC-004
titulo: "Estado Maestro y Continuidad"
subtipo: "registro_operativo"
version: "1.2"
estado_trabajo: vigente
proyecto: ARQUITECTURA_MEMORIA_MUSICAL
fecha_creacion: 2026-12-18
fecha_revision: 2026-12-25
tags:
  - estado
  - continuidad
---

# Estado Maestro y Continuidad

Registro operativo único del proyecto. Se actualiza al cierre de cada bloque de trabajo. Si se abre una conversación nueva, se empieza por aquí.

**Última actualización:** 2026-12-25 (incorporación documental de O'Shea et al. 2025; véase [[BIT-004 Incorporación de O'Shea 2025 y actualización de continuidad]])

## 1. Fase y estado
- **Fase I (naturaleza del fenómeno):** núcleo documentado. Ampliado con Ford, Kaiser, Jakubowski, Nawaz, Lesiuk y O'Shea et al. (2025).
- **Fase II (formación y consolidación):** iniciada. El corpus sigue sin evidencia directa de **formación** de asociaciones ([[SIN-005 Matriz de evidencia]]).
- **Integración:** primera versión de la matriz de evidencia (0.1) y de la matriz de hipótesis (0.1).
- **Estructura documental:** corregida en copia (YAML, alias, dimensiones, nombres). Reauditoría: ver [[BIT-001 Bitácora de cambios 2026-12-18]].

## 2. Inventario (103 notas Markdown visibles en main tras BIT-004)
| Carpeta | Notas |
|---|---|
| 00 Dirección del Proyecto | 6 |
| 01 Bibliografía | 28 |
| 02 Fichas de Evidencia | 20 |
| 03_METODOLOGIA | 3 |
| 04_FUNDAMENTOS_CONCEPTUALES | 2 |
| 05 Dimensiones | 10 |
| 06 Síntesis | 7 |
| 07 Bitácora y Decisiones | 6 |
| 08 Analisis Crítico | 21 |
| La arquitectura neural de recuerdos autobiográficos evocados por la música - PMC.pdf | 0 |

**Inventario histórico de v2 (88 notas; no describe el vault vigente):**

| Carpeta | Notas |
|---|---|
| 00 Dirección del Proyecto | 5 |
| 01 Bibliografía | 24 |
| 02 Fichas de Evidencia | 18 |
| 03_METODOLOGIA | 2 |
| 04_FUNDAMENTOS_CONCEPTUALES | 2 |
| 05 Dimensiones | 10 |
| 06 Síntesis | 5 |
| 07 Bitácora y Decisiones | 2 |
| 08 Analisis Crítico | 20 |

## 3. Decisiones vigentes
- [[DEC-001 Diccionario v1.1 y convenciones]]: Diccionario v1.1; año de edición impresa; nivel de lectura obligatorio; citas no verificadas como texto.

## 4. Reglas de operación
1. **Una conclusión no supera el nivel de lectura de su fuente.** Las fuentes leídas solo en resumen tienen `estado_trabajo: revision_pendiente` cuando se les abrió ficha.
2. No se modifican textos aprobados: se añaden adendas fechadas.
3. No hay cambios masivos sin copia y sin bitácora.
4. Un número que no se haya leído se escribe "no verificado".
5. Los tipos de evidencia no se suman.

## 5. Backlog priorizado
| # | Tarea | Estado |
|---|---|---|
| 1 | Lectura de fuente primaria: Falcon 2022, El Haj 2015, Salimpoor 2015, Janata 2007 y Jaffa 2025 | **Pendiente de incorporar los PDF propios**; véase [[BIT-003 Resolución de auditoría v3.1]]. Janata 2009 ya tiene PDF en el vault. Ren y Brown y LaBar: lectura parcial registrada. |
| 2 | Literatura P-001 | **Hecho** (SIN-008); ningún estudio MEAM con ánimo previo; Matt 1992 sin leer |
| 3 | Auditar notas previas contra el Protocolo | **Hecho para Janata 2009, Baird y El Haj ×3** (adendas). Quedan Janata 2007, Ford y otras |
| 4 | Releer Jacobsen | **Parcial** (extracto, sin figuras): 20 tríadas corregidas |
| 5 | Verificar citas pendientes | **Parcial** ([[SIN-007 Verificación bibliográfica 2026-12-19]]); faltan PMID y los ajustes de la cohorte |
| 6 | Protocolo de la señal sonora | **Borrador** ([[MET-MEAM-003 Registro de la señal sonora]]) |
| 7 | Completar DM_01–DM_10 | Pendiente |
| 8 | Texto completo de la cohorte 2025 (razones de riesgo, ajustes) | Pendiente |
| 9 | Separar el registro conversacional de Janata 2009 de la ficha bibliográfica canónica | **Resuelto** ([[BIT-003 Resolución de auditoría v3.1]]) |
| 10 | Leer Matt et al. (1992), Bower y Mayer, y verificar datos de Ucros | Pendiente |
| 11 | Integrar O'Shea et al. (2025) en bibliografía y matriz de evidencia; sincronizar análisis crítico local | **Parcial**: publicación y dos fichas EVD incorporadas en main; nota crítica local no visible en main al cierre de esta revisión |

## 6. Verificaciones abiertas
- PMID: LaBar y Cabeza, El Haj 2015, Salimpoor, Janata 2007, Baird, Ren y Brown, Kaiser; fascículo de Ren y Brown.
- Efecto de la errata de Janata (2009) sobre las conclusiones.
- Cifras de muestra y léxico de Janata (2007).
- Título final, revista y páginas de la versión publicada de Vuong et al. (2025).

## 7. Pregunta rectora y límites
Pregunta central: [[MATRIZ_INTEGRADORA_Y_MODELO_DE_INVESTIGACION_MEAM]], sección 1. La hipótesis preventiva (¿escuchar música antigua protege la memoria?) **no tiene evidencia directa**: véase [[SIN-002 Evidencia clínica y preventiva de contexto]].


## 8. Actualización documental (2026-12-25)

- Se incorporó [[OShea_2025_MEAM_Envejecimiento_Saludable]] en Bibliografía, con registro de texto completo, metadatos editoriales, método, resultados y límites.
- Se añadieron [[EVD_OSHEA_2025_Contenido_MEAM_Adultos_Mayores]] y [[EVD_OSHEA_2025_Emocion_Contenido_MEAM]] en Fichas de Evidencia. Se separaron los hallazgos descriptivos sobre contenido autobiográfico de las asociaciones entre emoción musical y categorías de recuerdo.
- El estudio de O'Shea et al. no se considera evidencia sobre el estado de ánimo previo a la escucha: sus valoraciones se refieren a emociones atribuidas a los fragmentos musicales.
- El inventario de la tabla refleja el árbol de archivos de la rama main después de esta incorporación (102 notas Markdown). La nota crítica de O'Shea que el usuario indica haber creado y la ampliación local de Lesiuk no estaban visibles en main durante esta revisión; no se contabilizan como cambios remotos hasta su sincronización.
- No se elevó el estado de evidencia por encima de E1: se trata de un estudio descriptivo con análisis exploratorios y límites culturales y de clasificación.


## 9. Dirección finalista y continuidad editorial (2026-12-25)

La investigación mantiene como referencia el Documento Fundacional [[00 - Documento Fundacional]] (DOC-000). La decisión registrada en [[BIT-005 Reorientación finalista, cierre de hipótesis y traducción práctica]] aclara la prioridad operativa y editorial; no sustituye la hipótesis general ni crea hipótesis oficiales nuevas.

**Finalidad:** comprender la relación entre música, memoria autobiográfica y organización neuronal para evaluar qué aplicaciones prácticas pueden fundamentarse en la evidencia y comunicarlo en un libro útil y científicamente responsable.

**Método:** investigación documental de fuentes existentes. No se abre una línea de diseño o ejecución de experimentos propios.

**Prioridad de trabajo:**
1. Recuperar y conservar las preguntas e hipótesis originales tal como constan en DOC-000 y en las matrices rectoras.
2. Completar únicamente las lecturas y auditorías necesarias para resolverlas, verificar afirmaciones centrales o corregir contradicciones.
3. Integrar los resultados y emitir un balance explícito de cada pregunta, con sus límites.
4. Avanzar hacia la síntesis científica y la escritura del manuscrito, evitando la expansión indefinida del corpus.

**Aplicación al libro:** se prevé un capítulo práctico sobre el uso de la música para favorecer la evocación y el acceso a recuerdos autobiográficos y, si la evidencia lo permite, el mantenimiento de ese acceso. Las estrategias deberán especificar población, intervención, resultados, duración, calidad de evidencia y límites.

**Distinciones obligatorias:** evocación puntual, facilitación del acceso, mantenimiento de una función y prevención/retraso del deterioro son resultados diferentes. Ninguno se inferirá automáticamente a partir de otro. En particular, la evocación de recuerdos no demuestra neuroprotección ni prevención de enfermedades neurodegenerativas.

**Control de alcance:** una nueva fuente o línea solo se incorporará si resuelve una contradicción importante, verifica una afirmación central, corrige un error o resulta indispensable para cerrar una pregunta original o fundamentar una aplicación. Los asuntos relacionados pero no necesarios no abrirán ramas de trabajo.

La siguiente sesión deberá comenzar por las preguntas originales y el estado real de las tareas pendientes. No se impondrá una reformulación de hipótesis sin contrastarla primero con DOC-000 y las matrices vigentes.


## 10. Principio rector y control de continuidad (2026-12-25)

- **Documento rector vigente:** [[PRINCIPIO RECTOR DEL PROYECTO]]. Establece que la finalidad central es investigar si la música puede contribuir a prevenir, retrasar, atenuar o compensar el deterioro de las capacidades mentales, y determinar qué ayuda práctica puede derivarse responsablemente de la evidencia.
- **Decisión registrada:** [[BIT-006 Decisión rectora y control de desviaciones 2026-12-25]].
- La memoria autobiográfica y su arquitectura neuronal son líneas instrumentales relevantes, pero no sustituyen la pregunta original ni agotan el alcance del proyecto.
- No se ampliarán ni reformularán hipótesis antes de recuperar literalmente las hipótesis originales del planteamiento fundacional.
- Se distinguirán evocación, facilitación, mejora funcional, mantenimiento, compensación/atenuación y prevención/retraso. Un resultado en un nivel no demuestra automáticamente otro.
- La revisión seguirá siendo documental y crítica; no se abrirá el diseño de experimentos propios como objetivo paralelo.
- La literatura testimonial y divulgativa podrá registrarse como indicio o conocimiento experiencial, identificando su naturaleza y sin confundirla con demostración causal.
- La incorporación de fuentes nuevas deberá justificar qué hipótesis o vacío original ayuda a resolver y cómo contribuye a una conclusión o aplicación práctica.
- La evaluación final deberá determinar qué estrategias pueden ayudar a las personas y con qué grado de evidencia. El libro será el medio de transferencia del conocimiento, no el fin último.

**Próximo paso obligatorio:** recuperar el planteamiento y las hipótesis originales, construir una matriz de cierre y continuar únicamente con las tareas necesarias para evaluarlas y traducir los resultados en ayuda práctica cuando sea posible.
