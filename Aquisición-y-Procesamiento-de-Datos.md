Para esta práctica, se procedió a plantear un modelo que permitiera la comunicación entre el DemoQE MC9S08QE128, micro-procesador de freescale, y la compuatadora. inicialmente se planteó realizar la prueba de comunicación haciendo uso del potenciómetro, puerto PTA1, pero después se cambió el puerto al PTF0 y se procedió a introducir una señal Sinusoidal a la entrada del mismo. Para lograr esto, primordialmente se estableció un protocolo de comunicación para el envío de los datos en ambos sentidos. el mismo consiste de lo siguiente:

**Protocolo de Comunicaciones**

El Protocolo Planteado consiste de la siguiente extructura

_El encabezado:_ constituido por un Byte que tiene la forma F#, donde F es una constante y # hace referencia al número de tramas enviadas en cada bloque.
****
__Las tramas:__ Como se desea enviar los datos completos capturados por cada senor y enviados a su canal correspondiente, tanto el canal digital, que tan solo requiere 1 bit, como el analógico, que contempla 12 bits por condiciones de diseño, se definen las tramas completas como pares de bytes. de esta forma, se puede enviar un conjunto de señales completas en cada trama. en la siguiente figura se muestra una especificación del Protocolo General. como se aprecia en la misma, el máximo de tramas posibles a enviar fundamentada en ese encabezado es de 15, destacando que el cero cuenta como no enviar ninguna trama.