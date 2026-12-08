# Trabajo Integrador de Data Science — Credit Default

Proyecto académico de **Data Science** orientado a analizar y predecir el incumplimiento de pago de créditos a partir de características financieras y personales de clientes.

## Objetivo

Construir un modelo de clasificación binaria que estime la variable `Default`:

- `0`: cliente sin incumplimiento.
- `1`: cliente con incumplimiento.

## Dataset

El archivo `Credit Default.csv` contiene **2.000 registros** y las variables:

- `Income`
- `Age`
- `Loan`
- `Loan to Income`
- `Default`

## Flujo de trabajo

1. Exploración y diccionario de variables.
2. Revisión de datos faltantes y duplicados.
3. Detección y análisis de outliers mediante IQR y boxplots.
4. Análisis estadístico y correlaciones.
5. Selección de características.
6. División estratificada en entrenamiento y prueba.
7. Estandarización con `StandardScaler`.
8. Entrenamiento de **Regresión Logística**.
9. Evaluación con Accuracy, Precision, Recall, F1-score, ROC-AUC y matriz de confusión.
10. Interpretación de resultados y propuesta de aplicación en riesgo crediticio.

## Resultados

| Métrica | Resultado |
|---|---:|
| Accuracy | **95,5 %** |
| Precision | **86,8 %** |
| Recall | **80,7 %** |
| F1-score | **83,6 %** |
| ROC-AUC | **0,987** |

La matriz de confusión del conjunto de prueba registró **336 verdaderos negativos**, **46 verdaderos positivos**, **7 falsos positivos** y **11 falsos negativos**.

## Archivos

- `Trabajo_Integrador_Credit_Default.ipynb`: notebook completo con análisis, gráficos, entrenamiento y evaluación.
- `Credit Default.csv`: dataset utilizado por el notebook.

## Tecnologías

**Python · Pandas · NumPy · Matplotlib · Scikit-learn · Google Colab**

> Proyecto académico. El modelo se presenta como herramienta de apoyo para análisis de riesgo y no como criterio único para decisiones crediticias.
