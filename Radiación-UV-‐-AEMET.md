# Radiación UV - AEMET

Para obtener el índice UV utilizamos la predicción que proporciona AEMET.

## Fuente

Los datos se obtienen de la predicción de radiación ultravioleta de AEMET:

https://www.aemet.es/es/eltiempo/prediccion/radiacionuv?w=0&datos=det

## Formato

AEMET permite obtener estos datos en formato CSV.

Antes de los valores aparecen también dos datos que nos interesan: cuándo se ha elaborado la predicción y la fecha y hora de validez.

Después aparecen la ciudad y el valor del índice UV correspondiente.

## Datos que necesitamos

De esta fuente necesitamos:

- Fecha y hora de elaboración.
- Fecha y hora de validez.
- Ciudad.
- Indice UV.

## Ejemplo

Un ejemplo real del formato proporcionado por AEMET es:

```text
"Predicción de Índice de radiación UV máximo en condiciones de cielo despejado para el día 29 Octubre"
Elaborado: jueves, 29 octubre 2026 a las 02:52
Validez: jueves, 29 octubre 2026 a las 12:00

"Ciudad","Radiación UV"
"Alacant/Alicante","3"
"Albacete","3"
"Almería","3"
"Arrecife","5"
```

A partir de la cabecera `"Ciudad","Radiación UV"` los datos siguen una estructura CSV.

## Índice UV

El valor que proporciona AEMET corresponde al índice de radiación UV máximo previsto en condiciones de cielo despejado para ese día.

El índice UV no tiene unidad.

## Interpretación del índice UV

Aunque el índice UV no tiene unidad, sus valores se pueden interpretar por niveles de riesgo:

- 0-2: bajo
- 3-5: moderado
- 6-7: alto
- 8-10: muy alto
- 11 o más: extremo

Para nuestro modelo consideramos que un valor negativo no tendría sentido. No fijamos un máximo propio, ya que la fuente no establece uno.

## Elaboración y validez

La fuente incluye por separado la fecha y hora de elaboración y la fecha y hora de validez de la predicción.

Por ahora conservamos ambos datos tal y como aparecen en la fuente. La forma exacta de interpretar la validez dentro del proyecto todavía se está revisando en los issues relacionados.