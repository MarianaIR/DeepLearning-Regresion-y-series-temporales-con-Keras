# ✈️ DEEP LEARNING: REGRESIÓN Y SERIES TEMPORALES CON KERAS

[![Keras](https://img.shields.io/badge/Keras-%23D00000.svg?style=flat&logo=Keras&logoColor=white)](https://keras.io/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-%23FF6F00.svg?style=flat&logo=TensorFlow&logoColor=white)](https://www.tensorflow.org/)
[![Series Temporales](https://img.shields.io/badge/Series%20Temporales-264653?style=flat&logo=databricks&logoColor=white)](https://es.wikipedia.org/wiki/Serie_temporal)
[![LSTM](https://img.shields.io/badge/LSTM-2A9D8F?style=flat&logo=pytorch&logoColor=white)](https://es.wikipedia.org/wiki/Long_short-term_memory)

Este proyecto aborda dos desafíos clave en el campo de las **Series Temporales** (Time Series) utilizando **Redes Neuronales Recurrentes (RNN)**, específicamente la arquitectura **LSTM (Long Short-Term Memory)**, implementada con el *framework* **Keras**. El objetivo es realizar una **predicción de valores futuros** (regresión) en datos secuenciales.

---

## 🧠 Contenido del Proyecto

### 1️⃣ El Problema de Series Temporales
- **Objetivo:** Planificar los costos futuros para la aerolínea *Alura Flights*.
- **Aplicación:** **Predecir** lo que ocurrirá en el futuro, un punto primordial en el trabajo de un científico de datos (ej. inventarios, pacientes, obras, etc.).
- **Patrones:** Se analizan patrones en series temporales para entender cómo abordar este tipo de problemas.

### 2️⃣ Redes Neuronales Recurrentes (RNN) y LSTM
- **Concepto:** Se utilizan redes neuronales especializadas, como las **RNN** y las **LSTM**, que son cruciales para el modelado de datos secuenciales, donde el orden y la dependencia temporal de los datos son importantes.
- **Ventana de Tiempo:** Se emplea el concepto de **ventana de tiempo** (*time window*) para preparar los datos secuenciales, maximizando los resultados del modelo.
- **Fundamento Teórico:** Se profundiza en el fundamento de las LSTM, entendiendo por qué mejoran los resultados en series de tiempo en comparación con las `SimpleRNN` al **mitigar el problema del gradiente desvanecido** y mejorar la gestión de memoria.

### 3️⃣ Conceptos Clave de Implementación
El *notebook* cubre la preparación de datos y la configuración del modelo en Keras:
- **Normalización:** Preprocesamiento de los datos.
- **División del Dataset:** Separación de los datos en conjuntos de entrenamiento y prueba.
- **Pesos:** Entender cómo funcionan los pesos dentro de una Red Neuronal.
- **Función de Activación:** Se explican y aplican las funciones de activación adecuadas.

---

## 🛠️ Librerías Utilizadas

| Librería | Uso principal |
|:---:|:---:|
| **Keras/TensorFlow** | Construcción y entrenamiento de la **Red Neuronal Recurrente (LSTM)**. |
| **Pandas** | Carga y preprocesamiento de los datos de series temporales. |
| **Scikit-learn** | División de datos y normalización. |
| **Matplotlib** | Visualización de las series temporales y los resultados del modelo. |

---

## 🎯 Objetivo del Proyecto
El principal objetivo del proyecto es proporcionar un **entendimiento integral** de cómo utilizar **Redes Neuronales Recurrentes (LSTM)** en **Keras** para resolver problemas de **regresión** en el contexto de **series temporales**. Se busca ir más allá de la implementación superficial, ofreciendo el fundamento de por qué las LSTM son una herramienta poderosa para afrontar la dependencia temporal de los datos y predecir tendencias futuras.

---

## 📈 Resultados Clave
- **Predicción de Series Temporales:** Se valida la capacidad del modelo LSTM para **predecir costos futuros** (o cualquier variable secuencial) a partir de un histórico de datos.
- **Mejora del Rendimiento:** Se demuestra el **aumento en la precisión** y la **capacidad predictiva** de la red al utilizar la arquitectura **LSTM** sobre redes recurrentes simples (RNN), gracias a la gestión avanzada de la memoria de las secuencias.
- **Validación con Métricas de Regresión:** El modelo es evaluado utilizando métricas de regresión (como MSE o RMSE) adecuadas para series temporales, confirmando la **idoneidad de las redes recurrentes** para este campo.
- **Concepto de Ventana Temporal:** Se logra implementar y comprender cómo el uso de la **ventana de tiempo** transforma una serie temporal en un problema de aprendizaje supervisado, optimizando la entrada para el modelo.
