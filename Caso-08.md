| Campo                 | Información                                                                                                                                                     |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Autor                 | Esteban Sanabria - 29/02/2024                                                                                                                                          |
| Nombre                | Generar reporte de movimientos mensuales                                                                                                                                      |
| Descripción           | Generar un reporte de movimiento por mes que tenga las ultimas diez transacciones ordenados por fechas y se envié al inicio de cada mes en el correo electrónico que contenga el reporte de movientos del mes pasado con las características  de cada cliente registrado en el sistema (nombre, cedula, correo, numero telefónico y fecha de la creación del reporte ) y que su tarjeta se encuentre activa y en caso de que no se encuentre la dirección electrónica enviar mensaje de texto con el reporte del mes pasado.  |
| Datos salida          |  reporte de movimientos del mes pasado con la información: ultimas diez compras, fechas de cada compra y datos básicos de identificación(nombre, cedula, correo y fecha de la creación del reporte )                                                                 |
| Datos entrada         |  Datos del cliente(nombre, cedula, correo y fecha de la creación del reporte ) y listados de transacciones del mes pasado                                                             |
| Actor                 | N/A |
| Requerimiento base   | RQ-08                                                                                                                                                            |
| Precondiciones       | La tarjeta se encuentre activa al finalizar el mes.                                                                                                                                           |
| Postcondiciones      | Se envié correo electrónico a los clientes con estado activo de la tarjeta de crédito.                                           |
| Mockup                | N/A     |

# Flujo
| Actor | Sistema|
|-------|--------|
|       |1. Se ejecuta la búsqueda de información en la base de datos| 
|       |2. Se hace el tratamiento de la información y ejecuta validaciones |
|       |3. Hacer el envió masivo del correo con el respectivo reporte para cada cliente en su correo electrónico | 

# Excepciones
|  Paso  | Solución |
|-------|---------| 
|1. No encontrar dirección electrónica registrada por el cliente| hacer la notificación de alerta al numero telefónico con el link de descarga del reporte |  
