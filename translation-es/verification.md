# Verificación de correo electrónico

- [Introducción](#introduction)
    - [Preparación del modelo](#model-preparation)
    - [Preparación de la base de datos](#database-preparation)
- [Enrutamiento](#verification-routing)
    - [El aviso de verificación de correo electrónico](#the-email-verification-notice)
    - [El manejador de verificación de correo electrónico](#the-email-verification-handler)
    - [Reenvío del correo electrónico de verificación](#resending-the-verification-email)
    - [Protección de rutas](#protecting-routes)
- [Personalización](#customization)
- [Eventos](#events)

<a name="introduction"></a>
## Introducción

Muchas aplicaciones web exigen que los usuarios verifiquen sus direcciones de correo electrónico antes de usar la aplicación. En lugar de obligarte a reimplementar esta funcionalidad manualmente para cada aplicación que crees, Laravel ofrece servicios integrados prácticos para enviar y verificar las solicitudes de verificación de correo electrónico.

> [!NOTE]
> ¿Quieres empezar rápidamente? Instala uno de los [kits iniciales de aplicaciones de Laravel](/docs/{{version}}/starter-kits) en una aplicación de Laravel nueva. Los kits iniciales se encargarán de generar todo tu sistema de autenticación, incluido el soporte para la verificación de correo electrónico.

<a name="model-preparation"></a>
### Preparación del modelo

Antes de empezar, verifica que tu modelo `App\Models\User` implementa el contrato `Illuminate\Contracts\Auth\MustVerifyEmail`:

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Auth\MustVerifyEmail;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable implements MustVerifyEmail
{
    use Notifiable;

    // ...
}
```

Una vez que esta interfaz se haya añadido a tu modelo, los usuarios recién registrados recibirán automáticamente un correo electrónico con un enlace de verificación de correo electrónico. Esto sucede de forma transparente porque Laravel registra automáticamente el `Illuminate\Auth\Listeners\SendEmailVerificationNotification` [listener](/docs/{{version}}/events) para el evento `Illuminate\Auth\Events\Registered`.

Si estás implementando manualmente el registro dentro de tu aplicación en lugar de usar [un kit inicial](/docs/{{version}}/starter-kits), debes asegurarte de enviar el evento `Illuminate\Auth\Events\Registered` después de que el registro de un usuario se complete correctamente:

```php
use Illuminate\Auth\Events\Registered;

event(new Registered($user));
```

<a name="database-preparation"></a>
### Preparación de la base de datos

A continuación, tu tabla `users` debe contener una columna `email_verified_at` para almacenar la fecha y hora en que se verificó la dirección de correo electrónico del usuario. Normalmente, esta columna se incluye en la migración de base de datos predeterminada de Laravel `0001_01_01_000000_create_users_table.php`.

<a name="verification-routing"></a>
## Enrutamiento

Para implementar correctamente la verificación de correo electrónico, deberán definirse tres rutas. Primero, será necesaria una ruta para mostrar al usuario un aviso de que debe hacer clic en el enlace de verificación de correo electrónico contenido en el correo electrónico de verificación que Laravel le envió después del registro.

En segundo lugar, será necesaria una ruta para gestionar las solicitudes generadas cuando el usuario haga clic en el enlace de verificación de correo electrónico del correo electrónico.

En tercer lugar, será necesaria una ruta para reenviar un enlace de verificación si el usuario pierde accidentalmente el primer enlace de verificación.

<a name="the-email-verification-notice"></a>
### El aviso de verificación de correo electrónico

Como se mencionó anteriormente, debe definirse una ruta que devuelva una vista que indique al usuario que haga clic en el enlace de verificación de correo electrónico que Laravel le envió tras el registro. Esta vista se mostrará a los usuarios cuando intenten acceder a otras partes de la aplicación sin haber verificado antes su dirección de correo electrónico. Recuerda que el enlace se envía automáticamente al usuario por correo electrónico siempre que tu modelo `App\Models\User` implemente la interfaz `MustVerifyEmail`:

```php
Route::get('/email/verify', function () {
    return view('auth.verify-email');
})->middleware('auth')->name('verification.notice');
```

La ruta que devuelve el aviso de verificación de correo electrónico debe denominarse `verification.notice`. Es importante que a la ruta se le asigne exactamente ese nombre, ya que el middleware `verified` [incluido en Laravel](#protecting-routes) redirigirá automáticamente a este nombre de ruta si un usuario no ha verificado su dirección de correo electrónico.

> [!NOTE]
> Cuando implementes manualmente la verificación de correo electrónico, deberás definir tú mismo el contenido de la vista del aviso de verificación. Si deseas un andamiaje que incluya todas las vistas necesarias de autenticación y verificación, consulta los [kits iniciales de aplicaciones de Laravel](/docs/{{version}}/starter-kits).

<a name="the-email-verification-handler"></a>
### El manejador de verificación de correo electrónico

A continuación, necesitamos definir una ruta que gestione las solicitudes generadas cuando el usuario haga clic en el enlace de verificación de correo electrónico que se le envió. Esta ruta debe denominarse `verification.verify` y tener asignados los middlewares `auth` y `signed`:

```php
use Illuminate\Foundation\Auth\EmailVerificationRequest;

Route::get('/email/verify/{id}/{hash}', function (EmailVerificationRequest $request) {
    $request->fulfill();

    return redirect('/home');
})->middleware(['auth', 'signed'])->name('verification.verify');
```

Antes de continuar, examinemos esta ruta más de cerca. Primero, notarás que estamos usando un tipo de solicitud `EmailVerificationRequest` en lugar de la instancia típica de `Illuminate\Http\Request`. `EmailVerificationRequest` es una [solicitud de formulario](/docs/{{version}}/validation#form-request-validation) incluida en Laravel. Esta solicitud se encargará automáticamente de validar los parámetros `id` y `hash` de la solicitud.

A continuación, podemos proceder directamente a llamar al método `fulfill` en la solicitud. Este método llamará al método `markEmailAsVerified` en el usuario autenticado y enviará el evento `Illuminate\Auth\Events\Verified`. El método `markEmailAsVerified` está disponible para el modelo predeterminado `App\Models\User` a través de la clase base `Illuminate\Foundation\Auth\User`. Una vez verificada la dirección de correo electrónico del usuario, puedes redirigirlo a donde desees.

<a name="resending-the-verification-email"></a>
### Reenvío del correo electrónico de verificación

A veces un usuario puede extraviar o eliminar accidentalmente el correo electrónico de verificación de la dirección de correo electrónico. Para facilitar esto, es posible que desees definir una ruta que permita al usuario solicitar que se reenvíe el correo electrónico de verificación. Luego puedes hacer una solicitud a esta ruta colocando un botón simple de envío de formulario dentro de tu [vista de aviso de verificación](#the-email-verification-notice):

```php
use Illuminate\Http\Request;

Route::post('/email/verification-notification', function (Request $request) {
    $request->user()->sendEmailVerificationNotification();

    return back()->with('message', 'Verification link sent!');
})->middleware(['auth', 'throttle:6,1'])->name('verification.send');
```

<a name="protecting-routes"></a>
### Protección de rutas

El [middleware de ruta](/docs/{{version}}/middleware) puede utilizarse para permitir que solo los usuarios verificados accedan a una ruta determinada. Laravel incluye un `verified` [alias de middleware](/docs/{{version}}/middleware#middleware-aliases), que es un alias de la clase de middleware `Illuminate\Auth\Middleware\EnsureEmailIsVerified`. Como este alias ya lo registra Laravel automáticamente, todo lo que necesitas hacer es adjuntar el middleware `verified` a la definición de una ruta. Normalmente, este middleware se combina con el middleware `auth`:

```php
Route::get('/profile', function () {
    // Only verified users may access this route...
})->middleware(['auth', 'verified']);
```

Si un usuario no verificado intenta acceder a una ruta a la que se le haya asignado este middleware, será redirigido automáticamente a la `verification.notice` [ruta con nombre](/docs/{{version}}/routing#named-routes).

<a name="customization"></a>
## Personalización

<a name="verification-email-customization"></a>
#### Personalización del correo electrónico de verificación

Aunque la notificación predeterminada de verificación de correo electrónico debería satisfacer los requisitos de la mayoría de las aplicaciones, Laravel te permite personalizar cómo se construye el mensaje de correo electrónico de verificación.

Para empezar, pasa un closure al método `toMailUsing` proporcionado por la notificación `Illuminate\Auth\Notifications\VerifyEmail`. El closure recibirá la instancia del modelo notificable que está recibiendo la notificación, así como la URL firmada de verificación de correo electrónico que el usuario debe visitar para verificar su dirección de correo electrónico. El closure debe devolver una instancia de `Illuminate\Notifications\Messages\MailMessage`. Normalmente, debes llamar al método `toMailUsing` desde el método `boot` de la clase `AppServiceProvider` de tu aplicación:

```php
use Illuminate\Auth\Notifications\VerifyEmail;
use Illuminate\Notifications\Messages\MailMessage;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    // ...

    VerifyEmail::toMailUsing(function (object $notifiable, string $url) {
        return (new MailMessage)
            ->subject('Verify Email Address')
            ->line('Click the button below to verify your email address.')
            ->action('Verify Email Address', $url);
    });
}
```

> [!NOTE]
> Para obtener más información sobre las notificaciones de correo electrónico, consulta la [documentación de notificaciones de correo](/docs/{{version}}/notifications#mail-notifications).

<a name="events"></a>
## Eventos

Cuando utilizas los [kits iniciales de aplicaciones de Laravel](/docs/{{version}}/starter-kits), Laravel envía el `Illuminate\Auth\Events\Verified` [evento](/docs/{{version}}/events) durante el proceso de verificación de correo electrónico. Si manejas manualmente la verificación de correo electrónico para tu aplicación, es posible que desees enviar manualmente estos eventos una vez completada la verificación.
