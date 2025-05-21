El código empleado para verificar la funcionalidad de cada uno de los dieciséis dígitos preestablecidos en el contador fue desarrollado en el lenguaje de programación Python y se desglosa a continuación.

## Librerías
El código presentado comienza con la importación de dos librerías, `RPi.GPIO as GPIO` que permite la configuración de los pines de propósito general, y `time` que permite el uso de la función `sleep()` para controlar la duración de las transiciones del contador.
``` python
import RPi.GPIO as GPIO
import time
```
## Función main
Después se desarrolla la función main, que contiene la configuración de los pines y la ejecución del contador.
``` python
def main():
```
### Configuración de los pines
La función main comienza con la configuración de los pines GPIO; aquí se establece el modo BCM (Broadcom SOC Channel), el cual nos permite configurar los pines utilizando la numeración interna, que se puede encontrar en la numeración como GPIOx, donde x corresponde a la numeración de los pines GPIO. Después, se declaran variables que corresponden a los pines GPIO utilizados, el nombre de dichas variables corresponde al segmento del display. Al final de la configuración se establece que dichos pines serán utilizados como salidas `GPIO.setup(a, GPIO.OUT)`.
``` python
    GPIO.setmode(GPIO.BCM)
    GPIO.setwarnings(False)
    a = 6
    b = 13
    c = 19
    d = 26
    e = 16
    f = 20
    g = 21
    GPIO.setup(a, GPIO.OUT)
    GPIO.setup(b, GPIO.OUT)
    GPIO.setup(c, GPIO.OUT)
    GPIO.setup(d, GPIO.OUT)
    GPIO.setup(e, GPIO.OUT)
    GPIO.setup(f, GPIO.OUT)
    GPIO.setup(g, GPIO.OUT)
```
### Control del contador
Posteriormente, se encuentran agrupadas y etiquetadas las líneas correspondientes al control de cada dígito del contador. La estructura general es la siguiente:
``` python
    # 0
    GPIO.output(a, 1)
    GPIO.output(b, 1)
    GPIO.output(c, 1)
    GPIO.output(d, 1)
    GPIO.output(e, 1)
    GPIO.output(f, 1)
    GPIO.output(g, 0)
    time.sleep(1)
```
Dicha estructura es utilizada para cada dígito del contador, en esta se manda como salida un 0 (apagar) o un 1 (encender) para cada segmento del display y en conjunto formar los números y letras correspondientes al contador como se muestra en la imagen (a excepción del número 7 y la letra c, cuyas versiones se pueden encontrar en la sección de resultados). Y, `time.sleep(1)` permite que las transiciones entre los dígitos del contador duren 1 segundo, al suspender la ejecución del programa durante el tiempo especificado.
![digits](https://github.com/user-attachments/assets/76b3fb1a-acd1-4234-97b3-a69f9e71635f)
El resto de los dígitos se elabora de la manera antes mencionada, como se muestra a continuación.
``` python
    # 1
    GPIO.output(a, 0)
    GPIO.output(b, 1)
    GPIO.output(c, 1)
    GPIO.output(d, 0)
    GPIO.output(e, 0)
    GPIO.output(f, 0)
    GPIO.output(g, 0)
    time.sleep(1)
    # 2
    GPIO.output(a, 1)
    GPIO.output(b, 1)
    GPIO.output(c, 0)
    GPIO.output(d, 1)
    GPIO.output(e, 1)
    GPIO.output(f, 0)
    GPIO.output(g, 1)
    time.sleep(1)
    # 3
    GPIO.output(a, 1)
    GPIO.output(b, 1)
    GPIO.output(c, 1)
    GPIO.output(d, 1)
    GPIO.output(e, 0)
    GPIO.output(f, 0)
    GPIO.output(g, 1)
    time.sleep(1)
    # 4
    GPIO.output(a, 0)
    GPIO.output(b, 1)
    GPIO.output(c, 1)
    GPIO.output(d, 0)
    GPIO.output(e, 0)
    GPIO.output(f, 1)
    GPIO.output(g, 1)
    time.sleep(1)
    # 5
    GPIO.output(a, 1)
    GPIO.output(b, 0)
    GPIO.output(c, 1)
    GPIO.output(d, 1)
    GPIO.output(e, 0)
    GPIO.output(f, 1)
    GPIO.output(g, 1)
    time.sleep(1)
    # 6
    GPIO.output(a, 1)
    GPIO.output(b, 0)
    GPIO.output(c, 1)
    GPIO.output(d, 1)
    GPIO.output(e, 1)
    GPIO.output(f, 1)
    GPIO.output(g, 1)
    time.sleep(1)
    # 7
    GPIO.output(a, 1)
    GPIO.output(b, 1)
    GPIO.output(c, 1)
    GPIO.output(d, 0)
    GPIO.output(e, 0)
    GPIO.output(f, 0)
    GPIO.output(g, 1)
    time.sleep(1)
    # 8
    GPIO.output(a, 1)
    GPIO.output(b, 1)
    GPIO.output(c, 1)
    GPIO.output(d, 1)
    GPIO.output(e, 1)
    GPIO.output(f, 1)
    GPIO.output(g, 1)
    time.sleep(1)
    # 9
    GPIO.output(a, 1)
    GPIO.output(b, 1)
    GPIO.output(c, 1)
    GPIO.output(d, 1)
    GPIO.output(e, 0)
    GPIO.output(f, 1)
    GPIO.output(g, 1)
    time.sleep(1)
    # A
    GPIO.output(a, 1)
    GPIO.output(b, 1)
    GPIO.output(c, 1)
    GPIO.output(d, 0)
    GPIO.output(e, 1)
    GPIO.output(f, 1)
    GPIO.output(g, 1)
    time.sleep(1)
    # b
    GPIO.output(a, 0)
    GPIO.output(b, 0)
    GPIO.output(c, 1)
    GPIO.output(d, 1)
    GPIO.output(e, 1)
    GPIO.output(f, 1)
    GPIO.output(g, 1)
    time.sleep(1)
    # c
    GPIO.output(a, 0)
    GPIO.output(b, 0)
    GPIO.output(c, 0)
    GPIO.output(d, 1)
    GPIO.output(e, 1)
    GPIO.output(f, 0)
    GPIO.output(g, 1)
    time.sleep(1)
    # d
    GPIO.output(a, 0)
    GPIO.output(b, 1)
    GPIO.output(c, 1)
    GPIO.output(d, 1)
    GPIO.output(e, 1)
    GPIO.output(f, 0)
    GPIO.output(g, 1)
    time.sleep(1)
    # E
    GPIO.output(a, 1)
    GPIO.output(b, 0)
    GPIO.output(c, 0)
    GPIO.output(d, 1)
    GPIO.output(e, 1)
    GPIO.output(f, 1)
    GPIO.output(g, 1)
    time.sleep(1)
    # F
    GPIO.output(a, 1)
    GPIO.output(b, 0)
    GPIO.output(c, 0)
    GPIO.output(d, 0)
    GPIO.output(e, 1)
    GPIO.output(f, 1)
    GPIO.output(g, 1)
    time.sleep(1)
```
### Limpieza de pines
Una vez declarado el comportamiento de los 16 dígitos se finaliza la función main con la función `cleanup()` que se encarga de limpiar los pines utilizados en el programa, en este caso los pines GPIO, para prevenir daños.
``` python
    GPIO.cleanup()
```
## Llamado a función main
El programa finaliza con la llamada a la función main dentro de un bucle infinito, para que se ejecute de forma indefinida.
``` python
while True:
    main()
```