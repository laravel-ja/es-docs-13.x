# Cliente HTTP

- [Introducción](#introduction)
- [Realizar solicitudes](#making-requests)
    - [Datos de la solicitud](#request-data)
    - [Encabezados](#headers)
    - [Autenticación](#authentication)
    - [Tiempo de espera agotado](#timeout)
    - [Reintentos](#retries)
    - [Manejo de errores](#error-handling)
    - [Middleware de Guzzle](#guzzle-middleware)
    - [Opciones de Guzzle](#guzzle-options)
- [Solicitudes simultáneas](#concurrent-requests)
    - [Agrupación de solicitudes](#request-pooling)
    - [Lotes de solicitudes](#request-batching)
- [Macros](#macros)
- [Pruebas](#testing)
    - [Falsificar respuestas](#faking-responses)
    - [Inspeccionar solicitudes](#inspecting-requests)
    - [Evitar solicitudes no falsificadas](#preventing-stray-requests)
- [Eventos](#events)

<a name="introduction"></a>
## Introducción

Laravel proporciona una API expresiva y minimalista en torno al [cliente HTTP de Guzzle](http://docs.guzzlephp.org/en/stable/), lo que te permite realizar rápidamente solicitudes HTTP salientes para comunicarte con otras aplicaciones web. El envoltorio de Laravel sobre Guzzle se centra en sus casos de uso más comunes y en una excelente experiencia de desarrollo.

<a name="making-requests"></a>
## Realizar solicitudes

Para realizar solicitudes, puedes usar los métodos `head`, `get`, `post`, `put`, `patch` y `delete` proporcionados por la fachada `Http`. Primero, veamos cómo realizar una solicitud `GET` básica a otra URL:

```php
use Illuminate\Support\Facades\Http;

$response = Http::get('http://example.com');
```

El método `get` devuelve una instancia de `Illuminate\Http\Client\Response`, que proporciona una variedad de métodos que se pueden usar para inspeccionar la respuesta:

```php
$response->body() : string;
$response->json($key = null, $default = null, $flags = null) : mixed;
$response->object() : object;
$response->collect($key = null) : Illuminate\Support\Collection;
$response->resource() : resource;
$response->status() : int;
$response->successful() : bool;
$response->redirect(): bool;
$response->failed() : bool;
$response->clientError() : bool;
$response->header($header) : string;
$response->headers() : array;
```

El objeto `Illuminate\Http\Client\Response` también implementa la interfaz `ArrayAccess` de PHP, lo que te permite acceder directamente a los datos JSON de la respuesta mediante el propio objeto de respuesta:

```php
return Http::get('http://example.com/users/1')['name'];
```

Además de los métodos de respuesta enumerados anteriormente, se pueden usar los siguientes métodos para determinar si la respuesta tiene un código de estado específico:

```php
$response->ok() : bool;                  // 200 OK
$response->created() : bool;             // 201 Created
$response->accepted() : bool;            // 202 Accepted
$response->noContent() : bool;           // 204 No Content
$response->movedPermanently() : bool;    // 301 Moved Permanently
$response->found() : bool;               // 302 Found
$response->badRequest() : bool;          // 400 Bad Request
$response->unauthorized() : bool;        // 401 Unauthorized
$response->paymentRequired() : bool;     // 402 Payment Required
$response->forbidden() : bool;           // 403 Forbidden
$response->notFound() : bool;            // 404 Not Found
$response->requestTimeout() : bool;      // 408 Request Timeout
$response->conflict() : bool;            // 409 Conflict
$response->unprocessableEntity() : bool; // 422 Unprocessable Entity
$response->tooManyRequests() : bool;     // 429 Too Many Requests
$response->serverError() : bool;         // >= 500 Server Error
```

<a name="uri-templates"></a>
#### Plantillas URI

El cliente HTTP también te permite construir URL de solicitudes usando la [especificación de plantillas URI](https://www.rfc-editor.org/rfc/rfc6570). Para definir los parámetros de URL que tu plantilla URI puede expandir, puedes usar el método `withUrlParameters`:

```php
Http::withUrlParameters([
    'endpoint' => 'https://laravel.com',
    'page' => 'docs',
    'version' => '13.x',
    'topic' => 'validation',
])->get('{+endpoint}/{page}/{version}/{topic}');
```

<a name="dumping-requests"></a>
#### Volcar solicitudes

Si deseas volcar la instancia de la solicitud saliente antes de que se envíe y terminar la ejecución del script, puedes agregar el método `dd` al principio de la definición de tu solicitud:

```php
return Http::dd()->get('http://example.com');
```

<a name="request-data"></a>
### Datos de la solicitud

Por supuesto, al realizar solicitudes `POST`, `PUT` y `PATCH` es común enviar datos adicionales junto con la solicitud, por lo que estos métodos aceptan un arreglo de datos como segundo argumento. De forma predeterminada, los datos se enviarán usando el tipo de contenido `application/json`:

```php
use Illuminate\Support\Facades\Http;

$response = Http::post('http://example.com/users', [
    'name' => 'Steve',
    'role' => 'Network Administrator',
]);
```

<a name="get-request-query-parameters"></a>
#### Parámetros de consulta de solicitudes GET

Al realizar solicitudes `GET`, puedes agregar una cadena de consulta directamente a la URL o pasar un arreglo de pares clave/valor como segundo argumento del método `get`:

```php
$response = Http::get('http://example.com/users', [
    'name' => 'Taylor',
    'page' => 1,
]);
```

Alternativamente, se puede usar el método `withQueryParameters`:

```php
Http::retry(3, 100)->withQueryParameters([
    'name' => 'Taylor',
    'page' => 1,
])->get('http://example.com/users');
```

<a name="sending-form-url-encoded-requests"></a>
#### Envío de solicitudes codificadas como formulario URL

Si deseas enviar datos usando el tipo de contenido `application/x-www-form-urlencoded`, debes llamar al método `asForm` antes de realizar tu solicitud:

```php
$response = Http::asForm()->post('http://example.com/users', [
    'name' => 'Sara',
    'role' => 'Privacy Consultant',
]);
```

<a name="sending-a-raw-request-body"></a>
#### Envío de un cuerpo de solicitud sin procesar

Puedes usar el método `withBody` si deseas proporcionar un cuerpo de solicitud sin procesar al realizar una solicitud. El tipo de contenido se puede indicar mediante el segundo argumento del método:

```php
$response = Http::withBody(
    base64_encode($photo), 'image/jpeg'
)->post('http://example.com/photo');
```

<a name="multi-part-requests"></a>
#### Solicitudes de varias partes

Si deseas enviar archivos como solicitudes de varias partes, debes llamar al método `attach` antes de realizar tu solicitud. Este método acepta el nombre del archivo y su contenido. Si es necesario, puedes proporcionar un tercer argumento que se considerará el nombre de archivo, mientras que se puede usar un cuarto argumento para proporcionar los encabezados asociados al archivo:

```php
$response = Http::attach(
    'attachment', file_get_contents('photo.jpg'), 'photo.jpg', ['Content-Type' => 'image/jpeg']
)->post('http://example.com/attachments');
```

En lugar de pasar el contenido sin procesar de un archivo, puedes pasar un recurso de flujo (stream):

```php
$photo = fopen('photo.jpg', 'r');

$response = Http::attach(
    'attachment', $photo, 'photo.jpg'
)->post('http://example.com/attachments');
```

<a name="headers"></a>
### Encabezados

Los encabezados se pueden agregar a las solicitudes usando el método `withHeaders`. Este método `withHeaders` acepta un arreglo de pares clave / valor:

```php
$response = Http::withHeaders([
    'X-First' => 'foo',
    'X-Second' => 'bar'
])->post('http://example.com/users', [
    'name' => 'Taylor',
]);
```

Puedes usar el método `accept` para especificar el tipo de contenido que tu aplicación espera en respuesta a tu solicitud:

```php
$response = Http::accept('application/json')->get('http://example.com/users');
```

Para mayor comodidad, puedes usar el método `acceptJson` para especificar rápidamente que tu aplicación espera el tipo de contenido `application/json` en respuesta a tu solicitud:

```php
$response = Http::acceptJson()->get('http://example.com/users');
```

El método `withHeaders` combina los nuevos encabezados con los encabezados existentes de la solicitud. Si es necesario, puedes reemplazar todos los encabezados por completo usando el método `replaceHeaders`:

```php
$response = Http::withHeaders([
    'X-Original' => 'foo',
])->replaceHeaders([
    'X-Replacement' => 'bar',
])->post('http://example.com/users', [
    'name' => 'Taylor',
]);
```

<a name="authentication"></a>
### Autenticación

Puedes especificar las credenciales de autenticación básica y de autenticación por resumen (digest) usando los métodos `withBasicAuth` y `withDigestAuth`, respectivamente:

```php
// Basic authentication...
$response = Http::withBasicAuth('taylor@laravel.com', 'secret')->post(/* ... */);

// Digest authentication...
$response = Http::withDigestAuth('taylor@laravel.com', 'secret')->post(/* ... */);
```

<a name="bearer-tokens"></a>
#### Tokens Bearer

Si deseas agregar rápidamente un token Bearer al encabezado `Authorization` de la solicitud, puedes usar el método `withToken`:

```php
$response = Http::withToken('token')->post(/* ... */);
```

<a name="timeout"></a>
### Tiempo de espera

El método `timeout` se puede usar para especificar el número máximo de segundos que se debe esperar una respuesta. De forma predeterminada, el cliente HTTP agotará el tiempo de espera después de 30 segundos:

```php
$response = Http::timeout(3)->get(/* ... */);
```

Si se supera el tiempo de espera indicado, se lanzará una instancia de `Illuminate\Http\Client\ConnectionException`.

Puedes especificar el número máximo de segundos que se debe esperar al intentar conectarte a un servidor usando el método `connectTimeout`. El valor predeterminado es 10 segundos:

```php
$response = Http::connectTimeout(3)->get(/* ... */);
```

<a name="retries"></a>
### Reintentos

Si deseas que el cliente HTTP reintente automáticamente la solicitud si ocurre un error del cliente o del servidor, puedes usar el método `retry`. El método `retry` acepta el número máximo de veces que se debe intentar la solicitud y el número de milisegundos que Laravel debe esperar entre intentos:

```php
$response = Http::retry(3, 100)->post(/* ... */);
```

Si deseas calcular manualmente el número de milisegundos que se debe esperar entre intentos, puedes pasar una función anónima (closure) como segundo argumento del método `retry`:

```php
use Exception;

$response = Http::retry(3, function (int $attempt, Exception $exception) {
    return $attempt * 100;
})->post(/* ... */);
```

Por conveniencia, también puedes proporcionar un arreglo como primer argumento del método `retry`. Este arreglo se usará para determinar cuántos milisegundos esperar entre intentos sucesivos:

```php
$response = Http::retry([100, 200])->post(/* ... */);
```

Si es necesario, puedes pasar un tercer argumento al método `retry`. El tercer argumento debe ser un callable que determine si los reintentos deben realizarse realmente. Por ejemplo, es posible que desees reintentar la solicitud solo si la solicitud inicial genera una `ConnectionException`:

```php
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\PendingRequest;
use Throwable;

$response = Http::retry(3, 100, function (Throwable $exception, PendingRequest $request) {
    return $exception instanceof ConnectionException;
})->post(/* ... */);
```

Si un intento de solicitud falla, es posible que desees hacer un cambio en la solicitud antes de que se realice un nuevo intento. Puedes lograrlo modificando el argumento de solicitud proporcionado a la función invocable que pasaste al método `retry`. Por ejemplo, es posible que desees reintentar la solicitud con un nuevo token de autorización si el primer intento devolvió un error de autenticación:

```php
use Illuminate\Http\Client\PendingRequest;
use Illuminate\Http\Client\RequestException;
use Throwable;

$response = Http::withToken($this->getToken())->retry(2, 0, function (Throwable $exception, PendingRequest $request) {
    if (! $exception instanceof RequestException || $exception->response->status() !== 401) {
        return false;
    }

    $request->withToken($this->getNewToken());

    return true;
})->post(/* ... */);
```

Si todas las solicitudes fallan, se lanzará una instancia de `Illuminate\Http\Client\RequestException`. Si deseas deshabilitar este comportamiento, puedes proporcionar un argumento `throw` con un valor de `false`. Cuando está deshabilitado, la última respuesta recibida por el cliente se devolverá después de que se hayan intentado todos los reintentos:

```php
$response = Http::retry(3, 100, throw: false)->post(/* ... */);
```

> [!WARNING]
> Si todas las solicitudes fallan debido a un problema de conexión, aún se lanzará una `Illuminate\Http\Client\ConnectionException` incluso cuando el argumento `throw` esté establecido en `false`.

<a name="error-handling"></a>
### Manejo de errores

A diferencia del comportamiento predeterminado de Guzzle, el envoltorio del cliente HTTP de Laravel no lanza excepciones ante errores del cliente o del servidor (respuestas de nivel `400` y `500` de los servidores). Puedes determinar si se devolvió uno de estos errores usando los métodos `successful`, `clientError` o `serverError`:

```php
// Determine if the status code is >= 200 and < 300...
$response->successful();

// Determine if the status code is >= 400...
$response->failed();

// Determine if the response has a 400 level status code...
$response->clientError();

// Determine if the response has a 500 level status code...
$response->serverError();

// Immediately execute the given callback if there was a client or server error...
$response->onError(callable $callback);
```

<a name="throwing-exceptions"></a>
#### Lanzar excepciones

Si tienes una instancia de respuesta y deseas lanzar una instancia de `Illuminate\Http\Client\RequestException` si el código de estado de la respuesta indica un error del cliente o del servidor, puedes usar los métodos `throw` o `throwIf`:

```php
use Illuminate\Http\Client\Response;

$response = Http::post(/* ... */);

// Throw an exception if a client or server error occurred...
$response->throw();

// Throw an exception if an error occurred and the given condition is true...
$response->throwIf($condition);

// Throw an exception if an error occurred and the given closure resolves to true...
$response->throwIf(fn (Response $response) => true);

// Throw an exception if an error occurred and the given condition is false...
$response->throwUnless($condition);

// Throw an exception if an error occurred and the given closure resolves to false...
$response->throwUnless(fn (Response $response) => false);

// Throw an exception if the response has a specific status code...
$response->throwIfStatus(403);

// Throw an exception unless the response has a specific status code...
$response->throwUnlessStatus(200);

// Throw an exception if a server error occurred (status >= 500)...
$response->throwIfServerError();

// Throw an exception if a client error occurred (status >= 400 and < 500)...
$response->throwIfClientError();

return $response['user']['id'];
```

La instancia de `Illuminate\Http\Client\RequestException` tiene una propiedad pública `$response` que te permitirá inspeccionar la respuesta devuelta.

El método `throw` devuelve la instancia de respuesta si no ocurrió ningún error, lo que te permite encadenar otras operaciones al método `throw`:

```php
return Http::post(/* ... */)->throw()->json();
```

Si deseas realizar alguna lógica adicional antes de que se lance la excepción, puedes pasar una función anónima (closure) al método `throw`. La excepción se lanzará automáticamente después de que se invoque la función anónima, por lo que no necesitas volver a lanzar la excepción dentro de dicha función anónima:

```php
use Illuminate\Http\Client\Response;
use Illuminate\Http\Client\RequestException;

return Http::post(/* ... */)->throw(function (Response $response, RequestException $e) {
    // ...
})->json();
```

De forma predeterminada, los mensajes de `RequestException` se truncan a 120 caracteres cuando se registran o se informan. Para personalizar o deshabilitar este comportamiento, puedes utilizar los métodos `truncateAt` y `dontTruncate` al configurar el comportamiento registrado de tu aplicación en tu archivo `bootstrap/app.php`:

```php
use Illuminate\Http\Client\RequestException;

->registered(function (): void {
    // Truncate request exception messages to 240 characters...
    RequestException::truncateAt(240);

    // Disable request exception message truncation...
    RequestException::dontTruncate();
})
```

Alternativamente, puedes personalizar el comportamiento de truncamiento de la excepción por solicitud usando el método `truncateExceptionsAt`:

```php
return Http::truncateExceptionsAt(240)->post(/* ... */);
```

<a name="guzzle-middleware"></a>
### Middleware de Guzzle

Como el cliente HTTP de Laravel se basa en Guzzle, puedes aprovechar el [Middleware de Guzzle](https://docs.guzzlephp.org/en/stable/handlers-and-middleware.html) para manipular la solicitud saliente o inspeccionar la respuesta entrante. Para manipular la solicitud saliente, registra un middleware de Guzzle mediante el método `withRequestMiddleware`:

```php
use Illuminate\Support\Facades\Http;
use Psr\Http\Message\RequestInterface;

$response = Http::withRequestMiddleware(
    function (RequestInterface $request) {
        return $request->withHeader('X-Example', 'Value');
    }
)->get('http://example.com');
```

Del mismo modo, puedes inspeccionar la respuesta HTTP entrante registrando un middleware mediante el método `withResponseMiddleware`:

```php
use Illuminate\Support\Facades\Http;
use Psr\Http\Message\ResponseInterface;

$response = Http::withResponseMiddleware(
    function (ResponseInterface $response) {
        $header = $response->getHeader('X-Example');

        // ...

        return $response;
    }
)->get('http://example.com');
```

<a name="global-middleware"></a>
#### Middleware global

A veces, es posible que desees registrar un middleware que se aplique a todas las solicitudes salientes y respuestas entrantes. Para lograrlo, puedes usar los métodos `globalRequestMiddleware` y `globalResponseMiddleware`. Por lo general, estos métodos deben invocarse en el método `boot` del `AppServiceProvider` de tu aplicación:

```php
use Illuminate\Support\Facades\Http;

Http::globalRequestMiddleware(fn ($request) => $request->withHeader(
    'User-Agent', 'Example Application/1.0'
));

Http::globalResponseMiddleware(fn ($response) => $response->withHeader(
    'X-Finished-At', now()->toDateTimeString()
));
```

<a name="guzzle-options"></a>
### Opciones de Guzzle

Puedes especificar [opciones de solicitud de Guzzle](http://docs.guzzlephp.org/en/stable/request-options.html) adicionales para una solicitud saliente usando el método `withOptions`. El método `withOptions` acepta un arreglo de pares clave / valor:

```php
$response = Http::withOptions([
    'debug' => true,
])->get('http://example.com/users');
```

<a name="global-options"></a>
#### Opciones globales

Para configurar las opciones predeterminadas de todas las solicitudes salientes, puedes utilizar el método `globalOptions`. Por lo general, este método debe invocarse desde el método `boot` del `AppServiceProvider` de tu aplicación:

```php
use Illuminate\Support\Facades\Http;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Http::globalOptions([
        'allow_redirects' => false,
    ]);
}
```

<a name="concurrent-requests"></a>
## Solicitudes simultáneas

A veces, es posible que desees realizar varias solicitudes HTTP simultáneamente. En otras palabras, quieres que varias solicitudes se envíen al mismo tiempo en lugar de emitir las solicitudes secuencialmente. Esto puede generar mejoras sustanciales de rendimiento al interactuar con API HTTP lentas.

<a name="request-pooling"></a>
### Agrupación de solicitudes

Por suerte, puedes lograrlo usando el método `pool`. El método `pool` acepta una función anónima (closure) que recibe una instancia de `Illuminate\Http\Client\Pool`, lo que te permite agregar fácilmente solicitudes al grupo de solicitudes para su envío:

```php
use Illuminate\Http\Client\Pool;
use Illuminate\Support\Facades\Http;

$responses = Http::pool(fn (Pool $pool) => [
    $pool->get('http://localhost/first'),
    $pool->get('http://localhost/second'),
    $pool->get('http://localhost/third'),
]);

return $responses[0]->ok() &&
       $responses[1]->ok() &&
       $responses[2]->ok();
```

Como puedes ver, puedes acceder a cada instancia de respuesta según el orden en que se agregó la solicitud correspondiente al grupo. Si lo deseas, puedes nombrar las solicitudes usando el método `as`, que te permite acceder a las respuestas correspondientes por nombre:

```php
use Illuminate\Http\Client\Pool;
use Illuminate\Support\Facades\Http;

$responses = Http::pool(fn (Pool $pool) => [
    $pool->as('first')->get('http://localhost/first'),
    $pool->as('second')->get('http://localhost/second'),
    $pool->as('third')->get('http://localhost/third'),
]);

return $responses['first']->ok();
```

La concurrencia máxima del grupo de solicitudes se puede controlar proporcionando el argumento `concurrency` al método `pool`. Este valor determina el número máximo de solicitudes HTTP que pueden estar en curso simultáneamente mientras se procesa el grupo de solicitudes:

```php
$responses = Http::pool(fn (Pool $pool) => [
    // ...
], concurrency: 5);
```

Si una solicitud agrupada falla a nivel de conexión (por ejemplo, porque se agote el tiempo de espera o falle el DNS), la entrada correspondiente en el arreglo `$responses` será una instancia de `Illuminate\Http\Client\ConnectionException` en lugar de una instancia de `Response`:

```php
foreach ($responses as $response) {
    if ($response instanceof Throwable) {
        // The request failed to connect...
    } elseif ($response->failed()) {
        // The request connected but received an error response...
    }
}
```

<a name="customizing-concurrent-requests"></a>
#### Personalizar las solicitudes simultáneas

El método `pool` no se puede encadenar con otros métodos del cliente HTTP como `withHeaders` o `middleware`. Si deseas aplicar encabezados personalizados o middleware a las solicitudes agrupadas, debes configurar esas opciones en cada solicitud del grupo:

```php
use Illuminate\Http\Client\Pool;
use Illuminate\Support\Facades\Http;

$headers = [
    'X-Example' => 'example',
];

$responses = Http::pool(fn (Pool $pool) => [
    $pool->withHeaders($headers)->get('http://laravel.test/test'),
    $pool->withHeaders($headers)->get('http://laravel.test/test'),
    $pool->withHeaders($headers)->get('http://laravel.test/test'),
]);
```

<a name="request-batching"></a>
### Lotes de solicitudes

Otra forma de trabajar con solicitudes simultáneas en Laravel es usar el método `batch`. Al igual que el método `pool`, acepta una función anónima (closure) que recibe una instancia de `Illuminate\Http\Client\Batch`, lo que te permite agregar fácilmente solicitudes al grupo de solicitudes para su envío, pero también te permite definir funciones de devolución de llamada al completar:

```php
use Illuminate\Http\Client\Batch;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\RequestException;
use Illuminate\Http\Client\Response;
use Illuminate\Support\Facades\Http;

$responses = Http::batch(fn (Batch $batch) => [
    $batch->get('http://localhost/first'),
    $batch->get('http://localhost/second'),
    $batch->get('http://localhost/third'),
])->before(function (Batch $batch) {
    // El lote se ha creado pero no se ha inicializado ninguna solicitud
})->progress(function (Batch $batch, int|string $key, Response $response) {
    // Una solicitud individual se ha completado correctamente
})->then(function (Batch $batch, array $results) {
    // All requests completed successfully...
})->catch(function (Batch $batch, int|string $key, Response|RequestException|ConnectionException $response) {
    // Batch request failure detected...
})->finally(function (Batch $batch, array $results) {
    // El lote ha terminado de ejecutarse
})->send();
```

Al igual que el método `pool`, puedes usar el método `as` para nombrar tus solicitudes:

```php
$responses = Http::batch(fn (Batch $batch) => [
    $batch->as('first')->get('http://localhost/first'),
    $batch->as('second')->get('http://localhost/second'),
    $batch->as('third')->get('http://localhost/third'),
])->send();
```

Después de que un `batch` haya comenzado al llamar al método `send`, no puedes agregarle nuevas solicitudes. Intentarlo dará lugar a que se lance una excepción `Illuminate\Http\Client\BatchInProgressException`.

La concurrencia máxima del lote de solicitudes se puede controlar mediante el método `concurrency`. Este valor determina el número máximo de solicitudes HTTP que pueden estar en curso simultáneamente mientras se procesa el lote de solicitudes:

```php
$responses = Http::batch(fn (Batch $batch) => [
    // ...
])->concurrency(5)->send();
```

<a name="inspecting-batches"></a>
#### Inspeccionar lotes

La instancia de `Illuminate\Http\Client\Batch` que se proporciona a las funciones de devolución de llamada al completar el lote tiene una variedad de propiedades y métodos para ayudarte a interactuar e inspeccionar un lote dado de solicitudes:

```php
// The number of requests assigned to the batch...
$batch->totalRequests;

// The number of requests that have not been processed yet...
$batch->pendingRequests;

// The number of requests that have failed...
$batch->failedRequests;

// The number of requests that have been processed thus far...
$batch->processedRequests();

// Indica si el lote ha terminado de ejecutarse
$batch->finished();

// Indicates if the batch has request failures...
$batch->hasFailures();
```
<a name="deferring-batches"></a>
#### Aplazar lotes

Cuando se invoca el método `defer`, el lote de solicitudes no se ejecuta de inmediato. En cambio, Laravel ejecutará el lote después de que la respuesta HTTP de la solicitud actual de la aplicación se haya enviado al usuario, manteniendo tu aplicación rápida y receptiva:

```php
use Illuminate\Http\Client\Batch;
use Illuminate\Support\Facades\Http;

$responses = Http::batch(fn (Batch $batch) => [
    $batch->get('http://localhost/first'),
    $batch->get('http://localhost/second'),
    $batch->get('http://localhost/third'),
])->then(function (Batch $batch, array $results) {
    // Todas las solicitudes se completaron correctamente
})->defer();
```

<a name="macros"></a>
## Macros

El cliente HTTP de Laravel te permite definir «macros», que pueden servir como un mecanismo fluido y expresivo para configurar rutas de solicitudes y encabezados comunes al interactuar con servicios en toda tu aplicación. Para empezar, puedes definir la macro dentro del método `boot` de la clase `App\Providers\AppServiceProvider` de tu aplicación:

```php
use Illuminate\Support\Facades\Http;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Http::macro('github', function () {
        return Http::withHeaders([
            'X-Example' => 'example',
        ])->baseUrl('https://github.com');
    });
}
```

Una vez que tu macro haya sido configurada, puedes invocarla desde cualquier lugar de tu aplicación para crear una solicitud pendiente con la configuración especificada:

```php
$response = Http::github()->get('/');
```

<a name="testing"></a>
## Pruebas

Muchos servicios de Laravel proporcionan funcionalidad para ayudarte a escribir pruebas de forma fácil y expresiva, y el cliente HTTP de Laravel no es la excepción. El método `fake` de la fachada `Http` te permite indicar al cliente HTTP que devuelva respuestas falsificadas / simuladas cuando se realicen solicitudes.

<a name="faking-responses"></a>
### Falsificar respuestas

Por ejemplo, para indicar al cliente HTTP que devuelva respuestas vacías con código de estado `200` para cada solicitud, puedes llamar al método `fake` sin argumentos:

```php
use Illuminate\Support\Facades\Http;

Http::fake();

$response = Http::post(/* ... */);
```

<a name="faking-specific-urls"></a>
#### Falsificar URL específicas

Alternativamente, puedes pasar un arreglo al método `fake`. Las claves del arreglo deben representar patrones de URL que deseas simular y sus respuestas asociadas. El carácter `*` se puede usar como comodín. Puedes usar el método `response` de la fachada `Http` para crear respuestas simuladas para estos endpoints:

```php
Http::fake([
    // Stub a JSON response for GitHub endpoints...
    'github.com/*' => Http::response(['foo' => 'bar'], 200, $headers),

    // Stub a string response for Google endpoints...
    'google.com/*' => Http::response('Hello World', 200, $headers),
]);
```

Cualquier solicitud realizada a una URL que no se haya falsificado se ejecutará realmente. Si deseas especificar un patrón de URL de reserva que falsificará todas las URL no coincidentes, puedes usar un solo carácter `*`:

```php
Http::fake([
    // Simular una respuesta JSON para los endpoints de GitHub
    'github.com/*' => Http::response(['foo' => 'bar'], 200, ['Headers']),

    // Stub a string response for all other endpoints...
    '*' => Http::response('Hello World', 200, ['Headers']),
]);
```

Por conveniencia, se pueden generar respuestas simples de tipo cadena, JSON y vacías proporcionando una cadena, un arreglo o un entero como respuesta:

```php
Http::fake([
    'google.com/*' => 'Hello World',
    'github.com/*' => ['foo' => 'bar'],
    'chatgpt.com/*' => 200,
]);
```

Volver a llamar a `fake` no reemplaza los stubs que ya ha registrado. Los nuevos stubs se agregan después de los existentes, y el primer stub que coincide con la URL de una solicitud proporciona su respuesta. Por lo tanto, si una prueba falsifica una URL y luego llama a `fake` con el mismo patrón de URL, el stub anterior sigue respondiendo. Cada stub coincidente se sigue invocando en cada solicitud, por lo que una [secuencia de respuestas](#faking-response-sequences) registrada para la misma URL se consume incluso cuando un stub anterior proporciona la respuesta.

<a name="faking-connection-exceptions"></a>
#### Falsificar excepciones

A veces es posible que necesites probar el comportamiento de tu aplicación si el cliente HTTP encuentra una `Illuminate\Http\Client\ConnectionException` al intentar realizar una solicitud. Puedes indicar al cliente HTTP que lance una excepción de conexión usando el método `failedConnection`:

```php
Http::fake([
    'github.com/*' => Http::failedConnection(),
]);
```

Para probar el comportamiento de tu aplicación si se lanza una `Illuminate\Http\Client\RequestException`, puedes usar el método `failedRequest`:

```php
$this->mock(GithubService::class)
    ->shouldReceive('getUser')
    ->andThrow(
        Http::failedRequest(['code' => 'not_found'], 404)
    );
```

<a name="faking-response-sequences"></a>
#### Falsificar secuencias de respuestas

A veces es posible que necesites especificar que una sola URL debe devolver una serie de respuestas falsificadas en un orden específico. Puedes lograrlo usando el método `Http::sequence` para construir las respuestas:

```php
Http::fake([
    // Simular una serie de respuestas para los endpoints de GitHub
    'github.com/*' => Http::sequence()
        ->push('Hello World', 200)
        ->push(['foo' => 'bar'], 200)
        ->pushStatus(404),
]);
```

Cuando se hayan consumido todas las respuestas de una secuencia de respuestas, cualquier solicitud adicional hará que la secuencia de respuestas lance una excepción. Si deseas especificar una respuesta predeterminada que debe devolverse cuando una secuencia esté vacía, puedes usar el método `whenEmpty`:

```php
Http::fake([
    // Simular una serie de respuestas para los endpoints de GitHub
    'github.com/*' => Http::sequence()
        ->push('Hello World', 200)
        ->push(['foo' => 'bar'], 200)
        ->whenEmpty(Http::response()),
]);
```

Si deseas falsificar una secuencia de respuestas pero no necesitas especificar un patrón de URL específico que deba falsificarse, puedes usar el método `Http::fakeSequence`:

```php
Http::fakeSequence()
    ->push('Hello World', 200)
    ->whenEmpty(Http::response());
```

<a name="fake-callback"></a>
#### Función de devolución de llamada de falsificación

Si requieres una lógica más complicada para determinar qué respuestas devolver para ciertos endpoints, puedes pasar una función anónima (closure) al método `fake`. Esta función anónima recibirá una instancia de `Illuminate\Http\Client\Request` y debe devolver una instancia de respuesta. Dentro de tu función anónima, puedes realizar la lógica que sea necesaria para determinar qué tipo de respuesta devolver:

```php
use Illuminate\Http\Client\Request;

Http::fake(function (Request $request) {
    return Http::response('Hello World', 200);
});
```

<a name="inspecting-requests"></a>
### Inspeccionar solicitudes

Al falsificar respuestas, es posible que ocasionalmente desees inspeccionar las solicitudes que recibe el cliente para asegurarte de que tu aplicación envía los datos o encabezados correctos. Puedes lograrlo llamando al método `Http::assertSent` después de llamar a `Http::fake`.

El método `assertSent` acepta una función anónima (closure) que recibirá una instancia de `Illuminate\Http\Client\Request` y debe devolver un valor booleano que indique si la solicitud coincide con tus expectativas. Para que la prueba pase, se debe haber enviado al menos una solicitud que coincida con las expectativas indicadas:

```php
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

Http::fake();

Http::withHeaders([
    'X-First' => 'foo',
])->post('http://example.com/users', [
    'name' => 'Taylor',
    'role' => 'Developer',
]);

Http::assertSent(function (Request $request) {
    return $request->hasHeader('X-First', 'foo') &&
           $request->url() == 'http://example.com/users' &&
           $request['name'] == 'Taylor' &&
           $request['role'] == 'Developer';
});
```

Si es necesario, puedes afirmar que una solicitud específica no se envió usando el método `assertNotSent`:

```php
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

Http::fake();

Http::post('http://example.com/users', [
    'name' => 'Taylor',
    'role' => 'Developer',
]);

Http::assertNotSent(function (Request $request) {
    return $request->url() === 'http://example.com/posts';
});
```

Puedes usar el método `assertSentCount` para afirmar cuántas solicitudes se «enviaron» durante la prueba:

```php
Http::fake();

Http::assertSentCount(5);
```

O bien, puedes usar el método `assertNothingSent` para afirmar que no se envió ninguna solicitud durante la prueba:

```php
Http::fake();

Http::assertNothingSent();
```

<a name="recording-requests-and-responses"></a>
#### Registrar solicitudes/respuestas

Puedes usar el método `recorded` para recopilar todas las solicitudes y sus respuestas correspondientes. El método `recorded` devuelve una colección de arreglos que contiene instancias de `Illuminate\Http\Client\Request` y `Illuminate\Http\Client\Response`:

```php
Http::fake([
    'https://laravel.com' => Http::response(status: 500),
    'https://nova.laravel.com/' => Http::response(),
]);

Http::get('https://laravel.com');
Http::get('https://nova.laravel.com/');

$recorded = Http::recorded();

[$request, $response] = $recorded[0];
```

Además, el método `recorded` acepta una función anónima (closure) que recibirá una instancia de `Illuminate\Http\Client\Request` y una instancia de `Illuminate\Http\Client\Response` y se puede usar para filtrar pares de solicitud / respuesta según tus expectativas:

```php
use Illuminate\Http\Client\Request;
use Illuminate\Http\Client\Response;

Http::fake([
    'https://laravel.com' => Http::response(status: 500),
    'https://nova.laravel.com/' => Http::response(),
]);

Http::get('https://laravel.com');
Http::get('https://nova.laravel.com/');

$recorded = Http::recorded(function (Request $request, Response $response) {
    return $request->url() !== 'https://laravel.com' &&
           $response->successful();
});
```

<a name="preventing-stray-requests"></a>
### Evitar solicitudes no falsificadas

Si deseas garantizar que todas las solicitudes enviadas a través del cliente HTTP hayan sido falsificadas durante tu prueba individual o tu conjunto completo de pruebas, puedes llamar al método `preventStrayRequests`. Después de llamar a este método, cualquier solicitud que no tenga una respuesta falsificada correspondiente lanzará una excepción en lugar de realizar la solicitud HTTP real:

```php
use Illuminate\Support\Facades\Http;

Http::preventStrayRequests();

Http::fake([
    'github.com/*' => Http::response('ok'),
]);

// An "ok" response is returned...
Http::get('https://github.com/laravel/framework');

// Se lanza una excepción
Http::get('https://laravel.com');
```

A veces, es posible que desees evitar la mayoría de las solicitudes no falsificadas y, al mismo tiempo, permitir que se ejecuten solicitudes específicas. Para lograrlo, puedes pasar un arreglo de patrones de URL al método `allowStrayRequests`. Cualquier solicitud que coincida con uno de los patrones indicados estará permitida, mientras que todas las demás solicitudes seguirán lanzando una excepción:

```php
use Illuminate\Support\Facades\Http;

Http::preventStrayRequests();

Http::allowStrayRequests([
    'http://127.0.0.1:5000/*',
]);

// This request is executed...
Http::get('http://127.0.0.1:5000/generate');

// Se lanza una excepción
Http::get('https://laravel.com');
```

<a name="events"></a>
## Eventos

Laravel dispara tres eventos durante el proceso de envío de solicitudes HTTP. El evento `RequestSending` se dispara antes de que se envíe una solicitud, mientras que el evento `ResponseReceived` se dispara después de que se reciba una respuesta para una solicitud dada. El evento `ConnectionFailed` se dispara si no se recibe ninguna respuesta para una solicitud dada.

Ambos eventos, `RequestSending` y `ConnectionFailed`, contienen una propiedad pública `$request` que puedes usar para inspeccionar la instancia de `Illuminate\Http\Client\Request`. Del mismo modo, el evento `ResponseReceived` contiene una propiedad `$request` y también una propiedad `$response` que se puede usar para inspeccionar la instancia de `Illuminate\Http\Client\Response`. Puedes crear [escuchadores de eventos](/docs/{{version}}/events) para estos eventos dentro de tu aplicación:

```php
use Illuminate\Http\Client\Events\RequestSending;

class LogRequest
{
    /**
     * Handle the event.
     */
    public function handle(RequestSending $event): void
    {
        // $event->request ...
    }
}
```
