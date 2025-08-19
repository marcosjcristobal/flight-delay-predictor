# ✈️ Flight Delay Predictor

Este proyecto aplica **Machine Learning** para predecir la probabilidad de retraso de un vuelo en EE.UU. usando el dataset de **[US Flight Delays (Kaggle)](https://www.kaggle.com/datasets/giovamata/airline-delay-causes)**.  
Está pensado como un proyecto demostrativo para mostrar habilidades en análisis de datos, ingeniería de características y modelos predictivos.

---

## 🚀 Objetivos

- Limpieza y exploración de datos de vuelos.
- Creación de **features derivadas**: hora del día, temporada, tipo de distancia, fin de semana.
- Comparación de varios modelos: Regresión Logística, Random Forest, XGBoost, CatBoost.
- Optimización de hiperparámetros con **Optuna**.
- Desarrollo de una función interactiva para que un usuario introduzca datos de su vuelo y obtenga la probabilidad de retraso.

---

## 📂 Estructura del proyecto

notebooks/
├── 01_exploracion.ipynb # Análisis inicial y depuración de datos
├── 02_modelado.ipynb # Entrenamiento y evaluación de modelos
└── 03_inferencia.ipynb # Función final interactiva de predicción


---

## ⚙️ Requisitos

Instalar dependencias:

```bash
pip install -r requirements.txt
```
## Cómo usarlo

- 1 Ejecuta 03_inferencia.ipynb.
- 2 Llama a la función:
        predecir_interactivo()
- 3 Introduce los datos de tu vuelo (aerolínea, origen, destino, hora, distancia…).
- 4 Obtendrás la probabilidad de retraso y una predicción simple (Retraso / No retraso).

## 📊 Resultados
 
- Modelos probados: Logistic Regression, Random Forest, XGBoost, CatBoost.

- El mejor rendimiento se alcanzó con XGBoost optimizado con Optuna, obteniendo un ROC-AUC ≈ 0.66.

- Feature engineering y balanceo de clases fueron clave para mejorar la predicción.


**Curva ROC**  
![ROC](assets/roc_final.png)

**Matriz de confusión (normalizada)**  
![Confusión](assets/confusion_final.png)

**Top 15 variables más importantes**  
![Importancias](assets/feat_importance_final.png)


## ✍️ Autor

- Proyecto desarrollado por Marcos Jiménez como práctica en Machine Learning aplicado al sector Aviación.


