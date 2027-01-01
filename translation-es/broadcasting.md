# Difusión

- [Introducción](#introduction)
- [Inicio rápido](#quickstart)
- [Instalación del lado del servidor](#server-side-installation)
    - [Reverb](#reverb)
    - [Pusher Channels](#pusher-channels)
    - [Ably](#ably)
    - [Mercure](#mercure)
- [Instalación del lado del cliente](#client-side-installation)
    - [Reverb](#client-reverb)
    - [Pusher Channels](#client-pusher-channels)
    - [Ably](#client-ably)
    - [Mercure](#client-mercure)
- [Resumen de conceptos](#concept-overview)
    - [Uso de una aplicación de ejemplo](#using-example-application)
- [Definición de eventos de difusión](#defining-broadcast-events)
    - [Nombre de difusión](#broadcast-name)
    - [Datos de difusión](#broadcast-data)
    - [Cola de difusión](#broadcast-queue)
    - [Condiciones de difusión](#broadcast-conditions)
    - [Difusión y transacciones de base de datos](#broadcasting-and-database-transactions)
- [Autorización de canales](#authorizing-channels)
    - [Definición de devoluciones de llamada de autorización](#defining-authorization-callbacks)
    - [Definición de clases de canal](#defining-channel-classes)
- [Difusión de eventos](#broadcasting-events)
    - [Solo a otros](#only-to-others)
    - [Personalización de la conexión](#customizing-the-connection)
    - [Eventos anónimos](#anonymous-events)
    - [Recuperación ante errores en las difusiones](#rescuing-broadcasts)
- [Recepción de difusiones](#receiving-broadcasts)
    - [Escuchar eventos](#listening-for-events)
    - [Salir de un canal](#leaving-a-channel)
    - [Espacios de nombres](#namespaces)
    - [Uso con React, Vue o Svelte](#using-react-or-vue)
- [Canales de presencia](#presence-channels)
    - [Autorización de canales de presencia](#authorizing-presence-channels)
    - [Unirse a canales de presencia](#joining-presence-channels)
    - [Difusión a canales de presencia](#broadcasting-to-presence-channels)
- [Canales privados cifrados](#encrypted-private-channels)
- [Difusión de modelos](#model-broadcasting)
    - [Convenciones de difusión de modelos](#model-broadcasting-conventions)
    - [Escuchar difusiones de modelos](#listening-for-model-broadcasts)
- [Eventos del cliente](#client-events)
- [Notificaciones](#notifications)

<a name="introduction"></a>
## Introducción

En muchas aplicaciones web modernas, los WebSockets se utilizan para implementar interfaces de usuario en tiempo real que se actualizan en vivo. Cuando se actualizan algunos datos en el servidor, normalmente se envía un mensaje a través de una conexión WebSocket para que el cliente lo gestione. Los WebSockets ofrecen una alternativa más eficiente que consultar continuamente el servidor de su aplicación para detectar cambios en los datos que deberían reflejarse en su interfaz de usuario.

Por ejemplo, imagine que su aplicación puede exportar los datos de un usuario a un archivo CSV y enviárselos por correo electrónico. Sin embargo, crear este archivo CSV tarda varios minutos, así que decide crear el CSV y enviarlo por correo dentro de un [trabajo en cola](/docs/{{version}}/queues). Cuando el CSV se ha creado y enviado al usuario, podemos usar la difusión de eventos para despachar un evento `App\Events\UserDataExported` que recibe el JavaScript de nuestra aplicación. Una vez recibido el evento, podemos mostrar un mensaje al usuario indicando que su CSV le ha sido enviado por correo electrónico, sin que tenga que actualizar la página en ningún momento.

Para ayudarle a crear este tipo de funcionalidades, Laravel facilita la "difusión" de sus [eventos](/docs/{{version}}/events) del lado del servidor de Laravel a través de una conexión WebSocket. Al difundir sus eventos de Laravel, puede compartir los mismos nombres de evento y datos entre su aplicación de Laravel del lado del servidor y su aplicación de JavaScript del lado del cliente.

Los conceptos fundamentales de la difusión son sencillos: los clientes se conectan a canales con nombre en el frontend, mientras que su aplicación de Laravel difunde eventos a esos canales en el backend. Esos eventos pueden contener cualquier dato adicional que desee poner a disposición del frontend.

<a name="supported-drivers"></a>
#### Controladores compatibles

De forma predeterminada, Laravel incluye cuatro controladores de difusión del lado del servidor para que elija: [Laravel Reverb](https://reverb.laravel.com), [Pusher Channels](https://pusher.com/channels), [Ably](https://ably.com) y [Mercure](https://mercure.rocks).

> [!NOTE]
> Antes de profundizar en la difusión de eventos, asegúrese de haber leído la documentación de Laravel sobre [eventos y escuchadores](/docs/{{version}}/events).

<a name="quickstart"></a>
## Inicio rápido

De forma predeterminada, la difusión no está habilitada en las aplicaciones nuevas de Laravel. Puede habilitar la difusión con el comando de Artisan `install:broadcasting`:

```shell
php artisan install:broadcasting
```

El comando `install:broadcasting` le preguntará qué servicio de difusión de eventos desea utilizar. Además, creará el archivo de configuración `config/broadcasting.php` y el archivo `routes/channels.php`, donde podrá registrar las rutas y devoluciones de llamada de autorización de difusión de su aplicación.

Laravel admite varios controladores de difusión desde el inicio: [Laravel Reverb](/docs/{{version}}/reverb), [Pusher Channels](https://pusher.com/channels), [Ably](https://ably.com), [Mercure](https://mercure.rocks) y un controlador `log` para el desarrollo y la depuración locales. Además, se incluye un controlador `null` que le permite deshabilitar la difusión durante las pruebas. En el archivo de configuración `config/broadcasting.php` se incluye un ejemplo de configuración para cada uno de estos controladores.

Toda la configuración de difusión de eventos de su aplicación se almacena en el archivo de configuración `config/broadcasting.php`. No se preocupe si este archivo no existe en su aplicación; se creará cuando ejecute el comando de Artisan `install:broadcasting`.

<a name="quickstart-next-steps"></a>
#### Pasos siguientes

Una vez que haya habilitado la difusión de eventos, estará listo para aprender más sobre [cómo definir eventos de difusión](#defining-broadcast-events) y [cómo escuchar eventos](#listening-for-events). Si utiliza los [kits de inicio](/docs/{{version}}/starter-kits) de React, Vue o Svelte de Laravel, podrá escuchar eventos usando el [hook useEcho](#using-react-or-vue) de Echo.

> [!NOTE]
> Antes de difundir cualquier evento, primero debe configurar y ejecutar un [trabajador de la cola](/docs/{{version}}/queues). Toda la difusión de eventos se realiza mediante trabajos en cola para que el tiempo de respuesta de su aplicación no se vea seriamente afectado por la difusión de eventos. El controlador Mercure es una excepción, ya que de forma predeterminada [difunde los eventos de forma síncrona](#mercure-synchronous-broadcasting).

<a name="server-side-installation"></a>
## Instalación del lado del servidor

Para empezar a utilizar la difusión de eventos de Laravel, debemos realizar parte de la configuración dentro de la aplicación de Laravel e instalar algunos paquetes.

La difusión de eventos se realiza mediante un controlador de difusión del lado del servidor que difunde sus eventos de Laravel para que Laravel Echo (una biblioteca de JavaScript) pueda recibirlos en el cliente del navegador. No se preocupe: guiaremos cada parte del proceso de instalación paso a paso.

<a name="reverb"></a>
### Reverb

Para habilitar rápidamente la compatibilidad con las funcionalidades de difusión de Laravel usando Reverb como difusor de eventos, invoque el comando de Artisan `install:broadcasting` con la opción `--reverb`. Este comando de Artisan instalará los paquetes de Composer y NPM necesarios para Reverb y actualizará el archivo `.env` de su aplicación con las variables apropiadas:

```shell
php artisan install:broadcasting --reverb
```

<a name="reverb-manual-installation"></a>
#### Instalación manual

Cuando ejecute el comando `install:broadcasting`, se le pedirá que instale [Laravel Reverb](/docs/{{version}}/reverb). Por supuesto, también puede instalar Reverb manualmente con el gestor de paquetes Composer:

```shell
composer require laravel/reverb
```

Una vez instalado el paquete, puede ejecutar el comando de instalación de Reverb para publicar la configuración, agregar las variables de entorno necesarias para Reverb y habilitar la difusión de eventos en su aplicación:

```shell
php artisan reverb:install
```

Puede encontrar instrucciones detalladas sobre la instalación y el uso de Reverb en la [documentación de Reverb](/docs/{{version}}/reverb).

<a name="pusher-channels"></a>
### Pusher Channels

Para habilitar rápidamente la compatibilidad con las funcionalidades de difusión de Laravel usando Pusher como difusor de eventos, invoque el comando de Artisan `install:broadcasting` con la opción `--pusher`. Este comando de Artisan le pedirá sus credenciales de Pusher, instalará los SDK de PHP y JavaScript de Pusher y actualizará el archivo `.env` de su aplicación con las variables apropiadas:

```shell
php artisan install:broadcasting --pusher
```

<a name="pusher-manual-installation"></a>
#### Instalación manual

Para instalar manualmente la compatibilidad con Pusher, debe instalar el SDK de PHP de Pusher Channels con el gestor de paquetes Composer:

```shell
composer require pusher/pusher-php-server
```

A continuación, debe configurar sus credenciales de Pusher Channels en el archivo de configuración `config/broadcasting.php`. En este archivo ya se incluye una configuración de ejemplo de Pusher Channels, que le permite especificar rápidamente su clave, secreto e ID de aplicación. Por lo general, debe configurar sus credenciales de Pusher Channels en el archivo `.env` de su aplicación:

```ini
PUSHER_APP_ID="your-pusher-app-id"
PUSHER_APP_KEY="your-pusher-key"
PUSHER_APP_SECRET="your-pusher-secret"
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME="https"
PUSHER_APP_CLUSTER="mt1"
```

El archivo `config/broadcasting.php` también le permite especificar, en su configuración `pusher`, opciones adicionales `options` admitidas por Channels, como el clúster.

Después, establezca la variable de entorno `BROADCAST_CONNECTION` a `pusher` en el archivo `.env` de su aplicación:

```ini
BROADCAST_CONNECTION=pusher
```

Por último, estará listo para instalar y configurar [Laravel Echo](#client-side-installation), que recibirá los eventos difundidos del lado del cliente.

<a name="pusher-manual-installation-encrypted-private-channels"></a>
#### Canales privados cifrados

Si planea usar [canales privados cifrados de extremo a extremo](#encrypted-private-channels), debe agregar una opción `encryption_master_key_base64` que contenga una clave de 32 bytes codificada en base64 a la conexión `pusher`, en su arreglo `options`:

```php
'options' => [
    // ...
    'encryption_master_key_base64' => env('PUSHER_ENCRYPTION_MASTER_KEY'),
],
```

Puede generar una clave adecuada con el comando `openssl`:

```shell
openssl rand -base64 32
```

<a name="ably"></a>
### Ably

> [!NOTE]
> La documentación siguiente explica cómo utilizar Ably en modo de "compatibilidad con Pusher". Sin embargo, el equipo de Ably recomienda y mantiene un difusor y un cliente de Echo capaces de aprovechar las capacidades únicas que ofrece Ably. Para obtener más información sobre el uso de los controladores mantenidos por Ably, consulte [la documentación del difusor de Laravel de Ably](https://github.com/ably/laravel-broadcaster).

Para habilitar rápidamente la compatibilidad con las funcionalidades de difusión de Laravel usando [Ably](https://ably.com) como difusor de eventos, invoque el comando de Artisan `install:broadcasting` con la opción `--ably`. Este comando de Artisan le pedirá sus credenciales de Ably, instalará los SDK de PHP y JavaScript de Ably y actualizará el archivo `.env` de su aplicación con las variables apropiadas:

```shell
php artisan install:broadcasting --ably
```

**Antes de continuar, debe habilitar la compatibilidad con el protocolo de Pusher en los ajustes de su aplicación de Ably. Puede habilitar esta funcionalidad en la sección "Protocol Adapter Settings" del panel de ajustes de su aplicación de Ably.**

<a name="ably-manual-installation"></a>
#### Instalación manual

Para instalar manualmente la compatibilidad con Ably, debe instalar el SDK de PHP de Ably con el gestor de paquetes Composer:

```shell
composer require ably/pubsub-server
```

> [!NOTE]
> El paquete `ably/pubsub-server` reemplaza al paquete `ably/ably-php`. Si su aplicación usa actualmente `ably/ably-php`, debe reemplazarlo por `ably/pubsub-server`. Si su configuración de Ably incluye las opciones `environment` o `restHost`, debe reemplazarlas por la opción `endpoint`, ya que `ably/pubsub-server` ignora estas opciones. Para obtener más información, consulte la [guía de actualización](https://github.com/ably/ably-pubsub-php/blob/main/UPDATING.md) de Ably.

A continuación, debe configurar sus credenciales de Ably en el archivo de configuración `config/broadcasting.php`. En este archivo ya se incluye una configuración de ejemplo de Ably, que le permite especificar rápidamente su clave. Por lo general, este valor debe establecerse mediante la [variable de entorno](/docs/{{version}}/configuration#environment-configuration) `ABLY_KEY`:

```ini
ABLY_KEY=your-ably-key
```

Después, establezca la variable de entorno `BROADCAST_CONNECTION` a `ably` en el archivo `.env` de su aplicación:

```ini
BROADCAST_CONNECTION=ably
```

Por último, estará listo para instalar y configurar [Laravel Echo](#client-side-installation), que recibirá los eventos difundidos del lado del cliente.

<a name="mercure"></a>
### Mercure

Para habilitar rápidamente la compatibilidad con las funcionalidades de difusión de Laravel usando Mercure como difusor de eventos, invoque el comando de Artisan `install:broadcasting` con la opción `--mercure`. Este comando de Artisan le pedirá sus credenciales de Mercure, instalará los SDK de PHP y JavaScript de Mercure y actualizará el archivo `.env` de su aplicación con las variables apropiadas:

```shell
php artisan install:broadcasting --mercure
```

<a name="mercure-manual-installation"></a>
#### Instalación manual

Para instalar manualmente la compatibilidad con Mercure, debe instalar el componente Mercure de Symfony y la biblioteca JWT:

```shell
composer require symfony/mercure:^0.8 web-token/jwt-library:^4.1
```

A continuación, debe configurar la conexión de Mercure en el archivo `.env` de su aplicación:

```ini
BROADCAST_CONNECTION=mercure

MERCURE_URL=https://mercure.example.com/.well-known/mercure
MERCURE_PUBLIC_URL=https://mercure.example.com/.well-known/mercure
MERCURE_JWT_SECRET=<your-mercure-jwt-secret>
```

El valor `MERCURE_URL` es la URL que Laravel utiliza para publicar actualizaciones, mientras que `MERCURE_PUBLIC_URL` es la URL a la que se suscriben los clientes del navegador. Su hub de Mercure debe estar configurado con el mismo secreto JWT.

Para utilizar [canales privados cifrados de extremo a extremo](#encrypted-private-channels), configure una variable de entorno `MERCURE_ENCRYPTION_KEY` de 32 bytes:

```ini
MERCURE_ENCRYPTION_KEY=<your-32-byte-encryption-key>
```

Por último, estará listo para instalar y configurar [Laravel Echo](#client-side-installation), que recibirá los eventos difundidos del lado del cliente.

<a name="mercure-frankenphp"></a>
#### Hub integrado de FrankenPHP

[FrankenPHP](https://frankenphp.dev) incluye un hub Mercure integrado. Cuando FrankenPHP sirve su aplicación, puede dejar vacías las variables de entorno `MERCURE_URL` y `MERCURE_PUBLIC_URL`. Laravel publica entonces las actualizaciones directamente en el hub, sin ninguna solicitud HTTP, y los navegadores se suscriben a `/.well-known/mercure` en el dominio de su aplicación. Cuando usa [Laravel Octane](/docs/{{version}}/octane), el hub integrado se configura automáticamente.

Publicar directamente en el hub integrado solo es posible desde solicitudes servidas por FrankenPHP. Para difundir eventos desde otros procesos, como comandos de Artisan o trabajadores de la cola, configure la URL del hub:

```ini
MERCURE_URL="${APP_URL}/.well-known/mercure"
```

<a name="mercure-synchronous-broadcasting"></a>
#### Difusión síncrona

A diferencia de otros controladores, el controlador Mercure difunde los eventos inmediatamente en lugar de ponerlos en cola, por lo que no requiere un trabajador de la cola. Publicar una actualización es rápido, ya que el hub la envía a los suscriptores de forma asíncrona. Si prefiere difundir los eventos usando su [cola](#broadcast-queue), establezca la variable de entorno `MERCURE_ASYNC` a `true`:

```ini
MERCURE_ASYNC=true
```

Como los trabajadores de la cola publican actualizaciones a través de HTTP, `MERCURE_ASYNC` requiere la variable de entorno `MERCURE_URL`. Cuando use el hub integrado de FrankenPHP, establezca esta variable a la URL del hub, [como se describe arriba](#mercure-frankenphp).

<a name="client-side-installation"></a>
## Instalación del lado del cliente

<a name="client-reverb"></a>
### Reverb

[Laravel Echo](https://github.com/laravel/echo) es una biblioteca de JavaScript que facilita la suscripción a canales y la escucha de eventos difundidos por su controlador de difusión del lado del servidor.

Cuando instala Laravel Reverb mediante el comando de Artisan `install:broadcasting`, el scaffolding y la configuración de Reverb y Echo se inyectan automáticamente en su aplicación. Sin embargo, si desea configurar Laravel Echo manualmente, puede hacerlo siguiendo las instrucciones siguientes.

<a name="reverb-client-manual-installation"></a>
#### Instalación manual

Para configurar manualmente Laravel Echo para el frontend de su aplicación, primero instale el paquete `pusher-js`, ya que Reverb utiliza el protocolo de Pusher para las suscripciones, los canales y los mensajes de WebSocket:

```shell
npm install --save-dev laravel-echo pusher-js
```

Una vez instalado Echo, estará listo para crear una instancia nueva de Echo en el JavaScript de su aplicación. Un buen lugar para hacerlo es al final del archivo `resources/js/app.js` incluido con el framework de Laravel:

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'reverb',
    key: import.meta.env.VITE_REVERB_APP_KEY,
    wsHost: import.meta.env.VITE_REVERB_HOST,
    wsPort: import.meta.env.VITE_REVERB_PORT ?? 80,
    wssPort: import.meta.env.VITE_REVERB_PORT ?? 443,
    forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    enabledTransports: ['ws', 'wss'],
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "reverb",
    // key: import.meta.env.VITE_REVERB_APP_KEY,
    // wsHost: import.meta.env.VITE_REVERB_HOST,
    // wsPort: import.meta.env.VITE_REVERB_PORT,
    // wssPort: import.meta.env.VITE_REVERB_PORT,
    // forceTLS: (import.meta.env.VITE_REVERB_SCHEME ?? 'https') === 'https',
    // enabledTransports: ['ws', 'wss'],
});
```

A continuación, debe compilar los recursos de su aplicación:

```shell
npm run build
```

> [!WARNING]
> El difusor `reverb` de Laravel Echo requiere laravel-echo v1.16.0+.

<a name="client-pusher-channels"></a>
### Pusher Channels

[Laravel Echo](https://github.com/laravel/echo) es una biblioteca de JavaScript que facilita la suscripción a canales y la escucha de eventos difundidos por su controlador de difusión del lado del servidor.

Cuando instala la compatibilidad con la difusión mediante el comando de Artisan `install:broadcasting --pusher`, el código base y la configuración de Pusher y Echo se inyectan automáticamente en su aplicación. Sin embargo, si desea configurar Laravel Echo manualmente, puede hacerlo siguiendo las instrucciones siguientes.

<a name="pusher-client-manual-installation"></a>
#### Instalación manual

Para configurar manualmente Laravel Echo para el frontend de su aplicación, primero instale los paquetes `laravel-echo` y `pusher-js`, que utilizan el protocolo de Pusher para las suscripciones, los canales y los mensajes de WebSocket:

```shell
npm install --save-dev laravel-echo pusher-js
```

Una vez instalado Echo, estará listo para crear una instancia nueva de Echo en el archivo `resources/js/app.js` de su aplicación:

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'pusher',
    key: import.meta.env.VITE_PUSHER_APP_KEY,
    cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    forceTLS: true
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "pusher",
    // key: import.meta.env.VITE_PUSHER_APP_KEY,
    // cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    // forceTLS: true,
    // wsHost: import.meta.env.VITE_PUSHER_HOST,
    // wsPort: import.meta.env.VITE_PUSHER_PORT,
    // wssPort: import.meta.env.VITE_PUSHER_PORT,
    // enabledTransports: ["ws", "wss"],
});
```

A continuación, debe definir los valores apropiados para las variables de entorno de Pusher en el archivo `.env` de su aplicación. Si estas variables aún no existen en su archivo `.env`, debe agregarlas:

```ini
PUSHER_APP_ID="your-pusher-app-id"
PUSHER_APP_KEY="your-pusher-key"
PUSHER_APP_SECRET="your-pusher-secret"
PUSHER_HOST=
PUSHER_PORT=443
PUSHER_SCHEME="https"
PUSHER_APP_CLUSTER="mt1"

VITE_APP_NAME="${APP_NAME}"
VITE_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
VITE_PUSHER_HOST="${PUSHER_HOST}"
VITE_PUSHER_PORT="${PUSHER_PORT}"
VITE_PUSHER_SCHEME="${PUSHER_SCHEME}"
VITE_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"
```

Una vez que haya ajustado la configuración de Echo según las necesidades de su aplicación, puede compilar los recursos de su aplicación:

```shell
npm run build
```

> [!NOTE]
> Para obtener más información sobre cómo compilar los recursos JavaScript de su aplicación, consulte la documentación sobre [Vite](/docs/{{version}}/vite).

<a name="using-an-existing-client-instance"></a>
#### Uso de una instancia de cliente existente

Si ya tiene una instancia de cliente de Pusher Channels preconfigurada que desea que Echo utilice, puede pasarla a Echo mediante la opción de configuración `client`:

```js
import Echo from 'laravel-echo';
import Pusher from 'pusher-js';

const options = {
    broadcaster: 'pusher',
    key: import.meta.env.VITE_PUSHER_APP_KEY
}

window.Echo = new Echo({
    ...options,
    client: new Pusher(options.key, options)
});
```

<a name="client-ably"></a>
### Ably

> [!NOTE]
> La documentación siguiente explica cómo utilizar Ably en modo de "compatibilidad con Pusher". Sin embargo, el equipo de Ably recomienda y mantiene un difusor y un cliente de Echo capaz de aprovechar las capacidades únicas que ofrece Ably. Para obtener más información sobre el uso de los controladores mantenidos por Ably, consulte [la documentación del difusor de Laravel de Ably](https://github.com/ably/laravel-broadcaster).

[Laravel Echo](https://github.com/laravel/echo) es una biblioteca de JavaScript que facilita la suscripción a canales y la escucha de eventos difundidos por su controlador de difusión del lado del servidor.

Cuando instala la compatibilidad con la difusión mediante el comando de Artisan `install:broadcasting --ably`, el código base y la configuración de Ably y Echo se inyectan automáticamente en su aplicación. Sin embargo, si desea configurar Laravel Echo manualmente, puede hacerlo siguiendo las instrucciones siguientes.

<a name="ably-client-manual-installation"></a>
#### Instalación manual

Para configurar manualmente Laravel Echo para el frontend de su aplicación, primero instale los paquetes `laravel-echo` y `pusher-js`, que utilizan el protocolo de Pusher para las suscripciones, los canales y los mensajes de WebSocket:

```shell
npm install --save-dev laravel-echo pusher-js
```

**Antes de continuar, debe habilitar la compatibilidad con el protocolo de Pusher en los ajustes de su aplicación de Ably. Puede habilitar esta funcionalidad en la sección "Protocol Adapter Settings" del panel de ajustes de su aplicación de Ably.**

Una vez instalado Echo, estará listo para crear una instancia nueva de Echo en el archivo `resources/js/app.js` de su aplicación:

```js tab=JavaScript
import Echo from 'laravel-echo';

import Pusher from 'pusher-js';
window.Pusher = Pusher;

window.Echo = new Echo({
    broadcaster: 'pusher',
    key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    wsHost: 'realtime-pusher.ably.io',
    wsPort: 443,
    disableStats: true,
    encrypted: true,
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "ably",
    // key: import.meta.env.VITE_ABLY_PUBLIC_KEY,
    // wsHost: "realtime-pusher.ably.io",
    // wsPort: 443,
    // disableStats: true,
    // encrypted: true,
});
```

Es posible que haya notado que nuestra configuración de Echo para Ably hace referencia a una variable de entorno `VITE_ABLY_PUBLIC_KEY`. El valor de esta variable debe ser su clave pública de Ably. Su clave pública es la parte de su clave de Ably que aparece antes del carácter `:`.

Una vez que haya ajustado la configuración de Echo según sus necesidades, puede compilar los recursos de su aplicación:

```shell
npm run dev
```

> [!NOTE]
> Para obtener más información sobre cómo compilar los recursos JavaScript de su aplicación, consulte la documentación sobre [Vite](/docs/{{version}}/vite).

<a name="client-mercure"></a>
### Mercure

Para usar Mercure con Laravel Echo, instale el paquete `laravel-echo`:

```shell
npm install --save-dev laravel-echo
```

A continuación, cree una instancia de Echo con el difusor `mercure`. La opción `host` tiene como valor predeterminado `/.well-known/mercure` en el origen actual:

```js tab=JavaScript
import Echo from 'laravel-echo';

window.Echo = new Echo({
    broadcaster: 'mercure',
    host: import.meta.env.VITE_MERCURE_HUB_URL,
});
```

```js tab=React
import { configureEcho } from "@laravel/echo-react";

configureEcho({
    broadcaster: "mercure",
});
```

```js tab=Vue
import { configureEcho } from "@laravel/echo-vue";

configureEcho({
    broadcaster: "mercure",
});
```

```js tab=Svelte
import { configureEcho } from "@laravel/echo-svelte";

configureEcho({
    broadcaster: "mercure",
});
```

Defina la URL del hub en el archivo `.env`:

```ini
VITE_MERCURE_HUB_URL="${MERCURE_PUBLIC_URL}"
```

<a name="concept-overview"></a>
## Resumen de conceptos

La difusión de eventos de Laravel le permite difundir sus eventos de Laravel del lado del servidor a su aplicación de JavaScript del lado del cliente mediante un enfoque basado en controladores. Actualmente, Laravel incluye los controladores [Laravel Reverb](https://reverb.laravel.com), [Pusher Channels](https://pusher.com/channels), [Ably](https://ably.com) y [Mercure](https://mercure.rocks). Los eventos pueden consumirse fácilmente del lado del cliente con el paquete de JavaScript [Laravel Echo](#client-side-installation).

Los eventos se difunden a través de "canales", que pueden definirse como públicos o privados. Cualquier visitante de su aplicación puede suscribirse a un canal público sin ninguna autenticación ni autorización; sin embargo, para suscribirse a un canal privado, un usuario debe estar autenticado y autorizado a escuchar en ese canal.

<a name="using-example-application"></a>
### Uso de una aplicación de ejemplo

Antes de profundizar en cada componente de la difusión de eventos, veamos un resumen general usando una tienda de comercio electrónico como ejemplo.

En nuestra aplicación, supongamos que tenemos una página que permite a los usuarios ver el estado del envío de sus pedidos. Supongamos también que se dispara un evento `OrderShipmentStatusUpdated` cuando la aplicación procesa una actualización del estado del envío:

```php
use App\Events\OrderShipmentStatusUpdated;

OrderShipmentStatusUpdated::dispatch($order);
```

<a name="the-shouldbroadcast-interface"></a>
#### La interfaz `ShouldBroadcast`

Cuando un usuario está viendo uno de sus pedidos, no queremos que tenga que actualizar la página para ver las actualizaciones de estado. En su lugar, queremos difundir las actualizaciones a la aplicación a medida que se crean. Para ello, debemos marcar el evento `OrderShipmentStatusUpdated` con la interfaz `ShouldBroadcast`. Esto indicará a Laravel que difunda el evento cuando se dispare:

```php
<?php

namespace App\Events;

use App\Models\Order;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class OrderShipmentStatusUpdated implements ShouldBroadcast
{
    /**
     * The order instance.
     *
     * @var \App\Models\Order
     */
    public $order;
}
```

La interfaz `ShouldBroadcast` requiere que nuestro evento defina un método `broadcastOn`. Este método es responsable de devolver los canales en los que el evento debe difundirse. En las clases de evento generadas ya se define un esqueleto vacío de este método, así que solo tenemos que completar sus detalles. Solo queremos que el creador del pedido pueda ver las actualizaciones de estado, así que difundiremos el evento en un canal privado vinculado al pedido:

```php
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channel the event should broadcast on.
 */
public function broadcastOn(): Channel
{
    return new PrivateChannel('orders.'.$this->order->id);
}
```

Si desea que el evento se difunda en varios canales, puede devolver en su lugar un `array`:

```php
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new PrivateChannel('orders.'.$this->order->id),
        // ...
    ];
}
```

<a name="example-application-authorizing-channels"></a>
#### Autorización de canales

Recuerde que los usuarios deben estar autorizados a escuchar en los canales privados. Podemos definir nuestras reglas de autorización de canales en el archivo `routes/channels.php` de nuestra aplicación. En este ejemplo, debemos verificar que cualquier usuario que intente escuchar en el canal privado `orders.1` sea realmente el creador del pedido:

```php
use App\Models\Order;
use App\Models\User;

Broadcast::channel('orders.{orderId}', function (User $user, int $orderId) {
    return $user->id === Order::findOrNew($orderId)->user_id;
});
```

El método `channel` acepta dos argumentos: el nombre del canal y una devolución de llamada que devuelve `true` o `false` para indicar si el usuario está autorizado a escuchar en el canal.

Todas las devoluciones de llamada de autorización reciben al usuario autenticado actualmente como primer argumento y cualquier parámetro comodín adicional como argumentos siguientes. En este ejemplo, utilizamos el marcador de posición `{orderId}` para indicar que la parte "ID" del nombre del canal es un comodín.

<a name="listening-for-event-broadcasts"></a>
#### Escuchar difusiones de eventos

A continuación, solo queda escuchar el evento en nuestra aplicación de JavaScript. Podemos hacerlo con [Laravel Echo](#client-side-installation). Los hooks integrados de React, Vue y Svelte de Laravel Echo facilitan empezar, y, de forma predeterminada, todas las propiedades públicas del evento se incluirán en el evento difundido:

```js tab=React
import { useEcho } from "@laravel/echo-react";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

<a name="defining-broadcast-events"></a>
## Definición de eventos de difusión

Para informar a Laravel de que un evento determinado debe difundirse, debe implementar la interfaz `Illuminate\Contracts\Broadcasting\ShouldBroadcast` en la clase del evento. Esta interfaz ya se importa en todas las clases de evento generadas por el framework, para que pueda agregarla fácilmente a cualquiera de sus eventos.

La interfaz `ShouldBroadcast` requiere que implemente un único método: `broadcastOn`. El método `broadcastOn` debe devolver un canal o un arreglo de canales en los que el evento debe difundirse. Los canales deben ser instancias de `Channel`, `PrivateChannel` o `PresenceChannel`. Las instancias de `Channel` representan canales públicos a los que cualquier usuario puede suscribirse, mientras que `PrivateChannels` y `PresenceChannels` representan canales privados que requieren [autorización de canal](#authorizing-channels):

```php
<?php

namespace App\Events;

use App\Models\User;
use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class ServerCreated implements ShouldBroadcast
{
    use SerializesModels;

    /**
     * Crear una nueva instancia de evento
     */
    public function __construct(
        public User $user,
    ) {}

    /**
     * Obtener los canales en los que se debe difundir el evento
     *
     * @return array<int, \Illuminate\Broadcasting\Channel>
     */
    public function broadcastOn(): array
    {
        return [
            new PrivateChannel('user.'.$this->user->id),
        ];
    }
}
```

Después de implementar la interfaz `ShouldBroadcast`, solo necesita [disparar el evento](/docs/{{version}}/events) como lo haría normalmente. Una vez disparado el evento, un [trabajo en cola](/docs/{{version}}/queues) difundirá automáticamente el evento usando el controlador de difusión especificado.

<a name="broadcast-name"></a>
### Nombre de difusión

De forma predeterminada, Laravel difundirá el evento usando el nombre de la clase del evento. Sin embargo, puede personalizar el nombre de difusión definiendo un método `broadcastAs` en el evento:

```php
/**
 * The event's broadcast name.
 */
public function broadcastAs(): string
{
    return 'server.created';
}
```

Si personaliza el nombre de difusión con el método `broadcastAs`, debe asegurarse de registrar su escuchador con un carácter `.` inicial. Esto indicará a Echo que no anteponga el espacio de nombres de la aplicación al evento:

```js
.listen('.server.created', function (e) {
    // ...
});
```

<a name="broadcast-data"></a>
### Datos de difusión

Cuando se difunde un evento, todas sus propiedades `public` se serializan automáticamente y se difunden como la carga útil del evento, lo que le permite acceder a cualquiera de sus datos públicos desde su aplicación de JavaScript. Así, por ejemplo, si su evento tiene una única propiedad pública `$user` que contiene un modelo de Eloquent, la carga útil difundida del evento sería:

```json
{
    "user": {
        "id": 1,
        "name": "Patrick Stewart"
        ...
    }
}
```

Sin embargo, si desea tener un control más preciso sobre su carga útil de difusión, puede agregar un método `broadcastWith` a su evento. Este método debe devolver el arreglo de datos que desea difundir como carga útil del evento:

```php
/**
 * Get the data to broadcast.
 *
 * @return array<string, mixed>
 */
public function broadcastWith(): array
{
    return ['id' => $this->user->id];
}
```

<a name="broadcast-queue"></a>
### Cola de difusión

De forma predeterminada, cada evento de difusión se coloca en la cola predeterminada de la conexión de cola predeterminada especificada en su archivo de configuración `queue.php`. Puede personalizar la conexión y el nombre de cola utilizados por el difusor usando los atributos `Connection` y `Queue` en la clase de su evento:

```php
use Illuminate\Queue\Attributes\Connection;
use Illuminate\Queue\Attributes\Queue;

#[Connection('redis')]
#[Queue('default')]
class ServerCreated implements ShouldBroadcast
{
    // ...
}
```

Alternativamente, puede personalizar el nombre de la cola definiendo un método `broadcastQueue` en su evento:

```php
/**
 * El nombre de la cola en la que se debe colocar el trabajo de difusión
 */
public function broadcastQueue(): string
{
    return 'default';
}
```

Si desea que todos sus eventos de difusión usen la misma cola sin personalizar cada clase de evento, puede [dirigir el contrato `ShouldBroadcast` a una cola](/docs/{{version}}/queues#queue-routing) en su lugar.

Si desea difundir su evento usando la cola `sync` en lugar del controlador de cola predeterminado, puede implementar la interfaz `ShouldBroadcastNow` en lugar de `ShouldBroadcast`:

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcastNow;

class OrderShipmentStatusUpdated implements ShouldBroadcastNow
{
    // ...
}
```

<a name="broadcast-conditions"></a>
### Condiciones de difusión

A veces desea difundir su evento solo si una condición determinada es verdadera. Puede definir estas condiciones agregando un método `broadcastWhen` a la clase de su evento:

```php
/**
 * Determine if this event should broadcast.
 */
public function broadcastWhen(): bool
{
    return $this->order->value > 100;
}
```

<a name="broadcasting-and-database-transactions"></a>
#### Difusión y transacciones de base de datos

Cuando los eventos de difusión se despachan dentro de transacciones de base de datos, la cola puede procesarlos antes de que se confirme la transacción de base de datos. Cuando esto ocurre, es posible que las actualizaciones que haya realizado en modelos o registros de la base de datos durante la transacción de base de datos aún no se reflejen en la base de datos. Además, es posible que los modelos o registros de base de datos creados dentro de la transacción no existan en la base de datos. Si su evento depende de estos modelos, pueden producirse errores inesperados cuando se procese el trabajo que difunde el evento.

Si la opción de configuración `after_commit` de su conexión de cola está establecida en `false`, aun así puede indicar que un evento de difusión determinado debe despacharse después de que se confirmen todas las transacciones de base de datos abiertas implementando la interfaz `ShouldDispatchAfterCommit` en la clase del evento:

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Queue\SerializesModels;

class ServerCreated implements ShouldBroadcast, ShouldDispatchAfterCommit
{
    use SerializesModels;
}
```

> [!NOTE]
> Para obtener más información sobre cómo resolver estos problemas, revise la documentación sobre [trabajos en cola y transacciones de base de datos](/docs/{{version}}/queues#jobs-and-database-transactions).

<a name="authorizing-channels"></a>
## Autorización de canales

Los canales privados requieren que autorice que el usuario autenticado actualmente pueda escuchar en el canal. Esto se logra haciendo una solicitud HTTP a su aplicación de Laravel con el nombre del canal y permitiendo que su aplicación determine si el usuario puede escuchar en ese canal. Cuando usa [Laravel Echo](#client-side-installation), la solicitud HTTP para autorizar suscripciones a canales privados se realizará automáticamente.

Cuando se instala la difusión, Laravel intenta registrar automáticamente la ruta `/broadcasting/auth` para gestionar las solicitudes de autorización. Si Laravel no logra registrar estas rutas automáticamente, puede registrarlas manualmente en el archivo `/bootstrap/app.php` de su aplicación:

```php
->withRouting(
    web: __DIR__.'/../routes/web.php',
    channels: __DIR__.'/../routes/channels.php',
    health: '/up',
)
```

<a name="defining-authorization-callbacks"></a>
### Definición de devoluciones de llamada de autorización

A continuación, debemos definir la lógica que determinará si el usuario autenticado actualmente puede escuchar en un canal determinado. Esto se realiza en el archivo `routes/channels.php` creado por el comando de Artisan `install:broadcasting`. En este archivo, puede usar el método `Broadcast::channel` para registrar devoluciones de llamada de autorización de canales:

```php
use App\Models\User;

Broadcast::channel('orders.{orderId}', function (User $user, int $orderId) {
    return $user->id === Order::findOrNew($orderId)->user_id;
});
```

El método `channel` acepta dos argumentos: el nombre del canal y una devolución de llamada que devuelve `true` o `false` para indicar si el usuario está autorizado a escuchar en el canal.

Todas las devoluciones de llamada de autorización reciben al usuario autenticado actualmente como primer argumento y cualquier parámetro comodín adicional como argumentos siguientes. En este ejemplo, utilizamos el marcador de posición `{orderId}` para indicar que la parte "ID" del nombre del canal es un comodín.

Puede ver una lista de las devoluciones de llamada de autorización de difusión de su aplicación con el comando de Artisan `channel:list`:

```shell
php artisan channel:list
```

<a name="authorization-callback-model-binding"></a>
#### Enlace de modelos en devoluciones de llamada de autorización

Al igual que las rutas HTTP, las rutas de canales también pueden aprovechar el [enlace de modelos de ruta](/docs/{{version}}/routing#route-model-binding) implícito y explícito. Por ejemplo, en lugar de recibir una cadena o un ID numérico del pedido, puede solicitar una instancia real del modelo `Order`:

```php
use App\Models\Order;
use App\Models\User;

Broadcast::channel('orders.{order}', function (User $user, Order $order) {
    return $user->id === $order->user_id;
});
```

> [!WARNING]
> A diferencia del enlace de modelos de rutas HTTP, el enlace de modelos de canales no admite el [alcance automático del enlace de modelos implícito](/docs/{{version}}/routing#implicit-model-binding-scoping). Sin embargo, rara vez supone un problema, ya que la mayoría de los canales pueden delimitarse según la clave primaria única de un único modelo.

<a name="authorization-callback-authentication"></a>
#### Autenticación en devoluciones de llamada de autorización

Los canales de difusión privados y de presencia autentican al usuario actual mediante el guard de autenticación predeterminado de su aplicación. Si el usuario no está autenticado, la autorización del canal se deniega automáticamente y la devolución de llamada de autorización nunca se ejecuta. Sin embargo, si es necesario, puede asignar varios guard personalizados que deben autenticar la solicitud entrante:

```php
Broadcast::channel('channel', function () {
    // ...
}, ['guards' => ['web', 'admin']]);
```

<a name="defining-channel-classes"></a>
### Definición de clases de canal

Si su aplicación consume muchos canales distintos, su archivo `routes/channels.php` podría volverse voluminoso. Por lo tanto, en lugar de usar closures para autorizar canales, puede usar clases de canal. Para generar una clase de canal, use el comando de Artisan `make:channel`. Este comando colocará una clase de canal nueva en el directorio `App/Broadcasting`.

```shell
php artisan make:channel OrderChannel
```

A continuación, registre su canal en el archivo `routes/channels.php`:

```php
use App\Broadcasting\OrderChannel;

Broadcast::channel('orders.{order}', OrderChannel::class);
```

Por último, puede colocar la lógica de autorización de su canal en el método `join` de la clase de canal. Este método `join` contendrá la misma lógica que normalmente habría colocado en su clausura de autorización de canal. También puede aprovechar el enlace de modelos de canal:

```php
<?php

namespace App\Broadcasting;

use App\Models\Order;
use App\Models\User;

class OrderChannel
{
    /**
     * Crear una nueva instancia de canal
     */
    public function __construct() {}

    /**
     * Autenticar el acceso del usuario al canal
     */
    public function join(User $user, Order $order): array|bool
    {
        return $user->id === $order->user_id;
    }
}
```

> [!NOTE]
> Como muchas otras clases en Laravel, las clases de canal se resuelven automáticamente mediante el [contenedor de servicios](/docs/{{version}}/container). Así, puede declarar el tipo de cualquier dependencia que requiera su canal en su constructor.

<a name="broadcasting-events"></a>
## Difusión de eventos

Una vez que haya definido un evento y lo haya marcado con la interfaz `ShouldBroadcast`, solo necesita disparar el evento usando el método de despacho del evento. El despachador de eventos notará que el evento está marcado con la interfaz `ShouldBroadcast` y pondrá el evento en cola para su difusión:

```php
use App\Events\OrderShipmentStatusUpdated;

OrderShipmentStatusUpdated::dispatch($order);
```

<a name="only-to-others"></a>
### Solo a otros

Cuando crea una aplicación que utiliza la difusión de eventos, ocasionalmente puede necesitar difundir un evento a todos los suscriptores de un canal determinado excepto al usuario actual. Puede lograrlo usando la función auxiliar `broadcast` y el método `toOthers`:

```php
use App\Events\OrderShipmentStatusUpdated;

broadcast(new OrderShipmentStatusUpdated($update))->toOthers();
```

Para comprender mejor cuándo puede querer usar el método `toOthers`, imagine una aplicación de lista de tareas en la que un usuario puede crear una tarea nueva ingresando un nombre de tarea. Para crear una tarea, su aplicación podría realizar una solicitud a una URL `/task`, que difunde la creación de la tarea y devuelve una representación JSON de la tarea nueva. Cuando su aplicación de JavaScript recibe la respuesta del endpoint, puede insertar directamente la tarea nueva en su lista de tareas así:

```js
axios.post('/task', task)
    .then((response) => {
        this.tasks.push(response.data);
    });
```

Sin embargo, recuerde que también difundimos la creación de la tarea. Si su aplicación de JavaScript también está escuchando este evento para agregar tareas a la lista de tareas, tendrá tareas duplicadas en su lista: una del endpoint y otra de la difusión. Puede resolverlo usando el método `toOthers` para indicar al difusor que no difunda el evento al usuario actual.

> [!WARNING]
> Su evento debe usar el trait `Illuminate\Broadcasting\InteractsWithSockets` para poder llamar al método `toOthers`.

<a name="only-to-others-configuration"></a>
#### Configuración

Cuando inicializa una instancia de Laravel Echo, se asigna un ID de socket a la conexión. Si usa una instancia global de [Axios](https://github.com/axios/axios) para realizar solicitudes HTTP desde su aplicación de JavaScript, el ID de socket se adjuntará automáticamente a cada solicitud saliente como un encabezado `X-Socket-ID`. Entonces, cuando llame al método `toOthers`, Laravel extraerá el ID de socket del encabezado e indicará al difusor que no difunda a ninguna conexión con ese ID de socket.

Si no usa una instancia global de Axios, deberá configurar manualmente su aplicación de JavaScript para enviar el encabezado `X-Socket-ID` con todas las solicitudes salientes. Puede recuperar el ID de socket usando el método `Echo.socketId`:

```js
var socketId = Echo.socketId();
```

<a name="customizing-the-connection"></a>
### Personalización de la conexión

Si su aplicación interactúa con varias conexiones de difusión y desea difundir un evento usando un difusor distinto del predeterminado, puede especificar a qué conexión enviar un evento usando el método `via`:

```php
use App\Events\OrderShipmentStatusUpdated;

broadcast(new OrderShipmentStatusUpdated($update))->via('pusher');
```

Alternativamente, puede especificar la conexión de difusión del evento llamando al método `broadcastVia` dentro del constructor del evento. Sin embargo, antes de hacerlo, debe asegurarse de que la clase del evento use el trait `InteractsWithBroadcasting`:

```php
<?php

namespace App\Events;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\InteractsWithBroadcasting;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Broadcasting\PresenceChannel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Queue\SerializesModels;

class OrderShipmentStatusUpdated implements ShouldBroadcast
{
    use InteractsWithBroadcasting;

    /**
     * Crear una nueva instancia de evento
     */
    public function __construct()
    {
        $this->broadcastVia('pusher');
    }
}
```

<a name="anonymous-events"></a>
### Eventos anónimos

A veces, puede querer difundir un evento sencillo al frontend de su aplicación sin crear una clase de evento dedicada. Para facilitarlo, la fachada `Broadcast` le permite difundir "eventos anónimos":

```php
Broadcast::on('orders.'.$order->id)->send();
```

El ejemplo anterior difundirá el siguiente evento:

```json
{
    "event": "AnonymousEvent",
    "data": "[]",
    "channel": "orders.1"
}
```

Usando los métodos `as` y `with`, puede personalizar el nombre y los datos del evento:

```php
Broadcast::on('orders.'.$order->id)
    ->as('OrderPlaced')
    ->with($order)
    ->send();
```

El ejemplo anterior difundirá un evento como el siguiente:

```json
{
    "event": "OrderPlaced",
    "data": "{ id: 1, total: 100 }",
    "channel": "orders.1"
}
```

Si desea difundir el evento anónimo en un canal privado o de presencia, puede utilizar los métodos `private` y `presence`:

```php
Broadcast::private('orders.'.$order->id)->send();
Broadcast::presence('channels.'.$channel->id)->send();
```

Difundir un evento anónimo usando el método `send` despacha el evento a la [cola](/docs/{{version}}/queues) de su aplicación para su procesamiento. Sin embargo, si desea difundir el evento inmediatamente, puede usar el método `sendNow`:

```php
Broadcast::on('orders.'.$order->id)->sendNow();
```

Para difundir el evento a todos los suscriptores del canal excepto al usuario autenticado actualmente, puede invocar el método `toOthers`:

```php
Broadcast::on('orders.'.$order->id)
    ->toOthers()
    ->send();
```

<a name="rescuing-broadcasts"></a>
### Recuperación ante errores en las difusiones

Cuando el servidor de cola de su aplicación no está disponible o se produce un error en Laravel al difundir un evento, se lanza una excepción que normalmente hace que el usuario final vea un error de la aplicación. Como la difusión de eventos a menudo es secundaria respecto de la funcionalidad principal de su aplicación, puede evitar que estas excepciones interrumpan la experiencia del usuario implementando la interfaz `ShouldRescue` en sus eventos.

Los eventos que implementan la interfaz `ShouldRescue` utilizan automáticamente la [función auxiliar rescue](/docs/{{version}}/helpers#method-rescue) de Laravel durante los intentos de difusión. Esta función auxiliar captura cualquier excepción, la informa al controlador de excepciones de su aplicación para su registro y permite que la aplicación continúe ejecutándose normalmente sin interrumpir el flujo del usuario:

```php
<?php

namespace App\Events;

use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Contracts\Broadcasting\ShouldRescue;

class ServerCreated implements ShouldBroadcast, ShouldRescue
{
    // ...
}
```

<a name="receiving-broadcasts"></a>
## Recepción de difusiones

<a name="listening-for-events"></a>
### Escuchar eventos

Una vez que haya [instalado e instanciado Laravel Echo](#client-side-installation), estará listo para empezar a escuchar los eventos que difunde su aplicación de Laravel. Primero, use el método `channel` para recuperar una instancia de un canal y luego llame al método `listen` para escuchar un evento especificado:

```js
Echo.channel(`orders.${this.order.id}`)
    .listen('OrderShipmentStatusUpdated', (e) => {
        console.log(e.order.name);
    });
```

Si desea escuchar eventos en un canal privado, use en su lugar el método `private`. Puede seguir encadenando llamadas al método `listen` para escuchar varios eventos en un solo canal:

```js
Echo.private(`orders.${this.order.id}`)
    .listen(/* ... */)
    .listen(/* ... */)
    .listen(/* ... */);
```

<a name="stop-listening-for-events"></a>
#### Detener la escucha de eventos

Si desea dejar de escuchar un evento determinado sin [salir del canal](#leaving-a-channel), puede usar el método `stopListening`:

```js
Echo.private(`orders.${this.order.id}`)
    .stopListening('OrderShipmentStatusUpdated');
```

<a name="leaving-a-channel"></a>
### Salir de un canal

Para salir de un canal, puede llamar al método `leaveChannel` en su instancia de Echo:

```js
Echo.leaveChannel(`orders.${this.order.id}`);
```

Si desea salir de un canal y también de sus canales privado y de presencia asociados, puede llamar al método `leave`:

```js
Echo.leave(`orders.${this.order.id}`);
```
<a name="namespaces"></a>
### Espacios de nombres

Es posible que haya notado en los ejemplos anteriores que no especificamos el espacio de nombres completo `App\Events` para las clases de evento. Esto se debe a que Echo supondrá automáticamente que los eventos se encuentran en el espacio de nombres `App\Events`. Sin embargo, puede configurar el espacio de nombres raíz al instanciar Echo pasando una opción de configuración `namespace`:

```js
window.Echo = new Echo({
    broadcaster: 'pusher',
    // ...
    namespace: 'App.Other.Namespace'
});
```

Alternativamente, puede prefijar las clases de evento con un `.` al suscribirse a ellas con Echo. Esto le permitirá especificar siempre el nombre completo de la clase:

```js
Echo.channel('orders')
    .listen('.Namespace\\Event\\Class', (e) => {
        // ...
    });
```

<a name="using-react-or-vue"></a>
### Uso con React, Vue o Svelte

Laravel Echo incluye hooks de React, Vue y Svelte que facilitan escuchar eventos. Para empezar, invoque el hook `useEcho`, que se utiliza para escuchar eventos privados. El hook `useEcho` saldrá automáticamente de los canales cuando se desmonte el componente consumidor:

```js tab=React
import { useEcho } from "@laravel/echo-react";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);
</script>
```

Puede escuchar varios eventos proporcionando un arreglo de eventos a `useEcho`:

```js
useEcho(
    `orders.${orderId}`,
    ["OrderShipmentStatusUpdated", "OrderShipped"],
    (e) => {
        console.log(e.order);
    },
);
```

También puede especificar la forma de los datos de la carga útil del evento difundido, lo que proporciona mayor seguridad de tipos y comodidad al editar:

```ts
type OrderData = {
    order: {
        id: number;
        user: {
            id: number;
            name: string;
        };
        created_at: string;
    };
};

useEcho<OrderData>(`orders.${orderId}`, "OrderShipmentStatusUpdated", (e) => {
    console.log(e.order.id);
    console.log(e.order.user.id);
});
```

El hook `useEcho` abandonará automáticamente los canales cuando se desmonte el componente consumidor; sin embargo, puede utilizar las funciones devueltas para detener/iniciar manualmente la escucha en canales mediante programación cuando sea necesario:

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Dejar de escuchar sin salir del canal
stopListening();

// Comenzar a escuchar de nuevo
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Dejar de escuchar sin salir del canal
stopListening();

// Comenzar a escuchar de nuevo
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { leaveChannel, leave, stopListening, listen } = useEcho(
    `orders.${orderId}`,
    "OrderShipmentStatusUpdated",
    (e) => {
        console.log(e.order);
    },
);

// Dejar de escuchar sin salir del canal
stopListening();

// Comenzar a escuchar de nuevo
listen();

// Leave channel...
leaveChannel();

// Leave a channel and also its associated private and presence channels...
leave();
</script>
```

<a name="react-vue-connecting-to-public-channels"></a>
#### Conexión a canales públicos

Para conectarse a un canal público, puede usar el hook `useEchoPublic`:

```js tab=React
import { useEchoPublic } from "@laravel/echo-react";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoPublic } from "@laravel/echo-vue";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoPublic } from "@laravel/echo-svelte";

useEchoPublic("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

<a name="react-vue-connecting-to-presence-channels"></a>
#### Conexión a canales de presencia

Para conectarse a un canal de presencia, puede usar el hook `useEchoPresence`:

```js tab=React
import { useEchoPresence } from "@laravel/echo-react";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoPresence } from "@laravel/echo-vue";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoPresence } from "@laravel/echo-svelte";

useEchoPresence("posts", "PostPublished", (e) => {
    console.log(e.post);
});
</script>
```

<a name="react-vue-connection-status"></a>
#### Estado de la conexión

Puede recuperar el estado actual de la conexión WebSocket usando el hook `useConnectionStatus`, que proporciona un estado reactivo que se actualiza automáticamente cuando cambia el estado de la conexión:

```js tab=React
import { useConnectionStatus } from "@laravel/echo-react";

function ConnectionIndicator() {
    const status = useConnectionStatus();

    return <div>Connection: {status}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useConnectionStatus } from "@laravel/echo-vue";

const status = useConnectionStatus();
</script>

<template>
    <div>Connection: {{ status }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useConnectionStatus } from "@laravel/echo-svelte";

const status = useConnectionStatus();
</script>

<div>Connection: {status()}</div>
```

Los valores de estado posibles son:

<div class="content-list" markdown="1">

- `connected` - Conectado correctamente al servidor WebSocket.
- `connecting` - Intento inicial de conexión en curso.
- `reconnecting` - Intentando reconectarse después de una desconexión.
- `disconnected` - No conectado y sin intentar reconectarse.
- `failed` - La conexión falló y no reintentará.

</div>

<a name="react-vue-socket-id"></a>
#### ID de socket

Puede recuperar el ID de socket WebSocket actual usando el hook `useSocketId`, que proporciona un valor reactivo que se actualiza automáticamente cuando la conexión se reconecta con un ID de socket nuevo:

```js tab=React
import { useSocketId } from "@laravel/echo-react";

function SocketIndicator() {
    const socketId = useSocketId();

    return <div>Socket ID: {socketId}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useSocketId } from "@laravel/echo-vue";

const socketId = useSocketId();
</script>

<template>
    <div>Socket ID: {{ socketId }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useSocketId } from "@laravel/echo-svelte";

const socketId = useSocketId();
</script>

<div>Socket ID: {socketId()}</div>
```

<a name="presence-channels"></a>
## Canales de presencia

Los canales de presencia se basan en la seguridad de los canales privados y, además, exponen la funcionalidad adicional de conocer quién está suscrito al canal. Esto facilita crear funcionalidades colaborativas potentes en la aplicación, como notificar a los usuarios cuando otro usuario está viendo la misma página o enumerar los ocupantes de una sala de chat.

<a name="authorizing-presence-channels"></a>
### Autorización de canales de presencia

Todos los canales de presencia son también canales privados; por lo tanto, los usuarios deben estar [autorizados a acceder a ellos](#authorizing-channels). Sin embargo, al definir devoluciones de llamada de autorización para canales de presencia, no devolverá `true` si el usuario está autorizado a unirse al canal. En su lugar, debe devolver un arreglo de datos sobre el usuario.

Los datos devueltos por la devolución de llamada de autorización estarán disponibles para los escuchadores de eventos del canal de presencia en su aplicación de JavaScript. Si el usuario no está autorizado a unirse al canal de presencia, debe devolver `false` o `null`:

```php
use App\Models\User;

Broadcast::channel('chat.{roomId}', function (User $user, int $roomId) {
    if ($user->canJoinRoom($roomId)) {
        return ['id' => $user->id, 'name' => $user->name];
    }
});
```

<a name="joining-presence-channels"></a>
### Unirse a canales de presencia

Para unirse a un canal de presencia, puede usar el método `join` de Echo. El método `join` devolverá una implementación `PresenceChannel` que, además de exponer el método `listen`, le permite suscribirse a los eventos `here`, `joining` y `leaving`.

```js
Echo.join(`chat.${roomId}`)
    .here((users) => {
        // ...
    })
    .joining((user) => {
        console.log(user.name);
    })
    .leaving((user) => {
        console.log(user.name);
    })
    .error((error) => {
        console.error(error);
    });
```

La devolución de llamada `here` se ejecutará inmediatamente, una vez que el canal se haya unido correctamente, y recibirá un arreglo que contiene la información de todos los demás usuarios suscritos actualmente al canal. El método `joining` se ejecutará cuando un usuario nuevo se una a un canal, mientras que el método `leaving` se ejecutará cuando un usuario abandone el canal. El método `error` se ejecutará cuando el endpoint de autenticación devuelva un código de estado HTTP distinto de 200 o si hay un problema al analizar el JSON devuelto.

<a name="broadcasting-to-presence-channels"></a>
### Difusión a canales de presencia

Los canales de presencia pueden recibir eventos igual que los canales públicos o privados. Usando el ejemplo de una sala de chat, es posible que deseemos difundir eventos `NewMessage` al canal de presencia de la sala. Para hacerlo, devolveremos una instancia de `PresenceChannel` desde el método `broadcastOn` del evento:

```php
/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new PresenceChannel('chat.'.$this->message->room_id),
    ];
}
```

Como ocurre con otros eventos, puede usar la función auxiliar `broadcast` y el método `toOthers` para excluir al usuario actual de recibir la difusión:

```php
broadcast(new NewMessage($message));

broadcast(new NewMessage($message))->toOthers();
```

Como es típico en otros tipos de eventos, puede escuchar los eventos enviados a canales de presencia usando el método `listen` de Echo:

```js
Echo.join(`chat.${roomId}`)
    .here(/* ... */)
    .joining(/* ... */)
    .leaving(/* ... */)
    .listen('NewMessage', (e) => {
        // ...
    });
```

<a name="encrypted-private-channels"></a>
## Canales privados cifrados

Los canales privados garantizan que solo los usuarios autorizados pueden escuchar en un canal. Sin embargo, los datos del evento en sí siguen pasando por su servicio de difusión en texto plano. Cuando usa Pusher Channels o Mercure, puede utilizar canales privados cifrados de extremo a extremo para que solo su aplicación y sus clientes autorizados puedan leer los datos del evento.

Para empezar, configure una clave de cifrado para [Pusher Channels](#pusher-manual-installation) o [Mercure](#mercure-manual-installation). Después, devuelva una instancia de `EncryptedPrivateChannel` desde el método `broadcastOn` de su evento:

```php
use Illuminate\Broadcasting\EncryptedPrivateChannel;

/**
 * Get the channels the event should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(): array
{
    return [
        new EncryptedPrivateChannel('orders.'.$this->order->id),
    ];
}
```

Los canales privados cifrados se autorizan exactamente igual que los canales privados, así que una devolución de llamada de autorización `orders.{orderId}` en el archivo `routes/channels.php` de su aplicación también autorizará el canal cifrado `orders.1`.

En su aplicación de JavaScript, puede suscribirse al canal usando el método `encryptedPrivate` de Echo:

```js
Echo.encryptedPrivate(`orders.${orderId}`)
    .listen('OrderShipmentStatusUpdated', (e) => {
        console.log(e.order);
    });
```

Cuando usa Pusher Channels, la compilación predeterminada de `pusher-js` no incluye el código necesario para descifrar los mensajes. En su lugar, debe importar la compilación `with-encryption` al [configurar Echo](#pusher-client-manual-installation):

```js
import Pusher from 'pusher-js/with-encryption';
window.Pusher = Pusher;
```

<a name="model-broadcasting"></a>
## Difusión de modelos

> [!NOTE]
> Antes de leer la siguiente documentación sobre la difusión de modelos, le recomendamos familiarizarse con los conceptos generales de los servicios de difusión de modelos de Laravel, así como con la forma de crear y escuchar manualmente eventos difundidos.

Es común difundir eventos cuando sus [modelos de Eloquent](/docs/{{version}}/eloquent) se crean, actualizan o eliminan. Por supuesto, esto puede lograrse fácilmente definiendo manualmente [eventos personalizados para cambios de estado de modelos de Eloquent](/docs/{{version}}/eloquent#events) y marcando esos eventos con la interfaz `ShouldBroadcast`.

Sin embargo, si no usa estos eventos para ningún otro propósito en su aplicación, puede resultar engorroso crear clases de evento únicamente con el fin de difundirlas. Para remediarlo, Laravel le permite indicar que un modelo de Eloquent debe difundir automáticamente sus cambios de estado.

Para empezar, su modelo de Eloquent debe usar el trait `Illuminate\Database\Eloquent\BroadcastsEvents`. Además, el modelo debe definir un método `broadcastOn`, que devolverá un arreglo de canales en los que deben difundirse los eventos del modelo:

```php
<?php

namespace App\Models;

use Illuminate\Broadcasting\Channel;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Database\Eloquent\BroadcastsEvents;
use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Post extends Model
{
    use BroadcastsEvents, HasFactory;

    /**
     * Get the user that the post belongs to.
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    /**
     * Obtener los canales en los que se deben difundir los eventos del modelo
     *
     * @return array<int, \Illuminate\Broadcasting\Channel|\Illuminate\Database\Eloquent\Model>
     */
    public function broadcastOn(string $event): array
    {
        return [$this, $this->user];
    }
}
```

Una vez que su modelo incluye este trait y define sus canales de difusión, empezará a difundir automáticamente eventos cuando una instancia del modelo se cree, actualice, elimine, envíe a la papelera o restaure.

Además, es posible que haya notado que el método `broadcastOn` recibe un argumento de cadena `$event`. Este argumento contiene el tipo de evento que ha ocurrido en el modelo y tendrá un valor de `created`, `updated`, `deleted`, `trashed` o `restored`. Al inspeccionar el valor de esta variable, puede determinar a qué canales (si los hay) debe difundir el modelo para un evento determinado:

```php
/**
 * Get the channels that model events should broadcast on.
 *
 * @return array<string, array<int, \Illuminate\Broadcasting\Channel|\Illuminate\Database\Eloquent\Model>>
 */
public function broadcastOn(string $event): array
{
    return match ($event) {
        'deleted' => [],
        default => [$this, $this->user],
    };
}
```

<a name="customizing-model-broadcasting-event-creation"></a>
#### Personalización de la creación de eventos de difusión de modelos

Ocasionalmente, puede desear personalizar cómo Laravel crea el evento de difusión de modelo subyacente. Puede lograrlo definiendo un método `newBroadcastableEvent` en su modelo de Eloquent. Este método debe devolver una instancia de `Illuminate\Database\Eloquent\BroadcastableModelEventOccurred`:

```php
use Illuminate\Database\Eloquent\BroadcastableModelEventOccurred;

/**
 * Create a new broadcastable model event for the model.
 */
protected function newBroadcastableEvent(string $event): BroadcastableModelEventOccurred
{
    return (new BroadcastableModelEventOccurred(
        $this, $event
    ))->dontBroadcastToCurrentUser();
}
```

<a name="model-broadcasting-conventions"></a>
### Convenciones de difusión de modelos

<a name="model-broadcasting-channel-conventions"></a>
#### Convenciones de canales

Como puede haber notado, el método `broadcastOn` en el ejemplo de modelo anterior no devolvió instancias de `Channel`. En su lugar, se devolvieron directamente modelos de Eloquent. Si el método `broadcastOn` de su modelo devuelve una instancia de modelo de Eloquent (o está contenida en un arreglo devuelto por el método), Laravel instanciará automáticamente una instancia de canal privado para el modelo usando el nombre de la clase del modelo y el identificador de clave primaria del modelo como nombre del canal.

Así, un modelo `App\Models\User` con un `id` de `1` se convertiría en una instancia de `Illuminate\Broadcasting\PrivateChannel` con un nombre de `App.Models.User.1`. Por supuesto, además de devolver instancias de modelo de Eloquent desde el método `broadcastOn` de su modelo, puede devolver instancias completas de `Channel` para tener control total sobre los nombres de canal del modelo:

```php
use Illuminate\Broadcasting\PrivateChannel;

/**
 * Get the channels that model events should broadcast on.
 *
 * @return array<int, \Illuminate\Broadcasting\Channel>
 */
public function broadcastOn(string $event): array
{
    return [
        new PrivateChannel('user.'.$this->id)
    ];
}
```

Si planea devolver explícitamente una instancia de canal desde el método `broadcastOn` de su modelo, puede pasar una instancia de modelo de Eloquent al constructor del canal. Al hacerlo, Laravel utilizará las convenciones de canal de modelo analizadas arriba para convertir el modelo de Eloquent en una cadena de nombre de canal:

```php
return [new Channel($this->user)];
```

Si necesita determinar el nombre de canal de un modelo, puede llamar al método `broadcastChannel` en cualquier instancia de modelo. Por ejemplo, este método devuelve la cadena `App.Models.User.1` para un modelo `App\Models\User` con un `id` de `1`:

```php
$user->broadcastChannel();
```

<a name="model-broadcasting-event-conventions"></a>
#### Convenciones de eventos

Como los eventos difundidos de modelos no están asociados con un evento "real" dentro del directorio `App\Events` de su aplicación, se les asigna un nombre y una carga útil basados en convenciones. La convención de Laravel es difundir el evento usando el nombre de la clase del modelo (sin incluir el espacio de nombres) y el nombre del evento del modelo que activó la difusión.

Así, por ejemplo, una actualización del modelo `App\Models\Post` difundiría un evento a su aplicación del lado del cliente como `PostUpdated` con la siguiente carga útil:

```json
{
    "model": {
        "id": 1,
        "title": "My first post"
        ...
    },
    ...
    "socket": "someSocketId"
}
```

La eliminación del modelo `App\Models\User` difundiría un evento llamado `UserDeleted`.

Si lo desea, puede definir un nombre de difusión y una carga útil personalizados agregando un método `broadcastAs` y `broadcastWith` a su modelo. Estos métodos reciben el nombre del evento o la operación del modelo que está ocurriendo, lo que le permite personalizar el nombre y la carga útil del evento para cada operación del modelo. Si `null` es el valor devuelto por el método `broadcastAs`, Laravel utilizará las convenciones de nombre de eventos de difusión de modelos analizadas arriba al difundir el evento:

```php
/**
 * The model event's broadcast name.
 */
public function broadcastAs(string $event): string|null
{
    return match ($event) {
        'created' => 'post.created',
        default => null,
    };
}

/**
 * Obtener los datos que se deben difundir para el modelo
 *
 * @return array<string, mixed>
 */
public function broadcastWith(string $event): array
{
    return match ($event) {
        'created' => ['title' => $this->title],
        default => ['model' => $this],
    };
}
```

<a name="listening-for-model-broadcasts"></a>
### Escuchar difusiones de modelos

Una vez que haya agregado el trait `BroadcastsEvents` a su modelo y haya definido el método `broadcastOn` de su modelo, estará listo para empezar a escuchar los eventos de modelo difundidos dentro de su aplicación del lado del cliente. Antes de empezar, es posible que desee consultar la documentación completa sobre [cómo escuchar eventos](#listening-for-events).

Primero, use el método `private` para recuperar una instancia de un canal y luego llame al método `listen` para escuchar un evento especificado. Por lo general, el nombre del canal dado al método `private` debe corresponder a las [convenciones de difusión de modelos](#model-broadcasting-conventions) de Laravel.

Una vez que haya obtenido una instancia de canal, puede usar el método `listen` para escuchar un evento determinado. Como los eventos difundidos de modelos no están asociados con un evento "real" dentro del directorio `App\Events` de su aplicación, el [nombre del evento](#model-broadcasting-event-conventions) debe prefijarse con un `.` para indicar que no pertenece a un espacio de nombres determinado. Cada evento difundido de modelo tiene una propiedad `model` que contiene todas las propiedades difundibles del modelo:

```js
Echo.private(`App.Models.User.${this.user.id}`)
    .listen('.UserUpdated', (e) => {
        console.log(e.model);
    });
```

<a name="model-broadcasts-with-react-or-vue"></a>
#### Uso con React, Vue o Svelte

Si usa React, Vue o Svelte, puede usar el hook `useEchoModel` incluido en Laravel Echo para escuchar fácilmente difusiones de modelos:

```js tab=React
import { useEchoModel } from "@laravel/echo-react";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoModel } from "@laravel/echo-vue";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoModel } from "@laravel/echo-svelte";

useEchoModel("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model);
});
</script>
```

También puede especificar la forma de los datos de la carga útil del evento del modelo, lo que proporciona mayor seguridad de tipos y comodidad al editar:

```ts
type User = {
    id: number;
    name: string;
    email: string;
};

useEchoModel<User, "App.Models.User">("App.Models.User", userId, ["UserUpdated"], (e) => {
    console.log(e.model.id);
    console.log(e.model.name);
});
```

<a name="client-events"></a>
## Eventos del cliente

> [!NOTE]
> Cuando usa [Pusher Channels](https://pusher.com/channels), debe habilitar la opción "Client Events" en la sección "App Settings" de su [panel de la aplicación](https://dashboard.pusher.com/) para poder enviar eventos del cliente.

A veces puede desear difundir un evento a otros clientes conectados sin pasar en absoluto por su aplicación de Laravel. Esto puede ser especialmente útil para cosas como las notificaciones de "typing" (escribiendo), donde desea alertar a los usuarios de su aplicación de que otro usuario está escribiendo un mensaje en una pantalla determinada.

Para difundir eventos del cliente, puede usar el método `whisper` de Echo:

```js tab=JavaScript
Echo.private(`chat.${roomId}`)
    .whisper('typing', {
        name: this.user.name
    });
```

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().whisper('typing', { name: user.name });
</script>
```

Para escuchar eventos del cliente, puede usar el método `listenForWhisper`:

```js tab=JavaScript
Echo.private(`chat.${roomId}`)
    .listenForWhisper('typing', (e) => {
        console.log(e.name);
    });
```

```js tab=React
import { useEcho } from "@laravel/echo-react";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEcho } from "@laravel/echo-vue";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEcho } from "@laravel/echo-svelte";

const { channel } = useEcho(`chat.${roomId}`, ['update'], (e) => {
    console.log('Chat event received:', e);
});

channel().listenForWhisper('typing', (e) => {
    console.log(e.name);
});
</script>
```

<a name="notifications"></a>
## Notificaciones

Al combinar la difusión de eventos con las [notificaciones](/docs/{{version}}/notifications), su aplicación de JavaScript puede recibir notificaciones nuevas a medida que ocurren sin necesidad de actualizar la página. Antes de empezar, asegúrese de leer la documentación sobre el uso del [canal de notificaciones por difusión](/docs/{{version}}/notifications#broadcast-notifications).

Una vez que haya configurado una notificación para usar el canal de difusión, puede escuchar los eventos difundidos usando el método `notification` de Echo. Recuerde que el nombre del canal debe coincidir con el nombre de la clase de la entidad que recibe las notificaciones:

```js tab=JavaScript
Echo.private(`App.Models.User.${userId}`)
    .notification((notification) => {
        console.log(notification.type);
    });
```

```js tab=React
import { useEchoModel } from "@laravel/echo-react";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoModel } from "@laravel/echo-vue";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
</script>
```

```svelte tab=Svelte
<script>
import { useEchoModel } from "@laravel/echo-svelte";

const { channel } = useEchoModel('App.Models.User', userId);

channel().notification((notification) => {
    console.log(notification.type);
});
</script>
```

En este ejemplo, todas las notificaciones enviadas a instancias de `App\Models\User` mediante el canal `broadcast` las recibiría la devolución de llamada. Una devolución de llamada de autorización de canal para el canal `App.Models.User.{id}` se incluye en el archivo `routes/channels.php` de su aplicación.

<a name="stop-listening-for-notifications"></a>
#### Detener la escucha de notificaciones

Si desea dejar de escuchar notificaciones sin [salir del canal](#leaving-a-channel), puede usar el método `stopListeningForNotification`:

```js
const callback = (notification) => {
    console.log(notification.type);
}

// Start listening...
Echo.private(`App.Models.User.${userId}`)
    .notification(callback);

// Stop listening (callback must be the same)...
Echo.private(`App.Models.User.${userId}`)
    .stopListeningForNotification(callback);
```
