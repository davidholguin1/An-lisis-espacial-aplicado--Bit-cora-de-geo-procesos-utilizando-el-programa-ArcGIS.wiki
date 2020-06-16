## Bitácora de geoprocesos utilizando el programa ArcGIS

Esta presentación menciona, explica y ejemplariza algunas metodologías que pueden ser utilizadas para realizar economía regional aplicada.



Los geo procesos incluidos en la presentación son los siguiente:


1. Density
2. Trend
3. Spline 
4. Kriging 
5. AnálisIs espacial en R 


## 1. DENSITY.
**Existen 3 tipos de metodologías density:**
La primera es de point density, el imput necesario para este proceso es una capa con puntos; este geo proceso calcula la densidad de las entidades de punto alrededor de cada celda ráster de salida. Es decir, genera una matriz de cuadriculas y a cada posición le calcula la cantidad de puntos propios y de sus contiguos, y a ese dato se le divide entre el área del ráster.


**¿Qué es una celda ráster?**
Consta de una matriz de celdas (o píxeles) organizadas en filas y columnas (o una cuadrícula) en la que cada celda contiene un valor que representa información, como la temperatura.


A la hora de realizar el Density es necesario tener en cuenta lo siguiente:
Los valores más grandes del parámetro de radio producen un ráster de densidad más generalizado. Los valores más pequeños producen un ráster que muestra más detalles. 


El radio de búsqueda dentro del cual se calcula la densidad. Las unidades están basadas en la unidad lineal de la proyección de la referencia espacial de salida.
El valor predeterminado es el menor del ancho o de la altura de la extensión de la salida en la referencia espacial de la salida, divido entre 30.


Solo los puntos que caen dentro del vecindario se consideran al calcular la densidad. Si no hay puntos dentro del vecindario en una celda en particular, a esa celda se le asigna ‘NoData’.


**Line density**
Necesita de una cartografía de líneas. Esta herramienta calcula la densidad de las entidades lineales en la vecindad de cada celda ráster de salida. La densidad se calcula en unidades de longitud por unidad de área.
Conceptualmente, se dibuja un círculo alrededor de cada centro de celda ráster utilizando el radio de búsqueda. La longitud de la parte de cada línea que está dentro del círculo se multiplica por su valor de Campo de población. Estos números se suman y el total se divide por el área del círculo.  

El ultimo es el kernel density, el cual calcula la densidad de las entidades en la vecindad de esas entidades. Este proceso puede realizarse tanto para puntos como para líneas, la ecuación que describe el comportamiento de esta densidad de puntos es el siguiente:


𝐾𝑒𝑟𝑛𝑒𝑙 𝑑𝑒𝑛𝑠𝑖𝑡𝑦=  1/〖(𝑟𝑎𝑑𝑖𝑜)〗^2  ∑1_(𝑖=1)^𝑛▒〖(3/𝜋∗〖𝑝𝑜𝑝〗_𝑖 (〖1−(〖𝑑𝑖𝑠𝑡〗_𝑖/𝑟𝑎𝑑𝑖𝑜)^2)〗^2)〗

Donde 𝑝𝑜𝑝_𝑖 es un parámetro opcional que describe el campo de la población del punto i, y 〖𝑑𝑖𝑠𝑡〗_𝑖 es la distancia que existe entre el punto i y la ubicación (x,y). 



## 2. TREND
Este proceso sirve para identificar cual es la tendencia o función que describe el comportamiento de puntos dependiendo de la superficie sobre los que estos se encuentren, para realizar este proceso utiliza una interpolación polinómica global que ajusta una superficie suave definida por una función matemática (polinómica) a los puntos de muestra de entrada.

Aunque este proceso suele ser usado con fines topográficos, desde una perspectiva económica se puede utilizar modificando la variable de variación (superficie), por una variable económica que cambie gradualmente en el espacio, con el fin de determinar el comportamiento de dicha variable cada vez que se aleja o acerca a un determinado punto. 

Existen dos tipos de _trend_ el** lineal **y el **logístico**. El primero crea un ráster de punto flotante. Mediante una regresión por mínimos cuadrados se calcula una función que minimiza la distancia cuadrática entre los puntos y la curva. Este método permite controlar el orden de la función utilizada para ajustar a la superficie.

El logístico genera una superficie de tendencia adecuada para la predicción de la presencia o ausencia de un determinado fenómeno (en forma de probabilidad) en un determinado conjunto de ubicaciones (x,y) en el espacio. Es decir, a cada posición le asigna una probabilidad de asumir un valor z que depende de todos los valores de la muestra. 

## 3. SPLINE



La herramienta Spline utiliza un método de interpolación que estima valores usando una función matemática que minimiza la curvatura general de la superficie, lo que resulta en una superficie suave que pasa exactamente por los puntos del _imput_.  La ecuación general que describe esta herramienta es:


Donde N, es el número de puntos y 𝜆_𝑗 son el número de coeficientes hallados mediante el sistema de ecuaciones y r es la distancia desde el punto (x,y) al punto j.


Hay dos tipos de spline: regularizado y de tensión. El tipo regularizado crea una superficie suave que cambia gradualmente con valores que pueden estar fuera del rango de datos de muestra El parámetro Peso especifica el peso adjunto a los términos de derivada tercera durante la minimización, denominados _τ_.


El tipo de tensión controla la rigidez de la superficie en función del carácter del fenómeno modelado. Crea una superficie menos suave con valores que están más restringidos por el rango de datos de la muestra El parámetro Peso especifica el peso adjunto a los términos de derivada primera durante la minimización, denominados


## 4. Kriging

El kriging puede ser entendido como una predicción lineal o una forma de inferencia bayesiana. Parte del principio: puntos próximos en el espacio tienden a tener valores más parecidos que los puntos más distantes. La técnica de kriging asume que los datos recogidos de una determinada población se encuentran correlacionados en el espacio.


## 5. Análisis espacial en R


Para realizar los procesos geoestadísticos es necesario indicar cual es la carpeta contenedora de los archivos de interés, para ello se utiliza el comando **setwd**


`setwd('C:/Users/carpeta_contenedora’)`



Es importante tener en cuenta que la ubicación de la carpeta contenedora utiliza backslash (\) para indicar el orden jerárquico de las carpetas de la ubicación, sin embargo, en R es necesario cambiar este símbolo por slash (/).


Una vez el software identifica la carpeta de donde se van a importan los archivos es necesario descargar la librería sf que es la que permite manejar archivos de mapas como los de tipo .shp. Si se esta utilizando el programa R estudio para importar la librería se pincha en la opción packages, seguido de la opción install y se procede a buscar la librería de conveniencia en este caso sf.



Una vez instalada la librería se procede a llamarla con algunos paquetes complementarios de la misma librería.

`library(sf)`


`installed.packages(sp)`



`install.packages(maptools)`



`library(maptools)`



`library(gstat)`



Con el comando st_read es posible identificar cual es el archivo extensión .shp que se encuentra en la ubicación anteriormente mencionada y con el cual se quiere trabajar, antecedido por el nombre como se quiere llamar el objeto, además es posible ver la tabla de atributos que se encuentra en el mapa con el comando summary. 



Para este ejercicio se utilizarán cartografías de Cundinamarca y vías nacionales. El primer mapa en importarse es el de Cundinamarca.


`Cundinamarca<-st_read("Mapa1.shp")`



`Cundinamarca `




`summary(Cundinamarca)`


Para graficar el mapa se utiliza el comando plot, en el cual se tiene que especificar el nombre del objeto como se llamo el mapa y la dimensión de la coordenadas del mapa con la opción axis.


Si se desea realizar el análisis sobre un polígono particular del mapa, en este caso un municipio se puede extraer la información de ese polígono con el siguiente comando.

Es posible importar varios mapas y graficarlos al tiempo, sin embargo, es necesario que la ubicación de la carpeta contenedora de los archivos sea la misma.


**Intersect en R**


En el ejercicio anterior se importaron la cartografía de Cundinamarca y las vías del mismo municipios, y se extrajo el municipio de Girardot de la cartografía de Cundinamrca, a continuación, se explica el proceso para realizar un intersect entre las cartografías de Girardot y las vías, es importante recordar que es necesario para este ejercicio que espacialmente los mapas en alguna parte se superpongan.

Es necesario que ambos mapas se encuentren en el mismo sistema geográfico, si no se esta seguro de que así sea se puede proyectar alguno de los mapas con el mismo sistema geográfico del otro mapa.


Con la función **st_intersection** se hace el _intersect_ entre ambas cartografías.



Con el fin de identificar si los resultados son los esperados se puede mirar las características de la intersección con los siguientes comandos.













 
