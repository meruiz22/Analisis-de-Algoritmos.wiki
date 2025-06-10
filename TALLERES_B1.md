# Codificación de Algoritmo merge 
![Imagen de WhatsApp 2025-04-22 a las 17 11 37_65f9966f](https://github.com/user-attachments/assets/9a4f4dc3-346b-4295-9861-2d8387e7cede)

Código en java 

``` java
public class MergeSortExample {

    public static void merge(int[] A, int p, int q, int r) {
        int nL = q - p + 1;
        int nR = r - q;

        int[] L = new int[nL];
        int[] R = new int[nR];

        for (int i = 0; i < nL; i++) {
            L[i] = A[p + i];
        }

        for (int j = 0; j < nR; j++) {
            R[j] = A[q + 1 + j];
        }

        int i = 0, j = 0, k = p;

        while (i < nL && j < nR) {
            if (L[i] <= R[j]) {
                A[k] = L[i];
                i++;
            } else {
                A[k] = R[j];
                j++;
            }
            k++;
        }

        while (i < nL) {
            A[k] = L[i];
            i++;
            k++;
        }

        while (j < nR) {
            A[k] = R[j];
            j++;
            k++;
        }
    }

    public static void main(String[] args) {
        int[] A = {4, 7, 9, 1, 3, 6}; // Segmento ordenado A[0..2] y A[3..5]

        System.out.println("Antes de MERGE:");
        printArray(A);

        // Aplicamos merge sobre A[0..2] y A[3..5]
        merge(A, 0, 2, 5);

        System.out.println("Después de MERGE:");
        printArray(A);
    }

    public static void printArray(int[] A) {
        for (int value : A) {
            System.out.print(value + " ");
        }
        System.out.println();
    }
}
```


# Algoritmo de Fibonacci
Desarrolle lo siguiente:
Codificar el algoritmo de Fibonacci
Identificar las recurrencias
Obtener la ecuación general
Demostrar

``` java
public class Fibonacci {
    public static long fibonacci(int n) {
        if (n <= 0) {
            return 0;
        } else if (n == 1) {
            return 1;
        } else {
            return fibonacci(n - 1) + fibonacci(n - 2);
        }
    }

    public static void main(String[] args) {
        for (int i = 0; i < 10; i++) {
            System.out.println("F(" + i + ") = " + fibonacci(i));
        }
    }
} 
```
![Imagen de WhatsApp 2025-05-31 a las 12 37 30_2c612bd9](https://github.com/user-attachments/assets/e1581dfc-1881-4691-9f55-1e2c5c12f3fe)
![Imagen de WhatsApp 2025-05-31 a las 12 37 31_5aae366a](https://github.com/user-attachments/assets/57b77820-d8c4-4db2-b1c4-c71512e36fe4)




# Regla del límite
![image](https://github.com/user-attachments/assets/57e60c8f-9374-482a-b5c5-486b1f419ca7)
![Imagen de WhatsApp 2025-05-31 a las 11 53 40_edd90aa0](https://github.com/user-attachments/assets/0e464fd2-89bc-4e98-99cf-92f7f5f269db)
![Imagen de WhatsApp 2025-05-31 a las 11 53 41_0e539221](https://github.com/user-attachments/assets/dce952ac-f524-4ee7-b336-aa2a1306615c)

