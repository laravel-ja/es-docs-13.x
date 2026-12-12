# Laravel Telescope

- [Introducción](#introduction)
- [Instalación](#installation)
    - [Instalación solo local](#local-only-installation)
    - [Configuración](#configuration)
    - [Poda de datos](#data-pruning)
    - [Autorización del panel de control](#dashboard-authorization)
- [Actualización de Telescope](#upgrading-telescope)
- [Filtrado](#filtering)
    - [Entradas](#filtering-entries)
    - [Lotes](#filtering-batches)
- [Etiquetado](#tagging)
- [Observadores disponibles](#available-watchers)
    - [Observador de lotes](#batch-watcher)
    - [Observador de caché](#cache-watcher)
    - [Observador de comandos](#command-watcher)
    - [Observador de volcados](#dump-watcher)
    - [Observador de eventos](#event-watcher)
    - [Observador de excepciones](#exception-watcher)
    - [Observador de gates](#gate-watcher)
    - [Observador del cliente HTTP](#http-client-watcher)
    - [Observador de trabajos](#job-watcher)
    - [Observador de registros](#log-watcher)
    - [Observador de correo electrónico](#mail-watcher)
    - [Observador de modelos](#model-watcher)
    - [Observador de notificaciones](#notification-watcher)
    - [Observador de consultas](#query-watcher)
    - [Observador de Redis](#redis-watcher)
    - [Observador de solicitudes](#request-watcher)
    - [Observador de tareas programadas](#schedule-watcher)
    - [Observador de vistas](#view-watcher)
- [Mostrar los avatares de los usuarios](#displaying-user-avatars)

<a name="introduction"></a>
## Introducción

[Laravel Telescope](https://github.com/laravel/telescope) es un excelente compañero para su entorno de desarrollo local de Laravel. Telescope proporciona información sobre las solicitudes que recibe su aplicación, las excepciones, las entradas de registro, las consultas a la base de datos, los trabajos en cola, el correo electrónico, las notificaciones, las operaciones de caché, las tareas programadas, los volcados de variables y mucho más.

<img src="https://laravel.com/img/docs/telescope-example.png">

<a name="installation"></a>
## Instalación

Puede utilizar el administrador de paquetes de Composer para instalar Telescope en su proyecto de Laravel:

```shell
composer require laravel/telescope
```

Después de instalar Telescope, publique sus activos y migraciones utilizando el comando de Artisan `telescope:install`. Después de instalar Telescope, también debe ejecutar el comando `migrate` para crear las tablas necesarias para almacenar los datos de Telescope:

```shell
php artisan telescope:install

php artisan migrate
```

Por último, puede acceder al panel de control de Telescope mediante la ruta `/telescope`.

<a name="local-only-installation"></a>
### Instalación solo local

Si planea utilizar Telescope únicamente para ayudar en su desarrollo local, puede instalar Telescope utilizando la opción `--dev`:

```shell
composer require laravel/telescope --dev

php artisan telescope:install

php artisan migrate
```

Después de ejecutar `telescope:install`, debe eliminar el registro del proveedor de servicios `TelescopeServiceProvider` del archivo de configuración `bootstrap/providers.php` de su aplicación. En lugar de eso, registre manualmente los proveedores de servicios de Telescope en el método `register` de su clase `App\Providers\AppServiceProvider`. Nos aseguraremos de que el entorno actual sea `local` antes de registrar los proveedores:

```php
/**
 * Register any application services.
 */
public function register(): void
{
    if ($this->app->environment('local') && class_exists(\Laravel\Telescope\TelescopeServiceProvider::class)) {
        $this->app->register(\Laravel\Telescope\TelescopeServiceProvider::class);
        $this->app->register(TelescopeServiceProvider::class);
    }
}
```

Por último, también debe evitar que el paquete de Telescope se [descubra automáticamente](/docs/{{version}}/packages#package-discovery) agregando lo siguiente a su archivo `composer.json`:

```json
"extra": {
    "laravel": {
        "dont-discover": [
            "laravel/telescope"
        ]
    }
},
```

<a name="configuration"></a>
### Configuración

Después de publicar los activos de Telescope, su archivo de configuración principal se encontrará en `config/telescope.php`. Este archivo de configuración le permite configurar sus [opciones de observador](#available-watchers). Cada opción de configuración incluye una descripción de su finalidad, así que asegúrese de explorar este archivo detenidamente.

Si lo desea, puede deshabilitar por completo la recopilación de datos de Telescope utilizando la opción de configuración `enabled`:

```php
'enabled' => env('TELESCOPE_ENABLED', true),
```

<a name="content-security-policy-csp-nonce"></a>
#### Nonce de la política de seguridad de contenido (CSP)

Si desea utilizar un [atributo nonce](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/nonce) en las etiquetas de script y estilo utilizadas en las vistas de Telescope como parte de su [política de seguridad del contenido](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP), puede utilizar el método `Telescope::cspNonce` para especificar el nonce que se usará. Por lo general, este método debe invocarse dentro de un middleware para que se asigne un nuevo nonce a cada solicitud:

```php
use Closure;
use Illuminate\Http\Request;
use Laravel\Telescope\Telescope;
use Symfony\Component\HttpFoundation\Response;

public function handle(Request $request, Closure $next): Response
{
    Telescope::cspNonce('csp-nonce');

    return $next($request);
}
```

Puede agregar este middleware a la opción `middleware` del archivo de configuración `config/telescope.php` de su aplicación:

```php
'middleware' => [
    'web',
    App\Http\Middleware\AddTelescopeCspNonce::class,
    Authorize::class,
],
```

<a name="data-pruning"></a>
### Poda de datos

Sin poda, la tabla `telescope_entries` puede acumular registros muy rápidamente. Para mitigar esto, debe [programar](/docs/{{version}}/scheduling) la ejecución diaria del comando de Artisan `telescope:prune`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('telescope:prune')->daily();
```

De forma predeterminada, se podarán todas las entradas anteriores a 24 horas. Puede utilizar la opción `hours` al llamar al comando para determinar durante cuánto tiempo se conservan los datos de Telescope. Por ejemplo, el siguiente comando eliminará todos los registros creados hace más de 48 horas:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('telescope:prune --hours=48')->daily();
```

<a name="dashboard-authorization"></a>
### Autorización del panel de control

Se puede acceder al panel de control de Telescope mediante la ruta `/telescope`. De forma predeterminada, solo podrá acceder a este panel de control en el entorno `local`. En su archivo `app/Providers/TelescopeServiceProvider.php` hay una definición de [gate de autorización](/docs/{{version}}/authorization#gates). Este gate de autorización controla el acceso a Telescope en entornos **no locales**. Puede modificar este gate según sea necesario para restringir el acceso a su instalación de Telescope:

```php
use App\Models\User;

/**
 * Register the Telescope gate.
 *
 * This gate determines who can access Telescope in non-local environments.
 */
protected function gate(): void
{
    Gate::define('viewTelescope', function (User $user) {
        return in_array($user->email, [
            'taylor@laravel.com',
        ]);
    });
}
```

> [!WARNING]
> Debe asegurarse de cambiar su variable de entorno `APP_ENV` a `production` en su entorno de producción. De lo contrario, su instalación de Telescope estará disponible públicamente.

<a name="upgrading-telescope"></a>
## Actualización de Telescope

Al actualizar a una nueva versión principal de Telescope, es importante que revise detenidamente [la guía de actualización](https://github.com/laravel/telescope/blob/master/UPGRADE.md).

Además, al actualizar a cualquier nueva versión de Telescope, debe volver a publicar los activos de Telescope:

```shell
php artisan telescope:publish
```

Para mantener los activos actualizados y evitar problemas en futuras actualizaciones, puede agregar el comando `vendor:publish --tag=laravel-assets` a los scripts `post-update-cmd` del archivo `composer.json` de su aplicación:

```json
{
    "scripts": {
        "post-update-cmd": [
            "@php artisan vendor:publish --tag=laravel-assets --ansi --force"
        ]
    }
}
```

<a name="filtering"></a>
## Filtrado

<a name="filtering-entries"></a>
### Entradas

Puede filtrar los datos que registra Telescope mediante la clausura `filter` definida en su clase `App\Providers\TelescopeServiceProvider`. De forma predeterminada, esta clausura registra todos los datos en el entorno `local` y las excepciones, los trabajos fallidos, las tareas programadas y los datos con etiquetas supervisadas en todos los demás entornos:

```php
use Laravel\Telescope\IncomingEntry;
use Laravel\Telescope\Telescope;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->hideSensitiveRequestDetails();

    Telescope::filter(function (IncomingEntry $entry) {
        if ($this->app->environment('local')) {
            return true;
        }

        return $entry->isReportableException() ||
            $entry->isFailedJob() ||
            $entry->isScheduledTask() ||
            $entry->isSlowQuery() ||
            $entry->hasMonitoredTag();
    });
}
```

<a name="filtering-batches"></a>
### Lotes

Aunque la clausura `filter` filtra los datos de entradas individuales, puede utilizar el método `filterBatch` para registrar una clausura que filtra todos los datos de una solicitud o comando de consola determinados. Si la clausura devuelve `true`, Telescope registrará todas las entradas:

```php
use Illuminate\Support\Collection;
use Laravel\Telescope\IncomingEntry;
use Laravel\Telescope\Telescope;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->hideSensitiveRequestDetails();

    Telescope::filterBatch(function (Collection $entries) {
        if ($this->app->environment('local')) {
            return true;
        }

        return $entries->contains(function (IncomingEntry $entry) {
            return $entry->isReportableException() ||
                $entry->isFailedJob() ||
                $entry->isScheduledTask() ||
                $entry->isSlowQuery() ||
                $entry->hasMonitoredTag();
            });
    });
}
```

<a name="tagging"></a>
## Etiquetado

Telescope le permite buscar entradas por "etiqueta". Con frecuencia, las etiquetas son nombres de clases de modelos de Eloquent o ID de usuarios autenticados que Telescope agrega automáticamente a las entradas. En ocasiones, es posible que desee adjuntar sus propias etiquetas personalizadas a las entradas. Para lograrlo, puede utilizar el método `Telescope::tag`. El método `tag` acepta una clausura que debe devolver un arreglo de etiquetas. Las etiquetas devueltas por la clausura se fusionarán con cualquier etiqueta que Telescope adjuntaría automáticamente a la entrada. Normalmente, debe llamar al método `tag` dentro del método `register` de su clase `App\Providers\TelescopeServiceProvider`:

```php
use Laravel\Telescope\EntryType;
use Laravel\Telescope\IncomingEntry;
use Laravel\Telescope\Telescope;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->hideSensitiveRequestDetails();

    Telescope::tag(function (IncomingEntry $entry) {
        return $entry->type === EntryType::REQUEST
            ? ['status:'.$entry->content['response_status']]
            : [];
    });
}
```

<a name="available-watchers"></a>
## Observadores disponibles

Los "observadores" de Telescope recopilan datos de la aplicación cuando se ejecuta una solicitud o un comando de consola. Puede personalizar la lista de observadores que desea habilitar dentro de su archivo de configuración `config/telescope.php`:

```php
'watchers' => [
    Watchers\CacheWatcher::class => true,
    Watchers\CommandWatcher::class => true,
    // ...
],
```

Algunos observadores también le permiten proporcionar opciones de personalización adicionales:

```php
'watchers' => [
    Watchers\QueryWatcher::class => [
        'enabled' => env('TELESCOPE_QUERY_WATCHER', true),
        'slow' => 100,
    ],
    // ...
],
```

<a name="batch-watcher"></a>
### Observador de lotes

El observador de lotes registra información sobre los [lotes](/docs/{{version}}/queues#job-batching) en cola, incluidos el trabajo y la información de conexión.

<a name="cache-watcher"></a>
### Observador de caché

El observador de caché registra datos cuando una clave de caché tiene un acierto, un fallo, una actualización y una eliminación.

<a name="command-watcher"></a>
### Observador de comandos

El observador de comandos registra los argumentos, las opciones, el código de salida y la salida cada vez que se ejecuta un comando de Artisan. Si desea excluir ciertos comandos para que el observador no los registre, puede especificar el comando en la opción `ignore` dentro de su archivo `config/telescope.php`:

```php
'watchers' => [
    Watchers\CommandWatcher::class => [
        'enabled' => env('TELESCOPE_COMMAND_WATCHER', true),
        'ignore' => ['key:generate'],
    ],
    // ...
],
```

<a name="dump-watcher"></a>
### Observador de volcados

El observador de volcados registra y muestra sus volcados de variables en Telescope. Al usar Laravel, las variables pueden volcarse utilizando la función global `dump`. La pestaña del observador de volcados debe estar abierta en un navegador para que el volcado se registre; de lo contrario, los volcados serán ignorados por el observador.

<a name="event-watcher"></a>
### Observador de eventos

El observador de eventos registra la carga útil, los escuchadores y los datos de difusión de cualquier [evento](/docs/{{version}}/events) despachado por su aplicación. Los eventos internos del framework de Laravel son ignorados por el observador de eventos.

<a name="exception-watcher"></a>
### Observador de excepciones

El observador de excepciones registra los datos y el rastro de pila de cualquier excepción notificable que lance su aplicación.

<a name="gate-watcher"></a>
### Observador de gates

El observador de gates registra los datos y el resultado de las comprobaciones de [gates y políticas](/docs/{{version}}/authorization) realizadas por su aplicación. Si desea excluir ciertas capacidades para que el observador no las registre, puede especificarlas en la opción `ignore_abilities` de su archivo `config/telescope.php`:

```php
'watchers' => [
    Watchers\GateWatcher::class => [
        'enabled' => env('TELESCOPE_GATE_WATCHER', true),
        'ignore_abilities' => ['viewNova'],
    ],
    // ...
],
```

<a name="http-client-watcher"></a>
### Observador del cliente HTTP

El observador del cliente HTTP registra las [solicitudes del cliente HTTP](/docs/{{version}}/http-client) salientes realizadas por su aplicación.

<a name="job-watcher"></a>
### Observador de trabajos

El observador de trabajos registra los datos y el estado de cualquier [trabajo](/docs/{{version}}/queues) despachado por su aplicación.

<a name="log-watcher"></a>
### Observador de registros

El observador de registros registra los [datos de registro](/docs/{{version}}/logging) de cualquier registro escrito por su aplicación.

De forma predeterminada, Telescope solo registrará los registros de nivel `error` en adelante. Sin embargo, puede modificar la opción `level` del archivo de configuración `config/telescope.php` de su aplicación para modificar este comportamiento:

```php
'watchers' => [
    Watchers\LogWatcher::class => [
        'enabled' => env('TELESCOPE_LOG_WATCHER', true),
        'level' => 'debug',
    ],

    // ...
],
```

<a name="mail-watcher"></a>
### Observador de correo electrónico

El observador de correo electrónico le permite ver una vista previa en el navegador de los [correos electrónicos](/docs/{{version}}/mail) enviados por su aplicación junto con sus datos asociados. También puede descargar el correo electrónico como un archivo `.eml`.

<a name="model-watcher"></a>
### Observador de modelos

El observador de modelos registra los cambios en los modelos cada vez que se despacha un [evento de modelo](/docs/{{version}}/eloquent#events) de Eloquent. Puede especificar qué eventos de modelo deben registrarse mediante la opción `events` del observador:

```php
'watchers' => [
    Watchers\ModelWatcher::class => [
        'enabled' => env('TELESCOPE_MODEL_WATCHER', true),
        'events' => ['eloquent.created*', 'eloquent.updated*'],
    ],
    // ...
],
```

Si desea registrar la cantidad de modelos hidratados durante una solicitud determinada, habilite la opción `hydrations`:

```php
'watchers' => [
    Watchers\ModelWatcher::class => [
        'enabled' => env('TELESCOPE_MODEL_WATCHER', true),
        'events' => ['eloquent.created*', 'eloquent.updated*'],
        'hydrations' => true,
    ],
    // ...
],
```

<a name="notification-watcher"></a>
### Observador de notificaciones

El observador de notificaciones registra todas las [notificaciones](/docs/{{version}}/notifications) enviadas por su aplicación. Si la notificación activa un correo electrónico y tiene habilitado el observador de correo electrónico, el correo electrónico también estará disponible para su vista previa en la pantalla del observador de correo electrónico.

<a name="query-watcher"></a>
### Observador de consultas

El observador de consultas registra el SQL sin procesar, los enlaces y el tiempo de ejecución de todas las consultas ejecutadas por su aplicación. El observador también etiqueta cualquier consulta más lenta que 100 milisegundos como `slow`. Puede personalizar el umbral de consultas lentas utilizando la opción `slow` del observador:

```php
'watchers' => [
    Watchers\QueryWatcher::class => [
        'enabled' => env('TELESCOPE_QUERY_WATCHER', true),
        'slow' => 50,
    ],
    // ...
],
```

<a name="redis-watcher"></a>
### Observador de Redis

El observador de Redis registra todos los comandos de [Redis](/docs/{{version}}/redis) ejecutados por su aplicación. Si está utilizando Redis para el almacenamiento en caché, los comandos de caché también serán registrados por el observador de Redis.

<a name="request-watcher"></a>
### Observador de solicitudes

El observador de solicitudes registra los datos de la solicitud, los encabezados, la sesión y la respuesta asociados a cualquier solicitud gestionada por la aplicación. Puede limitar los datos de respuesta registrados mediante la opción `size_limit` (en kilobytes):

```php
'watchers' => [
    Watchers\RequestWatcher::class => [
        'enabled' => env('TELESCOPE_REQUEST_WATCHER', true),
        'size_limit' => env('TELESCOPE_RESPONSE_SIZE_LIMIT', 64),
    ],
    // ...
],
```

<a name="schedule-watcher"></a>
### Observador de tareas programadas

El observador de tareas programadas registra el comando y la salida de cualquier [tarea programada](/docs/{{version}}/scheduling) ejecutada por su aplicación.

<a name="view-watcher"></a>
### Observador de vistas

El observador de vistas registra el nombre, la ruta, los datos y los "composers" de la [vista](/docs/{{version}}/views) utilizados al renderizar las vistas.

<a name="displaying-user-avatars"></a>
## Mostrar los avatares de los usuarios

El panel de control de Telescope muestra el avatar del usuario que estaba autenticado cuando se guardó una entrada determinada. De forma predeterminada, Telescope obtendrá los avatares utilizando el servicio web Gravatar. Sin embargo, puede personalizar la URL del avatar registrando una función de devolución de llamada en su clase `App\Providers\TelescopeServiceProvider`. La función de devolución de llamada recibirá el ID y la dirección de correo electrónico del usuario y debe devolver la URL de la imagen del avatar del usuario:

```php
use App\Models\User;
use Laravel\Telescope\Telescope;

/**
 * Register any application services.
 */
public function register(): void
{
    // ...

    Telescope::avatar(function (?string $id, ?string $email) {
        return ! is_null($id)
            ? '/avatars/'.User::find($id)->avatar_path
            : '/generic-avatar.jpg';
    });
}
```
