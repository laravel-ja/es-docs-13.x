# Fachadas

- [Introducción](#introduction)
- [Cuándo utilizar fachadas](#when-to-use-facades)
    - [Facades vs. inyección de dependencias](#facades-vs-dependency-injection)
    - [Facades vs. funciones auxiliares](#facades-vs-helper-functions)
- [Cómo funcionan las fachadas](#how-facades-work)
- [Fachadas en tiempo real](#real-time-facades)
- [Referencia de clases de fachadas](#facade-class-reference)

<a name="introduction"></a>
## Introducción

En toda la documentación de Laravel, verás ejemplos de código que interactúa con las funciones de Laravel mediante "fachadas". Las fachadas proporcionan una interfaz "estática" para las clases que están disponibles en el [contenedor de servicios](/docs/{{version}}/container) de la aplicación. Laravel incluye muchas fachadas que proporcionan acceso a casi todas las funciones de Laravel.

Las fachadas de Laravel funcionan como "proxies estáticos" hacia las clases subyacentes del contenedor de servicios, lo que ofrece una sintaxis concisa y expresiva, manteniendo a la vez una mayor capacidad de prueba y flexibilidad que los métodos estáticos tradicionales. No hay ningún problema si no entiendes por completo cómo funcionan las fachadas: simplemente déjate llevar y continúa aprendiendo sobre Laravel.

Todas las fachadas de Laravel están definidas en el espacio de nombres `Illuminate\Support\Facades`. Por lo tanto, podemos acceder fácilmente a una fachada de la siguiente manera:

```php
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Route;

Route::get('/cache', function () {
    return Cache::get('key');
});
```

En toda la documentación de Laravel, muchos de los ejemplos utilizarán fachadas para demostrar diversas funciones del framework.

<a name="helper-functions"></a>
#### Funciones auxiliares

Para complementar las fachadas, Laravel ofrece una variedad de "funciones auxiliares" globales que facilitan aún más la interacción con las funciones habituales de Laravel. Algunas de las funciones auxiliares comunes con las que puedes interactuar son `view`, `response`, `url`, `config` y más. Cada función auxiliar ofrecida por Laravel está documentada junto con su función correspondiente; sin embargo, una lista completa está disponible en la [documentación de funciones auxiliares](/docs/{{version}}/helpers) dedicada.

Por ejemplo, en lugar de utilizar la fachada `Illuminate\Support\Facades\Response` para generar una respuesta JSON, podemos utilizar simplemente la función `response`. Como las funciones auxiliares están disponibles de forma global, no necesitas importar ninguna clase para utilizarlas:

```php
use Illuminate\Support\Facades\Response;

Route::get('/users', function () {
    return Response::json([
        // ...
    ]);
});

Route::get('/users', function () {
    return response()->json([
        // ...
    ]);
});
```

<a name="when-to-use-facades"></a>
## Cuándo utilizar fachadas

Las fachadas tienen muchas ventajas. Proporcionan una sintaxis concisa y fácil de recordar que te permite utilizar las funciones de Laravel sin tener que memorizar nombres largos de clases que deben inyectarse o configurarse manualmente. Además, gracias al uso particular que hacen de los métodos dinámicos de PHP, son fáciles de probar.

Sin embargo, hay que tener cierto cuidado al utilizar fachadas. El principal peligro de las fachadas es la "expansión del alcance" de la clase. Como las fachadas son muy fáciles de utilizar y no requieren inyección, puede resultar fácil permitir que tus clases sigan creciendo y utilizar muchas fachadas en una sola clase. Con la inyección de dependencias, este riesgo se mitiga gracias a la retroalimentación visual que te proporciona un constructor grande cuando tu clase está creciendo demasiado. Por lo tanto, al utilizar fachadas, presta especial atención al tamaño de tu clase para que su ámbito de responsabilidad se mantenga reducido. Si tu clase se está haciendo demasiado grande, considera dividirla en varias clases más pequeñas.

<a name="facades-vs-dependency-injection"></a>
### Fachadas vs. inyección de dependencias

Uno de los principales beneficios de la inyección de dependencias es la posibilidad de intercambiar las implementaciones de la clase inyectada. Esto resulta útil durante las pruebas, ya que puedes inyectar un mock o un stub y comprobar que se han llamado diversos métodos en el stub.

Normalmente, no sería posible crear un mock o un stub de un método de clase realmente estático. Sin embargo, como las fachadas utilizan métodos dinámicos para delegar las llamadas a métodos a los objetos resueltos desde el contenedor de servicios, en realidad podemos probar las fachadas del mismo modo que probaríamos una instancia de clase inyectada. Por ejemplo, dada la siguiente ruta:

```php
use Illuminate\Support\Facades\Cache;

Route::get('/cache', function () {
    return Cache::get('key');
});
```

Utilizando los métodos de prueba de fachadas de Laravel, podemos escribir la siguiente prueba para verificar que el método `Cache::get` fue llamado con el argumento que esperábamos:

```php tab=Pest
use Illuminate\Support\Facades\Cache;

test('basic example', function () {
    Cache::shouldReceive('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/cache');

    $response->assertSee('value');
});
```

```php tab=PHPUnit
use Illuminate\Support\Facades\Cache;

/**
 * A basic functional test example.
 */
public function test_basic_example(): void
{
    Cache::shouldReceive('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/cache');

    $response->assertSee('value');
}
```

<a name="facades-vs-helper-functions"></a>
### Fachadas vs. funciones auxiliares

Además de las fachadas, Laravel incluye una variedad de funciones "auxiliares" que pueden realizar tareas habituales, como generar vistas, disparar eventos, despachar trabajos o enviar respuestas HTTP. Muchas de estas funciones auxiliares realizan la misma función que una fachada correspondiente. Por ejemplo, esta llamada a una fachada y esta llamada a una función auxiliar son equivalentes:

```php
return Illuminate\Support\Facades\View::make('profile');

return view('profile');
```

No hay absolutamente ninguna diferencia práctica entre las fachadas y las funciones auxiliares. Al utilizar funciones auxiliares, aún puedes probarlas exactamente como lo harías con la fachada correspondiente. Por ejemplo, dada la siguiente ruta:

```php
Route::get('/cache', function () {
    return cache('key');
});
```

La función auxiliar `cache` llamará al método `get` en la clase subyacente a la fachada `Cache`. Por lo tanto, aunque estemos utilizando la función auxiliar, podemos escribir la siguiente prueba para verificar que el método fue llamado con el argumento que esperábamos:

```php
use Illuminate\Support\Facades\Cache;

/**
 * A basic functional test example.
 */
public function test_basic_example(): void
{
    Cache::shouldReceive('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/cache');

    $response->assertSee('value');
}
```

<a name="how-facades-work"></a>
## Cómo funcionan las fachadas

En una aplicación de Laravel, una fachada es una clase que proporciona acceso a un objeto del contenedor. El mecanismo que hace que esto funcione está en la clase `Facade`. Las fachadas de Laravel, y cualquier fachada personalizada que crees, extenderán la clase base `Illuminate\Support\Facades\Facade`.

La clase base `Facade` utiliza el método mágico `__callStatic()` para delegar las llamadas realizadas desde tu fachada a un objeto resuelto desde el contenedor. En el ejemplo siguiente, se realiza una llamada al sistema de caché de Laravel. Al echar un vistazo a este código, podría suponerse que se está llamando al método estático `get` en la clase `Cache`:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Cache;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for the given user.
     */
    public function showProfile(string $id): View
    {
        $user = Cache::get('user:'.$id);

        return view('profile', ['user' => $user]);
    }
}
```

Observa que cerca del inicio del archivo estamos "importando" la fachada `Cache`. Esta fachada funciona como un proxy para acceder a la implementación subyacente de la interfaz `Illuminate\Contracts\Cache\Factory`. Cualquier llamada que realicemos utilizando la fachada se pasará a la instancia subyacente del servicio de caché de Laravel.

Si observas esa clase `Illuminate\Support\Facades\Cache`, verás que no existe ningún método estático `get`:

```php
class Cache extends Facade
{
    /**
     * Get the registered name of the component.
     */
    protected static function getFacadeAccessor(): string
    {
        return 'cache';
    }
}
```

En su lugar, la fachada `Cache` extiende la clase base `Facade` y define el método `getFacadeAccessor()`. La función de este método es devolver el nombre de un enlace del contenedor de servicios. Cuando un usuario hace referencia a cualquier método estático en la fachada `Cache`, Laravel resuelve el enlace `cache` desde el [contenedor de servicios](/docs/{{version}}/container) y ejecuta el método solicitado (en este caso, `get`) sobre ese objeto.

<a name="real-time-facades"></a>
## Fachadas en tiempo real

Al utilizar fachadas en tiempo real, puedes tratar cualquier clase de tu aplicación como si fuera una fachada. Para ilustrar cómo se puede utilizar esto, primero examinemos algo de código que no utiliza fachadas en tiempo real. Por ejemplo, supongamos que nuestro modelo `Podcast` tiene un método `publish`. Sin embargo, para publicar el podcast, necesitamos inyectar una instancia de `Publisher`:

```php
<?php

namespace App\Models;

use App\Contracts\Publisher;
use Illuminate\Database\Eloquent\Model;

class Podcast extends Model
{
    /**
     * Publish the podcast.
     */
    public function publish(Publisher $publisher): void
    {
        $this->update(['publishing' => now()]);

        $publisher->publish($this);
    }
}
```

Inyectar una implementación del publisher en el método nos permite probar fácilmente el método de forma aislada, ya que podemos crear un mock del publisher inyectado. Sin embargo, esto requiere pasar siempre una instancia del publisher cada vez que llamamos al método `publish`. Al utilizar fachadas en tiempo real, podemos mantener la misma capacidad de prueba sin necesidad de pasar explícitamente una instancia de `Publisher`. Para generar una fachada en tiempo real, antepón el espacio de nombres de la clase importada con `Facades`:

```php
<?php

namespace App\Models;

use App\Contracts\Publisher; // [tl! remove]
use Facades\App\Contracts\Publisher; // [tl! add]
use Illuminate\Database\Eloquent\Model;

class Podcast extends Model
{
    /**
     * Publish the podcast.
     */
    public function publish(Publisher $publisher): void // [tl! remove]
    public function publish(): void // [tl! add]
    {
        $this->update(['publishing' => now()]);

        $publisher->publish($this); // [tl! remove]
        Publisher::publish($this); // [tl! add]
    }
}
```

Cuando se utiliza la fachada en tiempo real, la implementación del publisher se resolverá desde el contenedor de servicios utilizando la parte del nombre de la interfaz o de la clase que aparece después del prefijo `Facades`. Al realizar pruebas, podemos utilizar los auxiliares de prueba de fachadas integrados de Laravel para crear un mock de esta llamada a método:

```php tab=Pest
<?php

use App\Models\Podcast;
use Facades\App\Contracts\Publisher;
use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);

test('podcast can be published', function () {
    $podcast = Podcast::factory()->create();

    Publisher::shouldReceive('publish')->once()->with($podcast);

    $podcast->publish();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Models\Podcast;
use Facades\App\Contracts\Publisher;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PodcastTest extends TestCase
{
    use RefreshDatabase;

    /**
     * A test example.
     */
    public function test_podcast_can_be_published(): void
    {
        $podcast = Podcast::factory()->create();

        Publisher::shouldReceive('publish')->once()->with($podcast);

        $podcast->publish();
    }
}
```

<a name="facade-class-reference"></a>
## Referencia de clases de fachadas

A continuación encontrarás cada fachada y su clase subyacente. Esta es una herramienta útil para consultar rápidamente la documentación de la API de una raíz de fachada determinada. La clave del [enlace del contenedor de servicios](/docs/{{version}}/container) también se incluye cuando corresponde.

<div class="overflow-auto">

| Fachada | Clase | Enlace del contenedor de servicios |
| --- | --- | --- |
| App | [Illuminate\Foundation\Application](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Application.html) | `app` |
| Artisan | [Illuminate\Contracts\Console\Kernel](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Console/Kernel.html) | &nbsp; |
| Auth (Instancia) | [Illuminate\Contracts\Auth\Guard](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Auth/Guard.html) | `auth.driver` |
| Auth | [Illuminate\Auth\AuthManager](https://api.laravel.com/docs/{{version}}/Illuminate/Auth/AuthManager.html) | `auth` |
| Blade | [Illuminate\View\Compilers\BladeCompiler](https://api.laravel.com/docs/{{version}}/Illuminate/View/Compilers/BladeCompiler.html) | `blade.compiler` |
| Broadcast (Instancia) | [Illuminate\Contracts\Broadcasting\Broadcaster](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Broadcasting/Broadcaster.html) | &nbsp; |
| Broadcast | [Illuminate\Contracts\Broadcasting\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Broadcasting/Factory.html) | &nbsp; |
| Bus | [Illuminate\Contracts\Bus\Dispatcher](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Bus/Dispatcher.html) | &nbsp; |
| Cache (Instancia) | [Illuminate\Cache\Repository](https://api.laravel.com/docs/{{version}}/Illuminate/Cache/Repository.html) | `cache.store` |
| Cache | [Illuminate\Cache\CacheManager](https://api.laravel.com/docs/{{version}}/Illuminate/Cache/CacheManager.html) | `cache` |
| Cloud | [Illuminate\Foundation\Cloud\CloudManager](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Cloud/CloudManager.html) | &nbsp; |
| Config | [Illuminate\Config\Repository](https://api.laravel.com/docs/{{version}}/Illuminate/Config/Repository.html) | `config` |
| Context | [Illuminate\Log\Context\Repository](https://api.laravel.com/docs/{{version}}/Illuminate/Log/Context/Repository.html) | &nbsp; |
| Cookie | [Illuminate\Cookie\CookieJar](https://api.laravel.com/docs/{{version}}/Illuminate/Cookie/CookieJar.html) | `cookie` |
| Crypt | [Illuminate\Encryption\Encrypter](https://api.laravel.com/docs/{{version}}/Illuminate/Encryption/Encrypter.html) | `encrypter` |
| Date | [Illuminate\Support\DateFactory](https://api.laravel.com/docs/{{version}}/Illuminate/Support/DateFactory.html) | `date` |
| DB (Instancia) | [Illuminate\Database\Connection](https://api.laravel.com/docs/{{version}}/Illuminate/Database/Connection.html) | `db.connection` |
| DB | [Illuminate\Database\DatabaseManager](https://api.laravel.com/docs/{{version}}/Illuminate/Database/DatabaseManager.html) | `db` |
| Event | [Illuminate\Events\Dispatcher](https://api.laravel.com/docs/{{version}}/Illuminate/Events/Dispatcher.html) | `events` |
| Exceptions (Instancia) | [Illuminate\Contracts\Debug\ExceptionHandler](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Debug/ExceptionHandler.html) | &nbsp; |
| Exceptions | [Illuminate\Foundation\Exceptions\Handler](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Exceptions/Handler.html) | &nbsp; |
| File | [Illuminate\Filesystem\Filesystem](https://api.laravel.com/docs/{{version}}/Illuminate/Filesystem/Filesystem.html) | `files` |
| Gate | [Illuminate\Contracts\Auth\Access\Gate](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Auth/Access/Gate.html) | &nbsp; |
| Hash | [Illuminate\Contracts\Hashing\Hasher](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Hashing/Hasher.html) | `hash` |
| Http | [Illuminate\Http\Client\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Http/Client/Factory.html) | &nbsp; |
| Lang | [Illuminate\Translation\Translator](https://api.laravel.com/docs/{{version}}/Illuminate/Translation/Translator.html) | `translator` |
| Log | [Illuminate\Log\LogManager](https://api.laravel.com/docs/{{version}}/Illuminate/Log/LogManager.html) | `log` |
| Mail (Instancia) | [Illuminate\Mail\Mailer](https://api.laravel.com/docs/{{version}}/Illuminate/Mail/Mailer.html) | `mailer` |
| Mail | [Illuminate\Mail\MailManager](https://api.laravel.com/docs/{{version}}/Illuminate/Mail/MailManager.html) | `mail.manager` |
| Notification | [Illuminate\Notifications\ChannelManager](https://api.laravel.com/docs/{{version}}/Illuminate/Notifications/ChannelManager.html) | &nbsp; |
| Password (Instancia) | [Illuminate\Auth\Passwords\PasswordBroker](https://api.laravel.com/docs/{{version}}/Illuminate/Auth/Passwords/PasswordBroker.html) | `auth.password.broker` |
| Password | [Illuminate\Auth\Passwords\PasswordBrokerManager](https://api.laravel.com/docs/{{version}}/Illuminate/Auth/Passwords/PasswordBrokerManager.html) | `auth.password` |
| Pipeline (Instancia) | [Illuminate\Pipeline\Pipeline](https://api.laravel.com/docs/{{version}}/Illuminate/Pipeline/Pipeline.html) | &nbsp; |
| Process | [Illuminate\Process\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Process/Factory.html) | &nbsp; |
| Queue (Clase base) | [Illuminate\Queue\Queue](https://api.laravel.com/docs/{{version}}/Illuminate/Queue/Queue.html) | &nbsp; |
| Queue (Instancia) | [Illuminate\Contracts\Queue\Queue](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Queue/Queue.html) | `queue.connection` |
| Queue | [Illuminate\Queue\QueueManager](https://api.laravel.com/docs/{{version}}/Illuminate/Queue/QueueManager.html) | `queue` |
| RateLimiter | [Illuminate\Cache\RateLimiter](https://api.laravel.com/docs/{{version}}/Illuminate/Cache/RateLimiter.html) | &nbsp; |
| Redirect | [Illuminate\Routing\Redirector](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Redirector.html) | `redirect` |
| Redis (Instancia) | [Illuminate\Redis\Connections\Connection](https://api.laravel.com/docs/{{version}}/Illuminate/Redis/Connections/Connection.html) | `redis.connection` |
| Redis | [Illuminate\Redis\RedisManager](https://api.laravel.com/docs/{{version}}/Illuminate/Redis/RedisManager.html) | `redis` |
| Request | [Illuminate\Http\Request](https://api.laravel.com/docs/{{version}}/Illuminate/Http/Request.html) | `request` |
| Response (Instancia) | [Illuminate\Http\Response](https://api.laravel.com/docs/{{version}}/Illuminate/Http/Response.html) | &nbsp; |
| Response | [Illuminate\Contracts\Routing\ResponseFactory](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Routing/ResponseFactory.html) | &nbsp; |
| Route | [Illuminate\Routing\Router](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Router.html) | `router` |
| Schedule | [Illuminate\Console\Scheduling\Schedule](https://api.laravel.com/docs/{{version}}/Illuminate/Console/Scheduling/Schedule.html) | &nbsp; |
| Schema | [Illuminate\Database\Schema\Builder](https://api.laravel.com/docs/{{version}}/Illuminate/Database/Schema/Builder.html) | &nbsp; |
| Session (Instancia) | [Illuminate\Session\Store](https://api.laravel.com/docs/{{version}}/Illuminate/Session/Store.html) | `session.store` |
| Session | [Illuminate\Session\SessionManager](https://api.laravel.com/docs/{{version}}/Illuminate/Session/SessionManager.html) | `session` |
| Storage (Instancia) | [Illuminate\Contracts\Filesystem\Filesystem](https://api.laravel.com/docs/{{version}}/Illuminate/Contracts/Filesystem/Filesystem.html) | `filesystem.disk` |
| Storage | [Illuminate\Filesystem\FilesystemManager](https://api.laravel.com/docs/{{version}}/Illuminate/Filesystem/FilesystemManager.html) | `filesystem` |
| URL | [Illuminate\Routing\UrlGenerator](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/UrlGenerator.html) | `url` |
| Validator (Instancia) | [Illuminate\Validation\Validator](https://api.laravel.com/docs/{{version}}/Illuminate/Validation/Validator.html) | &nbsp; |
| Validator | [Illuminate\Validation\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/Validation/Factory.html) | `validator` |
| View (Instancia) | [Illuminate\View\View](https://api.laravel.com/docs/{{version}}/Illuminate/View/View.html) | &nbsp; |
| View | [Illuminate\View\Factory](https://api.laravel.com/docs/{{version}}/Illuminate/View/Factory.html) | `view` |
| Vite | [Illuminate\Foundation\Vite](https://api.laravel.com/docs/{{version}}/Illuminate/Foundation/Vite.html) | &nbsp; |

</div>
