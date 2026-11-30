# Pronóstico de demanda de taxis — Sweet Lift Taxi

Modelo de series de tiempo que pronostica la cantidad de pedidos de taxi en los aeropuertos para la próxima hora, para que Sweet Lift Taxi atraiga a más conductores en las horas pico. Proyecto del bootcamp de Data Science de TripleTen.

## Resultado principal

- **RECM (RMSE) de 43.70** en el conjunto de prueba (el último 10% de los datos), por debajo del máximo requerido de 48.

## Datos

Pedidos de taxi con fecha y hora, de marzo a agosto de 2018, remuestreados por hora. Los datos los proporcionó TripleTen y no se incluyen en el repositorio.

## Metodología

1. **Preparación:** fecha como índice, orden cronológico y remuestreo por hora (suma de pedidos).
2. **Análisis:** descomposición de la serie en tendencia, estacionalidad y residuos.
3. **Características:** hora, día de la semana, 24 rezagos (lags) y media móvil de 24 horas calculada con `shift()` para evitar fuga de información.
4. **Modelo:** Random Forest con división 90/10 que respeta el orden del tiempo (`shuffle=False`).

## Siguientes pasos

Comparar más modelos (Regresión Lineal como línea base y LightGBM) y elegir los hiperparámetros con un conjunto de validación que respete el orden del tiempo.

## Tecnologías

Python · pandas · statsmodels · scikit-learn · Matplotlib · Jupyter

## Contenido

- `sweetlifttaxisprint16.ipynb`: preparación, análisis de la serie, modelo y evaluación.

**Autor:** David Sandoval Ulloa · [LinkedIn](https://www.linkedin.com/in/david-sandoval-u) · [Portafolio](https://app.notion.com/p/Portafolio-de-Ciencia-de-Datos-David-Sandoval-eb27fd1af3d04d18b05450c5eda5c534)
