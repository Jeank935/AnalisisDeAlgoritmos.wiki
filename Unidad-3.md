<html>
<body>
<!--StartFragment--><div class="md-code-block md-code-block-dark" style="--ds-md-code-block-border-color: var(--dsr-bg,transparent); --ds-md-code-block-banner-wrap-background-color: #292a2d; --ds-md-code-banner-background-color: #404045; color: rgb(255, 255, 255); background: rgb(33, 35, 39); --ds-md-code-block-border-radius: 12px; --ds-md-code-block-font-size: calc(var(--ds-md-zoom)*var(--ds-font-size-xsp)); border-radius: var(--ds-md-code-block-border-radius); font-size: var(--ds-md-code-block-font-size); line-height: calc(var(--ds-md-code-block-font-size)*1.6); margin-bottom: calc(var(--ds-md-zoom)*10px); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><pre style="margin: 0px !important; font-family: var(--ds-font-family-code); overflow: auto; padding: calc(var(--ds-md-zoom)*8px)calc(var(--ds-md-zoom)*12px); white-space: pre-wrap; word-break: break-all;"><span class="token title important" style="color: rgb(205, 102, 96); font-weight: 700;"><span class="token punctuation" style="color: rgb(227, 234, 242);">#</span> Análisis de Complejidad Algorítmica (n=5)</span>

<span class="token title important" style="color: rgb(205, 102, 96); font-weight: 700;"><span class="token punctuation" style="color: rgb(227, 234, 242);">##</span> Procedimiento `misterio`</span>

<span class="token title important" style="color: rgb(205, 102, 96); font-weight: 700;"><span class="token punctuation" style="color: rgb(227, 234, 242);">###</span> Código</span>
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
end</pre></div><h3 style="font-weight: var(--ds-font-weight-strong); font-size: calc(var(--ds-md-zoom)*16px); line-height: 1.5; margin: calc(var(--ds-md-zoom)*16px)0 calc(var(--ds-md-zoom)*12px)0; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Prueba de Escritorio (n=5)</h3><div class="markdown-table-wrapper" style="overflow-x: auto; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-size: 16.002px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">
i | j | k (iteraciones) | Incremento de contador | Total parcial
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

</div><!--EndFragment-->
</body>
</html>