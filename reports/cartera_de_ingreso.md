# Cartera de ingreso

Lo que compra hoy el que entra, al cierre del 30-12-2026.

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
| ILC | ILC | 34 | $ 26.800 | $ 911.200 | $ 26.300 | 91 días | por ranking, sin fecha | $ 3.253 · 0,36% |
| ECL | ECL | 473 | $ 1.980 | $ 936.493 | $ 1.007 | 183 días | por ranking, sin fecha | $ 3.343 · 0,36% |
| ITAUCL | ITAUCL | 38 | $ 24.449 | $ 929.062 | $ 8.438 | 306 días | por ranking, sin fecha | $ 3.317 · 0,36% |
| BCI | BCI | 15 | $ 62.349 | $ 935.235 | $ 2.265 | 30 días | por ranking, sin fecha | $ 3.339 · 0,36% |
| ENELCHILE | ENELCHILE | 11.200 | $ 84 | $ 937.440 | $ 60 | 30 días | por ranking, sin fecha | $ 3.347 · 0,36% |
| ANDINA-B | ANDINA-B | 192 | $ 4.880 | $ 936.960 | $ 540 | 121 días | por ranking, sin fecha | $ 3.345 · 0,36% |
| CHILE | CHILE | 4.942 | $ 190 | $ 937.497 | $ 3 | 183 días | por ranking, sin fecha | $ 3.347 · 0,36% |
| VAPORES | VAPORES | 19.329 | $ 48 | $ 937.456 | $ 44 | 91 días | por ranking, sin fecha | $ 3.347 · 0,36% |

Residuo de esta pieza: **$ 38.656**, que queda en su caja.

## Gamma-6

| acción | símbolo a operar | unidades | precio teórico | a gastar | residuo | en cartera hace | próxima salida | costo ida y vuelta |
|---|---|---:|---:|---:|---:|---:|---|---:|
| TGT | TGTCL.SN | 7 | $ 162.415 | $ 1.136.902 | $ 113.098 | 152 días | por ranking, sin fecha | $ 4.059 · 0,36% |
| V | VCL.SN | 2 | $ 454.312 | $ 908.624 | $ 341.376 | 30 días | por ranking, sin fecha | $ 3.244 · 0,36% |
| WMT | WALMARTCL.SN | 9 | $ 126.417 | $ 1.137.753 | $ 112.247 | 30 días | por ranking, sin fecha | $ 4.062 · 0,36% |
| CVX | CVXCL.SN | 5 | $ 218.508 | $ 1.092.538 | $ 157.462 | 91 días | por ranking, sin fecha | $ 3.900 · 0,36% |
| DIS | DISCL.SN | 9 | $ 138.269 | $ 1.244.423 | $ 5.577 | 30 días | por ranking, sin fecha | $ 4.443 · 0,36% |
| KO | KOCL.SN | 12 | $ 96.489 | $ 1.157.869 | $ 92.131 | 30 días | por ranking, sin fecha | $ 4.134 · 0,36% |

Residuo de esta pieza: **$ 821.890**, que queda en su caja.

## Oro

| acción | símbolo a operar | unidades | precio teórico | a gastar | residuo | en cartera hace | próxima salida | costo ida y vuelta |
|---|---|---:|---:|---:|---:|---:|---|---:|
| IAU | IAUCL.SN | 73 | $ 67.771 | $ 4.947.284 | $ 52.716 | 363 días | posición permanente | $ 17.662 · 0,36% |

Residuo de esta pieza: **$ 52.716**, que queda en su caja.

## Lo que va a cobrar la corredora el primer día

Comprar las 15 posiciones cuesta **$ 34.070** en comisiones.

| pieza | se invierte | comisión | tarifa |
|---|---:|---:|---|
| Delta-12 | $ 7.461.344 | $ 13.318 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |
| Gamma-6 | $ 6.678.110 | $ 11.920 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |
| Oro | $ 4.947.284 | $ 8.831 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |

**Ninguna posición paga el mínimo**: todas superan el umbral de $ 560.218, bajo el cual el mínimo sale más caro que el porcentual.

**La tarifa es la misma para las tres piezas**, acción chilena o CDV. El sistema supuso
durante meses un 0,1% para los CDV, y una pantalla de orden real de IAUCL lo desmintió
al peso: $612.000 de valor, $1.092,42 de comisión, que es 0,1785% exacto.

**Ojo con una cuenta fácil de hacer mal:** no es el 0,1785% de los $20 millones, porque
la base no son $20 millones. El redondeo a unidades enteras deja $ 913.263 sin
invertir, y sobre lo que sí se invierte la cuenta da exacta.

Este número es lo primero que se puede contrastar contra la boleta de la corredora, y
es la mejor validación del modelo de costo que hay: si Trii cobra otra cosa, el modelo
está mal y hay que corregirlo antes de que la diferencia se acumule.

## El residuo del redondeo

Las acciones se transan por **unidades enteras, hacia abajo, residuo a la caja de la pieza**. De $ 20.000.000 de referencia se gastan $ 19.086.737 y quedan **$ 913.263** en caja, un 4,6%.

**Los pesos efectivos del primer día no van a calzar con los de referencia, y eso
es esperado, no un error.** Cuanto más caro el instrumento, mayor el residuo: una
posición donde caben cinco unidades deja mucho más suelto que una donde caben
veinte mil.

Para los CDV estadounidenses **hay que confirmar con la corredora si admiten
fracciones o tienen lote mínimo**. Es una pregunta para Trii, no un cálculo, y
aquí vale plata: es donde se concentra el residuo.

