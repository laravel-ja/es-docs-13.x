# Protección contra CSRF

- [Introducción](#csrf-introduction)
- [Prevención de solicitudes CSRF](#preventing-csrf-requests)
    - [Verificación de origen](#origin-verification)
    - [Exclusión de URI](#csrf-excluding-uris)
- [X-CSRF-Token](#csrf-x-csrf-token)
- [X-XSRF-Token](#csrf-x-xsrf-token)

<a name="csrf-introduction"></a>
## Introducción

Las falsificaciones de solicitudes entre sitios son un tipo de exploit malicioso en el que se ejecutan comandos no autorizados en nombre de un usuario autenticado. Afortunadamente, Laravel facilita la protección de tu aplicación frente a ataques de [falsificación de solicitudes entre sitios](https://en.wikipedia.org/wiki/Cross-site_request_forgery) (CSRF).

<a name="csrf-explanation"></a>
#### Explicación de la vulnerabilidad

En caso de que no estés familiarizado con las falsificaciones de solicitudes entre sitios, veamos un ejemplo de cómo se puede explotar esta vulnerabilidad. Imagina que tu aplicación tiene una ruta `/user/email` que acepta una solicitud `POST` para cambiar la dirección de correo electrónico del usuario autenticado. Probablemente, esta ruta espera que un campo de entrada `email` contenga la dirección de correo electrónico que el usuario quiere empezar a utilizar.

Sin protección CSRF, un sitio web malicioso podría crear un formulario HTML que apunte a la ruta `/user/email` de tu aplicación y envíe la dirección de correo electrónico del propio usuario malicioso:

```blade
<form action="https://your-application.com/user/email" method="POST">
    <input type="email" value="malicious-email@example.com">
</form>

<script>
    document.forms[0].submit();
</script>
```

Si el sitio web malicioso envía automáticamente el formulario cuando se carga la página, el usuario malicioso solo necesita atraer a un usuario desprevenido de tu aplicación para que visite su sitio web y su dirección de correo electrónico se cambiará en tu aplicación.

Para prevenir esta vulnerabilidad, debemos inspeccionar cada solicitud `POST`, `PUT`, `PATCH`, `DELETE` o `QUERY` entrante en busca de un valor de sesión secreto al que la aplicación maliciosa no puede acceder.

<a name="preventing-csrf-requests"></a>
## Prevención de solicitudes CSRF

El `Illuminate\Foundation\Http\Middleware\PreventRequestForgery` [middleware](/docs/{{version}}/middleware), que se incluye en el grupo de middleware `web` de forma predeterminada, protege tu aplicación contra falsificaciones de solicitudes entre sitios mediante un enfoque de dos capas.

En primer lugar, el middleware comprueba el encabezado `Sec-Fetch-Site` del navegador. Los navegadores modernos establecen automáticamente este encabezado en cada solicitud, indicando si se originó desde el mismo origen, el mismo sitio o una fuente entre sitios. Si el encabezado indica que la solicitud proviene del mismo origen, la solicitud se permite inmediatamente sin ninguna verificación de token.

Si la verificación de origen no pasa — por ejemplo, porque la solicitud proviene de un navegador más antiguo que no envía el encabezado `Sec-Fetch-Site` o porque la conexión no es segura — el middleware recurre a la validación tradicional de tokens CSRF.

Laravel genera automáticamente un "token" CSRF para cada [sesión de usuario](/docs/{{version}}/session) activa administrada por la aplicación. Este token se utiliza para verificar que el usuario autenticado es la persona que realmente realiza las solicitudes a la aplicación. Dado que este token se almacena en la sesión del usuario y cambia cada vez que se regenera la sesión, una aplicación maliciosa no puede acceder a él.

El token CSRF de la sesión actual se puede obtener a través de la sesión de la solicitud o mediante la función auxiliar `csrf_token`:

```php
use Illuminate\Http\Request;

Route::get('/token', function (Request $request) {
    $token = $request->session()->token();

    $token = csrf_token();

    // ...
});
```

Cada vez que definas un formulario HTML "POST", "PUT", "PATCH" o "DELETE" en tu aplicación, debes incluir en el formulario un campo oculto `_token` para el token CSRF, de modo que el middleware de protección CSRF pueda validar la solicitud. Por comodidad, puedes utilizar la directiva Blade `@csrf` para generar el campo oculto del token:

```blade
<form method="POST" action="/profile">
    @csrf

    <!-- Equivalent to... -->
    <input type="hidden" name="_token" value="{{ csrf_token() }}" />
</form>
```

<a name="csrf-tokens-and-spas"></a>
#### Tokens CSRF y SPA

Si estás creando una SPA que utiliza Laravel como backend de API, debes consultar la [documentación de Laravel Sanctum](/docs/{{version}}/sanctum) para obtener información sobre cómo autenticarte con tu API y protegerte contra vulnerabilidades CSRF.

<a name="origin-verification"></a>
### Verificación de origen

Como se discutió anteriormente, el middleware de protección contra la falsificación de solicitudes de Laravel comprueba primero el encabezado `Sec-Fetch-Site` para determinar si la solicitud proviene del mismo origen. De forma predeterminada, si esta comprobación no pasa, el middleware recurre a la validación de tokens CSRF.

Sin embargo, si deseas depender únicamente de la verificación de origen y deshabilitar por completo el respaldo de token CSRF, puedes hacerlo utilizando el método `preventRequestForgery` en el archivo `bootstrap/app.php` de tu aplicación:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(originOnly: true);
})
```

Cuando se utiliza el modo de solo origen, las solicitudes que no superan la verificación de origen recibirán una respuesta HTTP `403` en lugar de la respuesta `419` típicamente asociada con discrepancias de tokens CSRF.

> [!WARNING]
> El encabezado `Sec-Fetch-Site` solo lo envían los navegadores a través de conexiones seguras (HTTPS). Si tu aplicación no se sirve a través de HTTPS, la verificación de origen no estará disponible y el middleware recurrirá a la validación de tokens CSRF.

Si tu aplicación necesita aceptar solicitudes desde subdominios (por ejemplo, `dashboard.example.com` aceptando solicitudes desde `example.com`), puedes permitir solicitudes del mismo sitio además de las solicitudes del mismo origen:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(allowSameSite: true);
})
```

<a name="csrf-excluding-uris"></a>
### Exclusión de URI de la protección CSRF

A veces es posible que desees excluir un conjunto de URI de la protección CSRF. Por ejemplo, si estás utilizando [Stripe](https://stripe.com) para procesar pagos y estás utilizando su sistema de webhooks, necesitarás excluir la ruta del controlador de webhook de Stripe de la protección CSRF, ya que Stripe no sabrá qué token CSRF enviar a tus rutas.

Por lo general, debes colocar este tipo de rutas fuera del grupo de middleware `web` que Laravel aplica a todas las rutas en el archivo `routes/web.php`. Sin embargo, también puedes excluir rutas específicas proporcionando sus URI al método `preventRequestForgery` en el archivo `bootstrap/app.php` de tu aplicación:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'stripe/*',
        'http://example.com/foo/bar',
        'http://example.com/foo/*',
    ]);
})
```

> [!NOTE]
> Por comodidad, el middleware CSRF se deshabilita automáticamente para todas las rutas cuando se [ejecutan pruebas](/docs/{{version}}/testing).

<a name="csrf-x-csrf-token"></a>
## X-CSRF-TOKEN

Además de comprobar el token CSRF como parámetro POST, el middleware `PreventRequestForgery` también comprobará el encabezado de solicitud `X-CSRF-TOKEN`. Podrías, por ejemplo, almacenar el token en una etiqueta HTML `meta`:

```blade
<meta name="csrf-token" content="{{ csrf_token() }}">
```

Luego, puedes indicar a una biblioteca como jQuery que añada automáticamente el token a todos los encabezados de solicitud. Esto proporciona una protección CSRF simple y conveniente para tus aplicaciones basadas en AJAX que utilizan tecnología JavaScript heredada:

```js
$.ajaxSetup({
    headers: {
        'X-CSRF-TOKEN': $('meta[name="csrf-token"]').attr('content')
    }
});
```

<a name="csrf-x-xsrf-token"></a>
## X-XSRF-TOKEN

Laravel almacena el token CSRF actual en una cookie cifrada `XSRF-TOKEN` que se incluye con cada respuesta generada por el framework. Puedes utilizar el valor de la cookie para establecer el encabezado de solicitud `X-XSRF-TOKEN`.

Esta cookie se envía principalmente para comodidad del desarrollador, ya que algunos frameworks y bibliotecas JavaScript, como Angular y Axios, colocan automáticamente su valor en el encabezado `X-XSRF-TOKEN` en las solicitudes del mismo origen.
