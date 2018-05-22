Para esta práctica, se procedió a plantear un modelo que permitiera la comunicación entre el DemoQE MC9S08QE128, micro-procesador de freescale, y la compuatadora. inicialmente se planteó realizar la prueba de comunicación haciendo uso del potenciómetro, puerto PTA1, pero después se cambió el puerto al PTF0 y se procedió a introducir una señal Sinusoidal a la entrada del mismo. Para lograr esto, primordialmente se estableció un protocolo de comunicación para el envío de los datos en ambos sentidos. el mismo consiste de lo siguiente:

**Protocolo de Comunicaciones**

El Protocolo Planteado consiste de la siguiente extructura

_El encabezado:_ constituido por un Byte que tiene la forma F#, donde F es una constante y # hace referencia al número de tramas enviadas en cada bloque.

__Las tramas:__ Como se desea enviar los datos completos capturados por cada sensor y enviados a su canal correspondiente, tanto el canal digital, que tan solo requiere 1 bit, como el analógico, que contempla 12 bits por condiciones de diseño, se definen las tramas completas como pares de bytes. de esta forma, se puede enviar un conjunto de señales completas en cada trama. en la siguiente figura se muestra una especificación del Protocolo General. como se aprecia en la misma, el máximo de tramas posibles a enviar fundamentada en ese encabezado es de 15, destacando que el cero cuenta como no enviar ninguna trama.
****

![](https://github.com/OscarEMoreno/EC3882_Proyectos2/blob/master/ProtocoloComunicacion.png)

Figura A: Protocolo de comunicación implementado.


**Comunicación entre DemoQE y PC vía puerto serial**


Para esta fase, se procedió a enviar un mensaje desde el DemoQE a la pc. Dicho mensaje consistía en una señal sinusoidal proveniente del generador de funciones que, a través del puerto F0, cuyo correspondiente pin de salida es el 18. Para fines prácticos, el protocolo de comunicación implementado en esta etapa consistía de un cabezero F2, el cual señalaba que solo se enviarían 2 tramas durante la experiencia.


![](https://github.com/OscarEMoreno/EC3882_Proyectos2/blob/master/Asignacion%20de%20Pines.jpg)

Figura B: Asignación de Pines


**Resultados**
![](https://github.com/OscarEMoreno/EC3882_Proyectos2/blob/master/sin_bajFrec.png)
Figura C: Señal Sinusoidal.

![](https://github.com/OscarEMoreno/EC3882_Proyectos2/blob/master/cuadrada.png)
Figura D: Señal Cuadrada.

![](https://github.com/OscarEMoreno/EC3882_Proyectos2/blob/master/triangular.png)
Figura E: Señal Triangular.