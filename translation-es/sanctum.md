# Laravel Sanctum

- [Introducción](#introduction)
    - [Cómo funciona](#how-it-works)
- [Instalación](#installation)
- [Configuración](#configuration)
    - [Personalización de los modelos predeterminados](#overriding-default-models)
- [Autenticación con tokens de API](#api-token-authentication)
    - [Emisión de tokens de API](#issuing-api-tokens)
    - [Capacidades del token](#token-abilities)
    - [Protección de rutas](#protecting-routes)
    - [Revocación de tokens](#revoking-tokens)
    - [Caducidad de los tokens](#token-expiration)
- [Autenticación de SPA](#spa-authentication)
    - [Configuración](#spa-configuration)
    - [Autenticación](#spa-authenticating)
    - [Protección de rutas](#protecting-spa-routes)
    - [Autorización de canales de difusión privados](#authorizing-private-broadcast-channels)
- [Autenticación de aplicaciones móviles](#mobile-application-authentication)
    - [Emisión de tokens de API](#issuing-mobile-api-tokens)
    - [Protección de rutas](#protecting-mobile-api-routes)
    - [Revocación de tokens](#revoking-mobile-api-tokens)
- [Pruebas](#testing)

<a name="introduction"></a>
## Introducción

[Laravel Sanctum](https://github.com/laravel/sanctum) proporciona un sistema de autenticación ligero para SPA (aplicaciones de página única), aplicaciones móviles y API simples basadas en tokens. Sanctum permite que cada usuario de tu aplicación genere varios tokens de API para su cuenta. A estos tokens se les pueden conceder capacidades / ámbitos que especifican qué acciones pueden realizar los tokens.

<a name="how-it-works"></a>
### Cómo funciona

Laravel Sanctum existe para resolver dos problemas separados. Hablemos de cada uno antes de profundizar en la biblioteca.

<a name="how-it-works-api-tokens"></a>
#### Tokens de API

En primer lugar, Sanctum es un paquete sencillo que puedes usar para emitir tokens de API a tus usuarios sin la complicación de OAuth. Esta característica está inspirada en GitHub y en otras aplicaciones que emiten "tokens de acceso personal". Por ejemplo, imagina que la "configuración de la cuenta" de tu aplicación tiene una pantalla donde un usuario puede generar un token de API para su cuenta. Puedes usar Sanctum para generar y administrar esos tokens. Estos tokens suelen tener un tiempo de caducidad muy prolongado (años), pero el usuario puede revocarlos manualmente en cualquier momento.

Laravel Sanctum ofrece esta característica almacenando los tokens de API de los usuarios en una sola tabla de la base de datos y autenticando las solicitudes HTTP entrantes a través del encabezado `Authorization`, que debe contener un token de API válido.

<a name="how-it-works-spa-authentication"></a>
#### Autenticación de SPA

En segundo lugar, Sanctum existe para ofrecer una forma sencilla de autenticar las aplicaciones de página única (SPA) que necesitan comunicarse con una API impulsada por Laravel. Estas SPA pueden existir en el mismo repositorio que tu aplicación de Laravel o pueden estar en un repositorio completamente separado, como una SPA creada con Next.js o Nuxt.

Para esta característica, Sanctum no utiliza tokens de ningún tipo. En su lugar, Sanctum utiliza los servicios de autenticación de sesión basados en cookies integrados en Laravel. Normalmente, Sanctum utiliza el guard de autenticación `web` de Laravel para lograrlo. Esto proporciona los beneficios de la protección CSRF, la autenticación de sesión y también protege contra la filtración de las credenciales de autenticación a través de XSS.

Sanctum solo intentará autenticarse con cookies cuando la solicitud entrante se origine en el frontend de tu propia SPA. Cuando Sanctum examina una solicitud HTTP entrante, primero buscará una cookie de autenticación y, si no hay ninguna, examinará el encabezado `Authorization` en busca de un token de API válido.

> [!NOTE]
> Está perfectamente bien usar Sanctum solo para la autenticación con tokens de API o solo para la autenticación de SPA. El hecho de que uses Sanctum no significa que debas usar ambas características que ofrece.

<a name="installation"></a>
## Instalación

Puedes instalar Laravel Sanctum mediante el comando de Artisan `install:api`:

```shell
php artisan install:api
```

A continuación, si planeas utilizar Sanctum para autenticar una SPA, consulta la sección [Autenticación de SPA](#spa-authentication) de esta documentación.

<a name="configuration"></a>
## Configuración

<a name="overriding-default-models"></a>
### Personalización de los modelos predeterminados

Aunque normalmente no es necesario, puedes extender el modelo `PersonalAccessToken` que Sanctum usa internamente:

```php
use Laravel\Sanctum\PersonalAccessToken as SanctumPersonalAccessToken;

class PersonalAccessToken extends SanctumPersonalAccessToken
{
    // ...
}
```

Después, puedes indicar a Sanctum que use tu modelo personalizado mediante el método `usePersonalAccessTokenModel` proporcionado por Sanctum. Normalmente, debes llamar a este método en el método `boot` del archivo `AppServiceProvider` de tu aplicación:

```php
use App\Models\Sanctum\PersonalAccessToken;
use Laravel\Sanctum\Sanctum;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Sanctum::usePersonalAccessTokenModel(PersonalAccessToken::class);
}
```

<a name="api-token-authentication"></a>
## Autenticación con tokens de API

> [!NOTE]
> No debes usar tokens de API para autenticar tu propia SPA. En su lugar, usa las [características de autenticación de SPA](#spa-authentication) integradas en Sanctum.

<a name="issuing-api-tokens"></a>
### Emisión de tokens de API

Sanctum te permite emitir tokens de API / tokens de acceso personal que se pueden usar para autenticar las solicitudes de API a tu aplicación. Al realizar solicitudes con tokens de API, el token debe incluirse en el encabezado `Authorization` como token `Bearer`.

Para empezar a emitir tokens para los usuarios, tu modelo User debe usar el trait `Laravel\Sanctum\HasApiTokens`:

```php
use Laravel\Sanctum\HasApiTokens;

class User extends Authenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
}
```

Para emitir un token, puedes usar el método `createToken`. El método `createToken` devuelve una instancia de `Laravel\Sanctum\NewAccessToken`. Los tokens de API se someten a un hash SHA-256 antes de almacenarse en tu base de datos, pero puedes acceder al valor en texto plano del token mediante la propiedad `plainTextToken` de la instancia de `NewAccessToken`. Debes mostrar este valor al usuario inmediatamente después de crear el token:

```php
use Illuminate\Http\Request;

Route::post('/tokens/create', function (Request $request) {
    $token = $request->user()->createToken($request->token_name);

    return ['token' => $token->plainTextToken];
});
```

Puedes acceder a todos los tokens del usuario mediante la relación de Eloquent `tokens` proporcionada por el trait `HasApiTokens`:

```php
foreach ($user->tokens as $token) {
    // ...
}
```

<a name="token-abilities"></a>
### Capacidades del token

Sanctum permite asignar "capacidades" a los tokens. Las capacidades cumplen una función similar a los "ámbitos" de OAuth. Puedes pasar como segundo argumento al método `createToken` un arreglo de capacidades expresadas como cadenas:

```php
return $user->createToken('token-name', ['server:update'])->plainTextToken;
```

Al gestionar una solicitud entrante autenticada mediante Sanctum, puedes determinar si el token tiene una capacidad determinada usando los métodos `tokenCan` o `tokenCant`:

```php
if ($user->tokenCan('server:update')) {
    // ...
}

if ($user->tokenCant('server:update')) {
    // ...
}
```

<a name="token-ability-middleware"></a>
#### Middleware de capacidad del token

Sanctum también incluye dos middleware que se pueden usar para verificar que una solicitud entrante esté autenticada con un token al que se le haya concedido una capacidad determinada. Para empezar, define los siguientes alias de middleware en el archivo `bootstrap/app.php` de tu aplicación:

```php
use Laravel\Sanctum\Http\Middleware\CheckAbilities;
use Laravel\Sanctum\Http\Middleware\CheckForAnyAbility;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->alias([
        'abilities' => CheckAbilities::class,
        'ability' => CheckForAnyAbility::class,
    ]);
})
```

El middleware `abilities` se puede asignar a una ruta para verificar que el token de la solicitud entrante tiene todas las capacidades enumeradas:

```php
Route::get('/orders', function () {
    // El token tiene ambas habilidades "check-status" y "place-orders"
})->middleware(['auth:sanctum', 'abilities:check-status,place-orders']);
```

El middleware `ability` se puede asignar a una ruta para verificar que el token de la solicitud entrante tiene *al menos una* de las capacidades enumeradas:

```php
Route::get('/orders', function () {
    // Token has the "check-status" or "place-orders" ability...
})->middleware(['auth:sanctum', 'ability:check-status,place-orders']);
```

<a name="first-party-ui-initiated-requests"></a>
#### Solicitudes iniciadas desde la interfaz de usuario propia

Por conveniencia, el método `tokenCan` siempre devolverá `true` si la solicitud autenticada entrante provenía de tu propia SPA y estás usando la [autenticación de SPA](#spa-authentication) integrada de Sanctum.

Sin embargo, esto no significa necesariamente que tu aplicación tenga que permitir que el usuario realice la acción. Normalmente, las [políticas de autorización](/docs/{{version}}/authorization#creating-policies) de tu aplicación determinarán si al token se le ha concedido el permiso para realizar las capacidades, además de comprobar que la propia instancia del usuario debería tener permiso para realizar la acción.

Por ejemplo, si imaginamos una aplicación que administra servidores, esto podría significar comprobar que el token está autorizado a actualizar servidores **y** que el servidor pertenece al usuario:

```php
return $request->user()->id === $server->user_id &&
       $request->user()->tokenCan('server:update');
```

Al principio, permitir que se llame al método `tokenCan` y que siempre devuelva `true` para las solicitudes iniciadas desde la interfaz de usuario propia puede parecer extraño; sin embargo, es conveniente poder suponer siempre que hay un token de API disponible y que se puede inspeccionar mediante el método `tokenCan`. Al adoptar este enfoque, siempre puedes llamar al método `tokenCan` dentro de las políticas de autorización de tu aplicación sin preocuparte por si la solicitud fue activada desde la interfaz de usuario de tu aplicación o fue iniciada por uno de los consumidores externos de tu API.

<a name="protecting-routes"></a>
### Protección de rutas

Para proteger las rutas de modo que todas las solicitudes entrantes deban estar autenticadas, debes adjuntar el guard de autenticación `sanctum` a tus rutas protegidas dentro de los archivos de rutas `routes/web.php` y `routes/api.php`. Este guard garantizará que las solicitudes entrantes se autentiquen como solicitudes con estado autenticadas por cookie, o que contengan un encabezado de token de API válido si la solicitud proviene de un tercero.

Quizá te preguntes por qué sugerimos que autentiques las rutas del archivo `routes/web.php` de tu aplicación usando el guard `sanctum`. Recuerda, Sanctum primero intentará autenticar las solicitudes entrantes usando la cookie de autenticación de sesión típica de Laravel. Si esa cookie no está presente, Sanctum intentará autenticar la solicitud usando un token en el encabezado `Authorization` de la solicitud. Además, autenticar todas las solicitudes usando Sanctum garantiza que siempre podamos llamar al método `tokenCan` en la instancia del usuario actualmente autenticado:

```php
use Illuminate\Http\Request;

Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

<a name="revoking-tokens"></a>
### Revocación de tokens

Puedes "revocar" tokens eliminándolos de tu base de datos usando la relación `tokens` proporcionada por el trait `Laravel\Sanctum\HasApiTokens`:

```php
// Revoke all tokens...
$user->tokens()->delete();

// Revocar el token que se utilizó para autenticar la solicitud actual
$request->user()->currentAccessToken()->delete();

// Revoke a specific token...
$user->tokens()->where('id', $tokenId)->delete();
```

<a name="token-expiration"></a>
### Caducidad de los tokens

Por defecto, los tokens de Sanctum nunca caducan y solo se pueden invalidar [revocando el token](#revoking-tokens). Sin embargo, si deseas configurar un tiempo de caducidad para los tokens de API de tu aplicación, puedes hacerlo mediante la opción de configuración `expiration` definida en el archivo de configuración `sanctum` de tu aplicación. Esta opción de configuración define la cantidad de minutos hasta que un token emitido se considere caducado:

```php
'expiration' => 525600,
```

Si deseas especificar el tiempo de caducidad de cada token de forma independiente, puedes hacerlo proporcionando el tiempo de caducidad como tercer argumento al método `createToken`:

```php
return $user->createToken(
    'token-name', ['*'], now()->plus(weeks: 1)
)->plainTextToken;
```

Si has configurado un tiempo de caducidad para los tokens de tu aplicación, también puede que desees [programar una tarea](/docs/{{version}}/scheduling) para eliminar los tokens caducados de tu aplicación. Afortunadamente, Sanctum incluye un comando de Artisan `sanctum:prune-expired` que puedes usar para lograrlo. Por ejemplo, puedes configurar una tarea programada para eliminar todos los registros de la base de datos de tokens que lleven caducados al menos 24 horas:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('sanctum:prune-expired --hours=24')->daily();
```

<a name="spa-authentication"></a>
## Autenticación de SPA

Sanctum también existe para proporcionar un método sencillo de autenticar las aplicaciones de página única (SPA) que necesitan comunicarse con una API impulsada por Laravel. Estas SPA pueden existir en el mismo repositorio que tu aplicación de Laravel o pueden estar en un repositorio completamente separado.

Para esta característica, Sanctum no utiliza tokens de ningún tipo. En su lugar, Sanctum utiliza los servicios de autenticación de sesión basados en cookies integrados en Laravel. Este enfoque de autenticación proporciona los beneficios de la protección CSRF, la autenticación de sesión y también protege contra la filtración de las credenciales de autenticación a través de XSS.

> [!WARNING]
> Para poder autenticarte, tu SPA y tu API deben compartir el mismo dominio de nivel superior. Sin embargo, pueden estar en subdominios diferentes. Además, debes asegurarte de enviar el encabezado `Accept: application/json` y el encabezado `Referer` u `Origin` con tu solicitud.

<a name="spa-configuration"></a>
### Configuración

<a name="configuring-your-first-party-domains"></a>
#### Configuración de tus dominios propios

En primer lugar, debes configurar desde qué dominios tu SPA realizará las solicitudes. Puedes configurar estos dominios usando la opción de configuración `stateful` en tu archivo de configuración `sanctum`. Este ajuste de configuración determina qué dominios mantendrán la autenticación "con estado" usando las cookies de sesión de Laravel cuando realicen solicitudes a tu API.

Para ayudarte a configurar tus dominios con estado propios, Sanctum proporciona dos funciones auxiliares que puedes incluir en la configuración. En primer lugar, `Sanctum::currentApplicationUrlWithPort()` devolverá la URL actual de la aplicación desde la variable de entorno `APP_URL`, y `Sanctum::currentRequestHost()` inyectará un marcador de posición en la lista de dominios con estado que, en tiempo de ejecución, será reemplazado por el host de la solicitud actual para que todas las solicitudes con el mismo dominio se consideren con estado.

> [!WARNING]
> Si accedes a tu aplicación mediante una URL que incluye un puerto (`127.0.0.1:8000`), debes asegurarte de incluir el número de puerto con el dominio.

<a name="sanctum-middleware"></a>
#### Middleware de Sanctum

A continuación, debes indicar a Laravel que las solicitudes entrantes desde tu SPA pueden autenticarse usando las cookies de sesión de Laravel, mientras permites a la vez que las solicitudes de terceros o de aplicaciones móviles se autentiquen usando tokens de API. Esto se puede lograr fácilmente invocando el método de middleware `statefulApi` en el archivo `bootstrap/app.php` de tu aplicación:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->statefulApi();
})
```

<a name="cors-and-cookies"></a>
#### CORS y cookies

Si tienes problemas para autenticarte con tu aplicación desde una SPA que se ejecuta en un subdominio separado, probablemente hayas configurado mal los ajustes de CORS (Cross-Origin Resource Sharing) o de la cookie de sesión.

El archivo de configuración `config/cors.php` no se publica por defecto. Si necesitas personalizar las opciones CORS de Laravel, debes publicar el archivo de configuración `cors` completo usando el comando de Artisan `config:publish`:

```shell
php artisan config:publish cors
```

A continuación, debes asegurarte de que la configuración CORS de tu aplicación devuelva el encabezado `Access-Control-Allow-Credentials` con un valor de `True`. Esto se puede lograr estableciendo la opción `supports_credentials` dentro del archivo de configuración `config/cors.php` de tu aplicación en `true`.

Además, debes habilitar las opciones `withCredentials` y `withXSRFToken` en la instancia global `axios` de tu aplicación. Esto se puede hacer en tu archivo `resources/js/app.js`. Si no estás usando Axios para hacer solicitudes HTTP desde tu frontend, debes aplicar la configuración equivalente en tu propio cliente HTTP:

```js
axios.defaults.withCredentials = true;
axios.defaults.withXSRFToken = true;
```

Por último, debes asegurarte de que la configuración del dominio de la cookie de sesión de tu aplicación admita cualquier subdominio de tu dominio raíz. Puedes lograrlo anteponiendo un `.` inicial al dominio dentro del archivo de configuración `config/session.php` de tu aplicación:

```php
'domain' => '.domain.com',
```

<a name="spa-authenticating"></a>
### Autenticación

<a name="csrf-protection"></a>
#### Protección CSRF

Para autenticar tu SPA, la página de "inicio de sesión" de tu SPA primero debe realizar una solicitud al endpoint `/sanctum/csrf-cookie` para inicializar la protección CSRF de la aplicación:

```js
axios.get('/sanctum/csrf-cookie').then(response => {
    // Login...
});
```

Durante esta solicitud, Laravel establecerá una cookie `XSRF-TOKEN` que contiene el token CSRF actual. Este token luego debe decodificarse desde la URL y pasarse en un encabezado `X-XSRF-TOKEN` en las solicitudes siguientes, algo que algunas bibliotecas de cliente HTTP como Axios y Angular HttpClient harán automáticamente por ti. Si tu biblioteca HTTP de JavaScript no establece el valor por ti, deberás establecer manualmente el encabezado `X-XSRF-TOKEN` para que coincida con el valor decodificado desde la URL de la cookie `XSRF-TOKEN` que establece esta ruta.

<a name="logging-in"></a>
#### Inicio de sesión

Una vez inicializada la protección CSRF, debes realizar una solicitud `POST` a la ruta `/login` de tu aplicación de Laravel. Esta ruta `/login` puede [implementarse manualmente](/docs/{{version}}/authentication#authenticating-users) o utilizando un paquete de autenticación headless como [Laravel Fortify](/docs/{{version}}/fortify).

Si la solicitud de inicio de sesión es correcta, estarás autenticado y las solicitudes siguientes a las rutas de tu aplicación se autenticarán automáticamente mediante la cookie de sesión que la aplicación de Laravel emitió a tu cliente. Además, dado que tu aplicación ya realizó una solicitud a la ruta `/sanctum/csrf-cookie`, las solicitudes siguientes deberían recibir automáticamente protección CSRF siempre que tu cliente HTTP de JavaScript envíe el valor de la cookie `XSRF-TOKEN` en el encabezado `X-XSRF-TOKEN`.

Por supuesto, si la sesión de tu usuario caduca por falta de actividad, las solicitudes siguientes a la aplicación de Laravel pueden recibir una respuesta de error HTTP 401 o 419. En este caso, debes redirigir al usuario a la página de inicio de sesión de tu SPA.

Dado que este enfoque de autenticación de SPA está basado en sesiones, puedes usar los servicios de autenticación estándar de Laravel, incluida la funcionalidad de ["remember me"](/docs/{{version}}/authentication#remembering-users).

> [!WARNING]
> Puedes escribir tu propio endpoint `/login`; sin embargo, debes asegurarte de que autentique al usuario usando los [servicios estándar de autenticación basados en sesión que proporciona Laravel](/docs/{{version}}/authentication#authenticating-users). Normalmente, esto significa usar el guard de autenticación `web`.

<a name="protecting-spa-routes"></a>
### Protección de rutas

Para proteger las rutas de modo que todas las solicitudes entrantes deban estar autenticadas, debes adjuntar el guard de autenticación `sanctum` a tus rutas de API dentro del archivo `routes/api.php`. Este guard garantizará que las solicitudes entrantes se autentiquen como solicitudes autenticadas con estado desde tu SPA o que contengan un encabezado de token de API válido si la solicitud proviene de un tercero:

```php
use Illuminate\Http\Request;

Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

<a name="authorizing-private-broadcast-channels"></a>
### Autorización de canales de difusión privados

Si tu SPA necesita autenticarse con [canales de difusión privados y de presencia](/docs/{{version}}/broadcasting#authorizing-channels), debes eliminar la entrada `channels` del método `withRouting` contenido en el archivo `bootstrap/app.php` de tu aplicación. En su lugar, debes invocar el método `withBroadcasting` para que puedas especificar el middleware correcto para las rutas de difusión de tu aplicación:

```php
return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        // ...
    )
    ->withBroadcasting(
        __DIR__.'/../routes/channels.php',
        ['prefix' => 'api', 'middleware' => ['api', 'auth:sanctum']],
    )
    ->create();
```

A continuación, para que las solicitudes de autorización de Pusher tengan éxito, deberás proporcionar un `authorizer` personalizado de Pusher al inicializar [Laravel Echo](/docs/{{version}}/broadcasting#client-side-installation). Esto permite a tu aplicación configurar Pusher para que use la instancia de `axios` que está [configurada correctamente para solicitudes entre dominios](#cors-and-cookies):

```js
window.Echo = new Echo({
    broadcaster: "pusher",
    cluster: import.meta.env.VITE_PUSHER_APP_CLUSTER,
    encrypted: true,
    key: import.meta.env.VITE_PUSHER_APP_KEY,
    authorizer: (channel, options) => {
        return {
            authorize: (socketId, callback) => {
                axios.post('/api/broadcasting/auth', {
                    socket_id: socketId,
                    channel_name: channel.name
                })
                .then(response => {
                    callback(false, response.data);
                })
                .catch(error => {
                    callback(true, error);
                });
            }
        };
    },
})
```

<a name="mobile-application-authentication"></a>
## Autenticación de aplicaciones móviles

También puedes usar los tokens de Sanctum para autenticar las solicitudes de tu aplicación móvil a tu API. El proceso de autenticación de las solicitudes de aplicaciones móviles es similar a la autenticación de solicitudes de API de terceros; sin embargo, hay pequeñas diferencias en cómo emitirás los tokens de API.

<a name="issuing-mobile-api-tokens"></a>
### Emisión de tokens de API

Para empezar, crea una ruta que acepte el correo electrónico / nombre de usuario, la contraseña y el nombre del dispositivo del usuario, y luego intercambie esas credenciales por un nuevo token de Sanctum. El "nombre del dispositivo" proporcionado a este endpoint tiene fines informativos y puede ser cualquier valor que desees. En general, el valor del nombre del dispositivo debe ser un nombre que el usuario reconozca, como "Nuno's iPhone 17".

Normalmente, realizarás una solicitud al endpoint del token desde la pantalla de "inicio de sesión" de tu aplicación móvil. El endpoint devolverá el token de API en texto plano, que luego se puede almacenar en el dispositivo móvil y usarse para realizar solicitudes de API adicionales:

```php
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Validation\ValidationException;

Route::post('/sanctum/token', function (Request $request) {
    $request->validate([
        'email' => 'required|email',
        'password' => 'required',
        'device_name' => 'required',
    ]);

    $user = User::where('email', $request->email)->first();

    if (! $user || ! Hash::check($request->password, $user->password)) {
        throw ValidationException::withMessages([
            'email' => ['The provided credentials are incorrect.'],
        ]);
    }

    return $user->createToken($request->device_name)->plainTextToken;
});
```

Cuando la aplicación móvil use el token para realizar una solicitud de API a tu aplicación, debe pasar el token en el encabezado `Authorization` como token `Bearer`.

> [!NOTE]
> Al emitir tokens para una aplicación móvil, también puedes especificar [capacidades del token](#token-abilities).

<a name="protecting-mobile-api-routes"></a>
### Protección de rutas

Como se documentó anteriormente, puedes proteger las rutas de modo que todas las solicitudes entrantes deban estar autenticadas adjuntando el guard de autenticación `sanctum` a las rutas:

```php
Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

<a name="revoking-mobile-api-tokens"></a>
### Revocación de tokens

Para permitir que los usuarios revoquen los tokens de API emitidos a dispositivos móviles, puedes enumerarlos por nombre, junto con un botón "Revocar", dentro de una sección de "configuración de la cuenta" de la interfaz de usuario de tu aplicación web. Cuando el usuario haga clic en el botón "Revocar", puedes eliminar el token de la base de datos. Recuerda, puedes acceder a los tokens de API de un usuario mediante la relación `tokens` proporcionada por el trait `Laravel\Sanctum\HasApiTokens`:

```php
// Revoke all tokens...
$user->tokens()->delete();

// Revoke a specific token...
$user->tokens()->where('id', $tokenId)->delete();
```

<a name="testing"></a>
## Pruebas

Durante las pruebas, el método `Sanctum::actingAs` se puede usar para autenticar a un usuario y especificar qué capacidades se deben conceder a su token:

```php tab=Pest
use App\Models\User;
use Laravel\Sanctum\Sanctum;

test('task list can be retrieved', function () {
    Sanctum::actingAs(
        User::factory()->create(),
        ['view-tasks']
    );

    $response = $this->get('/api/task');

    $response->assertOk();
});
```

```php tab=PHPUnit
use App\Models\User;
use Laravel\Sanctum\Sanctum;

public function test_task_list_can_be_retrieved(): void
{
    Sanctum::actingAs(
        User::factory()->create(),
        ['view-tasks']
    );

    $response = $this->get('/api/task');

    $response->assertOk();
}
```

Si deseas conceder todas las capacidades al token, debes incluir `*` en la lista de capacidades proporcionada al método `actingAs`:

```php
Sanctum::actingAs(
    User::factory()->create(),
    ['*']
);
```
