# Enrutamiento

- [Enrutamiento básico](#basic-routing)
    - [Los archivos de rutas predeterminados](#the-default-route-files)
    - [Rutas de redirección](#redirect-routes)
    - [Rutas de vista](#view-routes)
    - [Listado de rutas](#listing-your-routes)
    - [Personalización del enrutamiento](#routing-customization)
- [Parámetros de ruta](#route-parameters)
    - [Parámetros obligatorios](#required-parameters)
    - [Parámetros opcionales](#parameters-optional-parameters)
    - [Restricciones de expresión regular](#parameters-regular-expression-constraints)
- [Rutas con nombre](#named-routes)
- [Grupos de rutas](#route-groups)
    - [Middleware](#route-group-middleware)
    - [Controladores](#route-group-controllers)
    - [Enrutamiento de subdominio](#route-group-subdomain-routing)
    - [Prefijos de ruta](#route-group-prefixes)
    - [Prefijos de nombre de ruta](#route-group-name-prefixes)
- [Vinculación de modelos de ruta](#route-model-binding)
    - [Vinculación implícita](#implicit-binding)
    - [Vinculación implícita de Enum](#implicit-enum-binding)
    - [Vinculación explícita](#explicit-binding)
- [Rutas de respaldo](#fallback-routes)
- [Limitación de tasa](#rate-limiting)
    - [Definición de limitadores de tasa](#defining-rate-limiters)
    - [Adjuntar limitadores de tasa a las rutas](#attaching-rate-limiters-to-routes)
- [Suplantación del método del formulario](#form-method-spoofing)
- [Acceso a la ruta actual](#accessing-the-current-route)
- [Uso compartido de recursos entre orígenes (CORS)](#cors)
- [Caché de rutas](#route-caching)

<a name="basic-routing"></a>
## Enrutamiento básico

Las rutas más básicas de Laravel aceptan una URI y un closure, lo que ofrece una forma muy simple y expresiva de definir rutas y comportamiento sin archivos de configuración de enrutamiento complicados:

```php
use Illuminate\Support\Facades\Route;

Route::get('/greeting', function () {
    return 'Hello World';
});
```

<a name="the-default-route-files"></a>
### Los archivos de rutas predeterminados

Todas las rutas de Laravel se definen en los archivos de rutas, que se encuentran en el directorio `routes`. Laravel carga automáticamente estos archivos utilizando la configuración especificada en el archivo `bootstrap/app.php` de su aplicación. El archivo `routes/web.php` define las rutas destinadas a la interfaz web. A estas rutas se les asigna el `web` [grupo de middleware](/docs/{{version}}/middleware#laravels-default-middleware-groups), que ofrece funciones como el estado de sesión y la protección CSRF.

En la mayoría de las aplicaciones, comenzará definiendo rutas en el archivo `routes/web.php`. Se puede acceder a las rutas definidas en `routes/web.php` ingresando la URL de la ruta definida en el navegador. Por ejemplo, se puede acceder a la siguiente ruta navegando a `http://example.com/user` en el navegador:

```php
use App\Http\Controllers\UserController;

Route::get('/user', [UserController::class, 'index']);
```

<a name="api-routes"></a>
#### Rutas de API

Si su aplicación también ofrecerá una API sin estado, puede habilitar el enrutamiento de API utilizando el comando Artisan `install:api`:

```shell
php artisan install:api
```

El comando `install:api` instala [Laravel Sanctum](/docs/{{version}}/sanctum), que proporciona un protector de autenticación con token de API sólido y sencillo que se puede utilizar para autenticar a consumidores de API de terceros, SPA o aplicaciones para dispositivos móviles. Además, el comando `install:api` crea el archivo `routes/api.php`:

```php
Route::get('/user', function (Request $request) {
    return $request->user();
})->middleware('auth:sanctum');
```

Por supuesto, puede omitir el middleware `auth:sanctum` en las rutas a las que se debe poder acceder públicamente.

Las rutas en `routes/api.php` no tienen estado y se asignan al [grupo de middleware](/docs/{{version}}/middleware#laravels-default-middleware-groups) `api`. Además, el prefijo de URI `/api` se aplica automáticamente a estas rutas, por lo que no necesita aplicarlo manualmente a cada ruta del archivo. Puede cambiar el prefijo modificando el archivo `bootstrap/app.php` de su aplicación:

```php
->withRouting(
    api: __DIR__.'/../routes/api.php',
    apiPrefix: 'api/admin',
    // ...
)
```

<a name="available-router-methods"></a>
#### Métodos de enrutador disponibles

El enrutador le permite registrar rutas que responden a cualquier verbo HTTP:

```php
Route::get($uri, $callback);
Route::post($uri, $callback);
Route::put($uri, $callback);
Route::patch($uri, $callback);
Route::delete($uri, $callback);
Route::options($uri, $callback);
Route::query($uri, $callback);
```

El método `query` registra una ruta que responde al verbo HTTP `QUERY`, lo que permite a los clientes enviar un cuerpo de solicitud para una consulta. Las rutas `QUERY` en el grupo de middleware `web` están sujetas a la [protección CSRF](/docs/{{version}}/csrf).

A veces puede necesitar registrar una ruta que responda a varios verbos HTTP. Puede hacerlo utilizando el método `match`. O bien, incluso puede registrar una ruta que responda a todos los verbos HTTP, incluido `QUERY`, utilizando el método `any`:

```php
Route::match(['get', 'post'], '/', function () {
    // ...
});

Route::any('/', function () {
    // ...
});
```

> [!NOTE]
> Al definir varias rutas que comparten la misma URI, las rutas que utilizan los métodos `get`, `post`, `put`, `patch`, `delete`, `options` y `query` deben definirse antes que las rutas que utilizan los métodos `any`, `match` y `redirect`. Esto garantiza que la solicitud entrante se corresponda con la ruta correcta.

<a name="dependency-injection"></a>
#### Inyección de dependencias

Puede declarar el tipo de cualquier dependencia que su ruta requiera en la firma de la función de devolución de llamada de su ruta. El [contenedor de servicios](/docs/{{version}}/container) de Laravel resolverá e inyectará automáticamente las dependencias declaradas en la función de devolución de llamada. Por ejemplo, puede indicar mediante tipo la clase `Illuminate\Http\Request` para que la solicitud HTTP actual se inyecte automáticamente en la función de devolución de llamada de su ruta:

```php
use Illuminate\Http\Request;

Route::get('/users', function (Request $request) {
    // ...
});
```

<a name="csrf-protection"></a>
#### Protección CSRF

Recuerde que cualquier formulario HTML que apunte a rutas `POST`, `PUT`, `PATCH` o `DELETE` definidas en el archivo de rutas `web` debe incluir un campo de token CSRF. De lo contrario, la solicitud será rechazada. Puede leer más sobre la protección CSRF en la [documentación de CSRF](/docs/{{version}}/csrf):

```blade
<form method="POST" action="/profile">
    @csrf
    ...
</form>
```

<a name="redirect-routes"></a>
### Rutas de redirección

Si está definiendo una ruta que redirige a otra URI, puede utilizar el método `Route::redirect`. Este método proporciona un acceso directo conveniente para que no tenga que definir una ruta o un controlador completo para redirigir de forma sencilla:

```php
Route::redirect('/here', '/there');
```

De forma predeterminada, `Route::redirect` devuelve un código de estado `302`. Puede personalizar el código de estado utilizando el tercer parámetro opcional:

```php
Route::redirect('/here', '/there', 301);
```

O bien, puede utilizar el método `Route::permanentRedirect` para devolver un código de estado `301`:

```php
Route::permanentRedirect('/here', '/there');
```

> [!WARNING]
> Al utilizar parámetros de ruta en rutas de redirección, Laravel reserva los siguientes parámetros y no se pueden utilizar: `destination` y `status`.

<a name="view-routes"></a>
### Rutas de vista

Si su ruta solo necesita devolver una [vista](/docs/{{version}}/views), puede utilizar el método `Route::view`. Al igual que el método `redirect`, este método proporciona un acceso directo simple para que no tenga que definir una ruta o un controlador completo. El método `view` acepta una URI como primer argumento y un nombre de vista como segundo argumento. Además, puede proporcionar un arreglo de datos para pasar a la vista como tercer argumento opcional:

```php
Route::view('/welcome', 'welcome');

Route::view('/welcome', 'welcome', ['name' => 'Taylor']);
```

> [!WARNING]
> Al utilizar parámetros de ruta en rutas de vista, Laravel reserva los siguientes parámetros y no se pueden utilizar: `view`, `data`, `status` y `headers`.

<a name="listing-your-routes"></a>
### Listado de rutas

El comando Artisan `route:list` puede proporcionar fácilmente una descripción general de todas las rutas definidas por su aplicación:

```shell
php artisan route:list
```

De forma predeterminada, el middleware de ruta asignado a cada ruta no se mostrará en la salida de `route:list`; sin embargo, puede indicar a Laravel que muestre el middleware de ruta y los nombres de los grupos de middleware agregando la opción `-v` al comando:

```shell
php artisan route:list -v

# Expand middleware groups...
php artisan route:list -vv
```

También puede indicar a Laravel que solo muestre las rutas cuya URI contenga una cadena determinada:

```shell
php artisan route:list --path=api
```

Además, puede indicar a Laravel que oculte cualquier ruta definida por paquetes de terceros proporcionando la opción `--except-vendor` al ejecutar el comando `route:list`:

```shell
php artisan route:list --except-vendor
```

Del mismo modo, también puede indicar a Laravel que solo muestre las rutas definidas por paquetes de terceros proporcionando la opción `--only-vendor` al ejecutar el comando `route:list`:

```shell
php artisan route:list --only-vendor
```

<a name="routing-customization"></a>
### Personalización del enrutamiento

De forma predeterminada, el archivo `bootstrap/app.php` configura y carga las rutas de su aplicación:

```php
<?php

use Illuminate\Foundation\Application;

return Application::configure(basePath: dirname(__DIR__))
    ->withRouting(
        web: __DIR__.'/../routes/web.php',
        commands: __DIR__.'/../routes/console.php',
        health: '/up',
    )->create();
```

Sin embargo, a veces puede querer definir un archivo completamente nuevo para contener un subconjunto de las rutas de su aplicación. Para lograrlo, puede proporcionar una clausura `then` al método `withRouting`. Dentro de esta clausura, puede registrar cualquier ruta adicional que sea necesaria para su aplicación:

```php
use Illuminate\Support\Facades\Route;

->withRouting(
    web: __DIR__.'/../routes/web.php',
    commands: __DIR__.'/../routes/console.php',
    health: '/up',
    then: function () {
        Route::middleware('api')
            ->prefix('webhooks')
            ->name('webhooks.')
            ->group(base_path('routes/webhooks.php'));
    },
)
```

O bien, incluso puede tomar el control completo del registro de rutas proporcionando una clausura `using` al método `withRouting`. Cuando se pasa este argumento, el framework no registrará ninguna ruta HTTP y usted será responsable de registrar manualmente todas las rutas:

```php
use Illuminate\Support\Facades\Route;

->withRouting(
    commands: __DIR__.'/../routes/console.php',
    using: function () {
        Route::middleware('api')
            ->prefix('api')
            ->group(base_path('routes/api.php'));

        Route::middleware('web')
            ->group(base_path('routes/web.php'));
    },
)
```

<a name="route-parameters"></a>
## Parámetros de ruta

<a name="required-parameters"></a>
### Parámetros obligatorios

A veces necesitará capturar segmentos de la URI dentro de su ruta. Por ejemplo, puede necesitar capturar el ID de un usuario desde la URL. Puede hacerlo definiendo parámetros de ruta:

```php
Route::get('/user/{id}', function (string $id) {
    return 'User '.$id;
});
```

Puede definir tantos parámetros de ruta como requiera su ruta:

```php
Route::get('/posts/{post}/comments/{comment}', function (string $postId, string $commentId) {
    // ...
});
```

Los parámetros de ruta siempre están entre llaves `{}` y deben estar formados por caracteres alfabéticos. Los guiones bajos (`_`) también son aceptables dentro de los nombres de los parámetros de ruta. Los parámetros de ruta se inyectan en las funciones de devolución de llamada / controladores de ruta según su orden: los nombres de los argumentos de la función de devolución de llamada / controlador de ruta no importan.

<a name="parameters-and-dependency-injection"></a>
#### Parámetros e inyección de dependencias

Si su ruta tiene dependencias que desea que el contenedor de servicios de Laravel inyecte automáticamente en la función de devolución de llamada de su ruta, debe enumerar los parámetros de su ruta después de sus dependencias:

```php
use Illuminate\Http\Request;

Route::get('/user/{id}', function (Request $request, string $id) {
    return 'User '.$id;
});
```

<a name="parameters-optional-parameters"></a>
### Parámetros opcionales

Ocasionalmente puede necesitar especificar un parámetro de ruta que no siempre podría estar presente en la URI. Puede hacerlo colocando una marca `?` después del nombre del parámetro. Asegúrese de darle a la variable correspondiente de la ruta un valor predeterminado:

```php
Route::get('/user/{name?}', function (?string $name = null) {
    return $name;
});

Route::get('/user/{name?}', function (?string $name = 'John') {
    return $name;
});
```

<a name="parameters-regular-expression-constraints"></a>
### Restricciones de expresión regular

Puede restringir el formato de sus parámetros de ruta utilizando el método `where` en una instancia de ruta. El método `where` acepta el nombre del parámetro y una expresión regular que define cómo debe restringirse el parámetro:

```php
Route::get('/user/{name}', function (string $name) {
    // ...
})->where('name', '[A-Za-z]+');

Route::get('/user/{id}', function (string $id) {
    // ...
})->where('id', '[0-9]+');

Route::get('/user/{id}/{name}', function (string $id, string $name) {
    // ...
})->where(['id' => '[0-9]+', 'name' => '[a-z]+']);
```

Para mayor comodidad, los métodos `whereNumber`, `whereAlpha`, `whereAlphaNumeric`, `whereUuid`, `whereUlid` y `whereIn` agregan restricciones de patrón comunes a sus rutas:

```php
Route::get('/user/{id}/{name}', function (string $id, string $name) {
    // ...
})->whereNumber('id')->whereAlpha('name');

Route::get('/user/{name}', function (string $name) {
    // ...
})->whereAlphaNumeric('name');

Route::get('/user/{id}', function (string $id) {
    // ...
})->whereUuid('id');

Route::get('/user/{id}', function (string $id) {
    // ...
})->whereUlid('id');

Route::get('/category/{category}', function (string $category) {
    // ...
})->whereIn('category', ['movie', 'song', 'painting']);

Route::get('/category/{category}', function (string $category) {
    // ...
})->whereIn('category', CategoryEnum::cases());
```

Si la solicitud entrante no coincide con las restricciones de patrón de la ruta, se devolverá una respuesta HTTP 404.

<a name="parameters-global-constraints"></a>
#### Restricciones globales

Si desea que un parámetro de ruta esté siempre restringido por una expresión regular dada, puede utilizar el método `pattern`. Debe definir estos patrones en el método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación:

```php
use Illuminate\Support\Facades\Route;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Route::pattern('id', '[0-9]+');
}
```

Una vez definido el patrón, se aplica automáticamente a todas las rutas que utilizan ese nombre de parámetro:

```php
Route::get('/user/{id}', function (string $id) {
    // Solo se ejecuta si {id} es numérico
});
```

<a name="parameters-encoded-forward-slashes"></a>
#### Barras inclinadas codificadas

El componente de enrutamiento de Laravel permite que todos los caracteres excepto `/` estén presentes dentro de los valores de los parámetros de ruta. Debe permitir explícitamente que `/` sea parte de su marcador de posición utilizando una expresión regular en una condición `where`:

```php
Route::get('/search/{search}', function (string $search) {
    return $search;
})->where('search', '.*');
```

> [!WARNING]
> Las barras inclinadas codificadas solo son compatibles dentro del último segmento de la ruta.

<a name="named-routes"></a>
## Rutas con nombre

Las rutas con nombre permiten generar cómodamente URL o redirecciones para rutas específicas. Puede especificar un nombre para una ruta encadenando el método `name` a la definición de la ruta:

```php
Route::get('/user/profile', function () {
    // ...
})->name('profile');
```

También puede especificar nombres de ruta para las acciones del controlador:

```php
Route::get(
    '/user/profile',
    [UserProfileController::class, 'show']
)->name('profile');
```

> [!WARNING]
> Los nombres de ruta siempre deben ser únicos.

<a name="generating-urls-to-named-routes"></a>
#### Generación de URL a rutas con nombre

Una vez que haya asignado un nombre a una ruta determinada, puede utilizar el nombre de la ruta al generar URL o redirecciones mediante las funciones auxiliares `route` y `redirect` de Laravel:

```php
// Generating URLs...
$url = route('profile');

// Generating Redirects...
return redirect()->route('profile');

return to_route('profile');
```

Si la ruta con nombre define parámetros, puede pasar los parámetros como segundo argumento a la función `route`. Los parámetros dados se insertarán automáticamente en la URL generada en sus posiciones correctas:

```php
Route::get('/user/{id}/profile', function (string $id) {
    // ...
})->name('profile');

$url = route('profile', ['id' => 1]);
```

Si pasa parámetros adicionales en el arreglo, esos pares clave / valor se agregarán automáticamente a la cadena de consulta de la URL generada:

```php
Route::get('/user/{id}/profile', function (string $id) {
    // ...
})->name('profile');

$url = route('profile', ['id' => 1, 'photos' => 'yes']);

// http://example.com/user/1/profile?photos=yes
```

> [!NOTE]
> A veces, puede desear especificar valores predeterminados generales de la solicitud para los parámetros de URL, como la configuración regional actual. Para lograrlo, puede utilizar el [método URL::defaults](/docs/{{version}}/urls#default-values).

<a name="inspecting-the-current-route"></a>
#### Inspección de la ruta actual

Si desea determinar si la solicitud actual fue enrutada a una ruta con nombre determinada, puede utilizar el método `named` en una instancia de Route. Por ejemplo, puede comprobar el nombre de la ruta actual desde un middleware de ruta:

```php
use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

/**
 * Manejar una solicitud entrante
 *
 * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
 */
public function handle(Request $request, Closure $next): Response
{
    if ($request->route()->named('profile')) {
        // ...
    }

    return $next($request);
}
```

<a name="route-groups"></a>
## Grupos de rutas

Los grupos de rutas le permiten compartir atributos de ruta, como el middleware, entre una gran cantidad de rutas sin necesidad de definir esos atributos en cada ruta individual.

Los grupos anidados intentan "fusionar" de forma inteligente los atributos con su grupo principal. El middleware y las condiciones `where` se fusionan, mientras que los nombres y prefijos se agregan. Los delimitadores de espacio de nombres y las barras en los prefijos de URI se agregan automáticamente donde corresponde.

<a name="route-group-middleware"></a>
### Middleware

Para asignar [middleware](/docs/{{version}}/middleware) a todas las rutas dentro de un grupo, puede utilizar el método `middleware` antes de definir el grupo. El middleware se ejecuta en el orden en que se enumera en el arreglo:

```php
Route::middleware(['first', 'second'])->group(function () {
    Route::get('/', function () {
        // Uses first & second middleware...
    });

    Route::get('/user/profile', function () {
        // Uses first & second middleware...
    });
});
```

<a name="route-group-controllers"></a>
### Controladores

Si todas las rutas de un grupo utilizan el mismo [controlador](/docs/{{version}}/controllers), puede utilizar el método `controller` para definir el controlador común para todas las rutas dentro del grupo. Luego, al definir las rutas, solo necesita proporcionar el método del controlador que invocan:

```php
use App\Http\Controllers\OrderController;

Route::controller(OrderController::class)->group(function () {
    Route::get('/orders/{id}', 'show');
    Route::post('/orders', 'store');
});
```

<a name="route-group-subdomain-routing"></a>
### Enrutamiento de subdominio

Los grupos de rutas también se pueden utilizar para gestionar el enrutamiento de subdominio. A los subdominios se les pueden asignar parámetros de ruta igual que a las URI de ruta, lo que le permite capturar una parte del subdominio para utilizarla en su ruta o controlador. El subdominio se puede especificar llamando al método `domain` antes de definir el grupo:

```php
Route::domain('{account}.example.com')->group(function () {
    Route::get('/user/{id}', function (string $account, string $id) {
        // ...
    });
});
```

<a name="route-group-prefixes"></a>
### Prefijos de ruta

El método `prefix` se puede utilizar para prefijar cada ruta del grupo con una URI dada. Por ejemplo, puede querer prefijar todas las URI de ruta dentro del grupo con `admin`:

```php
Route::prefix('admin')->group(function () {
    Route::get('/users', function () {
        // Matches The "/admin/users" URL
    });
});
```

<a name="route-group-name-prefixes"></a>
### Prefijos de nombre de ruta

El método `name` se puede utilizar para prefijar cada nombre de ruta del grupo con una cadena dada. Por ejemplo, puede querer prefijar los nombres de todas las rutas del grupo con `admin`. La cadena dada se prefija al nombre de la ruta exactamente como se especifica, por lo que nos aseguraremos de proporcionar el carácter `.` final en el prefijo:

```php
Route::name('admin.')->group(function () {
    Route::get('/users', function () {
        // Route assigned name "admin.users"...
    })->name('users');
});
```

<a name="route-model-binding"></a>
## Vinculación de modelos de ruta

Al inyectar un ID de modelo en una ruta o acción de controlador, a menudo consultará la base de datos para recuperar el modelo que corresponde a ese ID. La vinculación de modelos de ruta de Laravel proporciona una forma conveniente de inyectar automáticamente las instancias del modelo directamente en sus rutas. Por ejemplo, en lugar de inyectar el ID de un usuario, puede inyectar la instancia completa del modelo `User` que coincida con el ID dado.

<a name="implicit-binding"></a>
### Vinculación implícita

Laravel resuelve automáticamente los modelos Eloquent definidos en rutas o acciones de controlador cuyos nombres de variable con tipo indicado coinciden con un nombre de segmento de ruta. Por ejemplo:

```php
use App\Models\User;

Route::get('/users/{user}', function (User $user) {
    return $user->email;
});
```

Como la variable `$user` tiene indicado como tipo el modelo Eloquent `App\Models\User` y el nombre de la variable coincide con el segmento de URI `{user}`, Laravel inyectará automáticamente la instancia del modelo que tenga un ID coincidente con el valor correspondiente de la URI de la solicitud. Si no se encuentra una instancia de modelo coincidente en la base de datos, se generará automáticamente una respuesta HTTP 404.

Por supuesto, la vinculación implícita también es posible al utilizar métodos del controlador. Nuevamente, observe que el segmento de URI `{user}` coincide con la variable `$user` del controlador que contiene una indicación de tipo `App\Models\User`:

```php
use App\Http\Controllers\UserController;
use App\Models\User;

// Definición de ruta
Route::get('/users/{user}', [UserController::class, 'show']);

// Controller method definition...
public function show(User $user)
{
    return view('user.profile', ['user' => $user]);
}
```

<a name="implicit-soft-deleted-models"></a>
#### Modelos eliminados de forma lógica

Normalmente, la vinculación implícita de modelos no recuperará modelos que hayan sido [eliminados de forma lógica](/docs/{{version}}/eloquent#soft-deleting). Sin embargo, puede indicar a la vinculación implícita que recupere estos modelos encadenando el método `withTrashed` a la definición de su ruta:

```php
use App\Models\User;

Route::get('/users/{user}', function (User $user) {
    return $user->email;
})->withTrashed();
```

<a name="customizing-the-default-key-name"></a>
#### Personalización de la clave

A veces puede desear resolver modelos Eloquent utilizando una columna distinta de `id`. Para hacerlo, puede especificar la columna en la definición del parámetro de ruta:

```php
use App\Models\Post;

Route::get('/posts/{post:slug}', function (Post $post) {
    return $post;
});
```

Si desea que la vinculación de modelos utilice siempre una columna de base de datos distinta de `id` al recuperar una clase de modelo determinada, puede aplicar el atributo `RouteKey` al modelo Eloquent:

```php
use Illuminate\Database\Eloquent\Attributes\RouteKey;
use Illuminate\Database\Eloquent\Model;

#[RouteKey('slug')]
class Post extends Model
{
    // ...
}
```

<a name="implicit-model-binding-scoping"></a>
#### Claves personalizadas y alcance

Al vincular implícitamente varios modelos Eloquent en una sola definición de ruta, puede desear limitar el segundo modelo Eloquent de modo que deba ser hijo del modelo Eloquent anterior. Por ejemplo, considere esta definición de ruta que recupera una publicación de blog por slug para un usuario específico:

```php
use App\Models\Post;
use App\Models\User;

Route::get('/users/{user}/posts/{post:slug}', function (User $user, Post $post) {
    return $post;
});
```

Al utilizar una vinculación implícita con clave personalizada como parámetro de ruta anidado, Laravel limitará automáticamente la consulta para recuperar el modelo anidado por su padre utilizando convenciones para adivinar el nombre de la relación en el padre. En este caso, se supondrá que el modelo `User` tiene una relación denominada `posts` (la forma plural del nombre del parámetro de ruta) que se puede utilizar para recuperar el modelo `Post`.

Si lo desea, puede indicar a Laravel que limite las vinculaciones "hijas" incluso cuando no se proporciona una clave personalizada. Para hacerlo, puede invocar el método `scopeBindings` al definir su ruta:

```php
use App\Models\Post;
use App\Models\User;

Route::get('/users/{user}/posts/{post}', function (User $user, Post $post) {
    return $post;
})->scopeBindings();
```

O bien, puede indicar a todo un grupo de definiciones de ruta que utilice vinculaciones con alcance:

```php
Route::scopeBindings()->group(function () {
    Route::get('/users/{user}/posts/{post}', function (User $user, Post $post) {
        return $post;
    });
});
```

Del mismo modo, puede indicar explícitamente a Laravel que no limite las vinculaciones invocando el método `withoutScopedBindings`:

```php
Route::get('/users/{user}/posts/{post:slug}', function (User $user, Post $post) {
    return $post;
})->withoutScopedBindings();
```

<a name="customizing-missing-model-behavior"></a>
#### Personalización del comportamiento ante modelos faltantes

Normalmente, se generará una respuesta HTTP 404 si no se encuentra un modelo vinculado implícitamente. Sin embargo, puede personalizar este comportamiento llamando al método `missing` al definir su ruta. El método `missing` acepta una clausura que se invocará si no se encuentra un modelo vinculado implícitamente:

```php
use App\Http\Controllers\LocationsController;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Redirect;

Route::get('/locations/{location:slug}', [LocationsController::class, 'show'])
    ->name('locations.view')
    ->missing(function (Request $request) {
        return Redirect::route('locations.index');
    });
```

<a name="implicit-enum-binding"></a>
### Vinculación implícita de Enum

PHP 8.1 introdujo compatibilidad con los [Enum](https://www.php.net/manual/en/language.enumerations.backed.php). Para complementar esta función, Laravel le permite declarar el tipo de un [Enum respaldado por una cadena](https://www.php.net/manual/en/language.enumerations.backed.php) en la definición de su ruta y Laravel solo invocará la ruta si ese segmento de ruta corresponde a un valor de Enum válido. De lo contrario, se devolverá automáticamente una respuesta HTTP 404. Por ejemplo, dado el siguiente Enum:

```php
<?php

namespace App\Enums;

enum Category: string
{
    case Fruits = 'fruits';
    case People = 'people';
}
```

Puede definir una ruta que solo se invocará si el segmento de ruta `{category}` es `fruits` o `people`. De lo contrario, Laravel devolverá una respuesta HTTP 404:

```php
use App\Enums\Category;
use Illuminate\Support\Facades\Route;

Route::get('/categories/{category}', function (Category $category) {
    return $category->value;
});
```

<a name="explicit-binding"></a>
### Vinculación explícita

No es necesario que utilice la resolución de modelos implícita y basada en convenciones de Laravel para utilizar la vinculación de modelos. También puede definir explícitamente cómo los parámetros de ruta corresponden a los modelos. Para registrar una vinculación explícita, utilice el método `model` del enrutador para especificar la clase de un parámetro determinado. Debe definir sus vinculaciones explícitas de modelos al principio del método `boot` de su clase `AppServiceProvider`:

```php
use App\Models\User;
use Illuminate\Support\Facades\Route;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Route::model('user', User::class);
}
```

A continuación, defina una ruta que contenga un parámetro `{user}`:

```php
use App\Models\User;

Route::get('/users/{user}', function (User $user) {
    // ...
});
```

Como hemos vinculado todos los parámetros `{user}` al modelo `App\Models\User`, se inyectará una instancia de esa clase en la ruta. Así, por ejemplo, una solicitud a `users/1` inyectará la instancia `User` de la base de datos que tenga un ID de `1`.

Si no se encuentra una instancia de modelo coincidente en la base de datos, se generará automáticamente una respuesta HTTP 404.

<a name="customizing-the-resolution-logic"></a>
#### Personalización de la lógica de resolución

Si desea definir su propia lógica de resolución de vinculación de modelos, puede utilizar el método `Route::bind`. La clausura que pasa al método `bind` recibirá el valor del segmento de URI y debe devolver la instancia de la clase que se debe inyectar en la ruta. Nuevamente, esta personalización debe realizarse en el método `boot` del `AppServiceProvider` de su aplicación:

```php
use App\Models\User;
use Illuminate\Support\Facades\Route;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Route::bind('user', function (string $value) {
        return User::where('name', $value)->firstOrFail();
    });
}
```

Como alternativa, puede reemplazar el método `resolveRouteBinding` en su modelo Eloquent. Este método recibirá el valor del segmento de URI y debe devolver la instancia de la clase que se debe inyectar en la ruta:

```php
/**
 * Retrieve the model for a bound value.
 *
 * @param  mixed  $value
 * @param  string|null  $field
 * @return \Illuminate\Database\Eloquent\Model|null
 */
public function resolveRouteBinding($value, $field = null)
{
    return $this->where('name', $value)->firstOrFail();
}
```

Si una ruta está utilizando la [vinculación implícita con alcance](#implicit-model-binding-scoping), se utilizará el método `resolveChildRouteBinding` para resolver la vinculación hija del modelo padre:

```php
/**
 * Retrieve the child model for a bound value.
 *
 * @param  string  $childType
 * @param  mixed  $value
 * @param  string|null  $field
 * @return \Illuminate\Database\Eloquent\Model|null
 */
public function resolveChildRouteBinding($childType, $value, $field)
{
    return parent::resolveChildRouteBinding($childType, $value, $field);
}
```

<a name="fallback-routes"></a>
## Rutas de respaldo

Utilizando el método `Route::fallback`, puede definir una ruta que se ejecutará cuando ninguna otra ruta coincida con la solicitud entrante. Normalmente, las solicitudes no gestionadas renderizarán automáticamente una página "404" mediante el manejador de excepciones de su aplicación. Sin embargo, como normalmente definiría la ruta `fallback` dentro de su archivo `routes/web.php`, todo el middleware del grupo de middleware `web` se aplicará a la ruta. Puede agregar middleware adicional a esta ruta según sea necesario:

```php
Route::fallback(function () {
    // ...
});
```

<a name="rate-limiting"></a>
## Limitación de tasa

<a name="defining-rate-limiters"></a>
### Definición de limitadores de tasa

Laravel incluye servicios de limitación de tasa potentes y personalizables que puede utilizar para restringir la cantidad de tráfico de una ruta o grupo de rutas determinado. Para comenzar, debe definir configuraciones de limitadores de tasa que satisfagan las necesidades de su aplicación.

Los limitadores de tasa se pueden definir dentro del método `boot` de la clase `App\Providers\AppServiceProvider` de su aplicación:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    RateLimiter::for('api', function (Request $request) {
        return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
    });
}
```

Los limitadores de tasa se definen utilizando el método `for` de la fachada `RateLimiter`. El método `for` acepta un nombre de limitador de tasa y una clausura que devuelve la configuración de límite que debe aplicarse a las rutas asignadas al limitador de tasa. Las configuraciones de límite son instancias de la clase `Illuminate\Cache\RateLimiting\Limit`. Esta clase contiene métodos "builder" útiles para que pueda definir rápidamente su límite. El nombre del limitador de tasa puede ser cualquier cadena que desee:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    RateLimiter::for('global', function (Request $request) {
        return Limit::perMinute(1000);
    });
}
```

Si la solicitud entrante supera el límite de tasa especificado, Laravel devolverá automáticamente una respuesta con un código de estado HTTP 429. Si desea definir una respuesta personalizada que se devuelva cuando se supere un límite de tasa, puede utilizar el método `response`:

```php
RateLimiter::for('global', function (Request $request) {
    return Limit::perMinute(1000)->response(function (Request $request, array $headers) {
        return response('Custom response...', 429, $headers);
    });
});
```

Como las funciones de devolución de llamada del limitador de tasa reciben la instancia de solicitud HTTP entrante, puede construir el límite de tasa adecuado dinámicamente según la solicitud entrante o el usuario autenticado:

```php
RateLimiter::for('uploads', function (Request $request) {
    return $request->user()?->vipCustomer()
        ? Limit::none()
        : Limit::perHour(10);
});
```

<a name="segmenting-rate-limits"></a>
#### Segmentación de límites de tasa

A veces puede desear segmentar los límites de tasa por un valor arbitrario. Por ejemplo, puede desear permitir que los usuarios accedan a una ruta determinada 100 veces por minuto por dirección IP. Para lograrlo, puede utilizar el método `by` al construir su límite de tasa:

```php
RateLimiter::for('uploads', function (Request $request) {
    return $request->user()->vipCustomer()
        ? Limit::none()
        : Limit::perMinute(100)->by($request->ip());
});
```

Para ilustrar esta función utilizando otro ejemplo, podemos limitar el acceso a la ruta a 100 veces por minuto por ID de usuario autenticado o 10 veces por minuto por dirección IP para invitados:

```php
RateLimiter::for('uploads', function (Request $request) {
    return $request->user()
        ? Limit::perMinute(100)->by($request->user()->id)
        : Limit::perMinute(10)->by($request->ip());
});
```

<a name="multiple-rate-limits"></a>
#### Varios límites de tasa

Si es necesario, puede devolver un arreglo de límites de tasa para una configuración de limitador de tasa determinada. Cada límite de tasa se evaluará para la ruta según el orden en que se coloquen dentro del arreglo:

```php
RateLimiter::for('login', function (Request $request) {
    return [
        Limit::perMinute(500),
        Limit::perMinute(3)->by($request->input('email')),
    ];
});
```

Si está asignando varios límites de tasa segmentados por valores `by` idénticos, debe asegurarse de que cada valor `by` sea único. La forma más fácil de lograrlo es prefijar los valores dados al método `by`:

```php
RateLimiter::for('uploads', function (Request $request) {
    return [
        Limit::perMinute(10)->by('minute:'.$request->user()->id),
        Limit::perDay(1000)->by('day:'.$request->user()->id),
    ];
});
```

<a name="response-base-rate-limiting"></a>
#### Limitación de tasa basada en la respuesta

Además de limitar la tasa de las solicitudes entrantes, Laravel le permite limitar la tasa según la respuesta utilizando el método `after`. Esto es útil cuando solo desea incluir determinadas respuestas en el cómputo del límite de tasa, como errores de validación, respuestas 404 u otros códigos de estado HTTP específicos.

El método `after` acepta una clausura que recibe la respuesta y debe devolver `true` si la respuesta debe incluirse en el cómputo del límite de tasa, o `false` si debe ignorarse. Esto es especialmente útil para prevenir ataques de enumeración limitando las respuestas 404 consecutivas, o para permitir que los usuarios reintenten solicitudes que no superan la validación sin agotar su límite de tasa en un endpoint que solo debe limitar las operaciones exitosas:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;
use Symfony\Component\HttpFoundation\Response;

RateLimiter::for('resource-not-found', function (Request $request) {
    return Limit::perMinute(10)
        ->by($request->user()?->id ?: $request->ip())
        ->after(function (Response $response) {
            // Contar solo las respuestas 404 en el límite de velocidad para evitar la enumeración
            return $response->status() === 404;
        });
});
```

<a name="attaching-rate-limiters-to-routes"></a>
### Adjuntar limitadores de tasa a las rutas

Los limitadores de tasa se pueden adjuntar a rutas o grupos de rutas utilizando el [middleware](/docs/{{version}}/middleware) `throttle`. El middleware throttle acepta el nombre del limitador de tasa que desea asignar a la ruta:

```php
Route::middleware(['throttle:uploads'])->group(function () {
    Route::post('/audio', function () {
        // ...
    });

    Route::post('/video', function () {
        // ...
    });
});
```

<a name="throttling-with-redis"></a>
#### Limitación con Redis

De forma predeterminada, el middleware `throttle` está asignado a la clase `Illuminate\Routing\Middleware\ThrottleRequests`. Sin embargo, si está utilizando Redis como controlador de caché de su aplicación, puede desear indicar a Laravel que utilice Redis para gestionar la limitación de tasa. Para hacerlo, debe utilizar el método `throttleWithRedis` en el archivo `bootstrap/app.php` de su aplicación. Este método asigna el middleware `throttle` a la clase de middleware `Illuminate\Routing\Middleware\ThrottleRequestsWithRedis`:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->throttleWithRedis();
    // ...
})
```

<a name="form-method-spoofing"></a>
## Suplantación del método del formulario

Los formularios HTML no admiten acciones `PUT`, `PATCH` o `DELETE`. Por lo tanto, al definir rutas `PUT`, `PATCH` o `DELETE` que se llamarán desde un formulario HTML, necesitará agregar un campo oculto `_method` al formulario. El valor enviado con el campo `_method` se utilizará como método de solicitud HTTP:

```blade
<form action="/example" method="POST">
    <input type="hidden" name="_method" value="PUT">
    <input type="hidden" name="_token" value="{{ csrf_token() }}">
</form>
```

Para mayor comodidad, puede utilizar la [directiva Blade](/docs/{{version}}/blade) `@method` para generar el campo de entrada `_method`:

```blade
<form action="/example" method="POST">
    @method('PUT')
    @csrf
</form>
```

<a name="accessing-the-current-route"></a>
## Acceso a la ruta actual

Puede utilizar los métodos `current`, `currentRouteName` y `currentRouteAction` en la fachada `Route` para acceder a información sobre la ruta que gestiona la solicitud entrante:

```php
use Illuminate\Support\Facades\Route;

$route = Route::current(); // Illuminate\Routing\Route
$name = Route::currentRouteName(); // string
$action = Route::currentRouteAction(); // string
```

Puede consultar la documentación de la API tanto de la [clase subyacente de la fachada Route](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Router.html) como de la [instancia de Route](https://api.laravel.com/docs/{{version}}/Illuminate/Routing/Route.html) para revisar todos los métodos disponibles en las clases del enrutador y de la ruta.

<a name="cors"></a>
## Uso compartido de recursos entre orígenes (CORS)

Laravel puede responder automáticamente a las solicitudes HTTP CORS `OPTIONS` con los valores que configure. El [middleware](/docs/{{version}}/middleware) `HandleCors`, que se incluye automáticamente en la pila global de middleware de su aplicación, gestionará automáticamente las solicitudes `OPTIONS`.

A veces, puede necesitar personalizar los valores de configuración de CORS para su aplicación. Puede hacerlo publicando el archivo de configuración `cors` utilizando el comando Artisan `config:publish`:

```shell
php artisan config:publish cors
```

Este comando colocará un archivo de configuración `cors.php` dentro del directorio `config` de su aplicación.

> [!NOTE]
> Para obtener más información sobre CORS y los encabezados CORS, consulte la [documentación web de MDN sobre CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS#The_HTTP_response_headers).

<a name="route-caching"></a>
## Caché de rutas

Al implementar su aplicación en producción, debe aprovechar la caché de rutas de Laravel. Utilizar la caché de rutas reducirá drásticamente la cantidad de tiempo que se tarda en registrar todas las rutas de su aplicación. Para generar una caché de rutas, ejecute el comando Artisan `route:cache`:

```shell
php artisan route:cache
```

Después de ejecutar este comando, su archivo de rutas en caché se cargará en cada solicitud. Recuerde que, si agrega alguna ruta nueva, necesitará generar una caché de rutas nueva. Debido a esto, solo debe ejecutar el comando `route:cache` durante la implementación de su proyecto.

Puede utilizar el comando `route:clear` para borrar la caché de rutas:

```shell
php artisan route:clear
```
