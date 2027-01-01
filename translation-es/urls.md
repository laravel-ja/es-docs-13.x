# Generación de URL

- [Introducción](#introduction)
- [Conceptos básicos](#the-basics)
    - [Generación de URL](#generating-urls)
    - [Acceder a la URL actual](#accessing-the-current-url)
- [URL para rutas con nombre](#urls-for-named-routes)
    - [URL firmadas](#signed-urls)
- [URL para acciones del controlador](#urls-for-controller-actions)
- [Objetos URI fluidos](#fluent-uri-objects)
- [Valores predeterminados](#default-values)

<a name="introduction"></a>
## Introducción

Laravel proporciona varios auxiliares para ayudarte a generar URL para tu aplicación. Estos auxiliares son especialmente útiles al crear enlaces en tus plantillas y respuestas de API, o al generar respuestas de redirección a otra parte de tu aplicación.

<a name="the-basics"></a>
## Conceptos básicos

<a name="generating-urls"></a>
### Generación de URL

La función auxiliar `url` se puede usar para generar URL arbitrarias para tu aplicación. La URL generada usará automáticamente el esquema (HTTP o HTTPS) y el host de la solicitud actual que está siendo procesada por la aplicación:

```php
$post = App\Models\Post::find(1);

echo url("/posts/{$post->id}");

// http://example.com/posts/1
```

Para generar una URL con parámetros de cadena de consulta, puedes usar el método `query`:

```php
echo url()->query('/posts', ['search' => 'Laravel']);

// https://example.com/posts?search=Laravel

echo url()->query('/posts?sort=latest', ['search' => 'Laravel']);

// http://example.com/posts?sort=latest&search=Laravel
```

Proporcionar parámetros de cadena de consulta que ya existen en la ruta sobrescribirá su valor existente:

```php
echo url()->query('/posts?sort=latest', ['sort' => 'oldest']);

// http://example.com/posts?sort=oldest
```

También se pueden pasar arreglos de valores como parámetros de consulta. Los valores se asociarán correctamente con sus claves y se codificarán en la URL generada:

```php
echo $url = url()->query('/posts', ['columns' => ['title', 'body']]);

// http://example.com/posts?columns%5B0%5D=title&columns%5B1%5D=body

echo urldecode($url);

// http://example.com/posts?columns[0]=title&columns[1]=body
```

<a name="accessing-the-current-url"></a>
### Acceder a la URL actual

Si no se proporciona ninguna ruta al auxiliar `url`, se devuelve una instancia de `Illuminate\Routing\UrlGenerator`, lo que te permite acceder a la información sobre la URL actual:

```php
// Obtener la URL actual sin la cadena de consulta
echo url()->current();

// Get the current URL including the query string...
echo url()->full();
```

También se puede acceder a cada uno de estos métodos a través de la [fachada](/docs/{{version}}/facades) `URL`:

```php
use Illuminate\Support\Facades\URL;

echo URL::current();
```

<a name="accessing-the-previous-url"></a>
#### Acceder a la URL anterior

A veces es útil conocer la URL anterior desde la que llega el usuario. Puedes acceder a la URL anterior a través de los métodos `previous` y `previousPath` del auxiliar `url`:

```php
// Obtener la URL completa de la solicitud anterior
echo url()->previous();

// Get the path for the previous request...
echo url()->previousPath();
```

O bien, a través de la [sesión](/docs/{{version}}/session), puedes acceder a la URL anterior como una instancia de [URI fluido](#fluent-uri-objects):

```php
use Illuminate\Http\Request;

Route::post('/users', function (Request $request) {
    $previousUri = $request->session()->previousUri();

    // ...
});
```

También es posible recuperar el nombre de la ruta de la URL visitada anteriormente a través de la sesión:

```php
$previousRoute = $request->session()->previousRoute();
```

<a name="urls-for-named-routes"></a>
## URL para rutas con nombre

El auxiliar `route` se puede usar para generar URL a [rutas con nombre](/docs/{{version}}/routing#named-routes). Las rutas con nombre te permiten generar URL sin estar acoplado a la URL real definida en la ruta. Por lo tanto, si la URL de la ruta cambia, no es necesario realizar ningún cambio en tus llamadas a la función `route`. Por ejemplo, imagina que tu aplicación contiene una ruta definida de la siguiente manera:

```php
Route::get('/post/{post}', function (Post $post) {
    // ...
})->name('post.show');
```

Para generar una URL para esta ruta, puedes usar el auxiliar `route` de la siguiente manera:

```php
echo route('post.show', ['post' => 1]);

// http://example.com/post/1
```

Por supuesto, el auxiliar `route` también se puede usar para generar URL para rutas con múltiples parámetros:

```php
Route::get('/post/{post}/comment/{comment}', function (Post $post, Comment $comment) {
    // ...
})->name('comment.show');

echo route('comment.show', ['post' => 1, 'comment' => 3]);

// http://example.com/post/1/comment/3
```

Cualquier elemento adicional del arreglo que no corresponda a los parámetros de definición de la ruta se agregará a la cadena de consulta de la URL:

```php
echo route('post.show', ['post' => 1, 'search' => 'rocket']);

// http://example.com/post/1?search=rocket
```

<a name="eloquent-models"></a>
#### Modelos de Eloquent

A menudo generarás URL usando la clave de ruta (generalmente la clave primaria) de [modelos de Eloquent](/docs/{{version}}/eloquent). Por esta razón, puedes pasar modelos de Eloquent como valores de parámetro. El auxiliar `route` extraerá automáticamente la clave de ruta del modelo:

```php
echo route('post.show', ['post' => $post]);
```

<a name="signed-urls"></a>
### URL firmadas

Laravel te permite crear fácilmente URL "firmadas" para rutas con nombre. Estas URL tienen un hash de "firma" agregado a la cadena de consulta, lo que permite a Laravel verificar que la URL no ha sido modificada desde su creación. Las URL firmadas son especialmente útiles para rutas a las que se puede acceder públicamente, pero que necesitan una capa de protección contra la manipulación de la URL.

Por ejemplo, podrías usar URL firmadas para implementar un enlace público de "cancelación de suscripción" que se envía por correo electrónico a tus clientes. Para crear una URL firmada para una ruta con nombre, usa el método `signedRoute` de la fachada `URL`:

```php
use Illuminate\Support\Facades\URL;

return URL::signedRoute('unsubscribe', ['user' => 1]);
```

Puedes excluir el dominio del hash de la URL firmada proporcionando el argumento `absolute` al método `signedRoute`:

```php
return URL::signedRoute('unsubscribe', ['user' => 1], absolute: false);
```

Si deseas generar una URL de ruta firmada temporal que expire después de una cantidad de tiempo especificada, puedes usar el método `temporarySignedRoute`. Cuando Laravel valida una URL de ruta firmada temporal, se asegurará de que la marca de tiempo de vencimiento codificada en la URL firmada no haya transcurrido:

```php
use Illuminate\Support\Facades\URL;

return URL::temporarySignedRoute(
    'unsubscribe', now()->plus(minutes: 30), ['user' => 1]
);
```

<a name="validating-signed-route-requests"></a>
#### Validación de solicitudes de rutas firmadas

Para verificar que una solicitud entrante tiene una firma válida, debes llamar al método `hasValidSignature` en la instancia entrante de `Illuminate\Http\Request`:

```php
use Illuminate\Http\Request;

Route::get('/unsubscribe/{user}', function (Request $request) {
    if (! $request->hasValidSignature()) {
        abort(401);
    }

    // ...
})->name('unsubscribe');
```

A veces, es posible que necesites permitir que el frontend de tu aplicación agregue datos a una URL firmada, como cuando se realiza una paginación del lado del cliente. Por lo tanto, puedes especificar los parámetros de consulta de la solicitud que deben ignorarse al validar una URL firmada usando el método `hasValidSignatureWhileIgnoring`. Recuerda, ignorar parámetros permite que cualquiera modifique esos parámetros en la solicitud:

```php
if (! $request->hasValidSignatureWhileIgnoring(['page', 'order'])) {
    abort(401);
}
```

En lugar de validar las URL firmadas usando la instancia de la solicitud entrante, puedes asignar el `signed` (`Illuminate\Routing\Middleware\ValidateSignature`) [middleware](/docs/{{version}}/middleware) a la ruta. Si la solicitud entrante no tiene una firma válida, el middleware devolverá automáticamente una respuesta HTTP `403`:

```php
Route::post('/unsubscribe/{user}', function (Request $request) {
    // ...
})->name('unsubscribe')->middleware('signed');
```

Si tus URL firmadas no incluyen el dominio en el hash de la URL, debes proporcionar el argumento `relative` al middleware:

```php
Route::post('/unsubscribe/{user}', function (Request $request) {
    // ...
})->name('unsubscribe')->middleware('signed:relative');
```

> [!WARNING]
> Una firma solo cubre la ruta y la cadena de consulta de la URL. Cualquier otro dato de entrada de la solicitud, como el cuerpo de un formulario o una solicitud JSON, no está firmado y el usuario puede modificarlo libremente. Como Laravel combina estas fuentes de entrada y da prioridad al cuerpo de la solicitud sobre la cadena de consulta, recuperar la entrada con cualquier método que no sea `query`, como `input`, `all` o una propiedad dinámica de la solicitud, puede devolver valores sin firmar que sobrescriban los valores firmados de tu cadena de consulta. Por lo tanto, siempre debes recuperar los valores firmados usando el método `query`, como `$request->query('email')`. Esto incluye las solicitudes `GET`, ya que una solicitud `GET` especialmente elaborada aún puede contener un cuerpo de solicitud JSON.

<a name="responding-to-invalid-signed-routes"></a>
#### Responder a rutas firmadas no válidas

Cuando alguien visita una URL firmada que ha expirado, recibirá una página de error genérica para el código de estado HTTP `403`. Sin embargo, puedes personalizar este comportamiento definiendo un closure personalizado "render" para la excepción `InvalidSignatureException` en el archivo `bootstrap/app.php` de tu aplicación:

```php
use Illuminate\Routing\Exceptions\InvalidSignatureException;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->render(function (InvalidSignatureException $e) {
        return response()->view('errors.link-expired', status: 403);
    });
})
```

<a name="urls-for-controller-actions"></a>
## URL para acciones del controlador

La función `action` genera una URL para la acción del controlador dada:

```php
use App\Http\Controllers\HomeController;

$url = action([HomeController::class, 'index']);
```

Si el método del controlador acepta parámetros de ruta, puedes pasar un arreglo asociativo de parámetros de ruta como segundo argumento de la función:

```php
$url = action([UserController::class, 'profile'], ['id' => 1]);
```

<a name="fluent-uri-objects"></a>
## Objetos URI fluidos

La clase `Uri` de Laravel proporciona una interfaz conveniente y fluida para crear y manipular URI mediante objetos. Esta clase encapsula la funcionalidad proporcionada por el paquete League URI subyacente y se integra perfectamente con el sistema de enrutamiento de Laravel.

Puedes crear una instancia de `Uri` fácilmente usando métodos estáticos:

```php
use App\Http\Controllers\UserController;
use App\Http\Controllers\InvokableController;
use Illuminate\Support\Uri;

// Generate a URI instance from the given string...
$uri = Uri::of('https://example.com/path');

// Generate URI instances to paths, named routes, or controller actions...
$uri = Uri::to('/dashboard');
$uri = Uri::route('users.show', ['user' => 1]);
$uri = Uri::signedRoute('users.show', ['user' => 1]);
$uri = Uri::temporarySignedRoute('user.index', now()->plus(minutes: 5));
$uri = Uri::action([UserController::class, 'index']);
$uri = Uri::action(InvokableController::class);

// Generar una instancia de URI a partir de la URL de la solicitud actual
$uri = $request->uri();

// Generate a URI instance from the previous request URL...
$uri = $request->session()->previousUri();
```

Una vez que tengas una instancia de URI, puedes modificarla de forma fluida:

```php
$uri = Uri::of('https://example.com')
    ->withScheme('http')
    ->withHost('test.com')
    ->withPort(8000)
    ->withPath('/users')
    ->withQuery(['page' => 2])
    ->withFragment('section-1');
```

Para obtener más información sobre cómo trabajar con objetos URI fluidos, consulta la [documentación de URI](/docs/{{version}}/helpers#uri).

<a name="default-values"></a>
## Valores predeterminados

Para algunas aplicaciones, es posible que desees especificar valores predeterminados para toda la solicitud en ciertos parámetros de URL. Por ejemplo, imagina que muchas de tus rutas definen un parámetro `{locale}`:

```php
Route::get('/{locale}/posts', function () {
    // ...
})->name('post.index');
```

Es engorroso pasar siempre `locale` cada vez que llamas al auxiliar `route`. Por lo tanto, puedes usar el método `URL::defaults` para definir un valor predeterminado para este parámetro que siempre se aplicará durante la solicitud actual. Es posible que desees llamar a este método desde un [middleware de ruta](/docs/{{version}}/middleware#assigning-middleware-to-routes) para tener acceso a la solicitud actual:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\URL;
use Symfony\Component\HttpFoundation\Response;

class SetDefaultLocaleForUrls
{
    /**
     * Manejar una solicitud entrante
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        URL::defaults(['locale' => $request->user()->locale]);

        return $next($request);
    }
}
```

Una vez que se ha establecido el valor predeterminado para el parámetro `locale`, ya no es necesario pasar su valor al generar URL mediante el auxiliar `route`.

<a name="url-defaults-middleware-priority"></a>
#### Valores predeterminados de URL y prioridad del middleware

Establecer valores predeterminados de URL puede interferir con el manejo que hace Laravel de la vinculación implícita de modelos. Por lo tanto, debes [dar prioridad a tu middleware](/docs/{{version}}/middleware#sorting-middleware) que establece valores predeterminados de URL para que se ejecute antes del middleware `SubstituteBindings` propio de Laravel. Puedes lograrlo usando el método `priority` del middleware en el archivo `bootstrap/app.php` de tu aplicación:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->prependToPriorityList(
        before: \Illuminate\Routing\Middleware\SubstituteBindings::class,
        prepend: \App\Http\Middleware\SetDefaultLocaleForUrls::class,
    );
})
```
