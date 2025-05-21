Para la actividad se utilizaron los siguientes materiales:
* Raspberry Pi 4
* Display de siete segmentos (de cátodo común)
* Resistencias de 330 Ω
* Cables tipo dupont

Para realizar las conexiones del display de siete segmentos, primero se consultó la asignación de pines del Raspberry Pi 4 como se muestra en siguiente imagen, para determinar los pines de propósito general a utilizar. De este modo, los pines de propósito general definidos como salidas digitales fueron los siguientes: GPIO6, GPIO13, GPIO19, GPIO26, GPIO16, GPIO20 y GPIO21.
<p align="center">
  <img src="https://github.com/user-attachments/assets/c9e5d9a5-2218-42cb-8651-a3bdd5e93103" alt="Raspberry-Pi-4-Pinout" width="600">
</p>

Para poder realizar las conexiones en el protoboard utilizando las resistencias y los cables dupont es importante conocer la estructura de un display de siete segmentos de cátodo común como se muestra a continuación.
<p align="center">
  <img src="https://github.com/user-attachments/assets/c92da5ac-c350-48fc-a158-fd80706ee2bb" alt="Display-7-segmentos" width="200">
</p>

Las resistencias de 330 Ω serán utilizadas como resistencias limitadoras para los LEDs del display, considerando que la salida máxima de voltaje que proporcionan los pines de propósito general es de 3.3 V.  De este modo, la siguiente imagen muestra las conexiones de los elementos utilizados en la actividad.
<p align="center">
  <img src="https://github.com/user-attachments/assets/ec233520-8bfa-4987-bd3a-cef03e95b4c0" alt="Conexiones" width="400">
</p>

La siguiente tabla muestra las conexiones entre las terminales del display de 7 segmentos y la Raspberry Pi 4.
| Terminal del display | Pin de la Raspberry |
|----------------------|------------------|
| a                    | 31 (GPIO6)       |
| b                    | 33 (GPIO13)      |
| c                    | 35 (GPIO19)      |
| d                    | 37 (GPIO26)      |
| e                    | 36 (GPIO16)      |
| f                    | 38 (GPIO20)      |
| g                    | 40 (GPIO21)      |
| GND                  | 39 (GND)         |