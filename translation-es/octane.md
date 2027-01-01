# Laravel Octane

- [Introducción](#introduction)
- [Instalación](#installation)
- [Requisitos previos del servidor](#server-prerequisites)
    - [FrankenPHP](#frankenphp)
    - [RoadRunner](#roadrunner)
    - [Swoole](#swoole)
- [Servir tu aplicación](#serving-your-application)
    - [Servir tu aplicación vía HTTPS](#serving-your-application-via-https)
    - [Servir tu aplicación vía Nginx](#serving-your-application-via-nginx)
    - [Observar los cambios en los archivos](#watching-for-file-changes)
    - [Especificar la cantidad de trabajadores](#specifying-the-worker-count)
    - [Especificar la cantidad máxima de solicitudes](#specifying-the-max-request-count)
    - [Especificar el tiempo máximo de ejecución](#specifying-the-max-execution-time)
    - [Recargar los trabajadores](#reloading-the-workers)
    - [Detener el servidor](#stopping-the-server)
- [Inyección de dependencias y Octane](#dependency-injection-and-octane)
    - [Inyección del contenedor](#container-injection)
    - [Inyección de la solicitud](#request-injection)
    - [Inyección del repositorio de configuración](#configuration-repository-injection)
- [Gestión de las fugas de memoria](#managing-memory-leaks)
- [Tareas concurrentes](#concurrent-tasks)
- [Ticks e intervalos](#ticks-and-intervals)
- [La caché de Octane](#the-octane-cache)
    - [Intervalos de la caché](#cache-intervals)
- [Tablas](#tables)

<a name="introduction"></a>
## Introducción

[Laravel Octane](https://github.com/laravel/octane) potencia el rendimiento de tu aplicación al servirla mediante servidores de aplicaciones de alto rendimiento, entre los que se incluyen [FrankenPHP](https://frankenphp.dev/), [Open Swoole](https://openswoole.com/), [Swoole](https://github.com/swoole/swoole-src) y [RoadRunner](https://roadrunner.dev). Octane inicia tu aplicación una sola vez, la mantiene en memoria y luego le envía solicitudes a velocidades supersónicas.

<a name="installation"></a>
## Instalación

Octane se puede instalar mediante el administrador de paquetes de Composer:

```shell
composer require laravel/octane
```

Después de instalar Octane, puedes ejecutar el comando Artisan `octane:install`, que instalará el archivo de configuración de Octane en tu aplicación:

```shell
php artisan octane:install
```

<a name="server-prerequisites"></a>
## Requisitos previos del servidor

<a name="frankenphp"></a>
### FrankenPHP

[FrankenPHP](https://frankenphp.dev) es un servidor de aplicaciones PHP, escrito en Go, que admite funciones web modernas como las indicaciones anticipadas (early hints), la compresión Brotli y Zstandard. Cuando instalas Octane y eliges FrankenPHP como tu servidor, Octane descargará e instalará automáticamente el binario de FrankenPHP por ti.

> [!WARNING]
> El binario estático de FrankenPHP incluye su propia copia de PHP, por lo que actualizar la instalación de PHP de tu sistema no actualizará la versión de PHP que utiliza Octane. Puedes comprobar la versión de PHP incluida con el comando `./frankenphp version`. Para aplicar las actualizaciones de seguridad de PHP, elimina el binario `frankenphp` del directorio raíz de tu proyecto y ejecuta el comando Artisan `php artisan octane:install --server=frankenphp` para descargar la última versión, y luego reinicia Octane. Si FrankenPHP está instalado en todo el sistema, actualízalo con el mismo método que utilizaste para instalarlo.

<a name="frankenphp-via-laravel-sail"></a>
#### FrankenPHP vía Laravel Sail

Si planeas desarrollar tu aplicación utilizando [Laravel Sail](/docs/{{version}}/sail), debes ejecutar los siguientes comandos para instalar Octane y FrankenPHP:

```shell
./vendor/bin/sail up

./vendor/bin/sail composer require laravel/octane
```

A continuación, debes utilizar el comando Artisan `octane:install` para instalar el binario de FrankenPHP:

```shell
./vendor/bin/sail artisan octane:install --server=frankenphp
```

Por último, agrega una variable de entorno `SUPERVISOR_PHP_COMMAND` a la definición del servicio `laravel.test` en el archivo `docker-compose.yml` de tu aplicación. Esta variable de entorno contendrá el comando que Sail utilizará para servir tu aplicación con Octane en lugar del servidor de desarrollo de PHP:

```yaml
services:
  laravel.test:
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --server=frankenphp --host=0.0.0.0 --admin-port=2019 --port='${APP_PORT:-80}'" # [tl! add]
      XDG_CONFIG_HOME:  /var/www/html/config # [tl! add]
      XDG_DATA_HOME:  /var/www/html/data # [tl! add]
```

Para habilitar HTTPS, HTTP/2 y HTTP/3, aplica estas modificaciones en su lugar:

```yaml
services:
  laravel.test:
    ports:
        - '${APP_PORT:-80}:80'
        - '${VITE_PORT:-5173}:${VITE_PORT:-5173}'
        - '443:443' # [tl! add]
        - '443:443/udp' # [tl! add]
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --host=localhost --port=443 --admin-port=2019 --https" # [tl! add]
      XDG_CONFIG_HOME:  /var/www/html/config # [tl! add]
      XDG_DATA_HOME:  /var/www/html/data # [tl! add]
```

Por lo general, debes acceder a tu aplicación FrankenPHP con Sail mediante `https://localhost`, ya que el uso de `https://127.0.0.1` requiere configuración adicional y es [desaconsejado](https://frankenphp.dev/docs/known-issues/#using-https127001-with-docker).

<a name="frankenphp-via-docker"></a>
#### FrankenPHP vía Docker

El uso de las imágenes oficiales de Docker de FrankenPHP puede ofrecer un mejor rendimiento y el uso de extensiones adicionales que no se incluyen en las instalaciones estáticas de FrankenPHP. Además, las imágenes oficiales de Docker proporcionan compatibilidad para ejecutar FrankenPHP en plataformas que no admite de forma nativa, como Windows. Las imágenes oficiales de Docker de FrankenPHP son adecuadas tanto para el desarrollo local como para el uso en producción.

Puedes utilizar el siguiente Dockerfile como punto de partida para contenerizar tu aplicación Laravel impulsada por FrankenPHP:

```dockerfile
FROM dunglas/frankenphp

RUN install-php-extensions \
    pcntl
    # Add other PHP extensions here...

COPY . /app

ENTRYPOINT ["php", "artisan", "octane:frankenphp"]
```

Luego, durante el desarrollo, puedes utilizar el siguiente archivo de Docker Compose para ejecutar tu aplicación:

```yaml
# compose.yaml
services:
  frankenphp:
    build:
      context: .
    entrypoint: php artisan octane:frankenphp --workers=1 --max-requests=1
    ports:
      - "8000:8000"
    volumes:
      - .:/app
```

Si la opción `--log-level` se pasa explícitamente al comando `php artisan octane:start`, Octane utilizará el registrador nativo de FrankenPHP y, a menos que se configure de otra manera, generará registros estructurados en JSON.

Puedes consultar [la documentación oficial de FrankenPHP](https://frankenphp.dev/docs/docker/) para obtener más información sobre cómo ejecutar FrankenPHP con Docker.

<a name="frankenphp-caddyfile"></a>
#### Configuración personalizada de Caddyfile

Cuando uses FrankenPHP, puedes especificar un Caddyfile personalizado utilizando la opción `--caddyfile` al iniciar Octane:

```shell
php artisan octane:start --server=frankenphp --caddyfile=/path/to/your/Caddyfile
```

Esto te permite personalizar la configuración de FrankenPHP más allá de los ajustes predeterminados, como agregar middleware personalizado, configurar el enrutamiento avanzado o establecer directivas personalizadas. Puedes consultar la [documentación oficial de Caddy](https://caddyserver.com/docs/caddyfile) para obtener más información sobre la sintaxis de Caddyfile y las opciones de configuración.

<a name="roadrunner"></a>
### RoadRunner

[RoadRunner](https://roadrunner.dev) funciona con el binario de RoadRunner, que está compilado con Go. La primera vez que inicies un servidor Octane basado en RoadRunner, Octane te ofrecerá descargar e instalar el binario de RoadRunner por ti.

<a name="roadrunner-via-laravel-sail"></a>
#### RoadRunner vía Laravel Sail

Si planeas desarrollar tu aplicación utilizando [Laravel Sail](/docs/{{version}}/sail), debes ejecutar los siguientes comandos para instalar Octane y RoadRunner:

```shell
./vendor/bin/sail up

./vendor/bin/sail composer require laravel/octane spiral/roadrunner-cli spiral/roadrunner-http
```

A continuación, debes iniciar una terminal de Sail y utilizar el ejecutable `rr` para obtener la compilación más reciente del binario de RoadRunner para Linux:

```shell
./vendor/bin/sail shell

# Within the Sail shell...
./vendor/bin/rr get-binary
```

Luego, agrega una variable de entorno `SUPERVISOR_PHP_COMMAND` a la definición del servicio `laravel.test` en el archivo `docker-compose.yml` de tu aplicación. Esta variable de entorno contendrá el comando que Sail utilizará para servir tu aplicación con Octane en lugar del servidor de desarrollo de PHP:

```yaml
services:
  laravel.test:
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --server=roadrunner --host=0.0.0.0 --rpc-port=6001 --port='${APP_PORT:-80}'" # [tl! add]
```

Por último, asegúrate de que el binario `rr` sea ejecutable y compila tus imágenes de Sail:

```shell
chmod +x ./rr

./vendor/bin/sail build --no-cache
```

<a name="swoole"></a>
### Swoole

Si planeas utilizar el servidor de aplicaciones Swoole para servir tu aplicación Laravel Octane, debes instalar la extensión de PHP Swoole. Por lo general, esto se puede hacer mediante PECL:

```shell
pecl install swoole
```

<a name="openswoole"></a>
#### Open Swoole

Si deseas utilizar el servidor de aplicaciones Open Swoole para servir tu aplicación Laravel Octane, debes instalar la extensión de PHP de Open Swoole. Por lo general, esto se puede hacer mediante PECL:

```shell
pecl install openswoole
```

El uso de Laravel Octane con Open Swoole ofrece las mismas funcionalidades que Swoole, como las tareas concurrentes, los ticks y los intervalos.

<a name="swoole-via-laravel-sail"></a>
#### Swoole vía Laravel Sail

> [!WARNING]
> Antes de servir una aplicación Octane mediante Sail, asegúrate de tener la versión más reciente de Laravel Sail y ejecuta `./vendor/bin/sail build --no-cache` dentro del directorio raíz de tu aplicación.

Como alternativa, puedes desarrollar tu aplicación Octane basada en Swoole utilizando [Laravel Sail](/docs/{{version}}/sail), el entorno oficial de desarrollo basado en Docker para Laravel. Laravel Sail incluye la extensión de Swoole de forma predeterminada. Sin embargo, aún necesitarás ajustar el archivo `docker-compose.yml` que utiliza Sail.

Para empezar, agrega una variable de entorno `SUPERVISOR_PHP_COMMAND` a la definición del servicio `laravel.test` en el archivo `docker-compose.yml` de tu aplicación. Esta variable de entorno contendrá el comando que Sail utilizará para servir tu aplicación con Octane en lugar del servidor de desarrollo de PHP:

```yaml
services:
  laravel.test:
    environment:
      SUPERVISOR_PHP_COMMAND: "/usr/bin/php -d variables_order=EGPCS /var/www/html/artisan octane:start --server=swoole --host=0.0.0.0 --port='${APP_PORT:-80}'" # [tl! add]
```

Por último, compila tus imágenes de Sail:

```shell
./vendor/bin/sail build --no-cache
```

<a name="swoole-configuration"></a>
#### Configuración de Swoole

Swoole admite algunas opciones de configuración adicionales que puedes agregar a tu archivo de configuración `octane` si es necesario. Como rara vez necesitan modificarse, estas opciones no se incluyen en el archivo de configuración predeterminado:

```php
'swoole' => [
    'options' => [
        'log_file' => storage_path('logs/swoole_http.log'),
        'package_max_length' => 10 * 1024 * 1024,
    ],
],
```

<a name="serving-your-application"></a>
## Servir tu aplicación

El servidor de Octane se puede iniciar mediante el comando Artisan `octane:start`. De forma predeterminada, este comando utilizará el servidor especificado por la opción de configuración `server` del archivo de configuración `octane` de tu aplicación:

```shell
php artisan octane:start
```

De forma predeterminada, Octane iniciará el servidor en el puerto 8000, por lo que puedes acceder a tu aplicación en un navegador web mediante `http://localhost:8000`.

<a name="keeping-octane-running-in-production"></a>
#### Mantener Octane en ejecución en producción

Si vas a implementar tu aplicación Octane en producción, debes utilizar un monitor de procesos como Supervisor para asegurarte de que el servidor de Octane se mantenga en ejecución. Un archivo de configuración de Supervisor de ejemplo para Octane podría verse así:

```ini
[program:octane]
process_name=%(program_name)s_%(process_num)02d
command=php /home/forge/example.com/artisan octane:start --server=frankenphp --host=127.0.0.1 --port=8000
autostart=true
autorestart=true
user=forge
redirect_stderr=true
stdout_logfile=/home/forge/example.com/storage/logs/octane.log
stopwaitsecs=3600
```

<a name="serving-your-application-via-https"></a>
### Servir tu aplicación vía HTTPS

De forma predeterminada, las aplicaciones que se ejecutan mediante Octane generan enlaces con el prefijo `http://`. La variable de entorno `OCTANE_HTTPS`, utilizada dentro del archivo de configuración `config/octane.php` de tu aplicación, se puede establecer en `true` cuando sirvas tu aplicación vía HTTPS. Cuando este valor de configuración se establece en `true`, Octane indicará a Laravel que agregue el prefijo `https://` a todos los enlaces generados:

```php
'https' => env('OCTANE_HTTPS', false),
```

<a name="serving-your-application-via-nginx"></a>
### Servir tu aplicación vía Nginx

> [!NOTE]
> Si aún no estás listo para administrar tu propia configuración del servidor o no te sientes cómodo configurando todos los diversos servicios necesarios para ejecutar una aplicación Laravel Octane robusta, consulta [Laravel Cloud](https://cloud.laravel.com), que ofrece compatibilidad totalmente administrada con Laravel Octane.

En entornos de producción, debes servir tu aplicación Octane detrás de un servidor web tradicional como Nginx o Apache. Al hacerlo, el servidor web podrá servir tus activos estáticos, como imágenes y hojas de estilo, y también administrar la terminación de tu certificado SSL.

En el siguiente ejemplo de configuración de Nginx, Nginx servirá los activos estáticos del sitio y enviará las solicitudes al servidor de Octane que se ejecuta en el puerto 8000:

```nginx
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    listen [::]:80;
    server_name domain.com;
    server_tokens off;
    root /home/forge/domain.com/public;

    index index.php;

    charset utf-8;

    location /index.php {
        try_files /not_exists @octane;
    }

    location / {
        try_files $uri $uri/ @octane;
    }

    location = /favicon.ico { access_log off; log_not_found off; }
    location = /robots.txt  { access_log off; log_not_found off; }

    access_log off;
    error_log  /var/log/nginx/domain.com-error.log error;

    error_page 404 /index.php;

    location @octane {
        set $suffix "";

        if ($uri = /index.php) {
            set $suffix ?$query_string;
        }

        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header Scheme $scheme;
        proxy_set_header SERVER_PORT $server_port;
        proxy_set_header REMOTE_ADDR $remote_addr;
        proxy_set_header HTTPS $https;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;

        proxy_pass http://127.0.0.1:8000$suffix;
    }
}
```

<a name="watching-for-file-changes"></a>
### Observar los cambios en los archivos

Dado que tu aplicación se carga en memoria una sola vez cuando se inicia el servidor de Octane, cualquier cambio en los archivos de tu aplicación no se reflejará cuando actualices tu navegador. Por ejemplo, las definiciones de ruta agregadas a tu archivo `routes/web.php` no se reflejarán hasta que el servidor se reinicie. Para mayor comodidad, puedes utilizar la opción `--watch` para indicar a Octane que reinicie automáticamente el servidor ante cualquier cambio en los archivos de tu aplicación:

```shell
php artisan octane:start --watch
```

Antes de utilizar esta función, debes asegurarte de que [Node](https://nodejs.org) esté instalado en tu entorno local de desarrollo. Además, debes instalar la biblioteca de observación de archivos [Chokidar](https://github.com/paulmillr/chokidar) dentro de tu proyecto:

```shell
npm install --save-dev chokidar
```

Puedes configurar los directorios y archivos que deben observarse utilizando la opción de configuración `watch` dentro del archivo de configuración `config/octane.php` de tu aplicación.

<a name="specifying-the-worker-count"></a>
### Especificar la cantidad de trabajadores

De forma predeterminada, Octane iniciará un trabajador de solicitudes de la aplicación por cada núcleo de CPU que proporcione tu máquina. Luego, estos trabajadores se utilizarán para servir las solicitudes HTTP entrantes a medida que ingresen a tu aplicación. Puedes especificar manualmente cuántos trabajadores deseas iniciar utilizando la opción `--workers` al invocar el comando `octane:start`:

```shell
php artisan octane:start --workers=4
```

Si utilizas el servidor de aplicaciones Swoole, también puedes especificar cuántos ["trabajadores de tareas"](#concurrent-tasks) deseas iniciar:

```shell
php artisan octane:start --workers=4 --task-workers=6
```

<a name="specifying-the-max-request-count"></a>
### Especificar la cantidad máxima de solicitudes

Para ayudar a prevenir fugas de memoria ocasionales, Octane reinicia de forma ordenada cualquier trabajador una vez que ha procesado 500 solicitudes. Para ajustar este número, puedes utilizar la opción `--max-requests`:

```shell
php artisan octane:start --max-requests=250
```

<a name="specifying-the-max-execution-time"></a>
### Especificar el tiempo máximo de ejecución

De forma predeterminada, Laravel Octane establece un tiempo máximo de ejecución de 30 segundos para las solicitudes entrantes mediante la opción `max_execution_time` en el archivo de configuración `config/octane.php` de tu aplicación:

```php
'max_execution_time' => 30,
```

Esta configuración define la cantidad máxima de segundos que una solicitud entrante puede ejecutarse antes de ser terminada. Establecer este valor en `0` deshabilitará por completo el límite de tiempo de ejecución. Esta opción de configuración es especialmente útil para aplicaciones que procesan solicitudes de larga duración, como las cargas de archivos, el procesamiento de datos o las llamadas a la API de servicios externos.

> [!WARNING]
> Cuando modifiques la configuración `max_execution_time`, debes reiniciar el servidor de Octane para que los cambios surtan efecto.

<a name="reloading-the-workers"></a>
### Recargar los trabajadores

Puedes reiniciar de forma ordenada los trabajadores de la aplicación del servidor de Octane utilizando el comando `octane:reload`. Por lo general, esto debe hacerse después de la implementación para que el código recién implementado se cargue en memoria y se utilice para atender las solicitudes posteriores:

```shell
php artisan octane:reload
```

<a name="stopping-the-server"></a>
### Detener el servidor

Puedes detener el servidor de Octane utilizando el comando Artisan `octane:stop`:

```shell
php artisan octane:stop
```

<a name="checking-the-server-status"></a>
#### Comprobar el estado del servidor

Puedes comprobar el estado actual del servidor de Octane utilizando el comando Artisan `octane:status`:

```shell
php artisan octane:status
```

<a name="dependency-injection-and-octane"></a>
## Inyección de dependencias y Octane

Dado que Octane inicia tu aplicación una sola vez y la mantiene en memoria mientras atiende las solicitudes, hay algunas advertencias que debes considerar al crear tu aplicación. Por ejemplo, los métodos `register` y `boot` de los proveedores de servicios de tu aplicación solo se ejecutarán una vez cuando el trabajador de solicitudes se inicie inicialmente. En las solicitudes posteriores, se reutilizará la misma instancia de la aplicación.

En vista de esto, debes tener especial cuidado al inyectar el contenedor de servicios de la aplicación o la solicitud en el constructor de cualquier objeto. Al hacerlo, ese objeto puede tener una versión obsoleta del contenedor o de la solicitud en las solicitudes posteriores.

Octane se encargará automáticamente de restablecer cualquier estado interno del framework entre solicitudes. Sin embargo, Octane no siempre sabe cómo restablecer el estado global creado por tu aplicación. Por lo tanto, debes ser consciente de cómo crear tu aplicación de una manera compatible con Octane. A continuación, analizaremos las situaciones más comunes que pueden causar problemas al utilizar Octane.

<a name="container-injection"></a>
### Inyección del contenedor

En general, debes evitar inyectar el contenedor de servicios de la aplicación o la instancia de solicitud HTTP en los constructores de otros objetos. Por ejemplo, la siguiente vinculación inyecta todo el contenedor de servicios de la aplicación en un objeto que está vinculado como singleton:

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(Service::class, function (Application $app) {
        return new Service($app);
    });
}
```

En este ejemplo, si la instancia de `Service` se resuelve durante el proceso de arranque de la aplicación, el contenedor se inyectará en el servicio y ese mismo contenedor será retenido por la instancia de `Service` en las solicitudes posteriores. Esto **puede** no ser un problema para tu aplicación en particular; sin embargo, puede hacer que al contenedor le falten inesperadamente vinculaciones que se agregaron más tarde en el ciclo de arranque o mediante una solicitud posterior.

Como solución alternativa, podrías dejar de registrar la vinculación como singleton, o podrías inyectar en el servicio un cierre de resolución del contenedor que siempre resuelva la instancia actual del contenedor:

```php
use App\Service;
use Illuminate\Container\Container;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Service::class, function (Application $app) {
    return new Service($app);
});

$this->app->singleton(Service::class, function () {
    return new Service(fn () => Container::getInstance());
});
```

La función auxiliar global `app` y el método `Container::getInstance()` siempre devolverán la versión más reciente del contenedor de la aplicación.

<a name="request-injection"></a>
### Inyección de la solicitud

En general, debes evitar inyectar el contenedor de servicios de la aplicación o la instancia de solicitud HTTP en los constructores de otros objetos. Por ejemplo, la siguiente vinculación inyecta toda la instancia de solicitud en un objeto que está vinculado como singleton:

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(Service::class, function (Application $app) {
        return new Service($app['request']);
    });
}
```

En este ejemplo, si la instancia de `Service` se resuelve durante el proceso de arranque de la aplicación, la solicitud HTTP se inyectará en el servicio y esa misma solicitud será retenida por la instancia de `Service` en las solicitudes posteriores. Por lo tanto, todos los encabezados, la entrada y los datos de la cadena de consulta serán incorrectos, al igual que todos los demás datos de la solicitud.

Como solución alternativa, podrías dejar de registrar la vinculación como singleton, o podrías inyectar en el servicio un cierre de resolución de solicitudes que siempre resuelva la instancia actual de la solicitud. O, el enfoque más recomendado es simplemente pasar la información específica de la solicitud que tu objeto necesita a uno de los métodos del objeto en tiempo de ejecución:

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Service::class, function (Application $app) {
    return new Service($app['request']);
});

$this->app->singleton(Service::class, function (Application $app) {
    return new Service(fn () => $app['request']);
});

// Or...

$service->method($request->input('name'));
```

La función auxiliar global `request` siempre devolverá la solicitud que la aplicación está procesando actualmente y, por lo tanto, es seguro utilizarla dentro de tu aplicación.

> [!NOTE]
> Es aceptable anotar el tipo de la instancia de `Illuminate\Http\Request` en los métodos de tu controlador y en los cierres de ruta.

<a name="configuration-repository-injection"></a>
### Inyección del repositorio de configuración

En general, debes evitar inyectar la instancia del repositorio de configuración en los constructores de otros objetos. Por ejemplo, la siguiente vinculación inyecta el repositorio de configuración en un objeto que está vinculado como singleton:

```php
use App\Service;
use Illuminate\Contracts\Foundation\Application;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(Service::class, function (Application $app) {
        return new Service($app->make('config'));
    });
}
```

En este ejemplo, si los valores de configuración cambian entre solicitudes, ese servicio no tendrá acceso a los nuevos valores porque depende de la instancia original del repositorio.

Como solución alternativa, podrías dejar de registrar la vinculación como singleton, o podrías inyectar en la clase un cierre de resolución del repositorio de configuración:

```php
use App\Service;
use Illuminate\Container\Container;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Service::class, function (Application $app) {
    return new Service($app->make('config'));
});

$this->app->singleton(Service::class, function () {
    return new Service(fn () => Container::getInstance()->make('config'));
});
```

El global `config` siempre devolverá la versión más reciente del repositorio de configuración y, por lo tanto, es seguro utilizarlo dentro de tu aplicación.

<a name="managing-memory-leaks"></a>
### Gestión de las fugas de memoria

Recuerda que Octane mantiene tu aplicación en memoria entre solicitudes; por lo tanto, agregar datos a un arreglo estático provocará una fuga de memoria. Por ejemplo, el siguiente controlador tiene una fuga de memoria porque cada solicitud a la aplicación seguirá agregando datos al arreglo estático `$data`:

```php
use App\Service;
use Illuminate\Http\Request;
use Illuminate\Support\Str;

/**
 * Manejar una solicitud entrante
 */
public function index(Request $request): array
{
    Service::$data[] = Str::random(10);

    return [
        // ...
    ];
}
```

Al crear tu aplicación, debes tener especial cuidado para evitar crear estos tipos de fugas de memoria. Se recomienda que supervises el uso de memoria de tu aplicación durante el desarrollo local para asegurarte de no introducir nuevas fugas de memoria en tu aplicación.

<a name="concurrent-tasks"></a>
## Tareas concurrentes

> [!WARNING]
> Esta función requiere [Swoole](#swoole).

Cuando uses Swoole, puedes ejecutar operaciones de forma concurrente mediante tareas en segundo plano ligeras. Puedes lograrlo utilizando el método `concurrently` de Octane. Puedes combinar este método con la desestructuración de arreglos de PHP para recuperar los resultados de cada operación:

```php
use App\Models\User;
use App\Models\Server;
use Laravel\Octane\Facades\Octane;

[$users, $servers] = Octane::concurrently([
    fn () => User::all(),
    fn () => Server::all(),
]);
```

Las tareas concurrentes procesadas por Octane utilizan los "trabajadores de tareas" de Swoole y se ejecutan dentro de un proceso completamente diferente al de la solicitud entrante. La cantidad de trabajadores disponibles para procesar tareas concurrentes está determinada por la directiva `--task-workers` en el comando `octane:start`:

```shell
php artisan octane:start --workers=4 --task-workers=6
```

Al invocar el método `concurrently`, no debes proporcionar más de 1024 tareas debido a las limitaciones impuestas por el sistema de tareas de Swoole.

<a name="ticks-and-intervals"></a>
## Ticks e intervalos

> [!WARNING]
> Esta función requiere [Swoole](#swoole).

Cuando uses Swoole, puedes registrar operaciones "tick" que se ejecutarán cada cantidad especificada de segundos. Puedes registrar devoluciones de llamada "tick" mediante el método `tick`. El primer argumento proporcionado al método `tick` debe ser una cadena que represente el nombre del marcador periódico. El segundo argumento debe ser un invocable que se invocará en el intervalo especificado.

En este ejemplo, registraremos un cierre para que se invoque cada 10 segundos. Por lo general, el método `tick` debe llamarse dentro del método `boot` de uno de los proveedores de servicios de tu aplicación:

```php
Octane::tick('simple-ticker', fn () => ray('Ticking...'))
    ->seconds(10);
```

Utilizando el método `immediate`, puedes indicar a Octane que invoque inmediatamente la devolución de llamada tick cuando el servidor de Octane se inicie inicialmente, y cada N segundos a partir de entonces:

```php
Octane::tick('simple-ticker', fn () => ray('Ticking...'))
    ->seconds(10)
    ->immediate();
```

<a name="the-octane-cache"></a>
## La caché de Octane

> [!WARNING]
> Esta función requiere [Swoole](#swoole).

Cuando uses Swoole, puedes aprovechar el controlador de caché de Octane, que proporciona velocidades de lectura y escritura de hasta 2 millones de operaciones por segundo. Por lo tanto, este controlador de caché es una excelente opción para aplicaciones que necesitan velocidades extremas de lectura y escritura de su capa de caché.

Este controlador de caché funciona con [tablas de Swoole](https://www.swoole.co.uk/docs/modules/swoole-table). Todos los datos almacenados en la caché están disponibles para todos los trabajadores del servidor. Sin embargo, los datos en caché se vaciarán cuando el servidor se reinicie:

```php
Cache::store('octane')->put('framework', 'Laravel', 30);
```

> [!NOTE]
> La cantidad máxima de entradas permitidas en la caché de Octane se puede definir en el archivo de configuración `octane` de tu aplicación.

<a name="cache-intervals"></a>
### Intervalos de la caché

Además de los métodos típicos proporcionados por el sistema de caché de Laravel, el controlador de caché de Octane incluye cachés basadas en intervalos. Estas cachés se actualizan automáticamente en el intervalo especificado y deben registrarse dentro del método `boot` de uno de los proveedores de servicios de tu aplicación. Por ejemplo, la siguiente caché se actualizará cada cinco segundos:

```php
use Illuminate\Support\Str;

Cache::store('octane')->interval('random', function () {
    return Str::random(10);
}, seconds: 5);
```

<a name="tables"></a>
## Tablas

> [!WARNING]
> Esta función requiere [Swoole](#swoole).

Cuando uses Swoole, puedes definir e interactuar con tus propias [tablas de Swoole](https://www.swoole.co.uk/docs/modules/swoole-table) arbitrarias. Las tablas de Swoole proporcionan un rendimiento extremo y los datos de estas tablas pueden ser accedidos por todos los trabajadores del servidor. Sin embargo, los datos dentro de ellas se perderán cuando el servidor se reinicie.

Las tablas deben definirse dentro del arreglo de configuración `tables` del archivo de configuración `octane` de tu aplicación. Una tabla de ejemplo que permite un máximo de 1000 filas ya está configurada para ti. El tamaño máximo de las columnas de cadena se puede configurar especificando el tamaño de la columna después del tipo de columna, como se muestra a continuación:

```php
'tables' => [
    'example:1000' => [
        'name' => 'string:1000',
        'votes' => 'int',
    ],
],
```

Para acceder a una tabla, puedes utilizar el método `Octane::table`:

```php
use Laravel\Octane\Facades\Octane;

Octane::table('example')->set('uuid', [
    'name' => 'Nuno Maduro',
    'votes' => 1000,
]);

return Octane::table('example')->get('uuid');
```

> [!WARNING]
> Los tipos de columna admitidos por las tablas de Swoole son: `string`, `int` y `float`.
