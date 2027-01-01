# Restablecimiento de contraseñas

- [Introducción](#introduction)
    - [Configuración](#configuration)
    - [Requisitos previos del controlador](#driver-prerequisites)
    - [Preparación del modelo](#model-preparation)
    - [Configuración de hosts de confianza](#configuring-trusted-hosts)
- [Enrutamiento](#routing)
    - [Solicitud del enlace de restablecimiento de contraseña](#requesting-the-password-reset-link)
    - [Restablecimiento de la contraseña](#resetting-the-password)
- [Eliminación de tokens caducados](#deleting-expired-tokens)
- [Personalización](#password-customization)

<a name="introduction"></a>
## Introducción

La mayoría de las aplicaciones web proporcionan una forma para que los usuarios restablezcan sus contraseñas olvidadas. En lugar de obligarte a implementar esto manualmente para cada aplicación que crees, Laravel proporciona servicios prácticos para enviar enlaces de restablecimiento de contraseña y restablecer contraseñas de forma segura.

> [!NOTE]
> ¿Quieres empezar rápido? Instala un [kit inicial de aplicación](/docs/{{version}}/starter-kits) de Laravel en una aplicación de Laravel nueva. Los kits iniciales de Laravel se encargarán de generar todo tu sistema de autenticación, incluido el restablecimiento de contraseñas olvidadas.

<a name="configuration"></a>
### Configuración

El archivo de configuración de restablecimiento de contraseña de tu aplicación se almacena en `config/auth.php`. Asegúrate de revisar las opciones disponibles en este archivo. De forma predeterminada, Laravel está configurado para usar el controlador `database` de restablecimiento de contraseña.

La opción de configuración `driver` del restablecimiento de contraseña define dónde se almacenarán los datos de restablecimiento de contraseña. Laravel incluye dos controladores:

<div class="content-list" markdown="1">

- `database` - los datos de restablecimiento de contraseña se almacenan en una base de datos relacional.
- `cache` - los datos de restablecimiento de contraseña se almacenan en uno de tus almacenes de caché.

</div>

<a name="driver-prerequisites"></a>
### Requisitos previos del controlador

<a name="database"></a>
#### Base de datos

Al usar el controlador `database` predeterminado, se debe crear una tabla para almacenar los tokens de restablecimiento de contraseña de tu aplicación. Normalmente, esto se incluye en la migración de base de datos predeterminada `0001_01_01_000000_create_users_table.php` de Laravel.

<a name="cache"></a>
#### Caché

También existe un controlador de caché disponible para gestionar los restablecimientos de contraseña, que no requiere una tabla de base de datos dedicada. Las entradas se indexan mediante un hash SHA-256 de la dirección de correo electrónico del usuario:

```php
'passwords' => [
    'users' => [
        'driver' => 'cache',
        'provider' => 'users',
        'store' => 'passwords', // Optional...
        'expire' => 60,
        'throttle' => 60,
    ],
],
```

Para evitar que una llamada a `artisan cache:clear` elimine tus datos de restablecimiento de contraseña, puedes especificar opcionalmente un almacén de caché independiente con la clave de configuración `store`. El valor debe corresponder a un almacén configurado en el valor de configuración `config/cache.php`.

<a name="model-preparation"></a>
### Preparación del modelo

Antes de usar las funciones de restablecimiento de contraseña de Laravel, el modelo `App\Models\User` de tu aplicación debe usar el trait `Illuminate\Notifications\Notifiable`. Normalmente, este trait ya está incluido en el modelo `App\Models\User` predeterminado que se crea con las aplicaciones nuevas de Laravel.

A continuación, verifica que tu modelo `App\Models\User` implemente el contrato `Illuminate\Contracts\Auth\CanResetPassword`. El modelo `App\Models\User` incluido con el framework ya implementa esta interfaz y usa el trait `Illuminate\Auth\Passwords\CanResetPassword` para incluir los métodos necesarios para implementar la interfaz.

<a name="configuring-trusted-hosts"></a>
### Configuración de hosts de confianza

De forma predeterminada, Laravel responderá a todas las solicitudes que reciba, independientemente del contenido del encabezado `Host` de la solicitud HTTP. Además, el valor del encabezado `Host` se utilizará al generar URL absolutas a tu aplicación durante una solicitud web.

Normalmente, debes configurar tu servidor web, como Nginx o Apache, para que solo envíe a tu aplicación las solicitudes que coincidan con un nombre de host determinado. Sin embargo, si no puedes personalizar tu servidor web directamente y necesitas indicar a Laravel que solo responda a ciertos nombres de host, puedes hacerlo usando el método middleware `trustHosts` en el archivo `bootstrap/app.php` de tu aplicación. Esto es especialmente importante cuando tu aplicación ofrece funcionalidad de restablecimiento de contraseña.

Para obtener más información sobre este método middleware, consulta la [documentación del middleware TrustHosts](/docs/{{version}}/requests#configuring-trusted-hosts).

<a name="routing"></a>
## Enrutamiento

Para implementar correctamente el soporte que permite a los usuarios restablecer sus contraseñas, necesitaremos definir varias rutas. Primero, necesitaremos un par de rutas para gestionar la solicitud de un enlace de restablecimiento de contraseña por parte del usuario a través de su dirección de correo electrónico. Segundo, necesitaremos un par de rutas para gestionar el restablecimiento efectivo de la contraseña una vez que el usuario visite el enlace de restablecimiento de contraseña que se le envía por correo electrónico y complete el formulario de restablecimiento de contraseña.

<a name="requesting-the-password-reset-link"></a>
### Solicitud del enlace de restablecimiento de contraseña

<a name="the-password-reset-link-request-form"></a>
#### El formulario de solicitud del enlace de restablecimiento de contraseña

Primero, definiremos las rutas necesarias para solicitar enlaces de restablecimiento de contraseña. Para empezar, definiremos una ruta que devuelve una vista con el formulario de solicitud del enlace de restablecimiento de contraseña:

```php
Route::get('/forgot-password', function () {
    return view('auth.forgot-password');
})->middleware('guest')->name('password.request');
```

La vista que devuelve esta ruta debe tener un formulario que contenga un campo `email`, que permitirá al usuario solicitar un enlace de restablecimiento de contraseña para una dirección de correo electrónico determinada.

<a name="password-reset-link-handling-the-form-submission"></a>
#### Gestión del envío del formulario

A continuación, definiremos una ruta que gestiona la solicitud de envío del formulario desde la vista de "contraseña olvidada". Esta ruta será responsable de validar la dirección de correo electrónico y enviar la solicitud de restablecimiento de contraseña al usuario correspondiente:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Password;

Route::post('/forgot-password', function (Request $request) {
    $request->validate(['email' => 'required|email']);

    $status = Password::sendResetLink(
        $request->only('email')
    );

    return $status === Password::ResetLinkSent
        ? back()->with(['status' => __($status)])
        : back()->withErrors(['email' => __($status)]);
})->middleware('guest')->name('password.email');
```

Antes de continuar, examinemos esta ruta con más detalle. Primero, se valida el atributo `email` de la solicitud. A continuación, usaremos el "intermediario de contraseñas" integrado de Laravel (a través de la fachada `Password`) para enviar un enlace de restablecimiento de contraseña al usuario. El intermediario de contraseñas se encargará de recuperar al usuario mediante el campo indicado (en este caso, la dirección de correo electrónico) y de enviarle un enlace de restablecimiento de contraseña a través del [sistema de notificaciones](/docs/{{version}}/notifications) integrado de Laravel.

El método `sendResetLink` devuelve un slug de "estado". Este estado puede traducirse usando las funciones auxiliares de [localización](/docs/{{version}}/localization) de Laravel para mostrar un mensaje comprensible para el usuario sobre el estado de su solicitud. La traducción del estado de restablecimiento de contraseña la determina el archivo de idioma `lang/{lang}/passwords.php` de tu aplicación. Dentro del archivo de idioma `passwords` se encuentra una entrada para cada valor posible del slug de estado.

> [!NOTE]
> De forma predeterminada, el esqueleto de aplicación de Laravel no incluye el directorio `lang`. Si deseas personalizar los archivos de idioma de Laravel, puedes publicarlos mediante el comando Artisan `lang:publish`.

Puede que te preguntes cómo sabe Laravel cómo recuperar el registro del usuario desde la base de datos de tu aplicación al llamar al método `sendResetLink` de la fachada `Password`. El password broker de Laravel utiliza los "proveedores de usuario" de tu sistema de autenticación para recuperar registros de la base de datos. El proveedor de usuario que usa el password broker está configurado en el arreglo de configuración `passwords` de tu archivo de configuración `config/auth.php`. Para obtener más información sobre cómo escribir proveedores de usuario personalizados, consulta la [documentación de autenticación](/docs/{{version}}/authentication#adding-custom-user-providers).

> [!NOTE]
> Al implementar manualmente los restablecimientos de contraseña, debes definir tú mismo el contenido de las vistas y las rutas. Si deseas una estructura que incluya toda la lógica necesaria de autenticación y verificación, consulta los [kits iniciales de aplicación de Laravel](/docs/{{version}}/starter-kits).

<a name="resetting-the-password"></a>
### Restablecimiento de la contraseña

<a name="the-password-reset-form"></a>
#### El formulario de restablecimiento de contraseña

A continuación, definiremos las rutas necesarias para restablecer efectivamente la contraseña una vez que el usuario haga clic en el enlace de restablecimiento de contraseña que se le ha enviado por correo electrónico y proporcione una contraseña nueva. Primero, definamos la ruta que mostrará el formulario de restablecimiento de contraseña que se muestra cuando el usuario hace clic en el enlace de restablecimiento de contraseña. Esta ruta recibirá un parámetro `token` que utilizaremos más adelante para verificar la solicitud de restablecimiento de contraseña:

```php
Route::get('/reset-password/{token}', function (string $token) {
    return view('auth.reset-password', ['token' => $token]);
})->middleware('guest')->name('password.reset');
```

La vista que devuelve esta ruta debe mostrar un formulario que contenga un campo `email`, un campo `password`, un campo `password_confirmation` y un campo oculto `token`, que debe contener el valor del token secreto `$token` recibido por nuestra ruta.

<a name="password-reset-handling-the-form-submission"></a>
#### Gestión del envío del formulario

Por supuesto, necesitamos definir una ruta para gestionar efectivamente el envío del formulario de restablecimiento de contraseña. Esta ruta será responsable de validar la solicitud entrante y actualizar la contraseña del usuario en la base de datos:

```php
use App\Models\User;
use Illuminate\Auth\Events\PasswordReset;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Password;
use Illuminate\Support\Str;

Route::post('/reset-password', function (Request $request) {
    $request->validate([
        'token' => 'required',
        'email' => 'required|email',
        'password' => 'required|min:8|confirmed',
    ]);

    $status = Password::reset(
        $request->only('email', 'password', 'password_confirmation', 'token'),
        function (User $user, string $password) {
            $user->forceFill([
                'password' => Hash::make($password)
            ])->setRememberToken(Str::random(60));

            $user->save();

            event(new PasswordReset($user));
        }
    );

    return $status === Password::PasswordReset
        ? redirect()->route('login')->with('status', __($status))
        : back()->withErrors(['email' => [__($status)]]);
})->middleware('guest')->name('password.update');
```

Antes de continuar, examinemos esta ruta con más detalle. Primero, se validan los atributos `token`, `email` y `password` de la solicitud. A continuación, usaremos el "password broker" integrado de Laravel (a través de la fachada `Password`) para validar las credenciales de la solicitud de restablecimiento de contraseña.

Si el token, la dirección de correo electrónico y la contraseña entregados al password broker son válidos, se invocará el closure pasado al método `reset`. Dentro de este closure, que recibe la instancia del usuario y la contraseña en texto plano proporcionada al formulario de restablecimiento de contraseña, podemos actualizar la contraseña del usuario en la base de datos.

El método `reset` devuelve un slug de "estado". Este estado puede traducirse usando los helpers de [localización](/docs/{{version}}/localization) de Laravel para mostrar un mensaje comprensible para el usuario sobre el estado de su solicitud. La traducción del estado de restablecimiento de contraseña la determina el archivo de idioma `lang/{lang}/passwords.php` de tu aplicación. Dentro del archivo de idioma `passwords` se encuentra una entrada para cada valor posible del slug de estado. Si tu aplicación no contiene un directorio `lang`, puedes crearlo usando el comando Artisan `lang:publish`.

Antes de continuar, puede que te preguntes cómo sabe Laravel cómo recuperar el registro del usuario desde la base de datos de tu aplicación al llamar al método `reset` de la fachada `Password`. El password broker de Laravel utiliza los "proveedores de usuario" de tu sistema de autenticación para recuperar registros de la base de datos. El proveedor de usuario que usa el password broker está configurado en el arreglo de configuración `passwords` de tu archivo de configuración `config/auth.php`. Para obtener más información sobre cómo escribir proveedores de usuario personalizados, consulta la [documentación de autenticación](/docs/{{version}}/authentication#adding-custom-user-providers).

<a name="deleting-expired-tokens"></a>
## Eliminación de tokens caducados

Si estás usando el controlador `database`, los tokens de restablecimiento de contraseña caducados seguirán presentes en tu base de datos. Sin embargo, puedes eliminar fácilmente estos registros usando el comando Artisan `auth:clear-resets`:

```shell
php artisan auth:clear-resets
```

Si deseas automatizar este proceso, considera agregar el comando al [planificador](/docs/{{version}}/scheduling) de tu aplicación:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('auth:clear-resets')->everyFifteenMinutes();
```

<a name="password-customization"></a>
## Personalización

<a name="reset-link-customization"></a>
#### Personalización del enlace de restablecimiento

Puedes personalizar la URL del enlace de restablecimiento de contraseña usando el método `createUrlUsing` proporcionado por la clase de notificación `ResetPassword`. Este método acepta un closure que recibe la instancia del usuario que está recibiendo la notificación, así como el token del enlace de restablecimiento de contraseña. Normalmente, debes llamar a este método desde el método `boot` de `AppServiceProvider` de tu aplicación:

```php
use App\Models\User;
use Illuminate\Auth\Notifications\ResetPassword;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    ResetPassword::createUrlUsing(function (User $user, string $token) {
        return 'https://example.com/reset-password?token='.$token;
    });
}
```

<a name="reset-email-customization"></a>
#### Personalización del correo electrónico de restablecimiento

Puedes modificar fácilmente la clase de notificación utilizada para enviar el enlace de restablecimiento de contraseña al usuario. Para empezar, sobrescribe el método `sendPasswordResetNotification` en tu modelo `App\Models\User`. Dentro de este método, puedes enviar la notificación usando cualquier [clase de notificación](/docs/{{version}}/notifications) de tu propia creación. El `$token` de restablecimiento de contraseña es el primer argumento que recibe el método. Puedes usar este `$token` para construir la URL de restablecimiento de contraseña que prefieras y enviar tu notificación al usuario:

```php
use App\Notifications\ResetPasswordNotification;

/**
 * Send a password reset notification to the user.
 *
 * @param  string  $token
 */
public function sendPasswordResetNotification($token): void
{
    $url = 'https://example.com/reset-password?token='.$token;

    $this->notify(new ResetPasswordNotification($url));
}
```
