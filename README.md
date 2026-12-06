# mheleganza20
# MH’ELEGANZA — Sistema de Gestión de Ventas en Línea

Aplicación web de comercio electrónico (modelo B2C) para **MH’ELEGANZA** (ropa, accesorios y gorras en Florencia, Caquetá), desarrollada en el programa **Tecnólogo en Análisis y Desarrollo de Software (Ficha 3407689, SENA — Centro Tecnológico de la Amazonía)** por **Luis Miguel Hernández Núñez**.

## Roles y Funcionalidades Principales

* **Cliente (`STHE01` / `HU01`–`HU10`, `HU13`–`HU14`)**
  * Registro, inicio y cierre de sesión, recuperación de contraseña y actualización de datos personales.
  * Consulta y filtrado de catálogo (categoría, talla, color, marca, precio y filtros combinados) y vista de detalle de producto.
  * Gestión del carrito de compras, realización de compra/pago y seguimiento del estado de pedidos (*Creado*, *Pendiente*, *Pagado*, *Enviado*, *Entregado*, *Cancelado*).
* **Administrador (`STHI01` / `HU11`, `HU12`, `HU15`)**
  * Gestión de productos (crear, actualizar, eliminar) y gestión de pedidos (listar, ver detalle, filtrar y actualizar estados).
  * Gestión de inventario (stock inicial, actualización de existencias, descuento automático al comprar, deshabilitación de agotados y alerta de falta de stock).

## Arquitectura y Módulos del Sistema

* **Frontend / Interfaz:** Vistas públicas, **Panel de Cliente** y **Panel de Administrador** (con control de acceso por credenciales y rol, alineado con `RNF01`–`RNF16` y prototipos de Figma).
* **Backend / API y Módulos:** `app_usuarios`, `app_productos`, `app_carrito`, `app_pedido` y `app_inventario`.
* **Base de Datos:** Esquema relacional para usuarios/roles, productos, inventario, carritos, ítems de carrito, pedidos, detalles de pedido y pagos.

## Documentación, UML y Tablero Kanban

* **Historias de usuario y stakeholders / RNF:** `HISTORIA DE USUARIO MH.xlsx` y `Stakeholders MH.xlsx`.
* **Documento y diagramas UML:** Casos de uso, actividades, clases, componentes, objetos, estados y secuencia, además de los prototipos en Figma.
* **Tablero Kanban:** Organizado en **Por hacer**, **Pendientes** y **Entregados** en la pestaña **Proyectos** de GitHub, vinculado a los *Issues* de `HU01`–`HU15` y arquitectura.
