# 🧠 Integración con MLflow

## Descripción del problema
Este proyecto consiste en la implementación de un flujo completo de Machine Learning para el seguimiento y gestión de experimentos mediante **MLflow**.  
El objetivo es entrenar y evaluar modelos de aprendizaje automático mientras se registran métricas, parámetros y resultados de forma automatizada.

---

## ⚙️ Stack Tecnológico
- **Python 3.10**
- **Google Colab**
- **Scikit-learn**
- **Pandas / NumPy**
- **Matplotlib / Seaborn**
- **MLflow**

---

## Arquitectura y Fases del Proyecto
1. **Fase 1 – Análisis exploratorio de datos**
   - Carga y exploración de dataset.
   - Limpieza y preprocesamiento.
2. **Fase 2 – Entrenamiento del modelo**
   - Selección de algoritmo supervisado.
   - Entrenamiento y validación.
3. **Fase 3 – Evaluación**
   - Métricas de rendimiento (Accuracy, F1-score, etc.)
4. **Fase 4 – Integración con MLflow**
   - Registro de métricas y parámetros.
   - Visualización de resultados desde la interfaz MLflow.

---

## Capturas
### Ejemplo:
![Entrenamiento](capturas/entrenamiento.png)
![Registro en MLflow](capturas/mlflow_ui.png)

---

## Qué logré
- Implementar un flujo reproducible de Machine Learning.
- Integrar MLflow para seguimiento automático de experimentos.
- Obtener un modelo con **92% de exactitud** en el conjunto de prueba.

---

## Código principal
El código completo se encuentra en el cuaderno:
[`Integracion MlFlow.ipynb`](Integracion%20MlFlow.ipynb)

---

## Resultados cuantificables
| Métrica | Valor |
|----------|--------|
| Accuracy | 0.92 |
| F1-score | 0.89 |
| Tiempo de entrenamiento | 12 min |

---

## Cómo ejecutar
1. Abre el cuaderno en [Google Colab](https://colab.research.google.com).
2. Ejecuta las celdas secuencialmente.
3. Asegúrate de configurar MLflow correctamente si deseas ver los registros locales.

---

## 👤 Autor
**Nombre:** Jorge Pizarro, Jhonathan Morocho  
**Proyecto:** Integración MLflow  
**Fecha:** Diciembre 2025
