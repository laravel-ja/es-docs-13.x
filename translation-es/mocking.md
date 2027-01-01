# Simulación

- [Introducción](#introduction)
- [Simulación de objetos](#mocking-objects)
- [Simulación de facades](#mocking-facades)
    - [Espías de facades](#facade-spies)
- [Interacción con el tiempo](#interacting-with-time)

<a name="introduction"></a>
## Introducción

Al probar aplicaciones de Laravel, quizá quieras simular algunos aspectos para evitar que se ejecuten durante una prueba. Por ejemplo, al probar un controlador que despacha un evento, quizá quieras simular los escuchadores de eventos para que no se ejecuten durante la prueba. Así podrás probar únicamente la respuesta HTTP del controlador sin preocuparte por la ejecución de los escuchadores, ya que puedes probarlos por separado.

Laravel proporciona métodos útiles para simular eventos, trabajos y otras fachadas sin necesidad de configuración adicional. Estos helpers proporcionan principalmente una capa de conveniencia sobre Mockery, para que no tengas que realizar manualmente llamadas complicadas a métodos de Mockery.

<a name="mocking-objects"></a>
## Simulación de objetos

Si vas a simular un objeto que se inyectará en tu aplicación mediante el [contenedor de servicios](/docs/{{version}}/container) de Laravel, deberás registrar la instancia simulada en el contenedor mediante un enlace `instance`. Así, el contenedor usará esa instancia en lugar de crear el objeto:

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

Del mismo modo, si quieres [espiar](http://docs.mockery.io/en/latest/reference/spies.html) un objeto, la clase base de casos de prueba de Laravel ofrece un método `spy` como un envoltorio cómodo del método `Mockery::spy`. Los espías son similares a las simulaciones; sin embargo, los espías registran cualquier interacción entre el espía y el código que se está probando, lo que te permite hacer afirmaciones después de que el código se ejecute:

```php
use App\Service;

$spy = $this->spy(Service::class);

// ...

$spy->shouldHaveReceived('process');
```

<a name="mocking-facades"></a>
## Simulación de fachadas

A diferencia de las llamadas tradicionales a métodos estáticos, las [fachadas](/docs/{{version}}/facades) (incluidas las [fachadas en tiempo real](/docs/{{version}}/facades#real-time-facades)) se pueden simular. Esto ofrece una gran ventaja frente a los métodos estáticos tradicionales y la misma facilidad de prueba que proporciona la inyección de dependencias. Al probar, quizá quieras simular una llamada a una fachada de Laravel desde uno de tus controladores. Por ejemplo, considera la siguiente acción del controlador:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Cache;

class UserController extends Controller
{
    /**
     * Recuperar una lista de todos los usuarios de la aplicación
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

Podemos simular la llamada a la fachada `Cache` usando el método `expects`, que devolverá una instancia de un mock de [Mockery](https://github.com/padraic/mockery). Como las facades en realidad las resuelve y gestiona el [contenedor de servicios](/docs/{{version}}/container) de Laravel, tienen mucha más capacidad de prueba que una clase estática típica. Por ejemplo, simulemos nuestra llamada al método `get` de la facade `Cache`:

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
> No deberías simular la fachada `Request`. En su lugar, pasa la entrada que quieras a los [métodos de prueba HTTP](/docs/{{version}}/http-tests), como `get` y `post`, al ejecutar la prueba. Del mismo modo, en lugar de simular la fachada `Config`, llama al método `Config::set` en tus pruebas.

<a name="facade-spies"></a>
### Espías de facades

Si quieres [espiar](http://docs.mockery.io/en/latest/reference/spies.html) una fachada, puedes llamar al método `spy` en la fachada correspondiente. Los espías son similares a los objetos simulados, pero registran las interacciones entre el espía y el código bajo prueba, lo que permite hacer aserciones después de ejecutar el código:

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

Al realizar pruebas, ocasionalmente puede que necesites modificar el tiempo que devuelven helpers como `now` o `Illuminate\Support\Carbon::now()`. Afortunadamente, la clase base de pruebas de funcionalidades de Laravel incluye funciones auxiliares que te permiten manipular la hora actual:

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

    // Desplazarse a un momento explícito
    $this->travelTo(now()->minus(hours: 6));

    // Volver al momento actual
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

    // Desplazarse a un momento explícito
    $this->travelTo(now()->minus(hours: 6));

    // Volver al momento actual
    $this->travelBack();
}
```

También puedes proporcionar un closure a los distintos métodos de viaje en el tiempo. El closure se invocará con el tiempo congelado en el tiempo especificado. Una vez que el closure se haya ejecutado, el tiempo se reanudará con normalidad:

```php
$this->travel(5)->days(function () {
    // Probar algo cinco días en el futuro
});

$this->travelTo(now()->minus(days: 10), function () {
    // Probar algo durante un momento determinado
});
```

El método `freezeTime` puede usarse para congelar la hora actual. Del mismo modo, `freezeSecond` congela la hora actual al inicio del segundo en curso:

```php
use Illuminate\Support\Carbon;

// Congelar el tiempo y reanudar el tiempo normal después de ejecutar el closure
$this->freezeTime(function (Carbon $time) {
    // ...
});

// Freeze time at the current second and resume normal time after executing closure...
$this->freezeSecond(function (Carbon $time) {
    // ...
});
```

Como cabría esperar, los métodos anteriores son especialmente útiles para probar comportamientos de la aplicación que dependen del tiempo, como bloquear publicaciones inactivas en un foro de debate:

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
