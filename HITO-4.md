**Sistema contínuo**

Un sistema contínuo procesa señales que están definidas para cualquier instante de tiempo. Las variables de entrada y salida varían de forma continua con el tiempo.
Función de transferencia: H(s) = Y(s)/X(s), donde s= σ +jw, Y(s) -> Transformada de Laplace de salida del sistema, X(s) -> Transformada de Laplace de entrada del sistema


**Sistema discreto**

Procesa señales definidas únicamente en instantes discretos de tiempo, estas señales se obtienen mediante muestras de un sistema continuo.
Función de transferencia: H(z) = Y(z)/X(z), donde z = variable compleja del dominio Z , Y(s) -> Transformada Z de salida del sistema, X(s) -> Transformada Z de entrada del sistema.


**Transformada de Laplace**

Se usa para analizar sistemas contínuos. Convierte señales en el tiempo continuo a su representacion en el dominio s facilitando la resolución de ec. diferenciales. 

![image](https://github.com/user-attachments/assets/ad2bd808-c365-4184-8d33-330bc1300a1a)


**Transformada Z**

Es el equivalente discreto de la transformada de Laplace
Descripción: Transforma señales de tiempo discreto al dominio z.

![image](https://github.com/user-attachments/assets/b874290e-4c88-4f1b-ab05-f759ce59d651)


**Relación entre s y z**
obtener una relacion entre s y z permite transformar un sistema continuo en uno discreto y viceversa. Se conservan las propiedades dinamicas

Para pasar de continuo a dicreto -> 
![image](https://github.com/user-attachments/assets/69a5fab2-80ab-4edf-b734-341ad21b9b7f)

Para pasar de discreto a continuo -> 
![image](https://github.com/user-attachments/assets/7f3867b3-5dd0-4b1e-8345-fc4e0892e28e)

**Estabilidad**

Sistema continuo -> El sistema es estable si todos los polos de su función de transferencia tienen partes reales negativas.

Sistema discreto -> El sistema es estable si todos los polos estan dentro de la unidad.

**Tiempo de respuesta**

Sistema continuo -> El tiempo de respuesta está relacionado con los polos en el plano s. Los polos mas cercanos al eje imaginario indican respuestas más lentas.

Sistema discreto -> El tiempo de respuesta depende de la posición de los polos en el plano z. Los polos cercanos al origen tienen respuestas más rápidas.





