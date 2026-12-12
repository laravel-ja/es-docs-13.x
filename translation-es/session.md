# Sesión HTTP

- [Introducción](#introduction)
    - [Configuración](#configuration)
    - [Requisitos previos del controlador](#driver-prerequisites)
- [Interactuar con la sesión](#interacting-with-the-session)
    - [Recuperar datos](#retrieving-data)
    - [Almacenar datos](#storing-data)
    - [Datos flash](#flash-data)
    - [Eliminar datos](#deleting-data)
    - [Regenerar el ID de sesión](#regenerating-the-session-id)
- [Caché de sesión](#session-cache)
- [Bloqueo de sesión](#session-blocking)
- [Agregar controladores de sesión personalizados](#adding-custom-session-drivers)
    - [Implementar el controlador](#implementing-the-driver)
    - [Registrar el controlador](#registering-the-driver)

<a name="introduction"></a>
## Introducción

Dado que las aplicaciones basadas en HTTP no tienen estado, las sesiones proporcionan una manera de almacenar información sobre el usuario entre múltiples solicitudes. Esa información del usuario suele colocarse en un almacén / backend persistente al que se puede acceder desde solicitudes posteriores.

Laravel incluye una variedad de backends de sesión a los que se accede a través de una API expresiva y unificada. Se incluye soporte para backends populares como [Memcached](https://memcached.org), [Redis](https://redis.io) y bases de datos.

<a name="configuration"></a>
### Configuración

El archivo de configuración de sesión de tu aplicación se almacena en `config/session.php`. Asegúrate de revisar las opciones disponibles para ti en este archivo. Por defecto, Laravel está configurado para usar el controlador de sesión `database`.

La opción de configuración `driver` de la sesión define dónde se almacenarán los datos de la sesión para cada solicitud. Laravel incluye una variedad de controladores:

<div class="content-list" markdown="1">

- `file` - las sesiones se almacenan en `storage/framework/sessions`.
- `cookie` - las sesiones se almacenan en cookies seguras y cifradas.
- `database` - las sesiones se almacenan en una base de datos relacional.
- `memcached` / `redis` - las sesiones se almacenan en uno de estos almacenes rápidos basados en caché.
- `dynamodb` - las sesiones se almacenan en AWS DynamoDB.
- `array` - las sesiones se almacenan en un array de PHP y no se persistirán.

</div>

> [!NOTE]
> El controlador array se usa principalmente durante las [pruebas](/docs/{{version}}/testing) y evita que los datos almacenados en la sesión se persistan.

<a name="driver-prerequisites"></a>
### Requisitos previos del controlador

<a name="database"></a>
#### Base de datos

Cuando se usa el controlador de sesión `database`, deberás asegurarte de tener una tabla de base de datos para contener los datos de la sesión. Por lo general, esto se incluye en la [migración de base de datos](/docs/{{version}}/migrations) predeterminada de Laravel, `0001_01_01_000000_create_users_table.php`; sin embargo, si por algún motivo no tienes una tabla `sessions`, puedes usar el comando Artisan `make:session-table` para generar esta migración:

```shell
php artisan make:session-table

php artisan migrate
```

<a name="redis"></a>
#### Redis

Antes de usar las sesiones de Redis con Laravel, deberás instalar la extensión de PHP PhpRedis mediante PECL o instalar el paquete `predis/predis` mediante Composer. Para obtener más información sobre la configuración de Redis, consulta la [documentación de Redis](/docs/{{version}}/redis#configuration) de Laravel.

> [!NOTE]
> La variable de entorno `SESSION_CONNECTION`, o la opción `connection` en el archivo de configuración `session.php`, puede usarse para especificar qué conexión a Redis se usa para el almacenamiento de la sesión.

<a name="interacting-with-the-session"></a>
## Interactuar con la sesión

<a name="retrieving-data"></a>
### Recuperar datos

Hay dos formas principales de trabajar con los datos de sesión en Laravel: el helper global `session` y mediante una instancia de `Request`. Primero, veamos cómo acceder a la sesión mediante una instancia de `Request`, que puede indicarse con type-hint en una closure de ruta o en un método de controlador. Recuerda que las dependencias de los métodos del controlador se inyectan automáticamente a través del [contenedor de servicios](/docs/{{version}}/container) de Laravel:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for the given user.
     */
    public function show(Request $request, string $id): View
    {
        $value = $request->session()->get('key');

        // ...

        $user = $this->users->find($id);

        return view('user.profile', ['user' => $user]);
    }
}
```

Cuando recuperas un elemento de la sesión, también puedes pasar un valor predeterminado como segundo argumento al método `get`. Este valor predeterminado se devolverá si la clave especificada no existe en la sesión. Si pasas una closure como valor predeterminado al método `get` y la clave solicitada no existe, la closure se ejecutará y se devolverá su resultado:

```php
$value = $request->session()->get('key', 'default');

$value = $request->session()->get('key', function () {
    return 'default';
});
```

<a name="the-global-session-helper"></a>
#### El helper global de sesión

También puedes usar la función global de PHP `session` para recuperar y almacenar datos en la sesión. Cuando el helper `session` se llama con un solo argumento de cadena, devolverá el valor de esa clave de sesión. Cuando el helper se llama con un array de pares clave / valor, esos valores se almacenarán en la sesión:

```php
Route::get('/home', function () {
    // Retrieve a piece of data from the session...
    $value = session('key');

    // Specifying a default value...
    $value = session('key', 'default');

    // Store a piece of data in the session...
    session(['key' => 'value']);
});
```

> [!NOTE]
> Hay poca diferencia práctica entre usar la sesión mediante una instancia de solicitud HTTP frente a usar el helper global `session`. Ambos métodos se pueden [probar](/docs/{{version}}/testing) mediante el método `assertSessionHas`, que está disponible en todos tus casos de prueba.

<a name="retrieving-all-session-data"></a>
#### Recuperar todos los datos de la sesión

Si deseas recuperar todos los datos de la sesión, puedes usar el método `all`:

```php
$data = $request->session()->all();
```

<a name="retrieving-a-portion-of-the-session-data"></a>
#### Recuperar una parte de los datos de la sesión

Los métodos `only` y `except` pueden usarse para recuperar un subconjunto de los datos de la sesión:

```php
$data = $request->session()->only(['username', 'email']);

$data = $request->session()->except(['username', 'email']);
```

<a name="determining-if-an-item-exists-in-the-session"></a>
#### Determinar si un elemento existe en la sesión

Para determinar si un elemento está presente en la sesión, puedes usar el método `has`. El método `has` devuelve `true` si el elemento está presente y no es `null`:

```php
if ($request->session()->has('users')) {
    // ...
}
```

Para determinar si un elemento está presente en la sesión, incluso si su valor es `null`, puedes usar el método `exists`:

```php
if ($request->session()->exists('users')) {
    // ...
}
```

Para determinar si un elemento no está presente en la sesión, puedes usar el método `missing`. El método `missing` devuelve `true` si el elemento no está presente:

```php
if ($request->session()->missing('users')) {
    // ...
}
```

<a name="storing-data"></a>
### Almacenar datos

Para almacenar datos en la sesión, normalmente usarás el método `put` de la instancia de solicitud o el helper global `session`:

```php
// Via a request instance...
$request->session()->put('key', 'value');

// Via the global "session" helper...
session(['key' => 'value']);
```

<a name="pushing-to-array-session-values"></a>
#### Insertar al final en valores de sesión de tipo array

El método `push` puede usarse para insertar un nuevo valor al final de un valor de sesión que es un array. Por ejemplo, si la clave `user.teams` contiene un array de nombres de equipos, puedes insertar un nuevo valor al final del array así:

```php
$request->session()->push('user.teams', 'developers');
```

<a name="retrieving-deleting-an-item"></a>
#### Recuperar y eliminar un elemento

El método `pull` recuperará y eliminará un elemento de la sesión en una sola instrucción:

```php
$value = $request->session()->pull('key', 'default');
```

<a name="incrementing-and-decrementing-session-values"></a>
#### Incrementar y decrementar valores de sesión

Si tus datos de sesión contienen un entero que deseas incrementar o decrementar, puedes usar los métodos `increment` y `decrement`:

```php
$request->session()->increment('count');

$request->session()->increment('count', $incrementBy = 2);

$request->session()->decrement('count');

$request->session()->decrement('count', $decrementBy = 2);
```

<a name="flash-data"></a>
### Datos flash

A veces es posible que desees almacenar elementos en la sesión para la siguiente solicitud. Puedes hacerlo usando el método `flash`. Los datos almacenados en la sesión con este método estarán disponibles de inmediato y durante la solicitud HTTP siguiente. Después de la solicitud HTTP siguiente, los datos flash se eliminarán. Los datos flash son principalmente útiles para mensajes de estado de corta duración:

```php
$request->session()->flash('status', 'Task was successful!');
```

Si necesitas mantener tus datos flash durante varias solicitudes, puedes usar el método `reflash`, que mantendrá todos los datos flash durante una solicitud adicional. Si solo necesitas conservar datos flash específicos, puedes usar el método `keep`:

```php
$request->session()->reflash();

$request->session()->keep(['username', 'email']);
```

Para persistir tus datos flash solo durante la solicitud actual, puedes usar el método `now`:

```php
$request->session()->now('status', 'Task was successful!');
```

<a name="deleting-data"></a>
### Eliminar datos

El método `forget` eliminará un dato de la sesión. Si deseas eliminar todos los datos de la sesión, puedes usar el método `flush`:

```php
// Forget a single key...
$request->session()->forget('name');

// Forget multiple keys...
$request->session()->forget(['name', 'status']);

$request->session()->flush();
```

<a name="regenerating-the-session-id"></a>
### Regenerar el ID de sesión

Regenerar el ID de sesión suele hacerse para evitar que usuarios malintencionados exploten un ataque de [fijación de sesión](https://owasp.org/www-community/attacks/Session_fixation) contra tu aplicación.

Laravel regenera automáticamente el ID de sesión durante la autenticación si usas uno de los [kits iniciales de aplicación](/docs/{{version}}/starter-kits) de Laravel o [Laravel Fortify](/docs/{{version}}/fortify); sin embargo, si necesitas regenerar manualmente el ID de sesión, puedes usar el método `regenerate`:

```php
$request->session()->regenerate();
```

Si necesitas regenerar el ID de sesión y eliminar todos los datos de la sesión en una sola instrucción, puedes usar el método `invalidate`:

```php
$request->session()->invalidate();
```

<a name="session-cache"></a>
## Caché de sesión

La caché de sesión de Laravel proporciona una forma conveniente de cachear datos que están limitados a una sesión de usuario individual. A diferencia de la caché global de la aplicación, los datos de la caché de sesión se aíslan automáticamente por sesión y se limpian cuando la sesión caduca o se destruye. La caché de sesión es compatible con todos los métodos conocidos de [caché de Laravel](/docs/{{version}}/cache) como `get`, `put`, `remember`, `forget` y más, pero limitados a la sesión actual.

La caché de sesión es perfecta para almacenar datos temporales específicos del usuario que deseas persistir entre múltiples solicitudes dentro de la misma sesión, pero que no necesitas almacenar permanentemente. Esto incluye cosas como datos de formularios, cálculos temporales, respuestas de API o cualquier otro dato efímero que deba vincularse a la sesión de un usuario específico.

Puedes acceder a la caché de sesión a través del método `cache` de la sesión:

```php
$discount = $request->session()->cache()->get('discount');

$request->session()->cache()->put(
    'discount', 10, now()->plus(minutes: 5)
);
```

Para obtener más información sobre los métodos de caché de Laravel, consulta la [documentación de caché](/docs/{{version}}/cache).

<a name="session-blocking"></a>
## Bloqueo de sesión

> [!WARNING]
> Para utilizar el bloqueo de sesión, tu aplicación debe usar un controlador de caché que admita [bloqueos atómicos](/docs/{{version}}/cache#atomic-locks). Actualmente, esos controladores de caché incluyen los controladores `memcached`, `dynamodb`, `redis`, `mongodb` (incluido en el paquete oficial `mongodb/laravel-mongodb`), `database`, `file` y `array`. Además, no puedes usar el controlador de sesión `cookie`.

Por defecto, Laravel permite que las solicitudes que usan la misma sesión se ejecuten concurrentemente. Por lo tanto, por ejemplo, si usas una biblioteca HTTP de JavaScript para hacer dos solicitudes HTTP a tu aplicación, ambas se ejecutarán al mismo tiempo. Para muchas aplicaciones, esto no es un problema; sin embargo, puede producirse una pérdida de datos de sesión en un pequeño subconjunto de aplicaciones que hacen solicitudes concurrentes a dos endpoints de aplicación diferentes que ambos escriben datos en la sesión.

Para mitigar esto, Laravel proporciona funcionalidad que te permite limitar las solicitudes concurrentes para una sesión determinada. Para comenzar, simplemente puedes encadenar el método `block` a tu definición de ruta. En este ejemplo, una solicitud entrante al endpoint `/profile` adquiriría un bloqueo de sesión. Mientras se mantiene este bloqueo, cualquier solicitud entrante a los endpoints `/profile` u `/order` que compartan el mismo ID de sesión esperará a que la primera solicitud termine de ejecutarse antes de continuar su ejecución:

```php
Route::post('/profile', function () {
    // ...
})->block($lockSeconds = 10, $waitSeconds = 10);

Route::post('/order', function () {
    // ...
})->block($lockSeconds = 10, $waitSeconds = 10);
```

El método `block` acepta dos argumentos opcionales. El primer argumento aceptado por el método `block` es el número máximo de segundos que debe mantenerse el bloqueo de sesión antes de liberarse. Por supuesto, si la solicitud termina de ejecutarse antes de este tiempo, el bloqueo se liberará antes.

El segundo argumento aceptado por el método `block` es el número de segundos que una solicitud debe esperar al intentar obtener un bloqueo de sesión. Se lanzará una `Illuminate\Contracts\Cache\LockTimeoutException` si la solicitud no puede obtener un bloqueo de sesión dentro del número de segundos dado.

Si no se pasa ninguno de estos argumentos, el bloqueo se obtendrá por un máximo de 10 segundos y las solicitudes esperarán un máximo de 10 segundos al intentar obtener un bloqueo:

```php
Route::post('/profile', function () {
    // ...
})->block();
```

<a name="adding-custom-session-drivers"></a>
## Agregar controladores de sesión personalizados

<a name="implementing-the-driver"></a>
### Implementar el controlador

Si ninguno de los controladores de sesión existentes se adapta a las necesidades de tu aplicación, Laravel hace posible escribir tu propio manejador de sesión. Tu controlador de sesión personalizado debe implementar la interfaz incorporada de PHP `SessionHandlerInterface`. Esta interfaz contiene solo algunos métodos simples. Una implementación de MongoDB de ejemplo se ve así:

```php
<?php

namespace App\Extensions;

class MongoSessionHandler implements \SessionHandlerInterface
{
    public function open($savePath, $sessionName) {}
    public function close() {}
    public function read($sessionId) {}
    public function write($sessionId, $data) {}
    public function destroy($sessionId) {}
    public function gc($lifetime) {}
}
```

Dado que Laravel no incluye un directorio predeterminado para alojar tus extensiones, eres libre de colocarlas donde quieras. En este ejemplo, hemos creado un directorio `Extensions` para alojar el `MongoSessionHandler`.

Dado que el propósito de estos métodos no se entiende fácilmente, aquí hay un resumen del propósito de cada método:

<div class="content-list" markdown="1">

- El método `open` normalmente se usaría en sistemas de almacenamiento de sesiones basados en archivos. Dado que Laravel incluye un controlador de sesión `file`, rara vez necesitarás poner algo en este método. Puedes simplemente dejar este método vacío.
- El método `close`, como el método `open`, normalmente también puede ignorarse. Para la mayoría de los controladores, no es necesario.
- El método `read` debe devolver la versión en cadena de los datos de sesión asociados con el `$sessionId` dado. No es necesario realizar ninguna serialización ni otra codificación al recuperar o almacenar datos de sesión en tu controlador, ya que Laravel realizará la serialización por ti.
- El método `write` debe escribir la cadena `$data` dada asociada con el `$sessionId` en algún sistema de almacenamiento persistente, como MongoDB u otro sistema de almacenamiento de tu elección. Nuevamente, no debes realizar ninguna serialización: Laravel ya la habrá gestionado por ti.
- El método `destroy` debe eliminar los datos asociados con el `$sessionId` del almacenamiento persistente.
- El método `gc` debe destruir todos los datos de sesión que sean más antiguos que el `$lifetime` dado, que es un número de segundos. Para sistemas con caducidad propia como Memcached y Redis, este método puede dejarse vacío.

</div>

<a name="registering-the-driver"></a>
### Registrar el controlador

Una vez implementado tu controlador, estás listo para registrarlo en Laravel. Para agregar controladores adicionales al backend de sesión de Laravel, puedes usar el método `extend` proporcionado por la [fachada](/docs/{{version}}/facades) `Session`. Debes llamar al método `extend` desde el método `boot` de un [proveedor de servicios](/docs/{{version}}/providers). Puedes hacerlo desde el `App\Providers\AppServiceProvider` existente o crear un proveedor completamente nuevo:

```php
<?php

namespace App\Providers;

use App\Extensions\MongoSessionHandler;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Session;
use Illuminate\Support\ServiceProvider;

class SessionServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Session::extend('mongo', function (Application $app) {
            // Return an implementation of SessionHandlerInterface...
            return new MongoSessionHandler;
        });
    }
}
```

Una vez registrado el controlador de sesión, puedes especificar el controlador `mongo` como controlador de sesión de tu aplicación usando la variable de entorno `SESSION_DRIVER` o dentro del archivo de configuración `config/session.php` de la aplicación.
