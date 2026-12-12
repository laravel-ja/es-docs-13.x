# Estructura de directorios

- [Introducción](#introduction)
- [El directorio raíz](#the-root-directory)
    - [El directorio `app`](#the-root-app-directory)
    - [El directorio `bootstrap`](#the-bootstrap-directory)
    - [El directorio `config`](#the-config-directory)
    - [El directorio `database`](#the-database-directory)
    - [El directorio `public`](#the-public-directory)
    - [El directorio `resources`](#the-resources-directory)
    - [El directorio `routes`](#the-routes-directory)
    - [El directorio `storage`](#the-storage-directory)
    - [El directorio `tests`](#the-tests-directory)
    - [El directorio `vendor`](#the-vendor-directory)
- [El directorio App](#the-app-directory)
    - [El directorio `Broadcasting`](#the-broadcasting-directory)
    - [El directorio `Console`](#the-console-directory)
    - [El directorio `Events`](#the-events-directory)
    - [El directorio `Exceptions`](#the-exceptions-directory)
    - [El directorio `Http`](#the-http-directory)
    - [El directorio `Jobs`](#the-jobs-directory)
    - [El directorio `Listeners`](#the-listeners-directory)
    - [El directorio `Mail`](#the-mail-directory)
    - [El directorio `Models`](#the-models-directory)
    - [El directorio `Notifications`](#the-notifications-directory)
    - [El directorio `Policies`](#the-policies-directory)
    - [El directorio `Providers`](#the-providers-directory)
    - [El directorio `Rules`](#the-rules-directory)

<a name="introduction"></a>
## Introducción

La estructura predeterminada de una aplicación de Laravel está pensada para ofrecer un excelente punto de partida tanto para aplicaciones grandes como pequeñas. No obstante, puedes organizar tu aplicación como prefieras. Laravel impone muy pocas restricciones sobre dónde puede estar ubicada una clase determinada, siempre que Composer pueda cargar automáticamente la clase.

<a name="the-root-directory"></a>
## El directorio raíz

<a name="the-root-app-directory"></a>
### El directorio App

El directorio `app` contiene el código principal de tu aplicación. Exploraremos este directorio con más detalle en breve; sin embargo, casi todas las clases de tu aplicación estarán en este directorio.

<a name="the-bootstrap-directory"></a>
### El directorio Bootstrap

El directorio `bootstrap` contiene el archivo `app.php`, que realiza el arranque del framework. Este directorio también alberga un directorio `cache` que contiene los archivos generados por el framework para la optimización del rendimiento, como los archivos de caché de rutas y de servicios.

<a name="the-config-directory"></a>
### El directorio de configuración

El directorio `config`, como su nombre indica, contiene todos los archivos de configuración de tu aplicación. Es una excelente idea leer todos estos archivos y familiarizarte con todas las opciones disponibles para ti.

<a name="the-database-directory"></a>
### El directorio de la base de datos

El directorio `database` contiene las migraciones de la base de datos, las fábricas de modelos y los seeders de tu aplicación. Si lo deseas, también puedes usar este directorio para guardar una base de datos SQLite.

<a name="the-public-directory"></a>
### El directorio público

El directorio `public` contiene el archivo `index.php`, que es el punto de entrada de todas las solicitudes que entran en tu aplicación y configura la carga automática. Este directorio también alberga tus recursos, como imágenes, JavaScript y CSS.

<a name="the-resources-directory"></a>
### El directorio de recursos

El directorio `resources` contiene tus [vistas](/docs/{{version}}/views) así como tus recursos sin procesar y sin compilar, como CSS o JavaScript.

<a name="the-routes-directory"></a>
### El directorio de rutas

El directorio `routes` contiene todas las definiciones de rutas de tu aplicación. De forma predeterminada, Laravel incluye dos archivos de rutas: `web.php` y `console.php`.

El archivo `web.php` contiene las rutas que Laravel incluye en el grupo de middleware `web`, el cual proporciona el estado de la sesión, la protección CSRF y el cifrado de cookies. Si tu aplicación no ofrece una API RESTful sin estado, es muy probable que todas tus rutas estén definidas en el archivo `web.php`.

El archivo `console.php` es donde puedes definir todos tus comandos de consola basados en closures. Cada closure está vinculada a una instancia de comando, lo que permite un enfoque sencillo para interactuar con los métodos de entrada y salida de cada comando. Aunque este archivo no define rutas HTTP, define puntos de entrada en tu aplicación basados en la consola (rutas). También puedes [programar](/docs/{{version}}/scheduling) tareas en el archivo `console.php`.

Opcionalmente, puedes instalar archivos de rutas adicionales para las rutas de API (`api.php`) y los canales de difusión (`channels.php`) mediante los comandos de Artisan `install:api` e `install:broadcasting`.

El archivo `api.php` contiene rutas que están pensadas para no mantener estado, por lo que se espera que las solicitudes que entran en la aplicación a través de estas rutas se autentiquen [mediante tokens](/docs/{{version}}/sanctum) y no tendrán acceso al estado de la sesión.

El archivo `channels.php` es donde puedes registrar todos los canales de [difusión de eventos](/docs/{{version}}/broadcasting) que tu aplicación admite.

<a name="the-storage-directory"></a>
### El directorio de almacenamiento

El directorio `storage` contiene tus registros, las plantillas de Blade compiladas, las sesiones basadas en archivos, las cachés de archivos y otros archivos generados por el framework. Este directorio se divide en los directorios `app`, `framework` y `logs`. El directorio `app` puede utilizarse para guardar cualquier archivo generado por tu aplicación. El directorio `framework` se utiliza para guardar los archivos y las cachés generados por el framework. Por último, el directorio `logs` contiene los archivos de registro de tu aplicación.

El directorio `storage/app/public` puede utilizarse para guardar archivos generados por los usuarios, como los avatares de perfil, que deben ser accesibles públicamente. Debes crear un enlace simbólico en `public/storage` que apunte a este directorio. Puedes crear el enlace mediante el comando de Artisan `php artisan storage:link`.

<a name="the-tests-directory"></a>
### El directorio de pruebas

El directorio `tests` contiene tus pruebas automatizadas. Se proporcionan de forma predeterminada pruebas unitarias y pruebas de funcionalidad de ejemplo con [Pest](https://pestphp.com) o [PHPUnit](https://phpunit.de/). Cada clase de prueba debe llevar el sufijo `Test`. Puedes ejecutar tus pruebas mediante los comandos `/vendor/bin/pest` o `/vendor/bin/phpunit`. O, si deseas una representación más detallada y atractiva de los resultados de tus pruebas, puedes ejecutarlas mediante el comando de Artisan `php artisan test`.

<a name="the-vendor-directory"></a>
### El directorio vendor

El directorio `vendor` contiene tus dependencias de [Composer](https://getcomposer.org).

<a name="the-app-directory"></a>
## El directorio App

La mayor parte de tu aplicación se encuentra en el directorio `app`. De forma predeterminada, este directorio tiene el espacio de nombres `App` y Composer lo carga automáticamente mediante el [estándar de carga automática PSR-4](https://www.php-fig.org/psr/psr-4/).

De forma predeterminada, el directorio `app` contiene los directorios `Http`, `Models` y `Providers`. Sin embargo, con el tiempo se generarán diversos directorios dentro del directorio app a medida que uses los comandos de Artisan `make` para generar clases. Por ejemplo, el directorio `app/Console` no existirá hasta que ejecutes el comando de Artisan `make:command` para generar una clase de comando.

Ambos directorios, `Console` e `Http`, se explican más adelante en sus respectivas secciones, pero piensa en los directorios `Console` e `Http` como una API hacia el núcleo de tu aplicación. El protocolo HTTP y la CLI son ambos mecanismos para interactuar con tu aplicación, pero en realidad no contienen lógica de aplicación. En otras palabras, son dos formas de enviar comandos a tu aplicación. El directorio `Console` contiene todos tus comandos de Artisan, mientras que el directorio `Http` contiene tus controladores, middleware y solicitudes.

> [!NOTE]
> Muchas de las clases del directorio `app` pueden generarse mediante comandos de Artisan. Para revisar los comandos disponibles, ejecuta el comando `php artisan list make` en tu terminal.

<a name="the-broadcasting-directory"></a>
### El directorio Broadcasting

El directorio `Broadcasting` contiene todas las clases de canales de difusión de tu aplicación. Estas clases se generan mediante el comando `make:channel`. Este directorio no existe de forma predeterminada, pero se creará para ti cuando crees tu primer canal. Para obtener más información sobre los canales, consulta la documentación sobre la [difusión de eventos](/docs/{{version}}/broadcasting).

<a name="the-console-directory"></a>
### El directorio Console

El directorio `Console` contiene todos los comandos personalizados de Artisan de tu aplicación. Estos comandos pueden generarse mediante el comando `make:command`.

<a name="the-events-directory"></a>
### El directorio Events

Este directorio no existe de forma predeterminada, pero será creado para ti por los comandos de Artisan `event:generate` y `make:event`. El directorio `Events` alberga las [clases de eventos](/docs/{{version}}/events). Los eventos pueden utilizarse para avisar a otras partes de tu aplicación de que se ha producido una acción determinada, lo que proporciona una gran flexibilidad y desacoplamiento.

<a name="the-exceptions-directory"></a>
### El directorio Exceptions

El directorio `Exceptions` contiene todas las excepciones personalizadas de tu aplicación. Estas excepciones pueden generarse mediante el comando `make:exception`.

<a name="the-http-directory"></a>
### El directorio Http

El directorio `Http` contiene tus controladores, middleware y solicitudes de formulario. Casi toda la lógica para gestionar las solicitudes que entran en tu aplicación se colocará en este directorio.

<a name="the-jobs-directory"></a>
### El directorio Jobs

Este directorio no existe de forma predeterminada, pero se creará para ti si ejecutas el comando de Artisan `make:job`. El directorio `Jobs` alberga los [trabajos en cola](/docs/{{version}}/queues) de tu aplicación. Tu aplicación puede poner los trabajos en cola o ejecutarlos de forma síncrona dentro del ciclo de vida de la solicitud actual. Los trabajos que se ejecutan de forma síncrona durante la solicitud actual a veces se denominan "comandos", ya que son una implementación del [patrón de comando](https://en.wikipedia.org/wiki/Command_pattern).

<a name="the-listeners-directory"></a>
### El directorio Listeners

Este directorio no existe de forma predeterminada, pero se creará para ti si ejecutas los comandos de Artisan `event:generate` o `make:listener`. El directorio `Listeners` contiene las clases que gestionan tus [eventos](/docs/{{version}}/events). Los receptores de eventos reciben una instancia de evento y realizan la lógica en respuesta a que se dispare el evento. Por ejemplo, un evento `UserRegistered` podría ser gestionado por un receptor `SendWelcomeEmail`.

<a name="the-mail-directory"></a>
### El directorio Mail

Este directorio no existe de forma predeterminada, pero se creará para ti si ejecutas el comando de Artisan `make:mail`. El directorio `Mail` contiene todas tus [clases que representan correos electrónicos](/docs/{{version}}/mail) enviados por tu aplicación. Los objetos de correo te permiten encapsular toda la lógica de creación de un correo electrónico en una única clase sencilla que puede enviarse mediante el método `Mail::send`.

<a name="the-models-directory"></a>
### El directorio Models

El directorio `Models` contiene todas tus [clases de modelos de Eloquent](/docs/{{version}}/eloquent). El ORM Eloquent incluido con Laravel proporciona una implementación ActiveRecord sencilla y elegante para trabajar con tu base de datos. Cada tabla de la base de datos tiene un "Modelo" correspondiente que se utiliza para interactuar con esa tabla. Los modelos te permiten consultar datos en tus tablas, así como insertar nuevos registros en la tabla.

<a name="the-notifications-directory"></a>
### El directorio Notifications

Este directorio no existe de forma predeterminada, pero se creará para ti si ejecutas el comando de Artisan `make:notification`. El directorio `Notifications` contiene todas las [notificaciones](/docs/{{version}}/notifications) "transaccionales" que envía tu aplicación, como las notificaciones sencillas sobre eventos que ocurren dentro de tu aplicación. La función de notificaciones de Laravel abstrae el envío de notificaciones mediante diversos drivers, como el correo electrónico, Slack, SMS, o almacenadas en una base de datos.

<a name="the-policies-directory"></a>
### El directorio Policies

Este directorio no existe de forma predeterminada, pero se creará para ti si ejecutas el comando de Artisan `make:policy`. El directorio `Policies` contiene las [clases de políticas de autorización](/docs/{{version}}/authorization) de tu aplicación. Las políticas se utilizan para determinar si un usuario puede realizar una acción determinada sobre un recurso.

<a name="the-providers-directory"></a>
### El directorio Providers

El directorio `Providers` contiene todos los [proveedores de servicios](/docs/{{version}}/providers) de tu aplicación. Los proveedores de servicios realizan el arranque de tu aplicación al vincular servicios en el contenedor de servicios, registrar eventos o realizar cualquier otra tarea para preparar tu aplicación para las solicitudes entrantes.

En una aplicación nueva de Laravel, este directorio ya contendrá `AppServiceProvider`. Puedes añadir tus propios proveedores a este directorio según sea necesario.

<a name="the-rules-directory"></a>
### El directorio Rules

Este directorio no existe de forma predeterminada, pero se creará para ti si ejecutas el comando de Artisan `make:rule`. El directorio `Rules` contiene los objetos personalizados de reglas de validación de tu aplicación. Las reglas se utilizan para encapsular la lógica de validación complicada en un objeto sencillo. Para obtener más información, consulta la [documentación de validación](/docs/{{version}}/validation).
