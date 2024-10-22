*1. ¿Qué son las ecuaciones diferenciales?*

En el contexto de motores DC, las ecuaciones diferenciales representan cómo las variables del sistema, como la corriente o la velocidad angular, evolucionan con el tiempo.

*2. Ecuaciones diferenciales eléctricas y mecánicas para nuestro caso.*

Ecuación mecánica: 
Ecuación eléctrica 

*3. Constantes usadas.*

- R (resistencia): 5.2 ohm
- L (inductancia): 0.0009381H
- J (momento de inercia): 0.0072Kg*m^2
- B (fricción): 0.0389 Nm/(rad/s)
- K (constante): 0.893174112165V/(rad/s)

*4. ¿Qué es la transformada de Laplace?*

La Transformada de Laplace es una herramienta matemática que transforma una ecuación diferencial en una ecuación algebraica más sencilla de resolver.

*5. ¿Cómo introducir las ecuaciones diferenciales en simulink?*

Lo primero es despejar la derivada de mayor grado. 

*6. ¿Cuáles son los bloques usados en simulink?*

- Gain: Bloque de ganancia. 
- Integrator: Integradores. 
- Sum: Bloque de suma.
- Step: Escalón para representar y simular el circuito.

*7. ¿Qué bloque se usa para mostrar la salida?*

Se utiliza el bloque "Scape"

*8. ¿Para que sirve cada bloque?*

- Gain: Para multiplicar constantes. 
- Integrator: Para integrar funciones.  
- Sum: realizar operaciones aritméticas como sumas o restas.
- Step: Para proporcionar un paso entre 2 niveles en un tiempo específico.

*9. ¿Cómo convertirlo en un subsistema?*

Seleccionando todo el programa, pulsamos el botón derecho del ratón y seleccionamos "subsystem reference" y  convertimos el circuito que hemos hecho en un mismo bloque con una entrada y diferentes salidas. 

*10. ¿Para qué sirve este trabajo?* 

Para ver como responde el motor según las entradas,  para ver si cumple con los requisitos con el hardware real y poder optimizarlo.
