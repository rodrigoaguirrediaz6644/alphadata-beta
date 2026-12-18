# Cartera de ingreso

Lo que compra hoy el que entra, al cierre del 17-12-2026.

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
| ILC | ILC | 35 | $ 26.454 | $ 925.890 | $ 11.610 | 78 días | por ranking, sin fecha | $ 3.305 · 0,36% |
| ECL | ECL | 436 | $ 2.150 | $ 937.400 | $ 100 | 170 días | por ranking, sin fecha | $ 3.347 · 0,36% |
| ITAUCL | ITAUCL | 39 | $ 23.891 | $ 931.749 | $ 5.751 | 293 días | por ranking, sin fecha | $ 3.326 · 0,36% |
| BCI | BCI | 15 | $ 60.910 | $ 913.650 | $ 23.850 | 17 días | por ranking, sin fecha | $ 3.262 · 0,36% |
| ENELCHILE | ENELCHILE | 10.869 | $ 86 | $ 937.451 | $ 49 | 17 días | por ranking, sin fecha | $ 3.347 · 0,36% |
| ANDINA-B | ANDINA-B | 195 | $ 4.786 | $ 933.368 | $ 4.132 | 108 días | por ranking, sin fecha | $ 3.332 · 0,36% |
| CHILE | CHILE | 4.921 | $ 191 | $ 937.500 | $ 0 | 170 días | por ranking, sin fecha | $ 3.347 · 0,36% |
| VAPORES | VAPORES | 19.687 | $ 48 | $ 937.495 | $ 5 | 78 días | por ranking, sin fecha | $ 3.347 · 0,36% |

Residuo de esta pieza: **$ 45.498**, que queda en su caja.

## Gamma-6

| acción | símbolo a operar | unidades | precio teórico | a gastar | residuo | en cartera hace | próxima salida | costo ida y vuelta |
|---|---|---:|---:|---:|---:|---:|---|---:|
| TGT | TGTCL.SN | 7 | $ 165.594 | $ 1.159.157 | $ 90.843 | 139 días | por ranking, sin fecha | $ 4.138 · 0,36% |
| V | VCL.SN | 2 | $ 429.880 | $ 859.760 | $ 390.240 | 17 días | por ranking, sin fecha | $ 3.069 · 0,36% |
| WMT | WALMARTCL.SN | 10 | $ 121.889 | $ 1.218.894 | $ 31.106 | 17 días | por ranking, sin fecha | $ 4.351 · 0,36% |
| CVX | CVXCL.SN | 6 | $ 199.638 | $ 1.197.828 | $ 52.172 | 78 días | por ranking, sin fecha | $ 4.276 · 0,36% |
| DIS | DISCL.SN | 9 | $ 128.231 | $ 1.154.083 | $ 95.917 | 17 días | por ranking, sin fecha | $ 4.120 · 0,36% |
| KO | KOCL.SN | 13 | $ 94.157 | $ 1.224.038 | $ 25.962 | 17 días | por ranking, sin fecha | $ 4.370 · 0,36% |

Residuo de esta pieza: **$ 686.240**, que queda en su caja.

## Oro

| acción | símbolo a operar | unidades | precio teórico | a gastar | residuo | en cartera hace | próxima salida | costo ida y vuelta |
|---|---|---:|---:|---:|---:|---:|---|---:|
| IAU | IAUCL.SN | 70 | $ 70.595 | $ 4.941.634 | $ 58.366 | 350 días | posición permanente | $ 17.642 · 0,36% |

Residuo de esta pieza: **$ 58.366**, que queda en su caja.

## Lo que va a cobrar la corredora el primer día

Comprar las 15 posiciones cuesta **$ 34.290** en comisiones.

| pieza | se invierte | comisión | tarifa |
|---|---:|---:|---|
| Delta-12 | $ 7.454.502 | $ 13.306 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |
| Gamma-6 | $ 6.813.760 | $ 12.163 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |
| Oro | $ 4.941.634 | $ 8.821 | 0,15% + IVA = 0,1785%, con mínimo de $999,99 |

**Ninguna posición paga el mínimo**: todas superan el umbral de $ 560.218, bajo el cual el mínimo sale más caro que el porcentual.

**La tarifa es la misma para las tres piezas**, acción chilena o CDV. El sistema supuso
durante meses un 0,1% para los CDV, y una pantalla de orden real de IAUCL lo desmintió
al peso: $612.000 de valor, $1.092,42 de comisión, que es 0,1785% exacto.

**Ojo con una cuenta fácil de hacer mal:** no es el 0,1785% de los $20 millones, porque
la base no son $20 millones. El redondeo a unidades enteras deja $ 790.104 sin
invertir, y sobre lo que sí se invierte la cuenta da exacta.

Este número es lo primero que se puede contrastar contra la boleta de la corredora, y
es la mejor validación del modelo de costo que hay: si Trii cobra otra cosa, el modelo
está mal y hay que corregirlo antes de que la diferencia se acumule.

## El residuo del redondeo

Las acciones se transan por **unidades enteras, hacia abajo, residuo a la caja de la pieza**. De $ 20.000.000 de referencia se gastan $ 19.209.896 y quedan **$ 790.104** en caja, un 4,0%.

**Los pesos efectivos del primer día no van a calzar con los de referencia, y eso
es esperado, no un error.** Cuanto más caro el instrumento, mayor el residuo: una
posición donde caben cinco unidades deja mucho más suelto que una donde caben
veinte mil.

Para los CDV estadounidenses **hay que confirmar con la corredora si admiten
fracciones o tienen lote mínimo**. Es una pregunta para Trii, no un cálculo, y
aquí vale plata: es donde se concentra el residuo.

