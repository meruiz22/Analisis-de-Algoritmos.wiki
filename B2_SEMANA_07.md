#  Algoritmos Probabilistas

Los **algoritmos probabilistas** son aquellos que utilizan **números aleatorios o decisiones al azar** en algún punto de su ejecución. Se comportan de manera distinta incluso con la misma entrada, debido a su naturaleza no determinista.

##  Clasificación

###  Algoritmos Las Vegas
- Utilizan aleatoriedad pero **siempre dan la respuesta correcta**.
- El **tiempo de ejecución es variable** (aleatorio).
- Ejemplo: QuickSort con pivote aleatorio.

###  Algoritmos Monte Carlo
- **Tiempo de ejecución fijo o controlado.**
- **Puede haber error en la solución final**, con una probabilidad acotada.
- Ejemplo: Prueba de primalidad de Miller-Rabin.

---

##  ¿Cuándo usar algoritmos probabilistas?

- Cuando las soluciones exactas son demasiado lentas.
- Para obtener **resultados rápidos y "suficientemente buenos"**.
- En problemas complejos o de grandes volúmenes de datos.
- Cuando la aleatoriedad **simplifica el diseño del algoritmo**.

---

##  Ejemplos de algoritmos probabilistas

- QuickSort aleatorio.
- Prueba de primalidad (Miller-Rabin).
- Hashing con colisiones reducidas.
- Algoritmos de Monte Carlo (ver siguiente sección).

---

#  Algoritmos de Monte Carlo

Los **algoritmos de Monte Carlo** son una clase especial de algoritmos probabilistas que resuelven problemas mediante **muestreo aleatorio** y **simulación estadística**. Se utilizan ampliamente para estimar resultados numéricos complejos.

##  Características

- Usan **números aleatorios** para simular múltiples ejecuciones o escenarios.
- Su **precisión mejora con el número de simulaciones**.
- El **error es controlable**: a más iteraciones, menor incertidumbre.
- **No garantizan exactitud**, pero sí una solución aproximada con alta probabilidad.

---

##  Ejemplos de uso

- Estimar el valor de **π** mediante simulación de puntos aleatorios en un cuadrado y círculo.
- Calcular **integrales** o áreas difíciles por métodos clásicos.
- Evaluar **riesgo en finanzas** o modelos de simulación estadística.
- Resolver problemas de **optimización** y **modelado estocástico**.

---

##  Ejemplo: Estimación de π

1. Generar \( N \) puntos aleatorios en el cuadrado \( [-1, 1] \times [-1, 1] \).
2. Contar cuántos caen dentro del círculo unidad \( x^2 + y^2 \leq 1 \).
3. Aproximar \( π \approx 4 \cdot \frac{\text{puntos dentro del círculo}}{N} \).

Este método es simple, visual e ilustra bien el enfoque de Monte Carlo.

---

##  Aplicaciones reales

- Simulación de sistemas físicos complejos (clima, partículas).
- Inteligencia artificial (algoritmos de política en juegos como Go).
- Finanzas (opciones, portafolios).
- Bioinformática (modelos de expresión genética, secuenciación).

---

##  Referencias Bibliográficas

- Motwani, R., & Raghavan, P. (1995). *Randomized Algorithms*. Cambridge University Press.
- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
- GeeksforGeeks:
  - [Monte Carlo Algorithm](https://www.geeksforgeeks.org/monte-carlo-algorithm/)
  - [Las Vegas and Monte Carlo Algorithms](https://www.geeksforgeeks.org/las-vegas-algorithm/)
- Khan Academy:
  - [Monte Carlo Simulations](https://www.khanacademy.org/math/statistics-probability/probability-library)

---
