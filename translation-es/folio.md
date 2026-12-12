# Laravel Folio

- [Introducción](#introduction)
- [Instalación](#installation)
    - [Rutas de página / URI](#page-paths-uris)
    - [Enrutamiento por subdominio](#subdomain-routing)
- [Creación de rutas](#creating-routes)
    - [Rutas anidadas](#nested-routes)
    - [Rutas de índice](#index-routes)
- [Parámetros de ruta](#route-parameters)
- [Enlace de modelos de ruta](#route-model-binding)
    - [Modelos eliminados suavemente](#soft-deleted-models)
- [Ganchos de renderizado](#render-hooks)
- [Rutas con nombre](#named-routes)
- [Middleware](#middleware)
- [Caché de rutas](#route-caching)

<a name="introduction"></a>
## Introducción

[Laravel Folio](https://github.com/laravel/folio) es un potente enrutador basado en páginas diseñado para simplificar el enrutamiento en aplicaciones de Laravel. Con Laravel Folio, generar una ruta es tan sencillo como crear una plantilla Blade dentro del directorio `resources/views/pages` de tu aplicación.

Por ejemplo, para crear una página accesible en la URL `/greeting`, solo crea un archivo `greeting.blade.php` en el directorio `resources/views/pages` de tu aplicación:

```blade
<div>
    Hello World
</div>
```

<a name="installation"></a>
## Instalación

Para comenzar, instala Folio en tu proyecto utilizando el administrador de paquetes de Composer:

```shell
composer require laravel/folio
```

Después de instalar Folio, puedes ejecutar el comando de Artisan `folio:install`, que instalará el proveedor de servicios de Folio en tu aplicación. Este proveedor de servicios registra el directorio donde Folio buscará rutas/páginas:

```shell
php artisan folio:install
```

<a name="page-paths-uris"></a>
### Rutas de página / URI

De forma predeterminada, Folio sirve las páginas desde el directorio `resources/views/pages` de tu aplicación, pero puedes personalizar estos directorios en el método `boot` del proveedor de servicios de Folio.

Por ejemplo, a veces puede ser conveniente especificar varias rutas de Folio en la misma aplicación de Laravel. Es posible que desees tener un directorio separado de páginas de Folio para el área de "admin" de tu aplicación, mientras utilizas otro directorio para el resto de las páginas de tu aplicación.

Puedes lograr esto utilizando los métodos `Folio::path` y `Folio::uri`. El método `path` registra un directorio que Folio explorará en busca de páginas al enrutar las solicitudes HTTP entrantes, mientras que el método `uri` especifica la "URI base" para ese directorio de páginas:

```php
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages/guest'))->uri('/');

Folio::path(resource_path('views/pages/admin'))
    ->uri('/admin')
    ->middleware([
        '*' => [
            'auth',
            'verified',

            // ...
        ],
    ]);
```

<a name="subdomain-routing"></a>
### Enrutamiento por subdominio

También puedes enrutar a páginas según el subdominio de la solicitud entrante. Por ejemplo, es posible que desees enrutar las solicitudes procedentes de `admin.example.com` a un directorio de páginas diferente al del resto de tus páginas de Folio. Puedes lograr esto invocando el método `domain` después de invocar el método `Folio::path`:

```php
use Laravel\Folio\Folio;

Folio::domain('admin.example.com')
    ->path(resource_path('views/pages/admin'));
```

El método `domain` también te permite capturar partes del dominio o del subdominio como parámetros. Estos parámetros se inyectarán en la plantilla de tu página:

```php
use Laravel\Folio\Folio;

Folio::domain('{account}.example.com')
    ->path(resource_path('views/pages/admin'));
```

<a name="creating-routes"></a>
## Creación de rutas

Puedes crear una ruta de Folio colocando una plantilla Blade en cualquiera de tus directorios montados por Folio. De forma predeterminada, Folio monta el directorio `resources/views/pages`, pero puedes personalizar estos directorios en el método `boot` del proveedor de servicios de Folio.

Una vez que una plantilla Blade se haya colocado en un directorio montado por Folio, puedes acceder a ella inmediatamente a través de tu navegador. Por ejemplo, puedes acceder desde tu navegador a una página colocada en `pages/schedule.blade.php` en la dirección `http://example.com/schedule`.

Para ver rápidamente una lista de todas tus páginas / rutas de Folio, puedes invocar el comando de Artisan `folio:list`:

```shell
php artisan folio:list
```

<a name="nested-routes"></a>
### Rutas anidadas

Puedes crear una ruta anidada creando uno o más directorios dentro de uno de los directorios de Folio. Por ejemplo, para crear una página accesible mediante `/user/profile`, crea una plantilla `profile.blade.php` dentro del directorio `pages/user`:

```shell
php artisan folio:page user/profile

# pages/user/profile.blade.php → /user/profile
```

<a name="index-routes"></a>
### Rutas de índice

A veces, es posible que desees que una página determinada sea el "índice" de un directorio. Al colocar una plantilla `index.blade.php` dentro de un directorio de Folio, cualquier solicitud a la raíz de ese directorio se enrutará a esa página:

```shell
php artisan folio:page index
# pages/index.blade.php → /

php artisan folio:page users/index
# pages/users/index.blade.php → /users
```

<a name="route-parameters"></a>
## Parámetros de ruta

A menudo, necesitarás que los segmentos de la URL de la solicitud entrante se inyecten en tu página para poder interactuar con ellos. Por ejemplo, es posible que necesites acceder al "ID" del usuario cuyo perfil se está mostrando. Para lograr esto, puedes encapsular un segmento del nombre de archivo de la página entre corchetes:

```shell
php artisan folio:page "users/[id]"

# pages/users/[id].blade.php → /users/1
```

Se puede acceder a los segmentos capturados como variables dentro de tu plantilla Blade:

```html
<div>
    User {{ $id }}
</div>
```

Para capturar varios segmentos, puedes anteponer tres puntos `...` al segmento encapsulado:

```shell
php artisan folio:page "users/[...ids]"

# pages/users/[...ids].blade.php → /users/1/2/3
```

Al capturar varios segmentos, los segmentos capturados se inyectarán en la página como un arreglo:

```html
<ul>
    @foreach ($ids as $id)
        <li>User {{ $id }}</li>
    @endforeach
</ul>
```

<a name="route-model-binding"></a>
## Enlace de modelos de ruta

Si un segmento comodín del nombre de archivo de la plantilla de tu página corresponde a uno de los modelos Eloquent de tu aplicación, Folio aprovechará automáticamente las capacidades de enlace de modelos de ruta de Laravel e intentará inyectar la instancia del modelo resuelto en tu página:

```shell
php artisan folio:page "users/[User]"

# pages/users/[User].blade.php → /users/1
```

Se puede acceder a los modelos capturados como variables dentro de tu plantilla Blade. El nombre de variable del modelo se convertirá en "camel case":

```html
<div>
    User {{ $user->id }}
</div>
```

#### Personalización de la clave

A veces, es posible que desees resolver los modelos Eloquent vinculados utilizando una columna distinta de `id`. Para hacerlo, puedes especificar la columna en el nombre de archivo de la página. Por ejemplo, una página con el nombre de archivo `[Post:slug].blade.php` intentará resolver el modelo vinculado mediante la columna `slug` en lugar de la columna `id`.

En Windows, debes utilizar `-` para separar el nombre del modelo de la clave: `[Post-slug].blade.php`.

#### Ubicación del modelo

De forma predeterminada, Folio buscará tu modelo dentro del directorio `app/Models` de tu aplicación. Sin embargo, si es necesario, puedes especificar el nombre completamente cualificado de la clase del modelo en el nombre de archivo de tu plantilla:

```shell
php artisan folio:page "users/[.App.Models.User]"

# pages/users/[.App.Models.User].blade.php → /users/1
```

<a name="soft-deleted-models"></a>
### Modelos con eliminación suave

De forma predeterminada, los modelos que han sido eliminados suavemente no se recuperan al resolver los enlaces de modelos implícitos. Sin embargo, si lo deseas, puedes indicar a Folio que recupere los modelos eliminados suavemente invocando la función `withTrashed` dentro de la plantilla de la página:

```php
<?php

use function Laravel\Folio\{withTrashed};

withTrashed();

?>

<div>
    User {{ $user->id }}
</div>
```

<a name="render-hooks"></a>
## Ganchos de renderizado

De forma predeterminada, Folio devolverá el contenido de la plantilla Blade de la página como la respuesta a la solicitud entrante. Sin embargo, puedes personalizar la respuesta invocando la función `render` dentro de la plantilla de la página.

La función `render` acepta un closure que recibirá la instancia de `View` que Folio está renderizando, lo que te permitirá agregar datos adicionales a la vista o personalizar toda la respuesta. Además de recibir la instancia de `View`, cualquier parámetro de ruta o enlace de modelo adicional también se proporcionará al closure de `render`:

```php
<?php

use App\Models\Post;
use Illuminate\Support\Facades\Auth;
use Illuminate\View\View;

use function Laravel\Folio\render;

render(function (View $view, Post $post) {
    if (! Auth::user()->can('view', $post)) {
        return response('Unauthorized', 403);
    }

    return $view->with('photos', $post->author->photos);
}); ?>

<div>
    {{ $post->content }}
</div>

<div>
    This author has also taken {{ count($photos) }} photos.
</div>
```

<a name="named-routes"></a>
## Rutas con nombre

Puedes especificar un nombre para la ruta de una página determinada utilizando la función `name`:

```php
<?php

use function Laravel\Folio\name;

name('users.index');
```

Al igual que las rutas con nombre de Laravel, puedes utilizar la función `route` para generar URL a páginas de Folio a las que se les haya asignado un nombre:

```blade
<a href="{{ route('users.index') }}">
    All Users
</a>
```

Si la página tiene parámetros, simplemente puedes pasar sus valores a la función `route`:

```php
route('users.show', ['user' => $user]);
```

<a name="middleware"></a>
## Middleware

Puedes aplicar middleware a una página específica invocando la función `middleware` dentro de la plantilla de la página:

```php
<?php

use function Laravel\Folio\{middleware};

middleware(['auth', 'verified']);

?>

<div>
    Dashboard
</div>
```

O, para asignar middleware a un grupo de páginas, puedes encadenar el método `middleware` después de invocar el método `Folio::path`.

Para especificar a qué páginas se debe aplicar el middleware, el arreglo de middleware se puede indexar utilizando los patrones de URL correspondientes a las páginas a las que se debe aplicar. El carácter `*` se puede utilizar como carácter comodín:

```php
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages'))->middleware([
    'admin/*' => [
        'auth',
        'verified',

        // ...
    ],
]);
```

Puedes incluir closures en el array de middleware para definir middleware anónimo en línea:

```php
use Closure;
use Illuminate\Http\Request;
use Laravel\Folio\Folio;

Folio::path(resource_path('views/pages'))->middleware([
    'admin/*' => [
        'auth',
        'verified',

        function (Request $request, Closure $next) {
            // ...

            return $next($request);
        },
    ],
]);
```

<a name="route-caching"></a>
## Caché de rutas

Al utilizar Folio, siempre debes aprovechar [las capacidades de caché de rutas de Laravel](/docs/{{version}}/routing#route-caching). Folio escucha el comando de Artisan `route:cache` para garantizar que las definiciones de páginas de Folio y los nombres de rutas se almacenen correctamente en caché para obtener el máximo rendimiento.
