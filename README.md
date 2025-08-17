# 📊 Análisis de Cancelación de Clientes (Churn Prediction)

Este proyecto tiene como objetivo **predecir la cancelación de clientes (churn)** en el sector de telecomunicaciones mediante el uso de diferentes modelos de Machine Learning.  

El análisis busca identificar **factores clave que influyen en la evasión de clientes** y proponer **estrategias de retención** basadas en los hallazgos obtenidos.

---

## 📂 Contenido del Proyecto

- **Exploración de Datos (EDA):** Limpieza, transformación y análisis inicial de las variables.  
- **Análisis de Correlación:** Identificación de relaciones entre variables y la variable objetivo (*Churn*).  
- **Modelos Implementados:**
  - Regresión Logística
  - Random Forest
  - K-Nearest Neighbors (KNN)
  - Variantes con técnica **SMOTE** para balancear la clase minoritaria
- **Evaluación de Modelos:**  
  Métricas utilizadas: *Accuracy, Precision, Recall, F1-score, Matriz de Confusión*.  
- **Visualizaciones:** Mapas de calor, gráficos comparativos de modelos, distribución de variables relevantes.  

---

## 🔍 Comparación y Conclusiones

Tras comparar los diferentes modelos:  

- **Random Forest** mostró un desempeño superior, destacando en precisión y estabilidad.  
- **SMOTE** mejoró el balance en la predicción de la clase minoritaria (*clientes que cancelan*).  
- Variables como **Contract, Tenure, MonthlyCharges y TotalCharges** resultaron ser altamente relevantes.  

---

## 🎯 Factores Clave Identificados

1. Contratos mensuales presentan mayor tasa de cancelación.  
2. Clientes con menor tiempo de permanencia (tenure bajo) son más propensos a cancelar.  
3. Cargos mensuales elevados aumentan la probabilidad de churn.  
4. La falta de servicios adicionales reduce la fidelización.  

---

## 💡 Estrategias de Retención Propuestas

- Incentivar contratos de largo plazo mediante beneficios y descuentos.  
- Fortalecer el acompañamiento en los primeros meses del cliente.  
- Ofrecer planes flexibles y escalonados de acuerdo con el gasto.  
- Potenciar servicios adicionales para aumentar el valor percibido.  

---

## 🛠️ Tecnologías Utilizadas

- **Python 3**
- **Pandas, NumPy** → Procesamiento y análisis de datos  
- **Matplotlib, Seaborn** → Visualizaciones  
- **Scikit-learn** → Modelado y evaluación de Machine Learning  

---

📌 Conclusión Final

Este análisis demuestra que la predicción de churn es una herramienta clave para el sector de telecomunicaciones, ya que permite anticiparse a la evasión y diseñar estrategias proactivas de retención.
La correcta aplicación de modelos de Machine Learning, junto con la interpretación de factores de riesgo, contribuye a una gestión más eficiente de clientes y reducción de cancelaciones.

✍️ Autor: Maikelis Salazar
📅 Fecha: 2025
