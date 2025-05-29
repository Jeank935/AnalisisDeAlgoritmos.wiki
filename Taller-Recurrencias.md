# Codificar el algoritmo de Fibonacci  
### Identificar las recurrencias  
### Obtener la ecuación general  
### Demostrar
# CODIGO
```java
public class Fibonacci {

    // Método recursivo clásico
    public static int fibonacci(int n) {
        if (n <= 1) return n;
        return fibonacci(n - 1) + fibonacci(n - 2);
    }

    // Método iterativo eficiente
    public static int fibonacciIterativo(int n) {
        if (n <= 1) return n;
        int a = 0, b = 1;
        for (int i = 2; i <= n; i++) {
            int temp = a + b;
            a = b;
            b = temp;
        }
        return b;
    }

    public static void main(String[] args) {
        int n = 10; // Puedes cambiar este valor
        System.out.println("Fibonacci recursivo de " + n + ": " + fibonacci(n));
        System.out.println("Fibonacci iterativo de " + n + ": " + fibonacciIterativo(n));
    }
}

```