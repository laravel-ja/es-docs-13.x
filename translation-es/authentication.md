# Autenticación

- [Introducción](#introduction)
    - [Kits de inicio](#starter-kits)
    - [Consideraciones sobre la base de datos](#introduction-database-considerations)
    - [Resumen del ecosistema](#ecosystem-overview)
- [Guía rápida de autenticación](#authentication-quickstart)
    - [Instalar un kit de inicio](#install-a-starter-kit)
    - [Obtener el usuario autenticado](#retrieving-the-authenticated-user)
    - [Proteger rutas](#protecting-routes)
    - [Limitación de intentos de inicio de sesión](#login-throttling)
- [Autenticar usuarios manualmente](#authenticating-users)
    - [Recordar usuarios](#remembering-users)
    - [Otros métodos de autenticación](#other-authentication-methods)
- [Autenticación HTTP básica](#http-basic-authentication)
    - [Autenticación HTTP básica sin estado](#stateless-http-basic-authentication)
- [Cerrar sesión](#logging-out)
    - [Invalidar sesiones en otros dispositivos](#invalidating-sessions-on-other-devices)
- [Confirmación de la contraseña](#password-confirmation)
    - [Configuración](#password-confirmation-configuration)
    - [Enrutamiento](#password-confirmation-routing)
    - [Proteger rutas](#password-confirmation-protecting-routes)
- [Añadir guards personalizados](#adding-custom-guards)
    - [Guards de solicitud por cierre](#closure-request-guards)
- [Añadir proveedores de usuario personalizados](#adding-custom-user-providers)
    - [El contrato del proveedor de usuario](#the-user-provider-contract)
    - [El contrato Authenticatable](#the-authenticatable-contract)
- [Recálculo automático del hash de la contraseña](#automatic-password-rehashing)
- [Autenticación social](/docs/{{version}}/socialite)
- [Eventos](#events)

<a name="introduction"></a>
## Introducción

Muchas aplicaciones web ofrecen a sus usuarios una forma de autenticarse en la aplicación e «iniciar sesión». Implementar esta funcionalidad en aplicaciones web puede ser una tarea compleja y potencialmente arriesgada. Por este motivo, Laravel procura ofrecerle las herramientas necesarias para implementar la autenticación de forma rápida, segura y sencilla.

En esencia, las funcionalidades de autenticación de Laravel se componen de «guards» y «proveedores». Los guards definen cómo se autentica a los usuarios en cada solicitud. Por ejemplo, Laravel incluye un guard `session`, que mantiene el estado mediante el almacenamiento de sesión y las cookies.

Los proveedores definen cómo se obtienen los usuarios de su almacenamiento persistente. Laravel incluye soporte para obtener usuarios mediante [Eloquent](/docs/{{version}}/eloquent) y el constructor de consultas de la base de datos. Sin embargo, puede definir proveedores adicionales según las necesidades de su aplicación.

El archivo de configuración de autenticación de su aplicación se encuentra en `config/auth.php`. Este archivo contiene varias opciones bien documentadas para ajustar el comportamiento de los servicios de autenticación de Laravel.

> [!NOTE]
> Los guards y los proveedores no deben confundirse con los «roles» y los «permisos». Para obtener más información sobre cómo autorizar las acciones de los usuarios mediante permisos, consulte la documentación sobre [autorización](/docs/{{version}}/authorization).

<a name="starter-kits"></a>
### Kits de inicio

¿Desea empezar rápidamente? Instale un [kit de inicio de aplicaciones de Laravel](/docs/{{version}}/starter-kits) en una aplicación de Laravel nueva. Después de migrar su base de datos, navegue con su navegador hasta `/register` o cualquier otra URL asignada a su aplicación. ¡Los kits de inicio se encargarán de generar todo su sistema de autenticación!

**Aunque decida no utilizar un kit de inicio en su aplicación final de Laravel, instalar un [kit de inicio](/docs/{{version}}/starter-kits) puede ser una excelente oportunidad para aprender a implementar todas las funcionalidades de autenticación de Laravel en un proyecto real de Laravel.** Dado que los kits de inicio de Laravel contienen por usted los controladores, las rutas y las vistas de autenticación, puede examinar el código de estos archivos para aprender cómo pueden implementarse las funcionalidades de autenticación de Laravel.

<a name="introduction-database-considerations"></a>
### Consideraciones sobre la base de datos

De forma predeterminada, Laravel incluye un modelo [Eloquent](/docs/{{version}}/eloquent) `App\Models\User` en su directorio `app/Models`. Este modelo puede utilizarse con el mecanismo de autenticación Eloquent predeterminado.

Si su aplicación no utiliza Eloquent, puede usar el proveedor de autenticación `database`, que utiliza el constructor de consultas de Laravel. Si su aplicación utiliza MongoDB, consulte la [documentación oficial de autenticación de usuarios de Laravel de MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/user-authentication/).

Al crear el esquema de la base de datos para el modelo `App\Models\User`, asegúrese de que la columna de contraseña tenga al menos 60 caracteres de longitud. Por supuesto, la migración de la tabla `users` incluida en las nuevas aplicaciones de Laravel ya crea una columna que supera esta longitud.

Además, debe verificar que su tabla `users` (o equivalente) contenga una columna `remember_token` de cadena y anulable, de 100 caracteres. Esta columna se utilizará para almacenar un token para los usuarios que seleccionen la opción «recordarme» al iniciar sesión en su aplicación. Una vez más, la migración predeterminada de la tabla `users` incluida en las nuevas aplicaciones de Laravel ya contiene esta columna.

<a name="ecosystem-overview"></a>
### Resumen del ecosistema

Laravel ofrece varios paquetes relacionados con la autenticación. Antes de continuar, revisaremos el ecosistema general de autenticación en Laravel y discutiremos el propósito previsto de cada paquete.

Primero, considere cómo funciona la autenticación. Al usar un navegador web, un usuario proporcionará su nombre de usuario y su contraseña a través de un formulario de inicio de sesión. Si estas credenciales son correctas, la aplicación almacenará información sobre el usuario autenticado en la [sesión](/docs/{{version}}/session) del usuario. Una cookie emitida al navegador contiene el ID de sesión para que las solicitudes posteriores a la aplicación puedan asociar al usuario con la sesión correcta. Una vez recibida la cookie de sesión, la aplicación recuperará los datos de la sesión a partir del ID de sesión, observará que la información de autenticación se ha almacenado en la sesión y considerará al usuario como «autenticado».

Cuando un servicio remoto necesita autenticarse para acceder a una API, normalmente no se utilizan cookies para la autenticación porque no hay navegador web. En su lugar, el servicio remoto envía un token de API a la API en cada solicitud. La aplicación puede validar el token entrante frente a una tabla de tokens de API válidos y «autenticar» la solicitud como realizada por el usuario asociado a ese token de API.

<a name="laravels-built-in-browser-authentication-services"></a>
#### Servicios de autenticación de navegador integrados de Laravel

Laravel incluye servicios integrados de autenticación y de sesión, a los que normalmente se accede mediante las fachadas `Auth` y `Session`. Estas funcionalidades proporcionan autenticación basada en cookies para las solicitudes iniciadas desde navegadores web. Proporcionan métodos que le permiten verificar las credenciales de un usuario y autenticar al usuario. Además, estos servicios almacenarán automáticamente los datos de autenticación adecuados en la sesión del usuario y emitirán la cookie de sesión del usuario. En esta documentación se explica cómo utilizar estos servicios.

**Kits de inicio de aplicaciones**

Como se ha comentado en esta documentación, puede interactuar manualmente con estos servicios de autenticación para crear la capa de autenticación propia de su aplicación. Sin embargo, para ayudarle a empezar más rápidamente, hemos publicado [kits de inicio gratuitos](/docs/{{version}}/starter-kits) que proporcionan un andamiaje robusto y moderno de toda la capa de autenticación.

<a name="laravels-api-authentication-services"></a>
#### Servicios de autenticación de API de Laravel

Laravel proporciona dos paquetes opcionales para ayudarle a gestionar los tokens de API y autenticar las solicitudes realizadas con tokens de API: [Passport](/docs/{{version}}/passport) y [Sanctum](/docs/{{version}}/sanctum). Tenga en cuenta que estas bibliotecas y las bibliotecas integradas de autenticación basada en cookies de Laravel no son mutuamente excluyentes. Estas bibliotecas se centran principalmente en la autenticación mediante tokens de API, mientras que los servicios integrados de autenticación se centran en la autenticación de navegador basada en cookies. Muchas aplicaciones utilizarán tanto los servicios integrados de autenticación basada en cookies de Laravel como uno de los paquetes de autenticación de API de Laravel.

**Passport**

Passport es un proveedor de autenticación OAuth2, que ofrece diversos «tipos de concesión» de OAuth2 que le permiten emitir distintos tipos de tokens. En general, se trata de un paquete robusto y complejo para la autenticación de API. Sin embargo, la mayoría de las aplicaciones no requieren las complejas funcionalidades que ofrece la especificación de OAuth2, que pueden resultar confusas tanto para los usuarios como para los desarrolladores. Además, históricamente los desarrolladores se han confundido sobre cómo autenticar aplicaciones SPA o aplicaciones móviles utilizando proveedores de autenticación OAuth2 como Passport.

**Sanctum**

En respuesta a la complejidad de OAuth2 y a la confusión de los desarrolladores, nos propusimos crear un paquete de autenticación más sencillo y optimizado que pudiera gestionar tanto las solicitudes web de primera parte procedentes de un navegador web como las solicitudes de API mediante tokens. Este objetivo se logró con la publicación de [Laravel Sanctum](/docs/{{version}}/sanctum), que debe considerarse el paquete de autenticación preferido y recomendado para las aplicaciones que ofrecerán una interfaz web de primera parte además de una API, o que funcionarán con una aplicación de página única (SPA) que exista por separado de la aplicación de Laravel del backend, o para las aplicaciones que ofrecen un cliente móvil.

Laravel Sanctum es un paquete híbrido de autenticación web/API que puede gestionar todo el proceso de autenticación de su aplicación. Esto es posible porque, cuando las aplicaciones basadas en Sanctum reciben una solicitud, Sanctum determinará primero si la solicitud incluye una cookie de sesión que haga referencia a una sesión autenticada. Sanctum lo logra llamando a los servicios integrados de autenticación de Laravel que comentamos anteriormente. Si la solicitud no se está autenticando mediante una cookie de sesión, Sanctum inspeccionará la solicitud en busca de un token de API. Si hay un token de API presente, Sanctum autenticará la solicitud utilizando ese token. Para obtener más información sobre este proceso, consulte la documentación de Sanctum sobre [«cómo funciona»](/docs/{{version}}/sanctum#how-it-works).

<a name="summary-choosing-your-stack"></a>
#### Resumen y elección de su stack

En resumen, si su aplicación se utilizará mediante un navegador y está creando una aplicación monolítica de Laravel, su aplicación utilizará los servicios integrados de autenticación de Laravel.

A continuación, si su aplicación ofrece una API que será consumida por terceros, deberá elegir entre [Passport](/docs/{{version}}/passport) o [Sanctum](/docs/{{version}}/sanctum) para proporcionar la autenticación mediante tokens de API a su aplicación. En general, debe preferirse Sanctum cuando sea posible, ya que es una solución sencilla y completa para la autenticación de API, la autenticación de SPA y la autenticación móvil, incluido el soporte para «ámbitos» o «habilidades».

Si está creando una aplicación de página única (SPA) que funcionará con un backend de Laravel, debe utilizar [Laravel Sanctum](/docs/{{version}}/sanctum). Al utilizar Sanctum, deberá [implementar manualmente sus propias rutas de autenticación del backend](#authenticating-users) o utilizar [Laravel Fortify](/docs/{{version}}/fortify) como servicio de backend de autenticación sin interfaz (headless) que proporciona rutas y controladores para funcionalidades como el registro, el restablecimiento de la contraseña, la verificación del correo electrónico y mucho más.

Passport puede elegirse cuando su aplicación necesita absolutamente todas las funcionalidades proporcionadas por la especificación de OAuth2. Además, si está creando un [servidor MCP](/docs/{{version}}/mcp) al que accederán clientes de IA, debe utilizar Passport, ya que los clientes MCP suelen esperar [autenticarse mediante OAuth](/docs/{{version}}/mcp#oauth).

Y, si desea empezar rápidamente, nos complace recomendar [nuestros kits de inicio de aplicaciones](/docs/{{version}}/starter-kits) como una forma rápida de iniciar una nueva aplicación de Laravel que ya utiliza nuestro stack de autenticación preferido, los servicios integrados de autenticación de Laravel.

<a name="authentication-quickstart"></a>
## Guía rápida de autenticación

> [!NOTE]
> Esta parte de la documentación trata sobre la autenticación de usuarios mediante los [kits de inicio de aplicaciones de Laravel](/docs/{{version}}/starter-kits), que incluyen andamiaje de interfaz de usuario para ayudarle a empezar rápidamente. Si desea integrarse directamente con los sistemas de autenticación de Laravel, consulte la documentación sobre la [autenticación manual de usuarios](#authenticating-users).

<a name="install-a-starter-kit"></a>
### Instalar un kit de inicio

Primero, debe [instalar un kit de inicio de aplicaciones de Laravel](/docs/{{version}}/starter-kits). Nuestros kits de inicio ofrecen puntos de partida con un diseño cuidado para incorporar la autenticación a su nueva aplicación de Laravel.

<a name="retrieving-the-authenticated-user"></a>
### Obtener el usuario autenticado

Después de crear una aplicación a partir de un kit de inicio y permitir que los usuarios se registren y se autentiquen en su aplicación, a menudo necesitará interactuar con el usuario autenticado actualmente. Al gestionar una solicitud entrante, puede acceder al usuario autenticado mediante el método `user` de la fachada `Auth`:

```php
use Illuminate\Support\Facades\Auth;

// Retrieve the currently authenticated user...
$user = Auth::user();

// Retrieve the currently authenticated user's ID...
$id = Auth::id();
```

Como alternativa, una vez que un usuario se ha autenticado, puede acceder al usuario autenticado mediante una instancia de `Illuminate\Http\Request`. Recuerde que las clases con tipos definidos se inyectarán automáticamente en los métodos de su controlador. Al definir el tipo del objeto `Illuminate\Http\Request`, puede obtener un acceso cómodo al usuario autenticado desde cualquier método de controlador de su aplicación mediante el método `user` de la solicitud:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class FlightController extends Controller
{
    /**
     * Update the flight information for an existing flight.
     */
    public function update(Request $request): RedirectResponse
    {
        $user = $request->user();

        // ...

        return redirect('/flights');
    }
}
```

<a name="determining-if-the-current-user-is-authenticated"></a>
#### Determinar si el usuario actual está autenticado

Para determinar si el usuario que realiza la solicitud HTTP entrante está autenticado, puede utilizar el método `check` de la fachada `Auth`. Este método devolverá `true` si el usuario está autenticado:

```php
use Illuminate\Support\Facades\Auth;

if (Auth::check()) {
    // The user is logged in...
}
```

> [!NOTE]
> Aunque es posible determinar si un usuario está autenticado utilizando el método `check`, normalmente utilizará un middleware para verificar que el usuario está autenticado antes de permitirle el acceso a determinadas rutas o controladores. Para obtener más información sobre esto, consulte la documentación sobre [proteger rutas](/docs/{{version}}/authentication#protecting-routes).

<a name="protecting-routes"></a>
### Proteger rutas

El [middleware de rutas](/docs/{{version}}/middleware) puede utilizarse para permitir que solo los usuarios autenticados accedan a una ruta determinada. Laravel incluye un middleware `auth`, que es un [alias de middleware](/docs/{{version}}/middleware#middleware-aliases) de la clase `Illuminate\Auth\Middleware\Authenticate`. Dado que Laravel ya asigna un alias interno a este middleware, todo lo que necesita hacer es adjuntar el middleware a una definición de ruta:

```php
Route::get('/flights', function () {
    // Only authenticated users may access this route...
})->middleware('auth');
```

<a name="redirecting-unauthenticated-users"></a>
#### Redirigir a usuarios no autenticados

Cuando el middleware `auth` detecta un usuario no autenticado, redirigirá al usuario a la [ruta con nombre](/docs/{{version}}/routing#named-routes) `login`. Puede modificar este comportamiento utilizando el método `redirectGuestsTo` dentro del archivo `bootstrap/app.php` de su aplicación:

```php
use Illuminate\Http\Request;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->redirectGuestsTo('/login');

    // Using a closure...
    $middleware->redirectGuestsTo(fn (Request $request) => route('login'));
})
```

<a name="redirecting-authenticated-users"></a>
#### Redirigir a usuarios autenticados

Cuando el middleware `guest` detecta un usuario autenticado, redirigirá al usuario a la ruta con nombre `dashboard` o `home`. Puede modificar este comportamiento utilizando el método `redirectUsersTo` dentro del archivo `bootstrap/app.php` de su aplicación:

```php
use Illuminate\Http\Request;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->redirectUsersTo('/panel');

    // Using a closure...
    $middleware->redirectUsersTo(fn (Request $request) => route('panel'));
})
```

<a name="specifying-a-guard"></a>
#### Especificar un guard

Al adjuntar el middleware `auth` a una ruta, también puede especificar qué «guard» debe utilizarse para autenticar al usuario. El guard especificado debe corresponder a una de las claves del arreglo `guards` de su archivo de configuración `auth.php`:

```php
Route::get('/flights', function () {
    // Only authenticated users may access this route...
})->middleware('auth:admin');
```

<a name="login-throttling"></a>
### Limitación de intentos de inicio de sesión

Si utiliza uno de nuestros [kits de inicio de aplicaciones](/docs/{{version}}/starter-kits), la limitación de velocidad se aplicará automáticamente a los intentos de inicio de sesión. De forma predeterminada, el usuario no podrá iniciar sesión durante un minuto si no proporciona las credenciales correctas tras varios intentos. La limitación es específica del nombre de usuario / dirección de correo electrónico del usuario y de su dirección IP.

> [!NOTE]
> Si desea aplicar limitación de velocidad a otras rutas de su aplicación, consulte la [documentación sobre limitación de velocidad](/docs/{{version}}/routing#rate-limiting).

<a name="authenticating-users"></a>
## Autenticar usuarios manualmente

No está obligado a utilizar el andamiaje de autenticación incluido con los [kits de inicio de aplicaciones](/docs/{{version}}/starter-kits) de Laravel. Si decide no utilizar este andamiaje, deberá gestionar la autenticación de usuarios utilizando directamente las clases de autenticación de Laravel. ¡No se preocupe, es muy sencillo!

Accederemos a los servicios de autenticación de Laravel mediante la [fachada](/docs/{{version}}/facades) `Auth`, por lo que deberemos asegurarnos de importar la fachada `Auth` en la parte superior de la clase. A continuación, veamos el método `attempt`. El método `attempt` se utiliza normalmente para gestionar los intentos de autenticación procedentes del formulario de «inicio de sesión» de su aplicación. Si la autenticación se realiza correctamente, debe regenerar la [sesión](/docs/{{version}}/session) del usuario para evitar la [fijación de sesión](https://en.wikipedia.org/wiki/Session_fixation):

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Auth;

class LoginController extends Controller
{
    /**
     * Handle an authentication attempt.
     */
    public function authenticate(Request $request): RedirectResponse
    {
        $credentials = $request->validate([
            'email' => ['required', 'email'],
            'password' => ['required'],
        ]);

        if (Auth::attempt($credentials)) {
            $request->session()->regenerate();

            return redirect()->intended('dashboard');
        }

        return back()->withErrors([
            'email' => 'The provided credentials do not match our records.',
        ])->onlyInput('email');
    }
}
```

El método `attempt` acepta un arreglo de pares clave / valor como primer argumento. Los valores del arreglo se utilizarán para buscar al usuario en su tabla de la base de datos. Por lo tanto, en el ejemplo anterior, el usuario se obtendrá mediante el valor de la columna `email`. Si se encuentra al usuario, la contraseña hasheada almacenada en la base de datos se comparará con el valor de `password` pasado al método mediante el arreglo. No debe hashear el valor de `password` de la solicitud entrante, ya que el framework hasheará automáticamente el valor antes de compararlo con la contraseña hasheada de la base de datos. Se iniciará una sesión autenticada para el usuario si las dos contraseñas hasheadas coinciden.

Recuerde que los servicios de autenticación de Laravel obtendrán usuarios de su base de datos según la configuración de «proveedor» del guard de autenticación. En el archivo de configuración predeterminado `config/auth.php`, se especifica el proveedor de usuario Eloquent y se le indica que utilice el modelo `App\Models\User` al obtener usuarios. Puede cambiar estos valores dentro de su archivo de configuración según las necesidades de su aplicación.

El método `attempt` devolverá `true` si la autenticación se realizó correctamente. En caso contrario, devolverá `false`.

El método `intended` proporcionado por el redireccionador de Laravel redirigirá al usuario a la URL que intentaba acceder antes de que el middleware de autenticación lo interceptara. Puede proporcionarse una URI de respaldo a este método en caso de que el destino previsto no esté disponible.

<a name="specifying-additional-conditions"></a>
#### Especificar condiciones adicionales

Si lo desea, también puede añadir condiciones de consulta adicionales a la consulta de autenticación además del correo electrónico y la contraseña del usuario. Para lograrlo, podemos simplemente añadir las condiciones de consulta al arreglo pasado al método `attempt`. Por ejemplo, podemos verificar que el usuario esté marcado como «activo»:

```php
if (Auth::attempt(['email' => $email, 'password' => $password, 'active' => 1])) {
    // Authentication was successful...
}
```

Para condiciones de consulta complejas, puede proporcionar un cierre en su arreglo de credenciales. Este cierre se invocará con la instancia de consulta, lo que le permite personalizar la consulta según las necesidades de su aplicación:

```php
use Illuminate\Database\Eloquent\Builder;

if (Auth::attempt([
    'email' => $email,
    'password' => $password,
    fn (Builder $query) => $query->has('activeSubscription'),
])) {
    // Authentication was successful...
}
```

> [!NOTE]
> En estos ejemplos, `email` no es una opción obligatoria, solo se utiliza como ejemplo. Debe utilizar el nombre de columna que corresponda a un «nombre de usuario» en su tabla de la base de datos.

El método `attemptWhen`, que recibe un cierre como segundo argumento, puede utilizarse para realizar una inspección más exhaustiva del usuario potencial antes de autenticar realmente al usuario. El cierre recibe al usuario potencial y debe devolver `true` o `false` para indicar si el usuario puede autenticarse:

```php
if (Auth::attemptWhen([
    'email' => $email,
    'password' => $password,
], function (User $user) {
    return $user->isNotBanned();
})) {
    // Authentication was successful...
}
```

<a name="accessing-specific-guard-instances"></a>
#### Acceder a instancias de guard específicas

Mediante el método `guard` de la fachada `Auth`, puede especificar qué instancia de guard desea utilizar al autenticar al usuario. Esto le permite gestionar la autenticación de partes separadas de su aplicación utilizando modelos autenticables o tablas de usuarios completamente separados.

El nombre del guard pasado al método `guard` debe corresponder a uno de los guards configurados en su archivo de configuración `auth.php`:

```php
if (Auth::guard('admin')->attempt($credentials)) {
    // ...
}
```

<a name="remembering-users"></a>
### Recordar usuarios

Muchas aplicaciones web proporcionan una casilla de verificación «recordarme» en su formulario de inicio de sesión. Si desea proporcionar la funcionalidad «recordarme» en su aplicación, puede pasar un valor booleano como segundo argumento al método `attempt`.

Cuando este valor es `true`, Laravel mantendrá al usuario autenticado indefinidamente o hasta que cierre sesión manualmente. Su tabla `users` debe incluir la columna de cadena `remember_token`, que se utilizará para almacenar el token «recordarme». La migración de la tabla `users` incluida con las nuevas aplicaciones de Laravel ya incluye esta columna:

```php
use Illuminate\Support\Facades\Auth;

if (Auth::attempt(['email' => $email, 'password' => $password], $remember)) {
    // The user is being remembered...
}
```

Si su aplicación ofrece la funcionalidad «recordarme», puede utilizar el método `viaRemember` para determinar si el usuario autenticado actualmente se autenticó utilizando la cookie «recordarme»:

```php
use Illuminate\Support\Facades\Auth;

if (Auth::viaRemember()) {
    // ...
}
```

<a name="other-authentication-methods"></a>
### Otros métodos de autenticación

<a name="authenticate-a-user-instance"></a>
#### Autenticar una instancia de usuario

Si necesita establecer una instancia de usuario existente como el usuario autenticado actualmente, puede pasar la instancia de usuario al método `login` de la fachada `Auth`. La instancia de usuario proporcionada debe ser una implementación del [contrato](/docs/{{version}}/contracts) `Illuminate\Contracts\Auth\Authenticatable`. El modelo `App\Models\User` incluido con Laravel ya implementa esta interfaz. Este método de autenticación es útil cuando ya dispone de una instancia de usuario válida, como directamente después de que un usuario se registra en su aplicación:

```php
use Illuminate\Support\Facades\Auth;

Auth::login($user);
```

Puede pasar un valor booleano como segundo argumento al método `login`. Este valor indica si se desea la funcionalidad «recordarme» para la sesión autenticada. Recuerde que esto significa que la sesión se autenticará indefinidamente o hasta que el usuario cierre sesión manualmente en la aplicación:

```php
Auth::login($user, $remember = true);
```

Si es necesario, puede especificar un guard de autenticación antes de llamar al método `login`:

```php
Auth::guard('admin')->login($user);
```

<a name="authenticate-a-user-by-id"></a>
#### Autenticar a un usuario por ID

Para autenticar a un usuario utilizando la clave principal de su registro en la base de datos, puede utilizar el método `loginUsingId`. Este método acepta la clave principal del usuario que desea autenticar:

```php
Auth::loginUsingId(1);
```

Puede pasar un valor booleano al argumento `remember` del método `loginUsingId`. Este valor indica si se desea la funcionalidad «recordarme» para la sesión autenticada. Recuerde que esto significa que la sesión se autenticará indefinidamente o hasta que el usuario cierre sesión manualmente en la aplicación:

```php
Auth::loginUsingId(1, remember: true);
```

<a name="authenticate-a-user-once"></a>
#### Autenticar a un usuario una sola vez

Puede utilizar el método `once` para autenticar a un usuario en la aplicación para una sola solicitud. No se utilizarán sesiones ni cookies al llamar a este método, y el evento `Login` no se despachará:

```php
if (Auth::once($credentials)) {
    // ...
}
```

<a name="http-basic-authentication"></a>
## Autenticación HTTP básica

[Autenticación HTTP básica](https://en.wikipedia.org/wiki/Basic_access_authentication) proporciona una forma rápida de autenticar a los usuarios de su aplicación sin configurar una página de «inicio de sesión» dedicada. Para empezar, adjunte el [middleware](/docs/{{version}}/middleware) `auth.basic` a una ruta. El middleware `auth.basic` está incluido con el framework de Laravel, por lo que no necesita definirlo:

```php
Route::get('/profile', function () {
    // Only authenticated users may access this route...
})->middleware('auth.basic');
```

Una vez que el middleware se ha adjuntado a la ruta, se le solicitarán automáticamente las credenciales al acceder a la ruta en su navegador. De forma predeterminada, el middleware `auth.basic` asumirá que la columna `email` de su tabla `users` de la base de datos es el «nombre de usuario» del usuario.

<a name="a-note-on-fastcgi"></a>
#### Nota sobre FastCGI

Si utiliza [PHP FastCGI](https://www.php.net/manual/en/install.fpm.php) y Apache para servir su aplicación de Laravel, la autenticación HTTP básica puede no funcionar correctamente. Para corregir estos problemas, pueden añadirse las siguientes líneas al archivo `.htaccess` de su aplicación:

```apache
RewriteCond %{HTTP:Authorization} ^(.+)$
RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]
```

<a name="stateless-http-basic-authentication"></a>
### Autenticación HTTP básica sin estado

También puede utilizar la autenticación HTTP básica sin establecer una cookie de identificador de usuario en la sesión. Esto es especialmente útil si elige utilizar la autenticación HTTP para autenticar solicitudes a la API de su aplicación. Para lograrlo, [defina un middleware](/docs/{{version}}/middleware) que llame al método `onceBasic`. Si el método `onceBasic` no devuelve respuesta, la solicitud puede pasar más adelante a la aplicación:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Symfony\Component\HttpFoundation\Response;

class AuthenticateOnceWithBasicAuth
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        return Auth::onceBasic() ?: $next($request);
    }

}
```

A continuación, adjunte el middleware a una ruta:

```php
Route::get('/api/user', function () {
    // Only authenticated users may access this route...
})->middleware(AuthenticateOnceWithBasicAuth::class);
```

<a name="logging-out"></a>
## Cerrar sesión

Para cerrar la sesión de los usuarios en su aplicación manualmente, puede utilizar el método `logout` proporcionado por la fachada `Auth`. Esto eliminará la información de autenticación de la sesión del usuario para que las solicitudes posteriores no estén autenticadas.

Además de llamar al método `logout`, se recomienda que invalide la sesión del usuario y regenere su [token CSRF](/docs/{{version}}/csrf). Después de cerrar la sesión del usuario, normalmente redirigiría al usuario a la raíz de su aplicación:

```php
use Illuminate\Http\Request;
use Illuminate\Http\RedirectResponse;
use Illuminate\Support\Facades\Auth;

/**
 * Log the user out of the application.
 */
public function logout(Request $request): RedirectResponse
{
    Auth::logout();

    $request->session()->invalidate();

    $request->session()->regenerateToken();

    return redirect('/');
}
```

<a name="invalidating-sessions-on-other-devices"></a>
### Invalidar sesiones en otros dispositivos

Laravel también proporciona un mecanismo para invalidar y «cerrar la sesión» de las sesiones de un usuario que están activas en otros dispositivos sin invalidar la sesión en su dispositivo actual. Esta funcionalidad se utiliza normalmente cuando un usuario está cambiando o actualizando su contraseña y usted desea invalidar las sesiones en otros dispositivos manteniendo autenticado el dispositivo actual.

Antes de empezar, debe asegurarse de que el middleware `Illuminate\Session\Middleware\AuthenticateSession` está incluido en las rutas que deben recibir autenticación de sesión. Normalmente, debe colocar este middleware en una definición de grupo de rutas para que pueda aplicarse a la mayoría de las rutas de su aplicación. De forma predeterminada, el middleware `AuthenticateSession` puede adjuntarse a una ruta utilizando el [alias de middleware](/docs/{{version}}/middleware#middleware-aliases) `auth.session`:

```php
Route::middleware(['auth', 'auth.session'])->group(function () {
    Route::get('/', function () {
        // ...
    });
});
```

A continuación, puede utilizar el método `logoutOtherDevices` proporcionado por la fachada `Auth`. Este método requiere que el usuario confirme su contraseña actual, que su aplicación debería aceptar mediante un formulario de entrada:

```php
use Illuminate\Support\Facades\Auth;

Auth::logoutOtherDevices($currentPassword);
```

Cuando se invoca el método `logoutOtherDevices`, las demás sesiones del usuario se invalidarán por completo, lo que significa que su sesión se cerrará en todos los guards mediante los que se había autenticado anteriormente.

<a name="password-confirmation"></a>
## Confirmación de la contraseña

Al crear su aplicación, puede haber acciones ocasionales que deberían requerir que el usuario confirme su contraseña antes de que se realice la acción o antes de que el usuario sea redirigido a una zona sensible de la aplicación. Laravel incluye middleware integrados para hacer este proceso muy sencillo. Implementar esta funcionalidad requerirá que defina dos rutas: una ruta para mostrar una vista que solicite al usuario confirmar su contraseña y otra ruta para confirmar que la contraseña es válida y redirigir al usuario a su destino previsto.

> [!NOTE]
> La siguiente documentación explica cómo integrarse directamente con las funcionalidades de confirmación de contraseña de Laravel; sin embargo, si desea empezar más rápidamente, ¡los [kits de inicio de aplicaciones de Laravel](/docs/{{version}}/starter-kits) incluyen soporte para esta funcionalidad!

<a name="password-confirmation-configuration"></a>
### Configuración

Después de confirmar su contraseña, no se volverá a pedir a un usuario que confirme su contraseña durante tres horas. Sin embargo, puede configurar el intervalo de tiempo antes de que se vuelva a solicitar la contraseña al usuario cambiando el valor del valor de configuración `password_timeout` dentro del archivo de configuración `config/auth.php` de su aplicación.

<a name="password-confirmation-routing"></a>
### Enrutamiento

<a name="the-password-confirmation-form"></a>
#### El formulario de confirmación de la contraseña

Primero, definiremos una ruta para mostrar una vista que solicite al usuario confirmar su contraseña:

```php
Route::get('/confirm-password', function () {
    return view('auth.confirm-password');
})->middleware('auth')->name('password.confirm');
```

Como cabría esperar, la vista devuelta por esta ruta debe tener un formulario que contenga un campo `password`. Además, no dude en incluir en la vista un texto que explique que el usuario está entrando en una zona protegida de la aplicación y debe confirmar su contraseña.

<a name="confirming-the-password"></a>
#### Confirmar la contraseña

A continuación, definiremos una ruta que gestionará la solicitud del formulario procedente de la vista de «confirmar contraseña». Esta ruta será responsable de validar la contraseña y redirigir al usuario a su destino previsto:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;

Route::post('/confirm-password', function (Request $request) {
    if (! Hash::check($request->password, $request->user()->password)) {
        return back()->withErrors([
            'password' => ['The provided password does not match our records.']
        ]);
    }

    $request->session()->passwordConfirmed();

    return redirect()->intended();
})->middleware(['auth', 'throttle:6,1']);
```

Antes de continuar, examinemos esta ruta con más detalle. Primero, se determina que el campo `password` de la solicitud coincide realmente con la contraseña del usuario autenticado. Si la contraseña es válida, necesitamos informar a la sesión de Laravel de que el usuario ha confirmado su contraseña. El método `passwordConfirmed` establecerá una marca temporal en la sesión del usuario que Laravel puede utilizar para determinar cuándo confirmó el usuario su contraseña por última vez. Finalmente, podemos redirigir al usuario a su destino previsto.

<a name="password-confirmation-protecting-routes"></a>
### Proteger rutas

Debe asegurarse de que cualquier ruta que realice una acción que requiera una confirmación reciente de la contraseña tenga asignado el middleware `password.confirm`. Este middleware está incluido con la instalación predeterminada de Laravel y almacenará automáticamente el destino previsto del usuario en la sesión para que el usuario pueda ser redirigido a esa ubicación después de confirmar su contraseña. Después de almacenar el destino previsto del usuario en la sesión, el middleware redirigirá al usuario a la [ruta con nombre](/docs/{{version}}/routing#named-routes) `password.confirm`:

```php
Route::get('/settings', function () {
    // ...
})->middleware(['password.confirm']);

Route::post('/settings', function () {
    // ...
})->middleware(['password.confirm']);
```

<a name="adding-custom-guards"></a>
## Añadir guards personalizados

Puede definir sus propios guards de autenticación utilizando el método `extend` de la fachada `Auth`. Debe colocar su llamada al método `extend` dentro de un [proveedor de servicios](/docs/{{version}}/providers). Dado que Laravel ya incluye un `AppServiceProvider`, podemos colocar el código en ese proveedor:

```php
<?php

namespace App\Providers;

use App\Services\Auth\JwtGuard;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    // ...

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Auth::extend('jwt', function (Application $app, string $name, array $config) {
            // Return an instance of Illuminate\Contracts\Auth\Guard...

            return new JwtGuard(Auth::createUserProvider($config['provider']));
        });
    }
}
```

Como puede ver en el ejemplo anterior, la devolución de llamada pasada al método `extend` debe devolver una implementación de `Illuminate\Contracts\Auth\Guard`. Esta interfaz contiene algunos métodos que deberá implementar para definir un guard personalizado. Una vez que haya definido su guard personalizado, puede hacer referencia al guard en la configuración `guards` de su archivo de configuración `auth.php`:

```php
'guards' => [
    'api' => [
        'driver' => 'jwt',
        'provider' => 'users',
    ],
],
```

<a name="closure-request-guards"></a>
### Guards de solicitud por cierre

La forma más sencilla de implementar un sistema de autenticación personalizado basado en solicitudes HTTP es utilizando el método `Auth::viaRequest`. Este método le permite definir rápidamente su proceso de autenticación utilizando un único cierre.

Para empezar, llame al método `Auth::viaRequest` dentro del método `boot` del `AppServiceProvider` de su aplicación. El método `viaRequest` acepta un nombre de controlador de autenticación como primer argumento. Este nombre puede ser cualquier cadena que describa su guard personalizado. El segundo argumento pasado al método debe ser un cierre que reciba la solicitud HTTP entrante y devuelva una instancia de usuario o, si la autenticación falla, `null`:

```php
use App\Models\User;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Auth::viaRequest('custom-token', function (Request $request) {
        return User::where('token', (string) $request->token)->first();
    });
}
```

Una vez que haya definido su controlador de autenticación personalizado, puede configurarlo como controlador dentro de la configuración `guards` de su archivo de configuración `auth.php`:

```php
'guards' => [
    'api' => [
        'driver' => 'custom-token',
    ],
],
```

Finalmente, puede hacer referencia al guard al asignar el middleware de autenticación a una ruta:

```php
Route::middleware('auth:api')->group(function () {
    // ...
});
```

<a name="adding-custom-user-providers"></a>
## Añadir proveedores de usuario personalizados

Si no utiliza una base de datos relacional tradicional para almacenar a sus usuarios, deberá extender Laravel con su propio proveedor de usuario de autenticación. Utilizaremos el método `provider` de la fachada `Auth` para definir un proveedor de usuario personalizado. El resolvedor del proveedor de usuario debe devolver una implementación de `Illuminate\Contracts\Auth\UserProvider`:

```php
<?php

namespace App\Providers;

use App\Extensions\MongoUserProvider;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Auth;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    // ...

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Auth::provider('mongo', function (Application $app, array $config) {
            // Return an instance of Illuminate\Contracts\Auth\UserProvider...

            return new MongoUserProvider($app->make('mongo.connection'));
        });
    }
}
```

Después de registrar el proveedor utilizando el método `provider`, puede cambiar al nuevo proveedor de usuario en su archivo de configuración `auth.php`. Primero, defina un `provider` que utilice su nuevo controlador:

```php
'providers' => [
    'users' => [
        'driver' => 'mongo',
    ],
],
```

Finalmente, puede hacer referencia a este proveedor en su configuración `guards`:

```php
'guards' => [
    'web' => [
        'driver' => 'session',
        'provider' => 'users',
    ],
],
```

<a name="the-user-provider-contract"></a>
### El contrato del proveedor de usuario

Las implementaciones de `Illuminate\Contracts\Auth\UserProvider` son responsables de obtener una implementación de `Illuminate\Contracts\Auth\Authenticatable` de un sistema de almacenamiento persistente, como MySQL, MongoDB, etc. Estas dos interfaces permiten que los mecanismos de autenticación de Laravel sigan funcionando independientemente de cómo se almacenen los datos del usuario o de qué tipo de clase se utilice para representar al usuario autenticado:

Veamos el contrato `Illuminate\Contracts\Auth\UserProvider`:

```php
<?php

namespace Illuminate\Contracts\Auth;

interface UserProvider
{
    public function retrieveById($identifier);
    public function retrieveByToken($identifier, $token);
    public function updateRememberToken(Authenticatable $user, $token);
    public function retrieveByCredentials(array $credentials);
    public function validateCredentials(Authenticatable $user, array $credentials);
    public function rehashPasswordIfRequired(Authenticatable $user, array $credentials, bool $force = false);
}
```

La función `retrieveById` suele recibir una clave que representa al usuario, como un ID autoincremental procedente de una base de datos MySQL. El método debe obtener y devolver la implementación de `Authenticatable` que coincida con el ID.

La función `retrieveByToken` obtiene un usuario mediante su `$identifier` único y el `$token` de «recordarme», almacenado normalmente en una columna de la base de datos como `remember_token`. Al igual que con el método anterior, este método debe devolver la implementación de `Authenticatable` con un valor de token coincidente.

El método `updateRememberToken` actualiza el `remember_token` de la instancia `$user` con el nuevo `$token`. Se asigna un token nuevo a los usuarios tras un intento de autenticación «recordarme» correcto o cuando el usuario cierra sesión.

El método `retrieveByCredentials` recibe el arreglo de credenciales pasado al método `Auth::attempt` al intentar autenticarse en una aplicación. El método debe entonces «consultar» el almacenamiento persistente subyacente en busca del usuario que coincida con esas credenciales. Normalmente, este método ejecutará una consulta con una condición «where» que busca un registro de usuario con un «nombre de usuario» que coincida con el valor de `$credentials['username']`. El método debe devolver una implementación de `Authenticatable`. **Este método no debe intentar realizar ninguna validación ni autenticación de contraseñas.**

El método `validateCredentials` debe comparar el `$user` proporcionado con las `$credentials` para autenticar al usuario. Por ejemplo, este método utilizará normalmente el método `Hash::check` para comparar el valor de `$user->getAuthPassword()` con el valor de `$credentials['password']`. Este método debe devolver `true` o `false` para indicar si la contraseña es válida.

El método `rehashPasswordIfRequired` debe recalcular el hash de la contraseña del `$user` proporcionado si es necesario y compatible. Por ejemplo, este método utilizará normalmente el método `Hash::needsRehash` para determinar si el valor de `$credentials['password']` necesita recalcularse. Si la contraseña necesita recalcular su hash, el método debe utilizar el método `Hash::make` para recalcular el hash de la contraseña y actualizar el registro del usuario en el almacenamiento persistente subyacente.

<a name="the-authenticatable-contract"></a>
### El contrato Authenticatable

Ahora que hemos explorado cada uno de los métodos de `UserProvider`, veamos el contrato `Authenticatable`. Recuerde que los proveedores de usuario deben devolver implementaciones de esta interfaz desde los métodos `retrieveById`, `retrieveByToken` y `retrieveByCredentials`:

```php
<?php

namespace Illuminate\Contracts\Auth;

interface Authenticatable
{
    public function getAuthIdentifierName();
    public function getAuthIdentifier();
    public function getAuthPasswordName();
    public function getAuthPassword();
    public function getRememberToken();
    public function setRememberToken($value);
    public function getRememberTokenName();
}
```

Esta interfaz es sencilla. El método `getAuthIdentifierName` debe devolver el nombre de la columna de «clave principal» del usuario y el método `getAuthIdentifier` debe devolver la «clave principal» del usuario. Al utilizar un backend MySQL, probablemente sería la clave principal autoincremental asignada al registro del usuario. El método `getAuthPasswordName` debe devolver el nombre de la columna de contraseña del usuario. El método `getAuthPassword` debe devolver la contraseña hasheada del usuario.

Esta interfaz permite que el sistema de autenticación funcione con cualquier clase de «usuario», independientemente de la capa de ORM o de abstracción de almacenamiento que esté utilizando. De forma predeterminada, Laravel incluye una clase `App\Models\User` en el directorio `app/Models` que implementa esta interfaz.

<a name="automatic-password-rehashing"></a>
## Recálculo automático del hash de la contraseña

El algoritmo predeterminado de hash de contraseñas de Laravel es bcrypt. El «factor de trabajo» de los hashes bcrypt puede ajustarse mediante el archivo de configuración `config/hashing.php` de su aplicación o la variable de entorno `BCRYPT_ROUNDS`.

Normalmente, el factor de trabajo de bcrypt debería aumentarse con el tiempo a medida que aumenta la potencia de procesamiento de CPU / GPU. Si aumenta el factor de trabajo de bcrypt de su aplicación, Laravel recalculará de forma elegante y automática el hash de las contraseñas de los usuarios a medida que estos se autentiquen en su aplicación mediante los kits de inicio de Laravel o cuando usted [autentique usuarios manualmente](#authenticating-users) mediante el método `attempt`.

Normalmente, el recálculo automático del hash de la contraseña no debería afectar a su aplicación; sin embargo, puede desactivar este comportamiento publicando el archivo de configuración `hashing`:

```shell
php artisan config:publish hashing
```

Una vez publicado el archivo de configuración, puede establecer el valor de configuración `rehash_on_login` en `false`:

```php
'rehash_on_login' => false,
```

<a name="events"></a>
## Eventos

Laravel despacha una variedad de [eventos](/docs/{{version}}/events) durante el proceso de autenticación. Puede [definir escuchadores](/docs/{{version}}/events) para cualquiera de los siguientes eventos:

<div class="overflow-auto">

| Nombre del evento                                     |
| ---------------------------------------------- |
| `Illuminate\Auth\Events\Registered`            |
| `Illuminate\Auth\Events\Attempting`            |
| `Illuminate\Auth\Events\Authenticated`         |
| `Illuminate\Auth\Events\Login`                 |
| `Illuminate\Auth\Events\Failed`                |
| `Illuminate\Auth\Events\Validated`             |
| `Illuminate\Auth\Events\Verified`              |
| `Illuminate\Auth\Events\Logout`                |
| `Illuminate\Auth\Events\CurrentDeviceLogout`   |
| `Illuminate\Auth\Events\OtherDeviceLogout`     |
| `Illuminate\Auth\Events\Lockout`               |
| `Illuminate\Auth\Events\PasswordReset`         |
| `Illuminate\Auth\Events\PasswordResetLinkSent` |

</div>
