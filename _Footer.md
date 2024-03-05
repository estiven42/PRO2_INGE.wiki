| Campo           | Información                                    |
|-----------------|-----------------------------------------------|
| Autor           | @Nelson otavo - 29/02/2024                   |
| Nombre          | Formulario de Solicitud de Cliente            |
| Descripción     | Formulario para recopilar datos básicos y necesarios para la aprobación de la tarjeta de crédito (Nombre, número telefónico, correo, dirección, historial bancario, y certificados). |
| Datos salida    | Datos del cliente recopilados                 |
| Actor           | Cliente                                        |
| Requerimiento base | REQ-01                                    |
| Precondiciones  | El cliente tiene interés en solicitar una tarjeta de crédito |
| Postcondiciones | Los datos del cliente se almacenan para su solicitud de tarjeta de crédito |
| Mockup          | [Enlace al mockup]                             |

FLUJO

| AUTOR              | SISTEMA |
|--------------------|---------|
| Nelson Otavo       | Formulario de Solicitud de Cliente |  
| Cliente            | Completa el formulario con los datos solicitados |
| Sistema            | Almacena los datos del cliente |
| Sistema            | Procesa la solicitud de tarjeta de crédito |
 
EXEPCIONES

| PASO | SOLUCIÓN |
|------|----------|
| Error al completar el formulario | Mostrar un mensaje de error y solicitar al cliente que complete la información faltante. |
| Problemas técnicos al procesar la solicitud de tarjeta de crédito | Notificar al cliente sobre el problema y proporcionar un contacto de soporte para resolver la situación. |