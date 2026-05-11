# Trabajo Práctico Integrador: Diseño de Modelo de Datos con Prisma y MySQL

## Descripción del Proyecto
Este proyecto consiste en la extensión de un sistema base de implementando un modelo de datos relacional utilizando **Prisma ORM** y **MySQL**. Se han agregado entidades para gestionar usuarios, órdenes y el detalle de las mismas, estableciendo relaciones complejas para simular un escenario real.

## 🛠️ Tecnologías Utilizadas
* **Node.js** & **Express**
* **Prisma ORM**
* **MySQL** (Base de datos relacional)
* **Git** & **GitHub** para control de versiones

## Modelo de Datos
El modelo final incluye las siguientes entidades y relaciones:

1.  **Category**: Clasificación de productos (1:N con Product).
2.  **Product**: Artículos disponibles (1:N con OrderItem).
3.  **User**: Usuarios del sistema (1:N con Order).
4.  **Order**: Cabecera de la compra realizada por un usuario (1:N con OrderItem).
5.  **OrderItem**: Entidad intermedia que resuelve la relación **Muchos a Muchos** entre *Order* y *Product*, permitiendo registrar la cantidad y precio de cada producto en una orden específica.

### Relaciones Implementadas:
* `User 1 ─── N Order`
* `Order 1 ─── N OrderItem`
* `Product 1 ─── N OrderItem`
* `Category 1 ─── N Product`

## 🚀 Instalación y Ejecución

### 1. Clonar el repositorio
```bash
git clone [https://github.com/LomBenja726/TP-Lombardo--Prisma-MySQL.git](https://github.com/LomBenja726/TP-Lombardo--Prisma-MySQL.git)
cd TP-Lombardo--Prisma-MySQL
