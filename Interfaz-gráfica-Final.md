Al culminar la interfaz gráfica, se obtuvo un modelo que permitiese al usuario seleccionar la señal a presentar así como la capacidad de trasladarla, ampliarla o reducirla, cambiar el tamaño del eje temporal, mover el eje, entre otras funciones. A continuación se muestra una imagen de la interfaz.

![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/Pic/interfaz%20final.jpeg)

Figura 1: Interfaz gráfica final


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/InD.jpg)
Figura 1.2: Interfaz gráfica final mostrando el sensor digital 1.

La misma tiene muchas funciones de utilidad para el usuario, permitiendo acomodar el gráfico de la señal a conveniencia para su mejor apreciación. Para explicar el funcionamiento de la misma, se recurre a su correspondiente diagrama de bloques, presentado en la Figura 2.

![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/Pic/Diagrama%20de%20la%20interfaz%20gráfica%20Processing.png)

Figura 2: Diagrama de Bloques de la Interfaz Gráfica


A continuación se explicará el flujo y función de cada etapa:

**Setup():** Encargada de inicializar la pantalla y variables. llama a la función grid() para dar forma a la pantalla según lo predeterminado (inicializa la pantalla), define el puerto serial a utilizar y el tamaño del buffer. Salta a la función Draw().

**grid():** Es la función de dibujar la malla de la pantalla.

**draw():** es la función principal o "Main" de processing. De aquí se inicia el ciclo infinito de captura de señal.  Llama a la función serialEvent() mediante puerto, update() y paint(). Así mismo, se encarga de verificar los estados de las variables analog1_Flag, analog2_Flag, Dig1_Flag y Dig2_Flag. Con base al estado de los mismos, inicializa el estado de la animación (colores de los botones).

**paint():** se encarga de realizar la gráfica en la pantalla.  captura los datos enviados por el puerto serial así como el dato de las banderas respectivas de cada señal y, en base a éstas, muestra en pantalla la que esté activa. así mismo entra en la función teclaPresionada() para verificar si el usuario introduce algún comando que altere la gráfica. Del resto de funciones posibles se captan las variaciones de las variables globales asociadas a cada una.

**serialEvent():** Se encarga de capturar los datos enviados por el Puerto Serial, alojar los mismos en variables para su procesamiento (conversion_analogica, conversion_digital) y luego los almacena en listas para ser graficados posteriormente.

**teclaPresionada():** capta las teclas que el usuario oprima y, dependiendo de la recibida, se ejecuta una función.

**a** = aumenta la amplitud de la escala del eje Y

**s** = reduce la amplitud de la escala del eje Y

**q** = aumenta el tamaño de discretización del eje X

**w** = reduce el tamañno de discretización del eje x

**z** = traslada hacia abajo la señal graficada

**x** = traslada hacia arriba la señal graficada

**r** = desplaza el eje y hacia abajo

**t** = desplaza el eje y hacia arriba

**f** = aumenta la amplitud de la señal

**g** = reduce la amplitud de la señal


**Update():** se encarga de actualizar el estado del cursor sobre la pantalla e introduce dichos parámetros en la función overButton() para cada botón. En base al resultado retornado de la misma, si se activó la bandera, apaga el resto de las banderas y actualiza el estado de los botones pertinentes y, en caso de no enviar bandera, el estado se mantiene.

**overButton():** evalúa si las posiciones capturadas por la función update() ubican al cursor sobre alguno de los botones. De ser así, devuelve "True" para la bandera de dicho botón. De no serlo, devuelve "False"

**mousePressed():** Función previa de processing existente para ser editada. La misma identifica si se encuetra sobre un botón específico y, de estarlo, si el usuario hace click sobre el mismo, actualiza el estado del botón (y las variables globales que comprometen dicho estado) y pasa a ejecutar una función en específico dependiendo del botón.

**botón Analg1_Flag:** Activa la bandera de la señal analógica 1, lo cual indica al código debe ser visualizada en pantalla. Apaga el resto de las banderas asociadas a las otras señales capturadas.

**botón Analg2_Flag:** Activa la bandera de la señal analógica 2, lo cual indica al código debe ser visualizada en pantalla. Apaga el resto de las banderas asociadas a las otras señales capturadas.

**botón Dig1_Flag:** Activa la bandera de la señal Digital 1, lo cual indica al código debe ser visualizada en pantalla. Apaga el resto de las banderas asociadas a las otras señales capturadas.

**botón Dig2_Flag:** Activa la bandera de la señal Digital 2, lo cual indica al código debe ser visualizada en pantalla. Apaga el resto de las banderas asociadas a las otras señales capturadas.

**botón Up:**
MoveUp(): desplaza la señal cuyo flag se encuentre activado, hacia arriba.

**botón Down:**
MoveDown(): desplaza la señal cuyo flag se encuentre activado, hacia abajo.

**botón Bigger:**
MakeBigger(): Aumenta la amplitud la señal cuyo flag se encuentre activado. 

**botón Smaller:**
MakeSmaller(): Reduce la amplitud la señal cuyo flag se encuentre activado. 

**botón Fast:**
MakeFast(): Aumenta la amplitud de la discretización temporal.

**botón Slow:**
MakeFast(): Reduce la amplitud de la discretización temporal.

**mouseReleased():** Función previa de processing existente para ser editada. Se activa al momento de soltar del botón del mouse cuando se ejecutó el click. Retorna el estado del botón a su estado por Default. En el caso de los botones de las señales, el mismo varía si fue previamente presionado o no para indicar que la señal está activa respecto a las demás.


Todas estas funciones manipulan una variable global que afecta de alguna manera la función graficada en paint(), luego se regresa a la función Draw() (Main de processing) para repetir el ciclo hasta que el usuario cierre la ventana generada (salir del programa).




