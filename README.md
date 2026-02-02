# Preprocesamiento del Dataset de Estudiantes de Medicina

Este repositorio alberga un notebook de Google Colab (`medical_students_data_preprocessing.ipynb`) enfocado en el preprocesamiento y la limpieza exhaustiva del **"Medical Students Dataset"**.

## 📋 Descripción del Proyecto

El objetivo de este proyecto es transformar un dataset crudo con desafíos comunes de calidad de datos en un formato limpio, consistente y apto para análisis exploratorios y modelos de Machine Learning. Se abordaron problemas como valores faltantes, duplicados e inconsistencias mediante diversas técnicas de preprocesamiento.

## 📊 Dataset

**Nombre**: Medical Students Dataset
**Fuente**: [Kaggle](https://www.kaggle.com/datasets/slmsshk/medical-students-dataset)
**Descripción**: Un conjunto de datos simulado que imita información biométrica y de salud de estudiantes. Contiene 200,000 filas y 13 columnas con problemas de preprocesamiento intencionales.

## 🛠️ Acciones de Preprocesamiento Realizadas

1.  **Tratamiento Estructural del Identificador (`Student ID`)**:
    *   Generación de un `Student ID` único y secuencial para cada fila, asegurando que no haya valores faltantes y que el tipo de dato sea `int64`.

2.  **Imputación de Valores Faltantes (NaN)**:
    *   **Imputación por Media**: Aplicada a columnas numéricas como `Age`, `Temperature`, `Heart Rate`, `Blood Pressure` y `Cholesterol`.
    *   **Imputación Condicional Híbrida (`BMI`, `Height`, `Weight`)**: Lógica avanzada para mantener la coherencia fisiológica. Si dos de estas variables estaban presentes, la tercera se calculaba. Se usaron medias globales y cálculos para rellenar casos más complejos.
    *   **Imputación por Moda**: Aplicada a columnas categóricas como `Gender`, `Blood Type`, `Diabetes` y `Smoking`.

3.  **Recodificación de Variables Categóricas (One-Hot Encoding)**:
    *   Las columnas `Gender`, `Blood Type`, `Diabetes` y `Smoking` fueron transformadas en múltiples columnas binarias (`Gender_Female`, `Blood Type_A`, etc.). Esto permite que los algoritmos de ML las procesen sin introducir un orden artificial.

## ✅ Verificación de Datos

*   **Registros Duplicados**: No se encontraron filas duplicadas en el dataset final.
*   **Consistencia Categórica**: Los valores únicos en las variables categóricas fueron revisados y confirmados como consistentes (ej., `Male`/`Female`, tipos de sangre `A`/`B`/`AB`/`O`, `Yes`/`No`).
*   **Estadísticas Descriptivas y Visualizaciones**: Las estadísticas descriptivas y los histogramas confirmaron que los datos numéricos son coherentes, biológicamente lógicos y no presentan outliers extremos después del preprocesamiento.

## 🚀 Resultado

El dataset final está completamente limpio, sin valores faltantes y con todas las variables en un formato adecuado para las siguientes etapas de análisis de datos y construcción de modelos de Machine Learning.
