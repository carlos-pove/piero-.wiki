**Sincronización motor izquierdo:**

![image](https://github.com/user-attachments/assets/1ab8fbd3-c4ad-4dcd-9436-e068cef8313f)

![image](https://github.com/user-attachments/assets/e665e34f-4075-4c20-b3df-5d0cc3226f6c)

**Sincronización motor derecho:**

![image](https://github.com/user-attachments/assets/df278f7b-c9cc-4590-9ecb-39cfd079d1b2)

![image](https://github.com/user-attachments/assets/d24b7857-8efb-4801-b622-81256c8cd83b)

**Vídeo con Piero haciendo correcciones frente a perturbaciones de velocidad:**


https://github.com/user-attachments/assets/f3d644ca-4faf-4aa8-a1c5-34586ca78b72

**Piero dando una vuelta en diez segundos:**


https://github.com/user-attachments/assets/45a55cf2-dced-4ecd-87e8-d4a4a4aebabb



**Experiencia personal:**

Se ha diseñado un control de bucle cerrado para corregir el error de los motores. Para ello, se creó un modelo con controladores PID en paralelo (Rizq y Rdcha), facilitando su sintonización. Dentro del módulo PID, se ha utilizado el controlador PI ajustándolo con la herramienta "tune", modificando el tiempo de subida y la robustez hasta obtener parámetros que cumplan las especificaciones. Fue crucial equilibrar los controladores, ya que diferencias en los parámetros (tiempo de subida y robustez) puede provocar que al dar una consigna un motor llegue antes que el otro provocando un movimiento de giro no deseado.

Finalmente, se ha desarrollado un modelo con una entrada de velocidad lineal y angular, que incluye un subsistema cinemático inverso y directo, uno del modelo previo y otro de odometría. Con este modelo, se ha logrado que Piero describa una circunferencia en 10 s, ajustando la velocidad angular a 2*pi/10 rad/s.

**Autoevaluación**

8/10 Se han realizado y documentado las tareas necesarias para este hito correctamente. 