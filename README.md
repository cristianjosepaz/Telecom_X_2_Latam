# 📉 Telecom X 2 Latam – Predicción de Evasion de Clientes (Churn Prediction)

Proyecto de análisis y modelado predictivo para anticipar la cancelación de clientes en una empresa de telecomunicaciones. Se aplicaron técnicas de *machine learning*, análisis exploratorio y herramientas de interpretabilidad para entender los factores que influyen en el abandono y proponer estrategias de retención efectivas.

---

## 📁 Estructura del Repositorio
```
📦 Telecom_X_2_Latam
 ├── Telecom_X_2_Latam.ipynb           # Notebook de análisis y modelado
 ├── champion_model.pkl                    # Modelo campeón entrenado
 └── README.md                             # Este archivo
```

---

## 🧠 Objetivo del Proyecto
Desarrollar un modelo capaz de predecir si un cliente cancelará su servicio, utilizando información sobre contrato, servicios contratados, historial de pagos y variables de uso.  
El propósito es que la empresa pueda implementar acciones proactivas para reducir la tasa de cancelación (*churn rate*).

---

## 🧪 Proceso de Desarrollo

### 1. Carga y limpieza de datos
- Eliminación de identificadores únicos irrelevantes  
- Codificación de variables categóricas con *OneHotEncoder*  
- Escalado de variables numéricas  
- Balanceo de clases con **SMOTE**  

### 2. Análisis Exploratorio (EDA)
- Histogramas, boxplots y gráficos de correlación  
- Identificación de variables influyentes: antigüedad, tipo de contrato, cargos totales, servicios contratados  

### 3. Selección de características
- Eliminación de variables altamente colineales  
- Conservación de variables relevantes para modelado y explicación  

### 4. Entrenamiento de modelos
- Logistic Regression  
- KNN  
- SVM  
- Random Forest  
- Gradient Boosting  

### 5. Evaluación
- Métricas: Accuracy, Precision, Recall, F1-score y ROC-AUC  
- Matrices de confusión  
- Optimización de threshold para maximizar Recall  
- Importancia de variables (coeficientes logísticos e importancia en árboles)  

---

## 🏆 Resultados

| Modelo                | Accuracy | Precision (Evasion) | Recall (Evasion) | F1-score (Evasion) | ROC-AUC |
|------------------------|---------|-------------------|-----------------|------------------|---------|
| **Gradient Boosting**  | 0.7775  | 0.5576            | 0.6604          | 0.6046           | 0.8382  |
| Random Forest          | 0.7679  | 0.5493            | 0.5508          | 0.5501           | 0.8148  |
| SVM                    | 0.7507  | 0.5109            | 0.7513          | 0.6082           | 0.8237  |
| Logistic Regression    | 0.7459  | 0.5042            | 0.7995          | 0.6184           | 0.8376  |
| KNN                    | 0.6860  | 0.4328            | 0.7059          | 0.5366           | 0.7554  |

✅ **Conclusión:**  
- El **modelo campeón** es **Gradient Boosting** por su mejor balance entre Accuracy, Recall y ROC-AUC.  
- Logistic Regression destaca en interpretabilidad y ROC-AUC, útil para explicar decisiones y priorizar clientes en riesgo.

---

## 🔍 Principales Factores de Cancelación
Según análisis de importancia de variables y coeficientes logísticos:

- **Antigüedad:** clientes nuevos tienden a cancelar más (coeficiente negativo muy grande).  
- **Tipo de contrato:** contratos de 2 años reducen el riesgo de churn.  
- **Servicios de internet:** Fiber optic aumenta probabilidad de abandono frente a DSL.  
- **Cargos Totales y Mensuales:** mayores gastos incrementan la cancelación.  
- **Facturación digital y servicios adicionales:** soporte técnico, seguridad, respaldo influyen en retención.  

---

## 💡 Estrategias de Retención Sugeridas
- Incentivar la migración a contratos anuales o de 2 años.  
- Promocionar métodos de pago automáticos y confiables.  
- Diseñar bundles de servicios de valor agregado (seguridad + soporte + respaldo).  
- Ofrecer beneficios especiales a clientes nuevos para aumentar fidelidad.  
- Monitorear clientes con cargos elevados y ofrecer planes personalizados.  

---

## ⚙️ Requisitos
- Python 3.8+  
- pandas  
- numpy  
- matplotlib  
- seaborn  
- scikit-learn  
- imblearn  
- shap  
- xgboost  

---

## ▶️ Cómo Ejecutar el Proyecto

Clona el repositorio:
```bash
git clone https://github.com/cristianjosepaz/Telecom_X_2_Latam.git
cd Telecom_X_2_Latam
```

Crea un entorno virtual (opcional):
```bash
python -m venv venv
source venv/bin/activate      # Linux/macOS
venv\Scripts\activate         # Windows
```

Abre el notebook:
```bash
jupyter notebook
```

---

## 📌 Notas Técnicas
- SMOTE usado para balanceo de clases antes del entrenamiento.  
- División de datos: 70% train / 30% test.  
- Threshold optimizado para maximizar Recall.  
- Métricas evaluadas sobre el test set.  
- Interpretabilidad basada en **feature importance** y coeficientes logísticos.  

---

## 📚 Archivos Relevantes
- **Telecom_X_2_Latam.ipynb**: Notebook completo de análisis y modelado.  
- **champion_model.pkl**: Modelo Gradient Boostin

## ✅ Estado del Proyecto
✔️ **Finalizado** | 📅 Marzo 2026
