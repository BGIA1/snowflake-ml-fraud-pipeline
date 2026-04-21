# 🛡️ Enterprise Fraud Detection: End-to-End ML Pipeline on Snowflake

![Dashboard](assets/dashboard.png)

## 📌 Resumen del Proyecto
Diseño e implementación de una arquitectura de Machine Learning End-to-End (E2E) para la detección de fraudes financieros en tiempo real. El proyecto abarca desde la ingesta de datos hasta la visualización del Retorno de Inversión (ROI) en Power BI, utilizando **Pushdown Compute** para procesar 1 millón de transacciones directamente en la nube.

## 🏗️ Arquitectura Técnica
* **Data Warehouse:** Snowflake (AWS N. Virginia).
* **ML Engine:** Snowpark para Python.
* **Modelo:** Random Forest Classifier (con pesaje de clases para desbalance extremo).
* **In-Database Scoring:** Despliegue del modelo mediante UDFs vectorizadas.
* **Business Intelligence:** Power BI conectado vía **DirectQuery**.

## 📁 Estructura del Repositorio
* **`notebooks/`**: Contiene el desarrollo del Feature Engineering y el entrenamiento del modelo (`01_feature_engineering.ipynb`).
* **`assets/`**: Recursos visuales y capturas del dashboard de impacto.
* **`requirements.txt`**: Dependencias para replicar el entorno de desarrollo.

## 🚀 Optimización de Rendimiento
Se implementó una **Pandas UDF Vectorizada** (`@pandas_udf`), permitiendo que Snowflake procesara los datos en lotes masivos. Esta optimización redujo el tiempo de inferencia de 15 minutos a escasos segundos, maximizando el uso de los nodos del Warehouse.

## 📊 Impacto de Negocio
* **Capital Protegido:** Identificación de fraudes equivalente a **$43.68M**.
* **Baja Latencia:** Materialización de predicciones para consultas en milisegundos.
* **Monitoreo de Fricción:** Análisis continuo de Falsos Positivos para optimizar la experiencia del cliente.

## 🛠️ Tecnologías Utilizadas
`Python` `Snowflake` `Snowpark` `Scikit-Learn` `Pandas` `SQL` `Power BI`