# Proyecto ML con Iris 🌸

Este proyecto compara varios modelos de Machine Learning usando el dataset Iris de sklearn.  
La idea es entrenar distintos modelos, medir su precisión y ver cuál es más estable cuando cambiamos los datos.

---

## Librerías usadas

- `sklearn` (modelos y métricas)
- `pandas` (tablas)
- `numpy` (cálculos)
- `time` (medir tiempo de entrenamiento)

Modelos principales:
- Regresión Logística
- SVM
- K-Nearest Neighbors (KNN)
- Árbol de Decisión

---

## Dataset

Usamos el dataset Iris que viene con sklearn.

- `X` → características de las flores (largo/ancho de sépalo y pétalo)  
- `y` → tipo de flor (clase)

Dividimos los datos en:
- 70% entrenamiento  
- 30% prueba  

Esto permite entrenar con unos datos y probar con otros.

---

## Entrenamiento de modelos

Cada modelo se entrena y se prueba de la misma manera:

1. Crear el modelo  
2. Entrenar con los datos de entrenamiento  
3. Predecir con los datos de prueba  
4. Calcular la precisión  

Esto nos permite ver qué modelo acierta más.

---

## Comparación y análisis

- Guardamos los resultados en una tabla con pandas.  
- La tabla muestra:
  - Modelo  
  - Precisión  
  - Tiempo de entrenamiento  

Luego repetimos el experimento 5 veces cambiando la semilla aleatoria para ver si los resultados son consistentes.

De ahí calculamos:
- Precisión media  
- Desviación estándar  

Así vemos qué modelos son más estables.

---

## Conclusión

- El dataset Iris es pequeño, así que casi todos los modelos funcionan bien.  
- Algunos modelos son más estables que otros según las divisiones de datos.  
- Este proyecto ayuda a entender cómo comparar modelos de clasificación y analizar su rendimiento.

---

## Extras posibles

- Validación cruzada (cross-validation)  
- Optimización de hiperparámetros  
- Matriz de confusión  
- Visualización de regiones de decisión

Estas mejoras son opcionales pero ayudan a un análisis más completo.
