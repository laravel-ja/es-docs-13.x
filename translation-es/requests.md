# Solicitudes HTTP

- [Introducción](#introduction)
- [Interacción con la solicitud](#interacting-with-the-request)
    - [Acceso a la solicitud](#accessing-the-request)
    - [Ruta, host y método de la solicitud](#request-path-and-method)
    - [Encabezados de la solicitud](#request-headers)
    - [Dirección IP de la solicitud](#request-ip-address)
    - [Negociación de contenido](#content-negotiation)
    - [Solicitudes PSR-7](#psr7-requests)
- [Entrada](#input)
    - [Recuperación de datos de entrada](#retrieving-input)
    - [Presencia de datos de entrada](#input-presence)
    - [Fusión de datos de entrada adicionales](#merging-additional-input)
    - [Datos de entrada antiguos](#old-input)
    - [Cookies](#cookies)
    - [Recorte y normalización de datos de entrada](#input-trimming-and-normalization)
- [Archivos](#files)
    - [Recuperación de archivos cargados](#retrieving-uploaded-files)
    - [Almacenamiento de archivos cargados](#storing-uploaded-files)
- [Configuración de proxies confiables](#configuring-trusted-proxies)
- [Configuración de hosts confiables](#configuring-trusted-hosts)

<a name="introduction"></a>
## Introducción

La clase `Illuminate\Http\Request` de Laravel ofrece una forma orientada a objetos de interactuar con la solicitud HTTP actual que está procesando tu aplicación, así como de recuperar los datos de entrada, las cookies y los archivos que se enviaron con la solicitud.

<a name="interacting-with-the-request"></a>
## Interacción con la solicitud

<a name="accessing-the-request"></a>
### Acceso a la solicitud

Para obtener una instancia de la solicitud HTTP actual mediante inyección de dependencias, debes indicar el tipo de la clase `Illuminate\Http\Request` en el closure de tu ruta o en el método del controlador. La instancia de la solicitud entrante será inyectada automáticamente por el [contenedor de servicios](/docs/{{version}}/container) de Laravel:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Almacenar un nuevo usuario
     */
    public function store(Request $request): RedirectResponse
    {
        $name = $request->input('name');

        // Store the user...

        return redirect('/users');
    }
}
```

Como se mencionó, también puedes indicar el tipo de la clase `Illuminate\Http\Request` en un cierre de ruta. El contenedor de servicios inyectará automáticamente la solicitud entrante en el cierre cuando se ejecute:

```php
use Illuminate\Http\Request;

Route::get('/', function (Request $request) {
    // ...
});
```

<a name="dependency-injection-route-parameters"></a>
#### Inyección de dependencias y parámetros de ruta

Si el método de tu controlador también espera datos de un parámetro de ruta, debes listar los parámetros de ruta después de tus otras dependencias. Por ejemplo, si tu ruta está definida así:

```php
use App\Http\Controllers\UserController;

Route::put('/user/{id}', [UserController::class, 'update']);
```

Aun así puedes indicar el tipo de `Illuminate\Http\Request` y acceder a tu parámetro de ruta `id` definiendo el método del controlador de la siguiente manera:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Actualizar el usuario especificado
     */
    public function update(Request $request, string $id): RedirectResponse
    {
        // Update the user...

        return redirect('/users');
    }
}
```

<a name="request-path-and-method"></a>
### Ruta, host y método de la solicitud

La instancia de `Illuminate\Http\Request` ofrece una variedad de métodos para examinar la solicitud HTTP entrante y extiende la clase `Symfony\Component\HttpFoundation\Request`. A continuación se analizarán algunos de los métodos más importantes.

<a name="retrieving-the-request-path"></a>
#### Recuperación de la ruta de la solicitud

El método `path` devuelve la información de la ruta de la solicitud. Por lo tanto, si la solicitud entrante está dirigida a `http://example.com/foo/bar`, el método `path` devolverá `foo/bar`:

```php
$uri = $request->path();
```

<a name="inspecting-the-request-path"></a>
#### Inspección de la ruta de la solicitud / ruta

El método `is` te permite verificar que la ruta de la solicitud entrante coincide con un patrón determinado. Puedes usar el carácter `*` como comodín al utilizar este método:

```php
if ($request->is('admin/*')) {
    // ...
}
```

Con el método `routeIs`, puedes determinar si la solicitud entrante ha coincidido con una [ruta con nombre](/docs/{{version}}/routing#named-routes):

```php
if ($request->routeIs('admin.*')) {
    // ...
}
```

<a name="retrieving-the-request-url"></a>
#### Recuperación de la URL de la solicitud

Para recuperar la URL completa de la solicitud entrante, puedes usar los métodos `url` o `fullUrl`. El método `url` devolverá la URL sin la cadena de consulta, mientras que el método `fullUrl` incluye la cadena de consulta:

```php
$url = $request->url();

$urlWithQueryString = $request->fullUrl();
```

Si quieres agregar datos de la cadena de consulta a la URL actual, puedes llamar al método `fullUrlWithQuery`. Este método fusiona el arreglo dado de variables de la cadena de consulta con la cadena de consulta actual:

```php
$request->fullUrlWithQuery(['type' => 'phone']);
```

Si quieres obtener la URL actual sin un parámetro determinado de la cadena de consulta, puedes utilizar el método `fullUrlWithoutQuery`:

```php
$request->fullUrlWithoutQuery(['type']);
```

<a name="retrieving-the-request-host"></a>
#### Recuperación del host de la solicitud

Puedes recuperar el "host" de la solicitud entrante mediante los métodos `host`, `httpHost` y `schemeAndHttpHost`:

```php
// http://localhost:8000
$request->host(); // localhost
$request->httpHost(); // localhost:8000
$request->schemeAndHttpHost(); // http://localhost:8000
```

<a name="retrieving-the-request-method"></a>
#### Recuperación del método de la solicitud

El método `method` devolverá el verbo HTTP de la solicitud. Puedes usar el método `isMethod` para verificar que el verbo HTTP coincida con una cadena determinada:

```php
$method = $request->method();

if ($request->isMethod('post')) {
    // ...
}
```

<a name="request-headers"></a>
### Encabezados de la solicitud

Puedes recuperar un encabezado de la solicitud desde la instancia de `Illuminate\Http\Request` usando el método `header`. Si el encabezado no está presente en la solicitud, se devolverá `null`. Sin embargo, el método `header` acepta un segundo argumento opcional que se devolverá si el encabezado no está presente en la solicitud:

```php
$value = $request->header('X-Header-Name');

$value = $request->header('X-Header-Name', 'default');
```

El método `hasHeader` se puede usar para determinar si la solicitud contiene un encabezado determinado:

```php
if ($request->hasHeader('X-Header-Name')) {
    // ...
}
```

Para mayor comodidad, el método `bearerToken` se puede usar para recuperar un token Bearer desde el encabezado `Authorization`. Si no hay ningún token presente, se devolverá `null`:

```php
$token = $request->bearerToken();
```

<a name="request-ip-address"></a>
### Dirección IP de la solicitud

El método `ip` se puede usar para recuperar la dirección IP del cliente que realizó la solicitud a tu aplicación:

```php
$ipAddress = $request->ip();
```

Si quieres recuperar un arreglo de direcciones IP, incluyendo todas las direcciones IP del cliente que fueron reenviadas por proxies, puedes usar el método `ips`. La dirección IP "original" del cliente estará al final del arreglo:

```php
$ipAddresses = $request->ips();
```

En general, las direcciones IP deben considerarse datos de entrada no confiables y controlados por el usuario, y deben usarse solo con fines informativos.

<a name="content-negotiation"></a>
### Negociación de contenido

Laravel ofrece varios métodos para inspeccionar los tipos de contenido solicitados por la solicitud entrante mediante el encabezado `Accept`. En primer lugar, el método `getAcceptableContentTypes` devolverá un arreglo que contiene todos los tipos de contenido aceptados por la solicitud:

```php
$contentTypes = $request->getAcceptableContentTypes();
```

El método `accepts` acepta un arreglo de tipos de contenido y devuelve `true` si la solicitud acepta alguno de los tipos de contenido. En caso contrario, se devolverá `false`:

```php
if ($request->accepts(['text/html', 'application/json'])) {
    // ...
}
```

Puedes usar el método `prefers` para determinar qué tipo de contenido, de un arreglo determinado de tipos de contenido, prefiere más la solicitud. Si ninguno de los tipos de contenido proporcionados es aceptado por la solicitud, se devolverá `null`:

```php
$preferred = $request->prefers(['text/html', 'application/json']);
```

Dado que muchas aplicaciones solo sirven HTML o JSON, puedes usar el método `expectsJson` para determinar rápidamente si la solicitud entrante espera una respuesta JSON:

```php
if ($request->expectsJson()) {
    // ...
}
```

Si necesitas determinar si la solicitud prefiere específicamente Markdown o aceptará Markdown entre otros tipos de contenido, como cuando se atiende a agentes de IA u otros clientes que consumen respuestas Markdown, puedes usar los métodos `wantsMarkdown` y `acceptsMarkdown`:

```php
if ($request->wantsMarkdown()) {
    // The client's most preferred content type is text/markdown...
}

if ($request->acceptsMarkdown()) {
    // The client accepts Markdown responses...
}
```

<a name="psr7-requests"></a>
### Solicitudes PSR-7

El [estándar PSR-7](https://www.php-fig.org/psr/psr-7/) especifica interfaces para mensajes HTTP, incluyendo solicitudes y respuestas. Si quieres obtener una instancia de una solicitud PSR-7 en lugar de una solicitud de Laravel, primero deberás instalar algunas bibliotecas. Laravel usa el componente *Symfony HTTP Message Bridge* para convertir las solicitudes y respuestas típicas de Laravel en implementaciones compatibles con PSR-7:

```shell
composer require symfony/psr-http-message-bridge
composer require nyholm/psr7
```

Una vez que hayas instalado estas bibliotecas, puedes obtener una solicitud PSR-7 indicando el tipo de la interfaz de solicitud en el cierre de tu ruta o en el método del controlador:

```php
use Psr\Http\Message\ServerRequestInterface;

Route::get('/', function (ServerRequestInterface $request) {
    // ...
});
```

> [!NOTE]
> Si devuelves una instancia de respuesta PSR-7 desde una ruta o un controlador, se convertirá automáticamente de nuevo en una instancia de respuesta de Laravel y el framework la mostrará.

<a name="input"></a>
## Entrada

<a name="retrieving-input"></a>
### Recuperación de datos de entrada

<a name="retrieving-all-input-data"></a>
#### Recuperación de todos los datos de entrada

Puedes recuperar todos los datos de entrada de la solicitud entrante como un `array` usando el método `all`. Este método se puede usar independientemente de si la solicitud entrante proviene de un formulario HTML o es una solicitud XHR:

```php
$input = $request->all();
```

Con el método `collect`, puedes recuperar todos los datos de entrada de la solicitud entrante como una [colección](/docs/{{version}}/collections):

```php
$input = $request->collect();
```

El método `collect` también te permite recuperar un subconjunto de los datos de entrada de la solicitud entrante como una colección:

```php
$request->collect('users')->each(function (string $user) {
    // ...
});
```

<a name="retrieving-an-input-value"></a>
#### Recuperación de un valor de entrada

Con algunos métodos sencillos, puedes acceder a todos los datos de entrada del usuario desde tu instancia de `Illuminate\Http\Request` sin preocuparte por qué verbo HTTP se usó para la solicitud. Independientemente del verbo HTTP, el método `input` se puede usar para recuperar los datos de entrada del usuario:

```php
$name = $request->input('name');
```

Puedes pasar un valor predeterminado como segundo argumento al método `input`. Este valor se devolverá si el valor de entrada solicitado no está presente en la solicitud:

```php
$name = $request->input('name', 'Sally');
```

Al trabajar con formularios que contienen campos de entrada en forma de arreglo, usa la notación de puntos para acceder a ellos:

```php
$name = $request->input('products.0.name');

$names = $request->input('products.*.name');
```

Puedes llamar al método `input` sin ningún argumento para recuperar todos los valores de entrada como un arreglo asociativo:

```php
$input = $request->input();
```

<a name="retrieving-input-from-the-query-string"></a>
#### Recuperación de datos de entrada desde la cadena de consulta

Mientras que el método `input` recupera valores de toda la carga útil de la solicitud (incluyendo la cadena de consulta), el método `query` solo recuperará valores de la cadena de consulta:

```php
$name = $request->query('name');
```

Si los datos del valor de la cadena de consulta solicitado no están presentes, se devolverá el segundo argumento de este método:

```php
$name = $request->query('name', 'Helen');
```

Puedes llamar al método `query` sin ningún argumento para recuperar todos los valores de la cadena de consulta como un arreglo asociativo:

```php
$query = $request->query();
```

<a name="retrieving-json-input-values"></a>
#### Recuperación de valores de entrada JSON

Al enviar solicitudes JSON a tu aplicación, puedes acceder a los datos JSON mediante el método `input` siempre que el encabezado `Content-Type` de la solicitud esté correctamente establecido en `application/json`. Incluso puedes usar la notación de puntos para recuperar valores anidados en arreglos u objetos JSON:

```php
$name = $request->input('user.name');
```

<a name="retrieving-stringable-input-values"></a>
#### Recuperación de valores de entrada Stringable

En lugar de recuperar los datos de entrada de la solicitud como un `string` primitivo, puedes usar el método `string` para recuperar los datos de la solicitud como una instancia de [Illuminate\Support\Stringable](/docs/{{version}}/strings):

```php
$name = $request->string('name')->trim();
```

<a name="retrieving-integer-input-values"></a>
#### Recuperación de valores de entrada enteros

Para recuperar valores de entrada como enteros, puedes usar el método `integer`. Este método intentará convertir el valor de entrada a un entero. Si la entrada no está presente, devolverá el valor predeterminado que especifiques. Esto es particularmente útil para la paginación u otras entradas numéricas:

```php
$perPage = $request->integer('per_page');
```

<a name="retrieving-boolean-input-values"></a>
#### Recuperación de valores de entrada booleanos

Al trabajar con elementos HTML como casillas de verificación, tu aplicación puede recibir valores que se evalúan como verdaderos (truthy) aunque en realidad sean cadenas, como "true" o "on". Para mayor comodidad, puedes usar el método `boolean` para recuperar estos valores como booleanos. El método `boolean` devuelve `true` para 1, "1", true, "true", "on" y "yes". Todos los demás valores devolverán `false`:

```php
$archived = $request->boolean('archived');
```

<a name="retrieving-input-values-strictly"></a>
#### Recuperación estricta de valores de entrada

Los métodos `string`, `integer`, `float` y `boolean` convierten cualquier entrada que reciban. Por ejemplo, `?count=abc` es convertido a `0` por el método `integer`, mientras que `?name[]=taylor` hace que el método `string` provoque un error de "Array to string conversion". Si prefieres recibir el valor predeterminado cuando la entrada no tiene el tipo esperado, puedes pasar `strict: true` a estos métodos:

```php
$count = $request->integer('count', 5, strict: true);

$price = $request->float('price', strict: true);

$name = $request->string('name', 'Guest', strict: true);

$archived = $request->boolean('archived', strict: true);
```

Cuando se usa el modo estricto, los métodos `integer` y `float` devuelven el valor predeterminado a menos que la entrada sea un entero o un número válido, el método `string` devuelve el valor predeterminado a menos que la entrada sea una cadena o un número, y el método `boolean` devuelve el valor predeterminado a menos que la entrada sea uno de `1`, `true`, `on`, `yes`, `0`, `false`, `off` o `no`.

<a name="retrieving-array-input-values"></a>
#### Recuperación de valores de entrada de tipo arreglo

Los valores de entrada que contienen arreglos se pueden recuperar usando el método `array`. Este método siempre convertirá el valor de entrada a un arreglo. Si la solicitud no contiene un valor de entrada con el nombre dado, se devolverá un arreglo vacío:

```php
$versions = $request->array('versions');
```

<a name="retrieving-date-input-values"></a>
#### Recuperación de valores de entrada de tipo fecha

Para mayor comodidad, los valores de entrada que contienen fechas / horas se pueden recuperar como instancias de Carbon usando el método `date`. Si la solicitud no contiene un valor de entrada con el nombre dado, se devolverá `null`:

```php
$birthday = $request->date('birthday');
```

Los argumentos segundo y tercero aceptados por el método `date` se pueden usar para especificar, respectivamente, el formato y la zona horaria de la fecha:

```php
$elapsed = $request->date('elapsed', '!H:i', 'Europe/Madrid');
```

Si el valor de entrada está presente pero tiene un formato no válido, se lanzará una `InvalidArgumentException`; por lo tanto, se recomienda que valides la entrada antes de invocar el método `date`.

<a name="retrieving-interval-input-values"></a>
#### Recuperación de valores de entrada de tipo intervalo

Los valores de entrada que contienen duraciones se pueden recuperar como instancias de `CarbonInterval` usando el método `interval`. Si la solicitud no contiene un valor de entrada con el nombre dado, se devolverá `null`:

```php
$duration = $request->interval('duration');
```

Si el valor de entrada es numérico, puedes proporcionar una unidad como segundo argumento. La unidad puede ser una cadena como `second`, `minute` o `day`, o una instancia de enumeración `Carbon\Unit`:

```php
use Carbon\Unit;

$timeout = $request->interval('timeout', 'second');

$delay = $request->interval('delay', Unit::Minute);
```

Si el valor de entrada está presente pero tiene un formato no válido, se lanzará una `InvalidArgumentException`; por lo tanto, se recomienda que valides la entrada antes de invocar el método `interval`.

<a name="retrieving-uuid-input-values"></a>
#### Recuperación de valores de entrada UUID y ULID

Los valores de entrada que contienen UUID o ULID se pueden recuperar usando los métodos `uuid` y `ulid`, que devuelven instancias de `Ramsey\Uuid\UuidInterface` y `Symfony\Component\Uid\Ulid`, respectivamente. Si la solicitud no contiene un valor de entrada con el nombre dado, se devolverá `null`:

```php
$orderId = $request->uuid('order_id');

$eventId = $request->ulid('event_id');
```

Si el valor de entrada está presente pero no es un UUID o ULID válido, se lanzará una `InvalidArgumentException`; por lo tanto, se recomienda que valides la entrada antes de invocar estos métodos.

<a name="retrieving-enum-input-values"></a>
#### Recuperación de valores de entrada de tipo enumeración

Los valores de entrada que corresponden a [enumeraciones de PHP](https://www.php.net/manual/en/language.types.enumerations.php) también se pueden recuperar de la solicitud. Si la solicitud no contiene un valor de entrada con el nombre dado o la enumeración no tiene un valor subyacente que coincida con el valor de entrada, se devolverá `null`. El método `enum` acepta el nombre del valor de entrada y la clase de la enumeración como su primer y segundo argumento:

```php
use App\Enums\Status;

$status = $request->enum('status', Status::class);
```

También puedes proporcionar un valor predeterminado que se devolverá si el valor falta o no es válido:

```php
$status = $request->enum('status', Status::class, Status::Pending);
```

Si el valor de entrada es un arreglo de valores que corresponden a una enumeración de PHP, puedes usar el método `enums` para recuperar el arreglo de valores como instancias de enumeración:

```php
use App\Enums\Product;

$products = $request->enums('products', Product::class);
```

<a name="retrieving-model-input-values"></a>
#### Recuperación de valores de entrada de tipo modelo

Al usar [solicitudes de formulario](/docs/{{version}}/validation#form-request-validation), puedes recuperar modelos de Eloquent usando los identificadores presentes en los datos de entrada de la solicitud. El método `model` devuelve `null` si la entrada está vacía o no existe ningún registro coincidente, mientras que el método `modelOrFail` lanza una `Illuminate\Database\Eloquent\ModelNotFoundException`. Si el valor de entrada es un arreglo de identificadores, puedes usar el método `models` para recuperar una colección de Eloquent de los registros coincidentes:

```php
use App\Models\User;

$user = $request->model('user_id', User::class);

$user = $request->modelOrFail('user_id', User::class);

$users = $request->models('user_ids', User::class);
```

Si omites la clase del modelo, Laravel la deducirá de la clave de entrada eliminando cualquier sufijo `_id` o `_ids` y convirtiendo el nombre restante a su forma singular en caso "studly". El modelo se resuelve desde el espacio de nombres `Models` de tu aplicación, recurriendo al espacio de nombres raíz de la aplicación si no existe tal modelo:

```php
$user = $request->model('user_id'); // App\Models\User

$users = $request->models('user_ids'); // Collection<App\Models\User>
```

También puedes pasar un cierre para restringir la consulta usada para recuperar los modelos. El cierre recibe una instancia del constructor de consultas de Eloquent, y sus condiciones se agrupan antes de aplicar los identificadores de los datos de entrada de la solicitud. El cierre se puede proporcionar como segundo argumento, o como tercer argumento después de una clase de modelo explícita:

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Builder;

$user = $request->model('user_id', function (Builder $query) use ($request) {
    $query->where('team_id', $request->user()->team_id);
});

$author = $request->modelOrFail('author_id', User::class, function (Builder $query) use ($request) {
    $query->where('team_id', $request->user()->team_id);
});
```

<a name="retrieving-input-via-dynamic-properties"></a>
#### Recuperación de datos de entrada mediante propiedades dinámicas

También puedes acceder a los datos de entrada del usuario usando propiedades dinámicas en la instancia de `Illuminate\Http\Request`. Por ejemplo, si uno de los formularios de tu aplicación contiene un campo `name`, puedes acceder al valor del campo así:

```php
$name = $request->name;
```

Al usar propiedades dinámicas, Laravel primero buscará el valor del parámetro en la carga útil de la solicitud. Si no está presente, Laravel buscará el campo en los parámetros de la ruta coincidente.

<a name="retrieving-a-portion-of-the-input-data"></a>
#### Recuperación de una parte de los datos de entrada

Si necesitas recuperar un subconjunto de los datos de entrada, puedes usar los métodos `only` y `except`. Ambos métodos aceptan un solo `array` o una lista dinámica de argumentos:

```php
$input = $request->only(['username', 'password']);

$input = $request->only('username', 'password');

$input = $request->except(['credit_card']);

$input = $request->except('credit_card');
```

> [!WARNING]
> El método `only` devuelve todos los pares clave / valor que solicites; sin embargo, no devolverá pares clave / valor que no estén presentes en la solicitud.

<a name="input-presence"></a>
### Presencia de datos de entrada

Puedes usar el método `has` para determinar si un valor está presente en la solicitud. El método `has` devuelve `true` si el valor está presente en la solicitud:

```php
if ($request->has('name')) {
    // ...
}
```

Cuando se le pasa un arreglo, el método `has` determinará si todos los valores especificados están presentes:

```php
if ($request->has(['name', 'email'])) {
    // ...
}
```

El método `hasAny` devuelve `true` si alguno de los valores especificados está presente:

```php
if ($request->hasAny(['name', 'email'])) {
    // ...
}
```

El método `whenHas` ejecutará el cierre dado si un valor está presente en la solicitud:

```php
$request->whenHas('name', function (string $input) {
    // ...
});
```

Se puede pasar un segundo cierre al método `whenHas` que se ejecutará si el valor especificado no está presente en la solicitud:

```php
$request->whenHas('name', function (string $input) {
    // The "name" value is present...
}, function () {
    // The "name" value is not present...
});
```

Si quieres determinar si un valor está presente en la solicitud y no es una cadena vacía, puedes usar el método `filled`:

```php
if ($request->filled('name')) {
    // ...
}
```

Si quieres determinar si un valor falta en la solicitud o es una cadena vacía, puedes usar el método `isNotFilled`:

```php
if ($request->isNotFilled('name')) {
    // ...
}
```

Cuando se le pasa un arreglo, el método `isNotFilled` determinará si todos los valores especificados faltan o están vacíos:

```php
if ($request->isNotFilled(['name', 'email'])) {
    // ...
}
```

El método `anyFilled` devuelve `true` si cualquiera de los valores especificados no es una cadena vacía:

```php
if ($request->anyFilled(['name', 'email'])) {
    // ...
}
```

El método `whenFilled` ejecutará el cierre dado si un valor está presente en la solicitud y no es una cadena vacía:

```php
$request->whenFilled('name', function (string $input) {
    // ...
});
```

Se puede pasar un segundo closure al método `whenFilled` que se ejecutará si el valor especificado no está relleno:

```php
$request->whenFilled('name', function (string $input) {
    // The "name" value is filled...
}, function () {
    // The "name" value is not filled...
});
```

Para determinar si una clave dada está ausente de la solicitud, puedes usar los métodos `missing` y `whenMissing`:

```php
if ($request->missing('name')) {
    // ...
}

$request->whenMissing('name', function () {
    // The "name" value is missing...
}, function () {
    // The "name" value is present...
});
```

<a name="merging-additional-input"></a>
### Fusión de datos de entrada adicionales

A veces es posible que necesites fusionar manualmente datos de entrada adicionales en los datos de entrada existentes de la solicitud. Para lograrlo, puedes usar el método `merge`. Si una clave de entrada dada ya existe en la solicitud, será sobrescrita por los datos proporcionados al método `merge`:

```php
$request->merge(['votes' => 0]);
```

El método `mergeIfMissing` se puede usar para fusionar datos de entrada en la solicitud si las claves correspondientes aún no existen dentro de los datos de entrada de la solicitud:

```php
$request->mergeIfMissing(['votes' => 0]);
```

<a name="old-input"></a>
### Datos de entrada antiguos

Laravel te permite conservar los datos de entrada de una solicitud durante la siguiente solicitud. Esta característica es particularmente útil para volver a completar formularios después de detectar errores de validación. Sin embargo, si estás usando las [funciones de validación](/docs/{{version}}/validation) incluidas en Laravel, es posible que no necesites usar directamente estos métodos de guardado temporal de datos de entrada en la sesión, ya que algunas de las funciones de validación incorporadas de Laravel los llamarán automáticamente.

<a name="flashing-input-to-the-session"></a>
#### Guardado temporal de datos de entrada en la sesión

El método `flash` de la clase `Illuminate\Http\Request` guardará temporalmente los datos de entrada actuales en la [sesión](/docs/{{version}}/session) para que estén disponibles durante la siguiente solicitud del usuario a la aplicación:

```php
$request->flash();
```

También puedes usar los métodos `flashOnly` y `flashExcept` para guardar temporalmente un subconjunto de los datos de la solicitud en la sesión. Estos métodos son útiles para mantener fuera de la sesión información sensible como las contraseñas:

```php
$request->flashOnly(['username', 'email']);

$request->flashExcept('password');
```

<a name="flashing-input-then-redirecting"></a>
#### Guardado temporal de datos de entrada y luego redirección

Dado que a menudo querrás guardar temporalmente los datos de entrada en la sesión y luego redirigir a la página anterior, puedes encadenar fácilmente el guardado temporal de datos de entrada a una redirección usando el método `withInput`:

```php
return redirect('/form')->withInput();

return redirect()->route('user.create')->withInput();

return redirect('/form')->withInput(
    $request->except('password')
);
```

<a name="retrieving-old-input"></a>
#### Recuperación de datos de entrada antiguos

Para recuperar los datos de entrada guardados temporalmente de la solicitud anterior, invoca el método `old` en una instancia de `Illuminate\Http\Request`. El método `old` obtendrá los datos de entrada previamente guardados temporalmente desde la [sesión](/docs/{{version}}/session):

```php
$username = $request->old('username');
```

Laravel también ofrece una función auxiliar global `old`. Si estás mostrando datos de entrada antiguos dentro de una [plantilla Blade](/docs/{{version}}/blade), es más conveniente usar la función auxiliar `old` para volver a completar el formulario. Si no existen datos de entrada antiguos para el campo dado, se devolverá `null`:

```blade
<input type="text" name="username" value="{{ old('username') }}">
```

<a name="cookies"></a>
### Cookies

<a name="retrieving-cookies-from-requests"></a>
#### Recuperación de cookies desde las solicitudes

Todas las cookies creadas por el framework de Laravel están cifradas y firmadas con un código de autenticación, lo que significa que se considerarán no válidas si el cliente las ha modificado. Para recuperar un valor de cookie de la solicitud, usa el método `cookie` en una instancia de `Illuminate\Http\Request`:

```php
$value = $request->cookie('name');
```

<a name="input-trimming-and-normalization"></a>
## Recorte y normalización de datos de entrada

De forma predeterminada, Laravel incluye el middleware `Illuminate\Foundation\Http\Middleware\TrimStrings` y `Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull` en la pila global de middleware de tu aplicación. Estos middleware recortarán automáticamente todos los campos de cadena entrantes de la solicitud, y convertirán cualquier campo de cadena vacío en `null`. Esto te permite no tener que preocuparte por estos aspectos de normalización en tus rutas y controladores.

#### Desactivación de la normalización de datos de entrada

Si quieres desactivar este comportamiento para todas las solicitudes, puedes eliminar los dos middleware de la pila de middleware de tu aplicación invocando el método `$middleware->remove` en el archivo `bootstrap/app.php` de tu aplicación:

```php
use Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull;
use Illuminate\Foundation\Http\Middleware\TrimStrings;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->remove([
        ConvertEmptyStringsToNull::class,
        TrimStrings::class,
    ]);
})
```

Si quieres desactivar el recorte de cadenas y la conversión de cadenas vacías para un subconjunto de solicitudes a tu aplicación, puedes usar los métodos de middleware `trimStrings` y `convertEmptyStringsToNull` dentro del archivo `bootstrap/app.php` de tu aplicación. Ambos métodos aceptan un arreglo de cierres, que deben devolver `true` o `false` para indicar si la normalización de datos de entrada debe omitirse:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->convertEmptyStringsToNull(except: [
        fn (Request $request) => $request->is('admin/*'),
    ]);

    $middleware->trimStrings(except: [
        fn (Request $request) => $request->is('admin/*'),
    ]);
})
```

<a name="files"></a>
## Archivos

<a name="retrieving-uploaded-files"></a>
### Recuperación de archivos cargados

Puedes recuperar archivos cargados desde una instancia de `Illuminate\Http\Request` usando el método `file` o usando propiedades dinámicas. El método `file` devuelve una instancia de la clase `Illuminate\Http\UploadedFile`, que extiende la clase `SplFileInfo` de PHP y ofrece una variedad de métodos para interactuar con el archivo:

```php
$file = $request->file('photo');

$file = $request->photo;
```

Puedes determinar si un archivo está presente en la solicitud usando el método `hasFile`:

```php
if ($request->hasFile('photo')) {
    // ...
}
```

Si el archivo cargado es una imagen que necesitas manipular antes de almacenarla, puedes usar el método `image` para recuperar una instancia de `Illuminate\Image\Image`, o `null` si el archivo no está presente:

```php
$image = $request->image('photo');
```

Para obtener más información sobre la manipulación de imágenes, consulta la [documentación completa sobre manipulación de imágenes](/docs/{{version}}/images).

<a name="validating-successful-uploads"></a>
#### Validación de cargas exitosas

Además de comprobar si el archivo está presente, puedes verificar que no hubo problemas al cargar el archivo mediante el método `isValid`:

```php
if ($request->file('photo')->isValid()) {
    // ...
}
```

<a name="file-paths-extensions"></a>
#### Rutas y extensiones de archivos

La clase `UploadedFile` también contiene métodos para acceder a la ruta completa del archivo y su extensión. El método `extension` intentará deducir la extensión del archivo según su contenido. Esta extensión puede ser diferente de la extensión proporcionada por el cliente:

```php
$path = $request->photo->path();

$extension = $request->photo->extension();
```

<a name="other-file-methods"></a>
#### Otros métodos de archivos

Hay una variedad de otros métodos disponibles en las instancias de `UploadedFile`. Consulta la [documentación de la API de la clase](https://github.com/symfony/symfony/blob/6.0/src/Symfony/Component/HttpFoundation/File/UploadedFile.php) para obtener más información sobre estos métodos.

<a name="storing-uploaded-files"></a>
### Almacenamiento de archivos cargados

Para almacenar un archivo cargado, normalmente usarás uno de tus [sistemas de archivos](/docs/{{version}}/filesystem) configurados. La clase `UploadedFile` tiene un método `store` que moverá un archivo cargado a uno de tus discos, que puede ser una ubicación en tu sistema de archivos local o una ubicación de almacenamiento en la nube como Amazon S3.

El método `store` acepta la ruta donde debe almacenarse el archivo en relación con el directorio raíz configurado del sistema de archivos. Esta ruta no debe contener un nombre de archivo, ya que se generará automáticamente un ID único para que sirva como nombre de archivo.

El método `store` también acepta un segundo argumento opcional con el nombre del disco que debe usarse para almacenar el archivo. El método devolverá la ruta del archivo en relación con la raíz del disco:

```php
$path = $request->photo->store('images');

$path = $request->photo->store('images', 's3');
```

Si no quieres que se genere automáticamente un nombre de archivo, puedes usar el método `storeAs`, que acepta la ruta, el nombre de archivo y el nombre del disco como sus argumentos:

```php
$path = $request->photo->storeAs('images', 'filename.jpg');

$path = $request->photo->storeAs('images', 'filename.jpg', 's3');
```

> [!NOTE]
> Para obtener más información sobre el almacenamiento de archivos en Laravel, consulta la [documentación completa sobre almacenamiento de archivos](/docs/{{version}}/filesystem).

<a name="configuring-trusted-proxies"></a>
## Configuración de proxies confiables

Al ejecutar tus aplicaciones detrás de un balanceador de carga que termina las conexiones TLS/SSL, es posible que notes que tu aplicación a veces no genera enlaces HTTPS al usar el asistente `url`. Normalmente esto se debe a que tu aplicación recibe tráfico reenviado desde tu balanceador de carga en el puerto 80 y no sabe que debe generar enlaces seguros.

Para resolverlo, puedes habilitar el middleware `Illuminate\Http\Middleware\TrustProxies` incluido en tu aplicación de Laravel, que te permite personalizar rápidamente los balanceadores de carga o proxies en los que debe confiar tu aplicación. Tus proxies confiables deben especificarse usando el método de middleware `trustProxies` en el archivo `bootstrap/app.php` de tu aplicación:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: [
        '192.168.1.1',
        '10.0.0.0/8',
    ]);
})
```

Además de configurar los proxies confiables, también puedes configurar los encabezados de proxy en los que se debe confiar:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(headers: Request::HEADER_X_FORWARDED_FOR |
        Request::HEADER_X_FORWARDED_HOST |
        Request::HEADER_X_FORWARDED_PORT |
        Request::HEADER_X_FORWARDED_PROTO |
        Request::HEADER_X_FORWARDED_AWS_ELB
    );
})
```

> [!NOTE]
> Si estás usando AWS Elastic Load Balancing, el valor de `headers` debe ser `Request::HEADER_X_FORWARDED_AWS_ELB`. Si tu balanceador de carga usa el encabezado estándar `Forwarded` de [RFC 7239](https://www.rfc-editor.org/rfc/rfc7239#section-4), el valor de `headers` debe ser `Request::HEADER_FORWARDED`. Para obtener más información sobre las constantes que se pueden usar en el valor de `headers`, consulta la documentación de Symfony sobre [proxies confiables](https://symfony.com/doc/current/deployment/proxies.html).

<a name="trusting-all-proxies"></a>
#### Confianza en todos los proxies

Si estás usando Amazon AWS u otro proveedor de balanceadores de carga "en la nube", es posible que no conozcas las direcciones IP de tus balanceadores reales. En este caso, puedes usar `*` para confiar en todos los proxies:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustProxies(at: '*');
})
```

<a name="configuring-trusted-hosts"></a>
## Configuración de hosts confiables

De forma predeterminada, Laravel responderá a todas las solicitudes que reciba, independientemente del contenido del encabezado `Host` de la solicitud HTTP. Además, el valor del encabezado `Host` se usará al generar URLs absolutas a tu aplicación durante una solicitud web.

Normalmente, debes configurar tu servidor web, como Nginx o Apache, para que solo envíe a tu aplicación las solicitudes que coincidan con un nombre de host determinado. Sin embargo, si no tienes la capacidad de personalizar tu servidor web directamente y necesitas indicar a Laravel que solo responda a ciertos nombres de host, puedes hacerlo habilitando el middleware `Illuminate\Http\Middleware\TrustHosts` para tu aplicación.

Para habilitar el middleware `TrustHosts`, debes invocar el método de middleware `trustHosts` en el archivo `bootstrap/app.php` de tu aplicación. Usando el argumento `at` de este método, puedes especificar los nombres de host a los que tu aplicación debe responder. La cadena del nombre de host se trata como una expresión regular. Las solicitudes entrantes con otros encabezados `Host` serán rechazadas:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: ['^laravel\.test$']);
})
```

De forma predeterminada, las solicitudes provenientes de subdominios de la URL de la aplicación también son confiables automáticamente. Si quieres desactivar este comportamiento, puedes usar el argumento `subdomains`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: ['^laravel\.test$'], subdomains: false);
})
```

Si necesitas acceder a los archivos de configuración o a la base de datos de tu aplicación para determinar tus hosts confiables, puedes proporcionar un cierre al argumento `at`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(at: fn () => config('app.trusted_hosts'));
})
```

Si solo necesitas confiar en el host propio de tu aplicación, puedes omitir el argumento `at`. Laravel entonces confiará en el host definido por el valor de configuración `app.url` de tu aplicación, junto con todos sus subdominios:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(subdomains: true);
})
```

Si quieres confiar solo en el host definido por el valor de configuración `app.url` de tu aplicación, sin ninguno de sus subdominios, puedes pasar `false` al argumento `subdomains`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->trustHosts(subdomains: false);
})
```
