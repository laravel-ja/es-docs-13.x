# Autorización

- [Introducción](#introduction)
- [Gates](#gates)
    - [Escribir gates](#writing-gates)
    - [Autorizar acciones](#authorizing-actions-via-gates)
    - [Respuestas de los gates](#gate-responses)
    - [Interceptar comprobaciones de los gates](#intercepting-gate-checks)
    - [Autorización en línea](#inline-authorization)
- [Crear políticas](#creating-policies)
    - [Generar políticas](#generating-policies)
    - [Registrar políticas](#registering-policies)
- [Escribir políticas](#writing-policies)
    - [Métodos de política](#policy-methods)
    - [Respuestas de política](#policy-responses)
    - [Métodos sin modelos](#methods-without-models)
    - [Usuarios invitados](#guest-users)
    - [Filtros de política](#policy-filters)
- [Autorizar acciones con políticas](#authorizing-actions-using-policies)
    - [A través del modelo de usuario](#via-the-user-model)
    - [A través de la fachada Gate](#via-the-gate-facade)
    - [A través de middleware](#via-middleware)
    - [A través de plantillas Blade](#via-blade-templates)
    - [Proporcionar contexto adicional](#supplying-additional-context)
- [Autorización e Inertia](#authorization-and-inertia)

<a name="introduction"></a>
## Introducción

Además de proporcionar servicios de [autenticación](/docs/{{version}}/authentication) integrados, Laravel también ofrece una forma sencilla de autorizar acciones de usuarios sobre un recurso determinado. Por ejemplo, aunque un usuario esté autenticado, es posible que no esté autorizado a actualizar o eliminar ciertos modelos de Eloquent o registros de base de datos gestionados por tu aplicación. Las funciones de autorización de Laravel proporcionan una forma sencilla y organizada de gestionar estos tipos de comprobaciones de autorización.

Laravel ofrece dos formas principales de autorizar acciones: [gates](#gates) y [políticas](#creating-policies). Piensa en los gates y las políticas como en las rutas y los controladores. Los gates proporcionan un enfoque sencillo basado en closures para la autorización, mientras que las políticas, como los controladores, agrupan la lógica en torno a un modelo o recurso particular. En esta documentación, exploraremos primero los gates y luego examinaremos las políticas.

No es necesario elegir exclusivamente entre usar gates o usar políticas al crear una aplicación. La mayoría de las aplicaciones probablemente contendrán una combinación de gates y políticas, ¡y eso está perfectamente bien! Los gates se aplican mejor a las acciones que no están relacionadas con ningún modelo o recurso, como ver un panel de administración. En cambio, las políticas deben usarse cuando deseas autorizar una acción para un modelo o recurso particular.

<a name="gates"></a>
## Gates

<a name="writing-gates"></a>
### Escribir gates

> [!WARNING]
> Los gates son una excelente manera de aprender los fundamentos de las funciones de autorización de Laravel; sin embargo, al crear aplicaciones Laravel robustas deberías considerar usar [políticas](#creating-policies) para organizar tus reglas de autorización.

Los gates son simplemente closures que determinan si un usuario está autorizado a realizar una acción determinada. Por lo general, los gates se definen dentro del método `boot` de la clase `App\Providers\AppServiceProvider` usando la fachada `Gate`. Los gates siempre reciben una instancia de usuario como primer argumento y pueden recibir opcionalmente argumentos adicionales, como un modelo de Eloquent relevante.

En este ejemplo, definiremos un gate para determinar si un usuario puede actualizar un modelo `App\Models\Post` determinado. El gate lo logrará comparando el `id` del usuario con el `user_id` del usuario que creó la publicación:

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Support\Facades\Gate;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Gate::define('update-post', function (User $user, Post $post) {
        return $user->id === $post->user_id;
    });
}
```

Como los controladores, los gates también pueden definirse usando un arreglo de devolución de llamada de clase:

```php
use App\Policies\PostPolicy;
use Illuminate\Support\Facades\Gate;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Gate::define('update-post', [PostPolicy::class, 'update']);
}
```

<a name="authorizing-actions-via-gates"></a>
### Autorizar acciones

Para autorizar una acción usando gates, deberías usar los métodos `allows` o `denies` proporcionados por la fachada `Gate`. Ten en cuenta que no es necesario pasar el usuario actualmente autenticado a estos métodos. Laravel se encargará automáticamente de pasar el usuario al closure del gate. Es habitual llamar a los métodos de autorización de gates dentro de los controladores de tu aplicación antes de realizar una acción que requiere autorización:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

class PostController extends Controller
{
    /**
     * Actualizar la publicación dada
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        if (! Gate::allows('update-post', $post)) {
            abort(403);
        }

        // Update the post...

        return redirect('/posts');
    }
}
```

Si deseas determinar si un usuario distinto del actualmente autenticado está autorizado a realizar una acción, puedes usar el método `forUser` en la fachada `Gate`:

```php
if (Gate::forUser($user)->allows('update-post', $post)) {
    // The user can update the post...
}

if (Gate::forUser($user)->denies('update-post', $post)) {
    // The user can't update the post...
}
```

Puedes autorizar varias acciones a la vez usando los métodos `any` o `none`:

```php
if (Gate::any(['update-post', 'delete-post'], $post)) {
    // The user can update or delete the post...
}

if (Gate::none(['update-post', 'delete-post'], $post)) {
    // The user can't update or delete the post...
}
```

<a name="authorizing-or-throwing-exceptions"></a>
#### Autorizar o lanzar excepciones

Si deseas intentar autorizar una acción y lanzar automáticamente una `Illuminate\Auth\Access\AuthorizationException` si al usuario no se le permite realizar la acción determinada, puedes usar el método `authorize` de la fachada `Gate`. Laravel convierte automáticamente las instancias de `AuthorizationException` en una respuesta HTTP 403:

```php
Gate::authorize('update-post', $post);

// The action is authorized...
```

<a name="gates-supplying-additional-context"></a>
#### Proporcionar contexto adicional

Los métodos del gate para autorizar permisos (`allows`, `denies`, `check`, `any`, `none`, `authorize`, `can`, `cannot`) y las [directivas de Blade](#via-blade-templates) de autorización (`@can`, `@cannot`, `@canany`) pueden recibir un arreglo como segundo argumento. Estos elementos del arreglo se pasan como parámetros a la clausura del gate y pueden usarse para contexto adicional al tomar decisiones de autorización:

```php
use App\Models\Category;
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::define('create-post', function (User $user, Category $category, bool $pinned) {
    if (! $user->canPublishToGroup($category->group)) {
        return false;
    } elseif ($pinned && ! $user->canPinPosts()) {
        return false;
    }

    return true;
});

if (Gate::check('create-post', [$category, $pinned])) {
    // The user can create the post...
}
```

<a name="gate-responses"></a>
### Respuestas de los gates

Hasta ahora, solo hemos examinado gates que devuelven valores booleanos simples. Sin embargo, a veces puedes desear devolver una respuesta más detallada, incluyendo un mensaje de error. Para hacerlo, puedes devolver una `Illuminate\Auth\Access\Response` desde tu gate:

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::deny('You must be an administrator.');
});
```

Incluso cuando devuelves una respuesta de autorización desde tu gate, el método `Gate::allows` seguirá devolviendo un valor booleano simple; sin embargo, puedes usar el método `Gate::inspect` para obtener la respuesta de autorización completa devuelta por el gate:

```php
$response = Gate::inspect('edit-settings');

if ($response->allowed()) {
    // La acción está autorizada
} else {
    echo $response->message();
}
```

Al usar el método `Gate::authorize`, que lanza una `AuthorizationException` si la acción no está autorizada, el mensaje de error proporcionado por la respuesta de autorización se propagará a la respuesta HTTP:

```php
Gate::authorize('edit-settings');

// The action is authorized...
```

<a name="customizing-gate-response-status"></a>
#### Personalizar el estado de la respuesta HTTP

Cuando una acción es denegada mediante un gate, se devuelve una respuesta HTTP `403`; sin embargo, a veces puede ser útil devolver un código de estado HTTP alternativo. Puedes personalizar el código de estado HTTP devuelto para una comprobación de autorización fallida usando el constructor estático `denyWithStatus` de la clase `Illuminate\Auth\Access\Response`:

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::denyWithStatus(404);
});
```

Como ocultar recursos mediante una respuesta `404` es un patrón tan común para las aplicaciones web, el método `denyAsNotFound` se ofrece por comodidad:

```php
use App\Models\User;
use Illuminate\Auth\Access\Response;
use Illuminate\Support\Facades\Gate;

Gate::define('edit-settings', function (User $user) {
    return $user->isAdmin
        ? Response::allow()
        : Response::denyAsNotFound();
});
```

<a name="intercepting-gate-checks"></a>
### Interceptar comprobaciones de los gates

A veces, es posible que desees conceder todos los permisos a un usuario específico. Puedes usar el método `before` para definir una clausura que se ejecuta antes de todas las demás comprobaciones de autorización:

```php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::before(function (User $user, string $ability) {
    if ($user->isAdministrator()) {
        return true;
    }
});
```

Si la clausura `before` devuelve un resultado distinto de nulo, ese resultado se considerará el resultado de la comprobación de autorización.

Puedes usar el método `after` para definir una clausura que se ejecutará después de todas las demás comprobaciones de autorización:

```php
use App\Models\User;

Gate::after(function (User $user, string $ability, bool|null $result, mixed $arguments) {
    if ($user->isAdministrator()) {
        return true;
    }
});
```

Los valores devueltos por las clausuras `after` no anularán el resultado de la comprobación de autorización a menos que el gate o la política haya devuelto `null`.

<a name="inline-authorization"></a>
### Autorización en línea

Ocasionalmente, es posible que desees determinar si el usuario actualmente autenticado está autorizado a realizar una acción determinada sin escribir un gate dedicado que corresponda a la acción. Laravel te permite realizar este tipo de comprobaciones de autorización "en línea" mediante los métodos `Gate::allowIf` y `Gate::denyIf`. La autorización en línea no ejecuta ningún [gancho de autorización "before" o "after"](#intercepting-gate-checks) definido:

```php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

Gate::allowIf(fn (User $user) => $user->isAdministrator());

Gate::denyIf(fn (User $user) => $user->banned());
```

Si la acción no está autorizada o si no hay ningún usuario actualmente autenticado, Laravel lanzará automáticamente una excepción `Illuminate\Auth\Access\AuthorizationException`. El manejador de excepciones de Laravel convierte automáticamente las instancias de `AuthorizationException` en una respuesta HTTP 403.

<a name="creating-policies"></a>
## Crear políticas

<a name="generating-policies"></a>
### Generar políticas

Las políticas son clases que organizan la lógica de autorización en torno a un modelo o recurso particular. Por ejemplo, si tu aplicación es un blog, puedes tener un modelo `App\Models\Post` y una `App\Policies\PostPolicy` correspondiente para autorizar acciones de usuarios como crear o actualizar publicaciones.

Puedes generar una política usando el comando Artisan `make:policy`. La política generada se colocará en el directorio `app/Policies`. Si este directorio no existe en tu aplicación, Laravel lo creará por ti:

```shell
php artisan make:policy PostPolicy
```

El comando `make:policy` generará una clase de política vacía. Si deseas generar una clase con métodos de política de ejemplo relacionados con ver, crear, actualizar y eliminar el recurso, puedes proporcionar una opción `--model` al ejecutar el comando:

```shell
php artisan make:policy PostPolicy --model=Post
```

<a name="registering-policies"></a>
### Registrar políticas

<a name="policy-discovery"></a>
#### Descubrimiento de políticas

De forma predeterminada, Laravel descubre políticas automáticamente siempre que el modelo y la política sigan las convenciones de nombres estándar de Laravel. Específicamente, las políticas deben estar en un directorio `Policies` en el directorio que contiene tus modelos o por encima de él. Así, por ejemplo, los modelos pueden colocarse en el directorio `app/Models`, mientras que las políticas pueden colocarse en el directorio `app/Policies`. En esta situación, Laravel buscará políticas en `app/Models/Policies` y luego en `app/Policies`. Además, el nombre de la política debe coincidir con el nombre del modelo y tener un sufijo `Policy`. Así, un modelo `User` correspondería a una clase de política `UserPolicy`.

Si deseas definir tu propia lógica de descubrimiento de políticas, puedes registrar una devolución de llamada de descubrimiento de políticas personalizada usando el método `Gate::guessPolicyNamesUsing`. Por lo general, este método debe llamarse desde el método `boot` del `AppServiceProvider` de tu aplicación:

```php
use Illuminate\Support\Facades\Gate;

Gate::guessPolicyNamesUsing(function (string $modelClass) {
    // Return the name of the policy class for the given model...
});
```

<a name="manually-registering-policies"></a>
#### Registrar políticas manualmente

Usando la fachada `Gate`, puedes registrar manualmente políticas y sus modelos correspondientes dentro del método `boot` del `AppServiceProvider` de tu aplicación:

```php
use App\Models\Order;
use App\Policies\OrderPolicy;
use Illuminate\Support\Facades\Gate;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Gate::policy(Order::class, OrderPolicy::class);
}
```

Como alternativa, puedes colocar el atributo `UsePolicy` en una clase de modelo para informar a Laravel de la política correspondiente del modelo:

```php
<?php

namespace App\Models;

use App\Policies\OrderPolicy;
use Illuminate\Database\Eloquent\Attributes\UsePolicy;
use Illuminate\Database\Eloquent\Model;

#[UsePolicy(OrderPolicy::class)]
class Order extends Model
{
    //
}
```

<a name="writing-policies"></a>
## Escribir políticas

<a name="policy-methods"></a>
### Métodos de política

Una vez registrada la clase de política, puedes agregar métodos para cada acción que autoriza. Por ejemplo, definamos un método `update` en nuestro `PostPolicy` que determine si un `App\Models\User` determinado puede actualizar una instancia `App\Models\Post` determinada.

El método `update` recibirá como argumentos una instancia de `User` y una de `Post`, y debería devolver `true` o `false` indicando si el usuario está autorizado a actualizar el `Post` determinado. Así, en este ejemplo, verificaremos que el `id` del usuario coincida con el `user_id` de la publicación:

```php
<?php

namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    /**
     * Determinar si el usuario puede actualizar la publicación dada
     */
    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->user_id;
    }
}
```

Puedes seguir definiendo métodos adicionales en la política según sea necesario para las diversas acciones que autoriza. Por ejemplo, podrías definir métodos `view` o `delete` para autorizar diversas acciones relacionadas con `Post`, pero recuerda que puedes dar a tus métodos de política cualquier nombre que desees.

Si usaste la opción `--model` al generar tu política mediante la consola de Artisan, ya contendrá métodos para las acciones `viewAny`, `view`, `create`, `update`, `delete`, `restore` y `forceDelete`.

> [!NOTE]
> Todas las políticas se resuelven mediante el [contenedor de servicios](/docs/{{version}}/container) de Laravel, lo que te permite declarar el tipo de cualquier dependencia necesaria en el constructor de la política para que se inyecte automáticamente.

<a name="policy-responses"></a>
### Respuestas de política

Hasta ahora, solo hemos examinado métodos de política que devuelven valores booleanos simples. Sin embargo, a veces puedes desear devolver una respuesta más detallada, incluyendo un mensaje de error. Para hacerlo, puedes devolver una instancia de `Illuminate\Auth\Access\Response` desde tu método de política:

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determinar si el usuario puede actualizar la publicación dada
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::deny('You do not own this post.');
}
```

Al devolver una respuesta de autorización desde tu política, el método `Gate::allows` seguirá devolviendo un valor booleano simple; sin embargo, puedes usar el método `Gate::inspect` para obtener la respuesta de autorización completa devuelta por el gate:

```php
use Illuminate\Support\Facades\Gate;

$response = Gate::inspect('update', $post);

if ($response->allowed()) {
    // La acción está autorizada
} else {
    echo $response->message();
}
```

Al usar el método `Gate::authorize`, que lanza una `AuthorizationException` si la acción no está autorizada, el mensaje de error proporcionado por la respuesta de autorización se propagará a la respuesta HTTP:

```php
Gate::authorize('update', $post);

// The action is authorized...
```

<a name="customizing-policy-response-status"></a>
#### Personalizar el estado de la respuesta HTTP

Cuando una acción es denegada mediante un método de política, se devuelve una respuesta HTTP `403`; sin embargo, a veces puede ser útil devolver un código de estado HTTP alternativo. Puedes personalizar el código de estado HTTP devuelto para una comprobación de autorización fallida usando el constructor estático `denyWithStatus` de la clase `Illuminate\Auth\Access\Response`:

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determinar si el usuario puede actualizar la publicación dada
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::denyWithStatus(404);
}
```

Como ocultar recursos mediante una respuesta `404` es un patrón tan común para las aplicaciones web, el método `denyAsNotFound` se ofrece por comodidad:

```php
use App\Models\Post;
use App\Models\User;
use Illuminate\Auth\Access\Response;

/**
 * Determinar si el usuario puede actualizar la publicación dada
 */
public function update(User $user, Post $post): Response
{
    return $user->id === $post->user_id
        ? Response::allow()
        : Response::denyAsNotFound();
}
```

<a name="methods-without-models"></a>
### Métodos sin modelos

Algunos métodos de política solo reciben una instancia del usuario actualmente autenticado. Esta situación es más común al autorizar acciones `create`. Por ejemplo, si estás creando un blog, es posible que desees determinar si un usuario está autorizado a crear publicaciones en general. En estas situaciones, tu método de política solo debería esperar recibir una instancia de usuario:

```php
/**
 * Determine if the given user can create posts.
 */
public function create(User $user): bool
{
    return $user->role == 'writer';
}
```

<a name="guest-users"></a>
### Usuarios invitados

De forma predeterminada, todos los gates y políticas devuelven automáticamente `false` si la solicitud HTTP entrante no fue iniciada por un usuario autenticado. Sin embargo, puedes permitir que estas comprobaciones de autorización pasen a tus gates y políticas declarando un tipo "opcional" o proporcionando un valor predeterminado `null` para la definición del argumento de usuario:

```php
<?php

namespace App\Policies;

use App\Models\Post;
use App\Models\User;

class PostPolicy
{
    /**
     * Determinar si el usuario puede actualizar la publicación dada
     */
    public function update(?User $user, Post $post): bool
    {
        return $user?->id === $post->user_id;
    }
}
```

<a name="policy-filters"></a>
### Filtros de política

Para ciertos usuarios, es posible que desees autorizar todas las acciones dentro de una política determinada. Para lograrlo, define un método `before` en la política. El método `before` se ejecutará antes de cualquier otro método de la política, lo que te dará la oportunidad de autorizar la acción antes de que se llame realmente al método de política previsto. Esta función se usa más comúnmente para autorizar a los administradores de la aplicación a realizar cualquier acción:

```php
use App\Models\User;

/**
 * Perform pre-authorization checks.
 */
public function before(User $user, string $ability): bool|null
{
    if ($user->isAdministrator()) {
        return true;
    }

    return null;
}
```

Si deseas denegar todas las comprobaciones de autorización para un tipo particular de usuario, puedes devolver `false` desde el método `before`. Si se devuelve `null`, la comprobación de autorización continuará hasta el método de política.

> [!WARNING]
> El método `before` de una clase de política no se llamará si la clase no contiene un método cuyo nombre coincida con el de la habilidad que se está comprobando.

<a name="authorizing-actions-using-policies"></a>
## Autorizar acciones con políticas

<a name="via-the-user-model"></a>
### A través del modelo de usuario

El modelo `App\Models\User` incluido con tu aplicación Laravel incluye dos métodos útiles para autorizar acciones: `can` y `cannot`. Los métodos `can` y `cannot` reciben el nombre de la acción que deseas autorizar y el modelo relevante. Por ejemplo, determinemos si un usuario está autorizado a actualizar un modelo `App\Models\Post` determinado. Por lo general, esto se hará dentro de un método del controlador:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PostController extends Controller
{
    /**
     * Actualizar la publicación dada
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        if ($request->user()->cannot('update', $post)) {
            abort(403);
        }

        // Update the post...

        return redirect('/posts');
    }
}
```

Si hay una [política registrada](#registering-policies) para el modelo determinado, el método `can` llamará automáticamente a la política adecuada y devolverá el resultado booleano. Si no hay ninguna política registrada para el modelo, el método `can` intentará llamar al gate basado en closures que coincida con el nombre de la acción determinada.

<a name="user-model-actions-that-dont-require-models"></a>
#### Acciones que no requieren modelos

Recuerda que algunas acciones pueden corresponder a métodos de política como `create` que no requieren una instancia de modelo. En estas situaciones, puedes pasar un nombre de clase al método `can`. El nombre de clase se usará para determinar qué política usar al autorizar la acción:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PostController extends Controller
{
    /**
     * Create a post.
     */
    public function store(Request $request): RedirectResponse
    {
        if ($request->user()->cannot('create', Post::class)) {
            abort(403);
        }

        // Create the post...

        return redirect('/posts');
    }
}
```

<a name="via-the-gate-facade"></a>
### A través de la fachada `Gate`

Además de los métodos útiles proporcionados al modelo `App\Models\User`, siempre puedes autorizar acciones mediante el método `authorize` de la fachada `Gate`.

Como el método `can`, este método acepta el nombre de la acción que deseas autorizar y el modelo relevante. Si la acción no está autorizada, el método `authorize` lanzará una excepción `Illuminate\Auth\Access\AuthorizationException` que el manejador de excepciones de Laravel convertirá automáticamente en una respuesta HTTP con un código de estado 403:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

class PostController extends Controller
{
    /**
     * Actualizar la publicación de blog dada
     *
     * @throws \Illuminate\Auth\Access\AuthorizationException
     */
    public function update(Request $request, Post $post): RedirectResponse
    {
        Gate::authorize('update', $post);

        // El usuario actual puede actualizar la publicación de blog

        return redirect('/posts');
    }
}
```

<a name="controller-actions-that-dont-require-models"></a>
#### Acciones que no requieren modelos

Como se comentó anteriormente, algunos métodos de política como `create` no requieren una instancia de modelo. En estas situaciones, deberías pasar un nombre de clase al método `authorize`. El nombre de clase se usará para determinar qué política usar al autorizar la acción:

```php
use App\Models\Post;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;

/**
 * Crear una nueva publicación de blog
 *
 * @throws \Illuminate\Auth\Access\AuthorizationException
 */
public function create(Request $request): RedirectResponse
{
    Gate::authorize('create', Post::class);

    // El usuario actual puede crear publicaciones de blog

    return redirect('/posts');
}
```

<a name="via-middleware"></a>
### A través de middleware

Laravel incluye un middleware que puede autorizar acciones antes de que la solicitud entrante siquiera llegue a tus rutas o controladores. De forma predeterminada, el middleware `Illuminate\Auth\Middleware\Authorize` puede adjuntarse a una ruta usando el [alias de middleware](/docs/{{version}}/middleware#middleware-aliases) `can`, que Laravel registra automáticamente. Exploremos un ejemplo de uso del middleware `can` para autorizar que un usuario pueda actualizar una publicación:

```php
use App\Models\Post;

Route::put('/post/{post}', function (Post $post) {
    // The current user may update the post...
})->middleware('can:update,post');
```

En este ejemplo, estamos pasando al middleware `can` dos argumentos. El primero es el nombre de la acción que deseamos autorizar y el segundo es el parámetro de ruta que deseamos pasar al método de política. En este caso, como estamos usando la [vinculación implícita de modelos](/docs/{{version}}/routing#implicit-binding), se pasará un modelo `App\Models\Post` al método de política. Si el usuario no está autorizado a realizar la acción determinada, el middleware devolverá una respuesta HTTP con un código de estado 403.

Por comodidad, también puedes adjuntar el middleware `can` a tu ruta usando el método `can`:

```php
use App\Models\Post;

Route::put('/post/{post}', function (Post $post) {
    // The current user may update the post...
})->can('update', 'post');
```

Si estás usando [atributos de middleware de controlador](/docs/{{version}}/controllers#middleware-attributes), puedes aplicar el middleware `can` mediante el atributo `Authorize`:

```php
use Illuminate\Routing\Attributes\Controllers\Authorize;

#[Authorize('update', 'post')]
public function update(Post $post)
{
    // The current user may update the post...
}
```

<a name="middleware-actions-that-dont-require-models"></a>
#### Acciones que no requieren modelos

De nuevo, algunos métodos de política como `create` no requieren una instancia de modelo. En estas situaciones, puedes pasar un nombre de clase al middleware. El nombre de clase se usará para determinar qué política usar al autorizar la acción:

```php
Route::post('/post', function () {
    // The current user may create posts...
})->middleware('can:create,App\Models\Post');
```

Especificar el nombre completo de la clase dentro de una definición de middleware en forma de cadena puede resultar engorroso. Por esa razón, puedes optar por adjuntar el middleware `can` a tu ruta usando el método `can`:

```php
use App\Models\Post;

Route::post('/post', function () {
    // The current user may create posts...
})->can('create', Post::class);
```

<a name="via-blade-templates"></a>
### A través de plantillas Blade

Al escribir plantillas Blade, es posible que desees mostrar una parte de la página solo si el usuario está autorizado a realizar una acción determinada. Por ejemplo, es posible que desees mostrar un formulario de actualización para una publicación de blog solo si el usuario puede actualizar realmente la publicación. En esta situación, puedes usar las directivas `@can` y `@cannot`:

```blade
@can('update', $post)
    <!-- The current user can update the post... -->
@elsecan('create', App\Models\Post::class)
    <!-- The current user can create new posts... -->
@else
    <!-- ... -->
@endcan

@cannot('update', $post)
    <!-- The current user cannot update the post... -->
@elsecannot('create', App\Models\Post::class)
    <!-- The current user cannot create new posts... -->
@endcannot
```

Estas directivas son atajos prácticos para escribir sentencias `@if` y `@unless`. Las sentencias `@can` y `@cannot` anteriores corresponden a las siguientes sentencias:

```blade
@if (Auth::user()->can('update', $post))
    <!-- The current user can update the post... -->
@endif

@unless (Auth::user()->can('update', $post))
    <!-- The current user cannot update the post... -->
@endunless
```

También puedes determinar si un usuario está autorizado a realizar cualquier acción de un arreglo de acciones determinado. Para lograrlo, usa la directiva `@canany`:

```blade
@canany(['update', 'view', 'delete'], $post)
    <!-- The current user can update, view, or delete the post... -->
@elsecanany(['create'], \App\Models\Post::class)
    <!-- The current user can create a post... -->
@endcanany
```

<a name="blade-actions-that-dont-require-models"></a>
#### Acciones que no requieren modelos

Como la mayoría de los demás métodos de autorización, puedes pasar un nombre de clase a las directivas `@can` y `@cannot` si la acción no requiere una instancia de modelo:

```blade
@can('create', App\Models\Post::class)
    <!-- The current user can create posts... -->
@endcan

@cannot('create', App\Models\Post::class)
    <!-- The current user can't create posts... -->
@endcannot
```

<a name="supplying-additional-context"></a>
### Proporcionar contexto adicional

Al autorizar acciones usando políticas, puedes pasar un arreglo como segundo argumento a las diversas funciones de autorización y funciones auxiliares. El primer elemento del arreglo se usará para determinar qué política debe invocarse, mientras que el resto de los elementos del arreglo se pasan como parámetros al método de política y pueden usarse para contexto adicional al tomar decisiones de autorización. Por ejemplo, considera la siguiente definición de método de `PostPolicy` que contiene un parámetro `$category` adicional:

```php
/**
 * Determine if the given post can be updated by the user.
 */
public function update(User $user, Post $post, int $category): bool
{
    return $user->id === $post->user_id &&
           $user->canUpdateCategory($category);
}
```

Al intentar determinar si el usuario autenticado puede actualizar una publicación determinada, podemos invocar este método de política así:

```php
/**
 * Update the given blog post.
 *
 * @throws \Illuminate\Auth\Access\AuthorizationException
 */
public function update(Request $request, Post $post): RedirectResponse
{
    Gate::authorize('update', [$post, $request->category]);

    // El usuario actual puede actualizar la publicación de blog

    return redirect('/posts');
}
```

<a name="authorization-and-inertia"></a>
## Autorización e Inertia

Aunque la autorización siempre debe gestionarse en el servidor, a menudo puede resultar conveniente proporcionar a tu aplicación de frontend datos de autorización para representar correctamente la interfaz de usuario de tu aplicación. Laravel no define una convención obligatoria para exponer información de autorización a un frontend basado en Inertia.

Sin embargo, si estás usando uno de los [kits de inicio](/docs/{{version}}/starter-kits) de Laravel basados en Inertia, tu aplicación ya contiene un middleware `HandleInertiaRequests`. Dentro del método `share` de este middleware, puedes devolver datos compartidos que se proporcionarán a todas las páginas de Inertia de tu aplicación. Estos datos compartidos pueden servir como un lugar conveniente para definir la información de autorización del usuario:

```php
<?php

namespace App\Http\Middleware;

use App\Models\Post;
use Illuminate\Http\Request;
use Inertia\Middleware;

class HandleInertiaRequests extends Middleware
{
    // ...

    /**
     * Definir los props que se comparten de forma predeterminada
     *
     * @return array<string, mixed>
     */
    public function share(Request $request)
    {
        return [
            ...parent::share($request),
            'auth' => [
                'user' => $request->user(),
                'permissions' => [
                    'post' => [
                        'create' => $request->user()->can('create', Post::class),
                    ],
                ],
            ],
        ];
    }
}
```
