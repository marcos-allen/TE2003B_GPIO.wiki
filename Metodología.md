## Diseño de la solución propuesta
---
### Objetivo <br>
-La solución fue diseñada con el objetivo de representar un contador hexadecimal (0 a F) utilizando un display de siete segmentos conectado a una Raspberry Pi mediante sus pines GPIO. Para ello, se desarrolló un script en Python que realiza el encendido y apagado secuencial de los segmentos del display de acuerdo con cada uno de los 16 caracteres del sistema hexadecimal
---
La metodología que se usó en este proyecto fue la siguiente:

1. **Preparación del entorno de trabajo:**
   - Se verificará que tanto la Raspberry Pi como el Arduino estuvieran correctamente alimentados y funcionales.
   - Se instalarán las herramientas necesarias en la Raspberry Pi (Para el uso de Python ``` pip install python ```.

2. **Definición de pines GPIO:**
   - Se seleccionaron y configuraron siete pines de la Raspberry Pi como salidas digitales, cada uno conectado a un segmento del display: a-g

3. **Codificación de dígitos:**
   - Para cada dígito, del 0 al F, se especificó qué segmentos deben estar encendidos o apagados para representar correctamente el carácter en el display.

4.  **Control de tiempo:**
   - Se utilizó la función ```sleep(1)``` para establecer una pausa de un segundo entre cada cambio de dígito, generando así un contador visible y legible

5.  **Ciclo infinito:**
   - El programa se ejecuta en un bucle ```while True ``` para que el contador se repita de forma indefinida.

4.  **Limpieza de pines:**
   - Se usó ```GPIO.cleanup()``` para resetear los pines después de cada ejecución de la función principal, garantizando seguridad en la operación del hardware

4. **Lectura de datos en la Raspberry Pi:**
   - Se emplea un script en Python para la realización del código.
   - Se mostrará el contador en el display una vez ejecutado el script

5. **Verificación:**
   - Se monitoreará la salida en el diplay de 7 segmentos para confirmar que cada uno de los dígitos, del 0 al F, se muestren correctamente. 


## Entradas y Salidas
---
### Entradas
   - Código Python con la activación de pines
   - Alimentación para la Raspberry Pi y el display
   - Configuración BCM para identificar los pines GPIO usados

### Salidas
   - Encendido secuencial de segmentos del display que representan el contador del 0 al F. Se muestra la transición visible de cada dígito en intervalos de un segundo

### Visualización
  - Visualización del contador en orden, sin errores. 


## Condiciones de operación del experimento
---

Las condiciones de operación del experimento son aquellas que se necesitan para operar y ejecutar de manera correcta el programa realizado. Estas son las siguientes:
- Se debe tener instaladas las herramientas necesarias para la ejecución del código en la Raspberry Pi.
- El sistema debe estar conectado correctamente según el diagrama de conexiones: cada segmento del display debe estar vinculado a su respectivo pin GPIO
- La Raspberry Pi debe tener habilitado el control de GPIO
- El display debe estar correctamente alimentado y el circuito debe incluir resistencias para proteger los componentes.
- También se requieren comandos de ejecución específicos para correr el script de ejecución:
   - Para Ejecutar script en Python: 
     ```$ python3 python uart.py ```
- Se necesita acceso a la terminal donde se ejecutará el programa.
-El script se ejecuta en un entorno continuo, lo que significa que el contador seguirá funcionando hasta que se interrumpa manualmente (CTRL+C o detención del script)

### Especificaciones del sistema

- **Dispositivo receptor:** Raspberry Pi 4  
- **Sistema operativo:** Raspbian Raspberry Pi OS (Legacy, 32-bit) Full, Debian Bullseye. 
- **Modo del sistema operativo:** 32 bits  
- **Arquitectura del procesador:** ARMv8  
- **Lenguaje usado en Raspberry:** Python 3  
- **Librerías empleadas:** 
`import RPi.GPIO as GPIO
import time`
