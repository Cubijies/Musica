---
tipo: documento_directivo
id: DOC-003
aliases:
  - DOC-003
titulo: "Diccionario Maestro de Propiedades v1.1"
subtipo: "diccionario"
version: "1.1"
estado_trabajo: vigente
proyecto: ARQUITECTURA_MEMORIA_MUSICAL
fecha_creacion: 2026-12-11
fecha_revision: 2026-12-18
tags:
  - diccionario
---

# DOCUMENTO 03 — DICCIONARIO MAESTRO DE PROPIEDADES

## Arquitectura neuronal de la memoria musical

**Versión:** 1.1  
**Fecha:** 11 de diciembre de 2026 (v1.0) · 18 de diciembre de 2026 (v1.1)  
**Sistema documental:** Obsidian  
**Estado:** Vigente. La v1.0 se conserva en [[03a - Diccionario Maestro de Propiedades v1.0 (archivado)]]. Cambios justificados en [[DEC-001 Diccionario v1.1 y convenciones]].

---

# 1. Propósito

Este diccionario establece las propiedades normalizadas que se utilizarán en las notas del proyecto _Arquitectura neuronal de la memoria musical_.

Sus objetivos son:

1. Unificar la estructura de las notas.
    
2. Evitar propiedades duplicadas o contradictorias.
    
3. Facilitar la navegación mediante enlaces internos.
    
4. Permitir consultas, filtros y agrupaciones con Obsidian Bases.
    
5. Diferenciar los documentos de dirección, las fuentes científicas y los hallazgos derivados de ellas.
    
6. Conservar la trazabilidad de las afirmaciones y conclusiones.
    
7. Facilitar auditorías y revisiones futuras.
    

**Principio fundamental:** las propiedades organizan la información; el cuerpo de cada nota conserva el análisis, los argumentos, las interpretaciones y las limitaciones.

# 2. Reglas generales de nomenclatura

Todas las propiedades seguirán estas reglas:

- Utilizar nombres en `snake_case`.
    
- Escribir los nombres de propiedades sin espacios ni tildes.
    
- Mantener los valores controlados sin tildes y preferiblemente en minúsculas.
    
- Utilizar listas cuando una propiedad pueda contener varios valores.
    
- Utilizar números para cantidades y puntuaciones.
    
- Utilizar fechas con formato `AAAA-MM-DD`.
    
- Utilizar enlaces internos de Obsidian cuando una propiedad represente una relación entre notas.
    
- No crear una propiedad nueva sin comprobar primero si existe otra que cumpla la misma función.
    

Ejemplo correcto:

```
estado_trabajo: en_revision
fecha_revision: 2026-12-11
dimensiones:
  - "[[DM_03_Sistemas_de_Memoria]]"
  - "[[DM_04_Procesos_Temporales]]"
```

Ejemplo que debemos evitar:

```
Estado: En revisión
fecha de revisión: 11/12/26
areas: memoria, cerebro, musica
```

La segunda estructura introduce variaciones de nombres, formatos y valores que dificultan las consultas posteriores.

# 3. Tipos de datos admitidos

Utilizaremos principalmente los tipos nativos de propiedades de Obsidian.

|Tipo|Uso|Ejemplo|
|---|---|---|
|Texto|Identificadores, títulos y descripciones breves|`id: DOC-003`|
|Número|Año, puntuación o cantidad|`anio: 2009`|
|Lista|Varios autores, métodos o enlaces|`metodo: [fMRI, EEG]`|
|Casilla|Condición verdadera o falsa|`limitaciones_pendientes: true`|
|Fecha|Fecha de revisión o creación|`fecha_revision: 2026-12-11`|
|Etiquetas|Clasificación temática|`tags: [memoria-musical]`|
|Enlace interno|Relación entre notas|`"[[DM_03_Sistemas_de_Memoria]]"`|

Nota: los enlaces internos deben escribirse entre comillas dentro del YAML. Así Obsidian puede interpretarlos como enlaces sin confundirlos con otros caracteres del formato.

# 4. Diccionario de propiedades

## 4.1. Propiedades generales

Estas propiedades podrán utilizarse en distintas clases de notas, siempre que tengan sentido para ellas.

|Propiedad|Tipo|Obligatoria|Función|
|---|---|---|---|
|`tipo`|Texto|Sí|Identifica la clase de nota.|
|`id`|Texto|Sí|Identificador único y estable.|
|`titulo`|Texto|Recomendable|Título descriptivo de la nota.|
|`proyecto`|Enlace interno|Sí, cuando corresponda|Vincula la nota con el proyecto principal.|
|`estado_trabajo`|Texto|Sí|Indica el estado operativo de la nota.|
|`fecha_creacion`|Fecha|Sí|Fecha de creación.|
|`fecha_revision`|Fecha|Recomendable|Última revisión sustantiva.|
|`dimensiones`|Lista de enlaces|Según corresponda|Dimensiones de investigación relacionadas.|
|`tags`|Etiquetas|Opcional|Clasificación temática complementaria.|

No todas las notas tendrán todas estas propiedades. La plantilla de cada clase determinará cuáles son necesarias.

## 4.2. Propiedad `tipo`

Identifica la naturaleza documental de cada nota.

Valores permitidos:

|Valor|Significado|
|---|---|
|`documento_directivo`|Documento que define el proyecto o su organización.|
|`dimension`|Área de investigación del Mapa Maestro.|
|`publicacion`|Artículo, libro, tesis u otra fuente documental.|
|`evidencia`|Registro de un hallazgo científico evaluado.|
|`pregunta`|Interrogante de investigación.|
|`hipotesis`|Proposición que debe contrastarse.|
|`decision`|Decisión metodológica o de organización.|
|`sintesis`|Integración crítica de resultados.|
|`bitacora`|Registro de actividades y avances.|
|`analisis_critico`|**(v1.1)** Análisis crítico de una publicación o de un grupo de publicaciones.|
|`auditoria_estadistica`|**(v1.1)** Auditoría de los análisis estadísticos de una publicación.|
|`auditoria_metodologica`|**(v1.1)** Auditoría metodológica o comparativa.|
|`auditoria_instrumental`|**(v1.1)** Verificación de los instrumentos utilizados por una publicación.|
|`metodologia`|**(v1.1)** Protocolo o norma de método.|
|`fundamento_conceptual`|**(v1.1)** Nota de fundamentos conceptuales que sostiene el marco del proyecto.|
|`documento_maestro`|**(v1.1)** Documento de integración y control de evidencia.|

Regla: una nota tendrá un único valor `tipo`.

No debemos clasificar una publicación como evidencia. Una publicación puede contener varios hallazgos, y cada hallazgo puede necesitar su propia ficha de evidencia.

## 4.3. Propiedad `id`

Identificador único de cada nota.

Convención propuesta:

|Clase|Prefijo|Ejemplo|
|---|---|---|
|Documento directivo|DOC|`DOC-003`|
|Dimensión|DM|`DM-03`|
|Publicación|PUB|`PUB-0001`|
|Evidencia|EVD|`EVD-0001`|
|Pregunta|P|`P-003`|
|Hipótesis|HIP|`HIP-001`|
|Decisión|DEC|`DEC-001`|
|Síntesis|SIN|`SIN-001`|

El identificador no debe cambiar cuando se modifica el título de una nota.

Los DOI y otros identificadores externos no sustituyen el identificador interno. Se conservarán en sus propiedades correspondientes.

## 4.4. Propiedad `estado_trabajo`

Indica el estado operativo de una nota, no el grado de certeza científica.

Valores permitidos:

|Valor|Significado|
|---|---|
|`no_iniciada`|Nota prevista, todavía sin desarrollar.|
|`en_exploracion`|Investigación preliminar.|
|`en_revision`|Revisión documental y análisis.|
|`en_integracion`|Relacionando resultados con otras áreas.|
|`revision_pendiente`|Necesita comprobaciones adicionales.|
|`provisionalmente_cerrada`|Desarrollo suficiente por el momento, sujeto a reapertura.|
|`vigente`|Documento normativo actualmente aplicable.|
|`archivada`|Nota conservada, pero sin actividad actual.|
|`analizado`|**(v1.1)** Publicación o ficha con análisis completo del nivel de lectura indicado.|
|`revisado`|**(v1.1)** Nota revisada una vez por el director operativo.|
|`provisional`|**(v1.1)** Contenido útil pero sujeto a ampliación; no citar como definitivo.|
|`en_desarrollo`|**(v1.1)** Nota en elaboración.|
|`desarrollado`|**(v1.1)** Elaboración suficiente, pendiente de auditoría.|
|`verificado_con_limites`|**(v1.1)** Verificada con límites declarados en el cuerpo.|
|`documento_base`|**(v1.1)** Documento de método base, aún sin vigencia formal.|

Importante: `vigente` se utilizará principalmente en documentos directivos y decisiones. No significa que una hipótesis o afirmación científica esté demostrada.

## 4.5. Propiedad `estado_evidencia`

Esta propiedad se utilizará cuando sea necesario evaluar el estado del conocimiento sobre una afirmación o pregunta concreta.

Valores permitidos:

|Valor|Interpretación|
|---|---|
|`E0`|Sin explorar.|
|`E1`|Evidencia inicial.|
|`E2`|Evidencia en evaluación.|
|`E3`|Evidencia convergente.|
|`E4`|Evidencia consolidada para la pregunta concreta.|
|`EC`|Evidencia controvertida o contradictoria.|

Esta escala es un instrumento interno de seguimiento del proyecto. No equivale a GRADE ni reemplaza la evaluación metodológica de cada estudio.

**Regla esencial:** E4 no significa verdad universal. Significa que, para una pregunta delimitada, la evidencia disponible ha alcanzado un nivel de consistencia que justificamos como consolidado.

Tampoco debe confundirse el estado de una publicación con el estado de la evidencia sobre una pregunta. Un estudio puede ser metodológicamente sólido y, sin embargo, formar parte de un campo todavía controvertido.

## 4.6. Propiedad `prioridad`

Tipo: número.

Escala operativa: de 1 a 25, según la fórmula propuesta en el Mapa Maestro:

[  
P=\frac{2R+2G+U+C}{E}  
]

Donde:

- R: relevancia científica.
    
- G: gravedad del vacío de conocimiento.
    
- U: utilidad potencial.
    
- C: conectividad con otras dimensiones.
    
- E: esfuerzo estimado de investigación.
    

Los factores se puntúan de 1 a 5.

Interpretación:

|Resultado|Prioridad|
|---|---|
|6 o superior|Muy alta|
|4 a 5,99|Alta|
|2 a 3,99|Media|
|Menor de 2|Baja|

Esta puntuación sirve para distribuir tiempo y recursos. No mide la calidad ni la certeza de la evidencia.

No se asignará prioridad automáticamente a todas las notas. Se utilizará principalmente en preguntas, dimensiones y líneas de investigación.

## 4.7. Propiedades y convenciones añadidas en v1.1

|Propiedad|Tipo|Uso|
|---|---|---|
|`aliases`|Lista|Propiedad nativa de Obsidian. Se usa para que los enlaces por identificador (`EVD-JANATA-2007-01`) o por nombres antiguos resuelvan sin editar los cuerpos.|
|`anio`|Número|**Año de edición impresa** (volumen o fascículo). Sin tilde.|
|`anio_en_linea`|Número|Año de primera publicación electrónica, solo cuando difiere de `anio`.|
|`tipo_evidencia`|Texto|`directa_meam`, `indirecta_memoria_autobiografica`, `indirecta_memoria_musical`, `indirecta_emocion_memoria`, `clinica_complementaria`, `indirecta_contexto`. Según el apartado 6 de la Matriz integradora.|
|`nivel_lectura`|Texto|`texto_completo`, `parcial`, `resumen`, `no_leido`, `previo_sin_reverificar` (publicación analizada antes de v1.1 cuya lectura no se ha vuelto a comprobar). Obligatoria en publicaciones: indica hasta dónde se leyó la fuente.|
|`pmcid`|Texto|Identificador PubMed Central, si existe.|
|`volumen`, `numero`, `paginas`, `revista`|Texto|Datos de la edición.|

Convenciones:
- `proyecto` admite el identificador `ARQUITECTURA_MEMORIA_MUSICAL` como texto; la nota raíz es [[Arquitectura de la Memoria Musical]].
- Se toleran propiedades heredadas ya presentes en notas anteriores: `fecha`, `version`, `subtipo`, `fuente_principal`.
- Una fuente solo puede tener `estado_evidencia` por encima de E1 cuando se haya leído al menos en `parcial`.
- Un valor "no verificado" es un dato válido: es preferible a una cifra inventada.

# 5. Propiedades específicas por clase de nota

## 5.1. Documentos directivos

Se utilizan para documentos como:

- Documento Fundacional.
    
- Mapa Maestro.
    
- Diccionario de Propiedades.
    
- Normas metodológicas.
    
- Protocolos de auditoría.
    

Propiedades:

|Propiedad|Tipo|Uso|
|---|---|---|
|`subtipo`|Texto|Clasificación del documento.|
|`version`|Texto|Versión documental.|
|`estado_trabajo`|Texto|Vigencia operativa.|
|`dimensiones`|Lista de enlaces|Áreas que organiza o regula.|

## 5.2. Dimensiones de investigación

Se utilizan para las diez dimensiones del Mapa Maestro.

Propiedades:

|Propiedad|Tipo|Uso|
|---|---|---|
|`numero_dimension`|Número|Identificador numérico del área.|
|`objetivo`|Texto|Propósito de la dimensión.|
|`preguntas`|Lista de enlaces|Preguntas asociadas.|
|`publicaciones`|Lista de enlaces|Fuentes relevantes.|
|`estado_trabajo`|Texto|Desarrollo del área.|
|`prioridad`|Número|Prioridad de investigación.|

Las listas de publicaciones y preguntas podrán mantenerse incompletas mientras el trabajo esté en desarrollo. Los enlaces entrantes de Obsidian también ayudarán a localizar las relaciones.

## 5.3. Publicaciones científicas

Una publicación representa una fuente documental única.

Propiedades:

|Propiedad|Tipo|Obligatoria|
|---|---|---|
|`titulo`|Texto|Sí|
|`autores`|Lista|Sí|
|`anio`|Número|Sí|
|`doi`|Texto|Si existe|
|`citekey`|Texto|Si se utiliza Zotero|
|`clase_documental`|Texto|Sí|
|`metodo`|Lista|Si se conoce|
|`dimensiones`|Lista de enlaces|Sí|
|`estado_trabajo`|Texto|Sí|

Valores permitidos para `clase_documental`:

- `estudio_original`
    
- `revision_narrativa`
    
- `revision_sistematica`
    
- `metaanalisis`
    
- `ensayo_clinico`
    
- `estudio_observacional`
    
- `estudio_cualitativo`
    
- `libro`
    
- `tesis`
    
- `otro`
    

Los métodos pueden incluir, entre otros:

- `fMRI`
    
- `EEG`
    
- `MEG`
    
- `PET`
    
- `DTI`
    
- `ensayo_controlado`
    
- `estudio_longitudinal`
    
- `estudio_transversal`
    
- `entrevista`
    
- `revision_documental`
    

La clasificación del diseño debe reflejar lo que realmente hizo el estudio. No debemos inferir un método por el título o el resumen.

## 5.4. Fichas de evidencia

Una publicación puede generar varias fichas de evidencia.

Cada ficha debe representar un hallazgo o una afirmación delimitada, no un resumen general de todo el artículo.

Propiedades:

|Propiedad|Tipo|Uso|
|---|---|---|
|`publicacion`|Lista de enlaces|Fuente que respalda el hallazgo.|
|`dimensiones`|Lista de enlaces|Áreas relacionadas.|
|`preguntas`|Lista de enlaces|Preguntas que ayuda a responder.|
|`nivel_resultado`|Texto|Tipo de resultado observado.|
|`direccion`|Texto|Dirección del hallazgo.|
|`estado_evidencia`|Texto|Evaluación provisional.|
|`limitaciones_pendientes`|Casilla|Si falta revisar limitaciones.|

Valores para `nivel_resultado`:

- `perceptivo`
    
- `cognitivo`
    
- `emocional`
    
- `neurofisiologico`
    
- `estructural`
    
- `clinico`
    
- `longitudinal`
    
- `preventivo`
    

Valores para `direccion`:

- `favorable`
    
- `desfavorable`
    
- `nulo`
    
- `mixto`
    
- `indeterminado`
    

La dirección describe el resultado respecto de una hipótesis o efecto concreto. No equivale a una valoración de calidad metodológica.

En el cuerpo de la ficha se documentarán:

1. Qué se investigó.
    
2. Qué se encontró.
    
3. Cómo se obtuvo el resultado.
    
4. Qué permite afirmar.
    
5. Qué no permite afirmar.
    
6. Limitaciones.
    
7. Posibles explicaciones alternativas.
    
8. Relación con otras investigaciones.
    

## 5.5. Preguntas de investigación

Propiedades:

|Propiedad|Tipo|Uso|
|---|---|---|
|`pregunta`|Texto|Formulación precisa.|
|`dimensiones`|Lista de enlaces|Áreas involucradas.|
|`estado_trabajo`|Texto|Desarrollo de la investigación.|
|`estado_evidencia`|Texto|Estado provisional del conocimiento.|
|`prioridad`|Número|Prioridad operativa.|
|`hipotesis_relacionadas`|Lista de enlaces|Hipótesis que se contrastarán.|
|`respuestas_provisionales`|Lista|Respuestas o conclusiones parciales.|

Una pregunta puede permanecer abierta aunque existan publicaciones relevantes. No debemos confundir tener bibliografía con haber resuelto un problema científico.

## 5.6. Hipótesis

Propiedades:

|Propiedad|Tipo|Uso|
|---|---|---|
|`hipotesis`|Texto|Proposición que se contrastará.|
|`preguntas`|Lista de enlaces|Preguntas relacionadas.|
|`dimensiones`|Lista de enlaces|Áreas involucradas.|
|`estado_trabajo`|Texto|Estado de investigación.|
|`estado_contrastacion`|Texto|Situación de la hipótesis.|

Valores para `estado_contrastacion`:

- `sin_contrastar`
    
- `en_evaluacion`
    
- `apoyo_parcial`
    
- `apoyo_convergente`
    
- `no_apoyada`
    
- `contradicha`
    
- `indeterminada`
    

Una hipótesis no debe considerarse demostrada simplemente porque se encuentren resultados compatibles con ella. Deben examinarse también los resultados contrarios y las explicaciones alternativas.

## 5.7. Decisiones metodológicas

Estas notas conservarán el motivo de las decisiones tomadas durante la investigación.

Propiedades:

|Propiedad|Tipo|Uso|
|---|---|---|
|`decision`|Texto|Decisión adoptada.|
|`motivo`|Texto|Justificación.|
|`afecta_a`|Lista de enlaces|Notas o áreas afectadas.|
|`fecha_decision`|Fecha|Fecha de adopción.|
|`estado_trabajo`|Texto|Vigencia o situación.|

Ejemplos:

- Adoptar Zotero como gestor bibliográfico.
    
- Utilizar Obsidian Bases antes de incorporar Dataview.
    
- Separar publicaciones y fichas de evidencia.
    
- No considerar la activación cerebral como demostración de neuroprotección.
    

# 6. Reglas de relaciones entre notas

Las relaciones se construirán mediante enlaces internos.

Ejemplo:

```
dimensiones:
  - "[[DM_02_Arquitectura_Cerebral]]"
  - "[[DM_03_Sistemas_de_Memoria]]"
```

Reglas:

1. Una publicación puede relacionarse con varias dimensiones.
    
2. Una dimensión puede reunir muchas publicaciones.
    
3. Una publicación puede originar varias fichas de evidencia.
    
4. Una ficha de evidencia puede contribuir a responder una pregunta.
    
5. Una pregunta puede estar relacionada con varias hipótesis.
    
6. Una síntesis puede reunir evidencias procedentes de diferentes dimensiones.
    
7. No se duplicará una publicación para incluirla en varias áreas.
    

Los enlaces expresan relaciones documentales. No demuestran relaciones causales ni científicas.

Por ejemplo, que una publicación esté vinculada a memoria autobiográfica y corteza prefrontal no demuestra por sí mismo que una región cerebral cause la recuperación de recuerdos autobiográficos.

# 7. Propiedades que NO debemos crear

Para evitar complejidad innecesaria, quedan descartadas inicialmente las siguientes prácticas:

- Crear una propiedad para cada término científico.
    
- Introducir párrafos completos dentro del YAML.
    
- Guardar matrices enteras en propiedades.
    
- Duplicar el título de una nota en múltiples campos.
    
- Utilizar `tags` como sustituto de las relaciones entre notas.
    
- Crear una propiedad diferente para cada sinónimo.
    
- Introducir conclusiones científicas en campos de clasificación.
    
- Confundir calidad metodológica, estado de revisión y certeza de la evidencia.
    

Si en el futuro aparece una necesidad real, podremos ampliar el diccionario mediante una nueva versión.

# 8. Convención de nombres de archivos

Para mantener la coherencia entre el nombre de archivo y su identificador:

|Clase|Convención|
|---|---|
|Documento|`00 - Documento Fundacional`|
|Dimensión|`DM_01_Fenomeno_Musical`|
|Publicación|`PUB-0001 - Apellido - Año`|
|Evidencia|`EVD-0001 - Tema breve`|
|Pregunta|`P-001 - Pregunta breve`|
|Hipótesis|`HIP-001 - Tema breve`|
|Decisión|`DEC-001 - Tema breve`|

Los nombres de archivo podrán contener descripciones más extensas. El identificador interno será el elemento estable.

# 9. Política de modificaciones

Este diccionario será la referencia normativa para todas las nuevas notas.

Toda modificación posterior deberá:

1. Tener una justificación.
    
2. Identificar las propiedades afectadas.
    
3. Revisar su compatibilidad con las notas existentes.
    
4. Evitar cambios masivos sin auditoría previa.
    
5. Registrar la modificación en la bitácora.
    
6. Incrementar la versión del diccionario cuando corresponda.
    

No se realizarán sustituciones automáticas sobre notas existentes sin antes generar un informe de diagnóstico y una copia de seguridad verificable.

# 10. Criterio de implementación

La implementación será gradual.

Primero se aplicará el diccionario a los documentos directivos ya existentes. Después se crearán las plantillas de las clases documentales y se probarán con un pequeño conjunto de notas nuevas.

No se crearán miles de fichas ni se modificarán archivos existentes de forma masiva.

Se utilizará Obsidian Bases como herramienta nativa de consulta y visualización. Solo se considerarán plugins adicionales si aparece una necesidad concreta que la funcionalidad nativa no pueda resolver.

# 11. Regla científica fundamental

La arquitectura documental debe preservar la diferencia entre:

- Lo que una investigación propone.
    
- Lo que efectivamente mide.
    
- Lo que encuentra.
    
- Lo que sus resultados permiten inferir.
    
- Lo que todavía permanece sin demostrar.
    

El sistema no debe facilitar únicamente la acumulación de publicaciones. Debe permitir detectar contradicciones, debilidades metodológicas, vacíos de conocimiento y afirmaciones que excedan los resultados disponibles.

**El objetivo no es construir una biblioteca de información sobre música y cerebro, sino un sistema de investigación capaz de producir conclusiones justificadas, revisables y trazables.**

---

**Fin del Documento 03 — Diccionario Maestro de Propiedades v1.0**

---

## Registro de cambios

- **v1.1 (2026-12-18).** Se añaden valores a `tipo` y `estado_trabajo` que el proyecto ya usaba, las propiedades de la sección 4.7 y la regla de año de edición. No se alteró ninguna regla previa. Justificación y propiedades afectadas en [[DEC-001 Diccionario v1.1 y convenciones]].
- **v1.0 (2026-12-11).** Propuesta normativa inicial.
