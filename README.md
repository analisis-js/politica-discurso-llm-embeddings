# Medición del énfasis temático en discursos presidenciales colombianos mediante modelos de lenguaje

Repositorio reproducible para el análisis temático y longitudinal del discurso político en español mediante modelos de lenguaje, embeddings semánticos, asignación de tópicos, evaluación mediante *LLM as a Judge* y análisis temporal.

Este repositorio contiene los principales materiales metodológicos, datos procesados, *prompts*, matrices consolidadas, *notebooks* y resultados finales asociados al trabajo de investigación.

## Objetivo

El repositorio documenta el *pipeline* utilizado para:

1. preparar, normalizar y segmentar el corpus;
2. construir *codebooks* independientes mediante dos modelos de lenguaje;
3. comparar semánticamente dichos *codebooks* y consolidarlos en un *codebook* maestro y asignar tópicos mediante diferentes estrategias de representación;
4. auditar las asignaciones de un *«LLM doer»* mediante *LLM as a judge*;
5. comparar las estrategias y seleccionar la representación más adecuada;
6. refinar la valoración temática seleccionada;
7. analizar longitudinalmente la evolución de los tópicos;
8. Auditoria final de la selección ordinal con el *LLM as a judge*.

El repositorio público contiene únicamente las **versiones finales o consolidadas** de cada etapa. Las versiones históricas, archivos de seguimiento, controles parciales y resultados intermedios permanecen en el entorno privado de trabajo.

<img width="2550" height="1778" alt="pipeline_estructurado" src="https://github.com/user-attachments/assets/ea0a87ce-d638-422f-8151-8e7e4443a123" />

----

## Estructura del repositorio

<img width="2550" height="1740" alt="repo_estructura" src="https://github.com/user-attachments/assets/8e8c200f-f6a3-40e9-b6ec-e41f4bc00f93" />


### `01_corpus/`

Contiene los 48 discursos utilizados en el estudio y los productos derivados de su preparación.

Incluye:

- fuentes originales;
- textos renombrados;
- metadatos;
- matriz de segmentación;
- segmentos discursivos individualizados.

Los identificadores documentales utilizados durante el procesamiento se conservan para mantener la trazabilidad entre el corpus y las etapas posteriores del pipeline.

### `02_codebooks_taxonomia/`

Contiene las versiones finales de los *codebooks* independientes construidos mediante ChatGPT y Claude, los productos utilizados para su comparación semántica y el *codebook* maestro final.

El archivo de referencia final es:

`Master_code_v3_sintetico.xlsx`

La taxonomía temática está incorporada en el *codebook* maestro mediante la organización de los tópicos, sus macrodimensiones y sus definiciones operacionales.

### `03_prompts/`

Contiene las versiones finales de los *prompts* utilizados durante las distintas etapas experimentales:

- construcción inductiva de los *codebooks*;
- asignación temática mediante *hard prompting*;
- valoración de intensidad mediante *soft prompting*;
- *Judge* 1;
- *Judge* 2;
- *Judge* 3;
- reclasificación informada.

Los *prompts* de construcción del *codebook* siguen una secuencia metodológica que incluye trazabilidad, configuración, inventario, inducción, depuración y representación para *embeddings*.

### `04_asignacion_topicos/`

Contiene los resultados consolidados de las estrategias iniciales de representación temática.

Las principales representaciones son:

- **B — Binaria:** asignación de presencia o ausencia temática mediante *hard prompting*.
- **O — Ordinal:** valoración de intensidad temática mediante una escala ordinal.
- **E — *Embeddings*:** representación basada en similitud coseno entre *embeddings* de segmentos discursivos y *embeddings* de tópicos.

### `05_evaluacion_validacion/`

Contiene los resultados consolidados del proceso de auditoría, comparación y refinamiento metodológico.

Incluye:

- respuestas del *judge* aplicado a la representación binaria;
- respuestas del *judge* aplicado a la representación ordinal;
- respuestas del *judge* aplicado a la representación mediante *embeddings*;
- comparación entre las tres estrategias;
- reclasificación ordinal informada por las observaciones del *judge*;
- segunda auditoría de la valoración ordinal refinada.

La matriz obtenida después del proceso de refinamiento corresponde a la representación:

**O\* — Matriz ordinal revisada.**

Los archivos de seguimiento por lote y los controles intermedios no forman parte del repositorio público.

### `06_analisis_temporal/`

Contiene los productos utilizados para estudiar longitudinalmente la intensidad y evolución de los tópicos.

Incluye:

- matriz ordinal revisada;
- agregaciones por periodo;
- matrices de promedios;
- tablas de distribución temática;
- tablas de comportamiento temporal;
- figuras longitudinales.

### `07_*notebooks*/`

Contiene los *notebooks* necesarios para reproducir las principales etapas computacionales del estudio.

```text
07_notebooks/
├── 01_preparacion_corpus/
├── 02_construccion_codebooks/
├── 03_asignacion_topicos/
├── 04_evaluacion_validacion/
└── 05_analisis_temporal/
```

Los *notebooks* están organizados según el orden lógico del *pipeline* y no según su ubicación histórica dentro del entorno privado de trabajo.

### `08_material_suplementario/`

Contiene únicamente material transversal que no posee una ubicación metodológica más apropiada en las carpetas anteriores. Para mayor información en el *readme* de la carpeta aparece la descripción de cada archivo anexo.

---

## Representaciones temáticas

<img width="2600" height="1384" alt="tabla_representaciones" src="https://github.com/user-attachments/assets/75348ed5-5a7a-4daa-bab0-1c1d81783fd4" />

---

## *Embeddings*

La estrategia basada en *embeddings* utiliza representaciones semánticas tanto para los tópicos como para los segmentos discursivos.

El repositorio incluye:

- estructura integrada utilizada para representar los tópicos;
- niveles de representación utilizados para generar los *embeddings*;
- *embeddings* de segmentos;
- resultados de similitud coseno segmento–tópico;
- matrices consolidadas derivadas de dicha comparación.

---

## *LLM as a judge*

Las estrategias B, O y E fueron sometidas a procesos de auditoría mediante modelos de lenguaje utilizados como *judges*.

Las asignaciones de los *judges* corresponden a las respuestas obtenidas durante estas auditorías y constituyen los insumos utilizados para evaluar las asignaciones temáticas, identificar discrepancias, comparar las estrategias de representación, justificar la selección metodológica y orientar el proceso posterior de reclasificación.

---

## Correspondencia con los apéndices

| Apéndice | Contenido | Ubicación principal |
|---|---|---|
| **A** | Material metodológico para la construcción inductiva del codebook | `02_codebooks_taxonomia/` y `03_prompts/` |
| **B** | 48 discursos, metadatos, segmentos discursivos y Codebook Maestro | `01_corpus/` y `02_codebooks_taxonomia/` |
| **C** | Prompts de construcción, asignación, auditoría y reclasificación | `03_prompts/` y `05_evaluacion_validacion/` |
| **D** | Resultados B, O, E y O\*; estructura integrada para embeddings; embeddings de segmentos y respuestas de los judges | `04_asignacion_topicos/` y `05_evaluacion_validacion/` |
| **E** | Notebooks y registro de ejecución experimental | `07_notebooks/` y `08_material_suplementario/` |

---

## Criterios de publicación

Para favorecer la claridad, trazabilidad y reproducibilidad del repositorio se aplican los siguientes criterios:

- se publica únicamente la versión final o consolidada de cada producto;
- no se publican versiones históricas sustituidas;
- los archivos de seguimiento permanecen en el entorno privado de trabajo;
- no se duplican archivos entre carpetas;
- cada archivo posee una ubicación metodológica principal;
- se conservan los identificadores que forman parte del *pipeline*;
- los *notebooks* se concentran en `*07_notebooks*/`;
- los parámetros experimentales no verificables se identifican explícitamente como tales.

---

## Reproducibilidad

La organización del repositorio permite seguir el flujo analítico desde la preparación del corpus hasta la generación de los resultados longitudinales.

El orden general de reproducción es:

<img width="1080" height="1770" alt="flujo_repositorio" src="https://github.com/user-attachments/assets/e6f27c1b-a815-419d-994a-d4ab40938851" />


Los *notebooks* que implementan computacionalmente estas etapas se encuentran organizados en `07_notebooks/`.

---

## Citación

La información estructurada para citar este repositorio estará disponible en:

`CITATION.cff`
