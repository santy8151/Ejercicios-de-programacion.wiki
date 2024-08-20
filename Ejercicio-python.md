`````````````# Ejercicio: Calcular el área de un círculo`````````````

`````````````import math`````````````

`````````````# Pedir al usuario el radio del círculo`````````````
`````````````radio = float(input("Ingrese el radio del círculo: "))`````````````

`````````````# Calcular el área`````````````
`````````````area = math.pi * radio**2`````````````

`````````````# Mostrar el resultado`````````````
`````````````print("El área del círculo es:", area)`````````````
`````````````------------------------------------`````````````
`````````````---------------------------------->`````````````

`````````````#Reconocimiento de imagen`````````````
`````````````import tensorflow as tf`````````````
`````````````from tensorflow.keras.datasets import mnist`````````````
`````````````from tensorflow.keras.models import Sequential`````````````
`````````````from tensorflow.keras.layers import Dense, Flatten`````````````
`````````````from tensorflow.keras.utils import to_categorical`````````````

`````````````# Cargar y preparar datos`````````````
`````````````(x_train, y_train), (x_test, y_test) = mnist.load_data()`````````````
`````````````x_train, x_test = x_train / 255.0, x_test / 255.0  # Normalizar los datos`````````````
`````````````y_train, y_test = to_categorical(y_train), to_categorical(y_test)`````````````

`````````````# Crear el modelo`````````````
`````````````model = Sequential([`````````````
    `````````````Flatten(input_shape=(28, 28)),`````````````
    `````````````Dense(128, activation='relu'),`````````````
    `````````````Dense(10, activation='softmax')`````````````
`````````````])`````````````

`````````````# Compilar el modelo`````````````
`````````````model.compile(optimizer='adam',`````````````
              `````````````loss='categorical_crossentropy',`````````````
              `````````````metrics=['accuracy'])`````````````

`````````````# Entrenar el modelo`````````````
`````````````model.fit(x_train, y_train, epochs=5)`````````````

`````````````# Evaluar el modelo`````````````
`````````````test_loss, test_acc = model.evaluate(x_test, y_test)`````````````
`````````````print(f"Test accuracy: {test_acc}")`````````````

`````````````# Hacer una predicción`````````````
`````````````import numpy as np`````````````

`````````````# Predicción sobre una imagen (aquí se usa una imagen aleatoria del conjunto de test)`````````````
`````````````image = np.expand_dims(x_test[0], axis=0)`````````````
`````````````prediction = model.predict(image)`````````````
`````````````predicted_class = np.argmax(prediction)`````````````

`````````````print(f"Predicted class: {predicted_class}")`````````````


`````````````#Aprendizaje de modelo para saber que carta sacara un mago`````````````
`````````````import pandas as pd`````````````
`````````````from sklearn.model_selection import train_test_split`````````````
`````````````from sklearn.tree import DecisionTreeClassifier`````````````
`````````````from sklearn.metrics import accuracy_score`````````````

`````````````# Crear un conjunto de datos ficticio`````````````
`````````````data = {`````````````
    `````````````'Feature1': [1, 2, 3, 4, 5],`````````````
    `````````````'Feature2': [5, 4, 3, 2, 1],`````````````
    `````````````'Card': ['Ace', 'Rey', 'Reyna', 'Joker', '10']`````````````
`````````````}`````````````

`````````````df = pd.DataFrame(data)`````````````

`````````````# Convertir la etiqueta a valores numéricos`````````````
`````````````df['Card'] = df['Card'].astype('category').cat.codes`````````````

`````````````# Dividir los datos en características y etiquetas`````````````
`````````````X = df[['Feature1', 'Feature2']]`````````````
`````````````y = df['Card']`````````````

`````````````# Dividir en conjunto de entrenamiento y prueba`````````````
`````````````X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)`````````````

`````````````# Crear y entrenar el modelo`````````````
`````````````model = DecisionTreeClassifier()`````````````
`````````````model.fit(X_train, y_train)`````````````

`````````````# Evaluar el modelo`````````````
`````````````y_pred = model.predict(X_test)`````````````
`````````````print(f"Accuracy: {accuracy_score(y_test, y_pred)}")`````````````

`````````````# Hacer una predicción`````````````
`````````````sample = [[3, 3]]`````````````
`````````````predicted_card = model.predict(sample)`````````````
`````````````print(f"Predicted card code: {predicted_card[0]}")`````````````


`````````````#modelo de prediccion de arbol para saber cuando dejar una apuesta de futbol`````````````
`````````````import pandas as pd`````````````
`````````````from sklearn.model_selection import train_test_split`````````````
`````````````from sklearn.tree import DecisionTreeClassifier`````````````
`````````````from sklearn.metrics import accuracy_score`````````````

`````````````# Crear un conjunto de datos ficticio`````````````
`````````````data = {`````````````
    `````````````'Team1_Score': [1, 2, 1, 3, 2],`````````````
    `````````````'Team2_Score': [0, 1, 1, 2, 2],`````````````
    `````````````'Time_Left': [10, 20, 30, 10, 15],`````````````
    `````````````'Betting_Opportunity': [1, 0, 1, 0, 1]  # 1: Oportunidad de apuesta, 0: No`````````````
`````````````}`````````````

`````````````df = pd.DataFrame(data)`````````````

`````````````# Dividir los datos en características y etiquetas`````````````
`````````````X = df[['Team1_Score', 'Team2_Score', 'Time_Left']]`````````````
`````````````y = df['Betting_Opportunity']`````````````

`````````````# Dividir en conjunto de entrenamiento y prueba`````````````
`````````````X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)`````````````

`````````````# Crear y entrenar el modelo`````````````
`````````````model = DecisionTreeClassifier()`````````````
`````````````model.fit(X_train, y_train)`````````````

`````````````# Evaluar el modelo`````````````
`````````````y_pred = model.predict(X_test)`````````````
`````````````print(f"Accuracy: {accuracy_score(y_test, y_pred)}")`````````````

`````````````# Hacer una predicción`````````````
`````````````sample = [[2, 1, 20]]`````````````
`````````````predicted_opportunity = model.predict(sample)`````````````
`````````````print(f"Predicted betting opportunity: {predicted_opportunity[0]}")`````````````
