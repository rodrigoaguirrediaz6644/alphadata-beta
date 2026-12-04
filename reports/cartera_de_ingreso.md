# Cartera de ingreso

Lo que compra hoy el que entra, al cierre del 03-12-2026.

Se compra **la cartera vigente completa**, sin mirar si cada posición va
arriba o abajo del precio de entrada del modelo y sin saltarse las que
parezcan próximas a venderse. Las columnas de abajo son **información, no
un filtro**: ver `GUIA_INGRESO.md` para por qué.

## Órdenes a mercado, y el precio teórico es para después

**Las órdenes van a mercado, no con precio límite.** La pantalla de la
corredora muestra el último negocio, que puede ser de hace semanas: el día de
la primera compra IAUCL exhibió $76.500 durante toda la jornada —cierre
anterior, máximo, mínimo y último, los cuatro iguales, volumen cero— y llenó a
**$77.300**. Trii no llena al precio exhibido: cotiza fresco al ejecutar. Poner
un límite contra un precio rancio sólo agrega el riesgo de no llenar.

**El precio teórico de la tabla es para contrastar después, no para poner un
límite.** Es el subyacente en dólares por el tipo de cambio. Después de operar,
anotar en `data/operaciones_reales.csv` el precio de llenado de cada posición:
**si alguna se sale de ~1%, ahí sí hay algo que mirar.**

**Con una trampa que ya apareció en la primera orden.** El contraste va contra el
teórico **del día en que se ejecutó**, no contra el de esta tabla. El llenado de
IAUCL a $77.300 el 22-09 queda 1,98% bajo el teórico de esta guía, que es del
21-09 y se calculó con un cierre del subyacente de dos ruedas antes. Contra el
teórico del 22-09 la diferencia es 0,05%. **Si se contrasta contra la columna
impresa, la guardia va a sonar sola cada vez que el almacén venga un par de
ruedas atrasado.**

Para referencia de lo que es normal: en la orden del 22-09 el tipo de cambio
implícito en el precio pagado fue 946,49 contra los 947,57 que ofrecía la
pantalla de conversión de Trii el mismo día. **Difieren en 0,11%.**

## Delta-12

| acción | símbolo a operar | unidades | precio teórico | a gastar | residuo | en cartera hace | próxima salida | costo ida y vuelta |
|---|---|---:|---:|---:|---:|---:|---|---:|
| ILC | ILC | 37 | $ 25.300 | $ 936.100 | $ 1.400 | 64 días | por ranking, sin fecha | $ 3.342 · 0,36% |
| ECL | ECL | 451 | $ 2.075 | $ 935.825 | $ 1.675 | 156 días | por ranking, sin fecha | $ 3.341 · 0,36% |
| ITAUCL | ITAUCL | 40 | $ 23.264 | $ 930.560 | $ 6.940 | 279 días | por ranking, sin fecha | $ 3.322 · 0,36% |
| BCI | BCI | 15 | $ 61.694 | $ 925.410 | $ 12.090 | 3 días | por ranking, sin fecha | $ 3.304 · 0,36% |
| ENELCHILE | ENELCHILE | 10.838 | $ 86 | $ 937.487 | $ 13 | 3 días | por ranking, sin fecha | $ 3.347 · 0,36% |
| ANDINA-B | ANDINA-B | 188 | $ 4.972 | $ 934.736 | $ 2.764 | 94 días | por ranking, sin fecha | $ 3.337 · 0,36% |
| CHILE | CHILE | 4.896 | $ 191 | $ 937.339 | $ 161 | 156 días | por ranking, sin fecha | $ 3.346 · 0,36% |
| VAPORES | VAPORES | 19.012 | $ 49 | $ 937.482 | $ 18 | 64 días | por ranking, sin fecha | $ 3.347 · 0,36% |

Residuo de esta pieza: **$ 25.061**, que queda en su caja.

## Gamma-6

| acción | símbolo a operar | unidades | precio teórico | a gastar | residuo | en cartera hace | próxima salida | costo ida y vuelta |
|---|---|---:|---:|---:|---:|---:|---|---:|
| TGT | TGTCL.SN | 6 | $ 179.703 | $ 1.078.218 | $ 171.782 | 125 días | por ranking, sin fecha | $ 3.849 · 0,36% |
| V | VCL.SN | 2 | $ 439.509 | $ 879.018 | $ 370.982 | 3 días | por ranking, sin fecha | $ 3.138 · 0,36% |
| WMT | WALMARTCL.SN | 9 | $ 128.728 | $ 1.158.556 | $ 91.444 | 3 días | por ranking, sin fecha | $ 4.136 · 0,36% |
| CVX | CVXCL.SN | 5 | $ 216.859 | $ 1.084.295 | $ 165.705 | 64 días | por ranking, sin fecha | $ 3.871 · 0,36% |
| DIS | DISCL.SN | 9 | $ 132.722 | $ 1.194.496 | $ 55.504 | 3 días | por ranking, sin fecha | $ 4.264 · 0,36% |
| KO | KOCL.SN | 12 | $ 96.873 | $ 1.162.478 | $ 87.522 | 3 días | por ranking, sin fecha | $ 4.150 · 0,36% |

Residuo de esta pieza: **$ 942.939**, que queda en su caja.

## Oro

| acción | símbolo a operar | unidades | precio teórico | a gastar | residuo | en cartera hace | próxima salida | costo ida y vuelta |
|---|---|---:|---:|---:|---:|---:|---|---:|
| IAU | IAUCL.SN | 69 | $ 71.779 | $ 4.952.756 | $ 47.244 | 336 días | posición permanente | $ 17.681 · 0,36% |

Residuo de esta pieza: **$ 47.244**, que queda en su caja.

## Lo que va a cobrar la corredora el primer día

Comprar las 15 posiciones cuesta **$ 33.888** en comisiones.

| pieza | se invierte | comisión | tarifa |
|---|---:|---:|---|
| Delta-12 | $ 7.474.939 | $ 13.343 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |
| Gamma-6 | $ 6.557.061 | $ 11.704 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |
| Oro | $ 4.952.756 | $ 8.841 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |

**Ninguna posición paga el mínimo**: todas superan el umbral de $ 560.218, bajo el cual el mínimo sale más caro que el porcentual.

**La tarifa es la misma para las tres piezas**, acción chilena o CDV. El sistema supuso
durante meses un 0,1% para los CDV, y una pantalla de orden real de IAUCL lo desmintió
al peso: $612.000 de valor, $1.092,42 de comisión, que es 0,1785% exacto.

**Ojo con una cuenta fácil de hacer mal:** no es el 0,1785% de los $20 millones, porque
la base no son $20 millones. El redondeo a unidades enteras deja $ 1.015.244 sin
invertir, y sobre lo que sí se invierte la cuenta da exacta.

Este número es lo primero que se puede contrastar contra la boleta de la corredora, y
es la mejor validación del modelo de costo que hay: si Trii cobra otra cosa, el modelo
está mal y hay que corregirlo antes de que la diferencia se acumule.

## El residuo del redondeo

Las acciones se transan por **unidades enteras, hacia abajo, residuo a la caja de la pieza**. De $ 20.000.000 de referencia se gastan $ 18.984.756 y quedan **$ 1.015.244** en caja, un 5,1%.

**Los pesos efectivos del primer día no van a calzar con los de referencia, y eso
es esperado, no un error.** Cuanto más caro el instrumento, mayor el residuo: una
posición donde caben cinco unidades deja mucho más suelto que una donde caben
veinte mil.

Para los CDV estadounidenses **hay que confirmar con la corredora si admiten
fracciones o tienen lote mínimo**. Es una pregunta para Trii, no un cálculo, y
aquí vale plata: es donde se concentra el residuo.

