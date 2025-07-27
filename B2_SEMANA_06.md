#  Algoritmos Probabilistas

Los **algoritmos probabilistas** son aquellos que utilizan alguna forma de **aleatoriedad** en su lógica. El resultado o el tiempo de ejecución puede variar entre ejecuciones, incluso con la misma entrada.

##  Tipos principales

###  Las Vegas
- Siempre devuelve la solución correcta.
- El tiempo de ejecución es **aleatorio**.
- Ejemplo: QuickSort con pivote aleatorio.

###  Monte Carlo
- Tiene **tiempo de ejecución fijo**, pero puede devolver un resultado **incorrecto con baja probabilidad**.
- Ejemplo: Prueba de primalidad de Miller-Rabin.

---

##  ¿Cuándo se usan?

- Cuando los algoritmos deterministas son lentos o complicados.
- En problemas que involucran grandes cantidades de datos.
- Cuando se necesita una solución aproximada rápida.

---

##  Ejemplos de uso

- Verificación de números primos.
- Algoritmos de hashing y estructuras como tablas hash.
- Min-Cut aleatorio en grafos.
- Algoritmos genéticos y evolutivos.

---

#  Tiempo Esperado (Expected Time)

El **tiempo esperado** es una medida del **rendimiento promedio** de un algoritmo **probabilista** o que depende de **casos aleatorios**. Se calcula como el valor esperado de la cantidad de pasos o tiempo de ejecución del algoritmo.

##  Ejemplo clásico

### QuickSort con pivote aleatorio:
- Peor caso: \( O(n^2) \)
- **Tiempo esperado:** \( O(n \log n) \)

---

##  Ventajas

- Permite analizar algoritmos más realistas (no solo el peor caso).
- Útil en el diseño de algoritmos eficientes en promedio.

##  Aplicaciones

- Análisis de algoritmos aleatorizados.
- Algoritmos de streaming de datos.
- Técnicas de muestreo aleatorio y simulación.

---

#  Algoritmos Numéricos

Los **algoritmos numéricos** están diseñados para resolver problemas matemáticos **mediante aproximaciones** y cálculos numéricos, típicamente con números reales o matrices.

##  Objetivo

Resolver problemas de forma computacional cuando no hay una solución exacta o directa, por ejemplo:

- Resolver ecuaciones no lineales.
- Calcular derivadas/integrales numéricas.
- Resolver sistemas de ecuaciones lineales.
- Optimización numérica.

---

##  Ejemplos comunes

- **Método de bisección:** Aproximación de raíces.
- **Método de Newton-Raphson:** Encontrar ceros de funciones.
- **Método de Euler:** Resolución numérica de EDOs.
- **Método de Gauss-Jordan / Gauss-Seidel:** Sistemas de ecuaciones lineales.
- **Método de Monte Carlo:** Estimación de integrales o probabilidades.

---

##  Consideraciones

- Errores de redondeo y truncamiento.
- Estabilidad numérica.
- Complejidad computacional.

---

##  Aplicaciones

- Ingeniería (simulación de circuitos, estructuras).
- Física y química computacional.
- Economía y optimización.
- Machine learning y estadísticas.

---

##  Referencias Bibliográficas

- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
- Motwani, R., & Raghavan, P. (1995). *Randomized Algorithms*. Cambridge University Press.
- Burden, R. L., & Faires, J. D. (2010). *Numerical Analysis*. Brooks/Cole.
- GeeksforGeeks:
  - [Las Vegas and Monte Carlo Algorithms](https://www.geeksforgeeks.org/monte-carlo-algorithm/)
  - [Numerical Methods](https://www.geeksforgeeks.org/numerical-methods/)
- Khan Academy:
  - [Introduction to Randomized Algorithms](https://www.khanacademy.org/computing/computer-science/algorithms/quick-sort/a/randomized-quicksort)
  - [Numerical Analysis](https://www.khanacademy.org/math/numerical-methods)

---
