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
# Identificación de la Recurrencia
# La secuencia de Fibonacci se define mediante la siguiente relación de recurrencia:

### 𝐹
### (
### 𝑛
### )
### =
### 𝐹
### (
### 𝑛
### −
### 1
### )
### +
### 𝐹
### (
### 𝑛
### −
### 2
### )
# F(n)=F(n−1)+F(n−2)
# con condiciones iniciales:

### 𝐹
### (
### 0
### )
### =
### 0
### ,
### 𝐹
### (
### 1
### )
### =
### 1
# F(0)=0,F(1)=1
# 📐 Ecuación General (Fórmula Cerrada)
# La ecuación general para la sucesión de Fibonacci se obtiene resolviendo la recurrencia mediante técnicas algebraicas:

### 𝐹
### (
### 𝑛
### )
### =
### 𝜑
### 𝑛
### −
### 𝜓
### 𝑛
### 5
### F(n)= 
### 5
### ​
###  
### φ 
### n
###  −ψ 
### n
###  
### ​
###  
# donde:

### 𝜑
### =
### 1
### +
### 5
### 2
### φ= 
### 2
### 1+ 
### 5
### ​
###  
### ​
###   (número áureo)

### 𝜓
### =
### 1
### −
### 5
### 2
### ψ= 
### 2
### 1− 
### 5
​
 
​
 

# 📎 Demostración por Inducción
# Queremos demostrar que:

𝐹
(
𝑛
)
=
𝜑
𝑛
−
𝜓
𝑛
5
F(n)= 
5
​
 
φ 
n
 −ψ 
n
 
​

# Base de la inducción:
# Para 
𝑛
=
0
n=0:

𝐹
(
0
)
=
𝜑
0
−
𝜓
0
5
=
1
−
1
5
=
0
F(0)= 
5
​
 
φ 
0
 −ψ 
0
 
​
 = 
5
​
 
1−1
​
 =0
# Para 
# 𝑛
# =
# 1
# n=1:

𝐹
(
1
)
=
𝜑
1
−
𝜓
1
5
=
𝜑
−
𝜓
5
=
1
F(1)= 
5
​
 
φ 
1
 −ψ 
1
 
​
 = 
5
​
 
φ−ψ
​
 =1
# Ambas bases se cumplen.

# Paso inductivo:
# Supongamos que se cumple para 
𝑛
=
𝑘
n=k y 
𝑛
=
𝑘
−
1
n=k−1:

𝐹
(
𝑘
)
=
𝜑
𝑘
−
𝜓
𝑘
5
,
𝐹
(
𝑘
−
1
)
=
𝜑
𝑘
−
1
−
𝜓
𝑘
−
1
5
F(k)= 
5
​
 
φ 
k
 −ψ 
k
 
​
 ,F(k−1)= 
5
​
 
φ 
k−1
 −ψ 
k−1
 
​
 
# Entonces:

𝐹
(
𝑘
+
1
)
=
𝐹
(
𝑘
)
+
𝐹
(
𝑘
−
1
)
=
𝜑
𝑘
−
𝜓
𝑘
5
+
𝜑
𝑘
−
1
−
𝜓
𝑘
−
1
5
=
𝜑
𝑘
+
1
−
𝜓
𝑘
+
1
5
F(k+1)=F(k)+F(k−1)= 
5
​
 
φ 
k
 −ψ 
k
 
​
 + 
5
​
 
φ 
k−1
 −ψ 
k−1
 
​
 = 
5
​
 
φ 
k+1
 −ψ 
k+1
 
​
 
(se puede demostrar que 
𝜑
𝑘
+
1
=
𝜑
𝑘
+
𝜑
𝑘
−
1
φ 
k+1
 =φ 
k
 +φ 
k−1
  y análogamente para 
𝜓
ψ).

Por lo tanto, la fórmula se cumple para todo 
### 𝑛
### ≥
### 0
### n≥0.