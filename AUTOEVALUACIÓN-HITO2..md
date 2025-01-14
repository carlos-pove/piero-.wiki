**vídeo zonas muertas y saturación:** 


https://github.com/user-attachments/assets/2dd3540b-750b-4a9b-9803-107bde5cb0b6




**valores de zona muerta para los dos motores:** 
![foto 1](https://github.com/user-attachments/assets/defca301-165a-49cf-8632-62cc88fccb2e)

![image](https://github.com/user-attachments/assets/0a2dfe3a-a31b-4ed7-ae81-c61e4fd1feb3)

**Vídeo del proceso de identificación:**

https://github.com/user-attachments/assets/341b530c-e3c0-45aa-80c6-13d9be1bedaa



**Funciones de transferencia obtenidas:**
![image](https://github.com/user-attachments/assets/11514b73-aa58-4e9b-99c3-76ad08cf215b)

**Vídeo del control de BA con el robot moviéndose en línea:**


https://github.com/user-attachments/assets/dea5a1b2-9e89-4b4b-8b3d-f31258380e82

**Experiencia personal:**
El comienzo del hito es verificar los tics por revolución de los motores, para ello hemos creado un subprograma llamada encodersCP. Para minimizar los errores en la medición, se han realizado 10 vueltas por motor, calculando el promedio de tics. Además comprobamos el sentido de giro de los motores para asegurar lecturas correctas. Con los tics  podremos sacar la velocidad y los metros que recorren las ruedas. 

El siguiente paso es determinar las zonas muertas y saturación de los motores .Para ello, generamos una señal en forma de rampa y la reproducimos en los motores, permitiéndolo identificar los rangos de señal en los que no hay respuesta (zona muerta) y saturación. A su vez aparece una tabla de datos en "workspace" que representa una calibración de los motores. Nos indica la velocidad de cada motor para distintos valores de PWM. Con esta tabla crearemos un modelo de bucle abierto donde Piero debería de ir en línea recta si no hay perturbaciones, ya que no dispone de la capacidad para corregirlos. 

Para obtener un modelo de las funciones de transferencia de los motores, generamos una rampa de identificación y la reproducimos en Piero, logrando que los valores se reflejaran en "workspace". Con estos datos, utilizamos la aplicación "System identification" para calcular las funciones de transferencia de cada motor y crear un modelo basado en ellas. 


**Autoevaluación: **
8/10 ya que se han comprendido las tareas a realizar y realizado con éxito cada una de ellas. 



