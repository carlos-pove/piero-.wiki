**Método de obtención de funciones de transferencia discretas:**

![image](https://github.com/user-attachments/assets/5e4210a3-3501-40f5-8d04-90aff233f35e)

![image](https://github.com/user-attachments/assets/c35ee76d-ca56-4e2a-a40d-5e3de528af25)

**Time plot rueda izquierda**

![Imagen de WhatsApp 2025-01-23 a las 03 00 53_c6bec380](https://github.com/user-attachments/assets/4bf6e3d6-a215-4b75-9c82-1f3e838aeb50)
![Imagen de WhatsApp 2025-01-23 a las 03 00 53_84da070b](https://github.com/user-attachments/assets/9640f20d-a5aa-4c22-8f32-593aef4d7c1b)

**Time plot rueda derecha**

![Imagen de WhatsApp 2025-01-23 a las 03 00 34_4d504eec](https://github.com/user-attachments/assets/aeade8e9-ee0e-4f7a-834b-6a27963d3349)
![Imagen de WhatsApp 2025-01-23 a las 03 00 35_e85603af](https://github.com/user-attachments/assets/7d5fa627-db8c-43a9-9b2a-794c1f600ff8)



![image](https://github.com/user-attachments/assets/3279933b-855a-4d0e-86a0-cd6b8750d574)

![image](https://github.com/user-attachments/assets/a20b1632-92b5-4a0e-a17a-f5bcc3c4ae91)

![image](https://github.com/user-attachments/assets/03b59cd1-8320-4161-9814-a07e4df0ca6c)



**Funciones de transferencia discretas:**

![image](https://github.com/user-attachments/assets/e2714019-90fe-4de3-acff-fd805b1b88dc)


**Elección Función de transferencia rueda izquierda:**

![Imagen de WhatsApp 2024-12-10 a las 04 52 36_0af1b803](https://github.com/user-attachments/assets/1820e982-3037-4d1f-90ea-f006a13815ef)

![Imagen de WhatsApp 2024-12-10 a las 04 52 51_7da64220](https://github.com/user-attachments/assets/74e2a293-b205-42b7-a361-a1037ed482ea)

En la rueda izquierda cogemos dos polos y un cero. Aunque es preferible no escoger ningún cero, es la que mejor se asemeja.


**Elección función de transferencia rueda derecha:**

![Imagen de WhatsApp 2024-12-10 a las 04 56 05_7fd64a3c](https://github.com/user-attachments/assets/333ff333-e1bb-4423-9e5d-37fa4a126d17)

![Imagen de WhatsApp 2024-12-10 a las 04 56 20_4ea3f1c0](https://github.com/user-attachments/assets/1ea14173-65da-4f5a-9531-c0f4d51431ef)

En la rueda derecha, aunque va un poco retrasada, tiene un mejor valor medio, ya que en las otras dos el valor medio intenta compensar la sobre oscilación, por lo que es más fiable

**Configuración PID cinemática Z:**

![image](https://github.com/user-attachments/assets/ff07d3ea-2ac6-47f2-928b-056a9d9f6801)

![image](https://github.com/user-attachments/assets/9b6e77d3-85bb-4f28-b21f-cea5c9ce1277)

**Configuración PID para modelo de posición:**

![image](https://github.com/user-attachments/assets/d9bb541b-c347-42a1-883c-6ca1fc59fce0)

![image](https://github.com/user-attachments/assets/3cbea91f-0955-4260-b2fc-a0bfcfd3b16e)

**Piero recorriendo un metro con el modelo de posición:**

https://github.com/user-attachments/assets/2fde1022-f6f9-4c42-aa6b-bb1ac0bcef22

**Configuración PID para el modelo de velocidad:**

![image](https://github.com/user-attachments/assets/30ef178b-f1e4-482e-b450-2b485e3d8caf)

**XY Graph simulando el modelo de velocidad para que Piero de una vuelta en 10s:**
![image](https://github.com/user-attachments/assets/0fc3dd47-b280-47f9-8d44-94b999a7105b)

**Vídeo donde Piero da una vuelta en 10s con el modelo de velocidad:**

https://github.com/user-attachments/assets/7808b5c9-6735-4f7a-a60a-665f9e784e9e

**Configuración del PID para el modelo posición angular:**

![image](https://github.com/user-attachments/assets/8650ccd0-7fba-4d6e-bfd3-b14a4d4605f3)

**Visualización de la simulación en XY Graph donde piero da una vuelta y mantiene su misma orientación:**
![image](https://github.com/user-attachments/assets/c4ffc9ab-4f28-47f6-a2fa-6308f4054cd6)

**Vídeo de Piero manteniendo su posición angular después de realizar un giro:**


https://github.com/user-attachments/assets/3f93caf4-407c-4154-b8fa-61516611aabd

**Señal de la velocidad lineal para Piero saliendo de clase:**
![image](https://github.com/user-attachments/assets/49a77b09-3a3e-42de-8cb0-ec2424d41616)


**Señal de la orientación para Piero saliendo de clase:**
![image](https://github.com/user-attachments/assets/2aec034b-9e64-4570-8972-1572397bd3f6)


**XY Graph de la simulación para Piero saliendo de clase:**
![image](https://github.com/user-attachments/assets/73096280-c360-41a4-a7b3-253e7b6952ae)

**XY Graph real para que Piero salga de clase:**

![image](https://github.com/user-attachments/assets/aa43253a-5158-4853-8153-e156468aa0d1)



**Video de Piero saliendo de clase:**

https://youtu.be/deJ0X0cX03w

**Experiencia Personal:**

Estimamos las funciones de transferencia en tiempo discreto, evaluando diferentes combinaciones de polos y ceros para cada rueda. Elegimos las funciones basándonos en su simplicidad, porcentaje de acierto y fiabilidad. Para la rueda izquierda, elegimos la función con dos polos y un cero, mientras que para la rueda derecha la de un polo y ningún cero. Estas funciones las implementamos en un nuevo modelo basado en las funciones de transferencias nuevas., configurando además todos los subprogramas necesarios para trabajar en tiempo discreto.

Se actualizó el controlador PID en cinemáticaZ, ajustando su dominio temporal a "discrete time" y resintonizándolo para cumplir con las especificaciones del HITO 3.

A continuación, desarrollamos un modelo de posición donde podremos introducir la consignia en metros, adaptando las unidades de velocidad y configurando los PID de cada rueda. Realizamos simulaciones y pruebas en Piero para validar el modelo. Posteriormente, ajustamos el modelo de velocidad, modificamos el PID y probamos Piero hardware.

Finalmente, creamos un modelo para controlar la posición angular de Piero, configurando un controlador más lento teniendo en cuenta que va a estar en el suelo en vez de en el aire, por lo que un tiempo de subida más lento será mas apropiado. Tras validar el funcionamiento con simulaciones y pruebas en el hardware ya podemos generar las señales para la velocidad lineal y orientación, finalizando con una simulación final de Piero saliendo de clase.

**Autoevaluación:**

7/10 ya que se ha realizado todas las tareas pedidas en este HITO aunque con algunas carencias como que Piero no se para al salirse de clase, sino que sigue andando hasta chocar con el primer obstáculo. Además he ha tenido que corregir el último giro para compensar la desviación que tiene al ir recto.


