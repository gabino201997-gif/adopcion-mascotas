# Documentación de Despliegue

## 1. Requisitos previos

Antes de desplegar el proyecto se requiere:

* Docker instalado.
* Docker Compose instalado.
* Git instalado.
* Proyecto funcional en Laravel.
* Cuenta de GitHub.
* Cuenta de Cloudinary.
* Base de datos MariaDB o MySQL.
* Archivo `.env.example` configurado.

---

## 2. Configuración del entorno

### Desarrollo

```env
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost
```

### Producción

```env
APP_ENV=production
APP_DEBUG=false
APP_URL=https://midominio.com
```

Generar clave:

```bash
php artisan key:generate
```

Optimizar Laravel:

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

## 3. Variables de entorno necesarias

```env
APP_NAME="Sistema Adopcion Mascotas"
APP_ENV=production
APP_KEY=
APP_DEBUG=false
APP_URL=

DB_CONNECTION=mysql
DB_HOST=
DB_PORT=3306
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CLOUDINARY_URL=
```

---

## 4. Configuración de MariaDB

Configuración recomendada:

```env
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=mascotas_db
DB_USERNAME=root
DB_PASSWORD=root
```

Comprobar conexión:

```bash
php artisan migrate:status
```

---

## 5. Configuración de Cloudinary

Configurar las siguientes variables:

```env
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
CLOUDINARY_URL=
```

Proceso:

1. Crear cuenta en Cloudinary.
2. Obtener credenciales.
3. Registrar variables en `.env`.
4. Reiniciar aplicación.

---

## 6. Configuración Docker

Servicios utilizados:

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

## 7. Despliegue en Render paso a paso

### Paso 1

Subir proyecto a GitHub.

### Paso 2

Crear cuenta en Render.

### Paso 3

Seleccionar:

```txt
New Web Service
```

### Paso 4

Conectar repositorio GitHub.

### Paso 5

Seleccionar Docker.

### Paso 6

Configurar variables de entorno.

### Paso 7

Ejecutar despliegue.

### Paso 8

Verificar logs.

### Paso 9

Ejecutar migraciones:

```bash
php artisan migrate --force
```

### Paso 10

Validar acceso desde navegador.

---

## 8. Despliegue en AWS paso a paso

### Servicios sugeridos

* EC2
* RDS
* CloudWatch
* Route53

### Pasos

1. Crear cuenta AWS.
2. Crear instancia EC2.
3. Instalar Docker.
4. Instalar Docker Compose.
5. Clonar repositorio.
6. Configurar `.env`.
7. Configurar Cloudinary.
8. Configurar RDS.
9. Ejecutar Docker Compose.
10. Ejecutar migraciones.
11. Configurar dominio.
12. Configurar HTTPS.

Ejemplo:

```bash
git clone URL_DEL_REPOSITORIO
cd proyecto
docker compose up -d --build
```

---

## 9. Configuración de dominio

Pasos:

1. Comprar dominio.
2. Configurar DNS.
3. Crear registros A o CNAME.
4. Asociar al servidor.

Ejemplo:

```txt
A → IP_SERVIDOR
CNAME → dominio.render.com
```

---

## 10. Configuración HTTPS / SSL

### Render

SSL automático.

### AWS

Puede utilizarse:

* AWS Certificate Manager.
* Let's Encrypt.

Siempre usar:

```txt
https://
```

---

## 11. Migraciones en producción

Ejecutar:

```bash
php artisan migrate --force
```

Con Docker:

```bash
docker compose exec app php artisan migrate --force
```

---

## 12. Seeders en producción

Solo si son necesarios:

```bash
php artisan db:seed --force
```

Con Docker:

```bash
docker compose exec app php artisan db:seed --force
```

---

## 13. Estrategia de backups

### Base de datos

```bash
mysqldump -u usuario -p mascotas_db > backup.sql
```

### Restaurar

```bash
mysql -u usuario -p mascotas_db < backup.sql
```

Recomendaciones:

* Backup diario.
* Backup antes de despliegues.
* Almacenamiento externo.

---

## 14. Monitoreo

Monitorear:

* CPU.
* RAM.
* Base de datos.
* Errores HTTP.
* Disponibilidad del sistema.

Herramientas:

* Render Logs.
* AWS CloudWatch.

---

## 15. Logs

Logs Laravel:

```txt
storage/logs/laravel.log
```

Logs Docker:

```bash
docker compose logs
docker compose logs app
docker compose logs -f
```

---

## 16. Solución de problemas frecuentes

### Error APP_KEY

```bash
php artisan key:generate
```

### Error de conexión a base de datos

Verificar:

```env
DB_HOST=
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=
```

### Error Cloudinary

Verificar:

```env
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

### Limpiar caché

```bash
php artisan config:clear
php artisan cache:clear
php artisan route:clear
php artisan view:clear
```

---

## 17. Comparación de plataformas

| Plataforma | Laravel   | Docker | MariaDB  | Cloudinary | Facilidad |
| ---------- | --------- | ------ | -------- | ---------- | --------- |
| Render     | Excelente | Sí     | Sí       | Sí         | Alta      |
| AWS        | Excelente | Sí     | Sí       | Sí         | Media     |
| 000webhost | Limitado  | No     | Limitado | Sí         | Baja      |

---

## 18. Recomendación final

### Desarrollo

✅ Docker local

### Presentación académica

✅ Render

### Producción

✅ AWS

### Motivo

Render es la opción más sencilla para estudiantes y presentaciones.

AWS es la mejor opción cuando el proyecto necesita crecer y escalar.
