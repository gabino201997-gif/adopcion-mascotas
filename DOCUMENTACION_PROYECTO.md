# Documentación Técnica del Proyecto

## 1. Arquitectura completa del sistema

El sistema está desarrollado bajo una arquitectura basada en Laravel siguiendo el patrón MVC (Modelo - Vista - Controlador).

### Componentes principales

* Frontend: Blade Templates de Laravel.
* Backend: Laravel.
* Base de datos: MariaDB.
* Almacenamiento de imágenes: Cloudinary.
* Contenedorización: Docker y Docker Compose.

### Arquitectura General

```txt
Usuario
   │
   ▼
Navegador Web
   │
   ▼
Laravel (Rutas)
   │
   ▼
Controladores
   │
   ▼
Modelos
   │
   ▼
MariaDB

Cloudinary
   ▲
   │
Subida de Imágenes
```

---

## 2. Diagrama lógico de capas

```txt
┌────────────────────┐
│ Capa de Presentación │
│ Blade / HTML / CSS  │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Capa de Negocio    │
│ Controllers        │
│ Services           │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Capa de Datos      │
│ Models             │
│ Eloquent ORM       │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ MariaDB            │
└────────────────────┘
```

---

## 3. Tecnologías utilizadas y justificación

### Laravel

Framework robusto que permite desarrollar aplicaciones seguras y mantenibles.

### PHP

Lenguaje principal utilizado por Laravel.

### Docker

Facilita la ejecución del proyecto en cualquier equipo.

### Docker Compose

Permite administrar varios contenedores desde un único archivo.

### MariaDB

Base de datos relacional rápida y compatible con MySQL.

### Cloudinary

Almacena imágenes en la nube evitando sobrecargar el servidor.

### PHPUnit

Permite realizar pruebas automatizadas.

---

## 4. Estructura de carpetas

```txt
app/
├── Http/
│   ├── Controllers/
│   └── Middleware/

bootstrap/

config/

database/
├── factories/
├── migrations/
├── seeders/

public/

resources/
├── css/
├── js/
├── views/

routes/
├── web.php
├── api.php

storage/

tests/

vendor/
```

---

## 5. Entidades y relaciones

### Usuarios

* id
* name
* email
* password

### Mascotas

* id
* nombre
* especie
* raza
* edad
* descripcion
* imagen_url
* estado

### Solicitudes

* id
* usuario_id
* mascota_id
* estado
* fecha

### Relaciones

```txt
Usuario
   │
   ├──────< Solicitudes >──────┤
                               │
                            Mascota
```

---

## 6. Flujo de autenticación

1. Usuario ingresa correo y contraseña.
2. Laravel valida credenciales.
3. Se crea una sesión autenticada.
4. Se permite acceso a módulos protegidos.
5. Middleware verifica permisos.
6. El usuario puede cerrar sesión.

---

## 7. Flujo de adopción de mascotas

1. Usuario inicia sesión.
2. Consulta mascotas disponibles.
3. Selecciona una mascota.
4. Envía solicitud de adopción.
5. Se registra la solicitud.
6. Administrador revisa la solicitud.
7. Se aprueba o rechaza.
8. Si es aprobada la mascota cambia de estado.

---

## 8. Integración con Cloudinary

### Flujo

```txt
Formulario
    │
    ▼
Laravel
    │
    ▼
Cloudinary
    │
    ▼
URL pública
    │
    ▼
MariaDB
```

### Beneficios

* Menor uso de almacenamiento local.
* Mejor rendimiento.
* Acceso global a imágenes.

---

## 9. Configuración de MariaDB

Variables utilizadas:

```env
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=mascotas_db
DB_USERNAME=root
DB_PASSWORD=root
```

---

## 10. Configuración Docker

Servicios:

```txt
app
db
webserver
```

Comandos principales:

```bash
docker compose up -d --build
docker compose down
docker compose restart
docker ps
```

---

## 11. Variables de entorno

```env
APP_NAME=
APP_ENV=
APP_KEY=
APP_DEBUG=
APP_URL=

DB_CONNECTION=
DB_HOST=
DB_PORT=
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CLOUDINARY_URL=
```

---

## 12. Controladores principales

### AuthController

Gestiona autenticación.

### MascotaController

Gestiona mascotas.

### AdopcionController

Gestiona solicitudes de adopción.

### AdminController

Gestiona procesos administrativos.

---

## 13. Rutas principales

Archivo:

```txt
routes/web.php
```

Ejemplos:

```php
Route::get('/', function () {
    return view('welcome');
});

Route::resource('mascotas', MascotaController::class);

Route::resource('adopciones', AdopcionController::class);
```

---

## 14. Estrategia de testing

Pruebas recomendadas:

* Registro de usuarios.
* Inicio de sesión.
* Registro de mascotas.
* Solicitudes de adopción.
* Integración Cloudinary.
* Validaciones.

Ejecución:

```bash
docker compose exec app php artisan test
```

---

## 15. Consideraciones de seguridad

* No subir .env al repositorio.
* Usar APP_DEBUG=false en producción.
* Utilizar HTTPS.
* Validar formularios.
* Usar middleware.
* Cifrar contraseñas.
* Realizar backups periódicos.

---

## 16. Mejoras futuras

* API REST.
* Notificaciones por correo.
* Roles y permisos.
* Dashboard administrativo.
* Reportes estadísticos.
* Integración CI/CD.
* Integración con pagos para donaciones.
* Aplicación móvil.
