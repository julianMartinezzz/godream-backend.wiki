# Descripción General del Proyecto
## Visión
Crear una plataforma web que permita a los clientes de Bogotá conocer, seleccionar y solicitar los planes de internet de fibra óptica de GigaFibra a través de GoDream, su distribuidor autorizado simplificando el proceso de registro y habilitando al equipo interno para gestionar ventas, asesores y el seguimiento de cada solicitud desde un panel centralizado.
## Objetivos del Proyecto
1. **Captar leads de clientes** de forma digital, sin necesidad de atención presencial inicial.
2. **Recolectar los datos necesarios** para que GigaFibra valide la aptitud del cliente (sin deudas, cobertura, etc.).
3. **Centralizar la gestión de ventas** para que el administrador de GoDream controle asesores, comisiones y estados.
4. **Ofrecer trazabilidad completa** de cada solicitud: desde que el cliente llena el formulario hasta que el servicio queda instalado.
## Alcance
**Incluido en esta versión (v1.0)**
* Landing page pública con planes y precios diferenciados por estrato socioeconómico.
* Espacio de publicidad gestionable por el administrador.
* Formulario de solicitud del servicio para clientes (datos personales + cédula + plan).
* Panel de administración para el dueño de GoDream:
> * Gestión de asesores.
> * Historial de solicitudes de clientes.
> * Asignación de ventas a asesores.
> * Control de comisiones por asesor.
> * Seguimiento del estado de cada venta.
> * Resumen mensual de ventas.
* Portal de asesor (solo lectura): estado de sus ventas y comisiones acumuladas.
* Acceso directo a WhatsApp del cliente desde el historial.

**Fuera del alcance (v1.0)**
* Integración automática con los sistemas internos de GigaFibra.
* Pagos en línea.
* Cobertura fuera de Bogotá.
* App móvil nativa.

## Contexto del Negocio
| Elemento| Detalle|
|------|-----|
| Empresa operadora | GoDream |
| Proveedor de internet | GigaFibra |
| Relación | GoDream es distribuidor autorizado de GigaFibra |
| Ciudad de operación | Bogotá, Colombia |
| Planes disponibles | 500 Mbps y 1 Gbps (fibra óptica) |
| Precios | Diferenciados por estrato: 1-2-3 500 mbps (59.900) - 1 gbps (69.900) y 4-5-6 500 mbps (79.900) - 1 gbps (89.900) |
| Proceso de validación | GigaFibra valida si el cliente aplica (sin deudas, cobertura)|

## Tecnología (por definir por el equipo)
* **Frontend:** Next.js (via extensión Quinoa)
* **Backend:** Quarkus + Quinoa
* **Base de datos:** PostgreSQL
* **Almacenamiento de imágenes (cédulas):** por definir (servidor propio + envío a GigaFibra)
* **Autenticación:** Login con roles (Admin / Asesor)
