<div align="center">
  <br>
  <img alt="R.LTWB" src="https://github.com/rcfdtools/R.LTWB/blob/main/.icons/R.LTWB.svg" width="250px">
  <br><b>Balance hidrológico de largo plazo para estimación de caudales medios usando SIG.</b><br>Long-term water balance by r.cfdtools@gmail.com<br><br>  
</div>

Es este curso aprenderá a generar grillas de caudales medios acumulados distribuidos de largo plazo y grillas de isorendimientos medios a partir de modelos de terreno y de grillas interpoladas de precipitación media y evaporación real utilizando sistemas de información geográfica.


## Sección 1 - Introducción y fundamentos

 En esta sección se presenta la introducción y fundamentos generales, el caso de estudio y los requerimientos generales para el desarrollo de las diferentes actividades prácticas.

| Microcontenido | Alcance                                                                                                                                                                                                                                                           |
|---|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Bienvenida, introducción general y objetivos | En esta primera actividad se presenta una introducción general al curso y se definen los objetivos generales a desarrollar durante las clases y talleres.                                                                                                         |
| ¿Qué es un balance hidrológico de largo plazo – LTWB? | Explicación general de la metodología para la realización de balances hidrológicos e identificación de información base requerida.                                                                                                                                |
| Utilidad y campo de aplicación de los LTWB en ingeniería | En esta clase se listan algunas de las aplicaciones generales de los caudales medios de largo plazo en la realización de estudios de ingeniería y estudios ambientales.                                                                                           |
| [Caso de estudio](https://github.com/rcfdtools/R.LTWB/tree/main/Section01/CaseStudy) | Definición de la zona de estudio para la aplicación de la metodología y el desarrollo de las diferentes secciones y actividades.                                                                                                                       |
| Requerimientos | En esta actividad se listan los requerimientos académicos y computacionales para el desarrollo de las diferentes actividades del curso, se define y crea la estructura de directorios y se realiza la instalación y configuración de las herramientas requeridas. |


## Sección 2 - Descarga y procesamiento de modelos digitales de elevación

En esta sección realizaremos la descarga y procesamiento de diferentes tipos de modelos digitales de elevación, incluido el reacondicionamiento o ajuste a partir de la incrustación de los vectores de drenaje.

| Microcontenido | Alcance |
|---|---|
| [Creación de usuario NASA Earthdata](https://github.com/rcfdtools/R.LTWB/tree/main/Section02/UserCreation) | Para la descarga de los modelos de terreno y la información climatológica obtenida mediante sensores remotos, es necesaria la creación de una cuenta de usuario en el servidor EarthData de la NASA o Agencia Nacional de Aeronáutica y Administración Espacial de los Estados Unidos de América. Para la descarga de imágenes de modelos de terreno ASTER GDEM con resolución 12.5m, no es necesaria la creación de una cuenta independiente en el servidor Vertex de la Universidad de Alaska, se utiliza la misma cuenta del servicio EarthData. |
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


## Sección 3 - Descarga, procesamiento y análisis de datos hidroclimatológicos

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


## Sección 4 - Análisis espacial de variables climatológicas

Durante el proceso de conformación de información para el desarrollo del balance hidrológico, es necesaria la construcción de mapas continuos que representen espacialmente el comportamiento de las diferentes variables requeridas a nivel multianual. En la sección 4 crearemos los mapas continuos interpolados de las diferentes variables requeridas y fenómenos asociados.

| Microcontenido | Alcance |
|---|---|
| Interpolación espacial de variables climatológicas | En los procesos de interpolación de variables climatológicas y partir de la localización de estaciones terrestres para los fenómenos asociados a cambio climático, se generan diferentes mapas continuos que permitirán obtener caudales medios de datos compuestos, neutros y para fenómenos extremos de Niña y Niño. |
| Mapa de evapotranspiración potencial - ETP | En esta actividad se evalúan las series terrestres de evaporación potencial obtenidas a partir de estaciones terrestres y se crean mapas interpolados a partir de métodos de regionalización como Cenicafé. Si bien, durante los procesos de recolección y análisis de información a partir de estaciones se obtienen series de evapotranspiración potencial, generalmente el número de estaciones y su localización no son suficientes para generar un mapa que cubra la totalidad de la zona de estudio. |
| Mapa de evapotranspiración real - ETR | En esta actividad se presentan diferentes metodologías para la obtención de mapas de evapotranspiración real a partir de métodos de regionalización como Budyco, Turc y Dekop |


## Sección 5 - Balance hidrológico de largo plazo - LTWB

En esta sección ejecutaremos el balance hidrológico distribuído, identificaremos los puntos para lectura de caudales medios y áreas de aportación, realizaremos el mapa de isorendimientos y un balance a partir de cuencas ya delimitadas.

| Microcontenido | Alcance |
|---|---|
| Balance distribuido usando SIG | Los balances hidrológicos de largo plazo pueden ser realizados en SIG a través de herramientas de acumulación de flujo. Para cada una de las celdas del mapa de direcciones de flujo o FDR, se calcula el número de celdas de drenaje convergentes a las cuales se les puede acumular el valor del potencial de escurrimiento de cada celda obtenido a partir de los valores de precipitación media y evapotranspiración real. |
| Localización de puntos para lectura de caudales y áreas de aportación | Luego de la obtención de los mapas continuos de caudales medios de largo plazo para los diferentes fenómenos climatológicos estudiados, es necesaria la lectura de valores discretos de caudal y número de celdas acumuladas en diferentes localizaciones de la red de drenaje, tales como puntos unión y puntos de interés como captaciones, vertimientos o concesiones. |
| Obtención de caudales y áreas de aportación por puntos de localización | Una vez construida la red de puntos de lectura, se procede a realizar la estadística zonal o la extracción de valores de mapas ráster a nodos para la obtención de los caudales y celdas acumuladas para el cálculo de áreas de aportación. |
| Cálculo y creación del mapa de isorendimiento medio | Utilizando los valores de caudal medio y área obtenida para los diferentes puntos de interés de la red de drenaje, se construye el mapa de isorendimientos medios y una función de regresión que permite estimar los caudales en función del área de aportación requerida aplicable a la zona de estudio. |
| Balance hidrológico a partir de cuencas delimitadas | Cuando existen zonas delimitadas a partir de polígonos como cuencas hidrográficas, es posible estimar manualmente mediante estadísticos zonales, el balance hidrológico a partir de los valores de precipitación media y evapotranspiración real. |


## Sección 6 - Automatización de procesos geográficos

En esta sección implementaremos modeladores de procesos y scripts para automatizar algunas de las actividades desarrolladas a lo largo del curso que facilitaran su replicación a otros casos de estudio o a proyectos particulares.

| Microcontenido | Alcance |
|---|---|
| Automatización de procesos geográficos | Luego de la ejecución de diferentes geo-procesos durante el desarrollo del balance hidrológico, se pueden identificar diferentes etapas que pueden ser automatizadas mediante modeladores de procesos, simplificando su aplicación en otros casos de estudio. |
| Automatización usando Python | Los procesos de descarga de información, análisis de series, aplicación de algoritmos para identificación de valores atípicos, completado o imputación, extensión de series y análisis estadístico descriptivo, puede ser automatizado a través de la implementación de scripts en Python. |


## Sección 7 - Modelos de pronóstico

Para finalizar, en esta sección implementaremos modelos de pronóstico para evaluar el posible comportamiento futuro de las variables climatológicas utilizadas y su implicación en el balance.

| Microcontenido | Alcance |
|---|---|
| Modelos de correlación lineal múltiple | A través del conocimiento adquirido en los diferentes procesos realizados para la obtención de los mapas de balance y el estudio de las series utilizadas, se puede evidenciar la correlación entre las variables y los fenómenos evaluados, permitiendo entender su dinámica para la implementación de un modelo de pronóstico. |
| Modelos de inteligencia artificial | Utilizando técnicas de inteligencia artificial para el análisis de series, implementar modelos que permitan realizar el pronóstico de las variables estudiadas para su posterior utilización en la realización de balances hidrológicos. |



## Enlaces de interés

* [ArcGIS](https://www.arcgis.com/)
* [QGIS](https://qgis.org/)
* [HEC-HMS](https://www.hec.usace.army.mil/software/hec-hms/)
* [IDEAM - Descarga de datos hidroclimatológicos de Colombia](http://dhime.ideam.gov.co/atencionciudadano/)
* [Python.org](https://www.python.org/)
* [Enlaces y referencias complementarias](https://github.com/rcfdtools/R.LTWB/wiki/Referencias)

