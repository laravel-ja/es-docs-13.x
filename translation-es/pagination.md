# Base de datos: Paginación

- [Introducción](#introduction)
- [Uso básico](#basic-usage)
    - [Paginación de resultados del constructor de consultas](#paginating-query-builder-results)
    - [Paginación de resultados de Eloquent](#paginating-eloquent-results)
    - [Paginación por cursor](#cursor-pagination)
    - [Creación manual de un paginador](#manually-creating-a-paginator)
    - [Personalización de las URL de paginación](#customizing-pagination-urls)
- [Visualización de los resultados de paginación](#displaying-pagination-results)
    - [Ajuste de la ventana de enlaces de paginación](#adjusting-the-pagination-link-window)
    - [Conversión de resultados a JSON](#converting-results-to-json)
- [Personalización de la vista de paginación](#customizing-the-pagination-view)
    - [Uso de Bootstrap](#using-bootstrap)
- [Métodos de instancia de Paginator y LengthAwarePaginator](#paginator-instance-methods)
- [Métodos de instancia de CursorPaginator](#cursor-paginator-instance-methods)

<a name="introduction"></a>
## Introducción

En otros frameworks, la paginación puede ser muy dolorosa. Esperamos que el enfoque de Laravel para la paginación sea un soplo de aire fresco. El paginador de Laravel está integrado con el [constructor de consultas](/docs/{{version}}/queries) y el [ORM de Eloquent](/docs/{{version}}/eloquent) y ofrece una paginación de registros de la base de datos cómoda y fácil de usar, sin ninguna configuración.

De forma predeterminada, el HTML generado por el paginador es compatible con el [framework CSS Tailwind](https://tailwindcss.com/); sin embargo, también hay disponible soporte para la paginación de Bootstrap.

<a name="tailwind"></a>
#### Tailwind

Si estás utilizando las vistas de paginación predeterminadas de Tailwind de Laravel con Tailwind 4.x, el archivo `resources/css/app.css` de tu aplicación ya estará correctamente configurado para usar `@source` en las vistas de paginación de Laravel:

```css
@import 'tailwindcss';

@source '../../vendor/laravel/framework/src/Illuminate/Pagination/resources/views/*.blade.php';
```

<a name="basic-usage"></a>
## Uso básico

<a name="paginating-query-builder-results"></a>
### Paginación de resultados del constructor de consultas

Hay varias formas de paginar elementos. La más sencilla es utilizando el método `paginate` en el [constructor de consultas](/docs/{{version}}/queries) o en una [consulta de Eloquent](/docs/{{version}}/eloquent). El método `paginate` se encarga automáticamente de ajustar el "limit" y el "offset" de la consulta según la página actual que está viendo el usuario. De forma predeterminada, la página actual se detecta mediante el valor del argumento de la cadena de consulta `page` en la solicitud HTTP. Laravel detecta este valor automáticamente y también lo inserta automáticamente en los enlaces generados por el paginador.

En este ejemplo, el único argumento que se pasa al método `paginate` es el número de elementos que deseas mostrar "por página". En este caso, especifiquemos que queremos mostrar `15` elementos por página:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\DB;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show all application users.
     */
    public function index(): View
    {
        return view('user.index', [
            'users' => DB::table('users')->paginate(15)
        ]);
    }
}
```

<a name="simple-pagination"></a>
#### Paginación simple

El método `paginate` cuenta el número total de registros que coinciden con la consulta antes de recuperar los registros de la base de datos. Esto se hace para que el paginador sepa cuántas páginas de registros hay en total. Sin embargo, si no planeas mostrar el número total de páginas en la interfaz de usuario de tu aplicación, la consulta de conteo de registros no es necesaria.

Por lo tanto, si solo necesitas mostrar enlaces simples de "Siguiente" y "Anterior" en la interfaz de usuario de tu aplicación, puedes utilizar el método `simplePaginate` para realizar una sola consulta eficiente:

```php
$users = DB::table('users')->simplePaginate(15);
```

<a name="paginating-eloquent-results"></a>
### Paginación de resultados de Eloquent

También puedes paginar consultas de [Eloquent](/docs/{{version}}/eloquent). En este ejemplo, paginaremos el modelo `App\Models\User` e indicaremos que planeamos mostrar 15 registros por página. Como puedes ver, la sintaxis es casi idéntica a la de paginar resultados del constructor de consultas:

```php
use App\Models\User;

$users = User::paginate(15);
```

Por supuesto, puedes llamar al método `paginate` después de establecer otras restricciones en la consulta, como cláusulas `where`:

```php
$users = User::where('votes', '>', 100)->paginate(15);
```

También puedes utilizar el método `simplePaginate` al paginar modelos de Eloquent:

```php
$users = User::where('votes', '>', 100)->simplePaginate(15);
```

Del mismo modo, puedes utilizar el método `cursorPaginate` para paginar modelos de Eloquent por cursor:

```php
$users = User::where('votes', '>', 100)->cursorPaginate(15);
```

<a name="multiple-paginator-instances-per-page"></a>
#### Varias instancias de paginador por página

A veces es posible que necesites representar dos paginadores separados en una sola pantalla que renderiza tu aplicación. Sin embargo, si ambas instancias del paginador utilizan el parámetro de cadena de consulta `page` para almacenar la página actual, los dos paginadores entrarán en conflicto. Para resolver este conflicto, puedes pasar el nombre del parámetro de cadena de consulta que deseas utilizar para almacenar la página actual del paginador mediante el tercer argumento proporcionado a los métodos `paginate`, `simplePaginate` y `cursorPaginate`:

```php
use App\Models\User;

$users = User::where('votes', '>', 100)->paginate(
    $perPage = 15, $columns = ['*'], $pageName = 'users'
);
```

<a name="cursor-pagination"></a>
### Paginación por cursor

Aunque `paginate` y `simplePaginate` crean consultas utilizando la cláusula SQL "offset", la paginación por cursor funciona construyendo cláusulas "where" que comparan los valores de las columnas ordenadas contenidas en la consulta, ofreciendo el rendimiento de base de datos más eficiente disponible entre todos los métodos de paginación de Laravel. Este método de paginación es especialmente adecuado para conjuntos de datos grandes e interfaces de usuario de desplazamiento "infinito".

A diferencia de la paginación basada en offset, que incluye un número de página en la cadena de consulta de las URL generadas por el paginador, la paginación basada en cursor coloca una cadena de "cursor" en la cadena de consulta. El cursor es una cadena codificada que contiene la ubicación desde la que la siguiente consulta paginada debe empezar a paginar y la dirección en la que debe paginar:

```text
http://localhost/users?cursor=eyJpZCI6MTUsIl9wb2ludHNUb05leHRJdGVtcyI6dHJ1ZX0
```

Puedes crear una instancia de paginador basada en cursor mediante el método `cursorPaginate` que ofrece el constructor de consultas. Este método devuelve una instancia de `Illuminate\Pagination\CursorPaginator`:

```php
$users = DB::table('users')->orderBy('id')->cursorPaginate(15);
```

Una vez que hayas recuperado una instancia del paginador por cursor, puedes [mostrar los resultados de paginación](#displaying-pagination-results) como lo harías normalmente al utilizar los métodos `paginate` y `simplePaginate`. Para obtener más información sobre los métodos de instancia que ofrece el paginador por cursor, consulta la [documentación de métodos de instancia del paginador por cursor](#cursor-paginator-instance-methods).

> [!WARNING]
> Tu consulta debe contener una cláusula "order by" para poder aprovechar la paginación por cursor. Además, las columnas por las que se ordena la consulta deben pertenecer a la tabla que estás paginando.

<a name="cursor-vs-offset-pagination"></a>
#### Paginación por cursor frente a paginación por offset

Para ilustrar las diferencias entre la paginación por offset y la paginación por cursor, examinemos algunas consultas SQL de ejemplo. Ambas consultas siguientes mostrarán la "segunda página" de resultados de una tabla `users` ordenada por `id`:

```sql
# Offset Pagination...
select * from users order by id asc limit 15 offset 15;

# Cursor Pagination...
select * from users where id > 15 order by id asc limit 15;
```

La consulta de paginación por cursor ofrece las siguientes ventajas sobre la paginación por offset:

- Para conjuntos de datos grandes, la paginación por cursor ofrecerá un mejor rendimiento si las columnas de "order by" están indexadas. Esto se debe a que la cláusula "offset" escanea todos los datos que coincidieron anteriormente.
- Para conjuntos de datos con escrituras frecuentes, la paginación por offset puede omitir registros o mostrar duplicados si los resultados se han añadido o eliminado recientemente de la página que un usuario está viendo actualmente.

Sin embargo, la paginación por cursor tiene las siguientes limitaciones:

- Al igual que `simplePaginate`, la paginación por cursor solo se puede utilizar para mostrar enlaces de "Siguiente" y "Anterior" y no admite generar enlaces con números de página.
- Requiere que el orden se base en al menos una columna única o en una combinación de columnas que sean únicas. Las columnas con valores `null` no son compatibles.
- Las expresiones de consulta en cláusulas de "order by" solo son compatibles si tienen un alias y también se añaden a la cláusula "select".
- Las expresiones de consulta con parámetros no son compatibles.

<a name="manually-creating-a-paginator"></a>
### Creación manual de un paginador

A veces es posible que desees crear una instancia de paginación manualmente, pasándole un arreglo de elementos que ya tienes en memoria. Puedes hacerlo creando una instancia de `Illuminate\Pagination\Paginator`, `Illuminate\Pagination\LengthAwarePaginator` o `Illuminate\Pagination\CursorPaginator`, según tus necesidades.

Las clases `Paginator` y `CursorPaginator` no necesitan conocer el número total de elementos del conjunto de resultados; sin embargo, debido a ello, estas clases no tienen métodos para recuperar el índice de la última página. `LengthAwarePaginator` acepta casi los mismos argumentos que `Paginator`; sin embargo, requiere un recuento del número total de elementos del conjunto de resultados.

En otras palabras, `Paginator` corresponde al método `simplePaginate` del constructor de consultas, `CursorPaginator` corresponde al método `cursorPaginate` y `LengthAwarePaginator` corresponde al método `paginate`.

> [!WARNING]
> Al crear manualmente una instancia del paginador, debes "recortar" manualmente el arreglo de resultados que pasas al paginador. Si no sabes cómo hacerlo, consulta la función PHP [array_slice](https://secure.php.net/manual/en/function.array-slice.php).

<a name="customizing-pagination-urls"></a>
### Personalización de las URL de paginación

De forma predeterminada, los enlaces generados por el paginador coincidirán con el URI de la solicitud actual. Sin embargo, el método `withPath` del paginador te permite personalizar el URI que utiliza el paginador al generar enlaces. Por ejemplo, si quieres que el paginador genere enlaces como `http://example.com/admin/users?page=N`, debes pasar `/admin/users` al método `withPath`:

```php
use App\Models\User;

Route::get('/users', function () {
    $users = User::paginate(15);

    $users->withPath('/admin/users');

    // ...
});
```

<a name="appending-query-string-values"></a>
#### Añadir valores a la cadena de consulta

Puedes añadir valores a la cadena de consulta de los enlaces de paginación utilizando el método `appends`. Por ejemplo, para añadir `sort=votes` a cada enlace de paginación, debes hacer la siguiente llamada a `appends`:

```php
use App\Models\User;

Route::get('/users', function () {
    $users = User::paginate(15);

    $users->appends(['sort' => 'votes']);

    // ...
});
```

Puedes utilizar el método `withQueryString` si deseas añadir todos los valores de la cadena de consulta de la solicitud actual a los enlaces de paginación:

```php
$users = User::paginate(15)->withQueryString();
```

<a name="appending-hash-fragments"></a>
#### Añadir fragmentos hash

Si necesitas añadir un "fragmento hash" a las URL generadas por el paginador, puedes utilizar el método `fragment`. Por ejemplo, para añadir `#users` al final de cada enlace de paginación, debes invocar el método `fragment` de la siguiente manera:

```php
$users = User::paginate(15)->fragment('users');
```

<a name="displaying-pagination-results"></a>
## Visualización de los resultados de paginación

Al llamar al método `paginate`, recibirás una instancia de `Illuminate\Pagination\LengthAwarePaginator`, mientras que al llamar al método `simplePaginate` obtienes una instancia de `Illuminate\Pagination\Paginator`. Y, finalmente, al llamar al método `cursorPaginate` se devuelve una instancia de `Illuminate\Pagination\CursorPaginator`.

Estos objetos proporcionan varios métodos que describen el conjunto de resultados. Además de estos métodos auxiliares, las instancias del paginador son iteradores y se pueden recorrer como un arreglo. Por lo tanto, una vez que hayas recuperado los resultados, puedes mostrar los resultados y representar los enlaces de página utilizando [Blade](/docs/{{version}}/blade):

```blade
<div class="container">
    @foreach ($users as $user)
        {{ $user->name }}
    @endforeach
</div>

{{ $users->links() }}
```

El método `links` representará los enlaces al resto de las páginas del conjunto de resultados. Cada uno de estos enlaces ya contendrá la variable de cadena de consulta `page` adecuada. Recuerda que el HTML generado por el método `links` es compatible con el [framework CSS Tailwind](https://tailwindcss.com).

<a name="adjusting-the-pagination-link-window"></a>
### Ajuste de la ventana de enlaces de paginación

Cuando el paginador muestra los enlaces de paginación, se muestra el número de la página actual, así como enlaces para las tres páginas anteriores y posteriores a la página actual. Utilizando el método `onEachSide`, puedes controlar cuántos enlaces adicionales se muestran a cada lado de la página actual dentro de la ventana central y deslizante de enlaces generada por el paginador:

```blade
{{ $users->onEachSide(5)->links() }}
```

<a name="converting-results-to-json"></a>
### Conversión de resultados a JSON

Las clases del paginador de Laravel implementan el contrato de la interfaz `Illuminate\Contracts\Support\Jsonable` y exponen el método `toJson`, por lo que es muy fácil convertir tus resultados de paginación a JSON. También puedes convertir una instancia del paginador a JSON devolviéndola desde una ruta o una acción del controlador:

```php
use App\Models\User;

Route::get('/users', function () {
    return User::paginate();
});
```

El JSON del paginador incluirá información meta como `total`, `current_page`, `last_page` y más. Los registros de resultados están disponibles mediante la clave `data` en el arreglo JSON. Aquí tienes un ejemplo del JSON creado al devolver una instancia del paginador desde una ruta:

```json
{
   "total": 50,
   "per_page": 15,
   "current_page": 1,
   "last_page": 4,
   "first_page_url": "http://laravel.app?page=1",
   "last_page_url": "http://laravel.app?page=4",
   "next_page_url": "http://laravel.app?page=2",
   "prev_page_url": null,
   "path": "http://laravel.app",
   "from": 1,
   "to": 15,
   "data":[
        {
            // Record...
        },
        {
            // Record...
        }
   ]
}
```

<a name="customizing-the-pagination-view"></a>
## Personalización de la vista de paginación

De forma predeterminada, las vistas representadas para mostrar los enlaces de paginación son compatibles con el framework [Tailwind CSS](https://tailwindcss.com). Sin embargo, si no estás utilizando Tailwind, eres libre de definir tus propias vistas para representar estos enlaces. Al llamar al método `links` en una instancia del paginador, puedes pasar el nombre de la vista como primer argumento del método:

```blade
{{ $paginator->links('view.name') }}

<!-- Passing additional data to the view... -->
{{ $paginator->links('view.name', ['foo' => 'bar']) }}
```

Sin embargo, la forma más sencilla de personalizar las vistas de paginación es exportarlas a tu directorio `resources/views/vendor` utilizando el comando `vendor:publish`:

```shell
php artisan vendor:publish --tag=laravel-pagination
```

Este comando colocará las vistas en el directorio `resources/views/vendor/pagination` de tu aplicación. El archivo `tailwind.blade.php` dentro de este directorio corresponde a la vista de paginación predeterminada. Puedes editar este archivo para modificar el HTML de paginación.

Si deseas designar un archivo diferente como vista de paginación predeterminada, puedes invocar los métodos `defaultView` y `defaultSimpleView` del paginador dentro del método `boot` de tu clase `App\Providers\AppServiceProvider`:

```php
<?php

namespace App\Providers;

use Illuminate\Pagination\Paginator;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Paginator::defaultView('view-name');

        Paginator::defaultSimpleView('view-name');
    }
}
```

<a name="using-bootstrap"></a>
### Uso de Bootstrap

Laravel incluye vistas de paginación creadas utilizando [Bootstrap CSS](https://getbootstrap.com/). Para utilizar estas vistas en lugar de las vistas predeterminadas de Tailwind, puedes llamar a los métodos `useBootstrapFour` o `useBootstrapFive` del paginador dentro del método `boot` de tu clase `App\Providers\AppServiceProvider`:

```php
use Illuminate\Pagination\Paginator;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Paginator::useBootstrapFive();
    Paginator::useBootstrapFour();
}
```

<a name="paginator-instance-methods"></a>
## Métodos de instancia de Paginator / LengthAwarePaginator

Cada instancia del paginador proporciona información adicional de paginación mediante los siguientes métodos:

<div class="overflow-auto">

| Método | Descripción |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| `$paginator->count()` | Obtener el número de elementos de la página actual. |
| `$paginator->currentPage()` | Obtener el número de la página actual. |
| `$paginator->firstItem()` | Obtener el número de resultado del primer elemento de los resultados. |
| `$paginator->getOptions()` | Obtener las opciones del paginador. |
| `$paginator->getUrlRange($start, $end)` | Crear un rango de URL de paginación. |
| `$paginator->hasPages()` | Determinar si hay suficientes elementos para dividirlos en varias páginas. |
| `$paginator->hasMorePages()` | Determinar si hay más elementos en el almacén de datos. |
| `$paginator->items()` | Obtener los elementos de la página actual. |
| `$paginator->lastItem()` | Obtener el número de resultado del último elemento de los resultados. |
| `$paginator->lastPage()` | Obtener el número de página de la última página disponible. (No disponible al utilizar `simplePaginate`). |
| `$paginator->nextPageUrl()` | Obtener la URL de la siguiente página. |
| `$paginator->onFirstPage()` | Determinar si el paginador está en la primera página. |
| `$paginator->onLastPage()` | Determinar si el paginador está en la última página. |
| `$paginator->perPage()` | El número de elementos que se mostrarán por página. |
| `$paginator->previousPageUrl()` | Obtener la URL de la página anterior. |
| `$paginator->total()` | Determinar el número total de elementos coincidentes en el almacén de datos. (No disponible al utilizar `simplePaginate`). |
| `$paginator->url($page)` | Obtener la URL de un número de página determinado. |
| `$paginator->getPageName()` | Obtener la variable de cadena de consulta utilizada para almacenar la página. |
| `$paginator->setPageName($name)` | Establecer la variable de cadena de consulta utilizada para almacenar la página. |
| `$paginator->through($callback)` | Transformar cada elemento utilizando un callback. |

</div>

<a name="cursor-paginator-instance-methods"></a>
## Métodos de instancia de CursorPaginator

Cada instancia del paginador por cursor proporciona información adicional de paginación mediante los siguientes métodos:

<div class="overflow-auto">

| Método | Descripción |
| ------------------------------- | ----------------------------------------------------------------- |
| `$paginator->count()` | Obtener el número de elementos de la página actual. |
| `$paginator->cursor()` | Obtener la instancia actual del cursor. |
| `$paginator->getOptions()` | Obtener las opciones del paginador. |
| `$paginator->hasPages()` | Determinar si hay suficientes elementos para dividirlos en varias páginas. |
| `$paginator->hasMorePages()` | Determinar si hay más elementos en el almacén de datos. |
| `$paginator->getCursorName()` | Obtener la variable de cadena de consulta utilizada para almacenar el cursor. |
| `$paginator->items()` | Obtener los elementos de la página actual. |
| `$paginator->nextCursor()` | Obtener la instancia del cursor para el siguiente conjunto de elementos. |
| `$paginator->nextPageUrl()` | Obtener la URL de la siguiente página. |
| `$paginator->onFirstPage()` | Determinar si el paginador está en la primera página. |
| `$paginator->onLastPage()` | Determinar si el paginador está en la última página. |
| `$paginator->perPage()` | El número de elementos que se mostrarán por página. |
| `$paginator->previousCursor()` | Obtener la instancia del cursor para el conjunto anterior de elementos. |
| `$paginator->previousPageUrl()` | Obtener la URL de la página anterior. |
| `$paginator->setCursorName()` | Establecer la variable de cadena de consulta utilizada para almacenar el cursor. |
| `$paginator->url($cursor)` | Obtener la URL de una instancia de cursor determinada. |

</div>
