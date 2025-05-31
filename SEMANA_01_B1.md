# Análisis de Algoritmos 

## Conceptos  de algoritmia 

### ¿Qué son los algoritmos? 
Algoritmo es un conjunto de reglas para efectuar algún cálculo, bien sea a mano o, más frecuentemente, en una máquina

![image](https://github.com/user-attachments/assets/4d910d61-803a-4561-9780-6654383cd77f)

## Algoritmia 
- Estudio de los algoritmos

- Ciencia que permite evaluar el efecto de factores externos sobre los algoritmos disponibles 

- Ciencia que indica la forma de diseñar un nuevo algoritmo para una tarea concreta.

### Ejemplo 
![image](https://github.com/user-attachments/assets/db3b58ec-dbba-4fe4-8f28-b88fcfd70dfc)

## Eficiencia
• Un algoritmo debe ser rápido y usar la menor cantidad de recursos. Es una relación entre los recursos consumidos, fundamentalmente tiempo y memoria versus los productos obtenidos.

## Análisis empírico de algoritmos
- Escribe el programa
- Incluye instrucciones para medir el tiempo de ejecución
- Ejecuta el programa con entradas de diferentes tamaños
- Representa gráficamente los resultados

### Ejemplo:
Dado un número n, desarrolle un método para sumar de 1 a n
![image](https://github.com/user-attachments/assets/5c0bba9c-2aa1-4cc5-b61a-6077d5cd4192)

Incluye instrucciones para medir el tiempo de ejecución

![image](https://github.com/user-attachments/assets/16e12c1e-dd8c-4dfa-9e51-37a111ea325e)

![image](https://github.com/user-attachments/assets/2912b995-107f-42f6-b67b-4eed95d0e789)

### Resultados
![image](https://github.com/user-attachments/assets/7f07fabb-3a2e-49f9-9b1d-c784c9a311b2)

La solución de Gauss para sumar números del 1 al n.

- Si n es par, hay n/2 pares
- Si n es impar, hay (n-1)/2 pares
- Cada par suma n+1

![image](https://github.com/user-attachments/assets/8bdee626-9250-4e45-ad7e-04d2ac648022)

### Ejemplo
![image](https://github.com/user-attachments/assets/c1ad10e1-661b-4064-a627-723946ee7430)

![image](https://github.com/user-attachments/assets/bd1fe24e-fe84-47b8-87f2-b22d7e7743ba)


## Desventajas:
- Es necesario implementar el algoritmo
- Los resultados pueden no ser indicativos para otras entradas
- Se requiere del mismo entorno para comparar dos algoritmos

# Análisis teórico de algoritmos
- Determinar matemáticamente la cantidad de recursos necesarios para cada uno de los algoritmos en función del tamaño de los casos considerados.
- Función de “Tiempo de ejecución”
- Toma en cuenta todas las entradas posibles
- Pseudocódigo
- Define T(n) en función del tiempo de ejecución.
- Independencia con el entorno hardware/software





