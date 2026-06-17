# Sistema Web de Adopción de Mascotas

Sistema web desarrollado en Laravel para gestionar el registro, visualización y adopción de mascotas. El proyecto utiliza Docker para facilitar la instalación del entorno, MariaDB como base de datos y Cloudinary para el almacenamiento de imágenes.

## Requisitos

* Docker
* Docker Compose
* Git
* Composer
* PHP 8.x
* Laravel
* MariaDB
* Cuenta de Cloudinary

## Tecnologías utilizadas

* Laravel: framework principal del backend.
* PHP: lenguaje de programación.
* MariaDB: sistema gestor de base de datos.
* Docker: contenedorización del entorno.
* Docker Compose: orquestación de servicios.
* Cloudinary: almacenamiento de imágenes.
* PHPUnit: ejecución de pruebas.
* Blade: motor de vistas de Laravel.

## Instalación local

### Clonar el repositorio

```bash
git clone URL_DEL_REPOSITORIO
cd nombre-del-proyecto
```

### Copiar archivo de entorno

```bash
cp .env.example .env
```

### Levantar contenedores Docker

```bash
docker compose up -d --build
```

### Instalar dependencias

```bash
docker compose exec app composer install
```

### Generar clave de Laravel

```bash
docker compose exec app php artisan key:generate
```

## Configuración del archivo .env

```env
APP_NAME="Sistema Adopcion Mascotas"
APP_ENV=local
APP_KEY=
APP_DEBUG=true
APP_URL=http://localhost

DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=mascotas_db
DB_USERNAME=root
DB_PASSWORD=root

CLOUDINARY_CLOUD_NAME=tu_cloud_name
CLOUDINARY_API_KEY=tu_api_key
CLOUDINARY_API_SECRET=tu_api_secret
CLOUDINARY_URL=cloudinary://API_KEY:API_SECRET@CLOUD_NAME
```

## Docker y Docker Compose

Servicios utilizados:

* app: aplicación Laravel.
* db: base de datos MariaDB.
* webserver: servidor web.

Comandos principales:

```bash
docker compose up -d
docker compose down
docker compose restart
docker ps
```

## Migraciones

```bash
docker compose exec app php artisan migrate
```

Recrear base de datos:

```bash
docker compose exec app php artisan migrate:fresh
```

## Seeders

```bash
docker compose exec app php artisan db:seed
```

Migraciones + seeders:

```bash
docker compose exec app php artisan migrate:fresh --seed
```

## Ejecución de pruebas

```bash
docker compose exec app php artisan test
```

o

```bash
docker compose exec app ./vendor/bin/phpunit
```

## Uso de Cloudinary

Variables necesarias:

```env
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CLOUDINARY_URL=
```

Flujo:

1. El usuario selecciona una imagen.
2. Laravel recibe el archivo.
3. Cloudinary almacena la imagen.
4. Se obtiene la URL pública.
5. La URL se guarda en MariaDB.
6. La aplicación muestra la imagen desde Cloudinary.

## Estructura general del proyecto

```txt
app/
bootstrap/
config/
database/
public/
resources/
routes/
storage/
tests/

Dockerfile
docker-compose.yml
.env
README.md
```

## Solución de problemas frecuentes

### Error de conexión a la base de datos

Verificar:

```env
DB_HOST=db
DB_PORT=3306
DB_DATABASE=mascotas_db
DB_USERNAME=root
DB_PASSWORD=root
```

Luego:

```bash
docker compose restart
```

### Error APP_KEY no configurada

```bash
docker compose exec app php artisan key:generate
```

### Error al ejecutar migraciones

```bash
docker ps
docker compose exec app php artisan migrate
```

### Problemas con Cloudinary

Verificar:

```env
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

### Limpiar caché

```bash
docker compose exec app php artisan config:clear
docker compose exec app php artisan cache:clear
docker compose exec app php artisan route:clear
docker compose exec app php artisan view:clear
```
