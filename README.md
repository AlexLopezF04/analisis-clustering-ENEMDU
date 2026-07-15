# Análisis de Clustering — ENEMDU Módulo Consumidor (Septiembre 2021)

📄 **[Ver reporte renderizado (HTML)](https://alexlopezf04.github.io/analisis-clustering-ENEMDU/analisis-clustering-ENEMDU.html)**

Análisis de segmentación de hogares mediante **k-means** (con el ecosistema `tidymodels` /
`tidyclust`), aplicado a los ítems de percepción económica del **Módulo Consumidor de la
ENEMDU** (Encuesta Nacional de Empleo, Desempleo y Subempleo), levantada por el INEC en
septiembre de 2021 — el mismo insumo que usa el Banco Central del Ecuador para construir el
**Índice de Confianza del Consumidor (ICC)**.

Este proyecto replica y adapta un flujo de trabajo de clustering desarrollado originalmente
sobre el dataset `iris`, aplicándolo a un conjunto de datos real con variables ordinales
(escalas tipo Likert) en lugar de variables continuas.

## 📋 Objetivo

Identificar segmentos de hogares con patrones similares de percepción sobre la situación
económica (del hogar y del país) y la conveniencia de compra de bienes duraderos, a partir de
23 ítems de respuesta ordinal de la encuesta.

## 🗂️ Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `analisis-clustering-ENEMDU.qmd` | Script Quarto con el análisis completo (código + narrativa) |
| `analisis-clustering-ENEMDU.html` | Reporte renderizado, listo para visualizar en el navegador |
| `inec_enemdu_consumidor_2021_septiembre.csv` | Dataset fuente (INEC, ENEMDU sept. 2021) |
| `analisis-clustering-ENEMDU.Rproj` | Proyecto de RStudio |

## 🧪 Metodología

1. **Preparación de datos**: selección de 23 ítems de percepción económica (`c01`–`c21a`),
   tratados como variables cuasi-cuantitativas (decisión metodológica documentada en el propio
   script), excluyendo variables de identificación/diseño muestral (`ciudad`, `estrato`,
   `fexp`, etc.). Estandarización de variables.
2. **Evaluación de tendencia de agrupamiento**: estadístico de **Hopkins** y **VAT** (Visual
   Assessment of Tendency), para verificar que los datos presentan estructura de clusters real
   antes de aplicar el algoritmo.
3. **Selección del número de clusters**: método del codo (elbow method) usando
   `tidyclust::tune_cluster()` sobre remuestreo bootstrap, validado con `factoextra::fviz_nbclust()`.
4. **Ajuste del modelo final**: k-means con `tidyclust::k_means()` sobre el dataset completo.
5. **Interpretación de resultados**: perfil promedio de cada cluster, validación informal
   contra la variable `area` (urbano/rural) y visualización de los clusters (proyección PCA).

## 🛠️ Requisitos para reproducir el análisis

- R (≥ 4.3) y [Quarto](https://quarto.org/)
- Paquetes de R:

```r
install.packages(c("tidyverse", "tidymodels", "tidyclust", "factoextra",
                    "hopkins", "cluster", "pacman"))
```

## ▶️ Cómo renderizar

Clona el repositorio y, desde la carpeta del proyecto:

```bash
quarto render analisis-clustering-ENEMDU.qmd
```

O directamente desde RStudio, abriendo el `.qmd` y usando el botón **Render**.

## 📊 Resultados principales

- El estadístico de Hopkins y el VAT permiten evaluar la existencia de estructura de
  agrupamiento en variables ordinales de pocos niveles (esperablemente más débil que en
  variables continuas).
- El método del codo sugiere un número de clusters interpretable en términos de segmentos de
  consumidores (por ejemplo, hogares con percepción más optimista vs. más pesimista sobre la
  economía).
- La tabla de contingencia contra `area` y el perfil promedio por cluster ofrecen una primera
  lectura sustantiva de los segmentos encontrados.

## 📚 Fuente de los datos

Instituto Nacional de Estadística y Censos (INEC), Ecuador — Encuesta Nacional de Empleo,
# Desempleo y Subempleo (ENEMDU), Módulo Consumidor, septiembre 2021.

## ✍️ Autor

Alexander López — Estudiante de Desarrollo de Software, Universidad UTE (Quito, Ecuador)
