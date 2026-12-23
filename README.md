# PoManga · Punto de venta

Sistema web de punto de venta para una tienda de mangas. Cobra con lector de código de barras, imprime el ticket en una impresora térmica de 58 mm, lleva el inventario con compras y devoluciones, y saca reportes imprimibles. Funciona sin internet: el servidor corre en la misma computadora de la tienda.

Proyecto final del Corte III de la materia **Aplicaciones Web**, Universidad Politécnica de Sinaloa (UPSIN), grupo TIID 4-1.

![Punto de venta](capturas/punto-venta.png)

## Funciones

- **Inicio de sesión** con contraseñas cifradas y dos roles: administrador y operador (cajero). Cada uno ve solo sus pantallas.
- **Punto de venta** con lector de código de barras, carrito, IVA incluido, pago en efectivo y cálculo del cambio (atajos F2 y F9).
- **Ticket de 58 mm** con el código de barras del folio, que se puede reimprimir.
- **Devoluciones** buscando la venta por su folio, sin devolver más de lo vendido.
- **Productos, géneros, proveedores y usuarios** para el administrador.
- **Compras** a proveedores que suben la existencia.
- **Cuatro reportes**: inventario, ventas, compras y devoluciones.
- **Inicio** con el resumen del día, productos con pocas existencias y lo más vendido.

## Tecnologías

- **Servidor:** Node.js 22 con Express 5
- **Base de datos:** SQLite con `node:sqlite` (10 tablas)
- **Pantallas:** HTML, CSS y JavaScript, sin frameworks
- **Seguridad:** bcryptjs y express-session
- **Equipo:** lector de código de barras USB e impresora térmica de 58 mm (POS-58)

## Cómo correrlo

Necesitas **Node.js 22.13 o más nuevo**. Desde la carpeta del proyecto:

```
npm install
npm run bd:crear
npm start
```

Luego abre **http://localhost:3000** en Chrome o Edge.

> `npm run bd:crear` borra la base de datos y la vuelve a crear con los datos de prueba. Úsalo solo si quieres empezar de cero.

**Usuarios de prueba:**

| Usuario | Contraseña | Rol |
|---|---|---|
| admin | PoManga2026 | Administrador |
| cajero | Ventas2026 | Operador |

## Capturas

| Inicio de sesión | Ticket de 58 mm |
|---|---|
| ![Login](capturas/login.png) | ![Ticket](capturas/ticket.png) |

![Inicio del administrador](capturas/inicio-admin.png)

## Equipo

| Integrante | Área |
|---|---|
| Omar Enrique Gatica Cabanillas | Base de datos, inicio de sesión, sesiones y permisos por rol, API de usuarios, categorías y proveedores |
| Victor Manuel Villaseñor Núñez | API de productos, compras, ventas, devoluciones y reportes |
| Daniel Emilio Carranza Jáuregui | Pantallas del cajero |
| Jesús Andrés Ángeles Gaviño | Pantallas del administrador |

La documentación completa (requerimientos, módulos y modelo de la base de datos) está en `docs/PoManga.pdf`.
