#  Algoritmos Voraces

Los **algoritmos voraces (greedy algorithms)** son una técnica de diseño de algoritmos que resuelven problemas haciendo una secuencia de elecciones **localmente óptimas** con la esperanza de encontrar una solución **globalmente óptima**.

##  ¿Cómo funcionan?

1. Se analiza el problema y se divide en subproblemas.
2. En cada subproblema, se elige la mejor opción inmediata (localmente óptima).
3. No se reconsideran elecciones anteriores (no hay retroceso).
4. Son útiles solo cuando el problema cumple ciertas propiedades matemáticas.

##  Aplicaciones comunes

- **Mochila fraccional**
- **Árboles de expansión mínima** (algoritmos de Prim y Kruskal)
- **Codificación de Huffman**
- **Selección de actividades**

##  Limitaciones

- No siempre producen la solución óptima para todos los problemas.
- Funcionan solo si el problema tiene:
  - **Subestructura óptima**
  - **Propiedad del borde seguro**

---

#  Grafos Dirigidos

Un **grafo dirigido (digraph)** es una estructura que consta de un conjunto de **nodos (vértices)** y **aristas (edges)** donde **cada arista tiene una dirección específica**.

##  Definición formal

Un grafo dirigido \( G \) se define como:

- \( G = (V, E) \)
  - \( V \): conjunto de vértices.
  - \( E \): conjunto de **pares ordenados** \( (u, v) \), lo que indica una arista **de \( u \) a \( v \)**.

##  Propiedades

- **Orientación:** Cada arista apunta de un nodo origen a un nodo destino.
- **Grado de entrada (in-degree):** Número de aristas que llegan a un nodo.
- **Grado de salida (out-degree):** Número de aristas que salen de un nodo.
- Puede haber:
  - Ciclos dirigidos
  - Nodos sin salida o entrada
  - Caminos dirigidos (de A a B, pero no necesariamente de B a A)

##  Aplicaciones

- Representación de **flujos de trabajo** o procesos secuenciales.
- **Redes de dependencias** (ej. compilación de software).
- **Sistemas de navegación GPS** con sentido único.
- **Modelos de grafos acíclicos dirigidos (DAGs)** para planificación de tareas.

---

##  Referencias Bibliográficas

- Cormen, T. H., Leiserson, C. E., Rivest, R. L., & Stein, C. (2009). *Introduction to Algorithms* (3rd ed.). MIT Press.
- Sedgewick, R., & Wayne, K. (2011). *Algorithms* (4th ed.). Addison-Wesley.
- GeeksforGeeks. (s.f.). [Greedy Algorithms](https://www.geeksforgeeks.org/greedy-algorithms/)
- GeeksforGeeks. (s.f.). [Graph Data Structure](https://www.geeksforgeeks.org/graph-data-structure-and-algorithms/)
- Khan Academy. (s.f.). [Directed Graphs](https://www.khanacademy.org/computing/computer-science/algorithms/graph-representation/a/graph-representation)

---
