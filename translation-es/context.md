# Contexto

- [Introducción](#introduction)
    - [Cómo funciona](#how-it-works)
- [Capturar el contexto](#capturing-context)
    - [Pilas](#stacks)
- [Recuperar el contexto](#retrieving-context)
    - [Determinar si existe un elemento](#determining-item-existence)
- [Eliminar el contexto](#removing-context)
- [Contexto oculto](#hidden-context)
- [Eventos](#events)
    - [Deshidratación](#dehydrating)
    - [Hidratación](#hydrated)

<a name="introduction"></a>
## Introducción

Las capacidades de "contexto" de Laravel te permiten capturar, recuperar y compartir información a lo largo de las solicitudes, los trabajos y los comandos que se ejecutan en tu aplicación. Esta información capturada también se incluye en los registros escritos por tu aplicación, lo que te brinda una comprensión más profunda del historial de ejecución del código circundante previo a la escritura de una entrada de registro y te permite rastrear los flujos de ejecución en un sistema distribuido.

<a name="how-it-works"></a>
### Cómo funciona

La mejor manera de comprender las capacidades de contexto de Laravel es verlas en acción utilizando las funciones de registro integradas. Para comenzar, puedes [agregar información al contexto](#capturing-context) utilizando la fachada `Context`. En este ejemplo, utilizaremos un [middleware](/docs/{{version}}/middleware) para agregar la URL de la solicitud y un identificador de rastreo único al contexto en cada solicitud entrante:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Str;
use Symfony\Component\HttpFoundation\Response;

class AddContext
{
    /**
     * Manejar una solicitud entrante
     */
    public function handle(Request $request, Closure $next): Response
    {
        Context::add('url', $request->url());
        Context::add('trace_id', Str::uuid()->toString());

        return $next($request);
    }
}
```

La información agregada al contexto se añade automáticamente como metadatos a cualquier [entrada de registro](/docs/{{version}}/logging) que se escriba durante la solicitud. Agregar el contexto como metadatos permite diferenciar la información pasada a entradas de registro individuales de la información compartida a través de `Context`. Por ejemplo, imagina que escribimos la siguiente entrada de registro:

```php
Log::info('User authenticated.', ['auth_id' => Auth::id()]);
```

El registro escrito contendrá el `auth_id` pasado a la entrada de registro, pero también contendrá la `url` y el `trace_id` del contexto como metadatos:

```text
User authenticated. {"auth_id":27} {"url":"https://example.com/login","trace_id":"e04e1a11-e75c-4db3-b5b5-cfef4ef56697"}
```

La información agregada al contexto también está disponible para los trabajos enviados a la cola. Por ejemplo, imagina que enviamos un trabajo `ProcessPodcast` a la cola después de agregar información al contexto:

```php
// En nuestro middleware
Context::add('url', $request->url());
Context::add('trace_id', Str::uuid()->toString());

// En nuestro controlador
ProcessPodcast::dispatch($podcast);
```

Cuando se envía el trabajo, cualquier información almacenada actualmente en el contexto se captura y se comparte con el trabajo. La información capturada luego se hidrata de nuevo en el contexto actual mientras el trabajo se está ejecutando. Entonces, si el método handle de nuestro trabajo escribiera en el registro:

```php
class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    // ...

    /**
     * Ejecutar el trabajo
     */
    public function handle(): void
    {
        Log::info('Processing podcast.', [
            'podcast_id' => $this->podcast->id,
        ]);

        // ...
    }
}
```

La entrada de registro resultante contendría la información que se agregó al contexto durante la solicitud que envió originalmente el trabajo:

```text
Processing podcast. {"podcast_id":95} {"url":"https://example.com/login","trace_id":"e04e1a11-e75c-4db3-b5b5-cfef4ef56697"}
```

Aunque nos hemos centrado en las características integradas relacionadas con el registro del contexto de Laravel, la siguiente documentación ilustrará cómo el contexto te permite compartir información a través del límite entre la solicitud HTTP y el trabajo en cola, e incluso cómo agregar [datos de contexto ocultos](#hidden-context) que no se escriben junto con las entradas de registro.

<a name="capturing-context"></a>
## Capturar el contexto

Puedes almacenar información en el contexto actual utilizando el método `add` de la fachada `Context`:

```php
use Illuminate\Support\Facades\Context;

Context::add('key', 'value');
```

Para agregar varios elementos a la vez, puedes pasar un arreglo asociativo al método `add`:

```php
Context::add([
    'first_key' => 'value',
    'second_key' => 'value',
]);
```

El método `add` sobrescribirá cualquier valor existente que comparta la misma clave. Si solo deseas agregar información al contexto si la clave aún no existe, puedes utilizar el método `addIf`:

```php
Context::add('key', 'first');

Context::get('key');
// "first"

Context::addIf('key', 'second');

Context::get('key');
// "first"
```

Context también proporciona métodos prácticos para incrementar o decrementar una clave determinada. Ambos métodos aceptan al menos un argumento: la clave que se debe rastrear. Se puede proporcionar un segundo argumento para especificar la cantidad en la que se debe incrementar o decrementar la clave:

```php
Context::increment('records_added');
Context::increment('records_added', 5);

Context::decrement('records_added');
Context::decrement('records_added', 5);
```

<a name="conditional-context"></a>
#### Contexto condicional

El método `when` se puede utilizar para agregar datos al contexto según una condición determinada. La primera clausura proporcionada al método `when` se invocará si la condición dada se evalúa como `true`, mientras que la segunda clausura se invocará si la condición se evalúa como `false`:

```php
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\Facades\Context;

Context::when(
    Auth::user()->isAdmin(),
    fn ($context) => $context->add('permissions', Auth::user()->permissions),
    fn ($context) => $context->add('permissions', []),
);
```

<a name="scoped-context"></a>
#### Contexto con alcance

El método `scope` proporciona una manera de modificar temporalmente el contexto durante la ejecución de un callback determinado y restaurar el contexto a su estado original cuando el callback termina de ejecutarse. Además, puedes pasar datos adicionales que deben fusionarse en el contexto (como segundo y tercer argumento) mientras se ejecuta el closure.

```php
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Facades\Log;

Context::add('trace_id', 'abc-999');
Context::addHidden('user_id', 123);

Context::scope(
    function () {
        Context::add('action', 'adding_friend');

        $userId = Context::getHidden('user_id');

        Log::debug("Adding user [{$userId}] to friends list.");
        // Adding user [987] to friends list.  {"trace_id":"abc-999","user_name":"taylor_otwell","action":"adding_friend"}
    },
    data: ['user_name' => 'taylor_otwell'],
    hidden: ['user_id' => 987],
);

Context::all();
// [
//     'trace_id' => 'abc-999',
// ]

Context::allHidden();
// [
//     'user_id' => 123,
// ]
```

> [!WARNING]
> Si un objeto dentro del contexto se modifica dentro del closure con alcance, esa mutación se reflejará fuera del alcance.

<a name="stacks"></a>
### Pilas

Context ofrece la posibilidad de crear "pilas", que son listas de datos almacenados en el orden en que se agregaron. Puedes agregar información a una pila invocando el método `push`:

```php
use Illuminate\Support\Facades\Context;

Context::push('breadcrumbs', 'first_value');

Context::push('breadcrumbs', 'second_value', 'third_value');

Context::get('breadcrumbs');
// [
//     'first_value',
//     'second_value',
//     'third_value',
// ]
```

Las pilas pueden ser útiles para capturar información histórica sobre una solicitud, como los eventos que ocurren en tu aplicación. Por ejemplo, podrías crear un escuchador de eventos para agregar a una pila cada vez que se ejecuta una consulta, capturando el SQL de la consulta y su duración como una tupla:

```php
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Facades\DB;

// In AppServiceProvider.php...
DB::listen(function ($event) {
    Context::push('queries', [$event->time, $event->sql]);
});
```

Puedes determinar si un valor está en una pila utilizando los métodos `stackContains` y `hiddenStackContains`:

```php
if (Context::stackContains('breadcrumbs', 'first_value')) {
    //
}

if (Context::hiddenStackContains('secrets', 'first_value')) {
    //
}
```

Los métodos `stackContains` y `hiddenStackContains` también aceptan una clausura como segundo argumento, lo que permite un mayor control sobre la operación de comparación del valor:

```php
use Illuminate\Support\Facades\Context;
use Illuminate\Support\Str;

return Context::stackContains('breadcrumbs', function ($value) {
    return Str::startsWith($value, 'query_');
});
```

<a name="retrieving-context"></a>
## Recuperar el contexto

Puedes recuperar información del contexto utilizando el método `get` de la fachada `Context`:

```php
use Illuminate\Support\Facades\Context;

$value = Context::get('key');
```

Los métodos `only` y `except` se pueden utilizar para recuperar un subconjunto de la información en el contexto:

```php
$data = Context::only(['first_key', 'second_key']);

$data = Context::except(['first_key']);
```

El método `pull` se puede utilizar para recuperar información del contexto y eliminarla inmediatamente del contexto:

```php
$value = Context::pull('key');
```

Si los datos del contexto están almacenados en una [pila](#stacks), puedes extraer elementos de la pila utilizando el método `pop`:

```php
Context::push('breadcrumbs', 'first_value', 'second_value');

Context::pop('breadcrumbs');
// second_value

Context::get('breadcrumbs');
// ['first_value']
```

Los métodos `remember` y `rememberHidden` se pueden utilizar para recuperar información del contexto, estableciendo el valor del contexto en el valor devuelto por la clausura dada si la información solicitada no existe:

```php
$permissions = Context::remember(
    'user-permissions',
    fn () => $user->permissions,
);
```

Si deseas recuperar toda la información almacenada en el contexto, puedes invocar el método `all`:

```php
$data = Context::all();
```

<a name="determining-item-existence"></a>
### Determinar si existe un elemento

Puedes utilizar los métodos `has` y `missing` para determinar si el contexto tiene algún valor almacenado para la clave dada:

```php
use Illuminate\Support\Facades\Context;

if (Context::has('key')) {
    // ...
}

if (Context::missing('key')) {
    // ...
}
```

El método `has` devolverá `true` independientemente del valor almacenado. Por ejemplo, una clave con un valor `null` se considerará presente:

```php
Context::add('key', null);

Context::has('key');
// true
```

<a name="removing-context"></a>
## Eliminar el contexto

El método `forget` se puede utilizar para eliminar una clave y su valor del contexto actual:

```php
use Illuminate\Support\Facades\Context;

Context::add(['first_key' => 1, 'second_key' => 2]);

Context::forget('first_key');

Context::all();

// ['second_key' => 2]
```

Puedes olvidar varias claves a la vez proporcionando un arreglo al método `forget`:

```php
Context::forget(['first_key', 'second_key']);
```

<a name="hidden-context"></a>
## Contexto oculto

Context ofrece la posibilidad de almacenar datos "ocultos". Esta información oculta no se añade a los registros y no es accesible mediante los métodos de recuperación de datos documentados anteriormente. Context proporciona un conjunto diferente de métodos para interactuar con la información de contexto oculta:

```php
use Illuminate\Support\Facades\Context;

Context::addHidden('key', 'value');

Context::getHidden('key');
// 'value'

Context::get('key');
// null
```

Los métodos "ocultos" reflejan la funcionalidad de los métodos no ocultos documentados anteriormente:

```php
Context::addHidden(/* ... */);
Context::addHiddenIf(/* ... */);
Context::pushHidden(/* ... */);
Context::getHidden(/* ... */);
Context::pullHidden(/* ... */);
Context::popHidden(/* ... */);
Context::onlyHidden(/* ... */);
Context::exceptHidden(/* ... */);
Context::allHidden(/* ... */);
Context::hasHidden(/* ... */);
Context::missingHidden(/* ... */);
Context::forgetHidden(/* ... */);
```

<a name="events"></a>
## Eventos

Context envía dos eventos que te permiten suscribirte al proceso de hidratación y deshidratación del contexto.

Para ilustrar cómo se pueden utilizar estos eventos, imagina que en un middleware de tu aplicación estableces el valor de configuración `app.locale` según el encabezado `Accept-Language` de la solicitud HTTP entrante. Los eventos del contexto te permiten capturar este valor durante la solicitud y restaurarlo cuando se procese el trabajo en cola, asegurando que las notificaciones enviadas mediante la cola tengan el valor correcto de `app.locale`. Podemos utilizar los eventos del contexto y los datos [ocultos](#hidden-context) para lograrlo, como se explica en la documentación siguiente.

<a name="dehydrating"></a>
### Deshidratación

Cada vez que un trabajo se envía a la cola, los datos del contexto se "deshidratan" y se capturan junto con el payload del trabajo. El método `Context::dehydrating` te permite registrar una clausura que se invocará durante el proceso de deshidratación. Dentro de esta clausura, puedes realizar cambios en los datos que se compartirán con el trabajo en cola.

Normalmente, debes registrar los callbacks `dehydrating` dentro del método `boot` de la clase `AppServiceProvider` de tu aplicación:

```php
use Illuminate\Log\Context\Repository;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Context;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Context::dehydrating(function (Repository $context) {
        $context->addHidden('locale', Config::get('app.locale'));
    });
}
```

> [!NOTE]
> No debes utilizar la fachada `Context` dentro del callback `dehydrating`, ya que eso cambiará el contexto del proceso actual. Asegúrate de realizar cambios únicamente en el repositorio pasado al callback.

<a name="hydrated"></a>
### Hidratación

Cada vez que un trabajo en cola comienza a ejecutarse en la cola, cualquier contexto que se haya compartido con el trabajo se "hidratará" de nuevo en el contexto actual. El método `Context::hydrated` te permite registrar un closure que se invocará durante el proceso de hidratación.

Normalmente, debes registrar los callbacks `hydrated` dentro del método `boot` de la clase `AppServiceProvider` de tu aplicación:

```php
use Illuminate\Log\Context\Repository;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Facades\Context;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Context::hydrated(function (Repository $context) {
        if ($context->hasHidden('locale')) {
            Config::set('app.locale', $context->getHidden('locale'));
        }
    });
}
```

> [!NOTE]
> No debes utilizar la fachada `Context` dentro del callback `hydrated`; en su lugar, asegúrate de realizar cambios únicamente en el repositorio pasado al callback.
