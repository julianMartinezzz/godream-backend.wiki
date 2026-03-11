[Modelo Entidad-Relación](https://drive.google.com/file/d/1R0gpKiUZt4wv2WSc2qWNV-yh2WxrkkLg/view?usp=sharing)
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



## Estados posibles:

| Valor| Descripción|
|------|-----|
| PENDIENTE| Solicitud recibida, sin gestionar|
| EN_REVISION| Enviada a GigaFibra para validación|
| APROBADA| GigaFibra aprobó al cliente|
| RECHAZADA| GigaFibra rechazó al cliente|
| EN_INSTALACION| Proceso de instalación en curso|
| INSTALADA| Servicio instalado y activo|



## Asesor
Representa a los vendedores registrados por el administrador.

| Valor| Tipo| Descripción|
|------|-----|----|
|id|UUID|Identificador único|
|nombre_completo|String|Nombre completo del asesor|
|correo|String|Correo (usado para login)|
|telefono|String|Número de contacto|
|password_hash|String|Contraseña encriptada|
|estado|Enum|ACTIVO o INACTIVO|
|fecha_registro|DateTime|Fecha de creación del registro|



## Comisión
Registra el valor de comisión de cada venta completada asignada a un asesor.

| Valor| Tipo| Descripción|
|------|-----|----|
|id|UUID|Identificador único|
|aasolicitud_id|FK → Solicitud|Venta asociada|
|asesor_id|FK → Asesor|Asesor que la recibe|
|valor|Decimal|Valor de la comisión en COP|
|estado_pago|Enum|PENDIENTE o PAGADO|
|fecha_pago|DateTime|Fecha en que se marcó como pagada (nullable)|



## Admin
Usuario único administrador del sistema.

| Valor| Tipo| Descripción|
|------|-----|----|
|id|UUID|Identificador único|
|correo|String|Correo de acceso|
|password_hash|String|Contraseña encriptada|



## Publicidad
Banners o contenidos publicitarios mostrados en la landing page.

| Valor| Tipo| Descripción|
|------|-----|----|
|id|UUID|Identificador único|
|imagen_url|String|Ruta o URL del banner|
|activo|Boolean|Si se muestra o no en la landing page|
|fecha_subida|DateTime|Fecha en que se subió|



## Plan
Configura los planes y precios disponibles (gestionado por el Admin).

| Valor| Tipo| Descripción|
|------|-----|----|
|id|UUID|Identificador único|
|nombre|String|Ej: 500 Mbps, 1 Gbps|
|precio_estrato_bajo|Decimal|Precio para estratos 1, 2, 3|
|precio_estrato_alto|Decimal|Precio para estratos 4, 5, 6|
|activo|Boolean|Si el plan se muestra en la landing page|