# ⭐ Yelp Review Classification with MLP

![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?logo=keras&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikit-learn&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

Este repositorio contiene la **primera entrega del proyecto de Redes Neuronales** de la Universidad del Valle, desarrollado en equipo por **Carlos Corrales** y **José Manuel Palma**.  
El objetivo es **clasificar reseñas de Yelp en 5 categorías (1–5 estrellas)** utilizando un **Perceptrón Multicapa (MLP)** con procesamiento de texto y ajuste de hiperparámetros.

---

## 🎯 Objetivo

Construir un modelo de red neuronal capaz de **predecir la calificación de una reseña textual** (de 1 a 5 estrellas) basado únicamente en su contenido, explorando dos enfoques:
1. **Arquitectura manual** con regularización y dropout.
2. **Arquitectura optimizada** mediante búsqueda automática de hiperparámetros con **Keras Tuner**.

---

## 🧪 Tecnologías y herramientas

| Librería | Uso |
|--------|-----|
| **TensorFlow / Keras** | Modelo MLP, capas Embedding, entrenamiento. |
| **Keras Tuner** | Optimización de hiperparámetros (`RandomSearch`). |
| **scikit-learn** | Métricas, división de datos, binarización para ROC. |
| **pandas / numpy** | Manipulación y análisis del dataset. |
| **Matplotlib / Seaborn** | Visualización de métricas: matriz de confusión, ROC, historial de entrenamiento. |
| **Kaggle API** | Descarga automática del dataset. |

---

## 📁 Contenido del notebook

### 1. **Preparación del dataset**
- Descarga del dataset `omkarsabnis/yelp-reviews-dataset` desde Kaggle.
- Análisis exploratorio (EDA) con `ydata-profiling`.
- Verificación de valores faltantes y distribución de estrellas.

### 2. **Preprocesamiento de texto**
- Cálculo de longitud promedio de reseñas → definición de `max_len = 130`.
- Filtro de vocabulario → `vocabulary_size = 10,000`.
- Tokenización con `Tokenizer` y padding con `pad_sequences`.

### 3. **Modelado**
- **Codificación de etiquetas**: One-hot encoding para 5 clases.
- **Capa de Embedding**: Transforma palabras en vectores densos.
- **Arquitectura base**: MLP con regularización L2 y dropout.
- **Optimización**: Keras Tuner ajusta:
  - Dimensión del embedding
  - Neuronas por capa
  - Tasa de dropout
  - Optimizador (`adam` vs `adamW`)

### 4. **Evaluación**
- **Precisión en conjunto de prueba**.
- **Matriz de confusión** por clase (1–5 estrellas).
- **Curvas ROC multiclase** con AUC.
- Comparación visual de `accuracy` y `loss` durante el entrenamiento.

---

## 📈 Resultados esperados

- Precisión > 60% en un problema de 5 clases con texto no estructurado.
- Modelo robusto gracias al uso de **regularización**, **dropout** y **early stopping**.
- Arquitectura optimizada que supera o iguala al modelo manual.

> 💡 Este proyecto demuestra un flujo completo de **NLP + Deep Learning** aplicado a un problema real de clasificación multiclase.

---

## 📥 Cómo usar

1. **Clona el repositorio**:
   ```bash
   git clone https://github.com/Carlos-39/yelp-review-classification-mlp.git

2. **Instala dependencias**:
   ```bash
   pip install tensorflow keras scikit-learn pandas matplotlib seaborn ydata-profiling

3. **Ejecuta el notebook**
   ```bash
   jupyter notebook ProyectoRN.ipynb

---

## 👥 Autores
- Carlos Daniel Corrales (2122878)
- José Manuel Palma (2125182)
- Estudiantes de Ingeniería de Sistemas en la Universidad del Valle (Cali, Colombia).
Este proyecto forma parte de la asignatura Redes Neuronales.

---

### 💡 Hecho por [Carlos Corrales](https://github.com/Carlos-39)

Estudiante de **Ingeniería de Sistemas** en la **Universidad del Valle (Cali, Colombia)**  
Apasionado por la **Inteligencia Artificial**, **Ciencia de Datos** y el **desarrollo colaborativo**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white&style=flat)](https://www.linkedin.com/in/carlos-daniel-corrales)
[![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white&style=flat)](https://github.com/Carlos-39)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white&style=flat)](mailto:carlos.corrales.ar21@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-FF6F00?logo=vercel&logoColor=white&style=flat)](https://TU_PORTAFOLIO)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?logo=instagram&logoColor=white&style=flat)](https://instagram.com/carlosdca_)
