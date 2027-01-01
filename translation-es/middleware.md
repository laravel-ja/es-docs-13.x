# Middleware

- [Introducción](#introduction)
- [Definición de middleware](#defining-middleware)
- [Registro de middleware](#registering-middleware)
    - [Middleware global](#global-middleware)
    - [Asignación de middleware a rutas](#assigning-middleware-to-routes)
    - [Grupos de middleware](#middleware-groups)
    - [Alias de middleware](#middleware-aliases)
    - [Ordenamiento de middleware](#sorting-middleware)
- [Parámetros de middleware](#middleware-parameters)
- [Middleware terminable](#terminable-middleware)

<a name="introduction"></a>
## Introducción

Los middleware proporcionan un mecanismo práctico para inspeccionar y filtrar las solicitudes HTTP que entran en tu aplicación. Por ejemplo, Laravel incluye un middleware que verifica que el usuario de tu aplicación esté autenticado. Si el usuario no está autenticado, el middleware lo redirigirá a la pantalla de inicio de sesión de tu aplicación. Sin embargo, si el usuario está autenticado, el middleware permitirá que la solicitud continúe avanzando dentro de la aplicación.

Se pueden escribir middleware adicionales para realizar diversas tareas además de la autenticación. Por ejemplo, un middleware de registro podría registrar todas las solicitudes entrantes de tu aplicación. Laravel incluye diversos middleware, incluidos middleware para la autenticación y la protección contra CSRF; sin embargo, todos los middleware definidos por el usuario suelen estar ubicados en el directorio `app/Http/Middleware` de tu aplicación.

<a name="defining-middleware"></a>
## Definición de middleware

Para crear un nuevo middleware, usa el comando Artisan `make:middleware`:

```shell
php artisan make:middleware EnsureTokenIsValid
```

Este comando colocará una nueva clase `EnsureTokenIsValid` dentro del directorio `app/Http/Middleware` de tu aplicación. En este middleware, solo se permitirá el acceso a la ruta si la entrada `token` proporcionada coincide con un valor especificado. De lo contrario, se redirigirá a los usuarios de vuelta a la URI `/home`:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureTokenIsValid
{
    /**
     * Manejar una solicitud entrante
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        if ($request->input('token') !== 'my-secret-token') {
            return redirect('/home');
        }

        return $next($request);
    }
}
```

Como puedes ver, si el `token` dado no coincide con nuestro token secreto, el middleware devolverá una redirección HTTP al cliente; de lo contrario, la solicitud pasará más adentro de la aplicación. Para pasar la solicitud más profundamente en la aplicación (permitiendo que el middleware "pase"), debes llamar a la devolución de llamada `$next` con `$request`.

Es mejor imaginar el middleware como una serie de "capas" por las que deben pasar las solicitudes HTTP antes de llegar a tu aplicación. Cada capa puede examinar la solicitud e incluso rechazarla por completo.

> [!NOTE]
> Todos los middleware se resuelven a través del [contenedor de servicios](/docs/{{version}}/container), por lo que puedes declarar el tipo de cualquier dependencia que necesites dentro del constructor de un middleware.

<a name="middleware-and-responses"></a>
#### Middleware y respuestas

Por supuesto, un middleware puede realizar tareas antes o después de pasar la solicitud más profundamente en la aplicación. Por ejemplo, el siguiente middleware realizaría alguna tarea **antes** de que la solicitud sea manejada por la aplicación:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class BeforeMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        // Perform action

        return $next($request);
    }
}
```

Sin embargo, este middleware realizaría su tarea **después** de que la solicitud sea manejada por la aplicación:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class AfterMiddleware
{
    public function handle(Request $request, Closure $next): Response
    {
        $response = $next($request);

        // Perform action

        return $response;
    }
}
```

<a name="registering-middleware"></a>
## Registro de middleware

<a name="global-middleware"></a>
### Middleware global

Si quieres que un middleware se ejecute durante cada solicitud HTTP a tu aplicación, puedes agregarlo a la pila de middleware global en el archivo `bootstrap/app.php` de tu aplicación:

```php
use App\Http\Middleware\EnsureTokenIsValid;

->withMiddleware(function (Middleware $middleware): void {
     $middleware->append(EnsureTokenIsValid::class);
})
```

El objeto `$middleware` proporcionado a la clausura `withMiddleware` es una instancia de `Illuminate\Foundation\Configuration\Middleware` y es responsable de administrar el middleware asignado a las rutas de tu aplicación. El método `append` agrega el middleware al final de la lista de middleware global. Si quieres agregar un middleware al principio de la lista, debes usar el método `prepend`.

Si un middleware necesita ejecutarse en un punto específico de la pila de middleware global predeterminada de Laravel, puedes usar los métodos `insertBefore` e `insertAfter`. Ambos métodos aceptan el middleware que ya está en la pila respecto al cual quieres posicionar el nuevo, seguido del middleware que quieres insertar:

```php
use App\Http\Middleware\SanitizeInput;
use App\Http\Middleware\StripCrossOriginReferer;
use Illuminate\Foundation\Http\Middleware\TrimStrings;
use Illuminate\Http\Middleware\TrustProxies;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->insertAfter(TrustProxies::class, StripCrossOriginReferer::class);

    $middleware->insertBefore(TrimStrings::class, SanitizeInput::class);
})
```

También puedes pasar un arreglo de middleware como segundo argumento a cualquiera de los métodos.

> [!WARNING]
> Si el middleware con respecto al cual estás posicionando no forma parte de la pila de middleware global, no se insertará nada.

<a name="manually-managing-laravels-default-global-middleware"></a>
#### Administración manual del middleware global predeterminado de Laravel

Si quieres administrar manualmente la pila de middleware global de Laravel, puedes proporcionar la pila predeterminada de middleware global de Laravel al método `use`. Luego, puedes ajustar la pila de middleware predeterminada según sea necesario:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->use([
        \Illuminate\Http\Middleware\ValidatePathEncoding::class,
        \Illuminate\Foundation\Http\Middleware\InvokeDeferredCallbacks::class,
        // \Illuminate\Http\Middleware\TrustHosts::class,
        \Illuminate\Http\Middleware\TrustProxies::class,
        \Illuminate\Http\Middleware\HandleCors::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestsDuringMaintenance::class,
        \Illuminate\Http\Middleware\ValidatePostSize::class,
        \Illuminate\Foundation\Http\Middleware\TrimStrings::class,
        \Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull::class,
    ]);
})
```

<a name="assigning-middleware-to-routes"></a>
### Asignación de middleware a rutas

Si quieres asignar middleware a rutas específicas, puedes invocar el método `middleware` al definir la ruta:

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::get('/profile', function () {
    // ...
})->middleware(EnsureTokenIsValid::class);
```

Puedes asignar varios middleware a la ruta pasando un arreglo de nombres de middleware al método `middleware`:

```php
Route::get('/', function () {
    // ...
})->middleware([First::class, Second::class]);
```

<a name="excluding-middleware"></a>
#### Exclusión de middleware

Al asignar middleware a un grupo de rutas, ocasionalmente puedes necesitar impedir que el middleware se aplique a una ruta individual dentro del grupo. Puedes lograrlo usando el método `withoutMiddleware`:

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::middleware([EnsureTokenIsValid::class])->group(function () {
    Route::get('/', function () {
        // ...
    });

    Route::get('/profile', function () {
        // ...
    })->withoutMiddleware([EnsureTokenIsValid::class]);
});
```

También puedes excluir un conjunto determinado de middleware de todo un [grupo](/docs/{{version}}/routing#route-groups) de definiciones de ruta:

```php
use App\Http\Middleware\EnsureTokenIsValid;

Route::withoutMiddleware([EnsureTokenIsValid::class])->group(function () {
    Route::get('/profile', function () {
        // ...
    });
});
```

El método `withoutMiddleware` solo puede eliminar el middleware de ruta y no se aplica al [middleware global](#global-middleware).

<a name="middleware-groups"></a>
### Grupos de middleware

A veces puedes querer agrupar varios middleware bajo una sola clave para facilitar su asignación a las rutas. Puedes lograrlo usando el método `appendToGroup` dentro del archivo `bootstrap/app.php` de tu aplicación:

```php
use App\Http\Middleware\First;
use App\Http\Middleware\Second;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->appendToGroup('group-name', [
        First::class,
        Second::class,
    ]);

    $middleware->prependToGroup('group-name', [
        First::class,
        Second::class,
    ]);
})
```

Los grupos de middleware pueden asignarse a rutas y acciones del controlador utilizando la misma sintaxis que el middleware individual:

```php
Route::get('/', function () {
    // ...
})->middleware('group-name');

Route::middleware(['group-name'])->group(function () {
    // ...
});
```

<a name="laravels-default-middleware-groups"></a>
#### Grupos de middleware predeterminados de Laravel

Laravel incluye grupos de middleware `web` y `api` predefinidos que contienen middleware común que quizá quieras aplicar a tus rutas web y de API. Recuerda que Laravel aplica automáticamente estos grupos de middleware a los archivos correspondientes `routes/web.php` y `routes/api.php`:

<div class="overflow-auto">

| El grupo de middleware `web`                                |
| --------------------------------------------------------- |
| `Illuminate\Cookie\Middleware\EncryptCookies`             |
| `Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse` |
| `Illuminate\Session\Middleware\StartSession`              |
| `Illuminate\View\Middleware\ShareErrorsFromSession`       |
| `Illuminate\Foundation\Http\Middleware\PreventRequestForgery` |
| `Illuminate\Routing\Middleware\SubstituteBindings`        |

</div>

<div class="overflow-auto">

| El grupo de middleware `api`                         |
| -------------------------------------------------- |
| `Illuminate\Routing\Middleware\SubstituteBindings` |

</div>

Si quieres agregar o anteponer middleware a estos grupos, puedes usar los métodos `web` y `api` dentro del archivo `bootstrap/app.php` de tu aplicación. Los métodos `web` y `api` son alternativas convenientes al método `appendToGroup`:

```php
use App\Http\Middleware\EnsureTokenIsValid;
use App\Http\Middleware\EnsureUserIsSubscribed;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        EnsureUserIsSubscribed::class,
    ]);

    $middleware->api(prepend: [
        EnsureTokenIsValid::class,
    ]);
})
```

Incluso puedes reemplazar una de las entradas de los grupos de middleware predeterminados de Laravel por un middleware personalizado propio:

```php
use App\Http\Middleware\StartCustomSession;
use Illuminate\Session\Middleware\StartSession;

$middleware->web(replace: [
    StartSession::class => StartCustomSession::class,
]);
```

O bien, puedes eliminar por completo un middleware:

```php
$middleware->web(remove: [
    StartSession::class,
]);
```

Si necesitas que un middleware se ejecute en una posición particular dentro de un grupo, puedes usar los métodos `insertBeforeInGroup` e `insertAfterInGroup`:

```php
use App\Http\Middleware\EnsureUserIsSubscribed;
use Illuminate\Session\Middleware\StartSession;

$middleware->insertAfterInGroup('web', StartSession::class, EnsureUserIsSubscribed::class);
```

<a name="manually-managing-laravels-default-middleware-groups"></a>
#### Administración manual de los grupos de middleware predeterminados de Laravel

Si quieres administrar manualmente todo el middleware dentro de los grupos de middleware predeterminados `web` y `api` de Laravel, puedes redefinir los grupos por completo. El ejemplo siguiente definirá los grupos de middleware `web` y `api` con su middleware predeterminado, lo que te permitirá personalizarlos según sea necesario:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->group('web', [
        \Illuminate\Cookie\Middleware\EncryptCookies::class,
        \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
        \Illuminate\Session\Middleware\StartSession::class,
        \Illuminate\View\Middleware\ShareErrorsFromSession::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestForgery::class,
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
        // \Illuminate\Session\Middleware\AuthenticateSession::class,
    ]);

    $middleware->group('api', [
        // \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
        // 'throttle:api',
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
    ]);
})
```

> [!NOTE]
> De forma predeterminada, el archivo `bootstrap/app.php` aplica automáticamente los grupos de middleware `web` y `api` a los archivos correspondientes `routes/web.php` y `routes/api.php` de tu aplicación.

<a name="middleware-aliases"></a>
### Alias de middleware

Puedes asignar alias a los middleware en el archivo `bootstrap/app.php` de tu aplicación. Los alias de middleware te permiten definir un alias corto para una clase de middleware determinada, lo cual puede ser especialmente útil para middleware con nombres de clase largos:

```php
use App\Http\Middleware\EnsureUserIsSubscribed;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'subscribed' => EnsureUserIsSubscribed::class
    ]);
})
```

Una vez que el alias de middleware se haya definido en el archivo `bootstrap/app.php` de tu aplicación, puedes usar el alias al asignar el middleware a las rutas:

```php
Route::get('/profile', function () {
    // ...
})->middleware('subscribed');
```

Para mayor comodidad, algunos de los middleware integrados de Laravel tienen alias de forma predeterminada. Por ejemplo, el middleware `auth` es un alias del middleware `Illuminate\Auth\Middleware\Authenticate`. A continuación se muestra una lista de los alias de middleware predeterminados:

<div class="overflow-auto">

| Alias              | Middleware                                                                                                    |
| ------------------ | ------------------------------------------------------------------------------------------------------------- |
| `auth`             | `Illuminate\Auth\Middleware\Authenticate`                                                                     |
| `auth.basic`       | `Illuminate\Auth\Middleware\AuthenticateWithBasicAuth`                                                        |
| `auth.session`     | `Illuminate\Session\Middleware\AuthenticateSession`                                                           |
| `cache.headers`    | `Illuminate\Http\Middleware\SetCacheHeaders`                                                                  |
| `can`              | `Illuminate\Auth\Middleware\Authorize`                                                                        |
| `guest`            | `Illuminate\Auth\Middleware\RedirectIfAuthenticated`                                                          |
| `password.confirm` | `Illuminate\Auth\Middleware\RequirePassword`                                                                  |
| `precognitive`     | `Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests`                                            |
| `signed`           | `Illuminate\Routing\Middleware\ValidateSignature`                                                             |
| `subscribed`       | `\Spark\Http\Middleware\VerifyBillableIsSubscribed`                                                           |
| `throttle`         | `Illuminate\Routing\Middleware\ThrottleRequests` o `Illuminate\Routing\Middleware\ThrottleRequestsWithRedis` |
| `verified`         | `Illuminate\Auth\Middleware\EnsureEmailIsVerified`                                                            |

</div>

<a name="sorting-middleware"></a>
### Ordenamiento de middleware

En raras ocasiones, puedes necesitar que tu middleware se ejecute en un orden específico pero no tener control sobre su orden cuando se asigna a la ruta. En estas situaciones, puedes especificar la prioridad de tu middleware usando el método `priority` en el archivo `bootstrap/app.php` de tu aplicación:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->priority([
        \Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests::class,
        \Illuminate\Cookie\Middleware\EncryptCookies::class,
        \Illuminate\Cookie\Middleware\AddQueuedCookiesToResponse::class,
        \Illuminate\Session\Middleware\StartSession::class,
        \Illuminate\View\Middleware\ShareErrorsFromSession::class,
        \Illuminate\Foundation\Http\Middleware\PreventRequestForgery::class,
        \Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful::class,
        \Illuminate\Routing\Middleware\ThrottleRequests::class,
        \Illuminate\Routing\Middleware\ThrottleRequestsWithRedis::class,
        \Illuminate\Routing\Middleware\SubstituteBindings::class,
        \Illuminate\Contracts\Auth\Middleware\AuthenticatesRequests::class,
        \Illuminate\Auth\Middleware\Authorize::class,
    ]);
})
```

Si quieres agregar middleware a la lista de prioridades existente sin reemplazarla, puedes usar los métodos `prependToPriorityList` o `appendToPriorityList`. El método `prependToPriorityList` inserta el middleware dado antes de otro middleware, mientras que el método `appendToPriorityList` lo inserta después de otro middleware:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->prependToPriorityList(
        before: \Illuminate\Routing\Middleware\SubstituteBindings::class,
        prepend: \App\Http\Middleware\EnsureTokenIsValid::class,
    );

    $middleware->appendToPriorityList(
        after: \Illuminate\Routing\Middleware\SubstituteBindings::class,
        append: \App\Http\Middleware\EnsureUserIsSubscribed::class,
    );
})
```

Los argumentos `before` y `after` también pueden ser un arreglo de clases de middleware.

<a name="middleware-parameters"></a>
## Parámetros de middleware

El middleware también puede recibir parámetros adicionales. Por ejemplo, si tu aplicación necesita verificar que el usuario autenticado tenga un "rol" determinado antes de realizar una acción determinada, podrías crear un middleware `EnsureUserHasRole` que reciba un nombre de rol como argumento adicional.

Los parámetros adicionales del middleware se pasarán al middleware después del argumento `$next`:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureUserHasRole
{
    /**
     * Manejar una solicitud entrante
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next, string $role): Response
    {
        if (! $request->user()->hasRole($role)) {
            // Redirect...
        }

        return $next($request);
    }
}
```

Los parámetros del middleware pueden especificarse al definir la ruta separando el nombre del middleware y los parámetros con un `:`:

```php
use App\Http\Middleware\EnsureUserHasRole;

Route::put('/post/{id}', function (string $id) {
    // ...
})->middleware(EnsureUserHasRole::class.':editor');
```

Varios parámetros pueden delimitarse con comas:

```php
Route::put('/post/{id}', function (string $id) {
    // ...
})->middleware(EnsureUserHasRole::class.':editor,publisher');
```

<a name="terminable-middleware"></a>
## Middleware terminable

A veces, un middleware puede necesitar hacer algún trabajo después de que la respuesta HTTP se haya enviado al navegador. Si defines un método `terminate` en tu middleware y tu servidor web está usando [FastCGI](https://www.php.net/manual/en/install.fpm.php), el método `terminate` se llamará automáticamente después de que la respuesta se envíe al navegador:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class TerminatingMiddleware
{
    /**
     * Manejar una solicitud entrante
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        return $next($request);
    }

    /**
     * Manejar tareas después de que la respuesta se haya enviado al navegador
     */
    public function terminate(Request $request, Response $response): void
    {
        // ...
    }
}
```

El método `terminate` debe recibir tanto la solicitud como la respuesta. Una vez que hayas definido un middleware terminable, debes agregarlo a la lista de rutas o al middleware global en el archivo `bootstrap/app.php` de tu aplicación.

Al llamar al método `terminate` en tu middleware, Laravel resolverá una instancia nueva del middleware desde el [contenedor de servicios](/docs/{{version}}/container). Si quieres usar la misma instancia de middleware cuando se llamen los métodos `handle` y `terminate`, registra el middleware con el contenedor usando el método `singleton` del contenedor. Normalmente, esto debe hacerse en el método `register` de tu `AppServiceProvider`:

```php
use App\Http\Middleware\TerminatingMiddleware;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->singleton(TerminatingMiddleware::class);
}
```
