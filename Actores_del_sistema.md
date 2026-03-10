## Actores del Sistema
El sistema contempla tres actores principales, cada uno con acceso y permisos diferenciados.

## Cliente (Público General)}
**Descripción:** Persona natural residente en Bogotá que visita la web para conocer los planes de GigaFibra y solicitar el servicio.
No requiere registro previo ni login.

**Capacidades**
* Ver la landing page con los planes disponibles (500 Mbps y 1 Gbps).
* Seleccionar su estrato socioeconómico para ver el precio correspondiente.
* Hacer clic en un plan y ser desplazado al formulario de solicitud.
* Completar el formulario con sus datos personales.
* Subir fotos de su cédula (cara frontal y cara posterior).
* Confirmar el plan que desea adquirir y enviar la solicitud.

**Restricciones**
* No tiene acceso a ningún panel administrativo.
* No puede ver el estado de su solicitud desde la web (el seguimiento lo hace GoDream por WhatsApp u otro canal).

## Administrador (Dueño de GoDream)
**Descripción:** El propietario de GoDream. Tiene acceso total al panel de administración mediante login.

**Capacidades**
* Iniciar sesión con usuario y contraseña.
* **Gestión de asesores:** Registrar, editar y desactivar asesores.
* **Historial de clientes:** Ver todos los registros de solicitudes enviadas por clientes. Contactar al cliente por WhatsApp directamente desde el historial.
* **Asignación de ventas:** Asignar manualmente una venta/solicitud a un asesor específico.
* **Comisiones:** Ver el acumulado de comisiones de cada asesor según las ventas asignadas y completadas.
* **Estado de ventas:** Actualizar manualmente el estado de cada venta (Pendiente, Aprobada, Rechazada, En instalación, Instalada).
* **Resumen mensual:** Ver un dashboard con el resumen de ventas del mes en curso.
* **Publicidad:** Gestionar los banners o contenidos publicitarios que se muestran en la landing page.

**Restricciones**
* Solo existe un usuario administrador (el dueño de GoDream).


##  Asesor de Ventas
**Descripción:** Miembro del equipo de ventas de GoDream. Tiene acceso restringido al portal con login propio.

**Capacidades**
* Iniciar sesión con usuario y contraseña propios (creados por el Admin).
* Ver únicamente las ventas que le han sido asignadas por el administrador.
* Ver el estado actual de cada venta asignada.
* Ver el total acumulado de comisiones según las ventas completadas que tiene asignadas.

**Restricciones**
* No puede ver ventas de otros asesores.
* No puede modificar ningún dato: ni estados, ni asignaciones, ni información de clientes.
* No puede acceder al historial general de clientes.
* No puede gestionar publicidad ni otros asesores.

## Resumen de Permisos
| Funcionalidad | Cliente | Asesor | Admin |
|------|-----|-----|-----|
| Ver landing page y planes | ✔ | ✔ | ✔ |
| Enviar solicitud de servicio | A | A | A |
| Login al sistema | A | A | A |
| Ver sus ventas asignadas | A | A | A |
| Ver sus comisiones | A | A | A |
| Ver historial completo de clientes | A | A | A |
| Asignar ventas a asesores | A | A | A |
| Actualizar estado de ventas | A | A | A |
| Gestionar asesores | A | A | A |
| Ver resumen mensual de ventas | A | A | A |
| Gestionar publicidad | A | A | A |
| Contactar cliente por WhatsApp | A | A | A |


