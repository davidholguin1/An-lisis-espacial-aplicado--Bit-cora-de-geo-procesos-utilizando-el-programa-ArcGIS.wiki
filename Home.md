
# Bitácora de geo procesos para el análisis espacial aplicado utilizando el programa ArcGIS

El presente documento menciona, explica y ejemplariza algunas metodologías que pueden ser utilizadas para realizar economía regional aplicada.
Los geo procesos incluidos en el documento son los siguiente:
1. Density
2. Trend
3. Spline 
4. Kriging 
5. Indice de Moran 


Para desarrollar las metodologías mencionadas es necesario utilizar información geo referenciada (cartografías) con extensión .shp u otro tipo de extensión que el programa pueda leer y/o convertir. La representación gráfica de la información puede estar de 3 maneras: puntos, líneas y polígonos. Para cada proceso, es necesario que la información esté representada gráficamente de una manera determinada, por ello, el primer paso para determinar cuál geo proceso es el más conveniente es necesario determinar si la representación gráfica de la información que se tiene es compatible con los imput de los procesos.


Si la información está en una representación gráfica no compatible con los requerimientos del proceso, se pueden realizar técnicas para llevar la información de una representación gráfica a otra. Si se desea llevar la información de polígonos a puntos, se puede calcular el centroide (centro de masa) del polígono, esta metodología permite que toda la información de un polígono se concentre en un punto en específico.
De manera contraria, si se desea llevar la información de puntos a polígonos, se puede realizar la técnica de Polígonos de Thiessen, de esta manera la información que se tenía a nivel de puntos ahora se puede ver gráficamente como polígonos que adoptan distintas figuras geométricas dependiendo la distribución de los puntos en el espacio.
Cabe aclara que antes de realizar estas técnicas es necesario analizar el sentido económico, urbano, etc. de cambiar la forma gráfica de la información y determinar cómo estos cambios afectan los resultados del análisis que se esté realizando.



Para algunos de los procesos sus outputs son ráster. Un ráster es una matriz de celdas (o píxeles) organizadas en filas y columnas (o una cuadrícula) en la que cada celda contiene un valor que representa información. Un uso común de los datos ráster en un SIG es en forma de visualización de fondo para otras capas de entidades. Este tipo de información de salida puede ser transformada a una cartografía shp.


## Density 


Existen 3 tipos de metodologías density, la primera es de point density, el imput necesario para este proceso es una capa con puntos, este geo proceso calcula la densidad de las entidades de punto alrededor de cada celda ráster de salida. Es decir, genera una matriz de cuadriculas y a cada posición le calcula la cantidad de puntos propios y de sus contiguos, y a ese dato se le divide entre el área del ráster.


El valor de cada punto se puede ponderar, es decir se le puede dar más valor a algunos puntos que a otros, la forma de ponderar es incluyendo una variable ponderadora dentro de los imputs, un ejemplo de cuando usar esta ponderación puede ser la cantidad de hurtos en puntos específicos de la ciudad, es probable que existan puntos determinados donde la delincuencia sea mayor y por lo tanto deba ponderarse de mayor manera en estos lugares.
La segunda es line density, el cual necesita de una cartografía de líneas. Esta herramienta calcula la densidad de las entidades lineales en la vecindad de cada celda ráster de salida. La densidad se calcula en unidades de longitud por unidad de área.


Conceptualmente, se dibuja un círculo alrededor de cada centro de celda ráster utilizando el radio de búsqueda. La longitud de la parte de cada línea que está dentro del círculo se multiplica por su valor de Campo de población. Estos números se suman y el total se divide por el área del círculo.  
La localización de estas técnicas se encuentra en la siguiente ruta del Arc Toolbox:


![ubicación density](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/ubicacion%20density.png)

**Aplicación en ArcGis** 


**Density point**


Para poder realizar el ejercicio en ArcGis es necesario tener una cartografía en puntos, para este ejercicio se usará la cartografía de centroides de las manzanas de Cundinamarca.


A la hora de realizar el Density es necesario tener en cuenta lo siguiente:


* Los valores más grandes del parámetro de radio producen un ráster de densidad más generalizado. Los valores más pequeños producen un ráster que muestra más detalles. El radio de búsqueda dentro del cual se calcula la densidad. Las unidades están basadas en la unidad lineal de la proyección de la referencia espacial de salida. El valor predeterminado es el menor del ancho o de la altura de la extensión de la salida en la referencia espacial de la salida, divido entre 30.


* Solo los puntos que caen dentro del vecindario se consideran al calcular la densidad. Si no hay puntos dentro del vecindario en una celda en particular, a esa celda se le asigna ‘NoData’.


* Si las unidades de factor de escala de unidad de área son pequeñas, en relación con la distancia entre los puntos, los valores ráster de salida pueden ser pequeños. Para obtener valores más grandes, use el factor de escala de unidad de área para unidades más grandes (por ejemplo, kilómetros cuadrados versus metros cuadrados).


A continuación, se encuentra la salida de los raster al modificar el valor de radio en la entrada del proceso:

![point density](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/point%20density.png)

En el siguiente enlace se explica el procedimiento en ArcMap:

https://youtu.be/6vYwtFhi02g


**Line density**


Para poder realizar el ejercicio en ArcGis es necesario tener una cartografía con líneas, para este ejercicio se usará la cartografía de vías en Cundinamarca, esta información se encuentra en la carpeta anexa al documento.


![line density](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/line%20denstity.png)


## Trend


Este proceso sirve para identificar cual es la tendencia o función que describe el comportamiento de puntos dependiendo de la superficie sobre los que estos se encuentren, para realizar este proceso utiliza una interpolación polinómica global que ajusta una superficie suave definida por una función matemática (polinómica) a los puntos de muestra de entrada.


Estos procesos suelen realizarse con el fin de ajustar una superficie a los puntos de muestra cuando la superficie varía gradualmente de una región a otra sobre el área de interés, por ejemplo, contaminación sobre un área industrial.

Aunque este proceso suele ser usado con fines topográficos, desde una perspectiva económica se puede utilizar modificando la variable de variación (superficie), por una variable económica que cambie gradualmente en el espacio, con el fin de determinar el comportamiento de dicha variable cada vez que se aleja o acerca a un determinado punto. También suele usarse con el fin de eliminar el comportamiento tendencial de una variable.


Existen dos tipos de trend el lineal y el logístico. El primero crea un ráster de punto flotante. Mediante una regresión por mínimos cuadrados se calcula una función que minimiza la distancia cuadrática entre los puntos y la curva. Este método permite controlar el orden de la función utilizada para ajustar a la superficie.


El logístico genera una superficie de tendencia adecuada para la predicción de la presencia o ausencia de un determinado fenómeno (en forma de probabilidad) en un determinado conjunto de ubicaciones (x,y) en el espacio. Es decir, a cada posición le asigna una probabilidad de asumir un valor z que depende de todos los valores de la muestra. A continuación, se encuentra la ruta de la herramienta:


![ubicacion trend](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/ubicacion%20trend.png)



A medida que aumenta el orden del polinomio, la superficie que se ajusta se vuelve progresivamente más compleja. Un polinomio de orden superior no siempre generará la superficie más precisa; Depende de los datos.


La salida del archivo RMS opcional contiene información sobre el error RMS (raíz cuadrática media) de la interpolación. Esta información se puede utilizar para determinar el mejor valor para el orden polinómico, cambiando el valor del pedido hasta que obtenga el error RMS más bajo. Consulte Cómo funciona Trend para obtener información sobre el archivo RMS.
Para la opción LOGÍSTICA de Tipo de regresión, el campo de valor z de las características del punto de entrada debe tener códigos de cero (0) y uno (1).


Algunos conjuntos de datos de entrada pueden tener varios puntos con las mismas coordenadas x, y. Si los valores de los puntos en la ubicación común son los mismos, se consideran duplicados y no tienen efecto en la salida. Si los valores son diferentes, se consideran puntos coincidentes.


Las diversas herramientas de interpolación pueden manejar esta condición de datos de manera diferente. Por ejemplo, en algunos casos, el primer punto coincidente encontrado se utiliza para el cálculo; en otros casos, se usa el último punto encontrado. Esto puede hacer que algunas ubicaciones en el ráster de salida tengan valores diferentes de los que podría esperar. La solución es preparar sus datos eliminando estos puntos coincidentes. La herramienta Recopilar eventos en la caja de herramientas Estadísticas espaciales es útil para identificar cualquier punto coincidente en sus datos.


## Spline


La herramienta Spline utiliza un método de interpolación que estima valores usando una función matemática que minimiza la curvatura general de la superficie, lo que resulta en una superficie suave que pasa exactamente por los puntos del imput.  La ecuación general que describe esta herramienta es:

![ecuacion spline ](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/ecuacion%20spline.PNG)


Donde N, es el número de puntos y λ_json el número de coeficientes hallados mediante el sistema de ecuaciones y r es la distancia desde el punto (x,y) al punto j.

Hay dos tipos de spline: regularizado y de tensión. El tipo regularizado crea una superficie suave que cambia gradualmente con valores que pueden estar fuera del rango de datos de muestra El parámetro Peso especifica el peso adjunto a los términos de derivada tercera durante la minimización, denominados τ.


El tipo de tensión controla la rigidez de la superficie en función del carácter del fenómeno modelado. Crea una superficie menos suave con valores que están más restringidos por el rango de datos de la muestra El parámetro Peso especifica el peso adjunto a los términos de derivada primera durante la minimización, denominados Φ. La localización de estas técnicas se encuentra en la siguiente ruta:


![ubicacion spline](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/ubicacion%20spline.png)


La opción REGULARIZADA del tipo Spline generalmente produce superficies más lisas que las creadas con la opción TENSIÓN.
Con la opción REGULARIZADO, los valores más altos utilizados para el parámetro de peso producen superficies más lisas. Los valores ingresados para este parámetro deben ser iguales o mayores que cero. Los valores típicos utilizados son 0, 0.001, 0.01, 0.1 y 0.5. El peso es el cuadrado del parámetro referido en la literatura como tau (t).
Con la opción TENSIÓN, los valores más altos ingresados para el parámetro de peso dan como resultado superficies algo más gruesas, pero superficies que se ajustan estrechamente a los puntos de control. Los valores ingresados deben ser iguales o mayores que cero. Los valores típicos son 0, 1, 5 y 10. El Peso es el cuadrado del parámetro referido en la literatura como phi (Φ).


Cuanto mayor sea el valor de Número de puntos, más suave será la superficie del ráster de salida.
Algunos conjuntos de datos de entrada pueden tener varios puntos con las mismas coordenadas x, y. Si los valores de los puntos en la ubicación común son los mismos, se consideran duplicados y no tienen efecto en la salida. Si los valores son diferentes, se consideran puntos coincidentes.


Las diversas herramientas de interpolación pueden manejar esta condición de datos de manera diferente. Por ejemplo, en algunos casos, el primer punto coincidente encontrado se utiliza para el cálculo; en otros casos, se usa el último punto encontrado. Esto puede hacer que algunas ubicaciones en el ráster de salida tengan valores diferentes de los que podría esperar. La solución es preparar sus datos eliminando estos puntos coincidentes. La herramienta Recopilar eventos en la caja de herramientas Estadísticas espaciales es útil para identificar cualquier punto coincidente en sus datos.


## Kriging


El método anterior es considerado un método determinístico porque está basado directamente en fórmulas matemáticas específicas que determinan la suavidad de la superficie resultante. Hay una segunda familia de métodos de interpolación que consta de métodos geoestadísticos, como kriging


El kriging puede ser entendido como una predicción lineal o una forma de inferencia bayesiana. Parte del principio: puntos próximos en el espacio tienden a tener valores más parecidos que los puntos más distantes. La técnica de kriging asume que los datos recogidos de una determinada población se encuentran correlacionados en el espacio. Esto es, si en un vertedero de residuos tóxicos y peligrosos la concentración de zinc en un punto p es x, será muy probable que se encuentren resultados muy próximos a x cuanto más próximos se esté del punto p (principio de geoestadística). Sin embargo, desde una cierta distancia de p, ciertamente no se encontrarán valores próximos a x porque la correlación espacial puede dejar de existir. Se considera al método de kriging del tipo MELI (Mejor Estimador Lineal Insesgado) o ELIO (Estimador Lineal Insesgado Óptimo): es lineal porque sus estimaciones son combinaciones lineales ponderadas de los datos existentes; y es insesgado porque procura que la media de los errores (desviaciones entre el valor real y el valor estimado) sea nula; es el mejor (óptimo) porque los errores de estimación tienen una variancia (variancia de estimación) mínima. El término kriging abarca una serie de métodos. 


Antes de definir que metodolgia kriging realizar es necesario calcular el semivariograma empírico de los datos, que es una herramienta que permite analizar el comportamiento espacial de una variable sobre un área definida, Una semivariancia es la medida del grado de dependencia espacial entre dos muestras. La magnitud de la semivariancia entre dos puntos depende de la distancia entre ellos, implicando en semivariancias menores para distancias menores y semivariancias mayores para distancias mayores. El gráfico de las semivariancias en función de la distancia a un punto es llamado de semivariograma. la fórmula para calcularlo es:


Semivariograma = 0.5 * promedio((valori – valorj)2)


Una vez calculado el semivariograma se puede calcular el kriging con las distintos modelos:


* Circular
* Esférica
* Exponencial
* Gaussiana
* Lineal


Cada una de estas metodologías tiene un formula relacionada, y se deberá escoger aquel que se ajuste mejor a los datos de la muestra es decir aquel en el que la distancia cuadrática entre los puntos y el semivariograma teórico sea la menor. Por lo general el kriging ordinario es el más más utilizado de los métodos, presupone que el valor medio constante es desconocido. A continuación, se muestra la localización de la herramienta Kriging:

![ubicacion kriging](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/ubicacion%20kriging.png)


## Análisis espacial en R


Para realizar los procesos geoestadísticos es necesario indicar cual es la carpeta contenedora de los archivos de interés, para ello se utiliza el comando **setwd**  

`setwd('C:/Users/carpeta_contenedora’)`

Es importante tener en cuenta que la ubicación de la carpeta contenedora utiliza backslash (\) para indicar el orden jerárquico de las carpetas de la ubicación, sin embargo, en R es necesario cambiar este símbolo por slash (/).


Una vez el software identifica la carpeta de donde se van a importan los archivos es necesario descargar la librería sf que es la que permite manejar archivos de mapas como los de tipo .shp. Si se esta utilizando el programa R estudio para importar la librería se pincha en la opción packages, seguido de la opción install y se procede a buscar la librería de conveniencia en este caso **sf**.

Una vez instalada la librería se procede a llamarla con algunos paquetes complementarios de la misma librería.


`library(sf)`


`installed.packages(sp)`


`install.packages(maptools)`


`library(maptools)`


`library(gstat)`

Con el comando st_read es posible identificar cual es el archivo extensión .shp que se encuentra en la ubicación anteriormente mencionada y con el cual se quiere trabajar, antecedido por el nombre como se quiere llamar el objeto, además es posible ver la tabla de atributos que se encuentra en el mapa con el comando summary. Para este ejercicio se utilizarán cartografías de Cundinamarca y vías nacionales. El primer mapa en importarse es el de Cundinamarca.

`Cundinamarca<-st_read("Mapa1.shp")`


`Cundinamarca `


`summary(Cundinamarca)`

Para graficar el mapa se utiliza el comando **plot**, en el cual se tiene que especificar el nombre del objeto como se llamo el mapa y la dimensión de la coordenadas del mapa con la opción axis.



`plot(Cundinamarca, axes = T,cex.axis=1.2)`

Si se desea realizar el análisis sobre un polígono particular del mapa, en este caso un municipio se puede extraer la información de ese polígono con el siguiente comando. 


`Cundinamarca = municipios[municipios$MPIO_CNMBR == "GIRARDOT",]`


Es posible importar varios mapas y graficarlos al tiempo, sin embargo, es necesario que la ubicación de la carpta contenedora de los archivos sea la misma.


`vias <-st_read("mapa2.shp")`

**Intersect**
En el ejercicio anterior se importaron la cartografía de Cundinamarca y las vías del mismo municipios, y se extrajo el municipio de Girardot de la cartografía de Cundinamrca, a continuación, se explica el proceso para realizar un intersect entre las cartografías de Girardot y las vías, es importante recordar que es necesario para este ejercicio que espacialmente los mapas en alguna parte se superpongan.


Es necesario que ambos mapas se encuentren en el mismo sistema geográfico, si no se esta seguro de que así sea se puede proyectar alguno de los mapas con el mismo sistema geográfico del otro mapa.


`GIRARDOTPJ<-st_transform(GIRARDOT, st_crs(vias))`


`str_crs(GIRARDOTPJ<-)`

con la función **st_intersection** se hace el intersect entre ambas cartografías.

`inter<-st_intersection(GIRARDOT, vias)`

Con el fin de identificar si los resultados son los esperados se puede mirar las características de la intersección con los siguientes comandos.

`plot(inter)`


`names(inter)`


`summary(inter)`


`view(inter)`



**Merge**


Para realizar el ejercicio de unir dos polígonos se va a extrar el municipios de Tocaima de la cartografía del departamento, es importante mencionar que para que el ejercicio tenga sentido es necesario que los polígonos a unir son contiguos, como es el caso de Tocaima y Girardot.










 
