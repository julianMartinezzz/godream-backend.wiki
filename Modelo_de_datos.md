# Entidades
## Solicitud (Lead / Cliente)
Representa cada solicitud enviada por un cliente desde el formulario.

| Campo| Tipo| Descripción|
|------|-----|-----|
| id | UUID | Identificador único|
| nombre_completo | String| Nombre tal como aparece en la cédula|
| numero_cedula | String| Número de documento de identidad |
| correo | String| Correo electrónico del cliente|
| telefono | String| Número de WhatsApp / celular|
| plan_solicitado | Enum| 500MB o 1GB|
| estrato | Integer| Estrato 1 al 6|
| foto_cedula_frontal | String (URL/path)| Ruta de la foto frontal de la cédula|
| foto_cedula_posterior| String (URL/path)| Ruta de la foto posterior de la cédula|
| estado | Enum| Ver tabla de estados|
| nota_estado | String| Motivo del cambio de estado (ej. rechazo)|
| asesor_id| FK → Asesor| Asesor asignado (nullable)|
| fecha_solicitud| DateTime| Fecha y hora de envío del formulario|
| fecha_ultimo_cambio_estado| DateTime| Última actualización de estado|
| aceptacion_datos| Boolean| Si el cliente aceptó la política de datos|


| aceptacion_datos| Boolean| Boolean|
