# Cartera de ingreso

Lo que compra hoy el que entra, al cierre del 10-12-2026.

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
| ILC | ILC | 36 | $ 25.728 | $ 926.208 | $ 11.292 | 71 días | por ranking, sin fecha | $ 3.307 · 0,36% |
| ECL | ECL | 447 | $ 2.094 | $ 936.018 | $ 1.482 | 163 días | por ranking, sin fecha | $ 3.342 · 0,36% |
| ITAUCL | ITAUCL | 41 | $ 22.700 | $ 930.700 | $ 6.800 | 286 días | por ranking, sin fecha | $ 3.323 · 0,36% |
| BCI | BCI | 15 | $ 60.450 | $ 906.750 | $ 30.750 | 10 días | por ranking, sin fecha | $ 3.237 · 0,36% |
| ENELCHILE | ENELCHILE | 10.977 | $ 85 | $ 937.436 | $ 64 | 10 días | por ranking, sin fecha | $ 3.347 · 0,36% |
| ANDINA-B | ANDINA-B | 197 | $ 4.735 | $ 932.795 | $ 4.705 | 101 días | por ranking, sin fecha | $ 3.330 · 0,36% |
| CHILE | CHILE | 4.929 | $ 190 | $ 937.397 | $ 103 | 163 días | por ranking, sin fecha | $ 3.347 · 0,36% |
| VAPORES | VAPORES | 19.051 | $ 49 | $ 937.500 | $ 0 | 71 días | por ranking, sin fecha | $ 3.347 · 0,36% |

Residuo de esta pieza: **$ 55.196**, que queda en su caja.

## Gamma-6

| acción | símbolo a operar | unidades | precio teórico | a gastar | residuo | en cartera hace | próxima salida | costo ida y vuelta |
|---|---|---:|---:|---:|---:|---:|---|---:|
| TGT | TGTCL.SN | 7 | $ 168.745 | $ 1.181.216 | $ 68.784 | 132 días | por ranking, sin fecha | $ 4.217 · 0,36% |
| V | VCL.SN | 2 | $ 440.308 | $ 880.617 | $ 369.383 | 10 días | por ranking, sin fecha | $ 3.144 · 0,36% |
| WMT | WALMARTCL.SN | 9 | $ 127.456 | $ 1.147.107 | $ 102.893 | 10 días | por ranking, sin fecha | $ 4.095 · 0,36% |
| CVX | CVXCL.SN | 5 | $ 214.861 | $ 1.074.307 | $ 175.693 | 71 días | por ranking, sin fecha | $ 3.835 · 0,36% |
| DIS | DISCL.SN | 9 | $ 135.424 | $ 1.218.813 | $ 31.187 | 10 días | por ranking, sin fecha | $ 4.351 · 0,36% |
| KO | KOCL.SN | 12 | $ 97.346 | $ 1.168.156 | $ 81.844 | 10 días | por ranking, sin fecha | $ 4.170 · 0,36% |

Residuo de esta pieza: **$ 829.784**, que queda en su caja.

## Oro

| acción | símbolo a operar | unidades | precio teórico | a gastar | residuo | en cartera hace | próxima salida | costo ida y vuelta |
|---|---|---:|---:|---:|---:|---:|---|---:|
| IAU | IAUCL.SN | 70 | $ 70.928 | $ 4.964.988 | $ 35.012 | 343 días | posición permanente | $ 17.725 · 0,36% |

Residuo de esta pieza: **$ 35.012**, que queda en su caja.

## Lo que va a cobrar la corredora el primer día

Comprar las 15 posiciones cuesta **$ 34.058** en comisiones.

| pieza | se invierte | comisión | tarifa |
|---|---:|---:|---|
| Delta-12 | $ 7.444.804 | $ 13.289 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |
| Gamma-6 | $ 6.670.216 | $ 11.906 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |
| Oro | $ 4.964.988 | $ 8.863 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |

**Ninguna posición paga el mínimo**: todas superan el umbral de $ 560.218, bajo el cual el mínimo sale más caro que el porcentual.

**La tarifa es la misma para las tres piezas**, acción chilena o CDV. El sistema supuso
durante meses un 0,1% para los CDV, y una pantalla de orden real de IAUCL lo desmintió
al peso: $612.000 de valor, $1.092,42 de comisión, que es 0,1785% exacto.

**Ojo con una cuenta fácil de hacer mal:** no es el 0,1785% de los $20 millones, porque
la base no son $20 millones. El redondeo a unidades enteras deja $ 919.992 sin
invertir, y sobre lo que sí se invierte la cuenta da exacta.

Este número es lo primero que se puede contrastar contra la boleta de la corredora, y
es la mejor validación del modelo de costo que hay: si Trii cobra otra cosa, el modelo
está mal y hay que corregirlo antes de que la diferencia se acumule.

## El residuo del redondeo

Las acciones se transan por **unidades enteras, hacia abajo, residuo a la caja de la pieza**. De $ 20.000.000 de referencia se gastan $ 19.080.008 y quedan **$ 919.992** en caja, un 4,6%.

**Los pesos efectivos del primer día no van a calzar con los de referencia, y eso
es esperado, no un error.** Cuanto más caro el instrumento, mayor el residuo: una
posición donde caben cinco unidades deja mucho más suelto que una donde caben
veinte mil.

Para los CDV estadounidenses **hay que confirmar con la corredora si admiten
fracciones o tienen lote mínimo**. Es una pregunta para Trii, no un cálculo, y
aquí vale plata: es donde se concentra el residuo.

