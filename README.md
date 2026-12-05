# GamesStorm — E-Commerce & Punto de Venta (PDV)

Sistema integral de comercio electrónico y punto de venta para una tienda de videojuegos, consolas y accesorios. Unifica una **Tienda Web para clientes**, una **API REST con transacciones en MySQL** y una **aplicación de escritorio en Python (PyQt6)** para cobro en mostrador y administración, compartiendo inventario y ventas en tiempo real.

![Node.js](https://img.shields.io/badge/Node.js-LTS-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-API%20REST-000000?logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0+-4479A1?logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![PyQt6](https://img.shields.io/badge/PyQt6-Desktop%20UI-41CD52?logo=qt&logoColor=white)
![Mercado Pago](https://img.shields.io/badge/Mercado%20Pago-Checkout%20Pro-009EE3?logo=mercadopago&logoColor=white)

---

## Funcionalidades principales

### Tienda Web (`AppWeb`)
* **Catálogo dinámico:** filtrado de productos por categoría y disponibilidad directo desde MySQL.
* **Carrito de compras persistente:** sincronizado con la cuenta del cliente en base de datos.
* **Pasarela de pagos:** integración con **Mercado Pago (Checkout Pro)** y vista unificada de resultado (`ResultadoPago.html`) para pagos aprobados, pendientes o fallidos.
* **Perfil de cliente:** gestión de datos, direcciones de envío, historial de compras y **cancelación de pedidos pendientes** mediante ventana modal con devolución automática de stock.

### Punto de Venta y Panel Admin (`PuntoVenta`)
* **Módulo Empleado (`Empleado.py`):** cobro rápido en mostrador (PDV) con descuento inmediato de inventario.
* **Módulo Administrador (`Admin.py`):** gestión de productos, usuarios, ventas y reportes del negocio.

### Backend y Base de Datos (`DB`)
* **Arquitectura MVC:** separación limpia en rutas, controladores, modelos y middlewares.
* **Seguridad:** autenticación mediante **JWT** con control de acceso por roles (`CLIENTE` y `USUARIO`) y contraseñas cifradas con `bcrypt`.
* **Integridad transaccional:** las ventas y cancelaciones ejecutan transacciones SQL (`BEGIN`, `COMMIT`, `ROLLBACK`) con bloqueo de filas (`FOR UPDATE`) para evitar inconsistencias de stock.

---

## Estructura del proyecto

```text
games-storm/
├── AppWeb/                     # Frontend web para clientes (HTML, CSS, JS modular)
│   ├── js/                     # Lógica de API, Auth, Catálogo, Pagos y Perfil
│   ├── pages/                  # Auth.html, Catalogo.html, Perfil.html, ResultadoPago.html
│   └── styles/                 # Hojas de estilo por vista
├── DB/                         # Backend API REST (Node.js + Express)
│   ├── src/
│   │   ├── config/             # Conexión Singleton a MySQL (conexion_db.js)
│   │   ├── controllers/        # Lógica de negocio por recurso
│   │   ├── middlewares/        # Verificación de JWT y roles
│   │   ├── models/             # Consultas y transacciones SQL
│   │   ├── routes/             # Endpoints REST
│   │   └── schema/             # Script de base de datos (BDGamesStorm.sql)
│   ├── .env.example            # Plantilla de variables de entorno
│   └── index.js                # Punto de entrada del servidor
├── PuntoVenta/                 # Aplicación de escritorio en Python (PyQt6)
│   ├── Empleado.py             # Interfaz de Punto de Venta (Mostrador)
│   └── Admin.py                # Panel administrativo
├── requirements.txt            # Dependencias de Python
└── README.md
```

---

## Stack tecnológico

| Capa | Tecnologías |
| :--- | :--- |
| **Frontend Web** | HTML5, CSS3, JavaScript (ES Modules), Live Server |
| **Escritorio (PDV / Admin)** | Python 3.10+, PyQt6, `mysql-connector-python`, `bcrypt` |
| **Backend API** | Node.js, Express, `mysql2/promise`, JWT, `bcrypt`, `cors`, `dotenv` |
| **Pagos** | Mercado Pago SDK (Checkout Pro) |
| **Base de Datos** | MySQL 8.0+ (13 tablas relacionales) |

---

## Requisitos previos

Antes de ejecutar el proyecto, asegúrate de contar con:

1. **MySQL Server 8.0+** y un gestor como **MySQL Workbench** o **DBeaver**.
2. **Node.js** (versión LTS recomendada).
3. **Python 3.10** o superior.
4. **Visual Studio Code** con la extensión **Live Server** instalada.

---

## Guía de instalación y ejecución

### 1. Clonar el repositorio
```bash
git clone [https://github.com/gael-hernandez-dev/games-storm.git](https://github.com/gael-hernandez-dev/games-storm.git)
cd games-storm
```

### 2. Importar la base de datos (MySQL)
1. Abre **MySQL Workbench** o **DBeaver** y conéctate a tu servidor local.
2. Abre el archivo `DB/src/schema/BDGamesStorm.sql`.
3. Ejecuta el script completo.
4. Refresca tus esquemas y verifica que exista la base de datos **`games_storm`** con sus **13 tablas**.

### 3. Configurar e iniciar el Backend (`DB`)
1. Entra a la carpeta del servidor e instala las dependencias:
   ```bash
   cd DB
   npm install
   ```
2. Crea tu archivo `.env` a partir de `.env.example` y coloca tus credenciales locales de MySQL (y tu token de Mercado Pago si probarás Checkout Pro):
   ```env
   DB_HOST=localhost
   DB_USER=root
   DB_PASSWORD=tu_contrasena
   DB_NAME=games_storm
   DB_PORT=3306
   ```
3. Inicia el servidor y mantén esta terminal abierta:
   ```bash
   node index.js
   ```

### 4. Instalar dependencias y ejecutar el Punto de Venta (`PuntoVenta`)
1. Desde la raíz del proyecto, crea y activa un entorno virtual *(opcional pero recomendado)*:
   ```bash
   python -m venv .venv
   # En Windows:
   .venv\Scripts\activate
   ```
2. Instala las librerías de Python:
   ```bash
   pip install -r requirements.txt
   ```
3. Entra a `PuntoVenta` y ejecuta el módulo que necesites:
   ```bash
   cd PuntoVenta

   # Módulo de Punto de Venta (Empleado)
   python Empleado.py

   # Módulo Administrativo (Admin)
   python Admin.py
   ```

### 5. Iniciar la Tienda Web (`AppWeb`)
1. Verifica que el servidor de Node.js (Paso 3) esté en ejecución.
2. Abre la carpeta del proyecto en **Visual Studio Code**.
3. Ubica `AppWeb/pages/Auth.html`, haz clic derecho y selecciona **"Open with Live Server"** (o presiona **Go Live** en la barra inferior).
4. Se abrirá el navegador en la pantalla de inicio de sesión y registro de clientes.

---

## 👥 Equipo de desarrollo

* **Dilan Gael Hernández Revilla** — *Arquitectura Backend (API REST), Base de Datos e Integración Web*
* **Demian Sánchez Romero** — *Desarrollo Frontend (JS Dinámico) e Integración de PDV con MySQL*
* **Erick Varuch Rodriguez Enciso** — *Diseño UI (Qt Designer) e Integración del Módulo Administrativo con BD*
* **Derek Alfredo Rosales Cuvas** — *Diseño UI (Qt Designer) y Desarrollo de Interfaz PDV en Qt (Login, Ventas y Emisión de Tickets)*