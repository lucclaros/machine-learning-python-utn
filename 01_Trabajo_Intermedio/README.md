# Trabajo Práctico Intermedio — Machine Learning con Python

Aplicación de técnicas de **aprendizaje supervisado** para problemas de regresión y clasificación.

## Ejercicio 1 · Predicción de ventas publicitarias

**Notebook:** [`TPI_Claros_Ejer1.ipynb`](./TPI_Claros_Ejer1.ipynb)  
**Datos:** [`advertising.csv`](./data/advertising.csv)

Se analiza un dataset de 200 observaciones con inversión publicitaria en **TV, Radio y Newspaper**, utilizando **Sales** como variable objetivo.

**Procedimiento:** análisis exploratorio, división entrenamiento/prueba (75/25), regresión lineal múltiple, evaluación mediante MAE, MSE, R² y gráficos de errores, y exploración adicional de la variable `TV_cuadrado`.

| Modelo | R² (prueba) | MAE (prueba) | MSE (prueba) |
|---|---:|---:|---:|
| Tres variables originales | 0,9116 | 1,1200 | 2,4041 |
| Exploración con `TV_cuadrado` | 0,9314 | 1,0717 | 1,8641 |

La segunda alternativa es **exploratoria**. Como se compararon modelos con la misma partición de prueba, la mejora medida no es una evaluación independiente de un modelo seleccionado con antelación.

> Para ejecutarlo en Google Colab, cargar `data/advertising.csv` cuando aparezca el selector de archivos.

## Ejercicio 2 · Clasificación de vinos

**Notebook:** [`TPI_Claros_Ejer2.ipynb`](./TPI_Claros_Ejer2.ipynb)  
**Datos:** `load_wine()` de Scikit-learn (178 observaciones; 13 características; tres clases).

Se entrenan y comparan **Regresión Logística, KNN y SVM**, con datos originales y estandarizados. Se utiliza división estratificada (75/25), `StandardScaler` sobre entrenamiento y métricas de clasificación con matrices de confusión.

| Modelo con datos estandarizados | Accuracy (prueba) |
|---|---:|
| Regresión Logística | **100,00 %** |
| KNN | **97,78 %** |
| SVM | **95,56 %** |

Los resultados pertenecen al conjunto de prueba empleado en el ejercicio y no equivalen a una garantía de rendimiento general.

## Tecnologías utilizadas

Python, Pandas, NumPy, Matplotlib, Scikit-learn, LinearRegression, LogisticRegression, KNeighborsClassifier, SVC, StandardScaler y métricas de evaluación.
