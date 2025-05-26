## INDICE
- [Notaciones](#notaciones)  
- [TALLER CLASE](#taller-clase)  
- [Practica Excel ](#practica-excel)  
---
## RESUMEN INFOGRAFIA  
![ChatGPT Image 25 may 2025, 11_42_23 p m](https://github.com/user-attachments/assets/80771eb5-90d9-46c0-b8ac-a0cc1eca5dbc)  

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
https://github.com/user-attachments/assets/3cc57c41-b55e-4eed-a012-0b3dd1550100  
![image](https://github.com/user-attachments/assets/4352c40e-d150-4f53-a60c-bf837b7a10ce)   
## TALLER CLASE  
![WhatsApp Image 2025-05-25 at 23 27 04](https://github.com/user-attachments/assets/7a628c80-7316-46f9-9dc4-226ff828a3e7)
##  Notación para el "orden de"  
La notación asintótica se utiliza para describir el comportamiento de una función cuando el tamaño de la entrada tiende a infinito. Es especialmente útil en análisis de algoritmos para comparar su eficiencia.  

La notación más común es la "O grande" (Big-O), que describe un límite superior para el crecimiento de una función.  
Por ejemplo:  
f(n) = 3n² + 2n + 1 → O(n²), ya que para valores grandes de n, el término dominante es n².  

## Notación Omega (Ω)  
La notación Omega (Ω) describe un límite inferior del crecimiento de una función.  
Esto significa que el algoritmo tarda al menos cierto tiempo, sin importar el caso.  

Ejemplo:  
f(n) = 2n + 5 → Ω(n), ya que no puede crecer más lento que n.  

## Notación Theta (Θ)  
La notación Theta (Θ) describe un crecimiento ajustado tanto superior como inferior.  
Es decir, el algoritmo tiene exactamente ese comportamiento en el caso promedio.  

Ejemplo:  
f(n) = 5n + 3 → Θ(n), porque crece proporcionalmente a n.  

## Notación asintótica condicional    
En algunos casos, los algoritmos tienen diferentes complejidades dependiendo de ciertas condiciones.  
Esto se puede expresar como:  
  
Mejor caso → Ω(n)  

Peor caso → O(n²)  

Caso promedio → Θ(n log n)  

Este tipo de análisis es útil para algoritmos como QuickSort, donde la eficiencia depende de cómo se elija el pivote.  
## Practica Excel    
https://docs.google.com/spreadsheets/d/1DTF36jCmSpZDtngCCGA9OWBgHrHOUe-OWxGIfEJq2TQ/edit?usp=sharing  
