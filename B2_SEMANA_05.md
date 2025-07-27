
#  Algoritmos Divide y Vencerás

**Divide y Vencerás (Divide and Conquer)** es un enfoque algorítmico que divide un problema en subproblemas más simples, resuelve cada uno de forma recursiva y luego combina los resultados para obtener la solución global.

##  Pasos del método

1. **Dividir:** Separar el problema en partes más pequeñas.
2. **Conquistar:** Resolver cada subproblema (posiblemente recursivamente).
3. **Combinar:** Unir las soluciones de los subproblemas.

##  Ejemplos

- **Merge Sort**: divide el arreglo en mitades, las ordena y luego las une.
- **Quick Sort**: elige un pivote, divide los menores/mayores y los ordena.
- **Multiplicación de matrices de Strassen**
- **Mediana de dos arrays ordenados**
- **Algoritmo de Karatsuba** para multiplicación de enteros grandes.

##  Ventajas

- Eficiencia para grandes entradas.
- Permite paralelización.
- Base para muchos algoritmos óptimos.

##  Consideraciones

- El paso de combinación puede requerir cuidado.
- Uso intensivo de memoria (por recursión o estructuras auxiliares).

---

#  Cálculo de la Mediana usando Divide y Vencerás

La **mediana** es el valor que separa la mitad inferior y superior de un conjunto ordenado. Calcular la mediana puede optimizarse con técnicas de **Divide y Vencerás**, especialmente en el caso de **dos arreglos ordenados**.

##  Problema clásico

Dado dos arrays ordenados de tamaño \( n \), encontrar la mediana del conjunto combinado **en tiempo \( O(\log n) \)** sin fusionarlos completamente.

###  Enfoque

1. Se compara la mediana de ambos arrays.
2. Según su relación, se descartan las mitades donde la mediana no puede estar.
3. Se repite el proceso recursivamente.

###  Complejidad

- Tiempo: \( O(\log n) \)
- Espacio: \( O(\log n) \) (por recursión)

##  Aplicación

- Estadística y análisis de datos.
- Procesamiento de señales y visión por computadora.
- Sistemas en tiempo real que necesitan estadísticas rápidas.

---

#  Multiplicación de Matrices

La multiplicación de matrices es una operación fundamental en ciencias computacionales, álgebra lineal, inteligencia artificial, gráficos, y más. Dados dos matrices \( A_{n 	imes m} \) y \( B_{m 	imes p} \), su producto es una matriz \( C_{n 	imes p} \).

##  Algoritmo clásico

- Cada elemento \( C_{i,j} \) se obtiene multiplicando la fila \( i \) de \( A \) por la columna \( j \) de \( B \).
- **Tiempo:** \( O(n \cdot m \cdot p) \)

Este algoritmo es simple, pero ineficiente para matrices grandes.

---

#  Algoritmo de Strassen para Multiplicación de Matrices

El **algoritmo de Strassen** es una mejora sobre el método clásico, usando el paradigma de **Divide y Vencerás**. Reduce la complejidad a aproximadamente \( O(n^{2.81}) \).

##  Idea principal

En lugar de realizar **8 multiplicaciones** de submatrices como en el método clásico, Strassen realiza **7 multiplicaciones** y más operaciones de suma y resta.

---

## ✍️ División en submatrices

Dadas matrices cuadradas \( A \) y \( B \):

```
A = | A11 A12 |     B = | B11 B12 |
    | A21 A22 |         | B21 B22 |
```

Se calculan 7 productos:

```
M1 = (A11 + A22) × (B11 + B22)
M2 = (A21 + A22) × B11
M3 = A11 × (B12 - B22)
M4 = A22 × (B21 - B11)
M5 = (A11 + A12) × B22
M6 = (A21 - A11) × (B11 + B12)
M7 = (A12 - A22) × (B21 + B22)
```

Y se obtiene:

```
C11 = M1 + M4 - M5 + M7
C12 = M3 + M5
C21 = M2 + M4
C22 = M1 - M2 + M3 + M6
```

---

##  Pseudocódigo (recursivo)

```plaintext
función strassen(A, B):
    si tamaño de A == 1:
        retornar A × B  // multiplicación escalar

    dividir A en A11, A12, A21, A22
    dividir B en B11, B12, B21, B22

    M1 ← strassen(A11 + A22, B11 + B22)
    M2 ← strassen(A21 + A22, B11)
    M3 ← strassen(A11, B12 - B22)
    M4 ← strassen(A22, B21 - B11)
    M5 ← strassen(A11 + A12, B22)
    M6 ← strassen(A21 - A11, B11 + B12)
    M7 ← strassen(A12 - A22, B21 + B22)

    C11 ← M1 + M4 - M5 + M7
    C12 ← M3 + M5
    C21 ← M2 + M4
    C22 ← M1 - M2 + M3 + M6

    combinar C11, C12, C21, C22 en una matriz C
    retornar C
```

---

##  Aplicaciones

- Álgebra lineal y métodos numéricos.
- Gráficos por computadora.
- Simulación científica.
- Redes neuronales y deep learning.
- Sistemas de ecuaciones lineales.

---

##  Referencias

- Strassen, V. (1969). Gaussian Elimination is not Optimal. *Numerische Mathematik*.
- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
- Dasgupta, S., Papadimitriou, C., & Vazirani, U. (2006). *Algorithms*. McGraw-Hill.
- GeeksforGeeks:
  - [Median of Two Sorted Arrays](https://www.geeksforgeeks.org/median-of-two-sorted-arrays-of-same-size/)
  - [Strassen Matrix Multiplication](https://www.geeksforgeeks.org/strassens-matrix-multiplication/)
- Khan Academy:
  - [Matrix multiplication](https://www.khanacademy.org/math/linear-algebra/matrix-transformations/matrix-multiplication/v/linear-algebra-matrix-multiplication-intro)
