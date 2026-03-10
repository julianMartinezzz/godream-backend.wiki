### LISTADO DE REQUERIMIENTOS

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Julian Martinez|Odin Santiago|NO|02/27/2026|
 


##  RF-01  | Landing Page Pública 
| ID  | Requerimiento |
|----|----|
|RF-01.1  | El sistema debe mostrar la landing page al ingresar a la URL del sitio, sin requerir login. | 
|RF-01.2  | La landing page debe mostrar los dos planes disponibles: 500 Mbps y 1 Gbps. |
|RF-01.3  | El cliente debe poder seleccionar su estrato socioeconómico (1 al 6) para visualizar el precio correspondiente a su plan. |
|RF-01.4  | El sistema debe mostrar precio A.1-A.2 para estratos 1, 2 y 3, y precio B.1-B.2 para estratos 4, 5 y 6. Dependiendo el plan. |
|RF-01.5  | Al hacer clic en un plan, la página debe desplazar al usuario hacia el formulario de solicitud sin recargar la página.|
|RF-01.6  | La landing page debe incluir un espacio de publicidad visible, cuyo contenido es administrado por el Admin.|
|RF-01.7  | La página debe incluir en la parte superior derecha un botón de Login para acceder al panel administrativo.|


##  RF-02  | Formulario de Solicitud del Servicio (Cliente)
| ID  | Requerimiento |
|----|----|
|RF-02.1  | El formulario debe solicitar: nombre completo (tal como aparece en la cédula), número de cédula, correo electrónico y plan seleccionado. | 
|RF-02.2  | El formulario debe permitir subir dos fotos de la cédula: cara frontal y cara posterior. |
|RF-02.3  | El sistema debe validar que todos los campos obligatorios estén diligenciados antes de permitir el envío. |
|RF-02.4  | El campo de nombre completo debe indicar explícitamente que debe coincidir con la cédula de ciudadanía. |
|RF-02.5  | El plan seleccionado debe llegar pre-seleccionado en el formulario según el plan en el que hizo clic el cliente.|
|RF-02.6  | Al enviar el formulario exitosamente, el sistema debe mostrar un mensaje de confirmación al cliente.|
|RF-02.7  | Los datos del formulario y las fotos deben quedar almacenados en el servidor de GoDream y estar disponibles en el historial del Admin.|



##  RF-03  | Autenticación
| ID  | Requerimiento |
|----|----|
|RF-03.1  | El sistema debe contar con un módulo de login para Admin y Asesores. | 
|RF-03.2  | El login debe diferenciar el rol del usuario y redirigir al panel correspondiente (Admin → panel completo / Asesor → portal restringido). |
|RF-03.3  | El sistema debe manejar sesiones seguras con cierre de sesión manual. |
|RF-03.4  | Las contraseñas deben almacenarse de forma encriptada. |



##  RF-04  | Panel de Administración – Módulo Asesores
| ID  | Requerimiento |
|----|----|
|RF-04.1  | El Admin puede registrar un nuevo asesor con: nombre completo, correo, teléfono y contraseña inicial. | 
|RF-04.2  | El Admin puede editar los datos de un asesor existente. |
|RF-04.3  | El Admin puede desactivar un asesor (sin eliminarlo del historial). |
|RF-04.4  | El sistema debe listar todos los asesores registrados con su estado (activo/inactivo). |



##  RF-05  | Panel de Administración – Historial de Clientes
| ID  | Requerimiento |
|----|----|
|RF-05.1  | El Admin debe poder ver el listado completo de todas las solicitudes enviadas por clientes. | 
|RF-05.2  | Cada registro en el historial debe mostrar: nombre del cliente, número de cédula, correo, plan solicitado, fecha de solicitud y estado actual. |
|RF-05.3  | Cada registro debe tener un botón con ícono de WhatsApp que al hacer clic abra WhatsApp con el número del cliente prellenado. |
|RF-05.4  | El Admin debe poder ver las fotos de la cédula de cada cliente desde su registro. |
|RF-05.4  | El historial debe ser filtrable y buscable por nombre, cédula o estado. |




##  RF-06  | Panel de Administración – Asignación de Ventas
| ID  | Requerimiento |
|----|----|
|RF-06.1  | El Admin puede asignar manualmente una solicitud/venta a un asesor desde el historial. | 
|RF-06.2  | Una venta puede ser reasignada a otro asesor si es necesario. |
|RF-06.3  | El sistema debe registrar qué asesor tiene asignada cada venta y en qué fecha fue asignada. |




##  RF-07  | Panel de Administración – Comisiones de Asesores
| ID  | Requerimiento |
|----|----|
|RF-07.1  | El Admin debe poder definir el valor de comisión que aplica por cada venta completada. | 
|RF-07.2  | El sistema debe acumular automáticamente el total a pagar por asesor, sumando las ventas completadas asignadas a él. |
|RF-07.3  | El Admin debe poder ver en una vista el total a pagar a cada asesor. |
|RF-07.4  | El Admin debe poder marcar comisiones como pagadas para reiniciar o separar el acumulado. |




##  RF-08  | Panel de Administración – Estado de Ventas
| ID  | Requerimiento |
|----|----|
|RF-08.1  | El Admin puede actualizar manualmente el estado de cada venta. | 
|RF-08.2  | Los estados posibles son: Pendiente, En revisión por GigaFibra, Aprobada, Rechazada, En instalación, Instalada. |
|RF-08.3  | El sistema debe registrar la fecha y hora de cada cambio de estado. |
|RF-08.4  | El sistema debe permitir añadir una nota o motivo al cambiar el estado (especialmente en casos de rechazo). |



##  RF-09  | Panel de Administración – Resumen de Ventas
| ID  | Requerimiento |
|----|----|
|RF-09.1  | El Admin debe poder ver un dashboard mensual con el resumen de ventas. | 
|RF-09.2  | El resumen debe mostrar: total de solicitudes recibidas, total aprobadas, total rechazadas, total en proceso, total instaladas. |
|RF-09.3  | El resumen debe poder filtrar por mes. |



##  RF-10  | Panel de Administración – Publicidad
| ID  | Requerimiento |
|----|----|
|RF-10.1  | El Admin puede subir, editar y eliminar contenidos publicitarios que se muestran en la landing page. | 
|RF-10.2  | Los contenidos publicitarios pueden ser imágenes o banners. |




##  RF-11  | Portal del Asesor
| ID  | Requerimiento |
|----|----|
|RF-11.1  | El asesor puede iniciar sesión con sus credenciales. | 
|RF-11.2  | El asesor puede ver únicamente las ventas que le han sido asignadas por el Admin. |
|RF-11.3  | Para cada venta asignada, el asesor puede ver: nombre del cliente, plan, estado actual y fecha de asignación. |
|RF-11.4  | El asesor puede ver su total acumulado de comisiones según las ventas completadas asignadas. |
|RF-11.5  | El asesor no puede modificar ningún dato del sistema. |


