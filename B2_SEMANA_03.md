#  Algoritmos Divide y Vencerás

El paradigma de **Divide y Vencerás (Divide and Conquer)** es una técnica de diseño de algoritmos que **divide un problema grande en subproblemas más pequeños**, los resuelve **recursivamente**, y luego **combina** sus soluciones para obtener la solución final.

##  ¿Cómo funciona?

1. **Dividir:** Separar el problema original en subproblemas más pequeños del mismo tipo.
2. **Conquistar:** Resolver los subproblemas recursivamente. Si son lo suficientemente simples, resolver directamente.
3. **Combinar:** Unir las soluciones de los subproblemas para formar la solución del problema original.

##  Ejemplos clásicos

- **Merge Sort**
- **Quick Sort**
- **Binary Search**
- **Strassen** (multiplicación de matrices)
- **FFT** (Transformada rápida de Fourier)

##  Ventajas

- Alta eficiencia en problemas recursivos.
- Aprovecha la recursividad para dividir el espacio de búsqueda.
- Facilita la paralelización en muchos casos.

##  Consideraciones

- El paso de combinación puede ser costoso si no se diseña eficientemente.
- Requiere dividir los subproblemas de forma equilibrada.

---

#  Búsqueda Binaria

La **búsqueda binaria** es un algoritmo eficiente para encontrar un elemento en una lista **ordenada**, dividiendo el rango de búsqueda en mitades repetidamente.

##  ¿Cómo funciona?

1. Se compara el elemento objetivo con el del medio.
2. Si es igual, se retorna.
3. Si es menor, se busca en la mitad izquierda.
4. Si es mayor, en la mitad derecha.
5. Repetir hasta encontrar o terminar el rango.

##  Requisitos

- El arreglo debe estar **ordenado** previamente.

##  Complejidad

- Mejor caso: \( O(1) \)
- Peor caso: \( O(\log n) \)
- Espacio: \( O(1) \) iterativa, \( O(\log n) \) recursiva

##  Ejemplo en pseudocódigo

```plaintext
función busquedaBinaria(lista, valor):
    inicio ← 0
    fin ← longitud(lista) - 1
    mientras inicio ≤ fin:
        medio ← (inicio + fin) / 2
        si lista[medio] == valor:
            retornar medio
        sino si valor < lista[medio]:
            fin ← medio - 1
        sino:
            inicio ← medio + 1
    retornar -1  // No encontrado
```

##  Aplicaciones

- Búsqueda en bases de datos ordenadas.
- Optimización en problemas con funciones monótonas.
- Resolución de problemas de programación competitiva.

##  Referencias Bibliográficas

- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
- Dasgupta, S., Papadimitriou, C., & Vazirani, U. (2006). *Algorithms*. McGraw-Hill.
- GeeksforGeeks:
  - [Divide and Conquer Algorithm](https://www.geeksforgeeks.org/divide-and-conquer/)
  - [Binary Search](https://www.geeksforgeeks.org/binary-search/)
- Khan Academy:
  - [Binary Search Explained](https://www.khanacademy.org/computing/computer-science/algorithms/binary-search/a/binary-search)
