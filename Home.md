## Welcome to the TE2003B_GPIO wiki!

**Elaborado por:** <br>
Tania Sofia Arrazola Bello | A01738124<br>
Marcos Allen Martínez Cortés | A01737939<br>
José Eduardo Sánchez Martínez | A01738476<br>

***

## Descripción
El objetivo de la actividad almacenada en este repositorio es operar y configurar los pines de propósito general (GPIO) de la Raspberry Pi 4 a través de la programación de un contador ascendente de 0 a F con un display de siete segmentos.

El desarrollo cuenta con las siguientes características:
* Se definieron al menos siete pines de propósito general como salidas digitales.
* Se conectó cada salida digital al display de siete segmentos.
* Las transiciones entre los dígitos del contador duran un segundo.

Las herramientas empleadas incluyen la Raspberry Pi 4, un display de siete segmentos junto con otros elementos para su conexión, y Python 3 en la Raspberry Pi 4 junto con las librerías `RPi.GPIO` y `time`.

Por otro lado, para garantizar la validez de los resultados, se documentará el proceso de conexión, el código usado y se verificará en los resultados que todos los dígitos aparezcan correctamente en el display y en orden. Además, las condiciones del sistema, como el sistema operativo, arquitectura y versiones utilizadas, se especificarán para asegurar la reproducibilidad del experimento

***

### Evidencia de la actividad
Como evidencia de la actividad, se **documenta** a continuación:
* La forma en la que se conectó cada elemento de la práctica.
* El código empleado para verificar la funcionalidad de cada uno de los dieciséis dígitos preestablecidos en el contador.
* Los resultados visualizados en el circuito construido.