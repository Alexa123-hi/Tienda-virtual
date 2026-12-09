# 🚗 NAYLEX Store — E-commerce de repuestos con pagos Wompi

Aplicación web de comercio electrónico para la **compra y venta de repuestos de vehículos y maquinaria**, construida a partir de las necesidades de un negocio real. Incluye pasarela de pagos, gestión completa de pedidos, devoluciones, notificaciones y panel administrativo, sobre una base de datos **Oracle** con lógica de negocio en **PL/SQL**.

---

## ✨ Funcionalidades

- 🔎 **Catálogo de repuestos:** búsqueda por vehículo y por maquinaria, con stock por referencia.
- 🛒 **Carrito y checkout:** direcciones de envío, métodos de pago guardados y cálculo de impuestos y envío.
- 💳 **Pagos con Wompi:** widget de pago, **firma de integridad SHA-256** y confirmación segura por **webhook** con validación de firma.
- 📦 **Ciclo de vida del pedido:** estados, cancelación, **expiración automática** de pedidos pendientes (cron) y asignación a repartidor.
- ↩️ **Devoluciones** y 🔔 **notificaciones** al usuario.
- 🧑‍💼 **Panel de administración:** productos, imágenes, proveedores, pedidos y ventas.
- 👥 **Roles:** administrador, vendedor y cliente.
- 📧 **Correo transaccional** (Brevo) para la recuperación de contraseña.

## 🗄️ Base de datos

- **Oracle Autonomous Database** con modelo relacional **normalizado**.
- Lógica de negocio en **PL/SQL**: procedimientos almacenados (creación transaccional de pedidos, expiración de pedidos, devoluciones), funciones (stock, totales con impuestos, validaciones) y secuencias.
- Transacciones explícitas con *commit/rollback* para garantizar la consistencia en el flujo de compra.

## 🛠️ Tecnologías

- **Backend:** PHP 8.1 (arquitectura **MVC** propia, router y autoloader)
- **Base de datos:** Oracle Autonomous Database · PL/SQL · OCI8
- **Pagos:** Wompi (widget + webhook)
- **Correo:** Brevo API
- **Despliegue:** Docker · Railway
- **Documentación:** diagramas UML (casos de uso y clases) en PlantUML · manual de usuario

## 🏗️ Arquitectura

```
public/index.php (router)
 ├── Controllers/   → lógica de cada módulo (Checkout, Wompi, Pedido, Admin, Devolución…)
 ├── models/        → acceso a datos Oracle (OCI8)
 ├── views/         → interfaz (PHP + HTML/CSS/JS)
 ├── middleware/    → autenticación y roles
 └── sql/           → procedimientos, funciones y scripts PL/SQL
```

## 🚀 Cómo ejecutarlo

```bash
# Configura las variables de entorno (Oracle, Wompi y Brevo); consulta ORACLE_SETUP.md
php -S localhost:8080 -t public
```

En producción se despliega con Docker en Railway (`Dockerfile`, `railway.json`).

## 📸 Capturas

<!-- Agrega aquí capturas de la tienda, del checkout y del panel admin -->

## 👥 Equipo

Proyecto académico de **Gestión de Bases de Datos**, Universidad Cooperativa de Colombia (2026). La solución completa incluye **aplicación web, aplicación de escritorio y aplicación móvil**, cada una desarrollada por un integrante del equipo.

**Nikol Alexandra Velandia Ortiz:** desarrollo de la **aplicación web** (este repositorio).
