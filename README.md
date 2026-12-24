# Predicción de demanda de taxis mediante series temporales

## Descripción del proyecto

Este proyecto utiliza datos históricos de pedidos de taxis para predecir la demanda de servicios durante la siguiente hora mediante modelos de Machine Learning.

## Objetivo de negocio

Ayudar a la empresa Sweet Lift Taxi a anticipar la demanda de servicios y mejorar la disponibilidad de conductores durante las horas de mayor actividad.

El objetivo técnico es obtener un RMSE inferior o igual a 48 en el conjunto de prueba.

## Datos

El proyecto utiliza el conjunto de datos taxi.csv proporcionado por TripleTen, que contiene registros históricos de pedidos de taxis.

## Metodología

- Preparación y análisis exploratorio de datos.
- Remuestreo de datos por hora.
- Análisis de tendencias y patrones temporales.
- Creación de características de calendario.
- Creación de variables de rezago (lags).
- Cálculo de medias móviles.
- División cronológica de los datos sin mezclarlos.
- Entrenamiento y comparación de modelos de regresión.
- Evaluación mediante RMSE.

## Resultados de validación

| Modelo | Mejor RMSE |
|---|---:|
| Linear Regression | 38.95 |
| Random Forest | 32.02 |
| Gradient Boosting | 31.20 |

## Resultados finales

El modelo seleccionado fue Gradient Boosting Regressor con los siguientes hiperparámetros:

- n_estimators: 150
- learning_rate: 0.1
- max_depth: 3

Se seleccionó esta configuración buscando un equilibrio entre el desempeño en validación y el riesgo de sobreajuste.

- RMSE en validación: 31.62
- RMSE en prueba: 44.60
- RMSE máximo permitido: 48

## Conclusiones

- La demanda de taxis presenta una tendencia creciente durante el periodo analizado.
- Existen variaciones importantes en la demanda según la hora del día.
- Gradient Boosting presentó el mejor desempeño entre los modelos evaluados.
- El modelo final cumplió con el objetivo establecido en el proyecto.

## Aplicación de negocio

Los resultados pueden servir como base para anticipar periodos de alta demanda, mejorar la planificación operativa y optimizar la disponibilidad de conductores.

## Tecnologías utilizadas

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Instrucciones de ejecución

1. Descargar o clonar el repositorio.
2. Instalar las dependencias con `pip install -r requirements.txt`.
3. Abrir el archivo `taxi_demand_forecasting.ipynb`.
4. Ejecutar las celdas del notebook en orden.

## Autor

Carlos Esquivel

Proyecto de Series Temporales del bootcamp de Data Science de TripleTen.
