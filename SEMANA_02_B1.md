# Algoritmia Elemental

## 1. Introducción a la Algoritmia Elemental
Un algoritmo es un conjunto de instrucciones o reglas definidas y no ambiguas, ordenadas y finitas que permiten resolver un problema, realizar un cómputo, procesar datos y llevar a cabo otras tareas o actividades. Dado un estado inicial y una entrada, siguiendo los pasos sucesivos se llega a un estado final y se obtiene una solución.

### 1.1. Propiedades de un algoritmo
- **Finitud**: Termina tras un número finito de pasos.
- **Definición**: Instrucciones claras y precisas.
- **Efectividad**: Cada paso es ejecutable.
- **Entrada y salida**: Recibe datos de entrada y produce una salida.

### 1.2. Ejemplos de algoritmos básicos
- **Búsqueda lineal**: Busca un elemento en una lista revisando cada elemento secuencialmente.
- **Búsqueda binaria**: Busca un elemento en una lista ordenada dividiendo el espacio de búsqueda por la mitad repetidamente.

## 2. Eficiencia de los Algoritmos
La eficiencia de un algoritmo se refiere a cómo utiliza los recursos computacionales, principalmente el tiempo y el espacio.

### 2.1. Complejidad temporal
- **Definición**: Tiempo que tarda un algoritmo en ejecutarse en función del tamaño de la entrada (n).
- **Notación asintótica**:
  - **O (Big-O)**: Límite superior del crecimiento (peor caso).
  - **Ω (Omega)**: Límite inferior (mejor caso).
  - **Θ (Theta)**: Crecimiento exacto (cuando mejor y peor caso coinciden).

### 2.2. Complejidad espacial
- **Definición**: Cantidad de memoria que requiere un algoritmo.
- **Tipos**:
  - Espacio para variables auxiliares.
  - Espacio para estructuras de datos (e.g., arreglos, listas).

### 2.3. Ejemplo de análisis de eficiencia
- **Búsqueda lineal**: O(n) en tiempo, O(1) en espacio.
- **Búsqueda binaria**: O(log n) en tiempo, O(1) en espacio.

## 3. Análisis del Caso Medio
El análisis del caso medio evalúa el desempeño esperado de un algoritmo bajo condiciones promedio, asumiendo una distribución uniforme de las entradas posibles.

### 3.1. Definición
- **Caso medio**: Promedio del tiempo o espacio requerido sobre todas las entradas posibles de tamaño n.
- **Diferencia con otros casos**:
  - **Mejor caso**: Entrada óptima (e.g., arreglo ya ordenado).
  - **Peor caso**: Entrada que maximiza el tiempo/espacio.

### 3.2. Cálculo del Caso Medio
- Requiere un modelo probabilístico de las entradas.
- Ejemplo: Para la búsqueda lineal, si el elemento buscado está presente con probabilidad p, el tiempo promedio es (n+1)/2 si p=1, o (3n+1)/4 si p=1/2.

### 3.3. Ejemplo: Quick Sort
- **Peor caso**: O(n²) (e.g., arreglo ordenado y pivote mal elegido).
- **Mejor caso**: O(n log n) (particiones perfectamente balanceadas).
- **Caso medio**: O(n log n), asumiendo que los pivotes dividen el arreglo aproximadamente por la mitad.

## 4. Referencias
- [Wikipedia: Algoritmo](https://es.wikipedia.org/wiki/Algoritmo)
- [Tema2. Algoritmia Elemental. Resumen](https://vsip.info/tema2-algoritmia-elemental-resumen-pdf-free.html)