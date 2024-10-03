***

>_**1. Arduino Mega 2560**_: Dispositivo fácil de programar y económico. Tiene numerosas salida y entradas y es capaz de realizar proyectos complejos.


_Características:_
- Voltaje de entrada recomendado: 7-12 V
- Entradas/salidas digitales: 54 pines (15 de ellos pueden ser usados como PWM)
- Entradas analógicas: 16
- Pines de UART: 4
- Memoria Flash: 256 KB
- SRAM: 8KB
- EEPROM: 4KB
- Frecuencia de reloj: 16 MHz
- Corriente máxima por pin: 20mA

_Descripción de los pines utilizados:_

- Alimentación del Arduino Mega 2560
- Vin (Fuente de 7-12V)
- GND

_Pines digitales_
- D8 Pin PWM -> Velocidad Motor 1
- D9 y D10 -> Dirección Motor 1 
- D2 y D3 -> Lectura Encoder Motor 1
- D11 -> Velocidad Motor 2
- D12 y D13 -> Dirección Motor 2 
- D4 y D5 -> Lectura Encoder Motor 2
- D49, D51, D53 -> Señal Led RGB

_Pines analógicos:_
- A0 -> Sensor 1
- A1 -> Sensor 2
- A2 -> Sensor Batería 



>_**2. Driver de Potencia L298N**_

Se utiliza para poder controlar dos motores de corriente continua. Para ello necesitamos pines digitales para controlar la dirección de los motores y pines PWM para controlar sus velocidades. 

- OUT 1 Motor 1 (+)
- OUT 2 Motor 1 (-)
- OUT 3 Motor 2 (+)
- OUT 4 Motor 2 (-)
- ENA Pin PWM para controlar la velocidad del Motor 1 
- ENB Pin PWM para controlar la velocidad del Motor 2 
- IN1, IN2 Control dirección Motor 1
- IN3, IN4 Control dirección Motor 2 
- GND Conectar a GND del arduino
- 12V Jumper Se alimenta el regulador y el arduino con la misma fuente de alimentación de 7-12V
- Salida +5V (Jumper)
- Entrada +5V (Jumper Retirado)



>_**3. Motores y ruedas**_  

Utilizaremos dos motores de corriente continua que incorporan un Encoder cada uno. Con el Encoder se puede medir la velocidad, posición y dirección de giro de los motores.

_Conexiones:_ 

- OUT1, OUT2, OUT3 Y OUT4 -> conexiones del regulador de potencia con el que se alimentan estos motores. 
- ENA y ENB -> Control de velocidad de los motores.
- IN1, IN2, IN3, IN4 -> Control de dirección de giro de los motores. 




>_**4. Sensor de distancia láser VL530X**_

Dispositivo compacto de poco consumo que permite al arduino obtener información precisa acerca de objetos cercanos. Este sensor mide la distancia entre el sensor y un objeto al calcular el tiempo que tarda un pulso de luz láser en llegar al objeto y regresar. 

_Conexiones:_ 

- Vin -> Alimentación (2,6V-5,5V)
- GND 
- SCL Línea de reloj para la comunicación
- SDA Línea de datos para la comunicación 
- XSHUT -> Pin para encender o apagar el sensor



>_**5. Sensor de ultrasonidos US-016**_

Dispositivo más voluminoso aunque más preciso que el sensor anterior. Mide distancias utilizando ondas de ultrasonido.
_Conexiones:_
- VCC -> Alimentación (5V)
- GND
- TRIG/TX -> Pin para activar la señal ultrasónica. Se conecta a un pin digital del arduino. 
- ECHO -> Pin de salida que emite un pulso directamente proporcional al tiempo de retorno del ultrasonido. Se conecta a un pin digital del arduino.


_**6. Sensor de batería DCO-25**_
Permiten controlar y monitorizar con precisión el voltaje de trabajo. Se basa en un divisor de tensión para lograr una alimentación de 5V.

_Conexiones:_

- Vcc (3.3V-5V)
- GND
- S -> Pin de salida conectado a un pin analógico del arduino
- Batería -> Conectar el terminar positivo de la batería al sensor y el terminal negativo a GND 





>_**7. Led RGB**_
Permite informar de los estados del programa, consume poco y es compacto. 

_Conexiones:_

- GND
- R
- G
- B


>_**8. Cableado e interruptor**_

Permiten realizar las conexiones entre los dispositivos. Están adaptador a para conexiones con arduinos y baja potencia.
El interruptor permite cortar la alimentación del circuito.





>_**9. Baterías y cargador de baterías **_
Permiten alimentar el equipo sin conectarse a la red y recargarlas si se agota la batería.




>_**10. Mecanizado** :_
Se necesita una carcasa para proteger y organizar los componentes, además de una tornillería para Ajustar los componentes a la carcasa. 

>_**ENLACE VIDEO TUTORIAL** :_
https://youtu.be/gFv8reBASm4


