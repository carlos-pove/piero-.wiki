*1. Velocidad lineal de las reudas*

Se calcula con la fórmula v=w*r don de w es la velocidad y r el radio de la rueda. La precisión de v depende de la precisión con la que se mide w. 
17.8rad/s * (0.065/2) = 0.58m/s

*2. Resolución de medición*

La resolución de la velocidad angular depende del sensor usado, como un encoder. Para un encoder con PPR (pulsos por revolución), la resolución de w es: Aw = 2*pi/PPR *t. Donde t es el tiempo de muestreo y PPR es 360 por vueltas del rotor.

*3. Efecto del Encoder*

Un encoder digital solo puede medir ciertos valores discretos de w, lo que introduce un límite en la precisión. Cuánto mayor sea el nº de pulsos por revolución, mejor será la resolución.

*4. Conversión de velocidad angular a lineal*

Cualquier errror en la medida de w se transmite a v a través del factor multiplicativo r (radio de las ruedas). Es importante considerar este efecto para analizar la precisión de v. El pulso de la velocidad lineal es la distancia mínima que detactará el encoder. 

*5. Error de discretización*

Ocurre cuando se convierte las ecuaciones de interés en un sistema discreto de ecuaciones algebraicas, con la finalidad de aproximar los resultados. (La velocidad de una rueda que cambia con el tiempo y un sistema discreto que actualiza el valor en intervalos específicos), se pierde información.

*6. Origen del error de discretización.*

Tiempo de muestreo insuficiente: Si el tiempo de muestreo no es sufuciente pequeño, se pueden perder detalles de alta frecuencia, haciendo énfasis en el apartado anterior. 

Cuantización del sensor: Los sensores como los encoders digitalizan la señal en pasos discretos.

*7. Tiempo de muestreo adecuado*

usa el criterio de Nyquist: El tiempo minimo de muestreo debe de ser al menos el doble que la frecuencia mas alta del sistema. Un tiempo de muestro menor reduce el error de discretización, pero aumenta el costo computacional.

*8. Modelo continuo vs modelo discreto*

Simula ambos modelos en Simulink. COmpara las respuestas para identificar las diferencias en precisión y evitar el impacto del error de discretizazción.

*9. Configuración en Simulink*

Ajusta el tiempo de muestreo en el papel de parámetros de Simulink. En Simulink podemos usar el bloque "Model Discretizer" para reemplazar selectivamente bloques continuos con equivalentes discretos. 

*10. Validación de resultados*

realiza simulaciones y usa herramientas de análisis (como los scopes) para observar la velocidad de las ruedas. Evalúa el impacto de error de discretización y ajusta los parámetros según sea necesario para mejorar la precisión. 