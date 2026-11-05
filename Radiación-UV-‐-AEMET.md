# Radiación UV - AEMET

Para obtener el índice UV utilizamos la predicción que proporciona AEMET.

## Fuente

Los datos se obtienen de la predicción de radiación ultravioleta de AEMET:

https://www.aemet.es/es/eltiempo/prediccion/radiacionuv?w=0&datos=det

## Formato de los datos

AEMET permite descargar estos datos en formato CSV.

Antes de los valores aparecen dos datos importantes para nosotros:

- La fecha y hora en la que se ha elaborado la predicción.
- La fecha y hora de validez.

Después aparecen la ciudad y el valor del índice UV correspondiente.

## Datos que necesitamos

De esta fuente utilizamos:

- Fecha y hora de elaboración.
- Fecha y hora de validez.
- Ciudad.
- Índice UV.

## Ejemplo real

Un ejemplo del formato proporcionado por AEMET es:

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

El valor que proporciona AEMET corresponde al índice de radiación UV máximo previsto para ese día en condiciones de cielo despejado.

El índice UV no tiene unidad.

## Interpretación del índice UV

Los valores se pueden interpretar según distintos niveles de riesgo:

- 0-2: bajo.
- 3-5: moderado.
- 6-7: alto.
- 8-10: muy alto.
- 11 o más: extremo.

Para nuestro modelo, un valor negativo no tendría sentido. No fijamos un máximo propio porque la fuente no establece uno.

## Elaboración y validez

AEMET proporciona por separado la elaboración y la validez de la predicción.

`Elaborado` indica cuándo se ha generado la predicción.

`Validez` incluye una fecha y una hora completas. Por ejemplo:

```text
Elaborado: jueves, 29 octubre 2026 a las 02:52
Validez: jueves, 29 octubre 2026 a las 12:00
```

Por tanto, no podemos representar la validez únicamente mediante una hora, ya que perderíamos la fecha a la que corresponde la predicción.

Además, el valor publicado por AEMET es el índice UV máximo previsto para ese día, por lo que conservamos la fecha y la hora de validez completas tal y como aparecen en la fuente.

Esta información se representa en el modelo mediante `ValidezPrediccion`, que guarda el instante de validez completo.