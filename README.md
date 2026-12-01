# Retenciones de Misiones

Conversor web para adaptar archivos TXT de retenciones de Misiones de 11 a 15 campos por registro.

## Cómo usarlo

1. Descargá [`conversor_retib_misiones.html`](conversor_retib_misiones.html) y abrilo en tu navegador.
2. Arrastrá el TXT original al recuadro o hacé clic para seleccionarlo.
3. Revisá la cantidad de registros procesados, cuántos tenían la columna 4 corregida y el total retenido.
4. Hacé clic en **Descargar TXT procesado** para guardar una copia con el sufijo `_corregido.txt`.

El conversor funciona localmente en el navegador y permite alternar entre modo claro y oscuro.

## Formato de salida

| Columna | Valor |
| --- | --- |
| 4 | `000000000000` |
| 12 | `1` |
| 13 | Fecha de la columna 6 |
| 14 | Correlativo de 14 dígitos que comienza en `00000000000000` |
| 15 | `0` |

Los campos se separan con comas y las líneas terminan con saltos de Windows (`CRLF`). El total retenido se calcula con los importes de la columna 9.
