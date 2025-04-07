## Diagrama Ladder

Con la lógica definida, se procedió a crear el diagrama ladder en CoDeSys. Este diagrama utiliza únicamente contactos y bobinas. Cada combinación de sensores activa una salida diferente. Se organizaron las redes de la siguiente manera:

Primeras redes: validación de errores en caso de activaciones fuera de orden.

Últimas redes: condiciones válidas para tanque vacío, bajito, correcto y muy lleno.


<img width="435" alt="Captura de pantalla 2025-04-07 a la(s) 12 35 06 a m" src="https://github.com/user-attachments/assets/b8be0c43-7b3c-44c7-b1c8-ca0e8cf7ec66" />


🖥️ Interfaz HMI
En paralelo, se diseñó una HMI simple que muestra los estados del tanque con luces indicadoras:

- Verde: Nivel correcto

- Café: Bajito

- Azul: Muy lleno

- Blanco: Vacío

- Rojo: Error

Cada sensor fue simulado con un botón que representa su activación.

![WhatsApp Image 2025-04-07 at 00 29 21](https://github.com/user-attachments/assets/dd9da9e1-865f-406e-b80a-4bcee71e7fb1)

![WhatsApp Image 2025-04-07 at 00 29 58](https://github.com/user-attachments/assets/77a89df9-940d-43cf-9a74-0404d07a564d)


## Circuito

El circuito en fisico utilizó el siguiente diagrama para la conexión.

<img width="741" alt="Captura de pantalla 2025-04-07 a la(s) 10 58 35 a m" src="https://github.com/user-attachments/assets/9f3606e7-d0ae-4bf8-a2c7-84459462296a" />
