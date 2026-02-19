# 📊 Proyecto Machine Learning - Rendimiento Académico

## 🎯 Objetivo

Realizar un análisis exploratorio, preprocesamiento y entrenamiento de modelos de regresión y clasificación sobre un dataset de estudiantes para predecir el rendimiento académico.

---

## 📁 Dataset

El dataset contiene 1000 registros de estudiantes con variables relacionadas con hábitos de estudio, características personales y rendimiento académico.
El conjunto de datos incluye variables numéricas y categóricas relacionadas con hábitos de estudio y características académicas.


Variables objetivo:
- nota_final (regresión)
- aprobado (clasificación)

---

## 🔎 Análisis Exploratorio

Se realizó:
- Análisis descriptivo
- Detección de valores nulos
- Visualización de distribuciones
- Matriz de correlación

Se detectó desbalance en la variable aprobado.
La mayoría de los estudiantes se encuentran en la categoría de aprobados, lo que genera un desbalance de clases relevante para el modelo de clasificación.


---

## 🧹 Preprocesamiento

Se utilizó:
- Imputación de valores nulos
- OneHotEncoding
- StandardScaler
- Train/Test split (80/20)
- Pipeline con ColumnTransformer

---

## 📈 Modelo de Regresión

Modelo: LinearRegression  
R² ≈ 0.36  
RMSE ≈ 7.23  

---

## 🔐 Modelo de Clasificación

Modelo: LogisticRegression  

Sin balanceo:
- Accuracy: 0.93
- Bajo recall en suspensos

Con class_weight="balanced":
- Accuracy: 0.73
- Recall suspensos: 0.67

---

## 🏁 Conclusión

El modelo balanceado mejora la detección de estudiantes en riesgo, demostrando el impacto del desbalance de clases en problemas de clasificación.
