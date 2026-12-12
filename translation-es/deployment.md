# Despliegue

- [Introducción](#introduction)
- [Requisitos del servidor](#server-requirements)
    - [Requisitos de PHP de Laravel](#laravel-php-requirements)
- [Configuración del servidor](#server-configuration)
    - [Nginx](#nginx)
    - [FrankenPHP](#frankenphp)
    - [Permisos del directorio](#directory-permissions)
- [Optimización](#optimization)
    - [Almacenamiento en caché de la configuración](#optimizing-configuration-loading)
    - [Almacenamiento en caché de eventos](#caching-events)
    - [Almacenamiento en caché de rutas](#optimizing-route-loading)
    - [Almacenamiento en caché de vistas](#optimizing-view-loading)
- [Recarga de servicios](#reloading-services)
- [Modo de depuración](#debug-mode)
- [La ruta de salud](#the-health-route)
- [Despliegue con Laravel Cloud o Forge](#deploying-with-cloud-or-forge)

<a name="introduction"></a>
## Introducción

Cuando esté listo para desplegar su aplicación de Laravel en producción, hay algunas cosas importantes que puede hacer para asegurarse de que su aplicación se ejecute de la forma más eficiente posible. En este documento, se abordan algunos puntos de partida excelentes para garantizar que su aplicación de Laravel se despliegue correctamente.

<a name="server-requirements"></a>
## Requisitos del servidor

<a name="laravel-php-requirements"></a>
### Requisitos de PHP de Laravel

Laravel 13 requiere PHP 8.3 o superior. Su servidor debe ejecutar una versión compatible de PHP y tener las extensiones de PHP que requiere el framework de Laravel.

Para Laravel 13, el requisito mínimo de PHP es:

<div class="content-list" markdown="1">

- PHP >= 8.3

</div>

Laravel también requiere las siguientes extensiones de PHP:

<div class="content-list" markdown="1">

- Extensión Ctype de PHP
- Extensión cURL de PHP
- Extensión DOM de PHP
- Extensión Fileinfo de PHP
- Extensión Filter de PHP
- Extensión Hash de PHP
- Extensión Mbstring de PHP
- Extensión OpenSSL de PHP
- Extensión PCRE de PHP
- Extensión PDO de PHP
- Extensión Session de PHP
- Extensión Tokenizer de PHP
- Extensión XML de PHP

</div>

Puede comprobar la versión de PHP instalada en su servidor con:

```shell
php -v
```

Su versión de PHP debe ser 8.3 o superior para ejecutar Laravel 13.

<a name="server-configuration"></a>
## Configuración del servidor

<a name="nginx"></a>
### Nginx

Si va a desplegar su aplicación en un servidor que ejecuta Nginx, puede utilizar el siguiente archivo de configuración como punto de partida para configurar su servidor web. Probablemente, este archivo deberá personalizarse según la configuración de su servidor. **Si necesita ayuda para administrar su servidor, considere usar una plataforma de Laravel totalmente administrada como [Laravel Cloud](https://cloud.laravel.com).**

Asegúrese de que, como en la configuración siguiente, su servidor web dirija todas las solicitudes al archivo `public/index.php` de su aplicación. Nunca intente mover el archivo `index.php` a la raíz de su proyecto, ya que servir la aplicación desde la raíz del proyecto expondrá muchos archivos de configuración confidenciales al público de Internet:

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name example.com;
    root /srv/example.com/public;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    index index.php;

    charset utf-8;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    error_page 404 /index.php;

    location ~ ^/index\.php(/|$) {
        fastcgi_pass unix:/var/run/php/php8.3-fpm.sock;
        fastcgi_param SCRIPT_FILENAME $realpath_root$fastcgi_script_name;
        include fastcgi_params;
        fastcgi_buffer_size 32k;
        fastcgi_buffers 8 32k;
        fastcgi_busy_buffers_size 64k;
        fastcgi_hide_header X-Powered-By;
    }

    location ~ \.php$ {
        return 404;
    }

    location ~ /\.(?!well-known).* {
        deny all;
    }
}
```

<a name="frankenphp"></a>
### FrankenPHP

[FrankenPHP](https://frankenphp.dev/) también puede usarse para servir sus aplicaciones de Laravel. FrankenPHP es un servidor de aplicaciones PHP moderno escrito en Go. Para servir una aplicación PHP de Laravel con FrankenPHP, simplemente puede invocar su comando `php-server`:

```shell
frankenphp php-server -r public/
```

Para aprovechar funciones más potentes compatibles con FrankenPHP, como su integración con [Laravel Octane](/docs/{{version}}/octane), HTTP/3, la compresión moderna o la capacidad de empaquetar aplicaciones de Laravel como binarios independientes, consulte la [documentación de FrankenPHP sobre Laravel](https://frankenphp.dev/docs/laravel/).

<a name="directory-permissions"></a>
### Permisos del directorio

Laravel necesitará escribir en los directorios `bootstrap/cache` y `storage`, por lo que debe asegurarse de que el propietario del proceso del servidor web tenga permiso para escribir en estos directorios.

<a name="optimization"></a>
## Optimización

Al desplegar su aplicación en producción, hay varios archivos que deben almacenarse en caché, incluidos su configuración, eventos, rutas y vistas. Laravel proporciona un único y práctico comando Artisan `optimize` que almacenará en caché todos estos archivos. Este comando normalmente debe invocarse como parte del proceso de despliegue de su aplicación:

```shell
php artisan optimize
```

El método `optimize:clear` puede usarse para eliminar todos los archivos de caché generados por el comando `optimize`, así como todas las claves del controlador de caché predeterminado:

```shell
php artisan optimize:clear
```

En la siguiente documentación, se describe cada uno de los comandos granulares de optimización que ejecuta el comando `optimize`.

<a name="optimizing-configuration-loading"></a>
### Almacenamiento en caché de la configuración

Al desplegar su aplicación en producción, debe asegurarse de ejecutar el comando Artisan `config:cache` durante su proceso de despliegue:

```shell
php artisan config:cache
```

Este comando combinará todos los archivos de configuración de Laravel en un único archivo almacenado en caché, lo que reduce considerablemente el número de accesos que el framework debe realizar al sistema de archivos al cargar sus valores de configuración.

> [!WARNING]
> Si ejecuta el comando `config:cache` durante su proceso de despliegue, asegúrese de llamar a la función `env` solo desde dentro de sus archivos de configuración. Una vez que la configuración se haya almacenado en caché, el archivo `.env` no se cargará y todas las llamadas a la función `env` para variables de `.env` devolverán `null`.

<a name="caching-events"></a>
### Almacenamiento en caché de eventos

Debe almacenar en caché las asignaciones de eventos a listeners detectadas automáticamente en su aplicación durante su proceso de despliegue. Esto puede lograrse invocando el comando Artisan `event:cache` durante el despliegue:

```shell
php artisan event:cache
```

<a name="optimizing-route-loading"></a>
### Almacenamiento en caché de rutas

Si está creando una aplicación grande con muchas rutas, debe asegurarse de ejecutar el comando Artisan `route:cache` durante su proceso de despliegue:

```shell
php artisan route:cache
```

Este comando reduce todos los registros de rutas a una única llamada a un método dentro de un archivo almacenado en caché, lo que mejora el rendimiento al registrar cientos de rutas.

<a name="optimizing-view-loading"></a>
### Almacenamiento en caché de vistas

Al desplegar su aplicación en producción, debe asegurarse de ejecutar el comando Artisan `view:cache` durante su proceso de despliegue:

```shell
php artisan view:cache
```

Este comando precompila todas sus vistas Blade para que no se compilen bajo demanda, lo que mejora el rendimiento de cada solicitud que devuelve una vista.

<a name="reloading-services"></a>
## Recarga de servicios

> [!NOTE]
> Al desplegar en [Laravel Cloud](https://cloud.laravel.com), no es necesario usar el comando `reload`, ya que la recarga sin interrupciones de todos los servicios se gestiona automáticamente.

Tras desplegar una nueva versión de su aplicación, cualquier servicio de ejecución prolongada, como los trabajadores de la cola, Laravel Reverb o Laravel Octane, debe recargarse o reiniciarse para usar el nuevo código. Laravel proporciona un único comando Artisan `reload` que terminará estos servicios:

```shell
php artisan reload
```

Si no está usando [Laravel Cloud](https://cloud.laravel.com), debe configurar manualmente un monitor de procesos que pueda detectar cuándo terminan sus procesos recargables y reiniciarlos automáticamente.

<a name="debug-mode"></a>
## Modo de depuración

La opción debug en su archivo de configuración `config/app.php` determina cuánta información sobre un error se muestra realmente al usuario. De forma predeterminada, esta opción está configurada para respetar el valor de la variable de entorno `APP_DEBUG`, que se almacena en el archivo `.env` de su aplicación.

> [!WARNING]
> **En su entorno de producción, este valor siempre debe ser `false`. Si la variable `APP_DEBUG` está establecida en `true` en producción, corre el riesgo de exponer valores de configuración confidenciales a los usuarios finales de su aplicación.**

<a name="the-health-route"></a>
## La ruta de salud

Laravel incluye una ruta de verificación de salud integrada que puede usarse para monitorear el estado de su aplicación. En producción, esta ruta puede usarse para informar del estado de su aplicación a un monitor de disponibilidad, un balanceador de carga o un sistema de orquestación como Kubernetes.

De forma predeterminada, la ruta de verificación de salud se sirve en `/up` y devolverá una respuesta HTTP 200 si la aplicación se ha iniciado sin excepciones. En caso contrario, se devolverá una respuesta HTTP 500. Puede configurar la URI de esta ruta en el archivo `bootstrap/app` de su aplicación:

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up', // [tl! remove]
    health: '/status', // [tl! add]
)
```

Cuando se realizan solicitudes HTTP a esta ruta, Laravel también despachará un evento `Illuminate\Foundation\Events\DiagnosingHealth`, lo que le permite realizar comprobaciones de salud adicionales relevantes para su aplicación. Dentro de un [escuchador de eventos](/docs/{{version}}/events) para este evento, puede comprobar el estado de la base de datos o de la caché de su aplicación. Si detecta un problema con su aplicación, simplemente puede lanzar una excepción desde el escuchador de eventos.

<a name="deploying-with-cloud-or-forge"></a>
## Despliegue con Laravel Cloud o Forge

<a name="laravel-cloud"></a>
#### Laravel Cloud

Si desea una plataforma de despliegue totalmente administrada y con escalado automático optimizada para Laravel, consulte [Laravel Cloud](https://cloud.laravel.com). Laravel Cloud es una plataforma de despliegue robusta para Laravel que ofrece computación administrada, bases de datos, cachés y almacenamiento de objetos.

Despliegue su aplicación Laravel en Cloud y descubra lo sencillo que es escalarla. Laravel Cloud está optimizado por los creadores de Laravel para funcionar sin problemas con el framework, de modo que pueda seguir desarrollando sus aplicaciones Laravel como de costumbre.

<a name="laravel-forge"></a>
#### Laravel Forge

Si prefiere administrar sus propios servidores pero no se siente cómodo configurando todos los distintos servicios necesarios para ejecutar una aplicación de Laravel robusta, [Laravel Forge](https://forge.laravel.com) es una plataforma de administración de servidores VPS para aplicaciones de Laravel.

Laravel Forge puede crear servidores en diversos proveedores de infraestructura, como DigitalOcean, Linode, AWS y más. Además, Forge instala y administra todas las herramientas necesarias para crear aplicaciones de Laravel robustas, como Nginx, MySQL, Redis, Memcached, Beanstalk y más.
