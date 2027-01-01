# Laravel Passport

- [Introducción](#introduction)
    - [¿Passport o Sanctum?](#passport-or-sanctum)
- [Instalación](#installation)
    - [Despliegue de Passport](#deploying-passport)
    - [Actualización de Passport](#upgrading-passport)
- [Configuración](#configuration)
    - [Vida útil de los tokens](#token-lifetimes)
    - [Personalización de los modelos predeterminados](#overriding-default-models)
    - [Personalización de las rutas](#overriding-routes)
- [Concesión de código de autorización](#authorization-code-grant)
    - [Gestión de clientes](#managing-clients)
    - [Solicitud de tokens](#requesting-tokens)
    - [Gestión de tokens](#managing-tokens)
    - [Renovación de tokens](#refreshing-tokens)
    - [Revocación de tokens](#revoking-tokens)
    - [Eliminación de tokens](#purging-tokens)
- [Concesión de código de autorización con PKCE](#code-grant-pkce)
    - [Creación del cliente](#creating-a-auth-pkce-grant-client)
    - [Solicitud de tokens](#requesting-auth-pkce-grant-tokens)
- [Concesión de autorización por dispositivo](#device-authorization-grant)
    - [Creación de un cliente de concesión de autorización por dispositivo](#creating-a-device-authorization-grant-client)
    - [Solicitud de tokens](#requesting-device-authorization-grant-tokens)
- [Concesión por contraseña](#password-grant)
    - [Creación de un cliente de concesión por contraseña](#creating-a-password-grant-client)
    - [Solicitud de tokens](#requesting-password-grant-tokens)
    - [Solicitud de todos los ámbitos](#requesting-all-scopes)
    - [Personalización del proveedor de usuarios](#customizing-the-user-provider)
    - [Personalización del campo de nombre de usuario](#customizing-the-username-field)
    - [Personalización de la validación de la contraseña](#customizing-the-password-validation)
- [Concesión implícita](#implicit-grant)
- [Concesión de credenciales de cliente](#client-credentials-grant)
    - [Recuperación de tokens](#retrieving-tokens)
- [Tokens de acceso personal](#personal-access-tokens)
    - [Creación de un cliente de acceso personal](#creating-a-personal-access-client)
    - [Personalización del proveedor de usuarios](#customizing-the-user-provider-for-pat)
    - [Gestión de tokens de acceso personal](#managing-personal-access-tokens)
- [Protección de rutas](#protecting-routes)
    - [Mediante middleware](#via-middleware)
    - [Envío del token de acceso](#passing-the-access-token)
- [Ámbitos del token](#token-scopes)
    - [Definición de ámbitos](#defining-scopes)
    - [Ámbito predeterminado](#default-scope)
    - [Asignación de ámbitos a los tokens](#assigning-scopes-to-tokens)
    - [Comprobación de ámbitos](#checking-scopes)
- [Autenticación de SPA](#spa-authentication)
- [Eventos](#events)
- [Pruebas](#testing)

<a name="introduction"></a>
## Introducción

[Laravel Passport](https://github.com/laravel/passport) proporciona una implementación completa de servidor OAuth2 para su aplicación Laravel en cuestión de minutos. Passport se basa en el [servidor OAuth2 de League](https://github.com/thephpleague/oauth2-server), mantenido por Andy Millington y Simon Hamp.

> [!NOTE]
> Esta documentación supone que ya conoce OAuth2. Si no sabe nada sobre OAuth2, considere familiarizarse con la [terminología](https://oauth2.thephpleague.com/terminology/) general y las características de OAuth2 antes de continuar.

<a name="passport-or-sanctum"></a>
### ¿Passport o Sanctum?

Antes de empezar, es posible que desee determinar si su aplicación se beneficiaría más de Laravel Passport o de [Laravel Sanctum](/docs/{{version}}/sanctum). Si su aplicación necesita admitir OAuth2 de forma absoluta, debería utilizar Laravel Passport.

Sin embargo, si intenta autenticar una aplicación de una sola página, una aplicación móvil o emitir tokens de API, debería utilizar [Laravel Sanctum](/docs/{{version}}/sanctum). Laravel Sanctum no admite OAuth2; sin embargo, ofrece una experiencia de desarrollo de autenticación de API mucho más sencilla.

<a name="installation"></a>
## Instalación

Puede instalar Laravel Passport mediante el comando Artisan `install:api`:

```shell
php artisan install:api --passport
```

Este comando publicará y ejecutará las migraciones de la base de datos necesarias para crear las tablas que su aplicación necesita para almacenar los clientes OAuth2 y los tokens de acceso. El comando también creará las claves de cifrado necesarias para generar tokens de acceso seguros.

Después de ejecutar el comando `install:api`, agregue el trait `Laravel\Passport\HasApiTokens` y la interfaz `Laravel\Passport\Contracts\OAuthenticatable` a su modelo `App\Models\User`. Este trait proporcionará a su modelo algunos métodos auxiliares que le permitirán inspeccionar el token y los ámbitos del usuario autenticado:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, HasFactory, Notifiable;
}
```

Por último, en el archivo de configuración `config/auth.php` de su aplicación, debe definir un guarda de autenticación `api` y establecer la opción `driver` en `passport`. Esto indicará a su aplicación que utilice el `TokenGuard` de Passport al autenticar las solicitudes de API entrantes:

```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],

    'api' => [
        'driver' => 'passport',
        'provider' => 'users',
    ],
],
```

<a name="deploying-passport"></a>
### Despliegue de Passport

Al desplegar Passport en los servidores de su aplicación por primera vez, es probable que necesite ejecutar el comando `passport:keys`. Este comando genera las claves de cifrado que Passport necesita para generar tokens de acceso. Normalmente, las claves generadas no se conservan en el control de código fuente:

```shell
php artisan passport:keys
```

Si es necesario, puede definir la ruta desde la que deben cargarse las claves de Passport. Para ello puede utilizar el método `Passport::loadKeysFrom`. Normalmente, este método debería llamarse desde el método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación:

```php
/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Passport::loadKeysFrom(__DIR__.'/../secrets/oauth');
}
```

<a name="loading-keys-from-the-environment"></a>
#### Carga de claves desde el entorno

Como alternativa, puede publicar el archivo de configuración de Passport utilizando el comando Artisan `vendor:publish`:

```shell
php artisan vendor:publish --tag=passport-config
```

Una vez publicado el archivo de configuración, puede cargar las claves de cifrado de su aplicación definiéndolas como variables de entorno:

```ini
PASSPORT_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
<private key here>
-----END RSA PRIVATE KEY-----"

PASSPORT_PUBLIC_KEY="-----BEGIN PUBLIC KEY-----
<public key here>
-----END PUBLIC KEY-----"
```

<a name="upgrading-passport"></a>
### Actualización de Passport

Al actualizar a una nueva versión principal de Passport, es importante que revise cuidadosamente [la guía de actualización](https://github.com/laravel/passport/blob/master/UPGRADE.md).

<a name="configuration"></a>
## Configuración

<a name="token-lifetimes"></a>
### Vida útil de los tokens

De manera predeterminada, Passport emite tokens de acceso de larga duración que caducan al año. Si desea configurar una vida útil del token más larga o más corta, puede utilizar los métodos `tokensExpireIn`, `refreshTokensExpireIn` y `personalAccessTokensExpireIn`. Estos métodos deberían llamarse desde el método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación:

```php
use Carbon\CarbonInterval;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Passport::tokensExpireIn(CarbonInterval::days(15));
    Passport::refreshTokensExpireIn(CarbonInterval::days(30));
    Passport::personalAccessTokensExpireIn(CarbonInterval::months(6));
}
```

> [!WARNING]
> Las columnas `expires_at` de las tablas de la base de datos de Passport son de solo lectura y tienen únicamente fines de visualización. Al emitir tokens, Passport almacena la información de caducidad dentro de los tokens firmados y cifrados. Si necesita invalidar un token, debe [revocarlo](#revoking-tokens).

<a name="overriding-default-models"></a>
### Personalización de los modelos predeterminados

Tiene libertad para extender los modelos utilizados internamente por Passport definiendo su propio modelo y extendiendo el modelo correspondiente de Passport:

```php
use Laravel\Passport\Client as PassportClient;

class Client extends PassportClient
{
    // ...
}
```

Después de definir su modelo, puede indicar a Passport que utilice su modelo personalizado mediante la clase `Laravel\Passport\Passport`. Normalmente, debe informar a Passport sobre sus modelos personalizados en el método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación:

```php
use App\Models\Passport\AuthCode;
use App\Models\Passport\Client;
use App\Models\Passport\DeviceCode;
use App\Models\Passport\RefreshToken;
use App\Models\Passport\Token;
use Laravel\Passport\Passport;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Passport::useTokenModel(Token::class);
    Passport::useRefreshTokenModel(RefreshToken::class);
    Passport::useAuthCodeModel(AuthCode::class);
    Passport::useClientModel(Client::class);
    Passport::useDeviceCodeModel(DeviceCode::class);
}
```

<a name="overriding-routes"></a>
### Personalización de las rutas

En ocasiones puede desear personalizar las rutas definidas por Passport. Para lograrlo, primero debe ignorar las rutas registradas por Passport llamando a `Passport::ignoreRoutes` desde el método `register` de `AppServiceProvider` de su aplicación:

```php
use Laravel\Passport\Passport;

/**
 * Register any application services.
 */
public function register(): void
{
    Passport::ignoreRoutes();
}
```

A continuación, puede copiar las rutas definidas por Passport en [su archivo de rutas](https://github.com/laravel/passport/blob/master/routes/web.php) al archivo `routes/web.php` de su aplicación y modificarlas a su gusto:

```php
Route::group([
    'as' => 'passport.',
    'prefix' => config('passport.path', 'oauth'),
    'namespace' => '\Laravel\Passport\Http\Controllers',
], function () {
    // Passport routes...
});
```

<a name="authorization-code-grant"></a>
## Concesión de código de autorización

El uso de OAuth2 mediante códigos de autorización es la forma en que la mayoría de los desarrolladores conocen OAuth2. Al utilizar códigos de autorización, una aplicación cliente redirigirá a un usuario a su servidor, donde podrá aprobar o denegar la solicitud de emitir un token de acceso para el cliente.

Para empezar, necesitamos indicar a Passport cómo devolver nuestra vista de «autorización».

Toda la lógica de representación de la vista de autorización puede personalizarse utilizando los métodos adecuados disponibles mediante la clase `Laravel\Passport\Passport`. Normalmente, este método debería llamarse desde el método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación:

```php
use Inertia\Inertia;
use Laravel\Passport\Passport;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    // Al proporcionar un nombre de vista
    Passport::authorizationView('auth.oauth.authorize');

    // By providing a closure...
    Passport::authorizationView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Authorize', [
            'request' => $parameters['request'],
            'authToken' => $parameters['authToken'],
            'client' => $parameters['client'],
            'user' => $parameters['user'],
            'scopes' => $parameters['scopes'],
        ])
    );
}
```

Passport definirá automáticamente la ruta `/oauth/authorize` que devuelve esta vista. Su plantilla `auth.oauth.authorize` debería incluir un formulario que envíe una solicitud POST a la ruta `passport.authorizations.approve` para aprobar la autorización y un formulario que envíe una solicitud DELETE a la ruta `passport.authorizations.deny` para denegar la autorización. Las rutas `passport.authorizations.approve` y `passport.authorizations.deny` esperan campos `state`, `client_id` y `auth_token`.

<a name="managing-clients"></a>
### Gestión de clientes

Los desarrolladores que construyan aplicaciones que necesiten interactuar con la API de su aplicación deberán registrar esas aplicaciones en la aplicación Laravel mediante la creación de un «cliente». Normalmente, esto consiste en proporcionar el nombre de su aplicación y una URI a la que su aplicación pueda redirigir después de que los usuarios aprueben su solicitud de autorización.

<a name="managing-first-party-clients"></a>
#### Clientes propios

La forma más sencilla de crear un cliente es utilizando el comando Artisan `passport:client`. Este comando puede utilizarse para crear clientes propios o para probar su funcionalidad OAuth2. Cuando ejecute el comando `passport:client`, Passport le pedirá más información sobre su cliente y le proporcionará un ID de cliente y un secreto:

```shell
php artisan passport:client
```

Si desea permitir varias URI de redirección para su cliente, puede especificarlas utilizando una lista delimitada por comas cuando el comando `passport:client` le pida la URI. Cualquier URI que contenga comas debería codificarse como URI:

```shell
https://third-party-app.com/callback,https://example.com/oauth/redirect
```

<a name="managing-third-party-clients"></a>
#### Clientes de terceros

Como los usuarios de su aplicación no podrán utilizar el comando `passport:client`, puede utilizar el método `createAuthorizationCodeGrantClient` de la clase `Laravel\Passport\ClientRepository` para registrar un cliente para un usuario determinado:

```php
use App\Models\User;
use Laravel\Passport\ClientRepository;

$user = User::find($userId);

// Creating an OAuth app client that belongs to the given user...
$client = app(ClientRepository::class)->createAuthorizationCodeGrantClient(
    user: $user,
    name: 'Example App',
    redirectUris: ['https://third-party-app.com/callback'],
    confidential: false,
    enableDeviceFlow: true
);

// Recuperar todos los clientes de aplicaciones OAuth que pertenecen al usuario
$clients = $user->oauthApps()->get();
```

El método `createAuthorizationCodeGrantClient` devuelve una instancia de `Laravel\Passport\Client`. Puede mostrar al usuario el `$client->id` como ID de cliente y `$client->plainSecret` como secreto del cliente.

<a name="requesting-tokens"></a>
### Solicitud de tokens

<a name="requesting-tokens-redirecting-for-authorization"></a>
#### Redirección para autorización

Una vez creado un cliente, los desarrolladores pueden utilizar su ID de cliente y su secreto para solicitar a su aplicación un código de autorización y un token de acceso. En primer lugar, la aplicación consumidora debería realizar una solicitud de redirección a la ruta `/oauth/authorize` de su aplicación de la siguiente manera:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Str;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
        'state' => $state,
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

El parámetro `prompt` puede utilizarse para especificar el comportamiento de autenticación de la aplicación Passport.

Si el valor de `prompt` es `none`, Passport siempre lanzará un error de autenticación si el usuario aún no está autenticado en la aplicación Passport. Si el valor es `consent`, Passport siempre mostrará la pantalla de aprobación de autorización, incluso si todos los ámbitos ya se habían concedido anteriormente a la aplicación consumidora. Cuando el valor es `login`, la aplicación Passport siempre pedirá al usuario que vuelva a iniciar sesión en la aplicación, incluso si ya tiene una sesión existente.

Si no se proporciona ningún valor de `prompt`, solo se pedirá autorización al usuario si no había autorizado previamente el acceso a la aplicación consumidora para los ámbitos solicitados.

> [!NOTE]
> Recuerde que Passport ya define la ruta `/oauth/authorize`. No necesita definir esta ruta manualmente.

<a name="approving-the-request"></a>
#### Aprobación de la solicitud

Al recibir solicitudes de autorización, Passport responderá automáticamente en función del valor del parámetro `prompt` (si está presente) y puede mostrar una plantilla al usuario para permitirle aprobar o denegar la solicitud de autorización. Si aprueba la solicitud, será redirigido de vuelta a la `redirect_uri` especificada por la aplicación consumidora. La `redirect_uri` debe coincidir con la URL `redirect` especificada al crear el cliente.

En ocasiones puede desear omitir la solicitud de autorización, como sucede al autorizar un cliente propio. Puede lograrlo [extendiendo el modelo `Client`](#overriding-default-models) y definiendo un método `skipsAuthorization`. Si `skipsAuthorization` devuelve `true`, el cliente será aprobado y el usuario será redirigido de inmediato a la `redirect_uri`, a menos que la aplicación consumidora haya establecido explícitamente el parámetro `prompt` al redirigir para la autorización:

```php
<?php

namespace App\Models\Passport;

use Illuminate\Contracts\Auth\Authenticatable;
use Laravel\Passport\Client as BaseClient;

class Client extends BaseClient
{
    /**
     * Determinar si el cliente debe omitir el aviso de autorización
     *
     * @param  \Laravel\Passport\Scope[]  $scopes
     */
    public function skipsAuthorization(Authenticatable $user, array $scopes): bool
    {
        return $this->firstParty();
    }
}
```

<a name="requesting-tokens-converting-authorization-codes-to-access-tokens"></a>
#### Conversión de códigos de autorización a tokens de acceso

Si el usuario aprueba la solicitud de autorización, será redirigido de vuelta a la aplicación consumidora. El consumidor debería verificar primero el parámetro `state` comparándolo con el valor almacenado antes de la redirección. Si el parámetro state coincide, el consumidor debería emitir una solicitud `POST` a su aplicación para solicitar un token de acceso. La solicitud debería incluir el código de autorización emitido por su aplicación cuando el usuario aprobó la solicitud de autorización:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;

Route::get('/callback', function (Request $request) {
    $state = $request->session()->pull('state');

    throw_unless(
        strlen($state) > 0 && $state === $request->state,
        InvalidArgumentException::class,
        'Invalid state value.'
    );

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'authorization_code',
        'client_id' => 'your-client-id',
        'client_secret' => 'your-client-secret',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'code' => $request->code,
    ]);

    return $response->json();
});
```

Esta ruta `/oauth/token` devolverá una respuesta JSON que contiene los atributos `access_token`, `refresh_token` y `expires_in`. El atributo `expires_in` contiene el número de segundos hasta que caduque el token de acceso.

> [!NOTE]
> Al igual que la ruta `/oauth/authorize`, Passport define la ruta `/oauth/token` por usted. No es necesario definir esta ruta manualmente.

<a name="managing-tokens"></a>
### Gestión de tokens

Puede recuperar los tokens autorizados del usuario utilizando el método `tokens` del trait `Laravel\Passport\HasApiTokens`. Por ejemplo, esto puede utilizarse para ofrecer a sus usuarios un panel para seguir sus conexiones con aplicaciones de terceros:

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Support\Facades\Date;
use Laravel\Passport\Token;

$user = User::find($userId);

// Retrieving all of the valid tokens for the user...
$tokens = $user->tokens()
    ->where('revoked', false)
    ->where('expires_at', '>', Date::now())
    ->get();

// Recuperar todas las conexiones del usuario a clientes de aplicaciones OAuth de terceros
$connections = $tokens->load('client')
    ->reject(fn (Token $token) => $token->client->firstParty())
    ->groupBy('client_id')
    ->map(fn (Collection $tokens) => [
        'client' => $tokens->first()->client,
        'scopes' => $tokens->pluck('scopes')->flatten()->unique()->values()->all(),
        'tokens_count' => $tokens->count(),
    ])
    ->values();
```

<a name="refreshing-tokens"></a>
### Renovación de tokens

Si su aplicación emite tokens de acceso de corta duración, los usuarios deberán renovar sus tokens de acceso mediante el token de renovación que se les proporcionó cuando se emitió el token de acceso:

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'refresh_token',
    'refresh_token' => 'the-refresh-token',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Requerido solo para clientes confidenciales
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

Esta ruta `/oauth/token` devolverá una respuesta JSON que contiene los atributos `access_token`, `refresh_token` y `expires_in`. El atributo `expires_in` contiene el número de segundos hasta que caduque el token de acceso.

<a name="revoking-tokens"></a>
### Revocación de tokens

Puede revocar un token utilizando el método `revoke` del modelo `Laravel\Passport\Token`. Puede revocar el token de renovación de un token utilizando el método `revoke` del modelo `Laravel\Passport\RefreshToken`:

```php
use Laravel\Passport\Passport;
use Laravel\Passport\Token;

$token = Passport::token()->find($tokenId);

// Revoke an access token...
$token->revoke();

// Revoke the token's refresh token...
$token->refreshToken?->revoke();

// Revoke all of the user's tokens...
User::find($userId)->tokens()->each(function (Token $token) {
    $token->revoke();
    $token->refreshToken?->revoke();
});
```

<a name="purging-tokens"></a>
### Eliminación de tokens

Cuando los tokens han sido revocados o han caducado, es posible que desee eliminarlos de la base de datos. El comando Artisan `passport:purge` incluido en Passport puede hacerlo por usted:

```shell
# Purge revoked and expired tokens, auth codes, and device codes...
php artisan passport:purge

# Only purge tokens expired for more than 6 hours...
php artisan passport:purge --expired --hours=6

# Only purge revoked tokens, auth codes, and device codes...
php artisan passport:purge --revoked

# Only purge expired tokens, auth codes, and device codes...
php artisan passport:purge --expired
```

También puede configurar un [trabajo programado](/docs/{{version}}/scheduling) en el archivo `routes/console.php` de su aplicación para eliminar automáticamente sus tokens según un programa:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('passport:purge')->hourly();
```

<a name="code-grant-pkce"></a>
## Concesión de código de autorización con PKCE

La concesión de código de autorización con «Proof Key for Code Exchange» (PKCE) es una forma segura de autenticar aplicaciones de una sola página o aplicaciones móviles para acceder a su API. Esta concesión debería utilizarse cuando no pueda garantizarse que el secreto del cliente se almacenará de forma confidencial o para mitigar la amenaza de que un atacante intercepte el código de autorización. Una combinación de un «code verifier» y un «code challenge» sustituye al secreto del cliente al intercambiar el código de autorización por un token de acceso.

<a name="creating-a-auth-pkce-grant-client"></a>
### Creación del cliente

Antes de que su aplicación pueda emitir tokens mediante la concesión de código de autorización con PKCE, deberá crear un cliente con PKCE habilitado. Puede hacerlo utilizando el comando Artisan `passport:client` con la opción `--public`:

```shell
php artisan passport:client --public
```

<a name="requesting-auth-pkce-grant-tokens"></a>
### Solicitud de tokens

<a name="code-verifier-code-challenge"></a>
#### Código verificador y código de desafío

Como esta concesión de autorización no proporciona un secreto del cliente, los desarrolladores deberán generar una combinación de un código verificador y un código de desafío para solicitar un token.

El código verificador debería ser una cadena aleatoria de entre 43 y 128 caracteres que contenga letras, números y los caracteres `"-"`, `"."`, `"_"`, `"~"`, según se define en la [especificación RFC 7636](https://tools.ietf.org/html/rfc7636).

El código de desafío debería ser una cadena codificada en Base64 con caracteres seguros para URL y nombres de archivo. Los caracteres `'='` finales deben eliminarse y no deben estar presentes saltos de línea, espacios en blanco ni otros caracteres adicionales.

```php
$encoded = base64_encode(hash('sha256', $codeVerifier, true));

$codeChallenge = strtr(rtrim($encoded, '='), '+/', '-_');
```

<a name="code-grant-pkce-redirecting-for-authorization"></a>
#### Redirección para autorización

Una vez creado un cliente, puede utilizar el ID de cliente y el código verificador y el código de desafío generados para solicitar a su aplicación un código de autorización y un token de acceso. En primer lugar, la aplicación consumidora debería realizar una solicitud de redirección a la ruta `/oauth/authorize` de su aplicación:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Str;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $request->session()->put(
        'code_verifier', $codeVerifier = Str::random(128)
    );

    $codeChallenge = strtr(rtrim(
        base64_encode(hash('sha256', $codeVerifier, true))
    , '='), '+/', '-_');

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
        'state' => $state,
        'code_challenge' => $codeChallenge,
        'code_challenge_method' => 'S256',
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

<a name="code-grant-pkce-converting-authorization-codes-to-access-tokens"></a>
#### Conversión de códigos de autorización a tokens de acceso

Si el usuario aprueba la solicitud de autorización, será redirigido de vuelta a la aplicación consumidora. El consumidor debería verificar el parámetro `state` comparándolo con el valor almacenado antes de la redirección, como en la concesión de código de autorización estándar.

Si el parámetro state coincide, el consumidor debería emitir una solicitud `POST` a su aplicación para solicitar un token de acceso. La solicitud debería incluir el código de autorización emitido por su aplicación cuando el usuario aprobó la solicitud de autorización junto con el código verificador generado originalmente:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Http;

Route::get('/callback', function (Request $request) {
    $state = $request->session()->pull('state');

    $codeVerifier = $request->session()->pull('code_verifier');

    throw_unless(
        strlen($state) > 0 && $state === $request->state,
        InvalidArgumentException::class
    );

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'authorization_code',
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'code_verifier' => $codeVerifier,
        'code' => $request->code,
    ]);

    return $response->json();
});
```

<a name="device-authorization-grant"></a>
## Concesión de autorización por dispositivo

La concesión de autorización por dispositivo OAuth2 permite a los dispositivos sin navegador o con entrada limitada, como televisores y consolas de videojuegos, obtener un token de acceso intercambiando un «código de dispositivo». Al utilizar el flujo por dispositivo, el cliente del dispositivo indicará al usuario que utilice un dispositivo secundario, como una computadora o un teléfono inteligente, y se conecte a su servidor, donde introducirá el «código de usuario» proporcionado y podrá aprobar o denegar la solicitud de acceso.

Para empezar, necesitamos indicar a Passport cómo devolver nuestras vistas de «código de usuario» y de «autorización».

Toda la lógica de representación de la vista de autorización puede personalizarse utilizando los métodos adecuados disponibles mediante la clase `Laravel\Passport\Passport`. Normalmente, este método debería llamarse desde el método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación:

```php
use Inertia\Inertia;
use Laravel\Passport\Passport;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    // Al proporcionar un nombre de vista
    Passport::deviceUserCodeView('auth.oauth.device.user-code');
    Passport::deviceAuthorizationView('auth.oauth.device.authorize');

    // By providing a closure...
    Passport::deviceUserCodeView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Device/UserCode')
    );

    Passport::deviceAuthorizationView(
        fn ($parameters) => Inertia::render('Auth/OAuth/Device/Authorize', [
            'request' => $parameters['request'],
            'authToken' => $parameters['authToken'],
            'client' => $parameters['client'],
            'user' => $parameters['user'],
            'scopes' => $parameters['scopes'],
        ])
    );

    // ...
}
```

Passport definirá automáticamente las rutas que devuelven estas vistas. Su plantilla `auth.oauth.device.user-code` debería incluir un formulario que envíe una solicitud GET a la ruta `passport.device.authorizations.authorize`. La ruta `passport.device.authorizations.authorize` espera un parámetro de consulta `user_code`.

Su plantilla `auth.oauth.device.authorize` debería incluir un formulario que envíe una solicitud POST a la ruta `passport.device.authorizations.approve` para aprobar la autorización y un formulario que envíe una solicitud DELETE a la ruta `passport.device.authorizations.deny` para denegar la autorización. Las rutas `passport.device.authorizations.approve` y `passport.device.authorizations.deny` esperan campos `state`, `client_id` y `auth_token`.

<a name="creating-a-device-authorization-grant-client"></a>
### Creación de un cliente de concesión de autorización por dispositivo

Antes de que su aplicación pueda emitir tokens mediante la concesión de autorización por dispositivo, deberá crear un cliente con el flujo por dispositivo habilitado. Puede hacerlo utilizando el comando Artisan `passport:client` con la opción `--device`. Este comando creará un cliente propio con el flujo por dispositivo habilitado y le proporcionará un ID de cliente y un secreto:

```shell
php artisan passport:client --device
```

Además, puede utilizar el método `createDeviceAuthorizationGrantClient` de la clase `ClientRepository` para registrar un cliente de terceros perteneciente al usuario determinado:

```php
use App\Models\User;
use Laravel\Passport\ClientRepository;

$user = User::find($userId);

$client = app(ClientRepository::class)->createDeviceAuthorizationGrantClient(
    user: $user,
    name: 'Example Device',
    confidential: false,
);
```

<a name="requesting-device-authorization-grant-tokens"></a>
### Solicitud de tokens

<a name="device-code"></a>
#### Solicitud de un código de dispositivo

Una vez creado un cliente, los desarrolladores pueden utilizar su ID de cliente para solicitar a su aplicación un código de dispositivo. En primer lugar, el dispositivo consumidor debería realizar una solicitud `POST` a la ruta `/oauth/device/code` de su aplicación para solicitar un código de dispositivo:

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/device/code', [
    'client_id' => 'your-client-id',
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

Esto devolverá una respuesta JSON que contiene los atributos `device_code`, `user_code`, `verification_uri`, `interval` y `expires_in`. El atributo `expires_in` contiene el número de segundos hasta que caduque el código de dispositivo. El atributo `interval` contiene el número de segundos que el dispositivo consumidor debería esperar entre solicitudes al consultar la ruta `/oauth/token` para evitar errores de límite de frecuencia.

> [!NOTE]
> Recuerde que Passport ya define la ruta `/oauth/device/code`. No necesita definir esta ruta manualmente.

<a name="user-code"></a>
#### Visualización de la URI de verificación y del código de usuario

Una vez obtenido un código de dispositivo, el dispositivo consumidor debería indicar al usuario que utilice otro dispositivo, visite la `verification_uri` proporcionada e introduzca el `user_code` para aprobar la solicitud de autorización.

<a name="polling-token-request"></a>
#### Consulta periódica de tokens

Como el usuario utilizará un dispositivo separado para conceder (o denegar) el acceso, el dispositivo consumidor debería consultar periódicamente la ruta `/oauth/token` de su aplicación para determinar cuándo el usuario haya respondido a la solicitud. El dispositivo consumidor debería utilizar el `interval` mínimo de consulta proporcionado en la respuesta JSON al solicitar el código de dispositivo para evitar errores de límite de frecuencia:

```php
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Sleep;

$interval = 5;

do {
    Sleep::for($interval)->seconds();

    $response = Http::asForm()->post('https://passport-app.test/oauth/token', [
        'grant_type' => 'urn:ietf:params:oauth:grant-type:device_code',
        'client_id' => 'your-client-id',
        'client_secret' => 'your-client-secret', // Requerido solo para clientes confidenciales
        'device_code' => 'the-device-code',
    ]);

    if ($response->json('error') === 'slow_down') {
        $interval += 5;
    }
} while (in_array($response->json('error'), ['authorization_pending', 'slow_down']));

return $response->json();
```

Si el usuario ha aprobado la solicitud de autorización, esto devolverá una respuesta JSON que contiene los atributos `access_token`, `refresh_token` y `expires_in`. El atributo `expires_in` contiene el número de segundos hasta que caduque el token de acceso.

<a name="password-grant"></a>
## Concesión por contraseña

> [!WARNING]
> Ya no recomendamos utilizar tokens de concesión por contraseña. En su lugar, debería elegir [un tipo de concesión recomendado actualmente por OAuth2 Server](https://oauth2.thephpleague.com/authorization-server/which-grant/).

La concesión por contraseña OAuth2 permite a sus otros clientes propios, como una aplicación móvil, obtener un token de acceso utilizando una dirección de correo electrónico / nombre de usuario y una contraseña. Esto le permite emitir tokens de acceso de forma segura a sus clientes propios sin exigir a sus usuarios que pasen por todo el flujo de redirección de código de autorización OAuth2.

Para habilitar la concesión por contraseña, llame al método `enablePasswordGrant` en el método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación:

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::enablePasswordGrant();
}
```

<a name="creating-a-password-grant-client"></a>
### Creación de un cliente de concesión por contraseña

Antes de que su aplicación pueda emitir tokens mediante la concesión por contraseña, deberá crear un cliente de concesión por contraseña. Puede hacerlo utilizando el comando Artisan `passport:client` con la opción `--password`:

```shell
php artisan passport:client --password
```

<a name="requesting-password-grant-tokens"></a>
### Solicitud de tokens

Una vez habilitada la concesión y creado un cliente de concesión por contraseña, puede solicitar un token de acceso emitiendo una solicitud `POST` a la ruta `/oauth/token` con la dirección de correo electrónico y la contraseña del usuario. Recuerde que Passport ya registra esta ruta, por lo que no es necesario definirla manualmente. Si la solicitud se realiza correctamente, recibirá un `access_token` y un `refresh_token` en la respuesta JSON del servidor:

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'password',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Requerido solo para clientes confidenciales
    'username' => 'taylor@laravel.com',
    'password' => 'my-password',
    'scope' => 'user:read orders:create',
]);

return $response->json();
```

> [!NOTE]
> Recuerde que, de manera predeterminada, los tokens de acceso tienen una larga duración. Sin embargo, tiene libertad para [configurar la vida útil máxima de su token de acceso](#configuration) si es necesario.

<a name="requesting-all-scopes"></a>
### Solicitud de todos los ámbitos

Al utilizar la concesión por contraseña o la concesión de credenciales de cliente, es posible que desee autorizar el token para todos los ámbitos admitidos por su aplicación. Puede hacerlo solicitando el ámbito `*`. Si solicita el ámbito `*`, el método `can` de la instancia del token siempre devolverá `true`. Este ámbito solo puede asignarse a un token emitido mediante la concesión `password` o `client_credentials`:

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'password',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret', // Requerido solo para clientes confidenciales
    'username' => 'taylor@laravel.com',
    'password' => 'my-password',
    'scope' => '*',
]);
```

<a name="customizing-the-user-provider"></a>
### Personalización del proveedor de usuarios

Si su aplicación utiliza más de un [proveedor de usuarios de autenticación](/docs/{{version}}/authentication#introduction), puede especificar qué proveedor de usuarios utiliza el cliente de concesión por contraseña proporcionando una opción `--provider` al crear el cliente mediante el comando `artisan passport:client --password`. El nombre del proveedor indicado debería coincidir con un proveedor válido definido en el archivo de configuración `config/auth.php` de su aplicación. A continuación, puede [proteger su ruta utilizando middleware](#multiple-authentication-guards) para garantizar que solo se autorice a los usuarios del proveedor especificado por el guarda.

<a name="customizing-the-username-field"></a>
### Personalización del campo de nombre de usuario

Al autenticarse utilizando la concesión por contraseña, Passport utilizará el atributo `email` de su modelo autenticable como «nombre de usuario». Sin embargo, puede personalizar este comportamiento definiendo un método `findForPassport` en su modelo:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Passport\Bridge\Client;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, Notifiable;

    /**
     * Encontrar la instancia de usuario para el nombre de usuario dado
     */
    public function findForPassport(string $username, Client $client): User
    {
        return $this->where('username', $username)->first();
    }
}
```

<a name="customizing-the-password-validation"></a>
### Personalización de la validación de la contraseña

Al autenticarse utilizando la concesión por contraseña, Passport utilizará el atributo `password` de su modelo para validar la contraseña indicada. Si su modelo no tiene un atributo `password` o desea personalizar la lógica de validación de la contraseña, puede definir un método `validateForPassportPasswordGrant` en su modelo:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Support\Facades\Hash;
use Laravel\Passport\Contracts\OAuthenticatable;
use Laravel\Passport\HasApiTokens;

class User extends Authenticatable implements OAuthenticatable
{
    use HasApiTokens, Notifiable;

    /**
     * Validate the password of the user for the Passport password grant.
     */
    public function validateForPassportPasswordGrant(string $password): bool
    {
        return Hash::check($password, $this->password);
    }
}
```

<a name="implicit-grant"></a>
## Concesión implícita

> [!WARNING]
> Ya no recomendamos utilizar tokens de concesión implícita. En su lugar, debería elegir [un tipo de concesión recomendado actualmente por OAuth2 Server](https://oauth2.thephpleague.com/authorization-server/which-grant/).

La concesión implícita es similar a la concesión de código de autorización; sin embargo, el token se devuelve al cliente sin intercambiar un código de autorización. Esta concesión se utiliza más comúnmente en aplicaciones JavaScript o móviles donde las credenciales del cliente no pueden almacenarse de forma segura. Para habilitar la concesión, llame al método `enableImplicitGrant` en el método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación:

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Passport::enableImplicitGrant();
}
```

Antes de que su aplicación pueda emitir tokens mediante la concesión implícita, deberá crear un cliente de concesión implícita. Puede hacerlo utilizando el comando Artisan `passport:client` con la opción `--implicit`:

```shell
php artisan passport:client --implicit
```

Una vez habilitada la concesión y creado un cliente implícito, los desarrolladores pueden utilizar su ID de cliente para solicitar a su aplicación un token de acceso. La aplicación consumidora debería realizar una solicitud de redirección a la ruta `/oauth/authorize` de su aplicación de la siguiente manera:

```php
use Illuminate\Http\Request;

Route::get('/redirect', function (Request $request) {
    $request->session()->put('state', $state = Str::random(40));

    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'token',
        'scope' => 'user:read orders:create',
        'state' => $state,
        // 'prompt' => '', // "none", "consent", or "login"
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

> [!NOTE]
> Recuerde que Passport ya define la ruta `/oauth/authorize`. No necesita definir esta ruta manualmente.

<a name="client-credentials-grant"></a>
## Concesión de credenciales de cliente

La concesión de credenciales de cliente es adecuada para la autenticación entre máquinas. Por ejemplo, puede utilizar esta concesión en un trabajo programado que realice tareas de mantenimiento a través de una API.

Antes de que su aplicación pueda emitir tokens mediante la concesión de credenciales de cliente, deberá crear un cliente de concesión de credenciales de cliente. Puede hacerlo utilizando la opción `--client` del comando Artisan `passport:client`:

```shell
php artisan passport:client --client
```

A continuación, asigne el middleware `Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner` a una ruta:

```php
use Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner;

Route::get('/orders', function (Request $request) {
    // Access token is valid and the client is resource owner...
})->middleware(EnsureClientIsResourceOwner::class);
```

Para restringir el acceso a la ruta a ámbitos específicos, puede proporcionar una lista de los ámbitos requeridos al método `using`:

```php
Route::get('/orders', function (Request $request) {
    // Access token is valid, the client is resource owner, and has both "servers:read" and "servers:create" scopes...
})->middleware(EnsureClientIsResourceOwner::using('servers:read', 'servers:create'));
```

> [!WARNING]
> El [servidor OAuth2 subyacente](https://oauth2.thephpleague.com/database-setup/#:~:text=Please%20note%20that,the%20bearer%20token.) establece la reclamación `sub` del token en el identificador del cliente para los tokens de credenciales de cliente. De manera predeterminada, Passport utiliza UUID para los clientes, por lo que esto no puede entrar en conflicto con la clave principal de tipo entero de un usuario. Sin embargo, si ha establecido `Passport::$clientUuids` en `false`, un token de credenciales de cliente podría resolver inadvertidamente un usuario cuyo ID coincida con el ID del cliente. En tales casos, utilizar este middleware no puede garantizar que el token entrante sea un token de credenciales de cliente.

<a name="retrieving-tokens"></a>
### Recuperación de tokens

Para recuperar un token utilizando este tipo de concesión, realice una solicitud al endpoint `oauth/token`:

```php
use Illuminate\Support\Facades\Http;

$response = Http::asForm()->post('https://passport-app.test/oauth/token', [
    'grant_type' => 'client_credentials',
    'client_id' => 'your-client-id',
    'client_secret' => 'your-client-secret',
    'scope' => 'servers:read servers:create',
]);

return $response->json()['access_token'];
```

<a name="personal-access-tokens"></a>
## Tokens de acceso personal

En ocasiones, sus usuarios pueden desear emitirse tokens de acceso a sí mismos sin pasar por el flujo de redirección de código de autorización típico. Permitir que los usuarios se emitan tokens a sí mismos mediante la interfaz de usuario de su aplicación puede ser útil para permitir a los usuarios experimentar con su API o puede servir como un enfoque más sencillo para emitir tokens de acceso en general.

> [!NOTE]
> Si su aplicación utiliza Passport principalmente para emitir tokens de acceso personal, considere utilizar [Laravel Sanctum](/docs/{{version}}/sanctum), la biblioteca propia y ligera de Laravel para emitir tokens de acceso a la API.

<a name="creating-a-personal-access-client"></a>
### Creación de un cliente de acceso personal

Antes de que su aplicación pueda emitir tokens de acceso personal, deberá crear un cliente de acceso personal. Puede hacerlo ejecutando el comando Artisan `passport:client` con la opción `--personal`. Si ya ejecutó el comando `passport:install`, no necesita ejecutar este comando:

```shell
php artisan passport:client --personal
```

<a name="customizing-the-user-provider-for-pat"></a>
### Personalización del proveedor de usuarios

Si su aplicación utiliza más de un [proveedor de usuarios de autenticación](/docs/{{version}}/authentication#introduction), puede especificar qué proveedor de usuarios utiliza el cliente de concesión de acceso personal proporcionando una opción `--provider` al crear el cliente mediante el comando `artisan passport:client --personal`. El nombre del proveedor indicado debería coincidir con un proveedor válido definido en el archivo de configuración `config/auth.php` de su aplicación. A continuación, puede [proteger su ruta utilizando middleware](#multiple-authentication-guards) para garantizar que solo se autorice a los usuarios del proveedor especificado por el guarda.

<a name="managing-personal-access-tokens"></a>
### Gestión de tokens de acceso personal

Una vez creado un cliente de acceso personal, puede emitir tokens para un usuario determinado utilizando el método `createToken` de la instancia del modelo `App\Models\User`. El método `createToken` acepta el nombre del token como primer argumento y un arreglo opcional de [ámbitos](#token-scopes) como segundo argumento:

```php
use App\Models\User;
use Illuminate\Support\Facades\Date;
use Laravel\Passport\Token;

$user = User::find($userId);

// Creating a token without scopes...
$token = $user->createToken('My Token')->accessToken;

// Creating a token with scopes...
$token = $user->createToken('My Token', ['user:read', 'orders:create'])->accessToken;

// Creating a token with all scopes...
$token = $user->createToken('My Token', ['*'])->accessToken;

// Recuperar todos los tokens de acceso personal válidos que pertenecen al usuario
$tokens = $user->tokens()
    ->with('client')
    ->where('revoked', false)
    ->where('expires_at', '>', Date::now())
    ->get()
    ->filter(fn (Token $token) => $token->client->hasGrantType('personal_access'));
```

<a name="protecting-routes"></a>
## Protección de rutas

<a name="via-middleware"></a>
### Mediante middleware

Passport incluye un [guarda de autenticación](/docs/{{version}}/authentication#adding-custom-guards) que validará los tokens de acceso en las solicitudes entrantes. Una vez configurado el guarda `api` para utilizar el controlador `passport`, solo necesita especificar el middleware `auth:api` en cualquier ruta que deba requerir un token de acceso válido:

```php
Route::get('/user', function () {
    // Only API authenticated users may access this route...
})->middleware('auth:api');
```

> [!WARNING]
> Si está utilizando la [concesión de credenciales de cliente](#client-credentials-grant), debería utilizar [el middleware `Laravel\Passport\Http\Middleware\EnsureClientIsResourceOwner`](#client-credentials-grant) para proteger sus rutas en lugar del middleware `auth:api`.

<a name="multiple-authentication-guards"></a>
#### Varios guardas de autenticación

Si su aplicación autentica diferentes tipos de usuarios que quizás utilizan modelos Eloquent completamente diferentes, probablemente necesitará definir una configuración de guarda para cada tipo de proveedor de usuarios en su aplicación. Esto le permite proteger las solicitudes destinadas a proveedores de usuarios específicos. Por ejemplo, dada la siguiente configuración de guarda en el archivo de configuración `config/auth.php`:

```php
'guards' => [
    'api' => [
        'driver' => 'passport',
        'provider' => 'users',
    ],

    'api-customers' => [
        'driver' => 'passport',
        'provider' => 'customers',
    ],
],
```

La siguiente ruta utilizará el guarda `api-customers`, que utiliza el proveedor de usuarios `customers`, para autenticar las solicitudes entrantes:

```php
Route::get('/customer', function () {
    // ...
})->middleware('auth:api-customers');
```

> [!NOTE]
> Para obtener más información sobre el uso de varios proveedores de usuarios con Passport, consulte la [documentación de tokens de acceso personal](#customizing-the-user-provider-for-pat) y la [documentación de la concesión por contraseña](#customizing-the-user-provider).

<a name="passing-the-access-token"></a>
### Envío del token de acceso

Al llamar a rutas protegidas por Passport, los consumidores de la API de su aplicación deberían especificar su token de acceso como token `Bearer` en el encabezado `Authorization` de su solicitud. Por ejemplo, al utilizar la fachada `Http`:

```php
use Illuminate\Support\Facades\Http;

$response = Http::withHeaders([
    'Accept' => 'application/json',
    'Authorization' => "Bearer $accessToken",
])->get('https://passport-app.test/api/user');

return $response->json();
```

<a name="token-scopes"></a>
## Ámbitos del token

Los ámbitos permiten a sus clientes de API solicitar un conjunto específico de permisos al solicitar autorización para acceder a una cuenta. Por ejemplo, si está creando una aplicación de comercio electrónico, no todos los consumidores de la API necesitarán la capacidad de realizar pedidos. En su lugar, puede permitir a los consumidores solicitar únicamente autorización para acceder a los estados de envío de pedidos. En otras palabras, los ámbitos permiten a los usuarios de su aplicación limitar las acciones que una aplicación de terceros puede realizar en su nombre.

<a name="defining-scopes"></a>
### Definición de ámbitos

Puede definir los ámbitos de su API utilizando el método `Passport::tokensCan` en el método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación. El método `tokensCan` acepta una matriz de nombres de ámbitos y descripciones de ámbitos. La descripción del ámbito puede ser lo que desee y se mostrará a los usuarios en la pantalla de aprobación de autorización:

```php
/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Passport::tokensCan([
        'user:read' => 'Retrieve the user info',
        'orders:create' => 'Place orders',
        'orders:read:status' => 'Check order status',
    ]);
}
```

<a name="default-scope"></a>
### Ámbito predeterminado

Si un cliente no solicita ningún ámbito específico, puede configurar su servidor Passport para adjuntar ámbitos predeterminados al token utilizando el método `defaultScopes`. Normalmente, este método debería llamarse desde el método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación:

```php
use Laravel\Passport\Passport;

Passport::tokensCan([
    'user:read' => 'Retrieve the user info',
    'orders:create' => 'Place orders',
    'orders:read:status' => 'Check order status',
]);

Passport::defaultScopes([
    'user:read',
    'orders:create',
]);
```

<a name="assigning-scopes-to-tokens"></a>
### Asignación de ámbitos a los tokens

<a name="when-requesting-authorization-codes"></a>
#### Al solicitar códigos de autorización

Al solicitar un token de acceso utilizando la concesión de código de autorización, los consumidores deberían especificar los ámbitos deseados como parámetro de cadena de consulta `scope`. El parámetro `scope` debería ser una lista de ámbitos delimitada por espacios:

```php
Route::get('/redirect', function () {
    $query = http_build_query([
        'client_id' => 'your-client-id',
        'redirect_uri' => 'https://third-party-app.com/callback',
        'response_type' => 'code',
        'scope' => 'user:read orders:create',
    ]);

    return redirect('https://passport-app.test/oauth/authorize?'.$query);
});
```

<a name="when-issuing-personal-access-tokens"></a>
#### Al emitir tokens de acceso personal

Si está emitiendo tokens de acceso personal utilizando el método `createToken` del modelo `App\Models\User`, puede pasar la matriz de ámbitos deseados como segundo argumento del método:

```php
$token = $user->createToken('My Token', ['orders:create'])->accessToken;
```

<a name="checking-scopes"></a>
### Comprobación de ámbitos

Passport incluye dos middleware que pueden utilizarse para verificar que una solicitud entrante esté autenticada con un token al que se le haya concedido un ámbito determinado.

<a name="check-for-all-scopes"></a>
#### Comprobación de todos los ámbitos

El middleware `Laravel\Passport\Http\Middleware\CheckToken` puede asignarse a una ruta para verificar que el token de acceso de la solicitud entrante tenga todos los ámbitos enumerados:

```php
use Laravel\Passport\Http\Middleware\CheckToken;

Route::get('/orders', function () {
    // Access token has both "orders:read" and "orders:create" scopes...
})->middleware(['auth:api', CheckToken::using('orders:read', 'orders:create')]);
```

<a name="check-for-any-scopes"></a>
#### Comprobación de cualquier ámbito

El middleware `Laravel\Passport\Http\Middleware\CheckTokenForAnyScope` puede asignarse a una ruta para verificar que el token de acceso de la solicitud entrante tenga *al menos uno* de los ámbitos enumerados:

```php
use Laravel\Passport\Http\Middleware\CheckTokenForAnyScope;

Route::get('/orders', function () {
    // Access token has either "orders:read" or "orders:create" scope...
})->middleware(['auth:api', CheckTokenForAnyScope::using('orders:read', 'orders:create')]);
```

<a name="scope-attributes"></a>
#### Atributos de ámbito

Si su aplicación utiliza [atributos de middleware de controlador](/docs/{{version}}/controllers#middleware-attributes), puede utilizar el atributo `Laravel\Passport\Attributes\AuthorizeToken` como un atajo cómodo para el middleware de ámbitos de Passport:

```php
<?php

namespace App\Http\Controllers;

use Laravel\Passport\Attributes\AuthorizeToken;

#[AuthorizeToken('orders:read')]
#[AuthorizeToken('orders:create', only: ['store'])]
class OrderController
{
    #[AuthorizeToken(['orders:read', 'orders:create'], anyScope: true)]
    public function index()
    {
        // Access token has either "orders:read" or "orders:create" scope...
    }

    public function store()
    {
        // Access token has both "orders:read" and "orders:create" scopes...
    }
}
```

De manera predeterminada, el atributo `AuthorizeToken` requiere todos los ámbitos indicados. Si pasa `anyScope: true`, la solicitud se autorizará cuando el token tenga al menos uno de los ámbitos indicados.

<a name="checking-scopes-on-a-token-instance"></a>
#### Comprobación de ámbitos en una instancia de token

Una vez que una solicitud autenticada con token de acceso haya entrado en su aplicación, aún puede comprobar si el token tiene un ámbito determinado utilizando el método `tokenCan` de la instancia autenticada de `App\Models\User`:

```php
use Illuminate\Http\Request;

Route::get('/orders', function (Request $request) {
    if ($request->user()->tokenCan('orders:create')) {
        // ...
    }
});
```

<a name="additional-scope-methods"></a>
#### Métodos adicionales para ámbitos

El método `scopeIds` devolverá una matriz de todos los ID / nombres definidos:

```php
use Laravel\Passport\Passport;

Passport::scopeIds();
```

El método `scopes` devolverá una matriz de todos los ámbitos definidos como instancias de `Laravel\Passport\Scope`:

```php
Passport::scopes();
```

El método `scopesFor` devolverá una matriz de instancias de `Laravel\Passport\Scope` que coincidan con los ID / nombres indicados:

```php
Passport::scopesFor(['user:read', 'orders:create']);
```

Puede determinar si un ámbito determinado ha sido definido utilizando el método `hasScope`:

```php
Passport::hasScope('orders:create');
```

<a name="spa-authentication"></a>
## Autenticación de SPA

Al crear una API, puede ser extremadamente útil poder consumir su propia API desde su aplicación JavaScript. Este enfoque para el desarrollo de API permite a su propia aplicación consumir la misma API que comparte con el mundo. Su aplicación web, sus aplicaciones móviles, las aplicaciones de terceros y cualquier SDK que publique en los distintos gestores de paquetes pueden consumir esa API.

Normalmente, si desea consumir su API desde su aplicación JavaScript, necesita enviar manualmente un token de acceso a la aplicación y pasarlo con cada solicitud a su aplicación. Sin embargo, Passport incluye un middleware que puede encargarse de esto por usted. Solo necesita agregar el middleware `CreateFreshApiToken` al grupo de middleware `web` en el archivo `bootstrap/app.php` de su aplicación:

```php
use Laravel\Passport\Http\Middleware\CreateFreshApiToken;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        CreateFreshApiToken::class,
    ]);
})
```

> [!WARNING]
> Debe asegurarse de que el middleware `CreateFreshApiToken` sea el último middleware enumerado en su pila de middleware.

Este middleware adjuntará una cookie `laravel_token` a sus respuestas salientes. Esta cookie contiene un JWT cifrado que Passport utilizará para autenticar las solicitudes de API de su aplicación JavaScript. El JWT tiene una vida útil igual al valor de configuración `session.lifetime`. Ahora, como el navegador enviará automáticamente la cookie con todas las solicitudes posteriores, puede realizar solicitudes a la API de su aplicación sin pasar explícitamente un token de acceso:

```js
axios.get('/api/user')
    .then(response => {
        console.log(response.data);
    });
```

<a name="customizing-the-cookie-name"></a>
#### Personalización del nombre de la cookie

Si es necesario, puede personalizar el nombre de la cookie `laravel_token` utilizando el método `Passport::cookie`. Normalmente, este método debería llamarse desde el método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación:

```php
/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Passport::cookie('custom_name');
}
```

<a name="csrf-protection"></a>
#### Protección CSRF

Al utilizar este método de autenticación, deberá asegurarse de que sus solicitudes incluyan un encabezado de token CSRF válido. La estructura JavaScript predeterminada de Laravel incluida con la aplicación esqueleto y todos los kits de inicio incluye una instancia de [Axios](https://github.com/axios/axios), que utilizará automáticamente el valor cifrado de la cookie `XSRF-TOKEN` para enviar un encabezado `X-XSRF-TOKEN` en las solicitudes del mismo origen.

> [!NOTE]
> Si elige enviar el encabezado `X-CSRF-TOKEN` en lugar de `X-XSRF-TOKEN`, deberá utilizar el token sin cifrar proporcionado por `csrf_token()`.

<a name="events"></a>
## Eventos

Passport genera eventos al emitir tokens de acceso y tokens de renovación. Puede [escuchar estos eventos](/docs/{{version}}/events) para eliminar o revocar otros tokens de acceso en su base de datos:

<div class="overflow-auto">

| Nombre del evento                                    |
| --------------------------------------------- |
| `Laravel\Passport\Events\AccessTokenCreated`  |
| `Laravel\Passport\Events\AccessTokenRevoked`  |
| `Laravel\Passport\Events\RefreshTokenCreated` |

</div>

<a name="testing"></a>
## Pruebas

El método `actingAs` de Passport puede utilizarse para especificar el usuario actualmente autenticado así como sus ámbitos. El primer argumento indicado al método `actingAs` es la instancia del usuario y el segundo es una matriz de ámbitos que deberían concederse al token del usuario:

```php tab=Pest
use App\Models\User;
use Laravel\Passport\Passport;

test('orders can be created', function () {
    Passport::actingAs(
        User::factory()->create(),
        ['orders:create']
    );

    $response = $this->post('/api/orders');

    $response->assertStatus(201);
});
```

```php tab=PHPUnit
use App\Models\User;
use Laravel\Passport\Passport;

public function test_orders_can_be_created(): void
{
    Passport::actingAs(
        User::factory()->create(),
        ['orders:create']
    );

    $response = $this->post('/api/orders');

    $response->assertStatus(201);
}
```

El método `actingAsClient` de Passport puede utilizarse para especificar el cliente actualmente autenticado así como sus ámbitos. El primer argumento indicado al método `actingAsClient` es la instancia del cliente y el segundo es una matriz de ámbitos que deberían concederse al token del cliente:

```php tab=Pest
use Laravel\Passport\Client;
use Laravel\Passport\Passport;

test('servers can be retrieved', function () {
    Passport::actingAsClient(
        Client::factory()->create(),
        ['servers:read']
    );

    $response = $this->get('/api/servers');

    $response->assertStatus(200);
});
```

```php tab=PHPUnit
use Laravel\Passport\Client;
use Laravel\Passport\Passport;

public function test_servers_can_be_retrieved(): void
{
    Passport::actingAsClient(
        Client::factory()->create(),
        ['servers:read']
    );

    $response = $this->get('/api/servers');

    $response->assertStatus(200);
}
```
