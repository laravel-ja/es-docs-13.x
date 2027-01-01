# Laravel Fortify

- [Introducción](#introduction)
    - [¿Qué es Fortify?](#what-is-fortify)
    - [¿Cuándo debería usar Fortify?](#when-should-i-use-fortify)
- [Instalación](#installation)
    - [Características de Fortify](#fortify-features)
    - [Desactivación de vistas](#disabling-views)
- [Autenticación](#authentication)
    - [Personalización de la autenticación de usuarios](#customizing-user-authentication)
    - [Personalización de la canalización de autenticación](#customizing-the-authentication-pipeline)
    - [Personalización de redirecciones](#customizing-authentication-redirects)
- [Autenticación en dos factores](#two-factor-authentication)
    - [Habilitación de la autenticación en dos factores](#enabling-two-factor-authentication)
    - [Autenticación con autenticación en dos factores](#authenticating-with-two-factor-authentication)
    - [Desactivación de la autenticación en dos factores](#disabling-two-factor-authentication)
- [Claves de acceso](#passkeys)
    - [Habilitación de claves de acceso](#enabling-passkeys)
    - [Cliente de JavaScript](#passkeys-javascript-client)
    - [Autenticación con claves de acceso](#authenticating-with-passkeys)
    - [Confirmación de la contraseña con claves de acceso](#confirming-password-with-passkeys)
    - [Registro de claves de acceso](#registering-passkeys)
    - [Eliminación de claves de acceso](#deleting-passkeys)
- [Registro](#registration)
    - [Personalización del registro](#customizing-registration)
- [Restablecimiento de contraseña](#password-reset)
    - [Solicitud de un enlace de restablecimiento de contraseña](#requesting-a-password-reset-link)
    - [Restablecimiento de la contraseña](#resetting-the-password)
    - [Personalización de los restablecimientos de contraseña](#customizing-password-resets)
- [Verificación del correo electrónico](#email-verification)
    - [Protección de rutas](#protecting-routes)
- [Confirmación de contraseña](#password-confirmation)

<a name="introduction"></a>
## Introducción

[Laravel Fortify](https://github.com/laravel/fortify) es una implementación de backend de autenticación independiente del frontend para Laravel. Fortify registra las rutas y los controladores necesarios para implementar todas las funciones de autenticación de Laravel, incluyendo el inicio de sesión, el registro, el restablecimiento de contraseña, la verificación del correo electrónico y más. Después de instalar Fortify, puede ejecutar el comando Artisan `route:list` para ver las rutas que Fortify ha registrado.

Dado que Fortify no proporciona su propia interfaz de usuario, está diseñado para combinarse con su propia interfaz de usuario, que realiza solicitudes a las rutas que registra. En el resto de esta documentación se explica exactamente cómo realizar solicitudes a estas rutas.

> [!NOTE]
> Recuerde que Fortify es un paquete diseñado para darle una ventaja inicial al implementar las funciones de autenticación de Laravel. **No está obligado a utilizarlo.** Siempre puede interactuar manualmente con los servicios de autenticación de Laravel siguiendo la documentación disponible en [autenticación](/docs/{{version}}/authentication), [restablecimiento de contraseña](/docs/{{version}}/passwords) y [verificación del correo electrónico](/docs/{{version}}/verification).

<a name="what-is-fortify"></a>
### ¿Qué es Fortify?

Como se mencionó anteriormente, Laravel Fortify es una implementación de backend de autenticación independiente del frontend para Laravel. Fortify registra las rutas y los controladores necesarios para implementar todas las funciones de autenticación de Laravel, incluyendo el inicio de sesión, el registro, el restablecimiento de contraseña, la verificación del correo electrónico y más.

**No está obligado a utilizar Fortify para usar las funciones de autenticación de Laravel.** Siempre puede interactuar manualmente con los servicios de autenticación de Laravel siguiendo la documentación disponible en [autenticación](/docs/{{version}}/authentication), [restablecimiento de contraseña](/docs/{{version}}/passwords) y [verificación del correo electrónico](/docs/{{version}}/verification).

Si es nuevo en Laravel, puede explorar [nuestros kits iniciales de aplicación](/docs/{{version}}/starter-kits). Los kits iniciales de aplicación de Laravel utilizan Fortify internamente para proporcionar la estructura de autenticación de su aplicación, que incluye una interfaz de usuario creada con [Tailwind CSS](https://tailwindcss.com). Esto le permite estudiar y familiarizarse con las funciones de autenticación de Laravel.

Laravel Fortify esencialmente toma las rutas y los controladores de nuestros kits iniciales de aplicación y los ofrece como un paquete que no incluye una interfaz de usuario. Esto le permite generar rápidamente la implementación de backend de la capa de autenticación de su aplicación sin estar vinculado a ninguna opinión particular sobre el frontend.

<a name="when-should-i-use-fortify"></a>
### ¿Cuándo debería utilizar Fortify?

Puede que se pregunte cuándo es apropiado utilizar Laravel Fortify. Primero, si está utilizando uno de los [kits iniciales de aplicación](/docs/{{version}}/starter-kits) de Laravel, no necesita instalar Laravel Fortify, ya que todos los kits iniciales de aplicación de Laravel utilizan Fortify y ya proporcionan una implementación completa de autenticación.

Si no está utilizando un kit inicial de aplicación y su aplicación necesita funciones de autenticación, tiene dos opciones: implementar manualmente las funciones de autenticación de su aplicación o utilizar Laravel Fortify para proporcionar la implementación de backend de esas funciones.

Si elige instalar Fortify, su interfaz de usuario realizará solicitudes a las rutas de autenticación de Fortify que se detallan en esta documentación para autenticar y registrar usuarios.

Si elige interactuar manualmente con los servicios de autenticación de Laravel en lugar de utilizar Fortify, puede hacerlo siguiendo la documentación disponible en [autenticación](/docs/{{version}}/authentication), [restablecimiento de contraseña](/docs/{{version}}/passwords) y [verificación del correo electrónico](/docs/{{version}}/verification).

<a name="laravel-fortify-and-laravel-sanctum"></a>
#### Laravel Fortify y Laravel Sanctum

Algunos desarrolladores se confunden respecto a la diferencia entre [Laravel Sanctum](/docs/{{version}}/sanctum) y Laravel Fortify. Debido a que los dos paquetes resuelven dos problemas diferentes pero relacionados, Laravel Fortify y Laravel Sanctum no son paquetes mutuamente excluyentes ni competidores.

Laravel Sanctum solo se ocupa de gestionar tokens de API y autenticar a usuarios existentes utilizando cookies de sesión o tokens. Sanctum no proporciona ninguna ruta que gestione el registro de usuarios, el restablecimiento de contraseña, etc.

Si intenta crear manualmente la capa de autenticación para una aplicación que ofrece una API o sirve como backend para una aplicación de una sola página, es totalmente posible que utilice tanto Laravel Fortify (para el registro de usuarios, el restablecimiento de contraseña, etc.) como Laravel Sanctum (gestión de tokens de API, autenticación mediante sesión).

<a name="installation"></a>
## Instalación

Para empezar, instale Fortify utilizando el gestor de paquetes Composer:

```shell
composer require laravel/fortify
```

A continuación, publique los recursos de Fortify utilizando el comando Artisan `fortify:install`:

```shell
php artisan fortify:install
```

Este comando publicará las acciones de Fortify en su directorio `app/Actions`, que se creará si no existe. Además, se publicarán el `FortifyServiceProvider`, el archivo de configuración y todas las migraciones de base de datos necesarias.

A continuación, debe migrar su base de datos:

```shell
php artisan migrate
```

<a name="fortify-features"></a>
### Características de Fortify

El archivo de configuración `fortify` contiene un arreglo de configuración `features`. Este arreglo define qué rutas/funciones de backend expondrá Fortify de forma predeterminada. Recomendamos que solo habilite las siguientes funciones, que son las funciones básicas de autenticación proporcionadas por la mayoría de las aplicaciones de Laravel:

```php
'features' => [
    Features::registration(),
    Features::resetPasswords(),
    Features::emailVerification(),
],
```

<a name="disabling-views"></a>
### Desactivación de vistas

De forma predeterminada, Fortify define rutas destinadas a devolver vistas, como una pantalla de inicio de sesión o una pantalla de registro. Sin embargo, si está creando una aplicación de una sola página basada en JavaScript, es posible que no necesite estas rutas. Por esa razón, puede desactivar estas rutas por completo estableciendo el valor de configuración `views` dentro del archivo de configuración `config/fortify.php` de su aplicación en `false`:

```php
'views' => false,
```

<a name="disabling-views-and-password-reset"></a>
#### Desactivación de vistas y restablecimiento de contraseña

Si elige desactivar las vistas de Fortify y va a implementar funciones de restablecimiento de contraseña para su aplicación, aun así debe definir una ruta llamada `password.reset` que sea responsable de mostrar la vista de "restablecimiento de contraseña" de su aplicación. Esto es necesario porque la notificación `Illuminate\Auth\Notifications\ResetPassword` de Laravel generará la URL de restablecimiento de contraseña a través de la ruta con nombre `password.reset`.

<a name="authentication"></a>
## Autenticación

Para empezar, necesitamos indicarle a Fortify cómo devolver nuestra vista de "inicio de sesión". Recuerde que Fortify es una biblioteca de autenticación sin interfaz (headless). Si desea una implementación de frontend de las funciones de autenticación de Laravel que ya esté completada por usted, debe utilizar un [kit inicial de aplicación](/docs/{{version}}/starter-kits).

Toda la lógica de renderizado de la vista de autenticación se puede personalizar utilizando los métodos apropiados disponibles a través de la clase `Laravel\Fortify\Fortify`. Por lo general, debe llamar a este método desde el método `boot` de la clase `App\Providers\FortifyServiceProvider` de su aplicación. Fortify se encargará de definir la ruta `/login` que devuelve esta vista:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Fortify::loginView(function () {
        return view('auth.login');
    });

    // ...
}
```

Su plantilla de inicio de sesión debe incluir un formulario que realice una solicitud POST a `/login`. El endpoint `/login` espera una cadena `email`/`username` y una `password`. El nombre del campo de correo electrónico/nombre de usuario debe coincidir con el valor `username` dentro del archivo de configuración `config/fortify.php`. Además, se puede proporcionar un campo booleano `remember` para indicar que el usuario desea utilizar la funcionalidad "recuerdame" proporcionada por Laravel.

Si el intento de inicio de sesión es exitoso, Fortify lo redirigirá a la URI configurada a través de la opción de configuración `home` dentro del archivo de configuración `fortify` de su aplicación. Si la solicitud de inicio de sesión fue una solicitud XHR, se devolverá una respuesta HTTP 200.

Si la solicitud no tuvo éxito, el usuario será redirigido de nuevo a la pantalla de inicio de sesión y los errores de validación estarán disponibles para usted a través de la variable compartida `$errors` de la [plantilla Blade](/docs/{{version}}/validation#quick-displaying-the-validation-errors). O, en el caso de una solicitud XHR, los errores de validación se devolverán con la respuesta HTTP 422.

<a name="customizing-user-authentication"></a>
### Personalización de la autenticación de usuarios

Fortify recuperará y autenticará automáticamente al usuario basándose en las credenciales proporcionadas y en el guard de autenticación configurado para su aplicación. Sin embargo, a veces puede desear tener una personalización completa sobre cómo se autentican las credenciales de inicio de sesión y cómo se recuperan los usuarios. Afortunadamente, Fortify le permite lograrlo fácilmente utilizando el método `Fortify::authenticateUsing`.

Este método acepta un closure que recibe la solicitud HTTP entrante. El closure es responsable de validar las credenciales de inicio de sesión adjuntas a la solicitud y devolver la instancia de usuario asociada. Si las credenciales no son válidas o no se encuentra ningún usuario, el closure debe devolver `null` o `false`. Por lo general, este método debe llamarse desde el método `boot` de su `FortifyServiceProvider`:

```php
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Laravel\Fortify\Fortify;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Fortify::authenticateUsing(function (Request $request) {
        $user = User::where('email', $request->email)->first();

        if ($user &&
            Hash::check($request->password, $user->password)) {
            return $user;
        }
    });

    // ...
}
```

<a name="authentication-guard"></a>
#### Guard de autenticación

Puede personalizar el guard de autenticación utilizado por Fortify dentro del archivo de configuración `fortify` de su aplicación. Sin embargo, debe asegurarse de que el guard configurado sea una implementación de `Illuminate\Contracts\Auth\StatefulGuard`. Si intenta utilizar Laravel Fortify para autenticar una SPA, debe utilizar el guard `web` predeterminado de Laravel en combinación con [Laravel Sanctum](https://laravel.com/docs/sanctum).

<a name="customizing-the-authentication-pipeline"></a>
### Personalización de la canalización de autenticación

Laravel Fortify autentica las solicitudes de inicio de sesión a través de una canalización de clases invocables. Si lo desea, puede definir una canalización personalizada de clases a través de las cuales deben pasar las solicitudes de inicio de sesión. Cada clase debe tener un método `__invoke` que recibe la instancia entrante de `Illuminate\Http\Request` y, como en el [middleware](/docs/{{version}}/middleware), una variable `$next` que se invoca para pasar la solicitud a la siguiente clase en la canalización.

Para definir su canalización personalizada, puede utilizar el método `Fortify::authenticateThrough`. Este método acepta un closure que debe devolver el arreglo de clases a través de las cuales se canalizará la solicitud de inicio de sesión. Por lo general, este método debe llamarse desde el método `boot` de la clase `App\Providers\FortifyServiceProvider` de su aplicación.

El siguiente ejemplo contiene la definición de canalización predeterminada que puede usar como punto de partida al realizar sus propias modificaciones:

```php
use Laravel\Fortify\Actions\AttemptToAuthenticate;
use Laravel\Fortify\Actions\CanonicalizeUsername;
use Laravel\Fortify\Actions\EnsureLoginIsNotThrottled;
use Laravel\Fortify\Actions\PrepareAuthenticatedSession;
use Laravel\Fortify\Actions\RedirectIfTwoFactorAuthenticatable;
use Laravel\Fortify\Features;
use Laravel\Fortify\Fortify;
use Illuminate\Http\Request;

Fortify::authenticateThrough(function (Request $request) {
    return array_filter([
            config('fortify.limiters.login') ? null : EnsureLoginIsNotThrottled::class,
            config('fortify.lowercase_usernames') ? CanonicalizeUsername::class : null,
            Features::enabled(Features::twoFactorAuthentication()) ? RedirectIfTwoFactorAuthenticatable::class : null,
            AttemptToAuthenticate::class,
            PrepareAuthenticatedSession::class,
    ]);
});
```

#### Limitación de intentos de autenticación

De forma predeterminada, Fortify limitará los intentos de autenticación utilizando el middleware `EnsureLoginIsNotThrottled`. Este middleware limita los intentos asociados a una combinación única de nombre de usuario y dirección IP.

Algunas aplicaciones pueden requerir un enfoque diferente para limitar los intentos de autenticación, como limitar solo por dirección IP. Por lo tanto, Fortify le permite especificar su propio [limitador de velocidad](/docs/{{version}}/routing#rate-limiting) a través de la opción de configuración `fortify.limiters.login`.

Cuando se configura un limitador de velocidad personalizado para el inicio de sesión, Fortify aplica automáticamente el middleware `throttle` correspondiente a su ruta de inicio de sesión, por lo que no necesita adjuntar este middleware manualmente.

Esta opción de configuración está disponible en el archivo de configuración `config/fortify.php` de su aplicación.

> [!NOTE]
> Utilizar una combinación de limitación de intentos, [autenticación en dos factores](/docs/{{version}}/fortify#two-factor-authentication) y un firewall de aplicaciones web (WAF) externo proporcionará la defensa más sólida para los usuarios legítimos de su aplicación.

<a name="customizing-authentication-redirects"></a>
### Personalización de redirecciones

Si el intento de inicio de sesión es exitoso, Fortify lo redirigirá a la URI configurada a través de la opción de configuración `home` dentro del archivo de configuración `fortify` de su aplicación. Si la solicitud de inicio de sesión fue una solicitud XHR, se devolverá una respuesta HTTP 200. Después de que un usuario cierre sesión en la aplicación, será redirigido a la URI `/`.

Si necesita una personalización avanzada de este comportamiento, puede vincular implementaciones de los contratos `LoginResponse` y `LogoutResponse` en el [contenedor de servicios](/docs/{{version}}/container) de Laravel. Por lo general, esto debe hacerse dentro del método `register` de la clase `App\Providers\FortifyServiceProvider` de su aplicación:

```php
use Laravel\Fortify\Contracts\LogoutResponse;

/**
 * Register any application services.
 */
public function register(): void
{
    $this->app->instance(LogoutResponse::class, new class implements LogoutResponse {
        public function toResponse($request)
        {
            return redirect('/');
        }
    });
}
```

<a name="two-factor-authentication"></a>
## Autenticación en dos factores

Cuando la función de autenticación en dos factores de Fortify está habilitada, se requiere que el usuario ingrese un token numérico de seis dígitos durante el proceso de autenticación. Este token se genera utilizando una contraseña de un solo uso basada en el tiempo (TOTP) que se puede obtener de cualquier aplicación de autenticación móvil compatible con TOTP, como Google Authenticator.

Antes de empezar, primero debe asegurarse de que el modelo `App\Models\User` de su aplicación utilice el trait `Laravel\Fortify\TwoFactorAuthenticatable`:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Fortify\TwoFactorAuthenticatable;

class User extends Authenticatable
{
    use Notifiable, TwoFactorAuthenticatable;
}
```

A continuación, debe crear una pantalla dentro de su aplicación donde los usuarios puedan gestionar sus ajustes de autenticación en dos factores. Esta pantalla debe permitir al usuario habilitar y deshabilitar la autenticación en dos factores, así como regenerar sus códigos de recuperación de dos factores.

> De forma predeterminada, el arreglo `features` del archivo de configuración `fortify` hace que los ajustes de autenticación en dos factores de Fortify requieran la confirmación de la contraseña antes de cualquier modificación. Por lo tanto, su aplicación debe implementar la función de [confirmación de contraseña](#password-confirmation) de Fortify antes de continuar.

<a name="enabling-two-factor-authentication"></a>
### Habilitación de la autenticación en dos factores

Para empezar a habilitar la autenticación en dos factores, su aplicación debe realizar una solicitud POST al endpoint `/user/two-factor-authentication` definido por Fortify. Si la solicitud tiene éxito, el usuario será redirigido de nuevo a la URL anterior y la variable de sesión `status` se establecerá en `two-factor-authentication-enabled`. Puede detectar esta variable de sesión `status` en sus plantillas para mostrar el mensaje de éxito apropiado. Si la solicitud fue una solicitud XHR, se devolverá una respuesta HTTP `200`.

Después de elegir habilitar la autenticación en dos factores, el usuario aún debe "confirmar" su configuración de autenticación en dos factores proporcionando un código válido de autenticación en dos factores. Por lo tanto, su mensaje de "éxito" debe indicar al usuario que aún se requiere la confirmación de la autenticación en dos factores:

```html
@if (session('status') == 'two-factor-authentication-enabled')
    <div class="mb-4 font-medium text-sm">
        Please finish configuring two-factor authentication below.
    </div>
@endif
```

A continuación, debe mostrar el código QR de autenticación en dos factores para que el usuario lo escanee con su aplicación de autenticación. Si está utilizando Blade para renderizar el frontend de su aplicación, puede obtener el SVG del código QR utilizando el método `twoFactorQrCodeSvg` disponible en la instancia de usuario:

```php
$request->user()->twoFactorQrCodeSvg();
```

Si está creando un frontend basado en JavaScript, puede realizar una solicitud XHR GET al endpoint `/user/two-factor-qr-code` para obtener el código QR de autenticación en dos factores del usuario. Este endpoint devolverá un objeto JSON que contiene una clave `svg`.

<a name="confirming-two-factor-authentication"></a>
#### Confirmación de la autenticación en dos factores

Además de mostrar el código QR de autenticación en dos factores del usuario, debe proporcionar una entrada de texto donde el usuario pueda introducir un código de autenticación válido para "confirmar" su configuración de autenticación en dos factores. Este código debe proporcionarse a la aplicación de Laravel mediante una solicitud POST al endpoint `/user/confirmed-two-factor-authentication` definido por Fortify.

Si la solicitud tiene éxito, el usuario será redirigido de nuevo a la URL anterior y la variable de sesión `status` se establecerá en `two-factor-authentication-confirmed`:

```html
@if (session('status') == 'two-factor-authentication-confirmed')
    <div class="mb-4 font-medium text-sm">
        Two-factor authentication confirmed and enabled successfully.
    </div>
@endif
```

Si la solicitud al endpoint de confirmación de la autenticación en dos factores se realizó mediante una solicitud XHR, se devolverá una respuesta HTTP `200`.

<a name="displaying-the-recovery-codes"></a>
#### Mostrar los códigos de recuperación

También debe mostrar los códigos de recuperación de dos factores del usuario. Estos códigos de recuperación permiten al usuario autenticarse si pierde acceso a su dispositivo móvil. Si está utilizando Blade para renderizar el frontend de su aplicación, puede acceder a los códigos de recuperación a través de la instancia del usuario autenticado:

```php
(array) $request->user()->recoveryCodes();
```

Si está creando un frontend basado en JavaScript, puede realizar una solicitud XHR GET al endpoint `/user/two-factor-recovery-codes`. Este endpoint devolverá un arreglo JSON que contiene los códigos de recuperación del usuario.

Para regenerar los códigos de recuperación del usuario, su aplicación debe realizar una solicitud POST al endpoint `/user/two-factor-recovery-codes`.

<a name="authenticating-with-two-factor-authentication"></a>
### Autenticación con autenticación en dos factores

Durante el proceso de autenticación, Fortify redirigirá automáticamente al usuario a la pantalla de desafío de autenticación en dos factores de su aplicación. Sin embargo, si su aplicación está realizando una solicitud XHR de inicio de sesión, la respuesta JSON devuelta después de un intento de autenticación exitoso contendrá un objeto JSON que tiene una propiedad booleana `two_factor`. Debe inspeccionar este valor para saber si debe redirigir a la pantalla de desafío de autenticación en dos factores de su aplicación.

Para empezar a implementar la funcionalidad de autenticación en dos factores, necesitamos indicarle a Fortify cómo devolver nuestra vista de desafío de autenticación en dos factores. Toda la lógica de renderización de vistas de autenticación de Fortify se puede personalizar utilizando los métodos apropiados disponibles a través de la clase `Laravel\Fortify\Fortify`. Por lo general, debe llamar a este método desde el método `boot` de la clase `App\Providers\FortifyServiceProvider` de su aplicación:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Fortify::twoFactorChallengeView(function () {
        return view('auth.two-factor-challenge');
    });

    // ...
}
```

Fortify se encargará de definir la ruta `/two-factor-challenge` que devuelve esta vista. Su plantilla `two-factor-challenge` debe incluir un formulario que realice una solicitud POST al endpoint `/two-factor-challenge`. La acción `/two-factor-challenge` espera un campo `code` que contiene un token TOTP válido o un campo `recovery_code` que contiene uno de los códigos de recuperación del usuario.

Si el intento de inicio de sesión es exitoso, Fortify redirigirá al usuario a la URI configurada a través de la opción de configuración `home` dentro del archivo de configuración `fortify` de su aplicación. Si la solicitud de inicio de sesión fue una solicitud XHR, se devolverá una respuesta HTTP 204.

Si la solicitud no tuvo éxito, el usuario será redirigido de nuevo a la pantalla de desafío de dos factores y los errores de validación estarán disponibles para usted a través de la variable compartida `$errors` de la [plantilla Blade](/docs/{{version}}/validation#quick-displaying-the-validation-errors). O, en el caso de una solicitud XHR, los errores de validación se devolverán con una respuesta HTTP 422.

<a name="disabling-two-factor-authentication"></a>
### Desactivación de la autenticación en dos factores

Para deshabilitar la autenticación en dos factores, su aplicación debe realizar una solicitud DELETE al endpoint `/user/two-factor-authentication`. Recuerde que los endpoints de autenticación en dos factores de Fortify requieren la [confirmación de contraseña](#password-confirmation) antes de ser llamados.

<a name="passkeys"></a>
## Claves de acceso

Fortify admite la autenticación con claves de acceso utilizando WebAuthn. Las claves de acceso permiten a los usuarios autenticarse sin contraseñas utilizando autenticadores de plataforma como Face ID, Touch ID, Windows Hello o claves de seguridad de hardware.

<a name="enabling-passkeys"></a>
### Habilitación de claves de acceso

Para empezar, asegúrese de que la función `passkeys` esté habilitada en el archivo de configuración `fortify` de su aplicación:

```php
use Laravel\Fortify\Features;

'features' => [
    // ...
    Features::passkeys([
        'confirmPassword' => true,
    ]),
],
```

La opción `confirmPassword` determina si Fortify requiere la [confirmación de contraseña](#password-confirmation) antes de que se puedan registrar o eliminar claves de acceso.

A continuación, asegúrese de que el modelo `App\Models\User` de su aplicación implemente `Laravel\Fortify\Contracts\PasskeyUser` y utilice el trait `Laravel\Fortify\PasskeyAuthenticatable`:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Laravel\Fortify\Contracts\PasskeyUser;
use Laravel\Fortify\PasskeyAuthenticatable;

class User extends Authenticatable implements PasskeyUser
{
    use Notifiable, PasskeyAuthenticatable;
}
```

Las opciones de configuración de claves de acceso de Fortify se pueden personalizar utilizando el arreglo de configuración `passkeys` en el archivo `config/fortify.php` de su aplicación:

```php
'passkeys' => [
    'relying_party_id' => parse_url(config('app.url'), PHP_URL_HOST),
    'allowed_origins' => [config('app.url')],
    'user_handle_secret' => config('app.key'),
    'timeout' => 60000,
],
```

> [!NOTE]
> Fortify envuelve el paquete Composer `laravel/passkeys` y lo configura por usted. Si utiliza la función de claves de acceso de Fortify, debe configurarlas mediante el archivo `config/fortify.php` de su aplicación. No es necesario publicar el archivo de configuración de `laravel/passkeys`, y cualquier valor definido allí será sobrescrito por Fortify.

El `relying_party_id` debe coincidir con el dominio de su aplicación. El arreglo `allowed_origins` enumera los orígenes del navegador que pueden completar el registro y la autenticación con claves de acceso. El `user_handle_secret` se utiliza para derivar identificadores de usuario opacos, asegurando que el mismo usuario sea reconocido en todos los registros de claves de acceso. La opción `timeout` controla durante cuánto tiempo pueden permanecer activas las operaciones de registro y autenticación con claves de acceso.

Fortify aplica un limitador de velocidad dedicado para claves de acceso a sus rutas de inicio de sesión, confirmación y registro con claves de acceso. Si es necesario, puede personalizarlo utilizando la opción de configuración `fortify.limiters.passkeys` y una definición correspondiente de `RateLimiter::for(...)`.

<a name="passkeys-javascript-client"></a>
### Cliente de JavaScript

Si está creando un frontend personalizado, incluyendo una aplicación Blade con scripts del lado del navegador, puede utilizar el paquete oficial [`@laravel/passkeys`](https://www.npmjs.com/package/@laravel/passkeys). Este paquete gestiona las ceremonias WebAuthn del navegador y envía solicitudes a los endpoints de claves de acceso de Fortify.

Instale el paquete mediante npm:

```shell
npm install @laravel/passkeys
```

A continuación, puede iniciar el registro y la verificación de claves de acceso desde su frontend:

```js
import { Passkeys } from "@laravel/passkeys";

await Passkeys.register({ name: "MacBook Pro" });
await Passkeys.verify();
```

Si su aplicación utiliza URI de endpoint personalizadas para claves de acceso, puede sobrescribir las rutas en cada llamada:

```js
await Passkeys.verify({
    routes: {
        options: "/passkeys/confirm/options",
        submit: "/passkeys/confirm",
    },
});

await Passkeys.register({
    name: "MacBook Pro",
    routes: {
        options: "/user/passkeys/options",
        submit: "/user/passkeys",
    },
});
```

El paquete también proporciona funciones auxiliares para React, Vue y Svelte a través de `@laravel/passkeys/react`, `@laravel/passkeys/vue` y `@laravel/passkeys/svelte`.

<a name="authenticating-with-passkeys"></a>
### Autenticación con claves de acceso

Para autenticar a un usuario con una clave de acceso, su aplicación primero debe realizar una solicitud GET al endpoint `/passkeys/login/options`. Este endpoint devuelve las opciones de desafío WebAuthn que su frontend debe pasar a `navigator.credentials.get(...)`.

Después de que el navegador devuelva una credencial, su aplicación debe realizar una solicitud POST a `/passkeys/login` con la carga útil de la credencial. También puede incluir un campo booleano `remember`.

Si la solicitud tiene éxito, Fortify iniciará sesión al usuario en el guard configurado y devolverá una de las siguientes opciones:

<div class="content-list" markdown="1">

- Una respuesta de redirección a su destino previsto para solicitudes estándar.
- Una respuesta HTTP `200` que contiene una carga útil JSON con una clave `redirect` para solicitudes XHR.

</div>

<a name="confirming-password-with-passkeys"></a>
### Confirmación de la contraseña con claves de acceso

Para las sesiones autenticadas, Fortify proporciona endpoints de confirmación con claves de acceso que satisfacen el requisito de confirmación de contraseña de Laravel para la sesión actual.

Para confirmar con una clave de acceso, su aplicación primero debe realizar una solicitud GET a `/passkeys/confirm/options`. Este endpoint devuelve las opciones de desafío WebAuthn que su frontend debe pasar a `navigator.credentials.get(...)`.

Después de que el navegador devuelva una credencial, su aplicación debe realizar una solicitud POST a `/passkeys/confirm` con la carga útil de la credencial.

Si la solicitud tiene éxito, Fortify marca la sesión actual como contraseña confirmada y devuelve una de las siguientes opciones:

<div class="content-list" markdown="1">

- Una respuesta de redirección a su destino previsto para solicitudes estándar.
- Una respuesta HTTP `200` que contiene una carga útil JSON con una clave `redirect` para solicitudes XHR.

</div>

<a name="registering-passkeys"></a>
### Registro de claves de acceso

Para registrar una clave de acceso para un usuario autenticado, su aplicación primero debe realizar una solicitud GET a `/user/passkeys/options`. Este endpoint devuelve las opciones de creación WebAuthn que su frontend debe pasar a `navigator.credentials.create(...)`.

Después de que el navegador devuelva una credencial, su aplicación debe realizar una solicitud POST a `/user/passkeys` con un campo `name` y un campo `credential` que contiene el objeto [`PublicKeyCredential`](https://developer.mozilla.org/en-US/docs/Web/API/PublicKeyCredential) serializado devuelto por `navigator.credentials.create(...)`.

Si la solicitud tiene éxito, Fortify devolverá una de las siguientes opciones:

<div class="content-list" markdown="1">

- Una respuesta de redirección de vuelta con un estado `passkey-registered` en la sesión para solicitudes estándar.
- Una respuesta HTTP `200` con una carga útil JSON que contiene una clave `status`, junto con el `id` y el `name` de la clave de acceso recientemente registrada.

</div>

<a name="deleting-passkeys"></a>
### Eliminación de claves de acceso

Para eliminar una clave de acceso, su aplicación debe realizar una solicitud DELETE a `/user/passkeys/{passkey}`.

Si la solicitud tiene éxito, Fortify devolverá una de las siguientes opciones:

<div class="content-list" markdown="1">

- Una respuesta de redirección de vuelta con un estado `passkey-deleted` en la sesión para solicitudes estándar.
- Una respuesta HTTP `200` con una carga útil JSON que contiene una clave `status` para solicitudes XHR.

</div>

<a name="registration"></a>
## Registro

Para empezar a implementar la funcionalidad de registro de nuestra aplicación, necesitamos indicarle a Fortify cómo devolver nuestra vista de "registro". Recuerde que Fortify es una biblioteca de autenticación sin interfaz (headless). Si desea una implementación de frontend de las funciones de autenticación de Laravel que ya esté completada por usted, debe utilizar un [kit inicial de aplicación](/docs/{{version}}/starter-kits).

Toda la lógica de renderización de vistas de Fortify se puede personalizar utilizando los métodos apropiados disponibles a través de la clase `Laravel\Fortify\Fortify`. Por lo general, debe llamar a este método desde el método `boot` de la clase `App\Providers\FortifyServiceProvider` de su aplicación:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Fortify::registerView(function () {
        return view('auth.register');
    });

    // ...
}
```

Fortify se encargará de definir la ruta `/register` que devuelve esta vista. Su plantilla `register` debe incluir un formulario que realice una solicitud POST al endpoint `/register` definido por Fortify.

El endpoint `/register` espera campos `name` de tipo cadena, dirección de correo electrónico / nombre de usuario de tipo cadena, `password` y `password_confirmation`. El nombre del campo de correo electrónico / nombre de usuario debe coincidir con el valor de configuración `username` definido dentro del archivo de configuración `fortify` de su aplicación.

Si el intento de registro es exitoso, Fortify redirigirá al usuario a la URI configurada a través de la opción de configuración `home` dentro del archivo de configuración `fortify` de su aplicación. Si la solicitud fue una solicitud XHR, se devolverá una respuesta HTTP 201.

Si la solicitud no tuvo éxito, el usuario será redirigido de nuevo a la pantalla de registro y los errores de validación estarán disponibles para usted a través de la variable compartida `$errors` de la [plantilla Blade](/docs/{{version}}/validation#quick-displaying-the-validation-errors). O, en el caso de una solicitud XHR, los errores de validación se devolverán con una respuesta HTTP 422.

<a name="customizing-registration"></a>
### Personalización del registro

El proceso de validación y creación de usuarios se puede personalizar modificando la acción `App\Actions\Fortify\CreateNewUser` que se generó cuando instaló Laravel Fortify.

<a name="password-reset"></a>
## Restablecimiento de contraseña

<a name="requesting-a-password-reset-link"></a>
### Solicitud de un enlace de restablecimiento de contraseña

Para empezar a implementar la funcionalidad de restablecimiento de contraseña de nuestra aplicación, necesitamos indicarle a Fortify cómo devolver nuestra vista de "olvidé mi contraseña". Recuerde que Fortify es una biblioteca de autenticación sin interfaz (headless). Si desea una implementación de frontend de las funciones de autenticación de Laravel que ya esté completada por usted, debe utilizar un [kit inicial de aplicación](/docs/{{version}}/starter-kits).

Toda la lógica de renderización de vistas de Fortify se puede personalizar utilizando los métodos apropiados disponibles a través de la clase `Laravel\Fortify\Fortify`. Por lo general, debe llamar a este método desde el método `boot` de la clase `App\Providers\FortifyServiceProvider` de su aplicación:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Fortify::requestPasswordResetLinkView(function () {
        return view('auth.forgot-password');
    });

    // ...
}
```

Fortify se encargará de definir el endpoint `/forgot-password` que devuelve esta vista. Su plantilla `forgot-password` debe incluir un formulario que realice una solicitud POST al endpoint `/forgot-password`.

El endpoint `/forgot-password` espera un campo `email` de tipo cadena. El nombre de este campo / columna de la base de datos debe coincidir con el valor de configuración `email` dentro del archivo de configuración `fortify` de su aplicación.

<a name="handling-the-password-reset-link-request-response"></a>
#### Manejo de la respuesta a la solicitud del enlace de restablecimiento de contraseña

Si la solicitud del enlace de restablecimiento de contraseña tuvo éxito, Fortify redirigirá al usuario de nuevo al endpoint `/forgot-password` y enviará un correo electrónico al usuario con un enlace seguro que puede utilizar para restablecer su contraseña. Si la solicitud fue una solicitud XHR, se devolverá una respuesta HTTP 200.

Después de ser redirigido de nuevo al endpoint `/forgot-password` tras una solicitud exitosa, la variable de sesión `status` se puede utilizar para mostrar el estado del intento de solicitud del enlace de restablecimiento de contraseña.

El valor de la variable de sesión `$status` coincidirá con una de las cadenas de traducción definidas dentro del [archivo de idioma](/docs/{{version}}/localization) `passwords` de su aplicación. Si desea personalizar este valor y no ha publicado los archivos de idioma de Laravel, puede hacerlo mediante el comando Artisan `lang:publish`:

```html
@if (session('status'))
    <div class="mb-4 font-medium text-sm text-green-600">
        {{ session('status') }}
    </div>
@endif
```

Si la solicitud no tuvo éxito, el usuario será redirigido de nuevo a la pantalla de solicitud del enlace de restablecimiento de contraseña y los errores de validación estarán disponibles para usted a través de la variable compartida `$errors` de la [plantilla Blade](/docs/{{version}}/validation#quick-displaying-the-validation-errors). O, en el caso de una solicitud XHR, los errores de validación se devolverán con una respuesta HTTP 422.

<a name="resetting-the-password"></a>
### Restablecimiento de la contraseña

Para finalizar la implementación de la funcionalidad de restablecimiento de contraseña de nuestra aplicación, necesitamos indicarle a Fortify cómo devolver nuestra vista de "restablecimiento de contraseña".

Toda la lógica de renderización de vistas de Fortify se puede personalizar utilizando los métodos apropiados disponibles a través de la clase `Laravel\Fortify\Fortify`. Por lo general, debe llamar a este método desde el método `boot` de la clase `App\Providers\FortifyServiceProvider` de su aplicación:

```php
use Laravel\Fortify\Fortify;
use Illuminate\Http\Request;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Fortify::resetPasswordView(function (Request $request) {
        return view('auth.reset-password', ['request' => $request]);
    });

    // ...
}
```

Fortify se encargará de definir la ruta para mostrar esta vista. Su plantilla `reset-password` debe incluir un formulario que realice una solicitud POST a `/reset-password`.

El endpoint `/reset-password` espera un campo `email` de tipo cadena, un campo `password`, un campo `password_confirmation` y un campo oculto llamado `token` que contiene el valor de `request()->route('token')`. El nombre del campo / columna de la base de datos "correo electrónico" debe coincidir con el valor de configuración `email` definido dentro del archivo de configuración `fortify` de su aplicación.

<a name="handling-the-password-reset-response"></a>
#### Manejo de la respuesta al restablecimiento de contraseña

Si la solicitud de restablecimiento de contraseña tuvo éxito, Fortify redirigirá de vuelta a la ruta `/login` para que el usuario pueda iniciar sesión con su nueva contraseña. Además, se establecerá una variable de sesión `status` para que pueda mostrar el estado exitoso del restablecimiento en su pantalla de inicio de sesión:

```blade
@if (session('status'))
    <div class="mb-4 font-medium text-sm text-green-600">
        {{ session('status') }}
    </div>
@endif
```

Si la solicitud fue una solicitud XHR, se devolverá una respuesta HTTP 200.

Si la solicitud no tuvo éxito, el usuario será redirigido de nuevo a la pantalla de restablecimiento de contraseña y los errores de validación estarán disponibles para usted a través de la variable compartida `$errors` de la [plantilla Blade](/docs/{{version}}/validation#quick-displaying-the-validation-errors). O, en el caso de una solicitud XHR, los errores de validación se devolverán con una respuesta HTTP 422.

<a name="customizing-password-resets"></a>
### Personalización de los restablecimientos de contraseña

El proceso de restablecimiento de contraseña se puede personalizar modificando la acción `App\Actions\Fortify\ResetUserPassword` que se generó cuando instaló Laravel Fortify.

<a name="email-verification"></a>
## Verificación del correo electrónico

Después del registro, puede desear que los usuarios verifiquen su dirección de correo electrónico antes de seguir accediendo a su aplicación. Para empezar, asegúrese de que la función `emailVerification` esté habilitada en el arreglo `features` del archivo de configuración `fortify` de su aplicación. A continuación, debe asegurarse de que su clase `App\Models\User` implemente la interfaz `Illuminate\Contracts\Auth\MustVerifyEmail`.

Una vez completados estos dos pasos de configuración, los usuarios recién registrados recibirán un correo electrónico que les pedirá verificar la titularidad de su dirección de correo electrónico. Sin embargo, necesitamos informar a Fortify cómo mostrar la pantalla de verificación del correo electrónico que indica al usuario que debe ir a hacer clic en el enlace de verificación del correo electrónico.

Toda la lógica de renderización de vistas de Fortify se puede personalizar utilizando los métodos apropiados disponibles a través de la clase `Laravel\Fortify\Fortify`. Por lo general, debe llamar a este método desde el método `boot` de la clase `App\Providers\FortifyServiceProvider` de su aplicación:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Fortify::verifyEmailView(function () {
        return view('auth.verify-email');
    });

    // ...
}
```

Fortify se encargará de definir la ruta que muestra esta vista cuando un usuario es redirigido al endpoint `/email/verify` por el middleware `verified` incorporado de Laravel.

Su plantilla `verify-email` debe incluir un mensaje informativo que indique al usuario que haga clic en el enlace de verificación del correo electrónico que se envió a su dirección de correo electrónico.

<a name="resending-email-verification-links"></a>
#### Reenvío de enlaces de verificación del correo electrónico

Si lo desea, puede agregar un botón a la plantilla `verify-email` de su aplicación que active una solicitud POST al endpoint `/email/verification-notification`. Cuando este endpoint recibe una solicitud, se enviará un nuevo enlace de verificación por correo electrónico al usuario, lo que le permite obtener un nuevo enlace de verificación si el anterior se eliminó accidentalmente o se perdió.

Si la solicitud para reenviar el correo electrónico con el enlace de verificación tuvo éxito, Fortify redirigirá al usuario de nuevo al endpoint `/email/verify` con una variable de sesión `status`, lo que le permite mostrar un mensaje informativo al usuario indicándole que la operación tuvo éxito. Si la solicitud fue una solicitud XHR, se devolverá una respuesta HTTP 202:

```blade
@if (session('status') == 'verification-link-sent')
    <div class="mb-4 font-medium text-sm text-green-600">
        A new email verification link has been emailed to you!
    </div>
@endif
```

<a name="protecting-routes"></a>
### Protección de rutas

Para especificar que una ruta o un grupo de rutas requiere que el usuario haya verificado su dirección de correo electrónico, debe adjuntar el middleware `verified` incorporado de Laravel a la ruta. El alias del middleware `verified` lo registra automáticamente Laravel y sirve como alias para el middleware `Illuminate\Auth\Middleware\EnsureEmailIsVerified`:

```php
Route::get('/dashboard', function () {
    // ...
})->middleware(['verified']);
```

<a name="password-confirmation"></a>
## Confirmación de contraseña

Al crear su aplicación, es posible que ocasionalmente tenga acciones que deban requerir que el usuario confirme su contraseña antes de que se realice la acción. Por lo general, estas rutas están protegidas por el middleware `password.confirm` incorporado de Laravel.

Para empezar a implementar la funcionalidad de confirmación de contraseña, necesitamos indicarle a Fortify cómo devolver nuestra vista de "confirmación de contraseña" de la aplicación. Recuerde que Fortify es una biblioteca de autenticación sin interfaz (headless). Si desea una implementación de frontend de las funciones de autenticación de Laravel que ya esté completada por usted, debe utilizar un [kit inicial de aplicación](/docs/{{version}}/starter-kits).

Toda la lógica de renderización de vistas de Fortify se puede personalizar utilizando los métodos apropiados disponibles a través de la clase `Laravel\Fortify\Fortify`. Por lo general, debe llamar a este método desde el método `boot` de la clase `App\Providers\FortifyServiceProvider` de su aplicación:

```php
use Laravel\Fortify\Fortify;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Fortify::confirmPasswordView(function () {
        return view('auth.confirm-password');
    });

    // ...
}
```

Fortify se encargará de definir el endpoint `/user/confirm-password` que devuelve esta vista. Su plantilla `confirm-password` debe incluir un formulario que realice una solicitud POST al endpoint `/user/confirm-password`. El endpoint `/user/confirm-password` espera un campo `password` que contiene la contraseña actual del usuario.

Si la contraseña coincide con la contraseña actual del usuario, Fortify redirigirá al usuario a la ruta a la que intentaba acceder. Si la solicitud fue una solicitud XHR, se devolverá una respuesta HTTP 201.

Si la solicitud no tuvo éxito, el usuario será redirigido de nuevo a la pantalla de confirmación de contraseña y los errores de validación estarán disponibles para usted a través de la variable compartida `$errors` de la plantilla Blade. O, en el caso de una solicitud XHR, los errores de validación se devolverán con una respuesta HTTP 422.
