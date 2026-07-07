# 📊 Proyecto 07 | Análisis de Comportamiento de Clientes en NovaRetail+

## 📌 Descripción

Este proyecto analiza el comportamiento de **15.000 clientes** de una plataforma de comercio electrónico en Latinoamérica con el objetivo de identificar los factores que presentan una mayor asociación con el **ingreso anual generado por cada cliente**.

Se desarrolló un análisis exploratorio y correlacional utilizando diferentes técnicas estadísticas para comprender las relaciones entre variables de comportamiento, segmentación y valor económico, generando recomendaciones basadas en evidencia para apoyar la toma de decisiones de negocio.

---

## 🎯 Objetivo

Identificar los factores del comportamiento del cliente que presentan una mayor asociación con el ingreso anual generado, mediante un análisis exploratorio y correlacional, evitando interpretaciones causales y documentando las limitaciones del estudio.

---

## 📂 Dataset

**Nombre del archivo:**

`novaretail_comportamiento_clientes_2024.csv`

**Número de registros:**

- 15.000 clientes

**Variables analizadas:**

- Edad
- Nivel de ingreso
- Visitas mensuales
- Compras mensuales
- Gasto en publicidad dirigida
- Satisfacción
- Miembro Premium
- Abandono (Churn)
- Tipo de dispositivo
- Región
- Ingreso anual (variable objetivo)

---

## 🛠️ Tecnologías utilizadas

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## 📋 Metodología

El proyecto se desarrolló siguiendo las siguientes etapas:

### 1. Exploración de datos (EDA)

- Revisión de tipos de datos.
- Identificación de valores nulos.
- Estadística descriptiva.
- Validación de variables.

### 2. Limpieza y preparación

- Tratamiento de datos faltantes.
- Conversión de tipos de datos.
- Preparación de variables para el análisis.

### 3. Visualización

Se construyeron diferentes visualizaciones para explorar las relaciones entre variables:

- Heatmap de correlación
- Scatter plots
- Distribuciones de variables

### 4. Análisis correlacional

Dependiendo del tipo de variable se aplicaron diferentes métricas:

- Correlación de Pearson
- Correlación de Spearman
- Correlación Punto-Biserial
- V de Cramér

### 5. Interpretación

Los resultados fueron interpretados desde una perspectiva estadística y de negocio, resaltando las limitaciones propias de un análisis correlacional.

---

## 📈 Principales resultados

- Se identificaron las variables con mayor asociación al ingreso anual.
- Se compararon relaciones lineales y monotónicas para seleccionar la técnica estadística adecuada.
- Se analizaron variables binarias y categóricas mediante métodos específicos.
- Se identificaron relaciones potencialmente espurias.
- Se generaron recomendaciones orientadas a crecimiento y retención de clientes.

> **Nota:** Las correlaciones encontradas representan asociaciones estadísticas y no deben interpretarse como relaciones de causalidad.

---

## 📁 Estructura del proyecto

```
project-07-novaretail-customer-behavior-analysis/
│
├── data/
│   └── novaretail_comportamiento_clientes_2024.csv
│
├── notebooks/
│   └── proyecto07_novaretail.ipynb
│
├── images/
│   ├── heatmap.png
│   ├── scatterplots.png
│   └── correlation_matrix.png
│
├── requirements.txt
└── README.md
```

---

## 🚀 Habilidades demostradas

- Análisis Exploratorio de Datos (EDA)
- Limpieza y preparación de datos
- Estadística descriptiva
- Análisis de correlación
- Visualización de datos
- Interpretación estadística
- Storytelling con datos
- Recomendaciones de negocio

---

## 📚 Librerías

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from scipy import stats
```

---

## 👩‍💻 Autor

**Jessica Andrea Romero Martínez**

Analista de Datos | Python | SQL | Power BI | Excel
