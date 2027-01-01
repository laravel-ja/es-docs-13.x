# Controladores

- [Introducción](#introduction)
- [Escritura de controladores](#writing-controllers)
    - [Controladores básicos](#basic-controllers)
    - [Controladores de una sola acción](#single-action-controllers)
- [Middleware de controlador](#controller-middleware)
    - [Atributos de middleware](#middleware-attributes)
    - [Atributos de autorización](#authorization-attributes)
- [Controladores de recursos](#resource-controllers)
    - [Rutas parciales de recursos](#restful-partial-resource-routes)
    - [Recursos anidados](#restful-nested-resources)
    - [Nombrar las rutas de recursos](#restful-naming-resource-routes)
    - [Nombrar los parámetros de ruta de recurso](#restful-naming-resource-route-parameters)
    - [Delimitación de las rutas de recursos](#restful-scoping-resource-routes)
    - [Localización de los URI de recursos](#restful-localizing-resource-uris)
    - [Ampliación de los controladores de recursos](#restful-supplementing-resource-controllers)
    - [Controladores de recursos singleton](#singleton-resource-controllers)
    - [Middleware y controladores de recursos](#middleware-and-resource-controllers)
- [Inyección de dependencias y controladores](#dependency-injection-and-controllers)

<a name="introduction"></a>
## Introducción

En lugar de definir toda la lógica de gestión de solicitudes como closures en los archivos de rutas, es posible que desee organizar este comportamiento utilizando clases «controlador». Los controladores pueden agrupar la lógica relacionada con la gestión de solicitudes en una sola clase. Por ejemplo, una clase `UserController` podría gestionar todas las solicitudes entrantes relacionadas con los usuarios, incluido mostrar, crear, actualizar y eliminar usuarios. Por defecto, los controladores se almacenan en el directorio `app/Http/Controllers`.

<a name="writing-controllers"></a>
## Escritura de controladores

<a name="basic-controllers"></a>
### Controladores básicos

Para generar rápidamente un nuevo controlador, puede ejecutar el comando Artisan `make:controller`. Por defecto, todos los controladores de su aplicación se almacenan en el directorio `app/Http/Controllers`:

```shell
php artisan make:controller UserController
```

A continuación, se muestra un ejemplo de un controlador básico. Un controlador puede tener cualquier cantidad de métodos públicos que responderán a las solicitudes HTTP entrantes:

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Mostrar el perfil de un usuario indicado
     */
    public function show(string $id): View
    {
        return view('user.profile', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

Una vez que haya escrito una clase y un método de controlador, puede definir una ruta al método del controlador de la siguiente manera:

```php
use App\Http\Controllers\UserController;

Route::get('/user/{id}', [UserController::class, 'show']);
```

Cuando una solicitud entrante coincide con el URI de ruta especificado, se invocará el método `show` de la clase `App\Http\Controllers\UserController` y los parámetros de ruta se pasarán al método.

> [!NOTE]
> Los controladores no **están obligados** a extender una clase base. Sin embargo, a veces resulta conveniente extender una clase base de controlador que contenga métodos que deberían compartirse entre todos los controladores.

<a name="single-action-controllers"></a>
### Controladores de una sola acción

Si una acción de controlador es especialmente compleja, podría resultarle conveniente dedicar una clase de controlador completa a esa única acción. Para lograrlo, puede definir un único método `__invoke` dentro del controlador:

```php
<?php

namespace App\Http\Controllers;

class ProvisionServer extends Controller
{
    /**
     * Provision a new web server.
     */
    public function __invoke()
    {
        // ...
    }
}
```

Al registrar rutas para controladores de una sola acción, no necesita especificar un método de controlador. En su lugar, simplemente puede pasar el nombre del controlador al enrutador:

```php
use App\Http\Controllers\ProvisionServer;

Route::post('/server', ProvisionServer::class);
```

Puede generar un controlador invocable utilizando la opción `--invokable` del comando Artisan `make:controller`:

```shell
php artisan make:controller ProvisionServer --invokable
```

> [!NOTE]
> Los stubs de controlador pueden personalizarse utilizando la [publicación de stubs](/docs/{{version}}/artisan#stub-customization).

<a name="controller-middleware"></a>
## Middleware de controlador

El [middleware](/docs/{{version}}/middleware) puede asignarse a las rutas del controlador en los archivos de rutas:

```php
Route::get('/profile', [UserController::class, 'show'])->middleware('auth');
```

O puede resultarle conveniente especificar el middleware dentro de la clase del controlador. Para hacerlo, su controlador debe implementar la interfaz `HasMiddleware`, la cual establece que el controlador debe tener un método estático `middleware`. Desde este método, puede devolver un arreglo de middleware que debería aplicarse a las acciones del controlador:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Routing\Controllers\HasMiddleware;
use Illuminate\Routing\Controllers\Middleware;

class UserController implements HasMiddleware
{
    /**
     * Get the middleware that should be assigned to the controller.
     */
    public static function middleware(): array
    {
        return [
            'auth',
            new Middleware('log', only: ['index']),
            new Middleware('subscribed', except: ['store']),
        ];
    }

    // ...
}
```

También puede definir el middleware del controlador como cierres, lo cual ofrece una forma conveniente de definir un middleware en línea sin escribir una clase de middleware completa:

```php
use Closure;
use Illuminate\Http\Request;

/**
 * Get the middleware that should be assigned to the controller.
 */
public static function middleware(): array
{
    return [
        function (Request $request, Closure $next) {
            return $next($request);
        },
    ];
}
```

<a name="middleware-attributes"></a>
### Atributos de middleware

También puede asignar middleware a los controladores utilizando atributos de PHP:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
#[Middleware('log', only: ['index'])]
#[Middleware('subscribed', except: ['store'])]
class UserController
{
    // ...
}
```

También puede colocar atributos de middleware en métodos individuales del controlador. El middleware asignado a los métodos se combinará con el middleware asignado en el nivel de clase:

```php
<?php

namespace App\Http\Controllers;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
class UserController
{
    #[Middleware('log')]
    #[Middleware('subscribed')]
    public function index()
    {
        // ...
    }

    #[Middleware(static function (Request $request, Closure $next) {
        // ...

        return $next($request);
    })]
    public function store()
    {
        // ...
    }
}
```

Para excluir middleware de un controlador o de métodos individuales del controlador, utilice el atributo `WithoutMiddleware`. Puede utilizar los argumentos `only` y `except` para limitar un atributo a nivel de clase a métodos particulares del controlador:

```php
<?php

namespace App\Http\Controllers;

use App\Http\Middleware\EnsureTokenIsValid;
use Illuminate\Routing\Attributes\Controllers\WithoutMiddleware;

#[WithoutMiddleware('subscribed', except: ['index'])]
class UserController
{
    #[WithoutMiddleware(EnsureTokenIsValid::class)]
    public function index()
    {
        // ...
    }

    public function show()
    {
        // ...
    }
}
```

Los controladores hijos heredan los atributos `WithoutMiddleware` de clase. El atributo solo puede eliminar middleware de ruta y no se aplica al [middleware global](/docs/{{version}}/middleware#global-middleware).

<a name="authorization-attributes"></a>
### Atributos de autorización

Si está autorizando acciones de controlador mediante políticas, puede utilizar el atributo `Authorize` como un acceso directo conveniente al middleware `can`:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Comment;
use App\Models\Post;
use Illuminate\Routing\Attributes\Controllers\Authorize;

class CommentController
{
    #[Authorize('create', [Comment::class, 'post'])]
    public function store(Post $post)
    {
        // ...
    }

    #[Authorize('delete', 'comment')]
    public function destroy(Comment $comment)
    {
        // ...
    }
}
```

El primer argumento es la capacidad que desea autorizar. El segundo argumento es la clase del modelo, el parámetro de ruta o los parámetros que deberían pasarse a la política.

<a name="resource-controllers"></a>
## Controladores de recursos

Si piensa en cada modelo Eloquent de su aplicación como un «recurso», es habitual realizar los mismos conjuntos de acciones sobre cada recurso de su aplicación. Por ejemplo, imagine que su aplicación contiene un modelo `Photo` y un modelo `Movie`. Es probable que los usuarios puedan crear, leer, actualizar o eliminar estos recursos.

Debido a este caso de uso común, el enrutamiento de recursos de Laravel asigna las rutas típicas de creación, lectura, actualización y eliminación («CRUD») a un controlador con una sola línea de código. Para empezar, puede utilizar la opción `--resource` del comando Artisan `make:controller` para crear rápidamente un controlador que gestione estas acciones:

```shell
php artisan make:controller PhotoController --resource
```

Este comando generará un controlador en `app/Http/Controllers/PhotoController.php`. El controlador contendrá un método para cada una de las operaciones de recurso disponibles. A continuación, puede registrar una ruta de recurso que apunte al controlador:

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class);
```

Esta única declaración de ruta crea múltiples rutas para gestionar una variedad de acciones sobre el recurso. El controlador generado ya tendrá métodos definidos para cada una de estas acciones. Recuerde que siempre puede obtener una visión general rápida de las rutas de su aplicación ejecutando el comando Artisan `route:list`.

Incluso puede registrar muchos controladores de recursos a la vez pasando un arreglo al método `resources`:

```php
Route::resources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

El método `softDeletableResources` registra muchos controladores de recursos que utilizan el método `withTrashed` en todos los casos:

```php
Route::softDeletableResources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

<a name="actions-handled-by-resource-controllers"></a>
#### Acciones gestionadas por los controladores de recursos

<div class="overflow-auto">

| Verbo     | URI                    | Acción  | Nombre de ruta |
| --------- | ---------------------- | ------- | -------------- |
| GET       | `/photos`              | index   | photos.index   |
| GET       | `/photos/create`       | create  | photos.create  |
| POST      | `/photos`              | store   | photos.store   |
| GET       | `/photos/{photo}`      | show    | photos.show    |
| GET       | `/photos/{photo}/edit` | edit    | photos.edit    |
| PUT/PATCH | `/photos/{photo}`      | update  | photos.update  |
| DELETE    | `/photos/{photo}`      | destroy | photos.destroy |

</div>

<a name="customizing-missing-model-behavior"></a>
#### Personalización del comportamiento ante modelos faltantes

Normalmente, se generará una respuesta HTTP 404 si no se encuentra un modelo de recurso vinculado implícitamente. Sin embargo, puede personalizar este comportamiento llamando al método `missing` al definir su ruta de recurso. El método `missing` acepta un cierre que se invocará si no puede encontrarse un modelo vinculado implícitamente para ninguna de las rutas del recurso:

```php
use App\Http\Controllers\PhotoController;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Redirect;

Route::resource('photos', PhotoController::class)
    ->missing(function (Request $request) {
        return Redirect::route('photos.index');
    });
```

<a name="soft-deleted-models"></a>
#### Modelos con eliminación suave

Normalmente, la vinculación implícita de modelos no recuperará modelos que se hayan [eliminado de forma lógica](/docs/{{version}}/eloquent#soft-deleting) y, en lugar, devolverá una respuesta HTTP 404. Sin embargo, puede indicar al framework que permita los modelos con eliminación suave invocando el método `withTrashed` al definir su ruta de recurso:

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->withTrashed();
```

Al llamar a `withTrashed` sin argumentos, se permitirán los modelos con eliminación suave para las rutas de recurso `show`, `edit` y `update`. Puede especificar un subconjunto de estas rutas pasando un arreglo al método `withTrashed`:

```php
Route::resource('photos', PhotoController::class)->withTrashed(['show']);
```

<a name="specifying-the-resource-model"></a>
#### Especificación del modelo de recurso

Si está utilizando la [vinculación de modelos por ruta](/docs/{{version}}/routing#route-model-binding) y desea que los métodos del controlador de recursos incluyan una declaración de tipo de una instancia del modelo, puede utilizar la opción `--model` al generar el controlador:

```shell
php artisan make:controller PhotoController --model=Photo --resource
```

<a name="generating-form-requests"></a>
#### Generación de solicitudes de formulario

Puede proporcionar la opción `--requests` al generar un controlador de recursos para indicar a Artisan que genere [clases de solicitud de formulario](/docs/{{version}}/validation#form-request-validation) para los métodos de almacenamiento y actualización del controlador:

```shell
php artisan make:controller PhotoController --model=Photo --resource --requests
```

<a name="restful-partial-resource-routes"></a>
### Rutas parciales de recursos

Al declarar una ruta de recurso, puede especificar un subconjunto de acciones que el controlador debería gestionar en lugar del conjunto completo de acciones predeterminadas:

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->only([
    'index', 'show'
]);

Route::resource('photos', PhotoController::class)->except([
    'create', 'store', 'update', 'destroy'
]);
```

<a name="api-resource-routes"></a>
#### Rutas de recursos de API

Al declarar rutas de recursos que serán consumidas por API, normalmente querrá excluir las rutas que muestran plantillas HTML, como `create` y `edit`. Por comodidad, puede utilizar el método `apiResource` para excluir automáticamente estas dos rutas:

```php
use App\Http\Controllers\PhotoController;

Route::apiResource('photos', PhotoController::class);
```

Puede registrar muchos controladores de recursos de API a la vez pasando un arreglo al método `apiResources`:

```php
use App\Http\Controllers\PhotoController;
use App\Http\Controllers\PostController;

Route::apiResources([
    'photos' => PhotoController::class,
    'posts' => PostController::class,
]);
```

Para generar rápidamente un controlador de recursos de API que no incluya los métodos `create` ni `edit`, utilice la opción `--api` al ejecutar el comando `make:controller`:

```shell
php artisan make:controller PhotoController --api
```

<a name="restful-nested-resources"></a>
### Recursos anidados

A veces puede necesitar definir rutas a un recurso anidado. Por ejemplo, un recurso de foto puede tener múltiples comentarios que pueden adjuntarse a la foto. Para anidar los controladores de recursos, puede utilizar la notación «de punto» en la declaración de ruta:

```php
use App\Http\Controllers\PhotoCommentController;

Route::resource('photos.comments', PhotoCommentController::class);
```

Esta ruta registrará un recurso anidado al que se podrá acceder con URI como los siguientes:

```text
/photos/{photo}/comments/{comment}
```

<a name="scoping-nested-resources"></a>
#### Delimitación de recursos anidados

La función de [vinculación implícita de modelos](/docs/{{version}}/routing#implicit-model-binding-scoping) de Laravel puede delimitar automáticamente las vinculaciones anidadas de modo que se confirme que el modelo hijo resuelto pertenece al modelo padre. Al utilizar el método `scoped` al definir su recurso anidado, puede habilitar la delimitación automática y también indicar a Laravel por qué campo debería recuperarse el recurso hijo. Para obtener más información sobre cómo lograrlo, consulte la documentación sobre la [delimitación de rutas de recursos](#restful-scoping-resource-routes).

<a name="shallow-nesting"></a>
#### Anidamiento superficial

A menudo, no es del todo necesario tener tanto el ID del padre como el del hijo dentro de un URI, ya que el ID del hijo ya es un identificador único. Al utilizar identificadores únicos, como claves primarias autoincrementales, para identificar sus modelos en los segmentos de URI, puede optar por utilizar el «anidamiento superficial»:

```php
use App\Http\Controllers\CommentController;

Route::resource('photos.comments', CommentController::class)->shallow();
```

Esta definición de ruta definirá las siguientes rutas:

<div class="overflow-auto">

| Verbo     | URI                               | Acción  | Nombre de ruta     |
| --------- | --------------------------------- | ------- | ------------------ |
| GET       | `/photos/{photo}/comments`        | index   | photos.comments.index  |
| GET       | `/photos/{photo}/comments/create` | create  | photos.comments.create |
| POST      | `/photos/{photo}/comments`        | store   | photos.comments.store  |
| GET       | `/comments/{comment}`             | show    | comments.show          |
| GET       | `/comments/{comment}/edit`        | edit    | comments.edit          |
| PUT/PATCH | `/comments/{comment}`             | update  | comments.update        |
| DELETE    | `/comments/{comment}`             | destroy | comments.destroy       |

</div>

<a name="restful-naming-resource-routes"></a>
### Nombrar las rutas de recursos

Por defecto, todas las acciones del controlador de recursos tienen un nombre de ruta; sin embargo, puede sobrescribir estos nombres pasando un arreglo `names` con los nombres de ruta deseados:

```php
use App\Http\Controllers\PhotoController;

Route::resource('photos', PhotoController::class)->names([
    'create' => 'photos.build'
]);
```

<a name="restful-naming-resource-route-parameters"></a>
### Nombrar los parámetros de ruta de recurso

Por defecto, `Route::resource` creará los parámetros de ruta para las rutas de recursos basándose en la versión «singularizada» del nombre del recurso. Puede sobrescribirlo fácilmente recurso por recurso utilizando el método `parameters`. El arreglo pasado al método `parameters` debería ser un arreglo asociativo de nombres de recursos y nombres de parámetros:

```php
use App\Http\Controllers\AdminUserController;

Route::resource('users', AdminUserController::class)->parameters([
    'users' => 'admin_user'
]);
```

El ejemplo anterior genera el siguiente URI para la ruta `show` del recurso:

```text
/users/{admin_user}
```

<a name="restful-scoping-resource-routes"></a>
### Delimitación de las rutas de recursos

La función de [vinculación implícita delimitada de modelos](/docs/{{version}}/routing#implicit-model-binding-scoping) de Laravel puede delimitar automáticamente las vinculaciones anidadas de modo que se confirme que el modelo hijo resuelto pertenece al modelo padre. Al utilizar el método `scoped` al definir su recurso anidado, puede habilitar la delimitación automática y también indicar a Laravel por qué campo debería recuperarse el recurso hijo:

```php
use App\Http\Controllers\PhotoCommentController;

Route::resource('photos.comments', PhotoCommentController::class)->scoped([
    'comment' => 'slug',
]);
```

Esta ruta registrará un recurso anidado delimitado al que se podrá acceder con URI como los siguientes:

```text
/photos/{photo}/comments/{comment:slug}
```

Al utilizar una vinculación implícita con clave personalizada como parámetro de ruta anidado, Laravel delimitará automáticamente la consulta para recuperar el modelo anidado por su padre utilizando convenciones para inferir el nombre de la relación en el padre. En este caso, se supondrá que el modelo `Photo` tiene una relación denominada `comments` (el plural del nombre del parámetro de ruta) que puede utilizarse para recuperar el modelo `Comment`.

<a name="restful-localizing-resource-uris"></a>
### Localización de los URI de recursos

Por defecto, `Route::resource` creará los URI de recursos utilizando verbos en inglés y reglas de pluralización. Si necesita localizar los verbos de acción `create` y `edit`, puede utilizar el método `Route::resourceVerbs`. Esto puede hacerse al principio del método `boot` dentro de `App\Providers\AppServiceProvider` de su aplicación:

```php
/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Route::resourceVerbs([
        'create' => 'crear',
        'edit' => 'editar',
    ]);
}
```

El pluralizador de Laravel admite [varios idiomas diferentes que puede configurar según sus necesidades](/docs/{{version}}/localization#pluralization-language). Una vez personalizados los verbos y el idioma de pluralización, un registro de ruta de recurso como `Route::resource('publicacion', PublicacionController::class)` producirá los siguientes URI:

```text
/publicacion/crear

/publicacion/{publicacion}/editar
```

<a name="restful-supplementing-resource-controllers"></a>
### Ampliación de los controladores de recursos

Si necesita agregar rutas adicionales a un controlador de recursos más allá del conjunto predeterminado de rutas de recursos, debería definir esas rutas antes de su llamada al método `Route::resource`; de lo contrario, las rutas definidas por el método `resource` podrían tener precedencia involuntariamente sobre sus rutas suplementarias:

```php
use App\Http\Controllers\PhotoController;

Route::get('/photos/popular', [PhotoController::class, 'popular']);
Route::resource('photos', PhotoController::class);
```

> [!NOTE]
> Recuerde mantener sus controladores enfocados. Si se encuentra necesitando rutinariamente métodos fuera del conjunto típico de acciones de recursos, considere dividir su controlador en dos controladores más pequeños.

<a name="singleton-resource-controllers"></a>
### Controladores de recursos singleton

A veces, su aplicación tendrá recursos que solo pueden tener una única instancia. Por ejemplo, el «perfil» de un usuario puede editarse o actualizarse, pero un usuario no puede tener más de un «perfil». Asimismo, una imagen puede tener una única «miniatura». Estos recursos se denominan «recursos singleton», es decir, solo puede existir una única instancia del recurso. En estos escenarios, puede registrar un controlador de recursos «singleton»:

```php
use App\Http\Controllers\ProfileController;
use Illuminate\Support\Facades\Route;

Route::singleton('profile', ProfileController::class);
```

La definición del recurso singleton anterior registrará las siguientes rutas. Como puede ver, las rutas de «creación» no se registran para los recursos singleton y las rutas registradas no aceptan un identificador, ya que solo puede existir una única instancia del recurso:

<div class="overflow-auto">

| Verbo     | URI             | Acción | Nombre de ruta |
| --------- | --------------- | ------ | -------------- |
| GET       | `/profile`      | show   | profile.show   |
| GET       | `/profile/edit` | edit   | profile.edit   |
| PUT/PATCH | `/profile`      | update | profile.update |

</div>

Los recursos singleton también pueden anidarse dentro de un recurso estándar:

```php
Route::singleton('photos.thumbnail', ThumbnailController::class);
```

En este ejemplo, el recurso `photos` recibiría todas las [rutas de recursos estándar](#actions-handled-by-resource-controllers); sin embargo, el recurso `thumbnail` sería un recurso singleton con las siguientes rutas:

<div class="overflow-auto">

| Verbo     | URI                              | Acción | Nombre de ruta              |
| --------- | -------------------------------- | ------ | --------------------------- |
| GET       | `/photos/{photo}/thumbnail`      | show   | photos.thumbnail.show   |
| GET       | `/photos/{photo}/thumbnail/edit` | edit   | photos.thumbnail.edit   |
| PUT/PATCH | `/photos/{photo}/thumbnail`      | update | photos.thumbnail.update |

</div>

<a name="creatable-singleton-resources"></a>
#### Recursos singleton creables

Ocasionalmente, es posible que desee definir rutas de creación y almacenamiento para un recurso singleton. Para lograrlo, puede invocar el método `creatable` al registrar la ruta del recurso singleton:

```php
Route::singleton('photos.thumbnail', ThumbnailController::class)->creatable();
```

En este ejemplo, se registrarán las siguientes rutas. Como puede ver, también se registrará una ruta `DELETE` para los recursos singleton creables:

<div class="overflow-auto">

| Verbo     | URI                                | Acción  | Nombre de ruta               |
| --------- | ---------------------------------- | ------- | ------------------------ |
| GET       | `/photos/{photo}/thumbnail/create` | create  | photos.thumbnail.create  |
| POST      | `/photos/{photo}/thumbnail`        | store   | photos.thumbnail.store   |
| GET       | `/photos/{photo}/thumbnail`        | show    | photos.thumbnail.show    |
| GET       | `/photos/{photo}/thumbnail/edit`   | edit    | photos.thumbnail.edit    |
| PUT/PATCH | `/photos/{photo}/thumbnail`        | update  | photos.thumbnail.update  |
| DELETE    | `/photos/{photo}/thumbnail`        | destroy | photos.thumbnail.destroy |

</div>

Si desea que Laravel registre la ruta `DELETE` para un recurso singleton pero no registre las rutas de creación o almacenamiento, puede utilizar el método `destroyable`:

```php
Route::singleton(...)->destroyable();
```

<a name="api-singleton-resources"></a>
#### Recursos singleton de API

El método `apiSingleton` puede utilizarse para registrar un recurso singleton que se manipulará mediante una API, lo que hace innecesarias las rutas `create` y `edit`:

```php
Route::apiSingleton('profile', ProfileController::class);
```

Por supuesto, los recursos singleton de API también pueden ser `creatable`, lo que registrará las rutas `store` y `destroy` para el recurso:

```php
Route::apiSingleton('photos.thumbnail', ProfileController::class)->creatable();
```
<a name="middleware-and-resource-controllers"></a>
### Middleware y controladores de recursos

Laravel le permite asignar middleware a todos los métodos, o solo a métodos específicos, de las rutas de recursos utilizando los métodos `middleware`, `middlewareFor` y `withoutMiddlewareFor`. Estos métodos ofrecen un control detallado sobre qué middleware se aplica a cada acción de recurso.

#### Aplicación de middleware a todos los métodos

Puede utilizar el método `middleware` para asignar middleware a todas las rutas generadas por una ruta de recurso o de recurso singleton:

```php
Route::resource('users', UserController::class)
    ->middleware(['auth', 'verified']);

Route::singleton('profile', ProfileController::class)
    ->middleware('auth');
```

#### Aplicación de middleware a métodos específicos

Puede utilizar el método `middlewareFor` para asignar middleware a uno o más métodos específicos de un controlador de recursos determinado:

```php
Route::resource('users', UserController::class)
    ->middlewareFor('show', 'auth');

Route::apiResource('users', UserController::class)
    ->middlewareFor(['show', 'update'], 'auth');

Route::resource('users', UserController::class)
    ->middlewareFor('show', 'auth')
    ->middlewareFor('update', 'auth');

Route::apiResource('users', UserController::class)
    ->middlewareFor(['show', 'update'], ['auth', 'verified']);
```

El método `middlewareFor` también puede utilizarse junto con controladores de recursos singleton y controladores de recursos singleton de API:

```php
Route::singleton('profile', ProfileController::class)
    ->middlewareFor('show', 'auth');

Route::apiSingleton('profile', ProfileController::class)
    ->middlewareFor(['show', 'update'], 'auth');
```

#### Exclusión de middleware en métodos específicos

Puede utilizar el método `withoutMiddlewareFor` para excluir middleware de métodos específicos de un controlador de recursos:

```php
Route::middleware(['auth', 'verified', 'subscribed'])->group(function () {
    Route::resource('users', UserController::class)
        ->withoutMiddlewareFor('index', ['auth', 'verified'])
        ->withoutMiddlewareFor(['create', 'store'], 'verified')
        ->withoutMiddlewareFor('destroy', 'subscribed');
});
```

<a name="dependency-injection-and-controllers"></a>
## Inyección de dependencias y controladores

<a name="constructor-injection"></a>
#### Inyección por constructor

El [contenedor de servicios](/docs/{{version}}/container) de Laravel se utiliza para resolver todos los controladores de Laravel. Como resultado, puede indicar el tipo de cualquier dependencia que su controlador pueda necesitar en su constructor. Las dependencias declaradas se resolverán automáticamente y se inyectarán en la instancia del controlador:

```php
<?php

namespace App\Http\Controllers;

use App\Repositories\UserRepository;

class UserController extends Controller
{
    /**
     * Crear una nueva instancia de controlador
     */
    public function __construct(
        protected UserRepository $users,
    ) {}
}
```

<a name="method-injection"></a>
#### Inyección por método

Además de la inyección por constructor, también puede indicar el tipo de dependencias en los métodos de su controlador. Un caso de uso común para la inyección por método es inyectar la instancia `Illuminate\Http\Request` en los métodos de su controlador:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Almacenar un nuevo usuario
     */
    public function store(Request $request): RedirectResponse
    {
        $name = $request->name;

        // Store the user...

        return redirect('/users');
    }
}
```

Si su método de controlador también espera entrada desde un parámetro de ruta, enumere sus argumentos de ruta después de sus demás dependencias. Por ejemplo, si su ruta se define así:

```php
use App\Http\Controllers\UserController;

Route::put('/user/{id}', [UserController::class, 'update']);
```

Aún puede indicar el tipo de `Illuminate\Http\Request` y acceder a su parámetro `id` definiendo su método de controlador de la siguiente manera:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class UserController extends Controller
{
    /**
     * Actualizar el usuario indicado
     */
    public function update(Request $request, string $id): RedirectResponse
    {
        // Update the user...

        return redirect('/users');
    }
}
```
