# Análisis de Algoritmos  

## Índice  
- [¿Qué son los algoritmos?](#qué-son-los-algoritmos)  
- [Conceptos de algoritmia](#conceptos-de-algoritmia)  
- [Análisis Empírico ](#análisis-empírico)  
- [Análisis teórico de algoritmos](#análisis-teórico-de-algoritmos)
- [Ejercicio Java](#ejercicio-java)
- [Notaciones](#notaciones)  
- [TALLER CLASE](#taller-clase)  

---

## ¿Qué son los algoritmos?  
En resumidas palabras es un **PROCESO**, pero en un lenguaje técnico:  
Un Algoritmo es un conjunto de reglas para efectuar algún cálculo, bien sea a mano o, más frecuentemente, en una máquina.  

![image](https://github.com/user-attachments/assets/49ab0a44-641d-4176-956d-d6fd28010701)  

### EJEMPLO  
Un ejemplo cuando se necesita calcular una secuencia de números en orden creciente:  
![image](https://github.com/user-attachments/assets/c523828f-facc-4446-b3db-dc6a6cc53d5d)  
## ¿Qué es una instancia?  
Una instancia de un problema consiste en la entrada (que satisface las restricciones impuestas en el enunciado del problema) necesaria para calcular una solución al problema.  

---
## Conceptos de algoritmia  
La algoritmia estudia las propiedades de los algoritmos y nos ayuda a
elegir la solución más adecuada en cada situación.  
- En muchos casos, una buena elección ahorra tiempo y dinero.  
- En algunos casos, una buena elección marca la diferencia entre poder
resolver un problema y no poder hacerlo.  
Por ejemplo dentro de otros paises existen diferentes tipos de resolucion al momento de mulitplicar dos numeros enteros, en **Ecuador** las realizamos de la siguiente manera<br>
![image](https://github.com/user-attachments/assets/e180ba8d-0e23-45a2-9fde-12c7ef6be197)<br>
**Sin embargo en inglaterra:**<br>
![image](https://github.com/user-attachments/assets/17fc467c-5861-40c0-aa2d-2a4f5b9bbee6)<br>
### El proceso cambia mas el resultado es **el mismo **<br>
Ahora bajo este ejemplo podemos llegar a decir que para problemas baiscos pueden haber o crearse **MUCHAS SOLUCIONES**

---
## Análisis Empírico 
El análisis empírico evalúa el rendimiento de un algoritmo ejecutándolo en datos reales (en lugar de solo análisis teórico)
### Ejemplo
```java
public static long Suma(long n) {
    // Registra el tiempo de inicio en milisegundos
    long Inicio = System.currentTimeMillis();
    
    long Resultado = 0;
    for (long i = 1; i < n; i++) {
        Resultado += i; // Suma acumulativa
    }
    
    // Registra el tiempo de finalización y calcula la diferencia
    long Final = System.currentTimeMillis();
    long Total = Final - Inicio;
    
    // Imprime el tiempo de ejecución en milisegundos
    System.out.println("Tiempo: " + Total + " ms");
    
    return Resultado;
}
```

### Explicación:
1. **Medición de Tiempo**:  
   - Usa `System.currentTimeMillis()` para medir el tiempo antes y después del bucle.  
   - La diferencia (`Final - Inicio`) da el tiempo total en milisegundos.

2. **Lógica de Suma**:  
   - Suma todos los números desde `1` hasta `n-1` (por la condición `i < n`).  
   - Ejemplo: Si `n = 5`, suma `1 + 2 + 3 + 4 = 10`.

3. **Salida**:  
   - Imprime el tiempo de ejecución en la consola.  
   - Retorna el resultado de la suma.  

Ahora que conocemos que es el análisis empírico mencionare algunas desventajas del mismo  
• Desventajas:  
✦ Es necesario implementar el algoritmo  
✦ Los resultados pueden no ser indicativos para otras entradas  
✦ Se requiere del mismo entorno para comparar dos algoritmos
---
## Análisis teórico de algoritmos
Evaluar matemáticamente el rendimiento de algoritmos (tiempo/espacio) en función del tamaño de entrada (
n
n).  

Métricas clave:  

Tiempo de ejecución (
T
(
n
)
T(n)): Número de operaciones primitivas.  

Principio de invariancia: Implementaciones distintas difieren solo por una constante multiplicativa.  
### Tipos de análisis  

**Caso peor:** Máximo tiempo posible (ej: ordenar un arreglo en orden inverso).  

**Caso mejor:** Mínimo tiempo (ej: arreglo ya ordenado).  

**Caso promedio:** Tiempo esperado para entradas aleatorias.  
Demostraciones matemáticas

**Por contradicción:** Ejemplo: demostración de infinitud de números primos (Euclides).

**Por inducción:** Ejemplo:  
![image](https://github.com/user-attachments/assets/41555d64-a466-43d4-bd05-98c4170e0fd2)
## EJERCICIO EN PYTHON
```java
# Suma de 1 a n (Gauss)
def suma_gauss(n):
    return n * (n + 1) // 2  # O(1)
```
---
## Ejercicio Java  
![image](https://github.com/user-attachments/assets/a18713b0-b09b-4fc4-985b-45a2ee479061)  

```java
public class MergeAlgorithm {

    public static void merge(int[] A, int p, int q, int r) {
        // Tamaños de los subarreglos izquierdo y derecho
        int nL = q - p + 1; // Longitud de A[p:q]
        int nR = r - q;      // Longitud de A[q+1:r]

        // Crear arreglos temporales L y R
        int[] L = new int[nL];
        int[] R = new int[nR];

        // Copiar datos a L[] y R[]
        for (int i = 0; i < nL; i++) {
            L[i] = A[p + i];
        }
        for (int j = 0; j < nR; j++) {
            R[j] = A[q + 1 + j];
        }

        // Índices para recorrer L, R y el arreglo principal A
        int i = 0, j = 0, k = p;

        // Fusionar L y R en A[p:r]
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

        // Copiar elementos restantes de L[] (si los hay)
        while (i < nL) {
            A[k] = L[i];
            i++;
            k++;
        }

        // Copiar elementos restantes de R[] (si los hay)
        while (j < nR) {
            A[k] = R[j];
            j++;
            k++;
        }
    }

    public static void main(String[] args) {
        // Ejemplo de uso
        int[] arr = {12, 11, 13, 5, 6, 7};
        int p = 0;                  // Índice inicial
        int r = arr.length - 1;     // Índice final
        int q = (p + r) / 2;        // Punto medio

        System.out.println("Arreglo original:");
        for (int num : arr) {
            System.out.print(num + " ");
        }

        // Llamar a merge
        merge(arr, p, q, r);

        System.out.println("\nArreglo después de MERGE:");
        for (int num : arr) {
            System.out.print(num + " ");
        }
    }
}
```
---
## Notaciones
---
# Notacion Asintotica  
La notación asintótica describe cómo crece el tiempo o espacio que usa un algoritmo según el tamaño de la entrada, usando símbolos como O (peor caso), Ω (mejor caso) y Θ (caso promedio o exacto).
Sirve para comparar la eficiencia de algoritmos al aumentar los datos.  

### DEPENDE DE:  
La velocidad (pc)  

El lenguaje de programación, copilador, etc.  

### TIEMPO DE EJECUCIÓN.  
¿Cuánto tiempo se tarda el algoritmo en terminos de uso de entrada?  

¿Qué tan rápido crece una función con el tamaño de su entrada? (tasa de crecimiento)  
### EJEMPLO VISTO EN CLASE    
![image](https://github.com/user-attachments/assets/3cc57c41-b55e-4eed-a012-0b3dd1550100)  
![image](https://github.com/user-attachments/assets/4352c40e-d150-4f53-a60c-bf837b7a10ce)   
## TALLER CLASE  
![WhatsApp Image 2025-05-25 at 23 27 04](https://github.com/user-attachments/assets/7a628c80-7316-46f9-9dc4-226ff828a3e7)

