# Vistas

- [Introducción](#introduction)
    - [Escribir vistas en React / Svelte / Vue](#writing-views-in-react-svelte-or-vue)
- [Crear y representar vistas](#creating-and-rendering-views)
    - [Directorios de vistas anidados](#nested-view-directories)
    - [Crear la primera vista disponible](#creating-the-first-available-view)
    - [Determinar si existe una vista](#determining-if-a-view-exists)
- [Pasar datos a las vistas](#passing-data-to-views)
    - [Compartir datos con todas las vistas](#sharing-data-with-all-views)
- [Compositores de vistas](#view-composers)
    - [Creadores de vistas](#view-creators)
- [Optimizar vistas](#optimizing-views)

<a name="introduction"></a>
## Introducción

Por supuesto, no es práctico devolver directamente desde sus rutas y controladores documentos HTML completos como cadenas. Afortunadamente, las vistas proporcionan una forma conveniente de ubicar todo nuestro HTML en archivos separados.

Las vistas separan la lógica de su controlador o aplicación de la lógica de presentación y se almacenan en el directorio `resources/views`. Al utilizar Laravel, las plantillas de vista suelen escribirse con el [lenguaje de plantillas Blade](/docs/{{version}}/blade). Una vista sencilla podría verse así:

```blade
<!-- View stored in resources/views/greeting.blade.php -->

<html>
    <body>
        <h1>Hello, {{ $name }}</h1>
    </body>
</html>
```

Como esta vista se almacena en `resources/views/greeting.blade.php`, podemos devolverla utilizando la función auxiliar global `view` de la siguiente manera:

```php
Route::get('/', function () {
    return view('greeting', ['name' => 'James']);
});
```

> [!NOTE]
> ¿Busca más información sobre cómo escribir plantillas Blade? Consulte la [documentación completa de Blade](/docs/{{version}}/blade) para comenzar.

<a name="writing-views-in-react-svelte-or-vue"></a>
### Escribir vistas en React / Svelte / Vue

En lugar de escribir sus plantillas de frontend en PHP mediante Blade, muchos desarrolladores han comenzado a preferir escribir sus plantillas utilizando React, Svelte o Vue. Laravel hace que esto sea indoloro gracias a [Inertia](https://inertiajs.com/), una biblioteca que facilita enormemente vincular su frontend de React / Svelte / Vue con su backend de Laravel sin las complejidades habituales de construir una SPA.

Nuestros [kits de inicio de aplicaciones de React, Svelte y Vue](/docs/{{version}}/starter-kits) le ofrecen un excelente punto de partida para su próxima aplicación de Laravel impulsada por Inertia.

<a name="creating-and-rendering-views"></a>
## Crear y representar vistas

Puede crear una vista colocando un archivo con la extensión `.blade.php` en el directorio `resources/views` de su aplicación o utilizando el comando Artisan `make:view`:

```shell
php artisan make:view greeting
```

La extensión `.blade.php` informa al framework de que el archivo contiene una [plantilla Blade](/docs/{{version}}/blade). Las plantillas Blade contienen HTML, así como directivas de Blade que le permiten imprimir valores fácilmente, crear sentencias "if", iterar sobre datos y mucho más.

Una vez que haya creado una vista, puede devolverla desde una de las rutas o controladores de su aplicación utilizando el helper global `view`:

```php
Route::get('/', function () {
    return view('greeting', ['name' => 'James']);
});
```

Las vistas también pueden devolverse utilizando la fachada `View`:

```php
use Illuminate\Support\Facades\View;

return View::make('greeting', ['name' => 'James']);
```

Como puede ver, el primer argumento pasado al helper `view` corresponde al nombre del archivo de vista en el directorio `resources/views`. El segundo argumento es un arreglo de datos que debe ponerse a disposición de la vista. En este caso, estamos pasando la variable `name`, que se muestra en la vista utilizando la [sintaxis de Blade](/docs/{{version}}/blade).

<a name="nested-view-directories"></a>
### Directorios de vistas anidados

Las vistas también pueden anidarse dentro de subdirectorios del directorio `resources/views`. Se puede utilizar la notación de "puntos" para hacer referencia a vistas anidadas. Por ejemplo, si su vista está almacenada en `resources/views/admin/profile.blade.php`, puede devolverla desde una de las rutas / controladores de su aplicación de la siguiente manera:

```php
return view('admin.profile', $data);
```

> [!WARNING]
> Los nombres de los directorios de vistas no deben contener el carácter `.`.

<a name="creating-the-first-available-view"></a>
### Crear la primera vista disponible

Utilizando el método `first` de la fachada `View`, puede crear la primera vista que exista en un array dado de vistas. Esto puede ser útil si su aplicación o paquete permite personalizar o sobrescribir vistas:

```php
use Illuminate\Support\Facades\View;

return View::first(['custom.admin', 'admin'], $data);
```

<a name="determining-if-a-view-exists"></a>
### Determinar si existe una vista

Si necesita determinar si existe una vista, puede utilizar la fachada `View`. El método `exists` devolverá `true` si la vista existe:

```php
use Illuminate\Support\Facades\View;

if (View::exists('admin.profile')) {
    // ...
}
```

<a name="passing-data-to-views"></a>
## Pasar datos a las vistas

Como vio en los ejemplos anteriores, puede pasar un array de datos a las vistas para poner esos datos a disposición de la vista:

```php
return view('greetings', ['name' => 'Victoria']);
```

Al pasar información de esta manera, los datos deben ser un array con pares clave / valor. Después de proporcionar datos a una vista, puede acceder a cada valor dentro de su vista utilizando las claves de los datos, como `<?php echo $name; ?>`.

Como alternativa a pasar un array completo de datos a la función helper `view`, puede utilizar el método `with` para agregar piezas individuales de datos a la vista. El método `with` devuelve una instancia del objeto de vista para que pueda seguir encadenando métodos antes de devolver la vista:

```php
return view('greeting')
    ->with('name', 'Victoria')
    ->with('occupation', 'Astronaut');
```

<a name="sharing-data-with-all-views"></a>
### Compartir datos con todas las vistas

Ocasionalmente, puede necesitar compartir datos con todas las vistas que representa su aplicación. Puede hacerlo utilizando el método `share` de la fachada `View`. Por lo general, debe colocar las llamadas al método `share` dentro del método `boot` de un proveedor de servicios. Puede agregarlas a la clase `App\Providers\AppServiceProvider` o generar un proveedor de servicios separado para alojarlas:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\View;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Registrar los servicios de la aplicación
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        View::share('key', 'value');
    }
}
```

<a name="view-composers"></a>
## Compositores de vistas

Los compositores de vistas son callbacks o métodos de clase que se invocan cuando se representa una vista. Si tiene datos que desea vincular a una vista cada vez que esa vista se representa, un compositor de vistas puede ayudarle a organizar esa lógica en una única ubicación. Los compositores de vistas pueden resultar especialmente útiles si la misma vista es devuelta por múltiples rutas o controladores dentro de su aplicación y siempre necesita una determinada pieza de datos.

Por lo general, los compositores de vistas se registrarán dentro de uno de los [proveedores de servicios](/docs/{{version}}/providers) de su aplicación. En este ejemplo, supondremos que la lógica estará alojada en `App\Providers\AppServiceProvider`.

Utilizaremos el método `composer` de la fachada `View` para registrar el compositor de vistas. Laravel no incluye un directorio predeterminado para los compositores de vistas basados en clases, por lo que puede organizarlos como desee. Por ejemplo, podría crear un directorio `app/View/Composers` para alojar todos los compositores de vistas de su aplicación:

```php
<?php

namespace App\Providers;

use App\View\Composers\ProfileComposer;
use Illuminate\Support\Facades;
use Illuminate\Support\ServiceProvider;
use Illuminate\View\View;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Registrar los servicios de la aplicación
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        // Usar compositores basados en clases
        Facades\View::composer('profile', ProfileComposer::class);

        // Using closure-based composers...
        Facades\View::composer('welcome', function (View $view) {
            // ...
        });

        Facades\View::composer('dashboard', function (View $view) {
            // ...
        });
    }
}
```

Ahora que hemos registrado el compositor, el método `compose` de la clase `App\View\Composers\ProfileComposer` se ejecutará cada vez que se esté representando la vista `profile`. Veamos un ejemplo de la clase compositora:

```php
<?php

namespace App\View\Composers;

use App\Repositories\UserRepository;
use Illuminate\View\View;

class ProfileComposer
{
    /**
     * Create a new profile composer.
     */
    public function __construct(
        protected UserRepository $users,
    ) {}

    /**
     * Vincular datos a la vista
     */
    public function compose(View $view): void
    {
        $view->with('count', $this->users->count());
    }
}
```

Como puede ver, todos los compositores de vistas se resuelven mediante el [contenedor de servicios](/docs/{{version}}/container), por lo que puede declarar el tipo de cualquier dependencia que necesite en el constructor de un compositor.

<a name="attaching-a-composer-to-multiple-views"></a>
#### Adjuntar un compositor a múltiples vistas

Puede adjuntar un compositor de vistas a múltiples vistas a la vez pasando un array de vistas como primer argumento al método `composer`:

```php
use App\Views\Composers\MultiComposer;
use Illuminate\Support\Facades\View;

View::composer(
    ['profile', 'dashboard'],
    MultiComposer::class
);
```

El método `composer` también acepta el carácter `*` como comodín, lo que le permite adjuntar un compositor a todas las vistas:

```php
use Illuminate\Support\Facades;
use Illuminate\View\View;

Facades\View::composer('*', function (View $view) {
    // ...
});
```

<a name="view-creators"></a>
### Creadores de vistas

Los "creadores" de vistas son muy similares a los compositores de vistas; sin embargo, se ejecutan inmediatamente después de instanciar la vista en lugar de esperar hasta que la vista esté a punto de representarse. Para registrar un creador de vistas, utilice el método `creator`:

```php
use App\View\Creators\ProfileCreator;
use Illuminate\Support\Facades\View;

View::creator('profile', ProfileCreator::class);
```

<a name="optimizing-views"></a>
## Optimizar vistas

De forma predeterminada, las vistas de plantillas Blade se compilan bajo demanda. Cuando se ejecuta una solicitud que representa una vista, Laravel determinará si existe una versión compilada de la vista. Si el archivo existe, Laravel determinará entonces si la vista sin compilar ha sido modificada más recientemente que la vista compilada. Si la vista compilada no existe, o si la vista sin compilar ha sido modificada, Laravel recompilará la vista.

Compilar vistas durante la solicitud puede tener un pequeño impacto negativo en el rendimiento, por lo que Laravel proporciona el comando Artisan `view:cache` para precompilar todas las vistas utilizadas por su aplicación. Para aumentar el rendimiento, es posible que desee ejecutar este comando como parte de su proceso de despliegue:

```shell
php artisan view:cache
```

Puede utilizar el comando `view:clear` para borrar la caché de vistas:

```shell
php artisan view:clear
```
