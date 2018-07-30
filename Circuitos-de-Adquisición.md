Para realizar la adquisición de datos,  se requiere de circuitos de acondicionamiento para las señales analógicas y digitales, además de un sistema de regulación de voltaje para los sensores y dispositivos a utilizar.

Adquisición Analógica: 

![](https://github.com/OscarEMoreno/EC3882_Proyectos2/blob/master/Imagenes/Adquisici%C3%B3n%20Anal%C3%B3gica.png)


Adquisición Digital: 

![](https://github.com/OscarEMoreno/EC3882_Proyectos2/blob/master/Imagenes/Adquisici%C3%B3n%20Digital.png)


Reguladores de Voltaje: 
(De 5V y de 3V)

![](https://github.com/OscarEMoreno/EC3882_Proyectos2/blob/master/Imagenes/Regulaci%C3%B3n%20Voltaje.png)




Una vez instalados estos circuitos, se procedió a medir las entradas pertinentes a las alimentaciones de los canales digitales (Figura 6 y Figura 7) y analógicos correspondientes (Figura 4 y Figura 5). A su vez, dicha medición se realizó considerando, tanto conectado como no conectado, un Diodo Zener en paralelo con la salida de ambos canales.
Los efectos para cada canal se presentan a continuación:

## Alimentación de los Canales Analógicos


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/medici%C3%B3n%20canales%20de%20alimentaci%C3%B3n/salida%20canal%20anal%C3%B3gico%20sin%20zener%20vs%20entrada.jpeg)

Figura 4: Salida Sin Zener VS Entrada para el Canal Analógico


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/salida%20canal%20analogico%20con%20zener%20vs%20entrada.jpeg)

Figura 5: Salida con Zener VS Entrada para el Canal Analógico


Como se puede apreciar, para la entrada sin Zener, la señal a la salida del sistema es igual a la introducida a la entrada, una señal sinusoidal. Por otra parte, con la inclusión del diodo Zener, se aprecia una ligera deformación en el semi-ciclo positivo, producto de la saturación generada por el mismo.
Al momento de incorporar los sensores analógicos, se debe tener en cuenta dicha diferencia. No obstante, al optar por usar un acelerómetro, ésta no será tan significativa pues lo importante es poder captar diferencias de tensión notorias al momento de medir los cambios de posición.


## Alimentación de los Canales Digitales


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/medici%C3%B3n%20canales%20de%20alimentaci%C3%B3n/salida%20canal%20digital%20sin%20zener%20vs%20entrada.jpeg)

Figura 6: Salida sin Zener VS Entrada para el Canal Digital


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/salida%20canal%20digital%20con%20zener%20vs%20entrada.jpeg)

Figura 7: Salida con Zener VS Entrada para el Canal Digital


Al igual que en el caso pasado, mientras que la salida sin Zener suele ser la esperada, considerando que para este caso es menor que la entrada introducida debido al divisor de tensión del circuito, la salida con él presenta una menor magnitud positiva. Para el caso de la señal digital, se manifiesta en pulsos menos elevados, es decir, de menor magnitud.
Para el caso de los sensores digitales a implementar, es importante asegurar que la tensión de salida pasa el umbral de medida requerido para que se pueda registrar la medida correctamente. De resto, siempre que no sobrepase el valor máximo admisible por el microcontrolador, y sea suficientemente elevada para ser registrada como _High_ la magnitud de los pulsos no es relevante.
