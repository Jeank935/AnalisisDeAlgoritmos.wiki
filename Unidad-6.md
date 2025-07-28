### 1. Tiempo Esperado
Mide el tiempo medio de ejecución de un algoritmo probabilista con una entrada fija.

Se basa en el promedio sobre todas las posibles elecciones aleatorias del algoritmo.

Se diferencia del tiempo promedio, que se calcula sobre todas las posibles entradas en un algoritmo determinista.

### 2. Algoritmos Numéricos
Usan números pseudoaleatorios generados por métodos deterministas con comportamiento estadístico similar al azar.

Generador lineal congruencial:

Fórmula: Xₙ₊₁ = (a * Xₙ + c) mod m

X₀: semilla inicial; a, c, m: constantes cuidadosamente elegidas.

### 3. Algoritmos de Monte Carlo
Pueden fallar con una pequeña probabilidad.

Repetir la ejecución puede aumentar la probabilidad de éxito.

Son más rápidos, pero no garantizan siempre la respuesta correcta.
  
<img width="315" height="160" alt="image" src="https://github.com/user-attachments/assets/3b6e3266-bd28-46b2-829e-8be655b96ca9" />
  

### 4. Problemas y Características
Aceptan errores o bucles si su probabilidad es baja.

Pueden dar resultados diferentes en distintas ejecuciones con los mismos datos.

Útiles cuando calcular la mejor decisión es muy costoso.

Comparados con algoritmos deterministas, son más flexibles, pero también más difíciles de analizar.  

# JAVA
## GeneradorPseudoaleatorio.java
```java
public class GeneradorPseudoaleatorio {
    // Parámetros del generador (puedes ajustar estos valores)
    private long a = 1664525;       // multiplicador
    private long c = 1013904223;    // incremento
    private long m = (long) Math.pow(2, 32); // módulo (2^32)
    private long semilla;

    public GeneradorPseudoaleatorio(long semilla) {
        this.semilla = semilla;
    }

    // Genera el siguiente número pseudoaleatorio
    public long siguiente() {
        semilla = (a * semilla + c) % m;
        return semilla;
    }

    // Genera número normalizado en [0,1)
    public double siguienteNormalizado() {
        return (double) siguiente() / m;
    }

    public static void main(String[] args) {
        GeneradorPseudoaleatorio generador = new GeneradorPseudoaleatorio(123456); // semilla

        // Generar 100 números normalizados
        double[] secuencia = new double[100];
        for (int i = 0; i < 100; i++) {
            secuencia[i] = generador.siguienteNormalizado();
        }

        // Mostrar los primeros 10 valores generados
        System.out.println("Primeros 10 valores generados:");
        for (int i = 0; i < 10; i++) {
            System.out.println(secuencia[i]);
        }
    }
}

```
