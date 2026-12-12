# Simulación

- [Introducción](#introduction)
- [Simulación de objetos](#mocking-objects)
- [Simulación de facades](#mocking-facades)
    - [Espías de facades](#facade-spies)
- [Interacción con el tiempo](#interacting-with-time)

<a name="introduction"></a>
## Introducción

Al probar aplicaciones de Laravel, es posible que desees "simular" ciertos aspectos de tu aplicación para que no se ejecuten realmente durante una prueba determinada. Por ejemplo, al probar un controlador que despacha un evento, es posible que desees simular los listeners de eventos para que no se ejecuten realmente durante la prueba. Esto te permite probar únicamente la respuesta HTTP del controlador sin preocuparte por la ejecución de los listeners de eventos, ya que los listeners de eventos se pueden probar en su propio caso de prueba.

Laravel proporciona métodos útiles para simular eventos, trabajos y otras facades de forma inmediata. Estos helpers proporcionan principalmente una capa de conveniencia sobre Mockery, para que no tengas que realizar manualmente llamadas complicadas a métodos de Mockery.

<a name="mocking-objects"></a>
## Simulación de objetos

Al simular un objeto que se va a inyectar en tu aplicación mediante el [contenedor de servicios](/docs/{{version}}/container) de Laravel, deberás vincular tu instancia simulada en el contenedor como una vinculación `instance`. Esto indicará al contenedor que use tu instancia simulada del objeto en lugar de construir el objeto en sí:

```php tab=Pest
use App\Service;
use Mockery;
use Mockery\MockInterface;

test('something can be mocked', function () {
    $this->instance(
        Service::class,
        Mockery::mock(Service::class, function (MockInterface $mock) {
            $mock->expects('process');
        })
    );
});
```

```php tab=PHPUnit
use App\Service;
use Mockery;
use Mockery\MockInterface;

public function test_something_can_be_mocked(): void
{
    $this->instance(
        Service::class,
        Mockery::mock(Service::class, function (MockInterface $mock) {
            $mock->expects('process');
        })
    );
}
```

Para que esto sea más cómodo, puedes usar el método `mock` que proporciona la clase base de casos de prueba de Laravel. Por ejemplo, el siguiente ejemplo es equivalente al ejemplo anterior:

```php
use App\Service;
use Mockery\MockInterface;

$mock = $this->mock(Service::class, function (MockInterface $mock) {
    $mock->expects('process');
});
```

Puedes usar el método `partialMock` cuando solo necesites simular algunos métodos de un objeto. Los métodos que no se simulan se ejecutarán normalmente al llamarlos:

```php
use App\Service;
use Mockery\MockInterface;

$mock = $this->partialMock(Service::class, function (MockInterface $mock) {
    $mock->expects('process');
});
```

Del mismo modo, si quieres [espiar](http://docs.mockery.io/en/latest/reference/spies.html) un objeto, la clase base de casos de prueba de Laravel ofrece un método `spy` como un envoltorio cómodo alrededor del método `Mockery::spy`. Los espías son similares a las simulaciones; sin embargo, los espías registran cualquier interacción entre el espía y el código que se está probando, lo que te permite hacer afirmaciones después de que el código se ejecute:

```php
use App\Service;

$spy = $this->spy(Service::class);

// ...

$spy->shouldHaveReceived('process');
```

<a name="mocking-facades"></a>
## Simulación de facades

A diferencia de las llamadas tradicionales a métodos estáticos, las [facades](/docs/{{version}}/facades) (incluidas las [facades en tiempo real](/docs/{{version}}/facades#real-time-facades)) se pueden simular. Esto proporciona una gran ventaja sobre los métodos estáticos tradicionales y te otorga la misma capacidad de prueba que tendrías si usaras la inyección de dependencias tradicional. Al probar, a menudo es posible que quieras simular una llamada a una facade de Laravel que ocurre en uno de tus controladores. Por ejemplo, considera la siguiente acción del controlador:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Cache;

class UserController extends Controller
{
    /**
     * Retrieve a list of all users of the application.
     */
    public function index(): array
    {
        $value = Cache::get('key');

        return [
            // ...
        ];
    }
}
```

Podemos simular la llamada a la facade `Cache` usando el método `expects`, que devolverá una instancia de una simulación de [Mockery](https://github.com/padraic/mockery). Como las facades en realidad las resuelve y gestiona el [contenedor de servicios](/docs/{{version}}/container) de Laravel, tienen mucha más capacidad de prueba que una clase estática típica. Por ejemplo, simulemos nuestra llamada al método `get` de la facade `Cache`:

```php tab=Pest
<?php

use Illuminate\Support\Facades\Cache;

test('get index', function () {
    Cache::expects('get')
        ->with('key')
        ->andReturn('value');

    $response = $this->get('/users');

    // ...
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Support\Facades\Cache;
use Tests\TestCase;

class UserControllerTest extends TestCase
{
    public function test_get_index(): void
    {
        Cache::expects('get')
            ->with('key')
            ->andReturn('value');

        $response = $this->get('/users');

        // ...
    }
}
```

> [!WARNING]
> No deberías simular la facade `Request`. En su lugar, pasa la entrada que desees a los [métodos de prueba HTTP](/docs/{{version}}/http-tests) como `get` y `post` al ejecutar tu prueba. Del mismo modo, en lugar de simular la facade `Config`, llama al método `Config::set` en tus pruebas.

<a name="facade-spies"></a>
### Espías de facades

Si quieres [espiar](http://docs.mockery.io/en/latest/reference/spies.html) una facade, puedes llamar al método `spy` en la facade correspondiente. Los espías son similares a las simulaciones; sin embargo, los espías registran cualquier interacción entre el espía y el código que se está probando, lo que te permite hacer afirmaciones después de que el código se ejecute:

```php tab=Pest
<?php

use Illuminate\Support\Facades\Cache;

test('values are stored in cache', function () {
    Cache::spy();

    $response = $this->get('/');

    $response->assertStatus(200);

    Cache::shouldHaveReceived('put')->with('name', 'Taylor', 10);
});
```

```php tab=PHPUnit
use Illuminate\Support\Facades\Cache;

public function test_values_are_stored_in_cache(): void
{
    Cache::spy();

    $response = $this->get('/');

    $response->assertStatus(200);

    Cache::shouldHaveReceived('put')->with('name', 'Taylor', 10);
}
```

<a name="interacting-with-time"></a>
## Interacción con el tiempo

Al realizar pruebas, ocasionalmente puede que necesites modificar el tiempo que devuelven helpers como `now` o `Illuminate\Support\Carbon::now()`. Afortunadamente, la clase base de pruebas de características de Laravel incluye helpers que te permiten manipular la hora actual:

```php tab=Pest
test('time can be manipulated', function () {
    // Travel into the future...
    $this->travel(5)->milliseconds();
    $this->travel(5)->seconds();
    $this->travel(5)->minutes();
    $this->travel(5)->hours();
    $this->travel(5)->days();
    $this->travel(5)->weeks();
    $this->travel(5)->years();

    // Travel into the past...
    $this->travel(-5)->hours();

    // Travel to an explicit time...
    $this->travelTo(now()->minus(hours: 6));

    // Return back to the present time...
    $this->travelBack();
});
```

```php tab=PHPUnit
public function test_time_can_be_manipulated(): void
{
    // Travel into the future...
    $this->travel(5)->milliseconds();
    $this->travel(5)->seconds();
    $this->travel(5)->minutes();
    $this->travel(5)->hours();
    $this->travel(5)->days();
    $this->travel(5)->weeks();
    $this->travel(5)->years();

    // Travel into the past...
    $this->travel(-5)->hours();

    // Travel to an explicit time...
    $this->travelTo(now()->minus(hours: 6));

    // Return back to the present time...
    $this->travelBack();
}
```

También puedes proporcionar un closure a los distintos métodos de viaje en el tiempo. El closure se invocará con el tiempo congelado en el tiempo especificado. Una vez que el closure se haya ejecutado, el tiempo se reanudará con normalidad:

```php
$this->travel(5)->days(function () {
    // Test something five days into the future...
});

$this->travelTo(now()->minus(days: 10), function () {
    // Test something during a given moment...
});
```

El método `freezeTime` se puede usar para congelar la hora actual. Del mismo modo, el método `freezeSecond` congelará la hora actual, pero en el inicio del segundo actual:

```php
use Illuminate\Support\Carbon;

// Freeze time and resume normal time after executing closure...
$this->freezeTime(function (Carbon $time) {
    // ...
});

// Freeze time at the current second and resume normal time after executing closure...
$this->freezeSecond(function (Carbon $time) {
    // ...
});
```

Como es de esperar, todos los métodos tratados anteriormente son principalmente útiles para probar comportamientos de la aplicación sensibles al tiempo, como bloquear publicaciones inactivas en un foro de discusión:

```php tab=Pest
use App\Models\Thread;

test('forum threads lock after one week of inactivity', function () {
    $thread = Thread::factory()->create();

    $this->travel(1)->week();

    expect($thread->isLockedByInactivity())->toBeTrue();
});
```

```php tab=PHPUnit
use App\Models\Thread;

public function test_forum_threads_lock_after_one_week_of_inactivity()
{
    $thread = Thread::factory()->create();

    $this->travel(1)->week();

    $this->assertTrue($thread->isLockedByInactivity());
}
```
