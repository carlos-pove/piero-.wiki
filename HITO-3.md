*1. Resolución en motores con encoder*

Trata de medir la posición y el movimiento de las ruedas de manera precisa. 
La resolución se define por el numero de pulsos por revolución. 

*2. Resolución angular y lineal*

Resolución angular= 360º/pulsos por revolución
Si se convierte a velocidad lineal y obtenemos la distancia mínima que el encoder puede detectar.

*3. Funcionamiento del Arduino en la lectura de pulsos*

El Arduino detecta cambios en la lectura del encoder, estos cambios representan pulsos y el Arduino los utiliza para calcular la posición y la velocidad. La frecuencia de lectura y el tiempo de muestreo del Arduino influyen en la precisión y resolución de la velocidad. 

*4. Limitaciones de resolución debido al tiempo de muestreo*

Si el Arduino lee los pulsos a una velocidad menos que a la que el encoder los genera, se perderán pulsos. 
Se producen errores de discretización, especialmente a mayores velocidades.

*5. Error de discretización y su origen*

Se debe a la limitación de la lectura del tiempo de muestreo del Arduino. 
Si la frecuencia de muestreo del Arduino es mas baja que la frecuencia de generación de pulsos del encoder se generan errores debido a la pérdida de información. 

*6. Resolución y velocidad de giro del motor.*

Depende de la velocidad del motor y de los pulsos por revolución del encoder.
A bajas velocidades el Arduino puede leer mejor cada pulso. 
A altas velocidades el tiempo entre pulsos disminuye y el Arduino no puede capturar todos los cambios aumentando los errores de discretización.

*7. Métodos de Reducción del error de discretización.*

Aumentando la frecuencia de muestreo del Arduino. 
Un encoder de alta resolución reduce el error de cuantización, y un tiempo de muestreo mas bajo le permite capturar más detalles del movimiento de la rueda. 

*8. Impacto del deslizamiento y la inercia de la rueda.*

Estos factores pueden afectar a la medición de la velocidad lineal. Si la rueda se desliza, el encoder registra pulsos sin un movimiento real. 
La inercia afecta a los cambios bruscos de velocidad y dirección donde pueden ocurrir errores transitorios. El encoder no puede registrar instantáneamente el nuevo valor debido a la inercia de la rueda. 

*9. Cálculo y análisis del error de cuantización.*

Ocurre a la representación digital de la posición y velocidad. El cada pulso el Arduino captura un cambio de estado discreto, lo que introduce un error de cuantización que depende de la resolución del encoder y el radio de la rueda. 
El error se puede estimar como la distancia lineal equivalente a un pulso lo que da una idea del límite de precisión del sistema.

*10. Pruebas experimentales para evaluar la resolución*

Se mide la velocidad lineal de la rueda a diferentes velocidades y se comparan a la salida con una referencia. 
Las pruebas ayudan a observar los efectos del error de discretización y cuantización en cada caso y ajustar parámetros como el tiempo de muestreo para poder mejorar la precisión 

