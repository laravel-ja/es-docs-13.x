# Registro

- [Introducción](#introduction)
- [Configuración](#configuration)
    - [Controladores de canal disponibles](#available-channel-drivers)
    - [Requisitos previos del canal](#channel-prerequisites)
    - [Registro de advertencias de deprecación](#logging-deprecation-warnings)
- [Creación de pilas de registros](#building-log-stacks)
- [Escritura de mensajes de registro](#writing-log-messages)
    - [Información contextual](#contextual-information)
    - [Escritura en canales específicos](#writing-to-specific-channels)
- [Personalización de canales Monolog](#monolog-channel-customization)
    - [Personalización de Monolog para canales](#customizing-monolog-for-channels)
    - [Creación de canales con manejadores Monolog](#creating-monolog-handler-channels)
    - [Creación de canales personalizados mediante fábricas](#creating-custom-channels-via-factories)
- [Seguimiento de mensajes de registro con Pail](#tailing-log-messages-using-pail)
    - [Instalación](#pail-installation)
    - [Uso](#pail-usage)
    - [Filtrado de registros](#pail-filtering-logs)

<a name="introduction"></a>
## Introducción

Para ayudarte a saber más sobre lo que ocurre dentro de tu aplicación, Laravel ofrece sólidos servicios de registro que te permiten registrar mensajes en archivos, en el registro de errores del sistema e incluso en Slack para notificar a todo tu equipo.

El registro de Laravel se basa en "canales". Cada canal representa una forma específica de escribir información de registro. Por ejemplo, el canal `single` escribe archivos de registro en un único archivo de registro, mientras que el canal `slack` envía mensajes de registro a Slack. Los mensajes de registro se pueden escribir en varios canales según su gravedad.

Internamente, Laravel utiliza la biblioteca [Monolog](https://github.com/Seldaek/monolog), que ofrece compatibilidad con una gran variedad de manejadores de registro potentes. Laravel facilita enormemente la configuración de estos manejadores, lo que te permite combinarlos para personalizar el tratamiento de registros de tu aplicación.

<a name="configuration"></a>
## Configuración

Todas las opciones de configuración que controlan el comportamiento de registro de tu aplicación se encuentran en el archivo de configuración `config/logging.php`. Este archivo te permite configurar los canales de registro de tu aplicación, así que asegúrate de revisar cada uno de los canales disponibles y sus opciones. Más abajo revisaremos algunas opciones comunes.

Por defecto, Laravel usará el canal `stack` al registrar mensajes. El canal `stack` se utiliza para agregar varios canales de registro en un único canal. Para obtener más información sobre la creación de pilas, consulta la [documentación siguiente](#building-log-stacks).

<a name="available-channel-drivers"></a>
### Controladores de canal disponibles

Cada canal de registro funciona con un "controlador". El controlador determina cómo y dónde se registra realmente el mensaje de registro. Los siguientes controladores de canal de registro están disponibles en todas las aplicaciones de Laravel. Ya existe una entrada para la mayoría de estos controladores en el archivo de configuración `config/logging.php` de tu aplicación, así que asegúrate de revisar este archivo para familiarizarte con su contenido:

<div class="overflow-auto">

| Nombre         | Descripción                                                          |
| ------------ | -------------------------------------------------------------------- |
| `custom`     | Un controlador que llama a una fábrica especificada para crear un canal.         |
| `daily`      | Un controlador Monolog basado en `RotatingFileHandler` que rota diariamente.    |
| `monthly`    | Un controlador Monolog basado en `RotatingFileHandler` que rota mensualmente.  |
| `errorlog`   | Un controlador Monolog basado en `ErrorLogHandler`.                           |
| `monolog`    | Un controlador de fábrica de Monolog que puede usar cualquier manejador Monolog compatible. |
| `single`     | Un canal registrador basado en un único archivo o una ruta (`StreamHandler`).        |
| `slack`      | Un controlador Monolog basado en `SlackWebhookHandler`.                        |
| `stack`      | Un envoltorio para facilitar la creación de canales de "varios canales".           |
| `syslog`     | Un controlador Monolog basado en `SyslogHandler`.                              |

</div>

> [!NOTE]
> Consulta la documentación sobre la [personalización avanzada de canales](#monolog-channel-customization) para obtener más información sobre los controladores `monolog` y `custom`.

<a name="configuring-the-channel-name"></a>
#### Configuración del nombre del canal

Por defecto, Monolog se instancia con un "nombre de canal" que coincide con el entorno actual, como `production` o `local`. Para cambiar este valor, puedes agregar una opción `name` a la configuración de tu canal:

```php
'stack' => [
    'driver' => 'stack',
    'name' => 'channel-name',
    'channels' => ['single', 'slack'],
],
```

<a name="channel-prerequisites"></a>
### Requisitos previos del canal

<a name="configuring-the-single-daily-and-monthly-channels"></a>
#### Configuración de los canales Single, Daily y Monthly

Los canales `single`, `daily` y `monthly` tienen tres opciones de configuración opcionales: `bubble`, `permission` y `locking`.

<div class="overflow-auto">

| Nombre         | Descripción                                                                   | Predeterminado |
| ------------ | ----------------------------------------------------------------------------- | ------- |
| `bubble`     | Indica si los mensajes deben propagarse a otros canales después de ser procesados. | `true`  |
| `locking`    | Intenta bloquear el archivo de registro antes de escribir en él.                            | `false` |
| `permission` | Los permisos del archivo de registro.                                                   | `0644`  |

</div>

Además, la política de retención para los canales `daily` y `monthly` se puede configurar mediante la opción de configuración `max_files`. La variable de entorno `LOG_DAILY_DAYS` también se puede utilizar para configurar la retención del canal `daily`.

<a name="configuring-the-papertrail-channel"></a>
#### Configuración del canal Papertrail

El canal `papertrail` requiere las opciones de configuración `host` y `port`. Estas se pueden definir mediante las variables de entorno `PAPERTRAIL_URL` y `PAPERTRAIL_PORT`. Puedes obtener estos valores en [Papertrail](https://help.papertrailapp.com/kb/configuration/configuring-centralized-logging-from-php-apps/#send-events-from-php-app).

<a name="configuring-the-slack-channel"></a>
#### Configuración del canal Slack

El canal `slack` requiere una opción de configuración `url`. Este valor se puede definir mediante la variable de entorno `LOG_SLACK_WEBHOOK_URL`. Esta URL debe coincidir con la URL de un [webhook entrante](https://slack.com/apps/A0F7XDUAZ-incoming-webhooks) que hayas configurado para tu equipo de Slack.

Por defecto, Slack solo recibirá registros en el nivel `critical` y superiores; sin embargo, puedes ajustar esto usando la variable de entorno `LOG_LEVEL` o modificando la opción de configuración `level` dentro del arreglo de configuración del canal de registro de Slack.

<a name="logging-deprecation-warnings"></a>
### Registro de advertencias de deprecación

PHP, Laravel y otras bibliotecas suelen notificar a sus usuarios que algunas de sus características han quedado obsoletas y se eliminarán en una versión futura. Si deseas registrar estas advertencias de deprecación, puedes especificar el canal de registro `deprecations` que prefieras usando la variable de entorno `LOG_DEPRECATIONS_CHANNEL`, o dentro del archivo de configuración `config/logging.php` de tu aplicación:

```php
'deprecations' => [
    'channel' => env('LOG_DEPRECATIONS_CHANNEL', 'null'),
    'trace' => env('LOG_DEPRECATIONS_TRACE', false),
],

'channels' => [
    // ...
]
```

O bien, puedes definir un canal de registro llamado `deprecations`. Si existe un canal de registro con este nombre, siempre se usará para registrar deprecaciones:

```php
'channels' => [
    'deprecations' => [
        'driver' => 'single',
        'path' => storage_path('logs/php-deprecation-warnings.log'),
    ],
],
```

<a name="building-log-stacks"></a>
## Creación de pilas de registros

Como se mencionó anteriormente, el controlador `stack` te permite combinar varios canales en un único canal de registro por comodidad. Para ilustrar cómo usar las pilas de registros, veamos una configuración de ejemplo que podrías ver en una aplicación en producción:

```php
'channels' => [
    'stack' => [
        'driver' => 'stack',
        'channels' => ['syslog', 'slack'], // [tl! add]
        'ignore_exceptions' => false,
    ],

    'syslog' => [
        'driver' => 'syslog',
        'level' => env('LOG_LEVEL', 'debug'),
        'facility' => env('LOG_SYSLOG_FACILITY', LOG_USER),
        'replace_placeholders' => true,
    ],

    'slack' => [
        'driver' => 'slack',
        'url' => env('LOG_SLACK_WEBHOOK_URL'),
        'username' => env('LOG_SLACK_USERNAME', 'Laravel Log'),
        'emoji' => env('LOG_SLACK_EMOJI', ':boom:'),
        'level' => env('LOG_LEVEL', 'critical'),
        'replace_placeholders' => true,
    ],
],
```

Analicemos esta configuración. En primer lugar, observa que nuestro canal `stack` agrega otros dos canales mediante su opción `channels`: `syslog` y `slack`. Por lo tanto, al registrar mensajes, ambos canales tendrán la oportunidad de registrar el mensaje. Sin embargo, como veremos más abajo, si estos canales realmente registran el mensaje puede determinarlo la gravedad / "nivel" del mensaje.

<a name="log-levels"></a>
#### Niveles de registro

Ten en cuenta la opción de configuración `level` presente en las configuraciones de los canales `syslog` y `slack` en el ejemplo anterior. Esta opción determina el "nivel" mínimo que debe tener un mensaje para que el canal lo registre. Monolog, que impulsa los servicios de registro de Laravel, ofrece todos los niveles de registro definidos en la [especificación RFC 5424](https://tools.ietf.org/html/rfc5424). En orden descendente de gravedad, estos niveles de registro son: **emergency**, **alert**, **critical**, **error**, **warning**, **notice**, **info** y **debug**.

Así que, imagina que registramos un mensaje usando el método `debug`:

```php
Log::debug('An informational message.');
```

Dada nuestra configuración, el canal `syslog` escribirá el mensaje en el registro del sistema; sin embargo, como el mensaje de error no es `critical` ni superior, no se enviará a Slack. Sin embargo, si registramos un mensaje `emergency`, se enviará tanto al registro del sistema como a Slack, ya que el nivel `emergency` está por encima de nuestro umbral de nivel mínimo para ambos canales:

```php
Log::emergency('The system is down!');
```

<a name="writing-log-messages"></a>
## Escritura de mensajes de registro

Puedes escribir información en los registros usando la [fachada](/docs/{{version}}/facades) `Log`. Como se mencionó anteriormente, el registrador ofrece los ocho niveles de registro definidos en la [especificación RFC 5424](https://tools.ietf.org/html/rfc5424): **emergency**, **alert**, **critical**, **error**, **warning**, **notice**, **info** y **debug**:

```php
use Illuminate\Support\Facades\Log;

Log::emergency($message);
Log::alert($message);
Log::critical($message);
Log::error($message);
Log::warning($message);
Log::notice($message);
Log::info($message);
Log::debug($message);
```

Puedes llamar a cualquiera de estos métodos para registrar un mensaje para el nivel correspondiente. Por defecto, el mensaje se escribirá en el canal de registro predeterminado según lo configurado en tu archivo de configuración `logging`:

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\Support\Facades\Log;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for the given user.
     */
    public function show(string $id): View
    {
        Log::info('Showing the user profile for user: {id}', ['id' => $id]);

        return view('user.profile', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

<a name="contextual-information"></a>
### Información contextual

Se puede pasar un arreglo de datos contextuales a los métodos de registro. Estos datos contextuales se formatearán y se mostrarán junto con el mensaje de registro:

```php
use Illuminate\Support\Facades\Log;

Log::info('User {id} failed to login.', ['id' => $user->id]);
```

Ocasionalmente, es posible que desees especificar cierta información contextual que debe incluirse en todas las entradas de registro siguientes en un canal determinado. Por ejemplo, es posible que desees registrar un ID de solicitud que esté asociado a cada solicitud entrante de tu aplicación. Para lograrlo, puedes llamar al método `withContext` de la fachada `Log`:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class AssignRequestId
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        $requestId = (string) Str::uuid();

        Log::withContext([
            'request-id' => $requestId
        ]);

        $response = $next($request);

        $response->headers->set('Request-Id', $requestId);

        return $response;
    }
}
```

Si deseas compartir información contextual en _todos_ los canales de registro, puedes invocar el método `Log::shareContext()`. Este método proporcionará la información contextual a todos los canales creados y a cualquier canal que se cree posteriormente:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class AssignRequestId
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        $requestId = (string) Str::uuid();

        Log::shareContext([
            'request-id' => $requestId
        ]);

        // ...
    }
}
```

> [!NOTE]
> Si necesitas compartir el contexto de registro mientras procesas trabajos en cola, puedes utilizar el [middleware de trabajos](/docs/{{version}}/queues#job-middleware).

<a name="writing-to-specific-channels"></a>
### Escritura en canales específicos

A veces es posible que desees registrar un mensaje en un canal distinto del canal predeterminado de tu aplicación. Puedes usar el método `channel` de la fachada `Log` para recuperar cualquier canal definido en tu archivo de configuración y registrar mensajes en él:

```php
use Illuminate\Support\Facades\Log;

Log::channel('slack')->info('Something happened!');
```

Si deseas crear una pila de registro bajo demanda formada por varios canales, puedes usar el método `stack`:

```php
Log::stack(['single', 'slack'])->info('Something happened!');
```

<a name="on-demand-channels"></a>
#### Canales bajo demanda

También es posible crear un canal bajo demanda proporcionando la configuración en tiempo de ejecución sin que esa configuración esté presente en el archivo de configuración `logging` de tu aplicación. Para lograrlo, puedes pasar un arreglo de configuración al método `build` de la fachada `Log`:

```php
use Illuminate\Support\Facades\Log;

Log::build([
  'driver' => 'single',
  'path' => storage_path('logs/custom.log'),
])->info('Something happened!');
```

También es posible que desees incluir un canal bajo demanda en una pila de registro bajo demanda. Esto se puede lograr incluyendo tu instancia de canal bajo demanda en el arreglo pasado al método `stack`:

```php
use Illuminate\Support\Facades\Log;

$channel = Log::build([
  'driver' => 'single',
  'path' => storage_path('logs/custom.log'),
]);

Log::stack(['slack', $channel])->info('Something happened!');
```

<a name="monolog-channel-customization"></a>
## Personalización de canales Monolog

<a name="customizing-monolog-for-channels"></a>
### Personalización de Monolog para canales

A veces puedes necesitar control completo sobre cómo se configura Monolog para un canal existente. Por ejemplo, es posible que desees configurar una implementación personalizada de `FormatterInterface` de Monolog para el canal `single` incorporado de Laravel.

Para empezar, define un arreglo `tap` en la configuración del canal. El arreglo `tap` debe contener una lista de clases que deben tener la oportunidad de personalizar (o "aprovechar") la instancia de Monolog después de su creación. No hay una ubicación convencional donde deban colocarse estas clases, por lo que eres libre de crear un directorio dentro de tu aplicación para contenerlas:

```php
'single' => [
    'driver' => 'single',
    'tap' => [App\Logging\CustomizeFormatter::class],
    'path' => storage_path('logs/laravel.log'),
    'level' => env('LOG_LEVEL', 'debug'),
    'replace_placeholders' => true,
],
```

Una vez que hayas configurado la opción `tap` en tu canal, estarás listo para definir la clase que personalizará tu instancia de Monolog. Esta clase solo necesita un único método: `__invoke`, que recibe una instancia de `Illuminate\Log\Logger`. La instancia de `Illuminate\Log\Logger` delega todas las llamadas a métodos en la instancia subyacente de Monolog:

```php
<?php

namespace App\Logging;

use Illuminate\Log\Logger;
use Monolog\Formatter\LineFormatter;

class CustomizeFormatter
{
    /**
     * Customize the given logger instance.
     */
    public function __invoke(Logger $logger): void
    {
        foreach ($logger->getHandlers() as $handler) {
            $handler->setFormatter(new LineFormatter(
                '[%datetime%] %channel%.%level_name%: %message% %context% %extra%'
            ));
        }
    }
}
```

> [!NOTE]
> Todas tus clases "tap" son resueltas por el [contenedor de servicios](/docs/{{version}}/container), por lo que cualquier dependencia de constructor que requieran se inyectará automáticamente.

<a name="creating-monolog-handler-channels"></a>
### Creación de canales con manejadores Monolog

Monolog tiene una variedad de [manejadores disponibles](https://github.com/Seldaek/monolog/tree/main/src/Monolog/Handler) y Laravel no incluye un canal incorporado para cada uno de ellos. En algunos casos, es posible que desees crear un canal personalizado que sea simplemente una instancia de un manejador específico de Monolog que no tenga un controlador de registro de Laravel correspondiente. Estos canales se pueden crear fácilmente usando el controlador `monolog`.

Al usar el controlador `monolog`, la opción de configuración `handler` se utiliza para especificar qué manejador se instanciará. Opcionalmente, cualquier parámetro de constructor que el manejador necesite se puede especificar usando la opción de configuración `handler_with`:

```php
'logentries' => [
    'driver'  => 'monolog',
    'handler' => Monolog\Handler\SyslogUdpHandler::class,
    'handler_with' => [
        'host' => 'my.logentries.internal.datahubhost.company.com',
        'port' => '10000',
    ],
],
```

<a name="monolog-formatters"></a>
#### Formateadores de Monolog

Al usar el controlador `monolog`, el `LineFormatter` de Monolog se usará como formateador predeterminado. Sin embargo, puedes personalizar el tipo de formateador que se pasa al manejador usando las opciones de configuración `formatter` y `formatter_with`:

```php
'browser' => [
    'driver' => 'monolog',
    'handler' => Monolog\Handler\BrowserConsoleHandler::class,
    'formatter' => Monolog\Formatter\HtmlFormatter::class,
    'formatter_with' => [
        'dateFormat' => 'Y-m-d',
    ],
],
```

Si estás usando un manejador de Monolog que puede proporcionar su propio formateador, puedes establecer el valor de la opción de configuración `formatter` en `default`:

```php
'newrelic' => [
    'driver' => 'monolog',
    'handler' => Monolog\Handler\NewRelicHandler::class,
    'formatter' => 'default',
],
```

<a name="monolog-processors"></a>
#### Procesadores de Monolog

Monolog también puede procesar los mensajes antes de registrarlos. Puedes crear tus propios procesadores o usar los [procesadores existentes que ofrece Monolog](https://github.com/Seldaek/monolog/tree/main/src/Monolog/Processor).

Si deseas personalizar los procesadores para un controlador `monolog`, agrega un valor de configuración `processors` a la configuración de tu canal:

```php
'memory' => [
    'driver' => 'monolog',
    'handler' => Monolog\Handler\StreamHandler::class,
    'handler_with' => [
        'stream' => 'php://stderr',
    ],
    'processors' => [
        // Simple syntax...
        Monolog\Processor\MemoryUsageProcessor::class,

        // With options...
        [
            'processor' => Monolog\Processor\PsrLogMessageProcessor::class,
            'with' => ['removeUsedContextFields' => true],
        ],
    ],
],
```

<a name="creating-custom-channels-via-factories"></a>
### Creación de canales personalizados mediante fábricas

Si deseas definir un canal completamente personalizado en el que tengas control total sobre la instanciación y configuración de Monolog, puedes especificar un tipo de controlador `custom` en tu archivo de configuración `config/logging.php`. Tu configuración debe incluir una opción `via` que contenga el nombre de la clase fábrica que se invocará para crear la instancia de Monolog:

```php
'channels' => [
    'example-custom-channel' => [
        'driver' => 'custom',
        'via' => App\Logging\CreateCustomLogger::class,
    ],
],
```

Una vez que hayas configurado el canal con el controlador `custom`, estarás listo para definir la clase que creará tu instancia de Monolog. Esta clase solo necesita un único método `__invoke` que debe devolver la instancia del registrador de Monolog. El método recibirá el arreglo de configuración del canal como su único argumento:

```php
<?php

namespace App\Logging;

use Monolog\Logger;

class CreateCustomLogger
{
    /**
     * Create a custom Monolog instance.
     */
    public function __invoke(array $config): Logger
    {
        return new Logger(/* ... */);
    }
}
```

<a name="tailing-log-messages-using-pail"></a>
## Seguimiento de mensajes de registro con Pail

A menudo puedes necesitar seguir los registros de tu aplicación en tiempo real. Por ejemplo, al depurar un problema o al supervisar los registros de tu aplicación en busca de tipos específicos de errores.

Laravel Pail es un paquete que te permite sumergirte fácilmente en los archivos de registro de tu aplicación Laravel directamente desde la línea de comandos. A diferencia del comando estándar `tail`, Pail está diseñado para funcionar con cualquier controlador de registro, incluidos [Laravel Nightwatch](https://nightwatch.laravel.com), Sentry o Flare. Además, Pail proporciona un conjunto de filtros útiles para ayudarte a encontrar rápidamente lo que buscas.

<img src="https://laravel.com/img/docs/pail-example.png">

<a name="pail-installation"></a>
### Instalación

> [!WARNING]
> Laravel Pail requiere la extensión de PHP [PCNTL](https://www.php.net/manual/en/book.pcntl.php).

Para empezar, instala Pail en tu proyecto usando el administrador de paquetes de Composer:

```shell
composer require --dev laravel/pail
```

<a name="pail-usage"></a>
### Uso

Para empezar a seguir los registros, ejecuta el comando `pail`:

```shell
php artisan pail
```

Para aumentar la verbosidad de la salida y evitar la truncación (…), usa la opción `-v`:

```shell
php artisan pail -v
```

Para obtener la máxima verbosidad y mostrar los rastros de pila de excepciones, usa la opción `-vv`:

```shell
php artisan pail -vv
```

Para detener el seguimiento de registros, pulsa `Ctrl+C` en cualquier momento.

<a name="pail-filtering-logs"></a>
### Filtrado de registros

<a name="pail-filtering-logs-filter-option"></a>
#### `--filter`

Puedes usar la opción `--filter` para filtrar registros por su tipo, archivo, mensaje y contenido del rastro de pila:

```shell
php artisan pail --filter="QueryException"
```

<a name="pail-filtering-logs-message-option"></a>
#### `--message`

Para filtrar registros solo por su mensaje, puedes usar la opción `--message`:

```shell
php artisan pail --message="User created"
```

<a name="pail-filtering-logs-level-option"></a>
#### `--level`

La opción `--level` se puede usar para filtrar registros por su [nivel de registro](#log-levels):

```shell
php artisan pail --level=error
```

<a name="pail-filtering-logs-user-option"></a>
#### `--user`

Para mostrar solo los registros que se escribieron mientras un usuario determinado estaba autenticado, puedes proporcionar el ID del usuario a la opción `--user`:

```shell
php artisan pail --user=1
```
