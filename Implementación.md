## Elementos Utilizados

Para la prueba física del sistema, se utilizaron los siguientes elementos:

- PLC con soporte para CoDeSys

- Pulsadores (simulando sensores)

- Luces LED o salidas digitales (indicando estados del tanque)

- HMI en entorno CoDeSys

- Cables, fuente de alimentación y una maqueta simple del sistema

## Pruebas en Simulación

Las pruebas iniciales se realizaron completamente en el simulador de CoDeSys:

Cada combinación de sensores fue probada manualmente.

Se verificó que las salidas y las luces del HMI se activaran correctamente.

La lógica de error fue validada usando combinaciones incorrectas (como activar el Sensor 3 sin activar el 1 y 2).

## Pruebas Físicas
Se intentó realizar la implementación física del sistema, conectando pulsadores como sensores y salidas LED. Sin embargo, durante la ejecución se presentaron algunos fallos:

El HMI funcionó correctamente y reflejaba los estados según los botones.

La conexión con el hardware mediante OpenPLC tuvo inconvenientes: algunas salidas no respondían adecuadamente o no coincidían con la simulación. Se identificó la necesidad de revisar el cableado y las direcciones de entradas/salidas del PLC.

