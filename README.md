# Actividad 5 — Preprocesamiento de datos

**Curso:** TC5053 — Ciencia y analítica de datos
**Programa:** Maestría en Inteligencia Artificial Aplicada (MNA), Tecnológico de Monterrey
**Profesora:** Grettel Barceló Alonso
**Autor:** Jorge Hernández Montero (A01733616)

## Descripción

Preprocesamiento integral de un dataset clínico (`heart_disease.csv`, 918 pacientes × 16 variables) cuya variable de salida es `num`, que codifica la presencia y severidad de enfermedad cardíaca (0 = sano, 1–4 = grados crecientes). El trabajo recorre las tres etapas clásicas del *data cleaning*: **caracterización** (tipos, cardinalidades, conversión de variables numéricas codificadas como categóricas, estadística descriptiva con asimetría y curtosis), **tratamiento de valores faltantes** (cuantificación por columna, descarte de las columnas con > 30 % de faltantes, análisis del mecanismo de ausencia MCAR vs MAR mediante pruebas de hipótesis paramétricas y χ², imputación segmentada por grupos clínicamente relacionados e imputación global con `SimpleImputer`) y **detección y depuración de valores atípicos** (boxplots con `fliers`, método del rango intercuartílico, eliminación y boxplot final).

## Contenido del repositorio

```
Actividad5-Preprocesamiento/
├── Actividad5Preprocesamiento.ipynb   # Libreta resuelta y ejecutada
├── heart_disease.csv                  # Dataset (918 registros × 16 columnas)
├── requirements.txt                   # Dependencias mínimas
├── .gitignore
└── README.md
```

> El zip y la carpeta `Hands-On-Prep_Missing_Values/` con las funciones `Diagnose_MV_Numerical` y `Diagnose_MV_Categorical` proceden del material del curso; sus implementaciones están integradas directamente como celdas del notebook, por lo que no es necesario incluirlos en el repositorio para reproducir los resultados.

## Cómo ejecutar

1. (Opcional) Crear un entorno virtual:
   ```bash
   python -m venv .venv
   source .venv/bin/activate      # Linux / macOS
   .venv\Scripts\activate         # Windows
   ```
2. Instalar dependencias:
   ```bash
   pip install -r requirements.txt
   ```
3. Abrir la libreta:
   ```bash
   jupyter notebook Actividad5Preprocesamiento.ipynb
   ```
   Y ejecutar todas las celdas en orden (`Cell ▸ Run All`).

> La libreta carga `heart_disease.csv` con ruta relativa, por lo que el archivo debe permanecer en la misma carpeta que la libreta.

## Estructura de la resolución

| # | Etapa | Acción principal |
|---|-------|-----------------|
| 1 | Carga + inspección       | `read_csv` con `id` como índice, `info()`, conteo de valores únicos |
| 2 | Tipos lógicos            | `num` y `ca` convertidos a `Categorical` ordenado |
| 3 | Estadística descriptiva  | `describe` numéricas con `skew`/`kurt` + `describe` categóricas + tablas de frecuencia |
| 4 | Valores faltantes        | % por columna, descarte de `ca`/`thal`/`slope` (> 30 %), mapa de calor y discusión clínica |
| 5 | Mecanismo MCAR / MAR     | `Diagnose_MV_Numerical` (t-test) y `Diagnose_MV_Categorical` (χ²) sobre 4 variables |
| 6 | Imputación por grupos    | Mediana / moda condicionadas a `restecg` para `thalch`, `trestbps`, `oldpeak`, `exang` |
| 7 | Imputación global        | `SimpleImputer` (`median` para `chol`, `most_frequent` para `fbs`) con justificación |
| 8 | Outliers gráficos        | Boxplots de todas las numéricas y extracción vía `bp['fliers'][0].get_ydata()` |
| 9 | Outliers IQR (`trestbps`)| Q1/Q3, límites `Q1 − 1.5·IQR` y `Q3 + 1.5·IQR`, verificación de coincidencia con P8 |
| 10 | Eliminación              | Filtrado de los 27 registros atípicos y boxplot final depurado |

## Hallazgos destacados

| # | Hallazgo |
|---|----------|
| 1 | El dataset original incluye **8 columnas categóricas** y **7 numéricas**; sin embargo, `num` (target) y `ca` están codificadas como enteros pese a ser **ordinales** y deben tratarse como tales |
| 2 | `chol` es la variable con el **mayor sesgo positivo y curtosis** del dataset (skew ≈ 1.64, kurt ≈ 6.57), reflejo de pacientes con colesterol extremadamente alto (hasta 603 mg/dl) |
| 3 | Tres variables superan el umbral del 30 % de faltantes y se eliminan: **`ca` (66.3 %)**, **`thal` (52.7 %)** y **`slope` (33.5 %)** |
| 4 | El mapa de calor revela un patrón de **faltantes concurrentes** en `trestbps`, `thalch`, `exang` y `oldpeak`, las cuatro variables que se obtienen en la misma **prueba de esfuerzo**: si el paciente no la completó, las cuatro quedan ausentes a la vez |
| 5 | El mecanismo de ausencia de `thalch` es **MAR (Missing At Random)**: existen dependencias significativas con `age` (p ≈ 1.5 × 10⁻⁶) y `restecg` (p ≈ 1.1 × 10⁻⁹), aunque no con `chol` (p ≈ 0.72) ni `cp` (p ≈ 0.15) |
| 6 | La estrategia combinada **imputación por grupos + imputación global** permite reconstruir el dataset sin recurrir a una sola estadística global para todas las columnas, preservando mejor la estructura clínica de los datos |
| 7 | El método del **IQR sobre `trestbps`** coincide exactamente con los outliers detectados gráficamente vía `fliers`, lo que confirma que ambos enfoques aplican el mismo criterio (Tukey, `1.5 × IQR`) |
| 8 | La depuración final elimina **27 registros** (≈ 3 % del total tras la imputación), dejando un dataset de 891 pacientes listo para las siguientes etapas de ingeniería de características y modelado |

## Reflexión

El ejercicio confirma que el preprocesamiento es la fase más **cualitativa y crítica** del flujo de ciencia de datos: las decisiones que se toman aquí (qué columnas descartar, qué mecanismo de ausencia asumir, qué estadística usar para imputar, qué criterio aplicar a los outliers) condicionan la validez de cualquier modelo posterior. En particular, el análisis del mecanismo de ausencia (MCAR vs MAR) ilustra por qué es peligroso aplicar una imputación global "ciega": en este dataset, hacerlo habría diluido la relación clínica entre la prueba de esfuerzo y el resto de los indicadores. La imputación segmentada por una variable observable (`restecg`) preserva la heterogeneidad del fenómeno y reduce el sesgo introducido por el rellenado. De manera análoga, el método del IQR ofrece una manera reproducible y conservadora de delimitar el rango "normal" de una variable, evitando dejar valores extremos sin examinar.

## Fuente de los datos

Subconjunto del dataset **Heart Disease** publicado en Kaggle ([redwankarimsony/heart-disease-data](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data)), que recopila información demográfica, clínica y de pruebas diagnósticas de pacientes con sospecha de enfermedad cardiovascular.

## Material de referencia

- Jafari, R. (2022). *Hands-On Data Preprocessing in Python*. Packt Publishing. Capítulo 11 — *Data Cleaning Level III* (secciones *Missing values* y *Outliers*). Las funciones `Diagnose_MV_Numerical` y `Diagnose_MV_Categorical` empleadas en la pregunta 5 provienen del material complementario del libro.
- McKinney, W. (2022). *Python for Data Analysis* (3rd ed.). O'Reilly Media. Sección 7.1 — *Handling Missing Data*.

## Declaración de uso de IA

Anthropic. (2026). *Claude Opus 4.7 1M* [Modelo de lenguaje grande], utilizado para clarificación de dudas puntuales del tema y codificación. https://claude.ai/
