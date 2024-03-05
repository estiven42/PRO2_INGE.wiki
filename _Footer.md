| Campo                 | Información                                                                                                                                                     
|-----------------------|---------------------------|
| Autor                 | @Nelson otavo - 29/02/2024|
| Nombre                |  Formulario de Solicitud de Cliente |
| Descripción           | Crear un formulario para recopilar los datos básicos y necesarios para la aprobación de la tarjeta de crédito |
| Datos salida          |  Datos del cliente proporcionados en el formulario|
| Actor                 |  Cliente|
| Requerimiento base    |  N/A|
| Precondiciones        |  N/A|
| Postcondiciones       |  N/A|
| Mockup                |  N/A|


FLOJO 

| AUTOR   | SISTEMA  |
|---------|----------|
| Sistema |1.Formulario de Solicitud de Cliente | 
| Cliente |1.Completa el formulario con los datos solicitados| 
| Sistema |1.Almacena los datos del cliente|
| Sistema |1.Procesa la solicitud de tarjeta de crédito |

EXEPCIONES 

|PASO                            | SOLUCIÓN |
|--------------------------------|----------|
|Error al completar el formulario| Mostrar un mensaje de error y solicitar al cliente que complete la información faltante|
|Problemas técnicos al procesar la solicitud de tarjeta de crédito| Notificar al cliente sobre el problema y proporcionar un contacto de soporte para resolver la situación.| 

