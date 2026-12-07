# Trabajo Práctico Final — Machine Learning con Python

Aplicación de **reducción de dimensionalidad**, **aprendizaje no supervisado** y **clasificación supervisada**.

## Ejercicio 1 · Clustering del dataset Wine

**Notebook:** [`TPF_Claros_Ejer1.ipynb`](./TPF_Claros_Ejer1.ipynb)

Se trabaja con los 178 registros del dataset Wine Recognition de Scikit-learn. Se estandarizan sus 13 variables químicas y se utiliza **PCA** para representarlos en **dos componentes**, que explican aproximadamente el **55,41 %** de la varianza. Se visualizan las tres clases en un gráfico de dispersión.

Se comparan dos métodos no supervisados:

| Algoritmo | Configuración | Adjusted Rand Score (prueba) |
|---|---|---:|
| K-Means | K = 3 (mejor entre 2, 3, 4 y 5) | **0,8575** |
| Affinity Propagation | `preference = -70`, elegido por Silhouette Score en entrenamiento | **0,9265** |

Las etiquetas reales se reservan para calcular ARI, no para entrenar los algoritmos de clustering.

## Ejercicio 2 · Clasificación de imágenes de rostros (LFW)

**Notebook:** [`TPF_Claros_Ejer2.ipynb`](./TPF_Claros_Ejer2.ipynb)

Se utiliza **Labeled Faces in the Wild (LFW)**, con 1.288 imágenes de 7 personas (125 × 94 píxeles). Las imágenes se transforman a vectores de 11.750 valores y **PCA** permite conservar inicialmente **41 componentes** con **80,08 %** de la varianza.

Luego se comparan **Regresión Logística, KNN y SVM**. Para mejorar el desempeño se evalúan alternativas mediante `GridSearchCV` y validación cruzada, incluyendo diferentes números de componentes.

| Modelo | Accuracy en prueba | Aciertos sobre 322 |
|---|---:|---:|
| Regresión Logística (búsqueda ampliada) | **83,85 %** | 270 |
| SVM | **82,92 %** | 267 |
| KNN (búsqueda ampliada) | **70,81 %** | 228 |

Dos de los tres modelos superaron el umbral del **80 % de accuracy** en la ejecución realizada en Google Colab.

> Para reproducirlo, es necesaria conexión a Internet porque `fetch_lfw_people` descarga el dataset LFW. Los resultados anteriores fueron observados en Colab; algunas salidas de la búsqueda ampliada no están guardadas dentro de la copia del notebook incluida aquí. Se recomienda ejecutar todo y guardar las salidas antes de publicar la versión definitiva.

## Consideraciones metodológicas

PCA fue ajustado **antes de separar los datos**, lo que permite seguir el flujo utilizado en el trabajo práctico, pero conlleva el riesgo de **fuga de información (data leakage)**. Para un benchmark más estricto, correspondería ajustar PCA dentro de un pipeline durante entrenamiento y validación cruzada. Por ello, los resultados aquí reportados deben entenderse como **resultados académicos del ejercicio**, no como una medida definitiva de capacidad de generalización.

## Tecnologías utilizadas

Python, Google Colab, NumPy, Pandas, Matplotlib, Scikit-learn, PCA, StandardScaler, KMeans, AffinityPropagation, Silhouette Score, Adjusted Rand Score, LogisticRegression, KNeighborsClassifier, SVC, GridSearchCV.
