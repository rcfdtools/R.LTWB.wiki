<div align="center">
  <br>
  <img alt="R.LTWB" src="https://github.com/rcfdtools/R.LTWB/blob/main/.icons/R.LTWB.svg" width="250px">
  <br><b>Balance hidrológico de largo plazo para estimación de caudales medios usando SIG.</b><br>Long-term water balance by r.cfdtools@gmail.com<br><br>  
</div>

Es este curso aprenderá a generar grillas de caudales medios acumulados distribuidos de largo plazo y grillas de isorendimientos medios a partir de modelos de terreno y de grillas interpoladas de precipitación media y evaporación real utilizando sistemas de información geográfica.   En la sección 4 crearemos los mapas continuos interpolados de las diferentes variables requeridas y fenómenos asociados. En la sección 5 ejecutaremos el balance hidrológico distribuído, identificaremos los puntos para lectura de caudales medios y áreas de aportación, realizaremos el mapa de isorendimientos y un balance a partir de cuencas ya delimitadas. En la sección 6 implementaremos modeladores de procesos y scripts para automatizar algunas de las actividades desarrolladas a lo largo del curso. Para finalizar, en la sección 7 implementaremos modelos de pronóstico para evaluar el posible comportamiento futuro de las variables climatológicas utilizadas y su implicación en el balance.


## Sección 1 - Introducción y fundamentos

 En esta sección se presenta la introducción y fundamentos generales, el caso de estudio y los requerimientos generales para el desarrollo de las diferentes actividades prácticas.

| Microcontenido | Alcance |
|---|---|
| Bienvenida, introducción general y objetivos | En esta primera actividad se presenta una introducción general al curso y se definen los objetivos generales a desarrollar durante las clases y talleres. |
| ¿Qué es un balance hidrológico de largo plazo – LTWB? | Explicación general de la metodología para la realización de balances hidrológicos e identificación de información base requerida. |
| Utilidad y campo de aplicación de los LTWB en ingeniería | En esta clase se listan algunas de las aplicaciones generales de los caudales medios de largo plazo en la realización de estudios de ingeniería y estudios ambientales. |
| Caso de estudio | Definición de la zona de estudio para la aplicación de la metodología y el desarrollo de las diferentes actividades y talleres. |
| Requerimientos | En esta actividad se listan los requerimientos académicos y computacionales para el desarrollo de las diferentes actividades del curso y se realiza la instalación y configuración de las herramientas requeridas. |


## Sección 2 - Descarga y procesamiento de modelos digitales de elevación

En esta sección realizaremos la descarga y procesamiento de diferentes tipos de modelos digitales de elevación, incluído el reacondicionamiento o ajuste a partir del incizamiento de vectores de drenaje.

| Microcontenido | Alcance |
|---|---|
| Creación de usuario NASA Earthdata | Para la descarga de los modelos de terreno y la información climatológica obtenida mediante sensores remotos, es necesaria la creación de una cuenta de usuario en el servidor EarthData de la NASA o Agencia Nacional de Aeronáutica y Administración Espacial de los Estados Unidos de América. Para la descarga de imágenes de modelos de terreno ASTER GDEM con resolución 12.5m, no es necesaria la creación de una cuenta independiente en el servidor Vertex de la Universidad de Alaska, se utiliza la misma cuenta del servicio EarthData. |
| Descarga de modelo digital de elevación - DEM - NASA ASTER GDEM v2, v3 (30m) | Los sensores remotos japoneses Advanced Spaceborne Thermal Emission and Reflection Radiometer o ASTER, proveen imágenes de alta resolución del Planeta Tierra y las capturas están compuestos por 14 diferentes bandas del espectro electromagnético en el rango visible de la luz termal infrarroja. Las imágenes son capturadas en resoluciones entre 15 y 90 metros permitiendo crear mapas detallados de la temperatura y elevación de la tierra. |
| Descarga de modelo digital de elevación - DEM - ALOS PALSAR (12.5m) | ALOS Phased Array type L-band Synthetic Aperture Radar, es uno de los instrumentos de observación avanzada de la superficie terrestre, que permite entre otros, obtener un modelo digital de la tierra en alta resolución. |
| Descarga de modelo digital de elevación - DEM - SRTM v3.0 1 arcsec (30m), SRTM v3.0 3 arcsec (90m) | Shuttle Radar Topography Mission (SRTM), dispone de mapas topográficos de alta resolución para uso público desde el año 2015 y pueden ser utilizados para la creación de los mapas de dirección y acumulación de flujo. |
| Creación, reproyección de mosaicos y visualización 3D | Luego de los procesos de obtención de las imágenes satelitales, es necesaria la construcción de un mosaico único a partir de las imágenes individuales obtenidas para cada modelo de terreno. El balance hidrológico de largo plazo podrá ser realizado utilizando diferentes modelos de terreno y permitirá comparar la oferta hídrica obtenida utilizando diferentes superficies. |
| Sombreado de colinas – Hillshade | A través de la generación del Hillshade, se crea un mapa de relieve sombreado teniendo en cuenta el ángulo de la fuente de iluminación y sombras. Es utilizado frecuentemente para interpretar el relieve del terreno de una forma visualmente clara o como mapa base en la representación espacial de otros fenómenos. |
| Descarga de GDB nacional del IGAC en escala 1:25.000 y fotorrestitución de redes de drenaje | Para los procesos de reacondicionamiento del modelo de terreno que garantice el flujo de todas las celdas del modelo hacia las celdas específicas de la red de drenaje, es necesaria la descarga y complementación de las líneas de drenaje pertenecientes a la zona de estudio. |
| Reacondicionamiento de terreno, relleno de sumideros y obtención de drenajes | Reacondicionamiento de terreno - DEM Reconditioning – AgreeDEM: para garantizar que la acumulación del flujo se realice sobre las celdas del modelo de terreno y por los cauces o drenajes obtenidos o digitalizados, es necesario reacondicionar el terreno incrustando los drenajes. Este procedimiento es especialmente requerido en zonas predominantemente planas o en zonas donde no puedan ser identificadas las celdas correspondientes a los drenajes. |
| Relleno de sumideros – Fill Sinks – FIL | Cuando una celda se encuentra rodeada por celdas de mayor elevación la escorrentía es almacenada y no fluye, este procedimiento eleva estas celdas, utilizando como referencia los valores de altura en celdas laterales, garantizando que las celdas de la superficie del terreno drenen hacia una localización más baja. |
| Direcciones de Flujo – Flow Direction – FDR y Acumulación de Flujo - FAC | Esta grilla define la dirección de la máxima pendiente del terreno para cada celda utilizando el modelo FIL posteriormente reacondicionado y nombrado como AgreeDEM. Esta capa es utilizada para a través del algoritmo de acumulación, crear el mapa discreto de acumulación de celdas que convergen a una celda más baja. |
| Demarcación de drenajes – Stream Definition | A partir de las grillas de celdas de acumulación de flujo se pueden identificar cuáles de ellas pertenecen a una corriente. Para ello se especifica como área de aportación el valor equivalente en suma de celdas a un valor específico, p.ej, 4 km², para lo cual la acumulación de flujo para una celda en particular debe exceder este valor para generar un sistema de drenaje. Es importante considerar que, a menor área de aportación utilizada, mayor será el número de corrientes identificadas.  |


## Sección 3 - Descarga, procesamiento y análisis de datos hidroclimatológico

En esta sección se obtienen, procesan y analizan los datos hidroclimatológicos requeridos para el balance y se realiza la segmentación de series por fenómeno climatológico.

| Microcontenido | Alcance |
|---|---|
| Descarga de catálogo de estaciones, zonas hidrográficas y definición de extensión espacial | Luego de la definición del caso de estudio realizada en la Sección 1, es necesario identificar la red de estaciones terrestres que serán utilizadas para el estudio de las diferentes variables en estudio. |
| Obtención de series de datos discretos climatológicos de estaciones terrestres | Para la creación de los mapas requeridos para la realización del balance hidrológico, es necesario identificar y seleccionar el conjunto de estaciones que serán utilizadas para obtener las series de valores discretos de precipitación diaria total, temperatura y evaporación potencial. |
| Obtención de series de datos discretos climatológicos satelitales | Para la validación o el contraste de información terrestre se pueden obtener datos satelitales de precipitación diaria total, temperatura y evapotranspiración sobre las localizaciones específicas de la red climatológica utilizada. |
| Representación gráfica de series | Durante el proceso de revisión, validación y comprensión de los datos, es necesario utilizar diferentes técnicas gráficas que permitan identificar discontinuidades, cambios en el comportamiento temporal y en general revisar los paramétricos de cada serie. |
| Identificación y marcación de datos atípicos - outliers | En esta actividad se obtienen los parámetros estadísticos de cada variable climatológica, se identifican y marcan los datos atípicos que luego serán ajustados o reemplazados por valores sintéticos obtenidos a través de métodos de completado o imputación. |
| Completado y extendido de series | Este procedimiento se realiza a partir de la generación de datos sintéticos utilizando diferentes métodos estadísticos y espaciales y busca la conformación de series homogéneas y continuas para las diferentes variables en estudio. |
| Correlación de datos terrestres vs. datos remotos | A partir de la información recopilada y validada para la red estaciones a utilizar en la zona de estudio y la conformación de series a partir de datos satelitales en las localizaciones específicas de la red, se correlacionan estos datos para evaluar si existe correspondencia y homogeneidad entre los datos terrestres y los obtenidos mediante sensores remotos. |
| Análisis de cambio climático y segmentación de series | En esta actividad se realiza la identificación de años asociados a fenómenos climatológicos de Niño, Niña y Neutro; luego se estiman los estadísticos medios multianuales para cada fenómeno y se realiza la segmentación de las series para estudiar de forma compuesta la incidencia del cambio climático en diferentes épocas. |


## Enlaces de interés

* [ArcGIS](https://www.arcgis.com/)
* [QGIS](https://qgis.org/)
* [HEC-HMS](https://www.hec.usace.army.mil/software/hec-hms/)
* [IDEAM - Descarga de datos hidroclimatológicos de Colombia](http://dhime.ideam.gov.co/atencionciudadano/)
* [Python.org](https://www.python.org/)
* [Python.org](https://www.python.org/)
* [Pandas.pydata.org](https://pandas.pydata.org/)
* [NumPy.org](https://pandas.pydata.org/)
* [matplotlib.org](https://matplotlib.org/)
* [pypi.org](https://pypi.org/)
* [rasterio](https://pypi.org/project/rasterio/)
* [drawio](https://app.diagrams.net/)
* [Excepciones en Python](https://docs.python.org/3/library/exceptions.html)
* [PEP 8 – Style Guide for Python Code](https://peps.python.org/pep-0008/#naming-conventions)
* [Enlaces y referencias complementarias](https://github.com/rcfdtools/R.GISPython/wiki/Referencias)  
