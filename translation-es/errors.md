# Manejo de errores

- [Introducción](#introduction)
- [Configuración](#configuration)
- [Manejo de excepciones](#handling-exceptions)
    - [Reporte de excepciones](#reporting-exceptions)
    - [Niveles de registro de excepciones](#exception-log-levels)
    - [Ignorar excepciones por tipo](#ignoring-exceptions-by-type)
    - [Renderización de excepciones](#rendering-exceptions)
    - [Excepciones reportables y renderizables](#renderable-exceptions)
- [Limitación de excepciones reportadas](#throttling-reported-exceptions)
- [Excepciones HTTP](#http-exceptions)
    - [Páginas de error HTTP personalizadas](#custom-http-error-pages)

<a name="introduction"></a>
## Introducción

Cuando inicias un nuevo proyecto de Laravel, el manejo de errores y excepciones ya está configurado para ti; sin embargo, en cualquier momento puedes usar el método `withExceptions` en el archivo `bootstrap/app.php` de tu aplicación para gestionar cómo tu aplicación reporta y renderiza las excepciones.

El objeto `$exceptions` proporcionado al closure de `withExceptions` es una instancia de `Illuminate\Foundation\Configuration\Exceptions` y se encarga de gestionar el manejo de excepciones en tu aplicación. Este objeto se analiza en detalle a lo largo de esta documentación.

<a name="configuration"></a>
## Configuración

La opción `debug` en tu archivo de configuración `config/app.php` determina cuánta información sobre un error se muestra realmente al usuario. De forma predeterminada, esta opción está configurada para respetar el valor de la variable de entorno `APP_DEBUG`, que se almacena en tu archivo `.env`.

Durante el desarrollo local, debes establecer la variable de entorno `APP_DEBUG` en `true`.

> [!WARNING]
> En tu entorno de producción, el valor de `APP_DEBUG` siempre debe ser `false`. Si el valor es `true` en producción, corres el riesgo de exponer valores de configuración confidenciales a los usuarios finales de tu aplicación.

<a name="handling-exceptions"></a>
## Manejo de excepciones

<a name="reporting-exceptions"></a>
### Reporte de excepciones

En Laravel, el reporte de excepciones se utiliza para registrar excepciones o enviarlas a un servicio externo como [Laravel Nightwatch](https://nightwatch.laravel.com), [Sentry](https://github.com/getsentry/sentry-laravel) o [Flare](https://flareapp.io). De forma predeterminada, las excepciones se registrarán según tu configuración de [registro](/docs/{{version}}/logging). Sin embargo, eres libre de registrar las excepciones como desees.

Si necesitas reportar diferentes tipos de excepciones de diferentes maneras, puedes usar el método de excepción `report` en el archivo `bootstrap/app.php` de tu aplicación para registrar una clausura que debe ejecutarse cuando sea necesario reportar una excepción de un tipo determinado. Laravel determinará qué tipo de excepción reporta la clausura examinando la anotación de tipo de la clausura:

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->report(function (InvalidOrderException $e) {
        // ...
    });
})
```

Cuando registras un callback personalizado de reporte de excepciones usando el método `report`, Laravel seguirá registrando la excepción usando la configuración de registro predeterminada de la aplicación. Si deseas detener la propagación de la excepción a la pila de registro predeterminada, puedes usar el método `stop` al definir tu callback de reporte o devolver `false` desde el callback:

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->report(function (InvalidOrderException $e) {
        // ...
    })->stop();

    $exceptions->report(function (InvalidOrderException $e) {
        return false;
    });
})
```

> [!NOTE]
> Para personalizar el reporte de excepciones de una excepción determinada, también puedes utilizar las [excepciones reportables](/docs/{{version}}/errors#renderable-exceptions).

<a name="global-log-context"></a>
#### Contexto de registro global

Si está disponible, Laravel agrega automáticamente el ID del usuario actual al mensaje de registro de cada excepción como datos contextuales. Puedes definir tus propios datos contextuales globales usando el método de excepción `context` en el archivo `bootstrap/app.php` de tu aplicación. Esta información se incluirá en cada mensaje de registro de excepciones escrito por tu aplicación:

```php
->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->context(fn () => [
        'foo' => 'bar',
    ]);
})
```

<a name="exception-log-context"></a>
#### Contexto de registro de excepciones

Aunque agregar contexto a cada mensaje de registro puede ser útil, a veces una excepción particular puede tener un contexto único que deseas incluir en tus registros. Al definir un método `context` en una de las excepciones de tu aplicación, puedes especificar cualquier dato relevante para esa excepción que deba agregarse a la entrada de registro de la excepción:

```php
<?php

namespace App\Exceptions;

use Exception;

class InvalidOrderException extends Exception
{
    // ...

    /**
     * Obtener la información de contexto de la excepción
     *
     * @return array<string, mixed>
     */
    public function context(): array
    {
        return ['order_id' => $this->orderId];
    }
}
```

<a name="the-report-helper"></a>
#### El helper `report`

A veces puedes necesitar reportar una excepción pero continuar manejando la solicitud actual. La función auxiliar `report` te permite reportar rápidamente una excepción sin mostrar una página de error al usuario:

```php
public function isValid(string $value): bool
{
    try {
        // Validate the value...
    } catch (Throwable $e) {
        report($e);

        return false;
    }
}
```

<a name="deduplicating-reported-exceptions"></a>
#### Deduplicación de excepciones reportadas

Si usas la función `report` en toda tu aplicación, ocasionalmente puedes reportar la misma excepción varias veces y crear entradas duplicadas en tus registros.

Si deseas asegurarte de que una sola instancia de una excepción solo se reporte una vez, puedes invocar el método de excepción `dontReportDuplicates` en el archivo `bootstrap/app.php` de tu aplicación:

```php
->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReportDuplicates();
})
```

Ahora, cuando se llama a la función auxiliar `report` con la misma instancia de una excepción, solo se reportará la primera llamada:

```php
$original = new RuntimeException('Whoops!');

report($original); // reported

try {
    throw $original;
} catch (Throwable $caught) {
    report($caught); // ignored
}

report($original); // ignored
report($caught); // ignored
```

<a name="exception-log-levels"></a>
### Niveles de registro de excepciones

Cuando los mensajes se escriben en los [registros](/docs/{{version}}/logging) de tu aplicación, se escriben en un [nivel de registro](/docs/{{version}}/logging#log-levels) especificado, que indica la gravedad o importancia del mensaje que se está registrando.

Como se señaló anteriormente, incluso cuando registras un callback personalizado de reporte de excepciones usando el método `report`, Laravel seguirá registrando la excepción usando la configuración de registro predeterminada de la aplicación; sin embargo, dado que el nivel de registro a veces puede influir en los canales en los que se registra un mensaje, es posible que desees configurar el nivel de registro en el que se registran determinadas excepciones.

Para lograr esto, puedes usar el método de excepción `level` en el archivo `bootstrap/app.php` de tu aplicación. Este método recibe como primer argumento el tipo de excepción y, como segundo, el nivel de registro:

```php
use PDOException;
use Psr\Log\LogLevel;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->level(PDOException::class, LogLevel::CRITICAL);
})
```

<a name="ignoring-exceptions-by-type"></a>
### Ignorar excepciones por tipo

Al construir tu aplicación, habrá algunos tipos de excepciones que nunca querrás reportar. Para ignorar estas excepciones, puedes usar el método de excepción `dontReport` en el archivo `bootstrap/app.php` de tu aplicación. Cualquier clase proporcionada a este método nunca se reportará; sin embargo, aún puede tener una lógica de renderización personalizada:

```php
use App\Exceptions\InvalidOrderException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReport([
        InvalidOrderException::class,
    ]);
})
```

Alternativamente, puedes simplemente "marcar" una clase de excepción con la interfaz `Illuminate\Contracts\Debug\ShouldntReport`. Cuando una excepción se marca con esta interfaz, nunca será reportada por el manejador de excepciones de Laravel:

```php
<?php

namespace App\Exceptions;

use Exception;
use Illuminate\Contracts\Debug\ShouldntReport;

class PodcastProcessingException extends Exception implements ShouldntReport
{
    //
}
```

Si necesitas aún más control sobre cuándo se ignora un tipo particular de excepción, puedes proporcionar una clausura al método `dontReportWhen`:

```php
use App\Exceptions\InvalidOrderException;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontReportWhen(function (Throwable $e) {
        return $e instanceof PodcastProcessingException &&
               $e->reason() === 'Subscription expired';
    });
})
```

Internamente, Laravel ya ignora algunos tipos de errores por ti, como las excepciones resultantes de errores HTTP 404, las respuestas HTTP 403 generadas por desajustes de origen o las respuestas HTTP 419 generadas por tokens CSRF no válidos. Si deseas instruir a Laravel para que deje de ignorar un determinado tipo de excepción, puedes usar el método de excepción `stopIgnoring` en el archivo `bootstrap/app.php` de tu aplicación:

```php
use Symfony\Component\HttpKernel\Exception\HttpException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->stopIgnoring(HttpException::class);
})
```

<a name="rendering-exceptions"></a>
### Renderización de excepciones

De forma predeterminada, el manejador de excepciones de Laravel convertirá las excepciones en una respuesta HTTP por ti. Sin embargo, eres libre de registrar una clausura de renderización personalizada para excepciones de un tipo determinado. Puedes lograrlo usando el método de excepción `render` en el archivo `bootstrap/app.php` de tu aplicación.

La clausura pasada al método `render` debe devolver una instancia de `Illuminate\Http\Response`, que puede generarse mediante la función auxiliar `response`. Laravel determinará qué tipo de excepción renderiza la clausura examinando la anotación de tipo de la clausura:

```php
use App\Exceptions\InvalidOrderException;
use Illuminate\Http\Request;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (InvalidOrderException $e, Request $request) {
        return response()->view('errors.invalid-order', status: 500);
    });
})
```

También puedes usar el método `render` para anular el comportamiento de renderización de excepciones integradas de Laravel o Symfony, como `NotFoundHttpException`. Si la clausura proporcionada al método `render` no devuelve un valor, se utilizará la renderización de excepciones predeterminada de Laravel:

```php
use Illuminate\Http\Request;
use Symfony\Component\HttpKernel\Exception\NotFoundHttpException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (NotFoundHttpException $e, Request $request) {
        if ($request->is('api/*')) {
            return response()->json([
                'message' => 'Record not found.'
            ], 404);
        }
    });
})
```

<a name="rendering-exceptions-as-json"></a>
#### Renderización de excepciones como JSON

Al renderizar una excepción, Laravel determinará automáticamente si la excepción debe renderizarse como una respuesta HTML o JSON basándose en el encabezado `Accept` de la solicitud. Si deseas personalizar cómo Laravel determina si debe renderizar respuestas de excepción en HTML o JSON, puedes utilizar el método `shouldRenderJsonWhen`:

```php
use Illuminate\Http\Request;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->shouldRenderJsonWhen(function (Request $request, Throwable $e) {
        if ($request->is('admin/*')) {
            return true;
        }

        return $request->expectsJson();
    });
})
```

<a name="customizing-the-exception-response"></a>
#### Personalizar la respuesta de excepción

En raras ocasiones, es posible que necesites personalizar toda la respuesta HTTP renderizada por el manejador de excepciones de Laravel. Para lograr esto, puedes registrar una clausura de personalización de respuesta usando el método `respond`:

```php
use Symfony\Component\HttpFoundation\Response;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->respond(function (Response $response) {
        if ($response->getStatusCode() === 419) {
            return back()->with([
                'message' => 'The page expired, please try again.',
            ]);
        }

        return $response;
    });
})
```

<a name="renderable-exceptions"></a>
### Excepciones reportables y renderizables

En lugar de definir el comportamiento personalizado de reporte y renderización en el archivo `bootstrap/app.php` de tu aplicación, puedes definir métodos `report` y `render` directamente en las excepciones de tu aplicación. Cuando estos métodos existen, el framework los llamará automáticamente:

```php
<?php

namespace App\Exceptions;

use Exception;
use Illuminate\Http\Request;
use Illuminate\Http\Response;

class InvalidOrderException extends Exception
{
    /**
     * Report the exception.
     */
    public function report(): void
    {
        // ...
    }

    /**
     * Renderizar la excepción como una respuesta HTTP
     */
    public function render(Request $request): Response
    {
        return response(/* ... */);
    }
}
```

Si tu excepción extiende una excepción que ya es renderizable, como una excepción integrada de Laravel o Symfony, puedes devolver `false` desde el método `render` de la excepción para renderizar la respuesta HTTP predeterminada de la excepción:

```php
/**
 * Render the exception as an HTTP response.
 */
public function render(Request $request): Response|bool
{
    if (/*Determinar si la excepción necesita renderizado personalizado*/) {

        return response(/* ... */);
    }

    return false;
}
```

Si tu excepción contiene una lógica de reporte personalizada que solo es necesaria cuando se cumplen determinadas condiciones, es posible que necesites instruir a Laravel para que a veces reporte la excepción utilizando la configuración de manejo de excepciones predeterminada. Para lograr esto, puedes devolver `false` desde el método `report` de la excepción:

```php
/**
 * Report the exception.
 */
public function report(): bool
{
    if (/*Determinar si la excepción necesita reporte personalizado*/) {

        // ...

        return true;
    }

    return false;
}
```

> [!NOTE]
> Puedes indicar el tipo de cualquier dependencia requerida del método `report` y Laravel las inyectará automáticamente en el método mediante el [contenedor de servicios](/docs/{{version}}/container) de Laravel.

<a name="throttling-reported-exceptions"></a>
### Limitación de excepciones reportadas

Si tu aplicación reporta una cantidad muy grande de excepciones, es posible que desees limitar cuántas excepciones se registran realmente o se envían al servicio externo de seguimiento de errores de tu aplicación.

Para aplicar una tasa de muestreo aleatoria a las excepciones, puedes usar el método de excepción `throttle` en el archivo `bootstrap/app.php` de tu aplicación. El método `throttle` recibe un closure que debe devolver una instancia de `Lottery`:

```php
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        return Lottery::odds(1, 1000);
    });
})
```

También es posible muestrear condicionalmente según el tipo de excepción. Si deseas muestrear solo las instancias de una clase de excepción específica, puedes devolver una instancia de `Lottery` solo para esa clase:

```php
use App\Exceptions\ApiMonitoringException;
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof ApiMonitoringException) {
            return Lottery::odds(1, 1000);
        }
    });
})
```

También puedes limitar la tasa de las excepciones registradas o enviadas a un servicio externo de seguimiento de errores devolviendo una instancia de `Limit` en lugar de una de `Lottery`. Esto es útil si deseas protegerte contra ráfagas repentinas de excepciones que inundan tus registros, por ejemplo, cuando un servicio de terceros utilizado por tu aplicación está caído:

```php
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof BroadcastException) {
            return Limit::perMinute(300);
        }
    });
})
```

De forma predeterminada, los límites usarán la clase de la excepción como clave de límite de tasa. Puedes personalizar esto especificando tu propia clave usando el método `by` en `Limit`:

```php
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        if ($e instanceof BroadcastException) {
            return Limit::perMinute(300)->by($e->getMessage());
        }
    });
})
```

Por supuesto, puedes devolver una mezcla de instancias de `Lottery` y `Limit` para diferentes excepciones:

```php
use App\Exceptions\ApiMonitoringException;
use Illuminate\Broadcasting\BroadcastException;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Lottery;
use Throwable;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->throttle(function (Throwable $e) {
        return match (true) {
            $e instanceof BroadcastException => Limit::perMinute(300),
            $e instanceof ApiMonitoringException => Lottery::odds(1, 1000),
            default => Limit::none(),
        };
    });
})
```

<a name="http-exceptions"></a>
## Excepciones HTTP

Algunas excepciones describen códigos de error HTTP del servidor. Por ejemplo, puede tratarse de un error de «página no encontrada» (404), un error de «acceso no autorizado» (401) o incluso de un error 500 generado por el desarrollador. Para generar una respuesta de este tipo desde cualquier lugar de tu aplicación, puedes usar la función auxiliar `abort`:

```php
abort(404);
```

<a name="custom-http-error-pages"></a>
### Páginas de error HTTP personalizadas

Laravel facilita mostrar páginas de error personalizadas para diversos códigos de estado HTTP. Por ejemplo, para personalizar la página de error para los códigos de estado HTTP 404, crea una plantilla de vista `resources/views/errors/404.blade.php`. Esta vista se renderizará para todos los errores 404 generados por tu aplicación. Las vistas dentro de este directorio deben nombrarse para que coincidan con el código de estado HTTP al que corresponden. La instancia de `Symfony\Component\HttpKernel\Exception\HttpException` lanzada por la función `abort` se pasará a la vista como una variable `$exception`:

```blade
<h2>{{ $exception->getMessage() }}</h2>
```

Puedes publicar las plantillas de página de error predeterminadas de Laravel usando el comando Artisan `vendor:publish`. Una vez que las plantillas se hayan publicado, puedes personalizarlas a tu gusto:

```shell
php artisan vendor:publish --tag=laravel-errors
```

<a name="fallback-http-error-pages"></a>
#### Páginas de error HTTP de respaldo

También puedes definir una página de error de "respaldo" (fallback) para una determinada serie de códigos de estado HTTP. Esta página se renderizará si no hay una página correspondiente para el código de estado HTTP específico que ocurrió. Para lograr esto, define una plantilla `4xx.blade.php` y una plantilla `5xx.blade.php` en el directorio `resources/views/errors` de tu aplicación.

Al definir páginas de error de respaldo, estas no afectarán a las respuestas de error `401`, `402`, `403`, `404`, `419`, `429`, `500` y `503`, ya que Laravel tiene páginas internas y dedicadas para estos códigos de estado. Para personalizar las páginas renderizadas para estos códigos de estado, debes definir una página de error personalizada para cada uno de ellos por separado.
