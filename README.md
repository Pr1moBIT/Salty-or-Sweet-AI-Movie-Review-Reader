# 🎬 Análisis de Sentimiento de IMDB con Redes Neuronales LSTM

¡Bienvenido a este proyecto de Deep Learning! 🚀 
Este repositorio contiene un cuaderno de Jupyter (*Notebook*) diseñado para enseñarte paso a paso cómo crear una Inteligencia Artificial capaz de leer reseñas de películas en inglés y descubrir si al usuario le gustó la película (sentimiento positivo) o si la odió (sentimiento negativo).

## 🧠 ¿De qué trata el proyecto?

Imagina que tienes miles de opiniones de clientes y necesitas saber rápidamente si están contentos o enojados, ¡sin tener que leerlas una por una! 
Eso es exactamente lo que hace este proyecto. Utiliza el famoso **dataset de IMDB** (Internet Movie Database) que contiene 50,000 reseñas de películas reales y altamente polarizadas (muy buenas o muy malas).

Para lograr esto, utilizamos una **Red Neuronal LSTM** (Long Short-Term Memory). A diferencia de los modelos básicos, las LSTM son unas redes especiales "con memoria". Esto significa que no solo leen palabras sueltas, sino que entienden el orden y el contexto de la oración (por ejemplo, entienden que la frase *"no es buena"* tiene un significado totalmente distinto a solo *"buena"*).

## 🛠️ Tecnologías y Librerías Utilizadas

Este proyecto está construido en Python 3 y utiliza las siguientes herramientas fundamentales para Inteligencia Artificial:
*   **TensorFlow & Keras:** El motor principal para construir y entrenar nuestra red neuronal de forma sencilla.
*   **NumPy:** La librería imprescindible para procesar listas gigantes de números y operaciones matemáticas.
*   **Matplotlib:** Para hacer gráficas (si deseas ver curvas de aprendizaje).

## 📖 Entendiendo la Arquitectura del Modelo

Nuestra red neuronal está construida por capas:

1.  **Capa de Entrada (Input):** Recibe las reseñas que previamente hemos convertido a números y rellenado para que todas tengan un tamaño máximo de 10,000 palabras (Padding).
2.  **Capa Embedding:** Es un "traductor semántico". Toma los números y agrupa las palabras por su significado, detectando que "excelente" y "maravillosa" son conceptos similares.
3.  **Capa LSTM (100 neuronas):** El cerebro principal. Lee la secuencia de palabras de izquierda a derecha "recordando" el hilo de la oración para no perder el contexto.
4.  **Capas Densas (Dense) y Dropout:** Capas adicionales de análisis lógico. El *Dropout del 50%* es un truco vital que "apaga" neuronas al azar durante el entrenamiento para evitar que el modelo se memorice las respuestas (previene el sobreajuste o *overfitting*).
5.  **Capa de Salida (Sigmoid):** Nos da la respuesta final: un número decimal entre `0` (reseña pésima) y `1` (reseña excelente).

## 🚀 Cómo usar este proyecto

1.  Asegúrate de tener un entorno de Python con `tensorflow`, `numpy` y `jupyter notebook` instalados.
2.  Abre el archivo `lstm_imdb_sentimentanalysys-v2.ipynb`.
3.  Ejecuta las celdas una por una desde arriba hacia abajo. (Nota: el entrenamiento final puede tardar unos minutos si no usas una GPU).

### ¡Pon a prueba el modelo con tus propias frases!

Al final del cuaderno, puedes agregar un bloque de código para probar la red neuronal con una reseña inventada por ti en inglés. Por ejemplo:

```python
# Mi reseña inventada
mi_reseña = "This movie is wonderful, I love the plot and the actors are amazing. Highly recommended!"

# (Se procesa y el modelo responde...)
# Salida esperada: El modelo cree que tu reseña es: POSITIVA ✅
```

*¡Diviértete experimentando y mejorando el modelo!*
