# Machine Learning con Python | Portafolio académico

Proyecto de portafolio que reúne **dos trabajos prácticos de Machine Learning con Python**, desarrollados en Google Colab con **Pandas, NumPy, Matplotlib y Scikit-learn**.

**Autor:** Lucas Claros  
**Áreas:** Data Science · Machine Learning · Análisis de datos · Python

## Proyectos

| Trabajo | Problema | Técnicas | Resultados destacados |
|---|---|---|---|
| [01 · Trabajo Práctico Intermedio](./01_Trabajo_Intermedio/) | Predicción de ventas y clasificación de vinos | Regresión lineal múltiple, Regresión Logística, KNN, SVM, escalado y métricas de evaluación | R² de **0,9116** en regresión original; hasta **100 %** de accuracy en clasificación de vinos con Regresión Logística y datos estandarizados |
| [02 · Trabajo Práctico Final](./02_Trabajo_Final/) | Agrupamiento de vinos y clasificación de imágenes de rostros | PCA, K-Means, Affinity Propagation, Silhouette Score, ARI, Logistic Regression, KNN, SVM y GridSearchCV | ARI **0,9265** para Affinity Propagation; **83,85 %** de accuracy en clasificación de rostros con Regresión Logística |

## Contenido del repositorio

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
README.md
requirements.txt
.gitignore
```

## Cómo explorar los proyectos

1. Entrar a la carpeta del trabajo que interesa y leer su `README.md`.
2. Abrir los archivos `.ipynb` directamente desde GitHub para ver explicaciones, código, visualizaciones y las salidas que quedaron guardadas.
3. Para ejecutarlos, abrir el notebook en **Google Colab** (Archivo → Subir notebook) y ejecutar las celdas en orden.
4. En **TPI Ejercicio 1**, subir `data/advertising.csv` cuando Colab lo solicite. En **TPF Ejercicio 2**, la función `fetch_lfw_people` descargará el dataset público LFW, por lo que requiere conexión a Internet.

## Tecnologías

**Python** · **Jupyter Notebook / Google Colab** · **Pandas** · **NumPy** · **Matplotlib** · **Scikit-learn** · **PCA** · **Clustering** · **Modelos supervisados** · **Validación cruzada**

## Notas metodológicas

Los resultados provienen de ejercicios académicos, con conjuntos de prueba y configuraciones concretas. En algunos experimentos se compararon distintas alternativas sobre la misma partición de prueba, por lo que no deben considerarse estimaciones independientes de generalización.

En el Trabajo Práctico Final se aplicó PCA antes de la división de entrenamiento y prueba, siguiendo el flujo utilizado en el ejercicio. Esto **puede introducir fuga de información** y producir estimaciones optimistas. Una futura mejora sería utilizar un `Pipeline` que ajuste PCA únicamente en los datos de entrenamiento y dentro de cada partición de validación cruzada.

El notebook de rostros incluye la búsqueda de hiperparámetros para reproducir los resultados finales. **Algunas salidas de la búsqueda ampliada no estaban guardadas en la copia disponible**: para visualizar todas las métricas y matrices finales en GitHub, conviene ejecutar el notebook completo en Colab y guardar nuevamente el `.ipynb`.
