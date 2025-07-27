#  Algoritmos Divide y Vencerás

El paradigma de **Divide y Vencerás (Divide and Conquer)** es una técnica de diseño algorítmico que resuelve un problema dividiéndolo en partes más pequeñas, resolviendo esas partes recursivamente y luego combinando los resultados.

##  ¿Cómo funciona?

1. **Dividir:** Separar el problema en subproblemas de tamaño más pequeño.
2. **Conquistar:** Resolver recursivamente los subproblemas.
3. **Combinar:** Unir las soluciones para formar la solución final.

##  Ejemplos clásicos

- **Merge Sort**
- **Quick Sort**
- **Binary Search**
- **Strassen** (multiplicación de matrices)
- **FFT** (Transformada Rápida de Fourier)
- **Karatsuba** (multiplicación rápida de enteros)

##  Ventajas

- Maneja eficientemente estructuras recursivas.
- Muy útil en procesamiento de grandes volúmenes de datos.
- Facilita la paralelización de procesos.

##  Desventajas

- Uso de pila de llamadas (stack) en recursión.
- El paso de combinación puede ser costoso en algunos casos.

---

#  Algoritmos de Ordenación

Los **algoritmos de ordenación** permiten reorganizar los elementos de una colección (lista o arreglo) en un orden específico (ascendente o descendente). Son fundamentales para optimizar la búsqueda y el procesamiento de datos.

##  Tipos de ordenación comunes

###  Bubble Sort (Ordenamiento burbuja)

- Compara elementos adyacentes e intercambia si están en orden incorrecto.
- Muy ineficiente para grandes volúmenes de datos.

**Complejidad:**  
- Tiempo: \( O(n^2) \)  
- Espacio: \( O(1) \)

---

###  Merge Sort

- Usa **Divide y Vencerás** para dividir la lista y ordenarla por partes.
- Estable y eficiente incluso para grandes arreglos.

**Complejidad:**  
- Tiempo: \( O(n \log n) \)  
- Espacio: \( O(n) \)

---

###  Quick Sort

- Escoge un elemento pivote y divide los datos en menores y mayores.
- Muy eficiente en promedio, pero peor caso es cuadrático.

**Complejidad:**  
- Tiempo promedio: \( O(n \log n) \)  
- Peor caso: \( O(n^2) \)  
- Espacio: \( O(\log n) \)

---

###  Otros algoritmos

- **Insertion Sort:** Bueno para listas pequeñas o casi ordenadas.
- **Selection Sort:** Ordena seleccionando el menor repetidamente.
- **Heap Sort:** Utiliza una estructura de heap para ordenar.

---

##  Aplicaciones de ordenación

- Búsqueda binaria (requiere listas ordenadas).
- Análisis de datos y visualización.
- Preparación para algoritmos más complejos (como Dijkstra).
- Organización de listas, agendas, archivos, rankings, etc.

---

##  Referencias Bibliográficas

- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
- Sedgewick, R., & Wayne, K. (2011). *Algorithms* (4th ed.). Addison-Wesley.
- GeeksforGeeks:
  - [Divide and Conquer](https://www.geeksforgeeks.org/divide-and-conquer/)
  - [Sorting Algorithms](https://www.geeksforgeeks.org/sorting-algorithms/)
- Khan Academy:
  - [Merge Sort](https://www.khanacademy.org/computing/computer-science/algorithms/merge-sort)
  - [Quick Sort](https://www.khanacademy.org/computing/computer-science/algorithms/quick-sort)

---
