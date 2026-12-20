# Evaluación y optimización de modelos de clasificación

Tarea U2_S9 de Aprendizaje Automático (Universidad de Guayaquil). Regresión Logística sobre el dataset `breast_cancer` de scikit-learn para clasificar tumores como benignos o malignos.

**Estudiante:** Saul Humberto Zambrano Cedeño

## Contenido

- [`U2_S9_Evaluacion_Modelos_Clasificacion.ipynb`](U2_S9_Evaluacion_Modelos_Clasificacion.ipynb): notebook ejecutado, con código comentado, gráficas e interpretación.

Incluye matriz de confusión, Precisión, Recall, F1-Score, AUC-ROC, validación cruzada (k = 5 y k = 10), GridSearchCV, RandomizedSearchCV y ajuste del umbral de decisión.

## Resultados en el conjunto de prueba

La clase positiva es **maligno**.

| Modelo | Precisión | Recall | F1-Score | AUC-ROC |
|---|---|---|---|---|
| Base (umbral 0.5) | 0.975 | 0.929 | 0.951 | 0.996 |
| Optimizado (umbral 0.5) | 0.976 | 0.952 | 0.964 | 0.996 |
| Optimizado (umbral 0.216) | 0.932 | 0.976 | 0.953 | 0.996 |

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook U2_S9_Evaluacion_Modelos_Clasificacion.ipynb
```

El dataset viene incluido en scikit-learn, no hace falta descargar nada. Es un ejercicio académico, no una herramienta de diagnóstico.
