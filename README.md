# Telecom X - Predicción de Cancelación de Clientes (Churn)

## Descripción

Este proyecto forma parte del desafío **Telecom X – Parte 2**, enfocado en el desarrollo de un análisis orientado a Machine Learning para predecir la cancelación de clientes (Churn).

El objetivo del proyecto es identificar los factores que influyen en la cancelación de clientes y preparar los datos para el desarrollo de modelos predictivos que permitan anticipar este comportamiento.

## Objetivos

- Preparar los datos para el modelado predictivo.
- Analizar la relación entre las variables del dataset y la cancelación de clientes.
- Identificar los factores más relevantes asociados al churn.
- Proponer estrategias de retención basadas en el análisis realizado.

## Tecnologías utilizadas

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Proceso del análisis

El análisis se desarrolló en las siguientes etapas:

1. **Carga de datos**
   - Se utilizó el dataset tratado previamente en la Parte 1 del desafío.

2. **Preparación de datos**
   - Eliminación de columnas irrelevantes como identificadores.
   - Codificación de variables categóricas mediante One-Hot Encoding.

3. **Análisis exploratorio**
   - Análisis de la distribución de cancelación de clientes.
   - Evaluación de variables como tipo de contrato, tipo de internet y tiempo de permanencia.

4. **Análisis de correlación**
   - Se exploraron las variables con mayor relación con la cancelación de clientes.

## Sobre el modelado predictivo

Durante el proceso se prepararon los datos para el entrenamiento de modelos de Machine Learning. Sin embargo, la visualización completa de la matriz de correlación y algunos procesos de modelado pueden requerir mayor capacidad de procesamiento debido al número de variables generadas después de la codificación de datos.

Por esta razón, el enfoque del análisis se centró principalmente en la identificación de variables relevantes y en la preparación del dataset para el desarrollo de modelos predictivos en etapas posteriores.

## Principales factores asociados al churn

A partir del análisis exploratorio se identificaron algunos factores relevantes relacionados con la cancelación de clientes:

- Contratos mensuales presentan mayor tasa de cancelación.
- Clientes con menor tiempo de permanencia tienen mayor probabilidad de cancelar.
- Los cargos mensuales altos pueden influir en la decisión de cancelar el servicio.
- El tipo de servicio de internet también puede influir en el comportamiento del cliente.

## Conclusión

El análisis realizado permite comprender mejor los factores asociados a la cancelación de clientes en Telecom X. Esta información puede servir como base para el desarrollo de modelos predictivos más avanzados que permitan anticipar la cancelación y apoyar la toma de decisiones estratégicas en la empresa.
