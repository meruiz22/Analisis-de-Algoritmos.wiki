# 📌 Algoritmos Voraces

Los **algoritmos voraces (greedy algorithms)** son una estrategia de diseño de algoritmos que toman decisiones paso a paso eligiendo la opción que parece más óptima en ese momento, **sin considerar decisiones futuras**. Su objetivo es construir una solución global mediante elecciones locales óptimas.

## 🧠 ¿Cómo funcionan?

1. Dividen el problema en subproblemas.
2. En cada paso eligen la mejor opción disponible localmente.
3. No reconsideran decisiones previas.
4. Funcionan bien cuando una decisión local lleva a una solución global óptima.

## 📌 Ejemplos comunes

- Problema de la **mochila fraccional**.
- Algoritmo de **Prim** y **Kruskal** (árbol de expansión mínima).
- Algoritmo de **Huffman** (compresión de datos).
- Problema de **selección de actividades**.

---

# 🔍 Características de los Algoritmos Voraces

- **Codicia (greediness):** Escoge la mejor alternativa en el momento.
- **No retrocede (no backtracking):** Las decisiones son finales.
- **Subestructura óptima:** La solución óptima contiene soluciones óptimas de los subproblemas.
- **Eficiencia:** Alta velocidad de ejecución y simplicidad (usualmente \( O(n \log n) \)).
- **No siempre óptimos:** Solo garantizan la mejor solución en ciertos tipos de problemas.

---

# 🌐 Grafos No Dirigidos

Un **grafo no dirigido** es una estructura que consta de un conjunto de **nodos (vértices)** conectados por **aristas (edges)** sin dirección. Es decir, si un nodo A está conectado con un nodo B, también se puede ir de B a A.

## 📌 Definición formal

Un grafo no dirigido se define como:

- \( G = (V, E) \)
  - \( V \): conjunto de vértices.
  - \( E \): conjunto de pares **no ordenados** de vértices, es decir, \( \{u, v\} = \{v, u\} \).

## 🧩 Propiedades principales

- **Simetría:** Las conexiones son bidireccionales.
- **Grado de un vértice:** Número de conexiones de un nodo.
- **Componentes conexas:** Partes del grafo donde todos los nodos están conectados directa o indirectamente.
- **No hay flechas:** A diferencia de los grafos dirigidos, las aristas no tienen orientación.

## 📚 Aplicaciones

- Modelado de **redes sociales** (amistades mutuas).
- **Mapas y rutas** de transporte.
- Redes **de comunicación e infraestructura**.
- Modelos de relaciones **simétricas**.

---

## 📖 Referencias Bibliográficas

- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
- Dasgupta, S., Papadimitriou, C., & Vazirani, U. (2006). *Algorithms*. McGraw-Hill.
- Sedgewick, R., & Wayne, K. (2011). *Algorithms* (4th ed.). Addison-Wesley.
- GeeksforGeeks. (s.f.). [Greedy Algorithms](https://www.geeksforgeeks.org/greedy-algorithms/)
- Khan Academy. (s.f.). [Graph theory](https://www.khanacademy.org/computing/computer-science/algorithms/graph-representation/a/graph-representation)

---
