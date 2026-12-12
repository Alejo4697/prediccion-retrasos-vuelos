# Predicción de retrasos de vuelos en EE. UU.

Proyecto integrador de la especialización en Big Data, desarrollado en equipo. El objetivo es predecir si un vuelo llegará con 15 minutos o más de retraso, usando solo la información disponible una hora antes de la salida programada. Está pensado desde el punto de vista de una aerolínea que debe decidir con anticipación.

## Datos

Se usaron los archivos públicos de BTS (Reporting Carrier On-Time Performance) de enero de 2022 a agosto de 2026, filtrados a los vuelos que salen de Texas, California, Florida, Nueva York e Illinois. Hay 13.242.718 vuelos originales y 12.957.291 después de la limpieza. A esto se suma el clima observado en los aeropuertos (ASOS) y la cadena de vuelos de cada avión. Los datos no se incluyen en este repositorio por su tamaño; se descargan desde la fuente.

## Metodología

Partición temporal, sin mezclar fechas: entrenamiento de 2022 a 2025 (11.063.588 vuelos), validación de enero a abril de 2026 y prueba de mayo a agosto de 2026 (973.752 vuelos). El umbral y el número de árboles se eligieron con abril de 2026, y el conjunto de prueba se usó una sola vez al final.

Variables: calendario, vuelo anterior del mismo avión (retraso ya conocido y holgura que le queda), estado de los aeropuertos de origen y destino, tasas históricas y clima. El estado de los aeropuertos se calcula solo con salidas que ya habían ocurrido en el momento de predecir, para evitar fuga de información. Esa fue una corrección importante del proyecto: una versión anterior usaba retrasos de vuelos que todavía no habían salido.

Modelo final: LightGBM con 101 variables, parada temprana y reentrenamiento incluyendo la validación. La métrica principal es AUC-PR, porque los retrasos son la clase minoritaria.

## Resultados en el conjunto de prueba

| Versión | AUC-PR |
|---|---|
| GBT de Spark, versión 1 | 0,687 |
| GBT de Spark, versión 2 | 0,740 |
| LightGBM final | 0,761 |

El modelo final tiene un AUC-ROC de 0,853. Según el umbral elegido, el equilibrio cambia:

| Umbral | Precisión | Recall | F1 |
|---|---|---|---|
| 0,29 (máximo F1) | 62,8 % | 70,1 % | 66,3 % |
| 0,53 (precisión de 80 %) | 80,6 % | 51,7 % | 63,0 % |

Como referencia, un modelo que siempre dijera que el vuelo llega puntual acertaría el 72,6 % de las veces, por eso la exactitud sola no sirve para evaluar. La variable más importante es la holgura estimada del avión (23,6 %), y las variables del vuelo anterior del mismo avión suman cerca del 52 % de la importancia.

Una aclaración honesta: los modelos se compararon mirando los resultados de prueba, aunque los umbrales se eligieron con abril. Además, las cifras de abril y las de prueba no son comparables entre sí. El modelo estima probabilidades de retraso, no certezas.

## Contenido

Los cuadernos están ejecutados y se leen en orden.

| Cuaderno | Qué hace |
|---|---|
| 01_ingesta_y_preparacion | Ingesta con PySpark, limpieza y construcción de variables |
| 02b_clima_union | Unión del clima de cada aeropuerto |
| 03_modelado_gbt_spark | Modelo de referencia con GBT de Spark y aporte de cada familia de variables |
| 04_modelo_final_lightgbm | Modelo final, umbrales y evaluación en prueba |
| 04a_lightgbm_76_variables_respaldo | Versión de respaldo con 76 variables |

## Herramientas

Python, PySpark, LightGBM, pandas, scikit-learn, Parquet y Google Colab.
