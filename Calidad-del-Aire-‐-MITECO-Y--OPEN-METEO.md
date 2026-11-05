# Calidad del aire - MITECO y Open-Meteo

Para obtener los datos de calidad del aire utilizamos el Índice Nacional de Calidad del Aire del MITECO y las predicciones que proporciona Open-Meteo.

Estas fuentes permiten consultar información reciente y predicciones para los próximos días en la zona de Granada.

## Fuentes

Utilizamos el conjunto de datos del Índice Nacional de Calidad del Aire, publicado por el Ministerio para la Transición Ecológica y el Reto Demográfico:

https://datos.gob.es/es/catalogo/e05068001-indice-nacional-de-calidad-del-aire

Este conjunto ofrece tres ficheros descargables:

- Índice de la última hora registrada:
  https://ica.miteco.es/datos/ica-ultima-hora.csv

- Índice de las últimas 24 horas registradas:
  https://ica.miteco.es/datos/ica-ultimas-24-horas.csv

- Índice previsto para las próximas 48 horas:
  https://ica.miteco.es/datos/ica-previsto.csv

También utilizamos Open-Meteo, que proporciona predicciones a partir de los modelos del Servicio de Vigilancia Atmosférica de Copernicus (CAMS) para una latitud y longitud exactas:

https://open-meteo.com/en/docs/air-quality-api

## Formato

Los ficheros del MITECO están disponibles en formato CSV. El conjunto incluye un diccionario de datos para interpretar sus campos y códigos:

https://ica.miteco.es/datos/DICCIONARIO_DE_DATOS.txt

Open-Meteo permite descargar los datos en CSV y XLSX, y también ofrece JSON. La consulta se configura mediante coordenadas y permite seleccionar las variables.

Para Granada podemos utilizar como referencia:

- Latitud: 37.1882.
- Longitud: -3.6067.

### Ejemplo del formato de los descargables
#### Miteco
```CSV

cod_estacion,nombre,tipo,latitud,longitud,activa,fecha,indice,debido_a
1055001,VALDEREJO,FONDO,42.8752,-3.2317,true,2026-10-29T01:00:00,1,"SO2,NO2,O3,PM10,PM2.5"
1055001,VALDEREJO,FONDO,42.8752,-3.2317,true,2026-10-29T02:00:00,1,"SO2,NO2,O3,PM10,PM2.5"
1055001,VALDEREJO,FONDO,42.8752,-3.2317,true,2026-10-29T03:00:00,1,"SO2,NO2,O3,PM10,PM2.5"
1055001,VALDEREJO,FONDO,42.8752,-3.2317,true,2026-10-29T07:00:00,2,O3
1055001,VALDEREJO,FONDO,42.8752,-3.2317,true,2026-10-29T08:00:00,2,O3
1055001,VALDEREJO,FONDO,42.8752,-3.2317,true,2026-10-29T09:00:00,2,O3
1055001,VALDEREJO,FONDO,42.8752,-3.2317,true,2026-10-29T10:00:00,2,O3
1055001,VALDEREJO,FONDO,42.8752,-3.2317,true,2026-10-29T11:00:00,2,O3
1055001,VALDEREJO,FONDO,42.8752,-3.2317,true,2026-10-29T20:00:00,2,O3
```
#### Open-Meteo
```CSV
latitude,longitude,elevation,utc_offset_seconds,timezone,timezone_abbreviation
37.2,-3.6000004,689.0,3600,Europe/Madrid,GMT+1

time,pm10 (μg/m³),pm2_5 (μg/m³),carbon_monoxide (μg/m³),carbon_dioxide (ppm)
2026-11-05T00:00,8.5,7.1,127.0,459
2026-11-05T01:00,7.6,5.8,121.0,456
2026-11-05T02:00,6.5,4.9,118.0,454
2026-11-05T03:00,6.5,4.6,116.0,453
2026-11-05T04:00,6.2,4.5,112.0,452
2026-11-05T05:00,6.1,4.5,113.0,452
2026-11-05T06:00,7.1,5.5,117.0,453
2026-11-05T07:00,11.2,7.0,128.0,453
2026-11-05T08:00,10.5,7.7,151.0,452
2026-11-05T09:00,12.4,9.5,163.0,451
2026-11-05T10:00,11.4,9.3,146.0,450
2026-11-05T11:00,8.9,6.4,132.0,448
2026-11-05T12:00,7.3,5.0,122.0,446
```

## Datos que necesitamos

Para Dermallorente nos interesa identificar:

- El índice de calidad del aire.
- La fecha y hora a las que corresponde.
- La estación o ubicación de referencia.
- La fuente de procedencia.
- Si es información registrada o prevista.

Open-Meteo permite obtener además las concentraciones de los contaminantes seleccionados.

## Índice Nacional de Calidad del Aire

El MITECO clasifica la calidad del aire en seis categorías:

- Buena.
- Razonablemente buena.
- Regular.
- Desfavorable.
- Muy desfavorable.
- Extremadamente desfavorable.

El índice considera PM10, PM2,5, ozono, dióxido de nitrógeno y dióxido de azufre, y toma la peor categoría de los contaminantes disponibles.

Los datos recientes son provisionales y pueden completarse con información modelizada. Por tanto, no deben tratarse como mediciones definitivas y validadas.

## Predicción de Open-Meteo

En Open-Meteo podemos seleccionar estas variables:

- european_aqi: índice europeo de calidad del aire, sin unidad.
- pm2_5: concentración de partículas PM2,5, en µg/m³.
- pm10: concentración de partículas PM10, en µg/m³.
- nitrogen_dioxide: concentración de dióxido de nitrógeno, en µg/m³.
- ozone: concentración de ozono, en µg/m³.
- sulphur_dioxide: concentración de dióxido de azufre, en µg/m³.

El índice y las concentraciones son datos distintos: el primero resume la calidad del aire y las segundas indican la cantidad de cada contaminante.

## Información temporal

En el MITECO, cada fichero tiene un alcance diferente: última hora, últimas 24 horas o próximas 48 horas. La ficha del conjunto indica una actualización horaria.

En Open-Meteo, los valores se presentan por horas. Su modelo europeo CAMS tiene un horizonte de cuatro días y se actualiza cada 24 horas.

Para interpretar los datos debemos distinguir la fecha de descarga de la fecha y hora a las que corresponde cada valor. Descargar un fichero hoy no significa que todos sus registros correspondan a hoy.

También debemos comprobar la zona horaria antes de combinar ambas fuentes. En Open-Meteo podemos seleccionar Europe/Madrid.

## Información geográfica

La información del MITECO se vincula a estaciones. Para Granada debemos identificar las estaciones correspondientes a la zona de interés.

En Open-Meteo, el modelo europeo tiene una resolución aproximada de 11 km. Aunque introduzcamos unas coordenadas concretas, la predicción representa una celda del modelo, no una medición exacta en ese punto.

## Consideraciones sobre ambas fuentes

No debemos tratar los índices de ambas fuentes como valores directamente equivalentes sin revisar sus escalas y métodos de cálculo.

También debemos conservar la procedencia y distinguir los datos registrados de las predicciones, ya que describen situaciones diferentes.
