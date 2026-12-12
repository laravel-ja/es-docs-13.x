# Laravel Reverb

- [Introducción](#introduction)
- [Instalación](#installation)
- [Configuración](#configuration)
    - [Credenciales de la aplicación](#application-credentials)
    - [Orígenes permitidos](#allowed-origins)
    - [Aplicaciones adicionales](#additional-applications)
    - [SSL](#ssl)
- [Ejecución del servidor](#running-server)
    - [Depuración](#debugging)
    - [Reinicio](#restarting)
- [Monitoreo](#monitoring)
- [Ejecución de Reverb en producción](#production)
    - [Archivos abiertos](#open-files)
    - [Bucle de eventos](#event-loop)
    - [Servidor web](#web-server)
    - [Puertos](#ports)
    - [Gestión de procesos](#process-management)
    - [Escalado](#scaling)
- [Eventos](#events)

<a name="introduction"></a>
## Introducción

[Laravel Reverb](https://github.com/laravel/reverb) trae comunicación WebSocket en tiempo real extremadamente rápida y escalable directamente a tu aplicación Laravel, y proporciona una integración perfecta con el conjunto existente de [herramientas de difusión de eventos](/docs/{{version}}/broadcasting) de Laravel.

<a name="installation"></a>
## Instalación

Puedes instalar Reverb usando el comando Artisan `install:broadcasting`:

```shell
php artisan install:broadcasting
```

<a name="configuration"></a>
## Configuración

Por detrás, el comando Artisan `install:broadcasting` ejecutará el comando `reverb:install`, que instalará Reverb con un conjunto sensato de opciones de configuración predeterminadas. Si quieres realizar algún cambio de configuración, puedes hacerlo actualizando las variables de entorno de Reverb o actualizando el archivo de configuración `config/reverb.php`.

<a name="application-credentials"></a>
### Credenciales de la aplicación

Para establecer una conexión con Reverb, el cliente y el servidor deben intercambiar un conjunto de credenciales de "aplicación" de Reverb. Estas credenciales se configuran en el servidor y se utilizan para verificar la solicitud del cliente. Puedes definir estas credenciales usando las siguientes variables de entorno:

```ini
REVERB_APP_ID=my-app-id
REVERB_APP_KEY=my-app-key
REVERB_APP_SECRET=my-app-secret
```

<a name="allowed-origins"></a>
### Orígenes permitidos

También puedes definir los orígenes desde los que pueden originarse las solicitudes del cliente actualizando el valor de `allowed_origins` dentro de la sección `apps` del archivo de configuración `config/reverb.php`. Cualquier solicitud proveniente de un origen que no esté en tu lista de orígenes permitidos será rechazada. Puedes permitir todos los orígenes usando `*`:

```php
'apps' => [
    [
        'app_id' => 'my-app-id',
        'allowed_origins' => ['laravel.com'],
        // ...
    ]
]
```

<a name="additional-applications"></a>
### Aplicaciones adicionales

Por lo general, Reverb proporciona un servidor WebSocket para la aplicación en la que está instalado. Sin embargo, es posible atender más de una aplicación usando una sola instalación de Reverb.

Por ejemplo, es posible que quieras mantener una única aplicación Laravel que, a través de Reverb, proporcione conectividad WebSocket para múltiples aplicaciones. Esto se puede lograr definiendo múltiples `apps` en el archivo de configuración `config/reverb.php` de tu aplicación:

```php
'apps' => [
    [
        'app_id' => 'my-app-one',
        // ...
    ],
    [
        'app_id' => 'my-app-two',
        // ...
    ],
],
```

<a name="ssl"></a>
### SSL

En la mayoría de los casos, las conexiones WebSocket seguras las gestiona el servidor web ascendente (Nginx, etc.) antes de que la solicitud se redirija (proxy) a tu servidor Reverb.

Sin embargo, a veces puede ser útil, por ejemplo durante el desarrollo local, que el servidor Reverb gestione las conexiones seguras directamente. Si usas la función de sitio seguro de [Laravel Herd](https://herd.laravel.com) o si usas [Laravel Valet](/docs/{{version}}/valet) y has ejecutado el [comando secure](/docs/{{version}}/valet#securing-sites) en tu aplicación, puedes usar el certificado de Herd / Valet generado para tu sitio para proteger tus conexiones de Reverb. Para hacerlo, establece la variable de entorno `REVERB_HOST` con el nombre de host de tu sitio o pasa explícitamente la opción hostname al iniciar el servidor Reverb:

```shell
php artisan reverb:start --host="0.0.0.0" --port=8080 --hostname="laravel.test"
```

Como los dominios de Herd y Valet se resuelven a `localhost`, ejecutar el comando anterior hará que tu servidor Reverb sea accesible a través del protocolo WebSocket seguro (`wss`) en `wss://laravel.test:8080`.

También puedes elegir un certificado manualmente definiendo opciones `tls` en el archivo de configuración `config/reverb.php` de tu aplicación. Dentro del arreglo de opciones `tls`, puedes proporcionar cualquiera de las opciones compatibles con las [opciones de contexto SSL de PHP](https://www.php.net/manual/en/context.ssl.php):

```php
'options' => [
    'tls' => [
        'local_cert' => '/path/to/cert.pem'
    ],
],
```

<a name="running-server"></a>
## Ejecución del servidor

El servidor Reverb se puede iniciar usando el comando Artisan `reverb:start`:

```shell
php artisan reverb:start
```

Por defecto, el servidor Reverb se iniciará en `0.0.0.0:8080`, lo que lo hará accesible desde todas las interfaces de red.

Si necesitas especificar un host o puerto personalizados, puedes hacerlo mediante las opciones `--host` y `--port` al iniciar el servidor:

```shell
php artisan reverb:start --host=127.0.0.1 --port=9000
```

Alternativamente, puedes definir las variables de entorno `REVERB_SERVER_HOST` y `REVERB_SERVER_PORT` en el archivo de configuración `.env` de tu aplicación.

Las variables de entorno `REVERB_SERVER_HOST` y `REVERB_SERVER_PORT` no deben confundirse con `REVERB_HOST` y `REVERB_PORT`. Las primeras especifican el host y el puerto en los que se ejecuta el propio servidor Reverb, mientras que el segundo par le indica a Laravel a dónde enviar los mensajes de difusión. Por ejemplo, en un entorno de producción, puedes enrutar las solicitudes desde tu nombre de host público de Reverb en el puerto `443` a un servidor Reverb que funciona en `0.0.0.0:8080`. En este escenario, tus variables de entorno se definirían de la siguiente manera:

```ini
REVERB_SERVER_HOST=0.0.0.0
REVERB_SERVER_PORT=8080

REVERB_HOST=ws.laravel.com
REVERB_PORT=443
```

<a name="debugging"></a>
### Depuración

Para mejorar el rendimiento, Reverb no muestra ninguna información de depuración por defecto. Si quieres ver el flujo de datos que pasa por tu servidor Reverb, puedes proporcionar la opción `--debug` al comando `reverb:start`:

```shell
php artisan reverb:start --debug
```

<a name="restarting"></a>
### Reinicio

Como Reverb es un proceso de larga duración, los cambios en tu código no se reflejarán sin reiniciar el servidor mediante el comando Artisan `reverb:restart`.

El comando `reverb:restart` garantiza que todas las conexiones terminen de forma segura antes de detener el servidor. Si ejecutas Reverb con un administrador de procesos como Supervisor, el servidor se reiniciará automáticamente por el administrador de procesos después de terminar todas las conexiones:

```shell
php artisan reverb:restart
```

<a name="monitoring"></a>
## Monitoreo

Reverb se puede supervisar mediante una integración con [Laravel Pulse](/docs/{{version}}/pulse). Al habilitar la integración de Reverb con Pulse, puedes rastrear la cantidad de conexiones y mensajes que gestiona tu servidor.

Para habilitar la integración, primero debes asegurarte de haber [instalado Pulse](/docs/{{version}}/pulse#installation). Luego, agrega cualquiera de los registradores de Reverb al archivo de configuración `config/pulse.php` de tu aplicación:

```php
use Laravel\Reverb\Pulse\Recorders\ReverbConnections;
use Laravel\Reverb\Pulse\Recorders\ReverbMessages;

'recorders' => [
    ReverbConnections::class => [
        'sample_rate' => 1,
    ],

    ReverbMessages::class => [
        'sample_rate' => 1,
    ],

    // ...
],
```

A continuación, agrega las tarjetas de Pulse para cada registrador a tu [panel de Pulse](/docs/{{version}}/pulse#dashboard-customization):

```blade
<x-pulse>
    <livewire:reverb.connections cols="full" />
    <livewire:reverb.messages cols="full" />
    ...
</x-pulse>
```

La actividad de conexiones se registra sondeando periódicamente en busca de nuevas actualizaciones. Para garantizar que esta información se muestre correctamente en el panel de Pulse, debes ejecutar el demonio `pulse:check` en tu servidor Reverb. Si ejecutas Reverb en una configuración con [escalado horizontal](#scaling), solo debes ejecutar este demonio en uno de tus servidores.

<a name="production"></a>
## Ejecución de Reverb en producción

Debido a la naturaleza de larga duración de los servidores WebSocket, es posible que necesites hacer algunas optimizaciones en tu servidor y entorno de alojamiento para garantizar que tu servidor Reverb pueda manejar eficazmente la cantidad óptima de conexiones para los recursos disponibles en tu servidor.

> [!NOTE]
> [Laravel Cloud](https://cloud.laravel.com) ofrece infraestructura WebSocket totalmente gestionada impulsada por clústeres de Laravel Reverb, lo que te permite escalar y publicar aplicaciones habilitadas para Reverb sin gestionar la infraestructura.

<a name="open-files"></a>
### Archivos abiertos

Cada conexión WebSocket se mantiene en memoria hasta que el cliente o el servidor se desconecta. En entornos Unix y similares a Unix, cada conexión está representada por un archivo. Sin embargo, a menudo hay límites en la cantidad de archivos abiertos permitidos tanto a nivel del sistema operativo como de la aplicación.

<a name="operating-system"></a>
#### Sistema operativo

En un sistema operativo basado en Unix, puedes determinar la cantidad permitida de archivos abiertos usando el comando `ulimit`:

```shell
ulimit -n
```

Este comando mostrará los límites de archivos abiertos permitidos para diferentes usuarios. Puedes actualizar estos valores editando el archivo `/etc/security/limits.conf`. Por ejemplo, actualizar la cantidad máxima de archivos abiertos a 10,000 para el usuario `forge` se vería así:

```ini
# /etc/security/limits.conf
forge        soft  nofile  10000
forge        hard  nofile  10000
```

<a name="event-loop"></a>
### Bucle de eventos

Internamente, Reverb usa un bucle de eventos de ReactPHP para gestionar las conexiones WebSocket en el servidor. Por defecto, este bucle de eventos está impulsado por `stream_select`, que no requiere ninguna extensión adicional. Sin embargo, `stream_select` normalmente está limitado a 1,024 archivos abiertos. Por lo tanto, si planeas manejar más de 1,000 conexiones simultáneas, necesitarás usar un bucle de eventos alternativo no sujeto a las mismas restricciones.

Reverb cambiará automáticamente a un bucle impulsado por `ext-uv` cuando esté disponible. Esta extensión de PHP está disponible para instalarse mediante PECL:

```shell
pecl install uv
```

<a name="web-server"></a>
### Servidor web

En la mayoría de los casos, Reverb se ejecuta en un puerto no expuesto a la web en tu servidor. Por lo tanto, para enrutar el tráfico a Reverb, debes configurar un proxy inverso. Suponiendo que Reverb se ejecuta en el host `0.0.0.0` y el puerto `8080` y tu servidor utiliza el servidor web Nginx, un proxy inverso se puede definir para tu servidor Reverb usando la siguiente configuración de sitio de Nginx:

```nginx
server {
    ...

    location / {
        proxy_http_version 1.1;
        proxy_set_header Host $http_host;
        proxy_set_header Scheme $scheme;
        proxy_set_header SERVER_PORT $server_port;
        proxy_set_header REMOTE_ADDR $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";

        proxy_pass http://0.0.0.0:8080;
    }

    ...
}
```

> [!WARNING]
> Reverb escucha conexiones WebSocket en `/app` y gestiona solicitudes de API en `/apps`. Debes asegurarte de que el servidor web que gestiona las solicitudes de Reverb puede atender ambos URI. Si usas [Laravel Forge](https://forge.laravel.com) para gestionar tus servidores, tu servidor Reverb se configurará correctamente por defecto.

Normalmente, los servidores web están configurados para limitar la cantidad de conexiones permitidas con el fin de evitar sobrecargar el servidor. Para aumentar la cantidad de conexiones permitidas en un servidor web Nginx a 10,000, los valores `worker_rlimit_nofile` y `worker_connections` del archivo `nginx.conf` deben actualizarse:

```nginx
user forge;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;
worker_rlimit_nofile 10000;

events {
  worker_connections 10000;
  multi_accept on;
}
```

La configuración anterior permitirá generar hasta 10,000 workers de Nginx por proceso. Además, esta configuración establece el límite de archivos abiertos de Nginx en 10,000.

<a name="ports"></a>
### Puertos

Los sistemas operativos basados en Unix normalmente limitan la cantidad de puertos que se pueden abrir en el servidor. Puedes ver el rango actualmente permitido mediante el siguiente comando:

```shell
cat /proc/sys/net/ipv4/ip_local_port_range
# 32768	60999
```

El resultado anterior muestra que el servidor puede manejar un máximo de 28,231 (60,999 - 32,768) conexiones, ya que cada conexión requiere un puerto libre. Aunque recomendamos el [escalado horizontal](#scaling) para aumentar la cantidad de conexiones permitidas, puedes aumentar la cantidad de puertos abiertos disponibles actualizando el rango de puertos permitido en el archivo de configuración `/etc/sysctl.conf` de tu servidor.

<a name="process-management"></a>
### Gestión de procesos

En la mayoría de los casos, debes usar un administrador de procesos como Supervisor para garantizar que el servidor Reverb se ejecute continuamente. Si usas Supervisor para ejecutar Reverb, debes actualizar el ajuste `minfds` del archivo `supervisor.conf` de tu servidor para garantizar que Supervisor pueda abrir los archivos necesarios para manejar las conexiones a tu servidor Reverb:

```ini
[supervisord]
...
minfds=10000
```

<a name="scaling"></a>
### Escalado

Si necesitas manejar más conexiones de las que permite un solo servidor, puedes escalar tu servidor Reverb horizontalmente. Utilizando las capacidades de publicación / suscripción de Redis, Reverb puede gestionar conexiones en múltiples servidores. Cuando uno de los servidores Reverb de tu aplicación recibe un mensaje, el servidor usará Redis para publicar el mensaje entrante en todos los demás servidores.

Para habilitar el escalado horizontal, debes establecer la variable de entorno `REVERB_SCALING_ENABLED` a `true` en el archivo de configuración `.env` de tu aplicación:

```env
REVERB_SCALING_ENABLED=true
```

A continuación, debes tener un servidor Redis dedicado y central al que se comunicarán todos los servidores Reverb. Reverb usará la [conexión Redis predeterminada configurada para tu aplicación](/docs/{{version}}/redis#configuration) para publicar mensajes en todos tus servidores Reverb.

Una vez que hayas habilitado la opción de escalado de Reverb y configurado un servidor Redis, simplemente puedes invocar el comando `reverb:start` en múltiples servidores que puedan comunicarse con tu servidor Redis. Estos servidores Reverb deben colocarse detrás de un balanceador de carga que distribuya las solicitudes entrantes de manera uniforme entre los servidores.

<a name="events"></a>
## Eventos

Reverb despacha eventos internos durante el ciclo de vida de una conexión y la gestión de mensajes. Puedes [escuchar estos eventos](/docs/{{version}}/events) para realizar acciones cuando se gestionan las conexiones o se intercambian los mensajes.

Los siguientes eventos son despachados por Reverb:

#### `Laravel\Reverb\Events\ChannelCreated`

Se despacha cuando se crea un canal. Esto normalmente ocurre cuando la primera conexión se suscribe a un canal específico. El evento recibe la instancia `Laravel\Reverb\Protocols\Pusher\Channel`.

#### `Laravel\Reverb\Events\ChannelRemoved`

Se despacha cuando se elimina un canal. Esto normalmente ocurre cuando la última conexión cancela su suscripción a un canal. El evento recibe la instancia `Laravel\Reverb\Protocols\Pusher\Channel`.

#### `Laravel\Reverb\Events\ConnectionPruned`

Se despacha cuando el servidor elimina una conexión obsoleta. El evento recibe la instancia `Laravel\Reverb\Contracts\Connection`.

#### `Laravel\Reverb\Events\MessageReceived`

Se despacha cuando se recibe un mensaje de una conexión de cliente. El evento recibe la instancia `Laravel\Reverb\Contracts\Connection` y la cadena sin procesar `$message`.

#### `Laravel\Reverb\Events\MessageSent`

Se despacha cuando se envía un mensaje a una conexión de cliente. El evento recibe la instancia `Laravel\Reverb\Contracts\Connection` y la cadena sin procesar `$message`.
