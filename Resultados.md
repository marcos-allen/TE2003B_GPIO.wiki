
Una vez realizadas las secciones como se especifica en la sección [Conexiones de los elementos](https://github.com/marcos-allen/TE2003B_GPIO/wiki/Conexiones-de-los-elementos), se puede ejecutar el programa en la terminal de la Rasperry Pi 4, para esto se utiliza el siguiente comando en terminal.
``` 
python gpio.py
``` 

De este modo se obtiene la visualización del contador como se muestra en [este video](https://youtu.be/9UZ14tmA-ic?feature=shared).

A continuación se muestran imágenes de cada dígito del contador en el display de siete segmentos:
<table>
    <tr>
        <td><img src=https://github.com/user-attachments/assets/0dad6915-55c6-4b06-8318-56cd96189e4b alt="0"></td>
        <td><img src=https://github.com/user-attachments/assets/8cc79308-ca3f-4da7-be38-be7dbb39ff05 alt="1"></td>
        <td><img src=https://github.com/user-attachments/assets/2ebc6f34-2024-4337-8151-a8dd37b60251 alt="2"></td>
        <td><img src=https://github.com/user-attachments/assets/49e5da95-336f-4588-9bf7-ce945164e3c8 alt="3"></td>
    </tr>
    <tr>
        <td><img src=https://github.com/user-attachments/assets/68946c6e-6c59-4c6b-8f4c-7c6360d24927 alt="4"></td>
        <td><img src=https://github.com/user-attachments/assets/831437d7-90f1-4c01-ac28-2a4876a5a807 alt="5"></td>
        <td><img src=https://github.com/user-attachments/assets/dc573c46-0112-4d04-9a7b-05863c6162b9 alt="6"></td>
        <td><img src=https://github.com/user-attachments/assets/e81a286e-8bbf-4f42-a280-fca1158712e1 alt="7"></td>
    </tr>
    <tr>
        <td><img src=https://github.com/user-attachments/assets/fa129e79-130c-4bb1-b8db-307f27829fc0 alt="8"></td>
        <td><img src=https://github.com/user-attachments/assets/abed3c1a-3ba3-413d-a55c-59558f9f0dc8 alt="9"></td>
        <td><img src=https://github.com/user-attachments/assets/aad07707-9c63-48fa-81a1-50dd7de45e7b alt="A"></td>
        <td><img src=https://github.com/user-attachments/assets/55a4576f-09a8-469e-80fa-a332b10e8020 alt="B"></td>
    </tr>
    <tr>
        <td><img src=https://github.com/user-attachments/assets/c5ffebca-d81a-46ab-8893-638fc1f5485d alt="c"></td>
        <td><img src=https://github.com/user-attachments/assets/c67b9d07-2118-4a0e-aa6b-e80b929915b8 alt="d"></td>
        <td><img src=https://github.com/user-attachments/assets/13988fdd-7645-4c74-837c-2b177e3f6193 alt="E"></td>
        <td><img src=https://github.com/user-attachments/assets/d37ac518-35bc-4957-b319-cbe2b42d5d83 alt="F"></td>
    </tr>
</table>

### Funcionamiento correcto del contador

Como se observa en las imágenes anteriores, los 16 dígitos del contador se muestran correctamente en el display de siete segmentos. 

### Análisis del comportamiento

- Las señales digitales de salida de la Raspberry son las adecuadas y no se detectó pérdida de datos.
- El tiempo de transición entre los dígitos del contador es el adecuado.

### Definición de errores de medición

Podemos ver que el funcionamiento fue correcto; sin embargo, se consideraron posibles fuentes de error que podrían afectar el funcionamiento, a continuación se muestran los siguientes:
- **Errores por un display inadecuado:** si se utiliza un display de ánodo común, el comportamiento no corresponderá con el esperado; esto debido a que el diseño presentado considera un display de siete segmentos de cátodo común, por lo que es importante verificar el tipo de display previamente.
- **Errores en el cableado:** se validó con pruebas individuales antes del funcionamiento completo.
