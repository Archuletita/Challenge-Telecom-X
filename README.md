# 📊 Telecom X - Análisis de Evasión de Clientes (Churn)

## 📌 Propósito del Proyecto

El objetivo de este proyecto es analizar los datos de clientes de **Telecom X** para identificar patrones relacionados con la **evasión de clientes (Churn)**.

A través de limpieza de datos, análisis exploratorio y visualización, buscamos entender qué factores influyen en que un cliente cancele el servicio.

Este análisis puede ayudar a la empresa a tomar decisiones estratégicas para **reducir la pérdida de clientes**.

---

# 📂 Estructura del Proyecto

```
telecom-x-churn-analysis
│
├── telecom_x_churn_colab_editado.ipynb   # Notebook principal con todo el análisis
├── README.md                             # Descripción del proyecto
└── data
    └── TelecomX_Data.json                # Dataset utilizado (obtenido desde API)
```

El notebook contiene:

1. Importación de datos desde la API
2. Limpieza y transformación de datos
3. Creación de nuevas variables
4. Análisis exploratorio de datos
5. Visualizaciones y conclusiones

---

# 📊 Ejemplos de Gráficos e Insights

Durante el análisis se generaron diferentes visualizaciones para comprender mejor el comportamiento de los clientes.

### Ejemplos de análisis realizados

* Distribución de clientes que cancelaron vs clientes activos.
* Comparación de cargos mensuales entre clientes con churn y sin churn.
* Distribución de variables numéricas mediante histogramas y boxplots.

### Insights obtenidos

* Los clientes con **mayores cargos mensuales** muestran una mayor probabilidad de cancelar el servicio.
* Los contratos de **corto plazo** tienden a presentar más churn.
* Algunos métodos de pago presentan mayor tasa de cancelación.

Estos resultados pueden ayudar a la empresa a **identificar clientes en riesgo y mejorar estrategias de retención**.

---

# ▶️ Cómo Ejecutar el Proyecto

1. Abrir el notebook en **Google Colab** o **Jupyter Notebook**.

2. Instalar las librerías necesarias (si es necesario):

```python
pip install pandas requests matplotlib
```

3. Ejecutar todas las celdas del notebook:

```
Runtime → Run all
```

El notebook descargará automáticamente el dataset desde la API y ejecutará todo el análisis.

---

# 🧠 Tecnologías Utilizadas

* Python
* Pandas
* Matplotlib
* Requests
* Google Colab / Jupyter Notebook

---

# 📈 Resultado

El análisis permite comprender mejor los factores asociados a la evasión de clientes y proporciona información útil para mejorar la **retención de clientes en Telecom X**.
