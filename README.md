Proyecto Machine Learning con Iris

En este proyecto probamos varios modelos de Machine Learning usando el dataset Iris de sklearn para ver cuál funciona mejor y comparar resultados.

La idea es entrenar varios modelos, medir su precisión y comprobar cuál es más estable cuando cambiamos los datos.

1. Importar librerías

Primero importamos todas las librerías necesarias.

Usamos modelos de sklearn como:

LogisticRegression

SVM

KNN

DecisionTree

También importamos funciones para dividir los datos y calcular la precisión.

2. Cargar el dataset

Usamos el dataset Iris que ya viene incluido en sklearn.

Este dataset tiene medidas de flores y el tipo de flor.

Separamos:

X → características

y → clase

Luego dividimos los datos en entrenamiento y test (70% / 30%).

Esto sirve para entrenar con unos datos y comprobar con otros.

3. Entrenar los modelos

Entrenamos varios modelos diferentes para comparar.

Los modelos son:

Regresión logística

SVM

KNN

Árbol de decisión

Con cada modelo hacemos lo mismo:

Crear el modelo

Entrenar

Predecir

Calcular precisión

Así podemos ver cuál acierta más.

4. Comparar resultados

Guardamos los resultados en una tabla usando pandas.

En la tabla aparece:

Nombre del modelo

Precisión

Tiempo que tarda en entrenar

Esto sirve para ver rápido cuál funciona mejor.

5. Probar con diferentes semillas

Luego repetimos todo varias veces cambiando la semilla aleatoria.

Esto hace que la división de datos cambie.

Lo hacemos 5 veces para ver si el modelo siempre funciona igual o no.

Guardamos todas las precisiones y calculamos:

Media

Desviación estándar

Así vemos qué modelo es más estable.

6. Conclusión

Con este proyecto podemos comparar varios modelos de clasificación.

Como el dataset Iris es pequeño, casi todos funcionan bien, pero algunos son más estables que otros.

Este tipo de pruebas sirve para elegir el mejor modelo antes de usarlo en problemas más grandes.

7. Extras posibles

Se podría mejorar añadiendo:

Cross validation

Ajuste de hiperparámetros

Matriz de confusión

Gráficas de decisión

Pero para este ejercicio no es obligatorio.
