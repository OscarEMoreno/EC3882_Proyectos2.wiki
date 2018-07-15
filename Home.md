**PLJ Robotics**

OBJETIVOS

General

Desarrollar un sistema que permita la recolección objetos de dimensiones pequeñas mediante el uso de un brazo robótico controlado por un usuario.

Específicos
• Definir un circuito que proporcione el control manual de los grados de libertad propios del brazo robótico para tomar los objetos y colocarlos en sus respectivos repositorios. 
•Postular un sistema independiente a control manual del brazo robótico que permita el accionamiento en ambos sentidos de las pinzas del mismo. 

DESCRIPCIÓN DEL SISTEMA GLOBAL

El sistema consiste principalmente de un cuerpo actuador, encargado de la recolección de los objetos.  Inicialmente el módulo se propuso diseñarse de forma automatizada, pero como el brazo robótico fue construido con motores DC, se decidió optar por una solución manipulada por un usuario mediante sensores. Para este módulo se plantea inicialmente el uso de un Acelerómetro de 2 ejes que permita controlar los grados de libertad de la base del brazo robótico y el codo. Mientras que, para controlar la pinza se sugiere usar 2 Sensores de Efecto Hall: uno para abrir la pinza y el otro para cerrarla. Estos sensores serán activados mediante un Imán que poseerá el usuario del mecanismo, de esta forma se podrá controlar el cerrar la pinza solo hasta atajar el objeto y abrirla para soltarlo. El grado de libertad correspondiente a la rotación de la pinza se mantendrá estático por fines de simplicidad en base al tiempo de ejecución de la propuesta. En caso de requerirse este último grado de libertad se implementaría la misma solución propuesta para la pinza. (ver Figura A)