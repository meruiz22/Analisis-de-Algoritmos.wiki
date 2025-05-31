<html>
<body>
<!--StartFragment--><html><head></head><body><h2>2. Notación asintótica</h2>
<p>La notación asintótica es una herramienta matemática utilizada en el análisis de algoritmos para describir el comportamiento de las funciones cuando el tamaño de la entrada ((n)) tiende a infinito. Permite comparar la eficiencia de diferentes algoritmos al enfocarse en su tasa de crecimiento, ignorando constantes y detalles específicos como el hardware o el lenguaje de programación.</p>
<h3>2.1 Notación para el "orden de" (Big O)</h3>
<p>La notación Big O es la más comúnmente utilizada para describir el peor caso de un algoritmo, indicando el máximo tiempo o espacio que puede requerir para una entrada de tamaño (n).</p>
<h4>Definición</h4>
<p>Formalmente, una función (f(n)) es (O(g(n))) si existen constantes positivas (c) y (n_0) tales que (0 \leq f(n) \leq c \cdot g(n)) para todo (n \geq n_0). Esto significa que (f(n)) crece como máximo tan rápido como (g(n)) para valores grandes de (n). Por ejemplo, si un algoritmo tiene un tiempo de ejecución (f(n) = 3n^2 + 2n + 1000), se simplifica a (O(n^2)), ya que el término (n^2) domina.</p>
<h4>Ejemplos</h4>
<ul>
<li><strong>Búsqueda lineal</strong>: Revisa cada elemento de una lista hasta encontrar el objetivo o terminar. En el peor caso, requiere (n) comparaciones, por lo que su complejidad es (O(n)).</li>
<li><strong>Búsqueda binaria</strong>: Divide una lista ordenada por la mitad en cada paso, reduciendo el espacio de búsqueda logarítmicamente, con una complejidad de (O(\log n)).</li>
<li><strong>Ordenamiento por burbuja</strong>: Compara y cambia pares de elementos, realizando hasta (n(n-1)/2) comparaciones en el peor caso, resultando en (O(n^2)).</li>
</ul>
<h4>Tabla de complejidades comunes</h4>

Notación | Nombre | Ejemplo de Algoritmo | Descripción
-- | -- | -- | --
(O(1)) | Constante | Acceso a un elemento por índice | Tiempo fijo, independientemente de (n).
(O(\log n)) | Logarítmica | Búsqueda binaria | Crece lentamente, dividiendo el problema.
(O(n)) | Lineal | Búsqueda lineal | Proporcional al tamaño de la entrada.
(O(n \log n)) | Lineal-logarítmica | Ordenamiento por mezcla (Merge Sort) | Eficiente para ordenamiento.
(O(n^2)) | Cuadrática | Ordenamiento por burbuja | Cuadrado del tamaño de la entrada.
(O(2^n)) | Exponencial | Generar subconjuntos | Crece muy rápido, para problemas combinatorios.
(O(n!)) | Factorial | Generar permutaciones | Extremadamente lento, para problemas exhaustivos.


<h2>Referencias</h2>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Big_O_notation">Wikipedia: Big O notation</a></li>
<li><a href="https://www.programiz.com/dsa/asymptotic-notations">Programiz: Asymptotic Notations</a></li>
<li><a href="https://www.geeksforgeeks.org/analysis-algorithms-big-o-analysis/">GeeksforGeeks: Analysis of Algorithms | Big-O analysis</a></li>
</ul>
</body></html><!--EndFragment-->
</body>
</html>2. Notación asintótica
La notación asintótica es una herramienta matemática utilizada en el análisis de algoritmos para describir el comportamiento de las funciones cuando el tamaño de la entrada ((n)) tiende a infinito. Permite comparar la eficiencia de diferentes algoritmos al enfocarse en su tasa de crecimiento, ignorando constantes y detalles específicos como el hardware o el lenguaje de programación.
2.1 Notación para el "orden de" (Big O)
La notación Big O es la más comúnmente utilizada para describir el peor caso de un algoritmo, indicando el máximo tiempo o espacio que puede requerir para una entrada de tamaño (n).
Definición
Formalmente, una función (f(n)) es (O(g(n))) si existen constantes positivas (c) y (n_0) tales que (0 \leq f(n) \leq c \cdot g(n)) para todo (n \geq n_0). Esto significa que (f(n)) crece como máximo tan rápido como (g(n)) para valores grandes de (n). Por ejemplo, si un algoritmo tiene un tiempo de ejecución (f(n) = 3n^2 + 2n + 1000), se simplifica a (O(n^2)), ya que el término (n^2) domina.
Ejemplos

Búsqueda lineal: Revisa cada elemento de una lista hasta encontrar el objetivo o terminar. En el peor caso, requiere (n) comparaciones, por lo que su complejidad es (O(n)).
Búsqueda binaria: Divide una lista ordenada por la mitad en cada paso, reduciendo el espacio de búsqueda logarítmicamente, con una complejidad de (O(\log n)).
Ordenamiento por burbuja: Compara y cambia pares de elementos, realizando hasta (n(n-1)/2) comparaciones en el peor caso, resultando en (O(n^2)).

Tabla de complejidades comunes



Notación
Nombre
Ejemplo de Algoritmo
Descripción



(O(1))
Constante
Acceso a un elemento por índice
Tiempo fijo, independientemente de (n).


(O(\log n))
Logarítmica
Búsqueda binaria
Crece lentamente, dividiendo el problema.


(O(n))
Lineal
Búsqueda lineal
Proporcional al tamaño de la entrada.


(O(n \log n))
Lineal-logarítmica
Ordenamiento por mezcla (Merge Sort)
Eficiente para ordenamiento.


(O(n^2))
Cuadrática
Ordenamiento por burbuja
Cuadrado del tamaño de la entrada.


(O(2^n))
Exponencial
Generar subconjuntos
Crece muy rápido, para problemas combinatorios.


(O(n!))
Factorial
Generar permutaciones
Extremadamente lento, para problemas exhaustivos.


Referencias

[Wikipedia: Big O notation](https://en.wikipedia.org/wiki/Big_O_notation)
[Programiz: Asymptotic Notations](https://www.programiz.com/dsa/asymptotic-notations)
[GeeksforGeeks: Analysis of Algorithms | Big-O analysis](https://www.geeksforgeeks.org/analysis-algorithms-big-o-analysis/)