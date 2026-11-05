# Meteorología - AEMET

Para obtener los datos de temperatura y humedad utilizamos la predicción por municipios que proporciona AEMET.

## Fuente

Utilizamos el fichero XML correspondiente a Granada:

https://www.aemet.es/xml/municipios/localidad_18087.xml

El propio fichero indica que la información pertenece a AEMET y que puede utilizarse citándola como autora.

## Formato

Los datos vienen en formato XML.

Al principio del fichero aparece información general de la predicción, como la fecha y hora en la que se ha elaborado:

```xml
<elaborado>2026-11-05T07:29:08</elaborado>
<nombre>Granada</nombre>
<provincia>Granada</provincia>
```

Después, la predicción se divide por días:

```xml
<dia fecha="2026-11-05">
```

Dentro de cada día aparecen los distintos datos meteorológicos.

## Datos que necesitamos

Para Dermallorente nos interesan principalmente:

- temperatura;
- humedad relativa;
- fecha de la predicción;
- hora asociada al dato cuando AEMET la proporciona.

## Temperatura

La temperatura aparece dentro de la etiqueta `temperatura`.

AEMET indica la temperatura máxima, la mínima y, para los días más cercanos, también valores asociados a distintas horas.

Por ejemplo:

```xml
<temperatura>
    <maxima>20</maxima>
    <minima>9</minima>
    <dato hora="06">9</dato>
    <dato hora="12">19</dato>
    <dato hora="18">14</dato>
    <dato hora="24">11</dato>
</temperatura>
```

La temperatura se expresa en grados Celsius (ºC).

## Humedad relativa

La humedad aparece dentro de la etiqueta `humedad_relativa`.

Al igual que con la temperatura, para los días más cercanos AEMET proporciona un máximo, un mínimo y valores asociados a distintas horas.

Por ejemplo:

```xml
<humedad_relativa>
    <maxima>100</maxima>
    <minima>40</minima>
    <dato hora="06">100</dato>
    <dato hora="12">45</dato>
    <dato hora="18">60</dato>
    <dato hora="24">75</dato>
</humedad_relativa>
```

La humedad relativa se expresa en porcentaje (%).

## Información temporal

El XML no incluye un campo llamado `validez` como ocurre en la fuente del índice UV.

En este caso la información temporal viene indicada principalmente por:

- `elaborado`, que indica cuándo se generó la predicción;
- `dia fecha`, que indica a qué día corresponde;
- `dato hora`, cuando AEMET proporciona valores horarios.

Por ejemplo:

```xml
<dia fecha="2026-11-05">
...
<dato hora="12">19</dato>
```

Esto nos permite saber que ese valor corresponde al día 5 de noviembre de 2026 a las 12:00.

También hemos visto que no todos los días tienen el mismo nivel de detalle. Para los días más próximos aparecen valores por horas, mientras que en días posteriores pueden aparecer solamente el máximo y el mínimo diario.