# 🌿 Control de Calidad en un Vivero — Análisis Exploratorio de Datos (EDA)

Proyecto de análisis descriptivo aplicado al control de calidad morfológica en un vivero botánico utilizando el conjunto de datos **Iris** (`150` especímenes repartidos en `3` especies: *setosa*, *versicolor* y *virginica*).

---

## 📋 Objetivo del proyecto

Evaluar el comportamiento dimensional de cuatro medidas botánicas (`Sepal.Length`, `Sepal.Width`, `Petal.Length` y `Petal.Width`, expresadas en centímetros) tanto a nivel global como segmentado por especie (`Species`), con el fin de documentar rangos habituales, dispersión, posibles valores singulares y recomendaciones descriptivas para el seguimiento de calidad en el vivero.

---

## 🗂️ Estructura del conjunto de datos y clasificación NOIR

El dataset consta de **150 registros** completos (50 observaciones por especie) y **5 variables**:

| Variable | Tipo de dato | Escala NOIR | Unidad / Dominio | Operaciones válidas aplicadas |
| :--- | :--- | :--- | :--- | :--- |
| `Sepal.Length` | Numérica continua | **Razón (R)** | Centímetros (`cm`) | Media, mediana, moda, cuartiles (`Q1`, `Q3`), `IQR`, desviación estándar (`std`), mínimo y máximo |
| `Sepal.Width` | Numérica continua | **Razón (R)** | Centímetros (`cm`) | Media, mediana, moda, cuartiles (`Q1`, `Q3`), `IQR`, desviación estándar (`std`), mínimo y máximo |
| `Petal.Length` | Numérica continua | **Razón (R)** | Centímetros (`cm`) | Media, mediana, moda, cuartiles (`Q1`, `Q3`), `IQR`, desviación estándar (`std`), mínimo y máximo |
| `Petal.Width` | Numérica continua | **Razón (R)** | Centímetros (`cm`) | Media, mediana, moda, cuartiles (`Q1`, `Q3`), `IQR`, desviación estándar (`std`), mínimo y máximo |
| `Species` | Categórica | **Nominal (N)** | `setosa`, `versicolor`, `virginica` | Conteo de frecuencias (`.value_counts()`), moda y agrupación (`.groupby()`) |

---

## 🧭 Etapas del análisis (EDA)

1. **Inspección inicial y calidad del registro:** Verificación de dimensiones (`150 filas × 5 columnas`), tipos de datos, ausencia de valores nulos y equilibrio de muestra por especie (`50` registros por categoría).
2. **Clasificación NOIR de variables:** Definición del nivel de medición de cada columna para evitar operaciones estadísticas inválidas sobre variables nominales.
3. **Tendencia central (global y por especie):** Cálculo de media, mediana y moda principal (`mode`) para contrastar el comportamiento general del vivero frente al perfil específico de cada variedad.
4. **Dispersión y valores singulares:** Evaluación de amplitud (`min`–`max`), desviación típica (`std`), percentiles (`Q1` = P25, `Q3` = P75) y rango intercuartílico (`IQR = Q3 - Q1`), identificando casos extremos candidatos a revisión mediante la regla orientativa `Q1 - 1.5·IQR` y `Q3 + 1.5·IQR`.
5. **Visualización univariante:** Construcción de tres gráficos univariantes con títulos, etiquetas de ejes y unidades (`cm` y frecuencia de especímenes):
   * Gráfico de barras de distribución de especímenes / tramos de longitud.
   * Gráfico de distribución / recorrido ordenado de medidas morfológicas.
   * Diagrama de caja y bigotes (*boxplot*) para observar dispersión central (`IQR`), mediana y posibles valores singulares.
6. **Conclusión de negocio para el vivero:** Síntesis de hallazgos descriptivos, alcance/limitaciones del estudio y propuesta de control operativo.

---

## 📊 Resumen estadístico por especie (en `cm`)

| Especie | Medida | Mín | Q1 (P25) | Máx | Q3 (P75) | Desv. Est. (`std`) | `IQR` | Moda |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **setosa** | `Sepal.Length` | 4.3 | 4.80 | 5.8 | 5.20 | 0.35 | 0.40 | 5.0 |
| **setosa** | `Sepal.Width` | 2.3 | 3.20 | 4.4 | 3.68 | 0.38 | 0.48 | 3.4 |
| **setosa** | `Petal.Length` | 1.0 | 1.40 | 1.9 | 1.58 | 0.17 | 0.18 | 1.4 |
| **setosa** | `Petal.Width` | 0.1 | 0.20 | 0.6 | 0.30 | 0.11 | 0.10 | 0.2 |
| **versicolor** | `Sepal.Length` | 4.9 | 5.60 | 7.0 | 6.30 | 0.52 | 0.70 | 5.5 |
| **versicolor** | `Sepal.Width` | 2.0 | 2.52 | 3.4 | 3.00 | 0.31 | 0.48 | 3.0 |
| **versicolor** | `Petal.Length` | 3.0 | 4.00 | 5.1 | 4.60 | 0.47 | 0.60 | 4.5 |
| **versicolor** | `Petal.Width` | 1.0 | 1.20 | 1.8 | 1.50 | 0.20 | 0.30 | 1.3 |
| **virginica** | `Sepal.Length` | 4.9 | 6.22 | 7.9 | 6.90 | 0.64 | 0.68 | 6.3 |
| **virginica** | `Sepal.Width` | 2.2 | 2.80 | 3.8 | 3.18 | 0.32 | 0.38 | 3.0 |
| **virginica** | `Petal.Length` | 4.5 | 5.10 | 6.9 | 5.88 | 0.55 | 0.78 | 5.1 |
| **virginica** | `Petal.Width` | 1.4 | 1.80 | 2.5 | 2.30 | 0.27 | 0.50 | 1.8 |

---

## 💡 Conclusiones de negocio

- **Hallazgos**: Diferencias de magnitudes entre especies: Las variables dimensionales(Sepal.Length, Sepal.Width, Petal.Length, Petal.Width) son representadas en (cm). Al desglosarlas según su especie (Species) presentan diferencias notorias, por lo que resumir todo el vivero con un único promedio global oculta el comportamiento de cada especie.

- Variabilidad y valores extremos/singulares: Al comparar dispersión (std e IQR) y rangos (min - max) junto con los gráficos univariantes, se identifican valores que se alejan del núcleo central (incluido tramos con IQR bajo o nulo donde Q1 y Q3 estan muy próximoa).

- **Limitación**: Revision necesaria ante valores singulares: Un valor extremo o alejado en el gráfico o en los percentiles no prueba por si solo un error de medición ni un fallo biológico; requiere constraste adicionales antes de clasificarse como anómalo.

- **Acción descriptiva**: Lista de inspección manual de casos extremos: Marcar y revisar los ejemplares cuyos valores caigan en los extremos observados en los gráficos o tablas para verificar su registro y medida en planta. 

---

## 🛠️ Tecnologías utilizadas

* **Python 3**
* **Pandas** — Manipulación, agrupación (`.groupby()`), frecuencias (`.value_counts()`) y tablas resumen (`.agg()`).
* **NumPy** — Cálculo de percentiles (`np.percentile`) y gestión de valores ausentes (`np.nan`).
* **Matplotlib (`matplotlib.pyplot`)** — Visualización univariante (gráficos de barras, líneas y diagramas de caja).
* **Jupyter Notebook** — Documentación reproducible combinando código y narrativa en Markdown.

---

## ▶️ Cómo ejecutar el proyecto

1. Clona este repositorio o descarga el cuaderno `.ipynb`.
2. Asegúrate de tener instaladas las dependencias principales:
   ```bash
   pip install pandas numpy matplotlib jupyter
   ```
3. Abre el cuaderno en JupyterLab, VS Code o Google Colab y ejecuta todas las celdas secuencialmente (**Restart Kernel and Run All Cells**).
