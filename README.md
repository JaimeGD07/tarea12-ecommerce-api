# API de E-commerce Segura con Swagger Completo

API RESTful desarrollada con Laravel 12 para la gestión de un e-commerce básico: catálogo de productos, clientes registrados, órdenes de compra y procesamiento de pagos mediante Stripe. Incluye autenticación JWT y documentación completa vía Swagger/OpenAPI.

## Tecnologías

- Laravel 12 (PHP 8.4)
- MySQL 8.0
- Autenticación: `tymon/jwt-auth`
- Pagos: `stripe/stripe-php`
- Documentación: `darkaonline/l5-swagger`
- Docker (PHP-FPM + Nginx + MySQL + phpMyAdmin)

## Requisitos previos

- Docker y Docker Compose instalados
- Cuenta de Stripe (modo test) con tu clave secreta (`sk_test_...`)

## Instalación

1. Clonar el repositorio:

```bash
   git clone https://github.com/TU_USUARIO/tarea12-ecommerce-api-laravel.git
   cd tarea12-ecommerce-api-laravel
```

2. Copiar el archivo de variables de entorno:

```bash
   cp src/.env.example src/.env
```

3. Editar `src/.env` y completar `STRIPE_SECRET` con tu clave de prueba de Stripe.

4. Levantar los contenedores:

```bash
   docker compose build app
   docker compose up -d
```

5. Instalar dependencias de Composer (si el volumen no las trae):

```bash
   docker compose exec app composer install
```

6. Generar las claves de la aplicación y de JWT:

```bash
   docker compose exec app php artisan key:generate
   docker compose exec app php artisan jwt:secret
```

7. Ejecutar migraciones y seeders:

```bash
   docker compose exec app php artisan migrate --seed
```

8. Generar la documentación de Swagger:

```bash
   docker compose exec app php artisan l5-swagger:generate
```

9. La API estará disponible en `http://localhost:8030/api` y la documentación en `http://localhost:8030/api/documentation`.

## Endpoints principales

| Método | Ruta | Descripción | Auth |
|---|---|---|---|
| POST | `/api/auth/register` | Registro de cliente | No |
| POST | `/api/auth/login` | Inicio de sesión | No |
| GET | `/api/auth/me` | Datos del usuario autenticado | Sí |
| POST | `/api/auth/logout` | Cerrar sesión | Sí |
| POST | `/api/auth/refresh` | Refrescar token JWT | Sí |
| GET | `/api/products` | Listado de productos | No |
| GET | `/api/products/{id}` | Detalle de producto | No |
| POST | `/api/products` | Crear producto | Sí |
| PUT | `/api/products/{id}` | Actualizar producto | Sí |
| DELETE | `/api/products/{id}` | Eliminar producto | Sí |
| POST | `/api/orders` | Crear orden de compra | Sí |
| GET | `/api/orders` | Historial de compras | Sí |
| GET | `/api/orders/{id}` | Detalle de orden | Sí |
| POST | `/api/orders/{id}/pay` | Generar intento de pago (Stripe) | Sí |
| POST | `/api/orders/{id}/confirm` | Confirmar estado del pago | Sí |

La documentación interactiva completa (con esquemas de request/response) está disponible en Swagger UI.

## Autenticación

Todas las rutas protegidas requieren el header:

```
Authorization: Bearer {token}
```

El token se obtiene en `/api/auth/login` o `/api/auth/register`.

## Pruebas con Stripe

Para simular un pago exitoso en modo test, se puede usar el método de pago de prueba `pm_card_visa` (equivalente a la tarjeta `4242 4242 4242 4242`) contra la API de Stripe directamente, dado que este proyecto no incluye frontend con Stripe.js.

## Estructura de base de datos

- `users` — clientes registrados
- `products` — catálogo de productos
- `orders` — órdenes de compra
- `order_items` — detalle de productos por orden
- `payments` — registro de transacciones de Stripe

## Autor

Jaime Ernesto Gil Díaz — Kodigo Full Stack Jr.