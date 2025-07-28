# Unidad 5 - Algoritmos Divide y Vencerás
En este modulo aprendí sobre el paradigma de diseño divide y vencerás, aplicado a problemas clásicos como búsqueda, ordenación, mediana, multiplicación de matrices y exponenciación.

### 1. Paradigma Divide y Vencerás
Este enfoque consiste en dividir un problema en subproblemas más pequeños del mismo tipo, resolverlos recursivamente y combinar sus soluciones.

Ejemplo ilustrativo: descomposición del producto 981 × 1234 utilizando propiedades algebraicas para reducir el número de multiplicaciones, optimizando el cálculo.  
<img width="650" height="390" alt="image" src="https://github.com/user-attachments/assets/713f29f6-8583-4ef5-8b4a-9417a5f2f4bd" />
    

### 2. Búsqueda Binaria
Algoritmo eficiente para encontrar un elemento en una secuencia ordenada.

Divide la lista a la mitad en cada paso.

Complejidad: Θ(log n).

Requiere que los datos estén ordenados.
  
  
<img width="384" height="117" alt="image" src="https://github.com/user-attachments/assets/8424dadc-8a16-47e0-9c02-996ff3dc8a0e" />
  
### 3. Ordenación
3.1 Ordenación por Fusión (Merge Sort)
Divide la lista en mitades recursivamente.

Fusiona las sublistas ordenadas.

Complejidad: Θ(n log n).

### 3.2 Ordenación Rápida (Quicksort)
Selecciona un pivote.

Divide la lista en sublistas menores y mayores al pivote.

Aplica recursión a cada sublista.

En el mejor y caso promedio: O(n log n).

En el peor caso: O(n²).

Ambos algoritmos son analizados mediante diagramas, trazas y ejercicios de codificación.
  
<img width="505" height="260" alt="image" src="https://github.com/user-attachments/assets/a6c80e1d-4a5f-4b92-8052-eb3b32bf4aa6" />
  
### 4. Búsqueda de la Mediana
Se presenta el problema de encontrar la mediana de un conjunto de datos en tiempo eficiente, como parte de la estrategia de dividir y conquistar. Se analiza su aplicación a algoritmos de selección óptimos.

### 5. Multiplicación de Matrices
Se describe el algoritmo clásico de multiplicación de matrices con complejidad O(n³), y se introduce el algoritmo de Strassen para mejorar la eficiencia:

Reduce la cantidad de multiplicaciones necesarias.

Aplica técnicas de divide y vencerás para combinar submatrices.
  
<img width="403" height="139" alt="image" src="https://github.com/user-attachments/assets/aaeeccea-d338-43b1-b4ec-2ce6c53e9e4a" />
  
### 6. Exponenciación
Aplicación del paradigma divide y vencerás al problema de calcular potencias de manera eficiente. Se muestra cómo reducir el número de multiplicaciones mediante exponenciación binaria:

Exponenciación rápida con complejidad O(log n).
# JAVA TALLERES
```java
public class MergeSort {

    // Método principal que ordena el arreglo
    public static void mergeSort(int[] arr, int left, int right) {
        if (left < right) {
            int middle = (left + right) / 2;

            // Ordena la mitad izquierda
            mergeSort(arr, left, middle);
            // Ordena la mitad derecha
            mergeSort(arr, middle + 1, right);

            // Combina ambas mitades
            merge(arr, left, middle, right);
        }
    }

    // Combina dos subarreglos ordenados
    private static void merge(int[] arr, int left, int middle, int right) {
        int n1 = middle - left + 1;
        int n2 = right - middle;

        // Arreglos temporales
        int[] L = new int[n1];
        int[] R = new int[n2];

        // Copia los datos a los arreglos temporales
        for (int i = 0; i < n1; i++)
            L[i] = arr[left + i];
        for (int j = 0; j < n2; j++)
            R[j] = arr[middle + 1 + j];

        // Mezcla los arreglos temporales en el original
        int i = 0, j = 0, k = left;
        while (i < n1 && j < n2) {
            arr[k++] = (L[i] <= R[j]) ? L[i++] : R[j++];
        }

        // Copia los elementos restantes
        while (i < n1) arr[k++] = L[i++];
        while (j < n2) arr[k++] = R[j++];
    }

    // Ejemplo de uso
    public static void main(String[] args) {
        int[] arr = {54, 26, 93, 17, 77, 31, 44, 55, 20};
        mergeSort(arr, 0, arr.length - 1);

        for (int n : arr) {
            System.out.print(n + " ");
        }
    }
}

```
# QUICKSORT

```java
public class QuickSort {

    // Método principal de ordenación
    public static void quickSort(int[] arr, int low, int high) {
        if (low < high) {
            // Encuentra la posición del pivote
            int pi = partition(arr, low, high);

            // Ordena elementos antes y después del pivote
            quickSort(arr, low, pi - 1);
            quickSort(arr, pi + 1, high);
        }
    }

    // Método para particionar el arreglo
    private static int partition(int[] arr, int low, int high) {
        int pivot = arr[high]; // Usamos el último elemento como pivote
        int i = low - 1; // Índice del menor elemento

        for (int j = low; j < high; j++) {
            if (arr[j] <= pivot) {
                i++;
                // Intercambia arr[i] y arr[j]
                int temp = arr[i];
                arr[i] = arr[j];
                arr[j] = temp;
            }
        }

        // Coloca el pivote en su posición correcta
        int temp = arr[i + 1];
        arr[i + 1] = arr[high];
        arr[high] = temp;

        return i + 1;
    }

    // Ejemplo de uso
    public static void main(String[] args) {
        int[] arr = {6, 2, 3, 8, 11, 9, 1, 10, 5, 7, 5, 4, 12};
        quickSort(arr, 0, arr.length - 1);

        for (int n : arr) {
            System.out.print(n + " ");
        }
    }
}

```