## Proceso de Diseño

Para iniciar el diseño, se realizó un análisis lógico del comportamiento del sistema de acuerdo a la siguiente configuración de sensores:

Sensor 1: Presente cuando hay líquido en el tanque (nivel básico).

Sensor 2: Nivel mínimo aceptable.

Sensor 3: Nivel de sobrecarga.

Se definieron cinco estados posibles para las salidas:

- Tanque con nivel correcto: Sensor 1 y 2 activos.

- Tanque bajito: Solo Sensor 1 activo.

- Tanque muy lleno: Sensores 1, 2 y 3 activos.

- Tanque vacío: Ningún sensor activo.

- Error de sensores: Combinaciones no válidas (por ejemplo, el Sensor 2 o 3 activos sin que lo estén los anteriores).

En el proceso de diseño realizamos la tabla de verdad además de mapas de Karnaugh para facilitar el ejercicio y comprenderlo mejor.

![WhatsApp Image 2025-04-07 at 09 38 20](https://github.com/user-attachments/assets/14249816-f01f-46e1-9e83-2ea1fd15c7c0)
![WhatsApp Image 2025-04-07 at 09 40 01](https://github.com/user-attachments/assets/4553c875-e27d-4bea-8e8f-00693323cf51)


## Diagrama Lógico

Se utilizó un diagrama de compuertas lógicas AND y OR para entender mejor cómo deberían encenderse las salidas según la combinación de sensores. Este diagrama nos permitió identificar con claridad cuándo se cumplen las condiciones para cada estado, y especialmente cómo detectar errores de lectura (por ejemplo, cuando un sensor alto está activo sin que lo esté el inferior).

![WhatsApp Image 2025-04-07 at 09 41 33](https://github.com/user-attachments/assets/00da49c7-4ba2-46de-8ea6-cff3a3d8f2c5)
