# Laravel Socialite

- [Introducción](#introduction)
- [Instalación](#installation)
- [Actualización de Socialite](#upgrading-socialite)
- [Configuración](#configuration)
- [Autenticación](#authentication)
    - [Enrutamiento](#routing)
    - [Autenticación y almacenamiento](#authentication-and-storage)
    - [Alcances de acceso](#access-scopes)
    - [Alcances del bot de Slack](#slack-bot-scopes)
    - [Parámetros opcionales](#optional-parameters)
- [Obtener detalles del usuario](#retrieving-user-details)
- [Pruebas](#testing)

<a name="introduction"></a>
## Introducción

Además de la autenticación típica basada en formularios, Laravel también proporciona una forma sencilla y cómoda de autenticarse con proveedores OAuth usando [Laravel Socialite](https://github.com/laravel/socialite). Socialite actualmente admite la autenticación a través de Facebook, X, LinkedIn, Google, GitHub, GitLab, Bitbucket y Slack.

> [!NOTE]
> Hay adaptadores para otras plataformas disponibles mediante el sitio web [Socialite Providers](https://socialiteproviders.com/) impulsado por la comunidad.

<a name="installation"></a>
## Instalación

Para empezar a usar Socialite, utiliza el gestor de paquetes Composer para agregar el paquete a las dependencias de tu proyecto:

```shell
composer require laravel/socialite
```

<a name="upgrading-socialite"></a>
## Actualización de Socialite

Al actualizar a una nueva versión principal de Socialite, es importante que revises cuidadosamente [la guía de actualización](https://github.com/laravel/socialite/blob/master/UPGRADE.md).

<a name="configuration"></a>
## Configuración

Antes de usar Socialite, deberás agregar las credenciales de los proveedores OAuth que tu aplicación utiliza. Por lo general, estas credenciales se pueden obtener creando una "aplicación de desarrollador" en el panel del servicio con el que te autenticarás.

Estas credenciales deben colocarse en el archivo de configuración `config/services.php` de tu aplicación, y deben usar la clave `facebook`, `x`, `linkedin-openid`, `google`, `github`, `gitlab`, `bitbucket`, `slack` o `slack-openid`, dependiendo de los proveedores que tu aplicación requiera:

```php
'github' => [
    'client_id' => env('GITHUB_CLIENT_ID'),
    'client_secret' => env('GITHUB_CLIENT_SECRET'),
    'redirect' => 'http://example.com/callback-url',
],
```

> [!NOTE]
> Si la opción `redirect` contiene una ruta relativa, se resolverá automáticamente a una URL completa.

<a name="authentication"></a>
## Autenticación

<a name="routing"></a>
### Enrutamiento

Para autenticar usuarios usando un proveedor OAuth, necesitarás dos rutas: una para redirigir al usuario al proveedor OAuth, y otra para recibir la devolución de llamada del proveedor después de la autenticación. Las rutas de ejemplo siguientes demuestran la implementación de ambas rutas:

```php
use Laravel\Socialite\Socialite;

Route::get('/auth/redirect', function () {
    return Socialite::driver('github')->redirect();
});

Route::get('/auth/callback', function () {
    $user = Socialite::driver('github')->user();

    // $user->token
});
```

El método `redirect` proporcionado por la facade `Socialite` se encarga de redirigir al usuario al proveedor OAuth, mientras que el método `user` examinará la solicitud entrante y recuperará la información del usuario del proveedor después de que haya aprobado la solicitud de autenticación.

<a name="authentication-and-storage"></a>
### Autenticación y almacenamiento

Una vez que el usuario ha sido recuperado del proveedor OAuth, puedes determinar si el usuario existe en la base de datos de tu aplicación y [autenticar al usuario](/docs/{{version}}/authentication#authenticate-a-user-instance). Si el usuario no existe en la base de datos de tu aplicación, por lo general crearás un nuevo registro en tu base de datos para representar al usuario:

```php
use App\Models\User;
use Illuminate\Support\Facades\Auth;
use Laravel\Socialite\Socialite;

Route::get('/auth/callback', function () {
    $githubUser = Socialite::driver('github')->user();

    $user = User::updateOrCreate([
        'github_id' => $githubUser->id,
    ], [
        'name' => $githubUser->name,
        'email' => $githubUser->email,
        'github_token' => $githubUser->token,
        'github_refresh_token' => $githubUser->refreshToken,
    ]);

    Auth::login($user);

    return redirect('/dashboard');
});
```

> [!NOTE]
> Para obtener más información sobre qué información del usuario está disponible de proveedores OAuth específicos, consulta la documentación sobre [obtener detalles del usuario](#retrieving-user-details).

<a name="access-scopes"></a>
### Alcances de acceso

Antes de redirigir al usuario, puedes usar el método `scopes` para especificar los "alcances" que deben incluirse en la solicitud de autenticación. Este método combinará todos los alcances especificados anteriormente con los alcances que especifiques:

```php
use Laravel\Socialite\Socialite;

return Socialite::driver('github')
    ->scopes(['read:user', 'public_repo'])
    ->redirect();
```

Puedes sobrescribir todos los alcances existentes en la solicitud de autenticación usando el método `setScopes`:

```php
return Socialite::driver('github')
    ->setScopes(['read:user', 'public_repo'])
    ->redirect();
```

<a name="slack-bot-scopes"></a>
### Alcances del bot de Slack

La API de Slack proporciona [diferentes tipos de tokens de acceso](https://api.slack.com/authentication/token-types), cada uno con su propio conjunto de [alcances de permiso](https://api.slack.com/scopes). Socialite es compatible con ambos tipos de tokens de acceso de Slack siguientes:

<div class="content-list" markdown="1">

- Bot (prefijado con `xoxb-`)
- Usuario (prefijado con `xoxp-`)

</div>

Por defecto, el driver `slack` generará un token de `user` y, al invocar el método `user` del driver, se devolverán los detalles del usuario.

Los tokens de bot son principalmente útiles si tu aplicación enviará notificaciones a espacios de trabajo externos de Slack que pertenecen a los usuarios de tu aplicación. Para generar un token de bot, invoca el método `asBotUser` antes de redirigir al usuario a Slack para la autenticación:

```php
return Socialite::driver('slack')
    ->asBotUser()
    ->setScopes(['chat:write', 'chat:write.public', 'chat:write.customize'])
    ->redirect();
```

Además, debes invocar el método `asBotUser` antes de invocar el método `user` después de que Slack redirija al usuario de vuelta a tu aplicación tras la autenticación:

```php
$user = Socialite::driver('slack')->asBotUser()->user();
```

Al generar un token de bot, el método `user` seguirá devolviendo una instancia de `Laravel\Socialite\Two\User`; sin embargo, solo se completará la propiedad `token`. Este token se puede almacenar para [enviar notificaciones a los espacios de trabajo de Slack del usuario autenticado](/docs/{{version}}/notifications#notifying-external-slack-workspaces).

<a name="optional-parameters"></a>
### Parámetros opcionales

Varios proveedores OAuth admiten otros parámetros opcionales en la solicitud de redirección. Para incluir cualquier parámetro opcional en la solicitud, llama al método `with` con un array asociativo:

```php
use Laravel\Socialite\Socialite;

return Socialite::driver('google')
    ->with(['hd' => 'example.com'])
    ->redirect();
```

> [!WARNING]
> Al usar el método `with`, ten cuidado de no pasar palabras clave reservadas como `state` o `response_type`.

<a name="retrieving-user-details"></a>
## Obtener detalles del usuario

Después de que el usuario sea redirigido de vuelta a la ruta de devolución de llamada de autenticación de tu aplicación, puedes recuperar los detalles del usuario usando el método `user` de Socialite. El objeto de usuario devuelto por el método `user` proporciona una variedad de propiedades y métodos que puedes usar para almacenar información sobre el usuario en tu propia base de datos.

Las propiedades y métodos disponibles en este objeto pueden diferir dependiendo de si el proveedor OAuth con el que te estás autenticando admite OAuth 1.0 u OAuth 2.0:

```php
use Laravel\Socialite\Socialite;

Route::get('/auth/callback', function () {
    $user = Socialite::driver('github')->user();

    // OAuth 2.0 providers...
    $token = $user->token;
    $refreshToken = $user->refreshToken;
    $expiresIn = $user->expiresIn;

    // OAuth 1.0 providers...
    $token = $user->token;
    $tokenSecret = $user->tokenSecret;

    // All providers...
    $user->getId();
    $user->getNickname();
    $user->getName();
    $user->getEmail();
    $user->getAvatar();
});
```

<a name="retrieving-user-details-from-a-token-oauth2"></a>
#### Obtener detalles del usuario desde un token

Si ya tienes un token de acceso válido para un usuario, puedes recuperar sus detalles usando el método `userFromToken` de Socialite:

```php
use Laravel\Socialite\Socialite;

$user = Socialite::driver('github')->userFromToken($token);
```

Si estás usando Facebook Limited Login a través de una aplicación de iOS, Facebook devolverá un token OIDC en lugar de un token de acceso. Para recuperar los detalles del usuario desde el token OIDC, proporciona al método `userFromToken` el nonce utilizado para iniciar el inicio de sesión:

```php
$user = Socialite::driver('facebook')->userFromToken($token, $nonce);
```

<a name="stateless-authentication"></a>
#### Autenticación sin estado

El método `stateless` se puede usar para deshabilitar la verificación del estado de la sesión. Esto es útil al agregar autenticación social a una API sin estado que no utiliza sesiones basadas en cookies:

```php
use Laravel\Socialite\Socialite;

return Socialite::driver('google')->stateless()->user();
```

<a name="testing"></a>
## Pruebas

Laravel Socialite proporciona una forma cómoda de probar los flujos de autenticación OAuth sin hacer solicitudes reales a los proveedores OAuth. El método `fake` te permite simular el comportamiento del proveedor OAuth y definir los datos del usuario que se deben devolver.

<a name="faking-the-redirect"></a>
#### Simular la redirección

Para probar que tu aplicación redirige correctamente a los usuarios a un proveedor OAuth, puedes invocar el método `fake` antes de hacer una solicitud a tu ruta de redirección. Esto hará que Socialite devuelva una redirección a una URL de autorización falsa en lugar de redirigir al proveedor OAuth real:

```php
use Laravel\Socialite\Socialite;

test('user is redirected to github', function () {
    Socialite::fake('github');

    $response = $this->get('/auth/github/redirect');

    $response->assertRedirect();
});
```

<a name="faking-the-callback"></a>
#### Simular la devolución de llamada

Para probar la ruta de devolución de llamada de tu aplicación, puedes invocar el método `fake` y proporcionar una instancia de `User` que se debe devolver cuando tu aplicación solicite los detalles del usuario al proveedor. La instancia de `User` se puede crear usando el método `fake`:

```php
use Laravel\Socialite\Socialite;
use Laravel\Socialite\Two\User;

test('user can login with github', function () {
    Socialite::fake('github', User::fake([
        'id' => 'github-123',
        'name' => 'Jason Beggs',
        'email' => 'jason@example.com',
    ]));

    $response = $this->get('/auth/github/callback');

    $response->assertRedirect('/dashboard');

    $this->assertDatabaseHas('users', [
        'name' => 'Jason Beggs',
        'email' => 'jason@example.com',
        'github_id' => 'github-123',
    ]);
});
```

Por defecto, la instancia de `User` incluirá valores falsos de token OAuth. Si es necesario, puedes sobrescribir estos valores pasando atributos adicionales al método `fake`:

```php
$fakeUser = User::fake([
    'id' => 'github-123',
    'name' => 'Jason Beggs',
    'email' => 'jason@example.com',
    'token' => 'fake-token',
    'refreshToken' => 'fake-refresh-token',
    'expiresIn' => 3600,
    'approvedScopes' => ['read', 'write'],
]);
```

Los usuarios de OAuth 1 se pueden simular usando la clase `Laravel\Socialite\One\User`.
