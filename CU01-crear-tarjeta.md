### Crear tarjeta de Credito

| Campo| Información|
| -----| ---- |
| Autor | Santiago Parada - 28/03/2022 |
| Nombre | Crear Tarjeta |
| Descripción | Crear una tarjeta de credito con los datos numero de identificacion, nombre completo y salario actual; de esta manera generando numero de tarjeta de 16 digitos con VISA o MASTER, con su cupo y fecha de creacion. |
| Datos entrada| nombre, identificación y salario actual. |
| Datos salida| numero de tarjeta, cupo y salario. |
| Actor | Andres Puentes |
| Requerimiento  base  | RQ01|
| Precondiciones  | N/A|
| Postcondiciones | N/A |
| Mockup| ![mockupmedicos](https://user-images.githubusercontent.com/54365595/158921344-39c5005c-25cd-43b2-9d46-83deea3a56ba.png)|

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Crear Tarjeta"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar el salario del cliente.|
| | 5. Validar el cupo a dar dependiendo del salario.|
| | 6. Validar que se permita disminuir el cupo por compras.|
| | 7. Generar el mensaje de creación de la tarjeta. |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear tarjeta
