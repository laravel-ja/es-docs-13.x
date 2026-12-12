# Laravel Sail

- [Introducción](#introduction)
- [Instalación y configuración](#installation)
    - [Reconstruir imágenes de Sail](#rebuilding-sail-images)
    - [Configurar un alias de shell](#configuring-a-shell-alias)
- [Iniciar y detener Sail](#starting-and-stopping-sail)
- [Ejecutar comandos](#executing-sail-commands)
    - [Ejecutar comandos de PHP](#executing-php-commands)
    - [Ejecutar comandos de Composer](#executing-composer-commands)
    - [Ejecutar comandos de Artisan](#executing-artisan-commands)
    - [Ejecutar comandos de Node / NPM](#executing-node-npm-commands)
- [Interactuar con bases de datos](#interacting-with-sail-databases)
    - [MySQL](#mysql)
    - [MongoDB](#mongodb)
    - [Redis](#redis)
    - [Valkey](#valkey)
    - [Meilisearch](#meilisearch)
    - [Typesense](#typesense)
- [Almacenamiento de archivos](#file-storage)
- [Ejecutar pruebas](#running-tests)
    - [Laravel Dusk](#laravel-dusk)
- [Vista previa de correos electrónicos](#previewing-emails)
- [Línea de comandos del contenedor](#sail-container-cli)
- [Versiones de PHP](#sail-php-versions)
    - [Extensiones adicionales de PHP](#sail-php-extensions)
- [Versiones de Node](#sail-node-versions)
- [Compartir tu sitio](#sharing-your-site)
- [Depurar con Xdebug](#debugging-with-xdebug)
    - [Uso de Xdebug en CLI](#xdebug-cli-usage)
    - [Uso de Xdebug en el navegador](#xdebug-browser-usage)
- [Personalización](#sail-customization)

<a name="introduction"></a>
## Introducción

[Laravel Sail](https://github.com/laravel/sail) es una interfaz de línea de comandos ligera para interactuar con el entorno de desarrollo predeterminado de Docker de Laravel. Sail proporciona un excelente punto de partida para crear una aplicación de Laravel usando PHP, MySQL y Redis sin necesidad de experiencia previa con Docker.

En esencia, Sail es el archivo `compose.yaml` y el script `sail` que se encuentra en la raíz de tu proyecto. El script `sail` proporciona una CLI con métodos prácticos para interactuar con los contenedores de Docker definidos por el archivo `compose.yaml`.

Laravel Sail es compatible con macOS, Linux y Windows (a través de [WSL2](https://docs.microsoft.com/en-us/windows/wsl/about)).

<a name="installation"></a>
## Instalación y configuración

Puedes instalar Sail usando el gestor de paquetes de Composer:

```shell
composer require laravel/sail --dev
```

Una vez instalado Sail, puedes ejecutar el comando de Artisan `sail:install`. Este comando publicará el archivo `compose.yaml` de Sail en la raíz de tu aplicación y modificará tu archivo `.env` con las variables de entorno necesarias para conectarse a los servicios de Docker:

```shell
php artisan sail:install
```

Por último, puedes iniciar Sail. Para seguir aprendiendo cómo usar Sail, continúa leyendo el resto de esta documentación:

```shell
./vendor/bin/sail up
```

> [!WARNING]
> Si estás usando Docker Desktop para Linux, debes usar el contexto de Docker `default` ejecutando el siguiente comando: `docker context use default`. Además, si encuentras errores de permisos de archivos dentro de los contenedores, es posible que necesites establecer la variable de entorno `SUPERVISOR_PHP_USER` en `root`.

<a name="adding-additional-services"></a>
#### Agregar servicios adicionales

Si deseas agregar un servicio adicional a tu instalación existente de Sail, puedes ejecutar el comando de Artisan `sail:add`:

```shell
php artisan sail:add
```

<a name="using-devcontainers"></a>
#### Uso de Devcontainers

Si deseas desarrollar dentro de un [Devcontainer](https://code.visualstudio.com/docs/remote/containers), puedes proporcionar la opción `--devcontainer` al comando `sail:install`. La opción `--devcontainer` indicará al comando `sail:install` que publique un archivo `.devcontainer/devcontainer.json ` predeterminado en la raíz de tu aplicación:

```shell
php artisan sail:install --devcontainer
```

<a name="rebuilding-sail-images"></a>
### Reconstruir imágenes de Sail

A veces es posible que desees reconstruir por completo tus imágenes de Sail para asegurarte de que todos los paquetes y el software de la imagen estén actualizados. Puedes lograrlo usando el comando `build`:

```shell
docker compose down -v

sail build --no-cache

sail up
```

<a name="configuring-a-shell-alias"></a>
### Configurar un alias de shell

De forma predeterminada, los comandos de Sail se invocan usando el script `vendor/bin/sail` que se incluye con todas las aplicaciones nuevas de Laravel:

```shell
./vendor/bin/sail up
```

Sin embargo, en lugar de escribir `vendor/bin/sail` repetidamente para ejecutar comandos de Sail, es posible que desees configurar un alias de shell que te permita ejecutar los comandos de Sail más fácilmente:

```shell
alias sail='sh $([ -f sail ] && echo sail || echo vendor/bin/sail)'
```

Para asegurarte de que esté siempre disponible, puedes agregar esto a tu archivo de configuración de shell en tu directorio principal, como `~/.zshrc` o `~/.bashrc`, y luego reiniciar tu shell.

Una vez que el alias de shell esté configurado, puedes ejecutar comandos de Sail simplemente escribiendo `sail`. El resto de los ejemplos de esta documentación asumirán que has configurado este alias:

```shell
sail up
```

<a name="starting-and-stopping-sail"></a>
## Iniciar y detener Sail

El archivo `compose.yaml` de Laravel Sail define una variedad de contenedores de Docker que trabajan juntos para ayudarte a crear aplicaciones de Laravel. Cada uno de estos contenedores es una entrada dentro de la configuración `services` de tu archivo `compose.yaml`. El contenedor `laravel.test` es el contenedor principal de la aplicación que servirá tu aplicación.

Antes de iniciar Sail, debes asegurarte de que ningún otro servidor web o base de datos esté en ejecución en tu computadora local. Para iniciar todos los contenedores de Docker definidos en el archivo `compose.yaml` de tu aplicación, debes ejecutar el comando `up`:

```shell
sail up
```

Para iniciar todos los contenedores de Docker en segundo plano, puedes iniciar Sail en modo "detached":

```shell
sail up -d
```

Una vez que los contenedores de la aplicación hayan iniciado, puedes acceder al proyecto en tu navegador web en: http://localhost.

Para detener todos los contenedores, simplemente presiona Control + C para detener la ejecución del contenedor. O, si los contenedores se están ejecutando en segundo plano, puedes usar el comando `stop`:

```shell
sail stop
```

<a name="executing-sail-commands"></a>
## Ejecutar comandos

Al usar Laravel Sail, tu aplicación se ejecuta dentro de un contenedor de Docker y está aislada de tu computadora local. Sin embargo, Sail proporciona una forma práctica de ejecutar diversos comandos en tu aplicación, como comandos arbitrarios de PHP, comandos de Artisan, comandos de Composer y comandos de Node / NPM.

**Al leer la documentación de Laravel, a menudo verás referencias a comandos de Composer, Artisan y Node / NPM que no hacen referencia a Sail.** Esos ejemplos asumen que estas herramientas están instaladas en tu computadora local. Si estás usando Sail para tu entorno local de desarrollo de Laravel, debes ejecutar esos comandos usando Sail:

```shell
# Running Artisan commands locally...
php artisan queue:work

# Running Artisan commands within Laravel Sail...
sail artisan queue:work
```

<a name="executing-php-commands"></a>
### Ejecutar comandos de PHP

Los comandos de PHP se pueden ejecutar usando el comando `php`. Por supuesto, estos comandos se ejecutarán usando la versión de PHP configurada para tu aplicación. Para obtener más información sobre las versiones de PHP disponibles para Laravel Sail, consulta la [documentación de versiones de PHP](#sail-php-versions):

```shell
sail php --version

sail php script.php
```

<a name="executing-composer-commands"></a>
### Ejecutar comandos de Composer

Los comandos de Composer se pueden ejecutar usando el comando `composer`. El contenedor de la aplicación de Laravel Sail incluye una instalación de Composer:

```shell
sail composer require laravel/sanctum
```

<a name="executing-artisan-commands"></a>
### Ejecutar comandos de Artisan

Los comandos de Artisan de Laravel se pueden ejecutar usando el comando `artisan`:

```shell
sail artisan queue:work
```

<a name="executing-node-npm-commands"></a>
### Ejecutar comandos de Node / NPM

Los comandos de Node se pueden ejecutar usando el comando `node`, mientras que los comandos de NPM se pueden ejecutar usando el comando `npm`:

```shell
sail node --version

sail npm run dev
```

Si lo deseas, puedes usar Yarn en lugar de NPM:

```shell
sail yarn
```

<a name="interacting-with-sail-databases"></a>
## Interactuar con bases de datos

<a name="mysql"></a>
### MySQL

Como habrás notado, el archivo `compose.yaml` de tu aplicación contiene una entrada para un contenedor de MySQL. Este contenedor usa un [volumen de Docker](https://docs.docker.com/storage/volumes/) para que los datos almacenados en tu base de datos persistan incluso cuando detengas y reinicies tus contenedores.

Además, la primera vez que se inicia el contenedor de MySQL, creará dos bases de datos para ti. La primera base de datos se nombra usando el valor de tu variable de entorno `DB_DATABASE` y es para tu desarrollo local. La segunda es una base de datos de pruebas dedicada llamada `testing` y garantizará que tus pruebas no interfieran con tus datos de desarrollo.

Una vez que hayas iniciado tus contenedores, puedes conectarte a la instancia de MySQL dentro de tu aplicación estableciendo tu variable de entorno `DB_HOST` en el archivo `.env` de tu aplicación en `mysql`.

Para conectarte a la base de datos MySQL de tu aplicación desde tu máquina local, puedes usar una aplicación gráfica de administración de bases de datos como [TablePlus](https://tableplus.com). De forma predeterminada, la base de datos MySQL es accesible en `localhost` puerto 3306 y las credenciales de acceso corresponden a los valores de tus variables de entorno `DB_USERNAME` y `DB_PASSWORD`. O bien, puedes conectarte como el usuario `root`, que también usa el valor de tu variable de entorno `DB_PASSWORD` como contraseña.

<a name="mongodb"></a>
### MongoDB

Si elegiste instalar el servicio de [MongoDB](https://www.mongodb.com/) al instalar Sail, el archivo `compose.yaml` de tu aplicación contiene una entrada para un contenedor de [MongoDB Atlas Local](https://www.mongodb.com/docs/atlas/cli/current/atlas-cli-local-cloud/) que proporciona la base de datos de documentos de MongoDB con funciones de Atlas como [Índices de búsqueda](https://www.mongodb.com/docs/atlas/atlas-search/). Este contenedor usa un [volumen de Docker](https://docs.docker.com/storage/volumes/) para que los datos almacenados en tu base de datos persistan incluso cuando detengas y reinicies tus contenedores.

Una vez que hayas iniciado tus contenedores, puedes conectarte a la instancia de MongoDB dentro de tu aplicación estableciendo tu variable de entorno `MONGODB_URI` en el archivo `.env` de tu aplicación en `mongodb://mongodb:27017`. La autenticación está deshabilitada de forma predeterminada, pero puedes establecer las variables de entorno `MONGODB_USERNAME` y `MONGODB_PASSWORD` para habilitar la autenticación antes de iniciar el contenedor `mongodb`. Luego, agrega las credenciales a la cadena de conexión:

```ini
MONGODB_USERNAME=user
MONGODB_PASSWORD=laravel
MONGODB_URI=mongodb://${MONGODB_USERNAME}:***@mongodb:27017
```

Para una integración perfecta de MongoDB con tu aplicación, puedes instalar el [paquete oficial mantenido por MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/).

Para conectarte a la base de datos MongoDB de tu aplicación desde tu máquina local, puedes usar una interfaz gráfica como [Compass](https://www.mongodb.com/products/tools/compass). De forma predeterminada, la base de datos MongoDB es accesible en `localhost` puerto `27017`.

<a name="redis"></a>
### Redis

El archivo `compose.yaml` de tu aplicación también contiene una entrada para un contenedor de [Redis](https://redis.io). Este contenedor usa un [volumen de Docker](https://docs.docker.com/storage/volumes/) para que los datos almacenados en tu instancia de Redis persistan incluso cuando detengas y reinicies tus contenedores. Una vez que hayas iniciado tus contenedores, puedes conectarte a la instancia de Redis dentro de tu aplicación estableciendo tu variable de entorno `REDIS_HOST` en el archivo `.env` de tu aplicación en `redis`.

Para conectarte a la base de datos Redis de tu aplicación desde tu máquina local, puedes usar una aplicación gráfica de administración de bases de datos como [TablePlus](https://tableplus.com). De forma predeterminada, la base de datos Redis es accesible en `localhost` puerto 6379.

<a name="valkey"></a>
### Valkey

Si eliges instalar el servicio Valkey al instalar Sail, el archivo `compose.yaml` de tu aplicación contendrá una entrada para [Valkey](https://valkey.io/). Este contenedor usa un [volumen de Docker](https://docs.docker.com/storage/volumes/) para que los datos almacenados en tu instancia de Valkey persistan incluso cuando detengas y reinicies tus contenedores. Puedes conectarte a este contenedor en tu aplicación estableciendo tu variable de entorno `REDIS_HOST` en el archivo `.env` de tu aplicación en `valkey`.

Para conectarte a la base de datos Valkey de tu aplicación desde tu máquina local, puedes usar una aplicación gráfica de administración de bases de datos como [TablePlus](https://tableplus.com). De forma predeterminada, la base de datos Valkey es accesible en `localhost` puerto 6379.

<a name="meilisearch"></a>
### Meilisearch

Si elegiste instalar el servicio de [Meilisearch](https://www.meilisearch.com) al instalar Sail, el archivo `compose.yaml` de tu aplicación contendrá una entrada para este potente motor de búsqueda que está integrado con [Laravel Scout](/docs/{{version}}/scout). Una vez que hayas iniciado tus contenedores, puedes conectarte a la instancia de Meilisearch dentro de tu aplicación estableciendo tu variable de entorno `MEILISEARCH_HOST` en `http://meilisearch:7700`.

Desde tu máquina local, puedes acceder al panel de administración web de Meilisearch navegando a `http://localhost:7700` en tu navegador web.

<a name="typesense"></a>
### Typesense

Si elegiste instalar el servicio de [Typesense](https://typesense.org) al instalar Sail, el archivo `compose.yaml` de tu aplicación contendrá una entrada para este motor de búsqueda ultrarrápido de código abierto que está integrado de forma nativa con [Laravel Scout](/docs/{{version}}/scout#typesense). Una vez que hayas iniciado tus contenedores, puedes conectarte a la instancia de Typesense dentro de tu aplicación estableciendo las siguientes variables de entorno:

```ini
TYPESENSE_HOST=typesense
TYPESENSE_PORT=8108
TYPESENSE_PROTOCOL=http
TYPESENSE_API_KEY=xyz
```

Desde tu máquina local, puedes acceder a la API de Typesense a través de `http://localhost:8108`.

<a name="file-storage"></a>
## Almacenamiento de archivos

Si planeas usar Amazon S3 para almacenar archivos mientras ejecutas tu aplicación en su entorno de producción, es posible que desees instalar el servicio [RustFS](https://rustfs.com) al instalar Sail. RustFS proporciona una API compatible con S3 que puedes usar para desarrollar localmente usando el controlador de almacenamiento de archivos `s3` de Laravel sin crear buckets de almacenamiento "test" en tu entorno de producción de S3. Si eliges instalar RustFS al instalar Sail, se agregará una sección de configuración de RustFS al archivo `compose.yaml` de tu aplicación.

De forma predeterminada, el archivo de configuración `filesystems` de tu aplicación ya contiene una configuración de disco para el disco `s3`. Además de usar este disco para interactuar con Amazon S3, puedes usarlo para interactuar con cualquier servicio de almacenamiento de archivos compatible con S3, como RustFS, simplemente modificando las variables de entorno asociadas que controlan su configuración. Por ejemplo, al usar RustFS, la configuración de variables de entorno de tu sistema de archivos debe definirse de la siguiente manera:

```ini
FILESYSTEM_DISK=s3
AWS_ACCESS_KEY_ID=sail
AWS_SECRET_ACCESS_KEY=password
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=local
AWS_ENDPOINT=http://rustfs:9000
AWS_USE_PATH_STYLE_ENDPOINT=true
```

<a name="running-tests"></a>
## Ejecutar pruebas

Laravel proporciona un excelente soporte para pruebas desde el principio, y puedes usar el comando `test` de Sail para ejecutar las [pruebas de funcionalidad y unitarias](/docs/{{version}}/testing) de tu aplicación. Cualquier opción de CLI aceptada por Pest / PHPUnit también se puede pasar al comando `test`:

```shell
sail test

sail test --group orders
```

El comando `test` de Sail es equivalente a ejecutar el comando `test` de Artisan:

```shell
sail artisan test
```

De forma predeterminada, Sail creará una base de datos dedicada `testing` para que tus pruebas no interfieran con el estado actual de tu base de datos. En una instalación predeterminada de Laravel, Sail también configurará tu archivo `phpunit.xml` para usar esta base de datos al ejecutar tus pruebas:

```xml
<env name="DB_DATABASE" value="testing"/>
```

<a name="laravel-dusk"></a>
### Laravel Dusk

[Laravel Dusk](/docs/{{version}}/dusk) proporciona una API expresiva y fácil de usar para la automatización del navegador y las pruebas. Gracias a Sail, puedes ejecutar estas pruebas sin instalar nunca Selenium u otras herramientas en tu computadora local. Para comenzar, descomenta el servicio de Selenium en el archivo `compose.yaml` de tu aplicación:

```yaml
selenium:
    image: 'selenium/standalone-chrome'
    extra_hosts:
      - 'host.docker.internal:host-gateway'
    volumes:
        - '/dev/shm:/dev/shm'
    networks:
        - sail
```

A continuación, asegúrate de que el servicio `laravel.test` en el archivo `compose.yaml` de tu aplicación tenga una entrada `depends_on` para `selenium`:

```yaml
depends_on:
    - mysql
    - redis
    - selenium
```

Por último, puedes ejecutar tu conjunto de pruebas de Dusk iniciando Sail y ejecutando el comando `dusk`:

```shell
sail dusk
```

<a name="selenium-on-apple-silicon"></a>
#### Selenium en Apple Silicon

Si tu máquina local contiene un chip Apple Silicon, tu servicio `selenium` debe usar la imagen `selenium/standalone-chromium`:

```yaml
selenium:
    image: 'selenium/standalone-chromium'
    extra_hosts:
        - 'host.docker.internal:host-gateway'
    volumes:
        - '/dev/shm:/dev/shm'
    networks:
        - sail
```

<a name="previewing-emails"></a>
## Vista previa de correos electrónicos

El archivo `compose.yaml` predeterminado de Laravel Sail contiene una entrada de servicio para [Mailpit](https://github.com/axllent/mailpit). Mailpit intercepta los correos electrónicos enviados por tu aplicación durante el desarrollo local y proporciona una interfaz web práctica para que puedas obtener una vista previa de tus mensajes de correo electrónico en tu navegador. Al usar Sail, el host predeterminado de Mailpit es `mailpit` y está disponible a través del puerto 1025:

```ini
MAIL_HOST=mailpit
MAIL_PORT=1025
MAIL_ENCRYPTION=null
```

Cuando Sail está en ejecución, puedes acceder a la interfaz web de Mailpit en: http://localhost:8025

Si elegiste instalar el servicio [Mailtrap Local](https://github.com/mailtrap/mailtrap-local) al instalar Sail, o lo agregaste después usando el comando de Artisan `sail:add`, el archivo `compose.yaml` de tu aplicación contendrá una entrada para este captador de correos electrónicos. El host predeterminado de Mailtrap Local es `mailtrap-local` y está disponible a través del puerto 3535:

```ini
MAIL_HOST=mailtrap-local
MAIL_PORT=3535
```

Cuando Sail está en ejecución, puedes acceder a la interfaz web de Mailtrap Local en: http://localhost:3550

<a name="sail-container-cli"></a>
## Línea de comandos del contenedor

A veces es posible que desees iniciar una sesión de Bash dentro del contenedor de tu aplicación. Puedes usar el comando `shell` para conectarte al contenedor de tu aplicación, lo que te permitirá inspeccionar sus archivos y servicios instalados, así como ejecutar comandos arbitrarios de shell dentro del contenedor:

```shell
sail shell

sail root-shell
```

Para iniciar una nueva sesión de [Laravel Tinker](https://github.com/laravel/tinker), puedes ejecutar el comando `tinker`:

```shell
sail tinker
```

<a name="sail-php-versions"></a>
## Versiones de PHP

Sail actualmente admite servir tu aplicación a través de PHP 8.5, 8.4, 8.3, 8.2, 8.1 o PHP 8.0. La versión de PHP predeterminada usada por Sail es actualmente PHP 8.5. Para cambiar la versión de PHP usada para servir tu aplicación, debes actualizar la definición `build` del contenedor `laravel.test` en el archivo `compose.yaml` de tu aplicación:

```yaml
# PHP 8.5
context: ./vendor/laravel/sail/runtimes/8.5

# PHP 8.4
context: ./vendor/laravel/sail/runtimes/8.4

# PHP 8.3
context: ./vendor/laravel/sail/runtimes/8.3

# PHP 8.2
context: ./vendor/laravel/sail/runtimes/8.2

# PHP 8.1
context: ./vendor/laravel/sail/runtimes/8.1

# PHP 8.0
context: ./vendor/laravel/sail/runtimes/8.0
```

Además, es posible que desees actualizar el nombre de tu `image` para reflejar la versión de PHP que usa tu aplicación. Esta opción también está definida en el archivo `compose.yaml` de tu aplicación:

```yaml
image: sail-8.2/app
```

Después de actualizar el archivo `compose.yaml` de tu aplicación, debes reconstruir las imágenes de tus contenedores:

```shell
sail build --no-cache

sail up
```

<a name="sail-php-extensions"></a>
### Extensiones adicionales de PHP

Las imágenes de tiempo de ejecución de Sail incluyen un conjunto común de extensiones de PHP. Si tu aplicación requiere extensiones adicionales, puedes instalarlas al compilar la imagen agregando un argumento de compilación `PHP_EXTENSIONS` separado por espacios al servicio `laravel.test` en el archivo `compose.yaml` de tu aplicación:

```yaml
build:
    args:
        WWWGROUP: '${WWWGROUP}'
        PHP_EXTENSIONS: 'gmp imagick'
```

Después de actualizar el archivo `compose.yaml` de tu aplicación, debes reconstruir las imágenes de tus contenedores.

<a name="sail-node-versions"></a>
## Versiones de Node

Sail instala Node 24 de forma predeterminada. Para cambiar la versión de Node instalada al compilar tus imágenes, puedes actualizar la definición `build.args` del servicio `laravel.test` en el archivo `compose.yaml` de tu aplicación:

```yaml
build:
    args:
        WWWGROUP: '${WWWGROUP}'
        NODE_VERSION: '18'
```

Después de actualizar el archivo `compose.yaml` de tu aplicación, debes reconstruir las imágenes de tus contenedores:

```shell
sail build --no-cache

sail up
```

<a name="sharing-your-site"></a>
## Compartir tu sitio

A veces es posible que necesites compartir tu sitio públicamente para mostrar una vista previa de tu sitio a un colega o para probar integraciones de webhook con tu aplicación. Para compartir tu sitio, puedes usar el comando `share`. Después de ejecutar este comando, se te asignará una URL aleatoria `laravel-sail.site` que puedes usar para acceder a tu aplicación:

```shell
sail share
```

Al compartir tu sitio a través del comando `share`, debes configurar los proxies de confianza de tu aplicación usando el método de middleware `trustProxies` en el archivo `bootstrap/app.php` de tu aplicación. De lo contrario, los auxiliares de generación de URL como `url` y `route` no podrán determinar el host HTTP correcto que debe usarse durante la generación de URL:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: '*');
})
```

Si deseas elegir el subdominio para tu sitio compartido, puedes proporcionar la opción `subdomain` al ejecutar el comando `share`:

```shell
sail share --subdomain=my-sail-site
```

> [!NOTE]
> El comando `share` funciona gracias a [Expose](https://github.com/beyondcode/expose), un servicio de túnel de código abierto de [BeyondCode](https://beyondco.de).

<a name="debugging-with-xdebug"></a>
## Depurar con Xdebug

La configuración de Docker de Laravel Sail incluye soporte para [Xdebug](https://xdebug.org/), un depurador popular y potente para PHP. Para habilitar Xdebug, asegúrate de haber [publicado tu configuración de Sail](#sail-customization). Luego, agrega las siguientes variables al archivo `.env` de tu aplicación para configurar Xdebug:

```ini
SAIL_XDEBUG_MODE=develop,debug,coverage
```

A continuación, asegúrate de que tu archivo `php.ini` publicado incluya la siguiente configuración para que Xdebug se active en los modos especificados:

```ini
[xdebug]
xdebug.mode=${XDEBUG_MODE}
```

Después de modificar el archivo `php.ini`, recuerda reconstruir tus imágenes de Docker para que los cambios en el archivo `php.ini` surtan efecto:

```shell
sail build --no-cache
```

#### Configuración de la IP del host en Linux

Internamente, la variable de entorno `XDEBUG_CONFIG` se define como `client_host=host.docker.internal` para que Xdebug esté configurado correctamente para Mac y Windows (WSL2). Si tu máquina local ejecuta Linux y estás usando Docker 20.10+, `host.docker.internal` está disponible y no se requiere configuración manual.

Para versiones de Docker anteriores a 20.10, `host.docker.internal` no es compatible con Linux y necesitarás definir manualmente la IP del host. Para hacerlo, configura una IP estática para tu contenedor definiendo una red personalizada en tu archivo `compose.yaml`:

```yaml
networks:
  custom_network:
    ipam:
      config:
        - subnet: 172.20.0.0/16

services:
  laravel.test:
    networks:
      custom_network:
        ipv4_address: 172.20.0.2
```

Una vez que hayas establecido la IP estática, define la variable SAIL_XDEBUG_CONFIG dentro del archivo .env de tu aplicación:

```ini
SAIL_XDEBUG_CONFIG="client_host=172.20.0.2"
```

<a name="xdebug-cli-usage"></a>
### Uso de Xdebug en CLI

El comando `sail debug` se puede usar para iniciar una sesión de depuración al ejecutar un comando de Artisan:

```shell
# Run an Artisan command without Xdebug...
sail artisan migrate

# Run an Artisan command with Xdebug...
sail debug migrate
```

<a name="xdebug-browser-usage"></a>
### Uso de Xdebug en el navegador

Para depurar tu aplicación mientras interactúas con ella a través de un navegador web, sigue las [instrucciones proporcionadas por Xdebug](https://xdebug.org/docs/step_debug#web-application) para iniciar una sesión de Xdebug desde el navegador web.

Si estás usando PhpStorm, revisa la documentación de JetBrains sobre la [depuración sin configuración](https://www.jetbrains.com/help/phpstorm/zero-configuration-debugging.html).

> [!WARNING]
> Laravel Sail depende de `artisan serve` para servir tu aplicación. El comando `artisan serve` solo acepta las variables `XDEBUG_CONFIG` y `XDEBUG_MODE` a partir de la versión 8.53.0 de Laravel. Las versiones anteriores de Laravel (8.52.0 e inferiores) no admiten estas variables y no aceptarán conexiones de depuración.

<a name="sail-customization"></a>
## Personalización

Como Sail es simplemente Docker, tienes libertad para personalizar casi todo en él. Para publicar los propios Dockerfiles de Sail, puedes ejecutar el comando `sail:publish`:

```shell
sail artisan sail:publish
```

Después de ejecutar este comando, los Dockerfiles y otros archivos de configuración usados por Laravel Sail se colocarán dentro de un directorio `docker` en el directorio raíz de tu aplicación. Después de personalizar tu instalación de Sail, es posible que desees cambiar el nombre de la imagen del contenedor de la aplicación en el archivo `compose.yaml` de tu aplicación. Después de hacerlo, reconstruye los contenedores de tu aplicación usando el comando `build`. Asignar un nombre único a la imagen de la aplicación es particularmente importante si estás usando Sail para desarrollar varias aplicaciones de Laravel en una sola máquina:

```shell
sail build --no-cache
```
