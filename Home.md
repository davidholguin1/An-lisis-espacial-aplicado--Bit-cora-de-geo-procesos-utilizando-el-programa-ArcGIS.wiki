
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












 
