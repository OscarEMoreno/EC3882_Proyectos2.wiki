## Sensores

### **Sensores Analógicos**
**Acelerómetro de 2 ejes:** conforme se mueve el mismo, se genera un voltaje entre 0 y 3 voltios.

        Grados de libertad: * Eje x: corresponde a la rotación sobre el eje paralelo a los cables conectados a su entrada
                            * Eje y: corresponde a la rotación de arriba a abajo tomando como punto de rotación el punto de conexión de los cables.
           
El datasheet lo puede encontrar [Aquí](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/DataSheets/MMA6231Q.pdf)


![Aceletrómetro de 2 ejes](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/Pic/Acelerómetro.jpeg)

### **Sensores Digitales**

* **Sensores de Efecto Hall:** conforme se acerca un campo magnético, dependiendo de su intensidad según el umbral establecido, pueden salir 0 voltios o 5 voltios. El datasheet del mismo se encuentra [Aquí](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/DataSheets/HAL504.pdf)

![Sensores de Efecto Hall](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/Pic/Sensor%20de%20Efecto%20Hall.jpeg)


### **Dispositivos**

* **Brazo Robótico:** Compuesto por 5 grados de libertad: base, codo, hombro, muñeca y pinza. El mismo se encontraba inicialmente controlado por un control con 5 palancas. El Manual de instrucciones se encuentra [Aquí](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/DataSheets/045947-an-01-ml-Robota_KSR10_USB_interf_en_nl_fr_es_de.pdf)

![Brazo Robótico](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/Pic/Brazo.jpg)


![Grados de Libertad del brazo robótico](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/Pic/Grados%20de%20Libertad%20del%20Brazo%20Robótico.png)


* **Regulador de 5 voltios LM294:** permite mantener una entrada de voltaje de 5 Voltios a todos los dispositivos conectados a este. El datasheet del mismo se encuentra [Aquí](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/DataSheets/lm294.pdf)

* **Regulador de 3 voltios LM317:** permite mantener una entrada de voltaje de 3 Voltios a todos los dispositivos conectados a éste. El datasheet del mismo se encuentra [Aquí](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/DataSheets/lm317.pdf)


* **Driver para motores L293D:** permite controlar la dirección de los motores a partir de una entrada introducida. para este caso la alimentación del puente H es de 5V y de la circuitería lógica son 5 voltios, con un PWM de 65% de ciclo de trabajo. El datasheet del mismo se encuentra [Aquí](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/DataSheets/l293d.pdf)


![Driver L293D](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/Entrega%20Final/Pic/L293D.jpeg)


![Puertos del L293D](https://github.com/WillCh94/EC3882_BrazoRobotico/blob/master/L293D-with-motors-768x362.png)

Todos los datasheets puede verse en [este link](https://github.com/WillCh94/EC3882_BrazoRobotico/tree/master/Entrega%20Final/DataSheets)
 
