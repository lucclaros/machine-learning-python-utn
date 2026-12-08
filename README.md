# Data Science & Machine Learning | Portafolio académico

Repositorio de proyectos académicos desarrollados en **Python** durante cursos de Data Science y Machine Learning de UTN.

**Autor:** Lucas Claros  
**Áreas:** Data Science · Machine Learning · Análisis de datos · Python

## Proyectos

| Trabajo | Problema | Técnicas | Resultados destacados |
|---|---|---|---|
| [01 · Trabajo Práctico Intermedio](./01_Trabajo_Intermedio/) | Predicción de ventas y clasificación de vinos | Regresión lineal múltiple, Regresión Logística, KNN, SVM, escalado y métricas de evaluación | R² de **0,9116** en regresión; hasta **100 %** de accuracy en clasificación de vinos con datos estandarizados |
| [02 · Trabajo Práctico Final](./02_Trabajo_Final/) | Agrupamiento de vinos y clasificación de imágenes de rostros | PCA, K-Means, Affinity Propagation, ARI, Logistic Regression, KNN, SVM y GridSearchCV | ARI **0,9265** para Affinity Propagation; **83,85 %** de accuracy en clasificación de rostros con Regresión Logística |
| [03 · Trabajo Integrador Data Science](./03_Data_Science_Credit_Default/) | Predicción de incumplimiento crediticio | EDA, IQR, correlaciones, StandardScaler, Regresión Logística, matriz de confusión y ROC-AUC | **95,5 %** accuracy, **80,7 %** recall y **0,987** ROC-AUC |

## Estructura

```text
01_Trabajo_Intermedio/
├── README.md
├── TPI_Claros_Ejer1.ipynb
├── TPI_Claros_Ejer2.ipynb
└── data/advertising.csv

02_Trabajo_Final/
├── README.md
├── TPF_Claros_Ejer1.ipynb
└── TPF_Claros_Ejer2.ipynb

03_Data_Science_Credit_Default/
├── README.md
├── Trabajo_Integrador_Credit_Default.ipynb
└── Credit Default.csv
```

## Tecnologías

**Python · Jupyter Notebook / Google Colab · Pandas · NumPy · Matplotlib · Scikit-learn**

Entre los temas trabajados se incluyen **regresión**, **clasificación**, **PCA**, **clustering**, **KNN**, **SVM**, **Regresión Logística**, **validación de modelos**, **análisis exploratorio**, **tratamiento de outliers** y **métricas de evaluación**.

## Cómo explorar los proyectos

Entrá a cada carpeta para ver su README y abrir los notebooks directamente desde GitHub. Los notebooks conservan código, explicaciones, gráficos y resultados de las ejecuciones académicas.

Para ejecutarlos localmente o en Google Colab, instalá las dependencias indicadas en `requirements.txt` y asegurate de tener disponibles los datasets incluidos en cada proyecto.

## Nota

Estos trabajos fueron realizados con fines educativos. Las métricas reflejan configuraciones y particiones concretas de los datasets y no deben interpretarse como resultados de producción.
