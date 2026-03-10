### LISTADO DE REQUERIMIENTOS

***
|Ingeniero de RQ| Usuario Funcional | Revisado | Fecha |
|-|-|-|-|
|Julian Martinez|Odin Santiago|NO|02/27/2026|
 


##  RNF-01  | Seguridad
| ID  | Requerimiento |
|----|----|
|RNF-01.1  | Las contraseñas de Admin y Asesores deben almacenarse con hashing seguro (bcrypt o equivalente). | 
|RNF-01.2  | Las sesiones deben manejarse con tokens seguros (JWT o sesiones con expiración). |
|RNF-01.3  | Las fotos de cédula deben almacenarse en un directorio protegido, no accesible públicamente por URL directa. |
|RNF-01.4  | El formulario de solicitud debe estar protegido contra spam y envíos automatizados (captcha o rate limiting). |
|RNF-01.5  | Toda comunicación entre cliente y servidor debe realizarse sobre HTTPS. |
|RNF-01.6  | El panel de administración debe ser inaccesible para usuarios no autenticados (rutas protegidas). |


##  RNF-02  | Privacidad de Datos
| ID  | Requerimiento |
|----|----|
|RNF-02.1  | Los datos personales de los clientes (nombre, cédula, fotos) deben tratarse conforme a la Ley 1581 de 2012 (Habeas Data – Colombia). | 
|RNF-02.2  | El formulario debe incluir un texto de autorización de tratamiento de datos que el cliente debe aceptar antes de enviar. |
|RNF-02.3  | Solo el Admin debe tener acceso a los datos completos de los clientes. |



##  RNF-03  | Rendimiento
| ID  | Requerimiento |
|----|----|
|RNF-03.1  | La landing page debe cargar en menos de 3 segundos en conexiones de banda ancha estándar. | 
|RNF-03.2  | Las imágenes de cédula subidas por el cliente deben ser comprimidas sin perder legibilidad, para optimizar almacenamiento y transferencia. |
|RNF-03.3  | El panel de administración debe soportar el uso simultáneo de al menos 10 sesiones concurrentes sin degradación notable. |


##  RNF-04  | Usabilidad
| ID  | Requerimiento |
|----|----|
|RNF-04.1  | La landing page debe ser responsiva y funcionar correctamente en dispositivos móviles, tablets y escritorio. | 
|RNF-04.2  | El formulario de solicitud debe ser claro, con etiquetas descriptivas y mensajes de error comprensibles para el usuario final. |
|RNF-04.3  | El flujo desde "ver plan" hasta "enviar solicitud" debe completarse en no más de 4 pasos visibles para el cliente. |
|RNF-04.4  | Los botones de WhatsApp en el historial deben ser reconocibles (color verde, ícono oficial de WhatsApp). |



##  RNF-05  | Disponibilidad
| ID  | Requerimiento |
|----|----|
|RNF-05.1  | El sistema debe tener una disponibilidad mínima del 99% mensual (excluye mantenimientos programados). | 
|RNF-05.2  | Se debe implementar un mecanismo de backup periódico de la base de datos y los archivos de cédulas.|


##  RNF-06  | Mantenibilidad
| ID  | Requerimiento |
|----|----|
|RNF-06.1  | El código debe estar organizado siguiendo una arquitectura clara y documentada (MVC, capas, o similar). | 
|RNF-06.2  | Los precios de los planes y los valores de comisión deben ser configurables desde el panel del Admin, sin necesidad de modificar el código. |
|RNF-06.3  | Los estados de ventas deben ser configurables (posibilidad de agregar nuevos estados en el futuro). |




##  RNF-07  | Compatibilidad
| ID  | Requerimiento |
|----|----|
|RNF-07.1  | La aplicación debe ser compatible con los navegadores Chrome, Firefox, Safari y Edge en sus versiones actuales. | 
|RNF-07.2  | El botón de WhatsApp debe usar el esquema de enlace estándar https://wa.me/ para garantizar compatibilidad en todos los dispositivos. |


