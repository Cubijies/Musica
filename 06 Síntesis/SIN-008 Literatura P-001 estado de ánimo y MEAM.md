---
tipo: sintesis
id: SIN-008
aliases:
  - SIN-008
titulo: "Literatura sobre P-001: estado de ánimo, probabilidad e intensidad en MEAM"
estado_trabajo: en_revision
proyecto: ARQUITECTURA_MEMORIA_MUSICAL
dimensiones:
  - "[[DM_05_Moduladores_Neurobiologicos]]"
  - "[[DM_04_Procesos_Temporales]]"
fecha_creacion: 2026-12-19
fecha_revision: 2026-12-19
tags:
  - MEAM
  - sintesis
  - P-001
---

# SIN-008. Literatura sobre P-001

**Pregunta:** ¿el estado emocional cambia la *probabilidad* de que aparezca el recuerdo o solo su *intensidad/valencia*? (véase [[SIN-006 Matriz de hipótesis]]).

**Alcance y límites de la búsqueda.** Unas 12 búsquedas y 14 lecturas por WebFetch (extractos resumidos). No es revisión sistemática: no se consultaron Google Scholar, preprints ni bases de tesis. Los niveles de lectura están en cada nota. Lo que no se halló no queda demostrado como inexistente.

## Hallazgo principal
**No se encontró ningún estudio MEAM que manipule o mida el estado de ánimo previo a la escucha y mida la recuperación.** Es una *no evidencia hallada*, no una prueba de que no exista.

## Fuentes
| Fuente | Nivel | Aporta | Alcance |
|---|---|---|---|
| [[Faul_LaBar_2023_Mood_Congruent_Memory_Revisited]] | parcial | Congruencia en recuerdo autobiográfico en 20/54 experimentos | Inconsistente; sin música ni separación probabilidad/intensidad |
| [[Eich_1994_Mood_Dependent_Memory_Personal_Past]] | resumen | Más cantidad recordada con ánimo coincidente | Material autogenerado, recuerdo libre |
| [[Eich_Macaulay_2000_Real_Moods_Required]] | resumen | Ánimos simulados ≠ reales | Sin cifras |
| [[Ucros_1989_Mood_State_Dependent_Memory_Metaanalisis]] | resumen | Efecto condicional a la metodología | Datos bibliográficos sin verificar |
| [[Matt_Vazquez_Campbell_1992_Mood_Congruent_Recall_Metaanalisis]] | no_leido | — | Sin resultados |
| [[Sakka_Saarikallio_2020_MEAM_Espontaneos_Depresion]] | parcial | Depresión: recuerdos más negativos (r = −0,55) | Valencia entre quienes recuperan; ánimo = rasgo clínico |
| [[Sheldon_Donahue_2017_Pistas_Emocionales_Memoria_Autobiografica]] | parcial | Valencia de la pista predice la del recuerdo | Congruencia con la pista, no con el oyente |
| [[Jakubowski_Francini_2023_Familiaridad_Expresion_Emocional]] | parcial | Familiaridad domina la probabilidad (7,67 frente a 2,80 recuerdos por oyente) | Ánimo no medido |
| [[Nawaz_Omigie_2025_Rasgos_Acusticos_MEAM]] | parcial | Pistas acústicas/tranquilas: menor probabilidad (B = −0,16) | Ánimo no medido |

Leídas y descartadas por tangenciales: Cady et al. (2008, sin efecto de condición sobre vividez, especificidad ni emoción), Talamini et al. (2022, no autobiográfica), Storbeck y Clore (2008, música como inducción de ánimo sobre priming de palabras, no memoria autobiográfica) y Beedie, Terry y Lane (2005, distinción ánimo/emoción, solo resumen).

## Lectura
- **Probabilidad:** apoyo directo solo en Eich et al. (1994), con material autogenerado; frágil (Ucros; Faul y LaBar). En MEAM, la probabilidad la explica sobre todo la **familiaridad** y rasgos acústicos de la pista.
- **Valencia/intensidad:** el mecanismo congruente con el ánimo tiene más apoyo para la *valencia de lo recuperado*, de forma inconsistente.
- **Ninguno de los dos mecanismos está probado en MEAM** (inferencia del proyecto, no leída).

## Diseño propuesto (inferencia de ingeniería e investigación, no evidencia)
- 2×2 más control: ánimo previo (positivo, negativo, neutro) × valencia de la canción, con canciones individualizadas de alta familiaridad y una condición sin música.
- Medir **por separado** (i) proporción de pistas que evocan recuerdo (modelo mixto binomial) y (ii) intensidad/valencia de los evocados; condicionar solo a «recuerdo evocado» introduce sesgo de selección: modelar ambas partes conjuntamente (modelo en dos partes).
- Inducir el ánimo con un método distinto de la música y esperar a que se disipe la emoción aguda; comprobar la manipulación con una medida posterior.
- Controlar agrado, familiaridad y activación; igualar la tarea de recuperación (recuerdo libre frente a con pista).

Protocolo de la señal sonora: [[MET-MEAM-003 Registro de la señal sonora]].
