# Análisis de Complejidad Algorítmica (n=5)

## Procedimiento `misterio`

### Código
```pascal
procedure misterio(n: integer)
var
    contador, i, j, k : integer
begin
    contador := 0
    for i := 1 to n-1 do
        for j := i+1 to n do
            for k := 1 to j do
                contador := contador + 1
end
```
<p class=MsoNormal><b>Prueba de Escritorio (n=5)<o:p></o:p></b></p>


i | j | k (iteraciones) | contador += | Total acumulado
-- | -- | -- | -- | --
1 | 2 | 1→2 | +2 | 2
1 | 3 | 1→3 | +3 | 5
1 | 4 | 1→4 | +4 | 9
1 | 5 | 1→5 | +5 | 14
2 | 3 | 1→3 | +3 | 17
2 | 4 | 1→4 | +4 | 21
2 | 5 | 1→5 | +5 | 26
3 | 4 | 1→4 | +4 | 30
3 | 5 | 1→5 | +5 | 35
4 | 5 | 1→5 | +5 | 40



<!--EndFragment-->
</body>

</html>  
```pascal
procedure prod_mat(n: integer)
var
    i, j, k: integer
begin
    for i := 1 to n do
        for j := 1 to n do begin
            C[i, j] := 0
            for k := 1 to n do
                C[i, j] := C[i, j] + A[i, k] * B[k, j]
        end
end
```