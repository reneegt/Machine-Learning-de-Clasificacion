# Predicción de Fuga de Clientes (Churn) - Beta Bank 🏦📉

Este proyecto implementa una solución de **Machine Learning de Clasificación** para identificar proactivamente a los clientes con alta probabilidad de abandonar Beta Bank. El objetivo principal es reducir la tasa de deserción (churn) optimizando la retención de clientes mediante un modelo con alto poder predictivo.

---

## 🎯 Desafío del Proyecto
Predecir la terminación de contratos basándose en el comportamiento histórico de los clientes. El reto técnico principal es el **marcado desequilibrio de clases** en el dataset, lo que requiere técnicas avanzadas de remuestreo y ajuste de hiperparámetros para maximizar la métrica **F1-score** y el **AUC-ROC**.

---

## 🚀 Tecnologías y Habilidades Aplicadas
* **Lenguaje:** Python
* **Bibliotecas:** `pandas`, `scikit-learn`, `matplotlib`, `seaborn`
* **Algoritmos Evaluados:** Random Forest, Decision Tree, Logistic Regression.
* **Técnicas de Ingeniería de Datos:** One-Hot Encoding (OHE), Escalado de características (StandardScaler), imputación de valores ausentes.
* **Manejo de Desequilibrio de Clases:** Class Weighting, Upsampling y Downsampling.
* **Evaluación de Modelos:** F1-Score, AUC-ROC Curve, Matriz de Confusión.

---

## 📈 Metodología de Ciencia de Datos

### 1. Preprocesamiento e Ingeniería de Características
* **Limpieza:** Tratamiento de valores ausentes en la columna `Tenure` y eliminación de variables irrelevantes para el modelado (`RowNumber`, `CustomerId`, `Surname`).
* **Codificación:** Aplicación de One-Hot Encoding para variables categóricas (`Geography`, `Gender`) evitando la trampa de la variable ficticia.
* **Escalado:** Estandarización de variables numéricas para asegurar que todas las características contribuyan equitativamente al modelo.

### 2. Gestión del Desequilibrio de Clases (Class Imbalance)
Se identificó un desequilibrio de 4:1 a favor de los clientes que permanecen. Se implementaron y compararon tres estrategias:
* **Ajuste de Peso de Clase:** Modificación del peso del error en el algoritmo de entrenamiento.
* **Sobremuestreo (Upsampling):** Incremento de la clase minoritaria mediante replicación aleatoria.
* **Submuestreo (Downsampling):** Reducción de la clase mayoritaria para equilibrar la proporción.

### 3. Iteración y Optimización de Modelos
* Entrenamiento y validación cruzada para encontrar los mejores hiperparámetros (profundidad del árbol, número de estimadores).
* Análisis comparativo entre el modelo base (sin tratar el desequilibrio) y el modelo optimizado.

---

## 📊 Resultados y Evaluación Final
* **Métrica Objetivo:** Se alcanzó un **F1-score > 0.59** en el conjunto de prueba, cumpliendo con los requisitos de negocio.
* **AUC-ROC:** Se calculó el área bajo la curva ROC para validar la capacidad de discriminación del modelo, superando consistentemente al modelo aleatorio.

---

## 📂 Estructura del Proyecto
* `churn_prediction_analysis.ipynb` - Notebook principal con el flujo completo desde EDA hasta evaluación final.
* `datasets/` - Carpeta contenedora del archivo `Churn.csv`.
* `src/` - Scripts auxiliares para el procesamiento de datos y funciones de remuestreo.

---

## 🏆 Conclusiones
El modelo final permite al banco identificar segmentos de clientes en riesgo, facilitando el diseño de campañas de marketing dirigidas y estrategias de fidelización que resultan económicamente más eficientes que la adquisición de nuevos clientes.

---

## 👥 Contacto
* **Nombre:** Susan Renee Girón Tena
* **Rol:** Ingeniera Industrial / Científica de Datos en Formación
* **LinkedIn:** www.linkedin.com/in/susan-giron-tena-7b03a1149

