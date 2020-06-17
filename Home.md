## Bitácora de geoprocesos utilizando el programa ArcGIS

Esta presentación menciona, explica y ejemplariza algunas metodologías que pueden ser utilizadas para realizar economía regional aplicada.

Para desarrollar las metodologías mencionadas es necesario utilizar información geo referenciada (cartografías) con extensión .shp u otro tipo de extensión que el programa pueda leer y/o convertir. La representación gráfica de la información puede estar de 3 maneras: puntos, líneas y polígonos. Para cada proceso, es necesario que la información esté representada gráficamente de una manera determinada, por ello, el primer paso para determinar cuál geo proceso es el más conveniente es necesario determinar si la representación grafica de la información que se tiene es compatible con los imput de los procesos.

Si la información está en una representación grafica no compatible con los requerimientos del proceso, se pueden realizar técnicas para llevar la información de una representación grafica a otra. Si se desea llevar la información de polígonos a puntos, se puede calcular el centroide (centro de masa) del polígono, esta metodología permite que toda la información de un polígono se concentre en un punto en específico.

De manera contraria, si se desea llevar la información de puntos a polígonos, se puede realizar la técnica de Polígonos de Thiessen, de esta manera la información que se tenia a nivel de puntos ahora se puede ver gráficamente como polígonos que adoptan distintas figuras geométricas dependiendo la distribución de los puntos en el espacio.

Cabe aclara que antes de realizar estas técnicas es necesario analizar el sentido económico, urbano, etc. de cambiar la forma gráfica de la información y determinar como estos cambios afectan los resultados del análisis que se esté realizando.

Para algunos de los procesos sus outputs son ráster. Un ráster es una matriz de celdas (o píxeles) organizadas en filas y columnas (o una cuadrícula) en la que cada celda contiene un valor que representa información. Un uso común de los datos ráster en un SIG es en forma de visualización de fondo para otras capas de entidades. Este tipo de información de salida puede ser transformada a una cartografía shp.

![point density](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/point%20density.png)

Los geo procesos incluidos en la presentación son los siguiente:


1. Density
2. Trend
3. Spline 
4. Kriging 
5. AnálisIs espacial en R 


## 1. DENSITY.

Existen 3 tipos de metodologías density, la primera es de **point density**, el imput necesario para este proceso es una capa con puntos, este geo proceso calcula la densidad de las entidades de punto alrededor de cada celda ráster de salida. Es decir, genera una matriz de cuadriculas y a cada posición le calcula la cantidad de puntos propios y de sus contiguos, y a ese dato se le divide entre el área del ráster.

El valor de cada punto se puede ponderar, es decir se le puede dar más valor a algunos puntos que a otros, la forma de ponderar es incluyendo una variable ponderadora dentro de los imputs, un ejemplo de cuando usar esta ponderación puede ser la cantidad de hurtos en puntos específicos de la ciudad, es probable que existan puntos determinados donde la delincuencia sea mayor y por lo tanto deba ponderarse de mayor manera en estos lugares.





La segunda es **line density**, el cual necesita de una cartografía de líneas. Esta herramienta calcula la densidad de las entidades lineales en la vecindad de cada celda ráster de salida. La densidad se calcula en unidades de longitud por unidad de área.

Conceptualmente, se dibuja un círculo alrededor de cada centro de celda ráster utilizando el radio de búsqueda. La longitud de la parte de cada línea que está dentro del círculo se multiplica por su valor de Campo de población. Estos números se suman y el total se divide por el área del círculo.


![line denstity](https://github.com/davidholguin1/Elementos-basicos-de-ArcGis/blob/master/line%20denstity.png)

El ultimo es el **kernel density**, el cual calcula la densidad de las entidades en la vecindad de esas entidades. Este proceso puede realizarse tanto para puntos como para líneas, la ecuación que describe el comportamiento de esta densidad de puntos es el siguiente:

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

Estos procesos suelen realizarse con el fin de ajustar una superficie a los puntos de muestra cuando la superficie varía gradualmente de una región a otra sobre el área de interés, por ejemplo, contaminación sobre un área industrial.

Aunque este proceso suele ser usado con fines topográficos, desde una perspectiva económica se puede utilizar modificando la variable de variación (superficie), por una variable económica que cambie gradualmente en el espacio, con el fin de determinar el comportamiento de dicha variable cada vez que se aleja o acerca a un determinado punto. También suele usarse con el fin de eliminar el comportamiento tendencial de una variable.

Existen dos tipos de trend el lineal y el logístico. El primero crea un ráster de punto flotante. Mediante una regresión por mínimos cuadrados se calcula una función que minimiza la distancia cuadrática entre los puntos y la curva. Este método permite controlar el orden de la función utilizada para ajustar a la superficie.

El logístico genera una superficie de tendencia adecuada para la predicción de la presencia o ausencia de un determinado fenómeno (en forma de probabilidad) en un determinado conjunto de ubicaciones (x,y) en el espacio. Es decir, a cada posición le asigna una probabilidad de asumir un valor z que depende de todos los valores de la muestra. A continuación, se encuentra la ruta de la herramienta:


## 3. SPLINE


La herramienta Spline utiliza un método de interpolación que estima valores usando una función matemática que minimiza la curvatura general de la superficie, lo que resulta en una superficie suave que pasa exactamente por los puntos del imput. La ecuación general que describe esta herramienta es:



Donde N, es el número de puntos y 𝜆𝑗son el número de coeficientes hallados mediante el sistema de ecuaciones y r es la distancia desde el punto (x,y) al punto j.

Hay dos tipos de spline: regularizado y de tensión. El tipo regularizado crea una superficie suave que cambia gradualmente con valores que pueden estar fuera del rango de datos de muestra El parámetro Peso especifica el peso adjunto a los términos de derivada tercera durante la minimización, denominados τ.

El tipo de tensión controla la rigidez de la superficie en función del carácter del fenómeno modelado. Crea una superficie menos suave con valores que están más restringidos por el rango de datos de la muestra El parámetro Peso especifica el peso adjunto a los términos de derivada primera durante la minimización, denominados Φ. La localización de estas técnicas se encuentra en la siguiente ruta:


## 4. Kriging

El método anterior es considerado un método determinístico porque está basado directamente en fórmulas matemáticas específicas que determinan la suavidad de la superficie resultante. Hay una segunda familia de métodos de interpolación que consta de métodos geoestadísticos, como kriging

El kriging puede ser entendido como una predicción lineal o una forma de inferencia bayesiana. Parte del principio: puntos próximos en el espacio tienden a tener valores más parecidos que los puntos más distantes. La técnica de kriging asume que los datos recogidos de una determinada población se encuentran correlacionados en el espacio. Esto es, si en un vertedero de residuos tóxicos y peligrosos la concentración de zinc en un punto p es x, será muy probable que se encuentren resultados muy próximos a x cuanto más próximos se esté del punto p (principio de geoestadística). 


Sin embargo, desde una cierta distancia de p, ciertamente no se encontrarán valores próximos a x porque la correlación espacial puede dejar de existir. Se considera al método de kriging del tipo MELI (Mejor Estimador Lineal Insesgado) o ELIO (Estimador Lineal Insesgado Óptimo): es lineal porque sus estimaciones son combinaciones lineales ponderadas de los datos existentes; y es insesgado porque procura que la media de los errores (desviaciones entre el valor real y el valor estimado) sea nula; es el mejor (óptimo) porque los errores de estimación tienen una variancia (variancia de estimación) mínima. El término kriging abarca una serie de métodos.

Antes de definir que metodolgia kriging realizar es necesario calcular el semivariograma empírico de los datos, que es una herramienta que permite analizar el comportamiento espacial de una variable sobre un área definida, Una semivariancia es la medida del grado de dependencia espacial entre dos muestras. La magnitud de la semivariancia entre dos puntos depende de la distancia entre ellos, implicando en semivariancias menores para distancias menores y semivariancias mayores para distancias mayores. El gráfico de las semivariancias en función de la distancia a un punto es llamado de semivariograma. la fórmula para calcularlo es: Semivariograma = 0.5 ∗ promedio((valori – valorj)2)

Una vez calculado el semivariograma se puede calcular el kriging con las distintos modelos:

· Circular

· Esférica

· Exponencial

· Gaussiana

· Lineal

Cada una de estas metodologías tiene un formula relacionada, y se deberá escoger aquel que se ajuste mejor a los datos de la muestra es decir aquel en el que la distancia cuadrática entre los puntos y el semivariograma teórico sea la menor. Por lo general el kriging ordinario es el más más utilizado de los métodos, presupone que el valor medio constante es desconocido. A continuación, se muestra la localización de la herramienta Kriging:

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













 
