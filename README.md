# 🍔 EL PARCHE — Sistema Integral de Pedidos y Gestión de Restaurante

Plataforma full-stack multiplataforma diseñada para gestionar de extremo a extremo la operación de un restaurante: catálogo digital, pedidos en mesa y a domicilio, cocina en tiempo real, logística de entregas, control de inventario, reportes de ventas, notificaciones push y un asistente virtual impulsado por IA.

---

## 🛠️ Stack Tecnológico

| Capa | Tecnologías y Servicios |
| :--- | :--- |
| **Frontend (Multiplataforma)** | Flutter (Dart `^3.12.2`), Material Design, `supabase_flutter`, `firebase_core`, `firebase_messaging`, `flutter_local_notifications`, `google_sign_in`, `flutter_map`, `geolocator`, `syncfusion_flutter_pdfviewer`, `pdfx`, `video_player`, `image_picker` |
| **Backend (API REST)** | Node.js (ES Modules), Express `^4.21.2`, WebSockets (`ws`), Multer `^2.5.0` |
| **Base de Datos y Auth** | Supabase (`@supabase/supabase-js` + migraciones PostgreSQL), JWT (`jsonwebtoken`), `bcrypt` / `bcryptjs`, Google Auth (`google-auth-library`) |
| **Servicios en la Nube e IA** | Groq SDK (`groq-sdk` para el Chatbot), Cloudinary (gestión multimedia), Brevo (`@getbrevo/brevo` + `nodemailer` para correos transaccionales), Firebase Admin SDK (notificaciones push FCM) |
| **Despliegue** | Render (Backend API) · Android / iOS / Web / Desktop (Flutter) |

---

## 🚀 Características Principales

### 🔒 1. Autenticación, Seguridad y Roles (RBAC)
* **Registro e Inicio de Sesión:** Autenticación mediante correo y contraseña con emisión de tokens JWT y encriptación con Bcrypt.
* **Verificación y Recuperación:** Envío de códigos de verificación de 6 dígitos por correo electrónico mediante Brevo y flujo de recuperación de cuenta.
* **OAuth con Google:** Inicio de sesión rápido integrado con Google Sign-In y validación de tokens en el servidor.
* **Control de Acceso Basado en Roles:** Middlewares de autorización (`authmiddleware.js`) y navegación diferenciada para **Cliente**, **Mesero**, **Cocina**, **Domiciliario** y **Administrador**.

### 🍽️ 2. Operación del Restaurante por Módulos
* **Experiencia del Cliente:**
  * Exploración del menú por categorías (*Hamburguesas, Perros, Salchipapas, Otros*), buscador y vista de detalle de producto.
  * Visualización de banners promocionales, platos destacados y sistema de calificaciones.
  * Carrito de compras, selección de método de pago, geolocalización/mapa (`flutter_map` + `geolocator`) para pedidos a domicilio y seguimiento del estado en tiempo real.
  * Notificaciones push en primer y segundo plano (FCM) y visor integrado del **Manual de Usuario** en PDF.
* **Panel de Mesero:**
  * Toma de pedidos asignados a número de mesa (`POST /api/pedidos` con `tipo_pedido: "mesa"`).
  * Monitoreo continuo (actualización automática cada 5 segundos) con alertas en la app cuando cocina marca un pedido como `listo` y cierre como `entregado`.
* **Panel de Cocina:**
  * Recepción de comandas y gestión del flujo de preparación: `pendiente` → `en_preparacion` → `listo`.
  * Consulta de disponibilidad de inventario.
* **Módulo de Domiciliarios:**
  * Gestión de pedidos a domicilio con acceso a dirección, teléfono de contacto y detalles de entrega.
* **Panel de Administración:**
  * CRUD completo de productos, platos destacados y banners promocionales (con descripción de descuentos para el chatbot).
  * Control de inventario e ingredientes protegido mediante `service_role` de Supabase.
  * Administración de usuarios internos y clientes, gestión de domicilios y generación de reportes de ventas.

### 🤖 3. Asistente Virtual (`ChatBot` con Groq)
* Chat interactivo integrado en la aplicación conectado al endpoint `/api/chatbot` mediante `groq-sdk`, capaz de orientar a los clientes sobre el menú, precios y promociones vigentes registradas en los banners.

---

## 📂 Estructura del Proyecto

```text
proyectoParche/
├── backend/                          # Servidor API REST en Node.js + Express
│   ├── config/                       # Inicialización de Supabase (anon, service_role, inventario), Firebase y Cloudinary
│   ├── controllers/                  # Lógica de negocio (auth, pedidos, cocina, inventario, chatBot, usuarios, etc.)
│   ├── middlewares/                  # Validación JWT, roles y carga de archivos con Multer
│   ├── migrations/                   # Scripts SQL incrementales para Supabase
│   ├── models/                       # Capa de acceso y consultas a Supabase
│   ├── routes/                       # Definición de rutas de la API REST
│   ├── utils/                        # Envío de correos (Brevo), generación de JWT, logger y respuestas estándar
│   ├── index.js                      # Punto de entrada del servidor Express
│   └── package.json                  # Dependencias y scripts del backend
│
└── frontend/                         # Aplicación multiplataforma en Flutter
    ├── android/                      # Configuración nativa Android y google-services.json
    ├── ios/                          # Configuración nativa iOS
    ├── web/                          # Configuración PWA / Web
    ├── linux/ macos/ windows/        # Soporte de escritorio
    ├── assets/                       # Imágenes, video de fondo y manual.pdf
    ├── lib/
    │   ├── components/               # Widgets reutilizables, drawers, formularios y vistas de administración
    │   ├── models/                   # Modelos de datos (Usuario, Producto, Banner, Destacado, Notificación)
    │   ├── pages/                    # Vistas principales de menú y listado administrativo
    │   ├── pantallas/                # Pantallas por flujo (Login, Registro, Cocina, Mesero, Carrito, Domicilio, Perfil)
    │   ├── services/                 # Consumo de API REST, carrito, navegación por rol y sesión
    │   ├── api_config.dart           # Configuración de URL base (Render / Local / LAN)
    │   ├── app_colors.dart           # Paleta de colores corporativa
    │   ├── firebase_options.dart     # Configuración generada de Firebase
    │   └── main.dart                 # Inicialización de Firebase, Supabase, notificaciones y rutas
    └── pubspec.yaml                  # Dependencias y assets de Flutter
