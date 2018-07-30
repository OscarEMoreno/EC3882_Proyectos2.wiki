**Futuro del Proyecto**

En esta página se explica la propuesta planteada inicialmente y nuestros objetivos futuros.  


## **RESUMEN**

En el presente trabajo se expone una propuesta basada en los parámetros establecidos previamente para el proyecto, con una utilidad a muchos niveles diferentes, sobre todo el industrial. La automatización siempre es un objetivo en grandes industrias que beneficia en términos de costo y tiempo el proceso productivo y, aunque en algunos casos no es la mejor opción hacerlo, suele ser de mucha utilidad el manipular los artefactos o dispositivos a emplear con un elemento externo que asegure mantener de forma precisa el agarre sobre el mismo, así como la ejecución de movimientos y operaciones. En el presente trabajo se pretende desarrollar una forma automatizada de separar objetos por su color mediante un elemento clásico de esta área de la mecatrónica: un brazo robótico. El mismo será un prototipo a pequeña escala de lo que se pudiese implementar industrialmente. Aquí se expone la idea inicial planteada para el sistema completo.



## **OBJETIVOS**

### **General**
Desarrollar un sistema controlado por un usuario que permita la recolección objetos cuadrados de dimensiones pequeñas mediante un brazo robótico previamente construido para su posterior identificación de color y almacenamiento en un recipiente predestinado.

### **Específicos**

•Definir un circuito que proporcione el control manual de los grados de libertad propios del brazo robótico para tomar los objetos y colocarlos en sus respectivos repositorios.

•Postular un sistema independiente a control manual del brazo robótico que permita el accionamiento en ambos sentidos de las pinzas del mismo.

•Desarrollar un Sistema de detección de colores que permita identificar si los objetos que pasan a través del mismo son Rojo, Verde, Azul, Blanco, Negro o de otro color.

•Establecer un mecanismo de detección de entrada y salida de objetos que permita llevar un conteo propio a cada repositorio de la cantidad de objetos colocados, así como si el mismo se llenó o no.


**DESCRIPCIÓN DEL SISTEMA GLOBAL**

El sistema consiste de un cuerpo actuador, encargado de la recolección de los objetos, un cuerpo identificador encargado de determinar el color del objeto y un cuerpo almacenamiento cuya función es llevar un conteo de la cantidad de objetos introducidos en el recipiente. Por simplicidad se procederá a explicar cada uno de estos de manera independiente y luego se acoplarán entre todos.

Inicialmente el módulo actuador se propuso diseñarse de forma automatizada, pero como el brazo robótico fue construido con motores DC, se decidió optar por una solución manipulada por un usuario mediante sensores. Para este módulo se plantea inicialmente el uso de un Acelerómetro de 3 ejes que permita controlar los 2 grados de libertad de la base del brazo robótico y el grado de libertad del codo; mientras que, para controlar la pinza se sugiere usar 2 Sensores de Efecto Hall: uno para abrir la pinza y el otro para cerrarla. Estos sensores serán activados mediante un Imán que poseerá el usuario del mecanismo, de esta forma se podrá controlar el cerrar la pinza solo hasta atajar el objeto y abrirla para soltarlo. El grado de libertad correspondiente a la rotación de la pinza se mantendrá estático por fines de simplicidad en base al tiempo de ejecución de la propuesta. En caso de requerirse este último grado de libertad se implementaría la misma solución propuesta para la pinza. (ver Figura A)


***
![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Pic/2018-05-16_112659.png)

                                      Figura A: Brazo Robótico a Implementar

El módulo de identificación de color consiste sencillamente en un Sensor de Proximidad y un Sensor Óptimo o de luz. La función del Sensor de Proximidad es identificar cuándo el objeto cuyo color se desea registrar se encuentre a una distancia dentro del rango de operación del Sensor Óptico, accionando el mismo para que haga una medición en condiciones adecuadas. Este último enviará los datos a la computadora donde será almacenado. Dependiendo del Sensor utilizado puede ser requerido un procesamiento posterior de la señal a través de la computadora o puede hacerse directamente mediante la implementación de un circuito lógico que directamente identifique el color asociado a la señal recibida. En caso de lograr implementar esta segunda opción, se procederá a realizar la señalización del color mediante una configuración de LEDs.

El módulo de Almacenamiento consiste fundamentalmente de un reservorio vertida cuya abertura debe ser congruente con la forma y dimensiones de los objetos de prueba. Sobre dicha entrada se posicionará un sensor láser que permita llevar un conteo de los objetos entrantes. Dicho conteo consiste en llevar una cuenta de las interrupciones del láser, que será ocasionadas por los objetos a introducir. Adicionalmente se plantea, de manera opcional, el incorporar una advertencia para el caso en que se llene el recipiente basada en un tiempo muy largo de interrupción de la señal del láser (por ejemplo, 5 segundos) que al ocurrir abra el circuito asociado al módulo actuador para que no se pueda continuar con las operaciones hasta vaciar el contenedor. En caso de no poder configurar el sistema adecuadamente con el proximitor, se puede reemplazar por un sensor ultrasónico con las capacidades requeridas.

Entrelazando cada una de estas etapas se desarrolla el diagrama de bloques presente en la figura B. cabe destacar que, para fines prácticos del proyecto y considerando la limitación por tiempo predispuesta, el módulo de identificación, así como la incorporación del sensor láser en el módulo de recolección son completamente opciones pues el objetivo principal es el control del brazo robótico por un usuario.


![](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Pic/diagrama%20de%20bloques.png) 

Figura B: Diagrama de Bloques del Planteamiento Inicial

Cabe destacar que, en el diagrama de bloques, el óvalo que encierra la palabra “ó” entre un regulador de tensión para alimentar el brazo robótico y las baterías cuya finalidad es la misma, es colocado porque aún se encuentra en evaluación ambas opciones de alimentación para este dispositivo. Sin embargo, al igual que el resto del circuito el brazo robótico estará controlado por un Switch manual incorporado entre la alimentación y sus terminales correspondientes para ésta. No obstante, el tener una fuente de alimentación concreta para todo el circuito puede ser la opción más rentable.
A continuación, se presenta una tabla con el listado de sensores requeridos y las posibles opciones dentro de los modelos accesibles por el laboratorio. Del siguiente listado, los sensores que enviarán una señal analógica al DemoQE son aquellos denotados con la letra A, mientras que los que enviarán una señal digital se denotan con la letra D.

 

