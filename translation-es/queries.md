# Base de datos: Query Builder

- [Introducción](#introduction)
- [Ejecutar consultas de base de datos](#running-database-queries)
    - [División de resultados en fragmentos](#chunking-results)
    - [Transmisión perezosa de resultados](#streaming-results-lazily)
    - [Agregados](#aggregates)
- [Instrucciones SELECT](#select-statements)
- [Expresiones sin procesar](#raw-expressions)
- [Uniones (joins)](#joins)
- [Uniones UNION](#unions)
- [Cláusulas WHERE básicas](#basic-where-clauses)
    - [Cláusulas WHERE](#where-clauses)
    - [Cláusulas OR WHERE](#or-where-clauses)
    - [Cláusulas WHERE NOT](#where-not-clauses)
    - [Cláusulas WHERE ANY / ALL / NONE](#where-any-all-none-clauses)
    - [Cláusulas WHERE de JSON](#json-where-clauses)
    - [Cláusulas WHERE adicionales](#additional-where-clauses)
    - [Agrupación lógica](#logical-grouping)
- [Cláusulas WHERE avanzadas](#advanced-where-clauses)
    - [Cláusulas WHERE EXISTS](#where-exists-clauses)
    - [Cláusulas WHERE de subconsulta](#subquery-where-clauses)
    - [Cláusulas WHERE de texto completo](#full-text-where-clauses)
    - [Cláusulas WHERE de similitud vectorial](#vector-similarity-clauses)
- [Ordenamiento, agrupación, límite y desplazamiento](#ordering-grouping-limit-and-offset)
    - [Ordenamiento](#ordering)
    - [Agrupación](#grouping)
    - [Límite y desplazamiento](#limit-and-offset)
- [Cláusulas condicionales](#conditional-clauses)
- [Instrucciones INSERT](#insert-statements)
    - [Upserts](#upserts)
- [Instrucciones UPDATE](#update-statements)
    - [Actualización de columnas JSON](#updating-json-columns)
    - [Incremento y decremento](#increment-and-decrement)
- [Instrucciones DELETE](#delete-statements)
- [Bloqueo pesimista](#pessimistic-locking)
- [Componentes de consulta reutilizables](#reusable-query-components)
- [Depuración](#debugging)

<a name="introduction"></a>
## Introducción

El constructor de consultas (query builder) de la base de datos de Laravel proporciona una interfaz fluida y conveniente para crear y ejecutar consultas de base de datos. Se puede utilizar para realizar la mayoría de las operaciones de base de datos en su aplicación y funciona perfectamente con todos los sistemas de base de datos compatibles con Laravel.

El constructor de consultas de Laravel utiliza la vinculación de parámetros de PDO para proteger su aplicación contra ataques de inyección SQL. No es necesario limpiar ni sanear las cadenas pasadas al constructor de consultas como vinculaciones de consulta.

> [!WARNING]
> PDO no admite la vinculación de nombres de columnas. Por lo tanto, nunca debe permitir que la entrada del usuario determine los nombres de columna a los que hacen referencia sus consultas, incluidas las columnas de "order by".

> [!WARNING]
> Solo el valor de una cláusula where se vincula como parámetro de consulta. Al pasar la entrada del usuario a un método que acepta tanto un operador como un valor, como `whereNot`, `whereRelation` o `wherePivot`, siempre debe especificar el operador explícitamente. Por ejemplo, utilice `whereNot('email', '=', $email)` en lugar de `whereNot('email', $email)`. Cuando se omite el operador, estos métodos pueden interpretar un valor como `<>` como el operador.

<a name="running-database-queries"></a>
## Ejecución de consultas de base de datos

<a name="retrieving-all-rows-from-a-table"></a>
#### Recuperación de todas las filas de una tabla

Puede utilizar el método `table` proporcionado por la fachada `DB` para iniciar una consulta. El método `table` devuelve una instancia fluida del constructor de consultas para la tabla indicada, lo que le permite encadenar más restricciones a la consulta y finalmente recuperar los resultados de la consulta mediante el método `get`:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\DB;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Mostrar una lista de todos los usuarios de la aplicación
     */
    public function index(): View
    {
        $users = DB::table('users')->get();

        return view('user.index', ['users' => $users]);
    }
}
```

El método `get` devuelve una instancia de `Illuminate\Support\Collection` que contiene los resultados de la consulta, donde cada resultado es una instancia del objeto PHP `stdClass`. Puede acceder al valor de cada columna accediendo a la columna como una propiedad del objeto:

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')->get();

foreach ($users as $user) {
    echo $user->name;
}
```

> [!NOTE]
> Las colecciones de Laravel proporcionan una variedad de métodos extremadamente potentes para mapear y reducir datos. Para obtener más información sobre las colecciones de Laravel, consulte la [documentación de colecciones](/docs/{{version}}/collections).

<a name="retrieving-a-single-row-column-from-a-table"></a>
#### Recuperación de una sola fila/columna de una tabla

Si solo necesita recuperar una sola fila de una tabla de base de datos, puede utilizar el método `first` de la fachada `DB`. Este método devolverá un solo objeto `stdClass`:

```php
$user = DB::table('users')->where('name', 'John')->first();

return $user->email;
```

Si desea recuperar una sola fila de una tabla de base de datos, pero quiere que se lance una `Illuminate\Database\RecordNotFoundException` si no se encuentra ninguna fila coincidente, puede utilizar el método `firstOrFail`. Si no se captura la `RecordNotFoundException`, se enviará automáticamente una respuesta HTTP 404 al cliente:

```php
$user = DB::table('users')->where('name', 'John')->firstOrFail();
```

Si no necesita una fila completa, puede extraer un solo valor de un registro usando el método `value`. Este método devolverá directamente el valor de la columna:

```php
$email = DB::table('users')->where('name', 'John')->value('email');
```

El método `soleValue` recupera el valor de la columna solo si exactamente una fila coincide con la consulta. Si no se encuentra ninguna fila coincidente, se lanzará una `Illuminate\Database\RecordsNotFoundException`. Si coincide más de una fila, se lanzará una `Illuminate\Database\MultipleRecordsFoundException`:

```php
$email = DB::table('users')->where('name', 'John')->soleValue('email');
```

Para recuperar una sola fila por el valor de su columna `id`, utilice el método `find`:

```php
$user = DB::table('users')->find(3);
```

<a name="retrieving-a-list-of-column-values"></a>
#### Recuperación de una lista de valores de columna

Si desea recuperar una instancia de `Illuminate\Support\Collection` que contenga los valores de una sola columna, puede utilizar el método `pluck`. En este ejemplo, recuperaremos una colección de títulos de usuarios:

```php
use Illuminate\Support\Facades\DB;

$titles = DB::table('users')->pluck('title');

foreach ($titles as $title) {
    echo $title;
}
```

Puede especificar la columna que la colección resultante debe usar como claves proporcionando un segundo argumento al método `pluck`:

```php
$titles = DB::table('users')->pluck('title', 'name');

foreach ($titles as $name => $title) {
    echo $title;
}
```

<a name="chunking-results"></a>
### División de resultados en fragmentos

Si necesita trabajar con miles de registros de base de datos, considere utilizar el método `chunk` proporcionado por la fachada `DB`. Este método recupera un pequeño fragmento de resultados a la vez y entrega cada fragmento a un closure para su procesamiento. Por ejemplo, recuperemos toda la tabla `users` en fragmentos de 100 registros a la vez:

```php
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\DB;

DB::table('users')->orderBy('id')->chunk(100, function (Collection $users) {
    foreach ($users as $user) {
        // ...
    }
});
```

Puede detener el procesamiento de fragmentos adicionales devolviendo `false` desde la clausura:

```php
DB::table('users')->orderBy('id')->chunk(100, function (Collection $users) {
    // Process the records...

    return false;
});
```

Si está actualizando registros de base de datos mientras divide los resultados en fragmentos, los resultados de sus fragmentos podrían cambiar de maneras inesperadas. Si planea actualizar los registros recuperados mientras los divide en fragmentos, siempre es mejor utilizar el método `chunkById` en su lugar. Este método paginará automáticamente los resultados según la clave primaria del registro:

```php
DB::table('users')->where('active', false)
    ->chunkById(100, function (Collection $users) {
        foreach ($users as $user) {
            DB::table('users')
                ->where('id', $user->id)
                ->update(['active' => true]);
        }
    });
```

Dado que los métodos `chunkById` y `lazyById` agregan sus propias condiciones "where" a la consulta que se está ejecutando, normalmente debe [agrupar lógicamente](#logical-grouping) sus propias condiciones dentro de una clausura:

```php
DB::table('users')->where(function ($query) {
    $query->where('credits', 1)->orWhere('credits', 2);
})->chunkById(100, function (Collection $users) {
    foreach ($users as $user) {
        DB::table('users')
            ->where('id', $user->id)
            ->update(['credits' => 3]);
    }
});
```

> [!WARNING]
> Al actualizar o eliminar registros dentro de la devolución de llamada de fragmento, cualquier cambio en la clave primaria o las claves foráneas podría afectar la consulta de fragmento. Esto podría hacer potencialmente que algunos registros no se incluyan en los resultados fragmentados.

<a name="streaming-results-lazily"></a>
### Transmisión perezosa de resultados

El método `lazy` funciona de manera similar al [método chunk](#chunking-results) en el sentido de que ejecuta la consulta en fragmentos. Sin embargo, en lugar de pasar cada fragmento a una devolución de llamada, el método `lazy()` devuelve una [LazyCollection](/docs/{{version}}/collections#lazy-collections), que le permite interactuar con los resultados como un solo flujo:

```php
use Illuminate\Support\Facades\DB;

DB::table('users')->orderBy('id')->lazy()->each(function (object $user) {
    // ...
});
```

Una vez más, si planea actualizar los registros recuperados mientras itera sobre ellos, es mejor utilizar los métodos `lazyById` o `lazyByIdDesc` en su lugar. Estos métodos paginarán automáticamente los resultados según la clave primaria del registro:

```php
DB::table('users')->where('active', false)
    ->lazyById()->each(function (object $user) {
        DB::table('users')
            ->where('id', $user->id)
            ->update(['active' => true]);
    });
```

> [!WARNING]
> Al actualizar o eliminar registros mientras itera sobre ellos, cualquier cambio en la clave primaria o las claves foráneas podría afectar la consulta de fragmento. Esto podría hacer potencialmente que algunos registros no se incluyan en los resultados.

<a name="aggregates"></a>
### Agregados

El constructor de consultas también proporciona una variedad de métodos para recuperar valores agregados como `count`, `max`, `min`, `avg` y `sum`. Puede llamar a cualquiera de estos métodos después de construir su consulta:

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')->count();

$price = DB::table('orders')->max('price');
```

Por supuesto, puede combinar estos métodos con otras cláusulas para ajustar cómo se calcula su valor agregado:

```php
$price = DB::table('orders')
    ->where('finalized', 1)
    ->avg('price');
```

<a name="determining-if-records-exist"></a>
#### Determinación de si existen registros

En lugar de utilizar el método `count` para determinar si existe algún registro que coincida con las restricciones de su consulta, puede utilizar los métodos `exists` y `doesntExist`:

```php
if (DB::table('orders')->where('finalized', 1)->exists()) {
    // ...
}

if (DB::table('orders')->where('finalized', 1)->doesntExist()) {
    // ...
}
```

<a name="select-statements"></a>
## Instrucciones SELECT

<a name="specifying-a-select-clause"></a>
#### Especificación de una cláusula SELECT

No siempre querrá seleccionar todas las columnas de una tabla de base de datos. Utilizando el método `select`, puede especificar una cláusula "select" personalizada para la consulta:

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')
    ->select('name', 'email as user_email')
    ->get();
```

El método `distinct` le permite forzar que la consulta devuelva resultados distintos:

```php
$users = DB::table('users')->distinct()->get();
```

Si ya tiene una instancia del constructor de consultas y desea agregar una columna a su cláusula select existente, puede utilizar el método `addSelect`:

```php
$query = DB::table('users')->select('name');

$users = $query->addSelect('age')->get();
```

<a name="raw-expressions"></a>
## Expresiones sin procesar

A veces puede necesitar insertar una cadena arbitraria en una consulta. Para crear una expresión de cadena sin procesar, puede utilizar el método `raw` proporcionado por la fachada `DB`:

```php
$users = DB::table('users')
    ->select(DB::raw('count(*) as user_count, status'))
    ->where('status', '<>', 1)
    ->groupBy('status')
    ->get();
```

> [!WARNING]
> Las instrucciones sin procesar se inyectarán en la consulta como cadenas, por lo que debe tener extrema precaución para evitar crear vulnerabilidades de inyección SQL.

<a name="raw-methods"></a>
### Métodos sin procesar

En lugar de utilizar el método `DB::raw`, también puede utilizar los siguientes métodos para insertar una expresión sin procesar en varias partes de su consulta. **Recuerde, Laravel no puede garantizar que una consulta que utilice expresiones sin procesar esté protegida contra vulnerabilidades de inyección SQL.**

<a name="selectraw"></a>
#### `selectRaw`

El método `selectRaw` se puede utilizar en lugar de `addSelect(DB::raw(/* ... */))`. Este método acepta un arreglo opcional de vínculos como segundo argumento:

```php
$orders = DB::table('orders')
    ->selectRaw('price * ? as price_with_tax', [1.0825])
    ->get();
```

<a name="whereraw-orwhereraw"></a>
#### `whereRaw / orWhereRaw`

Los métodos `whereRaw` y `orWhereRaw` se pueden utilizar para inyectar una cláusula "where" sin procesar en su consulta. Estos métodos aceptan un arreglo opcional de vínculos como su segundo argumento:

```php
$orders = DB::table('orders')
    ->whereRaw('price > IF(state = "TX", ?, 100)', [200])
    ->get();
```

<a name="havingraw-orhavingraw"></a>
#### `havingRaw / orHavingRaw`

Los métodos `havingRaw` y `orHavingRaw` se pueden utilizar para proporcionar una cadena sin procesar como el valor de la cláusula "having". Estos métodos aceptan un arreglo opcional de vínculos como su segundo argumento:

```php
$orders = DB::table('orders')
    ->select('department', DB::raw('SUM(price) as total_sales'))
    ->groupBy('department')
    ->havingRaw('SUM(price) > ?', [2500])
    ->get();
```

<a name="orderbyraw"></a>
#### `orderByRaw`

El método `orderByRaw` se puede utilizar para proporcionar una cadena sin procesar como el valor de la cláusula "order by":

```php
$orders = DB::table('orders')
    ->orderByRaw('updated_at - created_at DESC')
    ->get();
```

<a name="groupbyraw"></a>
#### `groupByRaw`

El método `groupByRaw` se puede utilizar para proporcionar una cadena sin procesar como el valor de la cláusula `group by`:

```php
$orders = DB::table('orders')
    ->select('city', 'state')
    ->groupByRaw('city, state')
    ->get();
```

<a name="joins"></a>
## Uniones (joins)

<a name="inner-join-clause"></a>
#### Cláusula de unión interna (inner join)

El constructor de consultas también permite agregar cláusulas de unión a las consultas. Para realizar una unión interna básica, puede usar el método `join` en una instancia del constructor de consultas. El primer argumento del método `join` es el nombre de la tabla con la que se hará la unión; los argumentos restantes especifican las condiciones de columna de esta unión. Incluso puede unir varias tablas en una sola consulta:

```php
use Illuminate\Support\Facades\DB;

$users = DB::table('users')
    ->join('contacts', 'users.id', '=', 'contacts.user_id')
    ->join('orders', 'users.id', '=', 'orders.user_id')
    ->select('users.*', 'contacts.phone', 'orders.price')
    ->get();
```

<a name="left-join-right-join-clause"></a>
#### Cláusula de unión izquierda / derecha (left join / right join)

Si desea realizar una "unión izquierda" (left join) o una "unión derecha" (right join) en lugar de una "unión interna" (inner join), utilice los métodos `leftJoin` o `rightJoin`. Estos métodos tienen la misma firma que el método `join`:

```php
$users = DB::table('users')
    ->leftJoin('posts', 'users.id', '=', 'posts.user_id')
    ->get();

$users = DB::table('users')
    ->rightJoin('posts', 'users.id', '=', 'posts.user_id')
    ->get();
```

<a name="cross-join-clause"></a>
#### Cláusula de unión cruzada (cross join)

Puede utilizar el método `crossJoin` para realizar una "unión cruzada" (cross join). Las uniones cruzadas generan un producto cartesiano entre la primera tabla y la tabla unida:

```php
$sizes = DB::table('sizes')
    ->crossJoin('colors')
    ->get();
```

<a name="advanced-join-clauses"></a>
#### Cláusulas de unión avanzadas

También puede especificar cláusulas de unión más avanzadas. Para empezar, pase una clausura como el segundo argumento al método `join`. La clausura recibirá una instancia de `Illuminate\Database\Query\JoinClause` que le permite especificar restricciones en la cláusula de "join":

```php
DB::table('users')
    ->join('contacts', function (JoinClause $join) {
        $join->on('users.id', '=', 'contacts.user_id')->orOn(/* ... */);
    })
    ->get();
```

Si desea utilizar una cláusula "where" en sus uniones, puede utilizar los métodos `where` y `orWhere` proporcionados por la instancia `JoinClause`. En lugar de comparar dos columnas, estos métodos compararán la columna con un valor:

```php
DB::table('users')
    ->join('contacts', function (JoinClause $join) {
        $join->on('users.id', '=', 'contacts.user_id')
            ->where('contacts.user_id', '>', 5);
    })
    ->get();
```

<a name="subquery-joins"></a>
#### Uniones con subconsultas

Puede utilizar los métodos `joinSub`, `leftJoinSub` y `rightJoinSub` para unir una consulta a una subconsulta. Cada uno de estos métodos recibe tres argumentos: la subconsulta, su alias de tabla y una clausura que define las columnas relacionadas. En este ejemplo, recuperaremos una colección de usuarios donde cada registro de usuario también contiene la marca de tiempo `created_at` de la publicación de blog más reciente del usuario:

```php
$latestPosts = DB::table('posts')
    ->select('user_id', DB::raw('MAX(created_at) as last_post_created_at'))
    ->where('is_published', true)
    ->groupBy('user_id');

$users = DB::table('users')
    ->joinSub($latestPosts, 'latest_posts', function (JoinClause $join) {
        $join->on('users.id', '=', 'latest_posts.user_id');
    })->get();
```

<a name="lateral-joins"></a>
#### Uniones laterales

> [!WARNING]
> Actualmente, las uniones laterales son compatibles con PostgreSQL, MySQL >= 8.0.14 y SQL Server.

Puede utilizar los métodos `joinLateral` y `leftJoinLateral` para realizar una "unión lateral" (lateral join) con una subconsulta. Cada uno de estos métodos recibe dos argumentos: la subconsulta y su alias de tabla. Las condiciones de unión deben especificarse dentro de la cláusula `where` de la subconsulta indicada. Las uniones laterales se evalúan para cada fila y pueden referenciar columnas externas a la subconsulta.

En este ejemplo, recuperaremos una colección de usuarios junto con las tres publicaciones de blog más recientes de cada usuario. Cada usuario puede producir hasta tres filas en el conjunto de resultados: una por cada una de sus publicaciones de blog más recientes. La condición de unión se especifica con una cláusula `whereColumn` dentro de la subconsulta, referenciando la fila del usuario actual:

```php
$latestPosts = DB::table('posts')
    ->select('id as post_id', 'title as post_title', 'created_at as post_created_at')
    ->whereColumn('user_id', 'users.id')
    ->orderBy('created_at', 'desc')
    ->limit(3);

$users = DB::table('users')
    ->joinLateral($latestPosts, 'latest_posts')
    ->get();
```

<a name="unions"></a>
## Uniones UNION

El constructor de consultas también proporciona un método conveniente para "unir" (union) dos o más consultas. Por ejemplo, puede crear una consulta inicial y utilizar el método `union` para unirla con más consultas:

```php
use Illuminate\Support\Facades\DB;

$usersWithoutFirstName = DB::table('users')
    ->whereNull('first_name');

$users = DB::table('users')
    ->whereNull('last_name')
    ->union($usersWithoutFirstName)
    ->get();
```

Además del método `union`, el constructor de consultas proporciona un método `unionAll`. Las consultas combinadas con el método `unionAll` no eliminarán sus resultados duplicados. El método `unionAll` tiene la misma firma de método que el método `union`.

<a name="basic-where-clauses"></a>
## Cláusulas WHERE básicas

<a name="where-clauses"></a>
### Cláusulas WHERE

Puede utilizar el método `where` del constructor de consultas para agregar cláusulas "where" a la consulta. La llamada más básica al método `where` requiere tres argumentos. El primer argumento es el nombre de la columna. El segundo argumento es un operador, que puede ser cualquiera de los operadores compatibles con la base de datos. El tercer argumento es el valor contra el que se comparará el valor de la columna.

Por ejemplo, la siguiente consulta recupera usuarios donde el valor de la columna `votes` es igual a `100` y el valor de la columna `age` es mayor que `35`:

```php
$users = DB::table('users')
    ->where('votes', '=', 100)
    ->where('age', '>', 35)
    ->get();
```

Por conveniencia, si desea verificar que una columna es igual (`=`) a un valor dado, puede pasar el valor como el segundo argumento al método `where`. Laravel supondrá que desea utilizar el operador `=`:

```php
$users = DB::table('users')->where('votes', 100)->get();
```

También puede proporcionar un arreglo asociativo al método `where` para consultar rápidamente contra múltiples columnas:

```php
$users = DB::table('users')->where([
    'first_name' => 'Jane',
    'last_name' => 'Doe',
])->get();
```

Como se mencionó anteriormente, puede utilizar cualquier operador compatible con su sistema de base de datos:

```php
$users = DB::table('users')
    ->where('votes', '>=', 100)
    ->get();

$users = DB::table('users')
    ->where('votes', '<>', 100)
    ->get();

$users = DB::table('users')
    ->where('name', 'like', 'T%')
    ->get();
```

También puede pasar un arreglo de condiciones al método `where`. Cada elemento del arreglo debe ser un arreglo que contenga los tres argumentos que normalmente se pasan al método `where`:

```php
$users = DB::table('users')->where([
    ['status', '=', '1'],
    ['subscribed', '<>', '1'],
])->get();
```

> [!WARNING]
> PDO no admite la vinculación de nombres de columnas. Por lo tanto, nunca debe permitir que la entrada del usuario determine los nombres de columna a los que hacen referencia sus consultas, incluidas las columnas de "order by".

> [!WARNING]
> MySQL y MariaDB convierten automáticamente las cadenas a enteros en las comparaciones entre cadenas y números. En este proceso, las cadenas no numéricas se convierten a `0`, lo que puede llevar a resultados inesperados. Por ejemplo, si su tabla tiene una columna `secret` con un valor de `aaa` y ejecuta `User::where('secret', 0)`, esa fila será devuelta. Para evitar esto, asegúrese de que todos los valores se conviertan a sus tipos apropiados antes de usarlos en consultas.

<a name="or-where-clauses"></a>
### Cláusulas OR WHERE

Al encadenar llamadas al método `where` del constructor de consultas, las cláusulas "where" se unirán utilizando el operador `and`. Sin embargo, puede utilizar el método `orWhere` para unir una cláusula a la consulta usando el operador `or`. El método `orWhere` acepta los mismos argumentos que el método `where`:

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhere('name', 'John')
    ->get();
```

Si necesita agrupar una condición "or" entre paréntesis, puede pasar una clausura como el primer argumento al método `orWhere`:

```php
use Illuminate\Database\Query\Builder;

$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhere(function (Builder $query) {
        $query->where('name', 'Abigail')
            ->where('votes', '>', 50);
        })
    ->get();
```

El ejemplo anterior producirá el siguiente SQL:

```sql
select * from users where votes > 100 or (name = 'Abigail' and votes > 50)
```

> [!WARNING]
> Siempre debe agrupar las llamadas a `orWhere` para evitar un comportamiento inesperado cuando se aplican alcances globales.

<a name="where-not-clauses"></a>
### Cláusulas WHERE NOT

Los métodos `whereNot` y `orWhereNot` se pueden utilizar para negar un grupo dado de restricciones de consulta. Por ejemplo, la siguiente consulta excluye los productos que están en liquidación o que tienen un precio inferior a diez:

```php
$products = DB::table('products')
    ->whereNot(function (Builder $query) {
        $query->where('clearance', true)
            ->orWhere('price', '<', 10);
        })
    ->get();
```

Los métodos `whereNot` y `orWhereNot` también aceptan una columna, un operador y un valor:

```php
$users = DB::table('users')
    ->whereNot('email', '=', $email)
    ->get();
```

<a name="where-any-all-none-clauses"></a>
### Cláusulas WHERE ANY / ALL / NONE

A veces puede necesitar aplicar las mismas restricciones de consulta a múltiples columnas. Por ejemplo, puede querer recuperar todos los registros donde alguna columna de una lista dada coincide con un valor dado mediante `LIKE`. Puede lograr esto utilizando el método `whereAny`:

```php
$users = DB::table('users')
    ->where('active', true)
    ->whereAny([
        'name',
        'email',
        'phone',
    ], 'like', 'Example%')
    ->get();
```

La consulta anterior dará como resultado el siguiente SQL:

```sql
SELECT *
FROM users
WHERE active = true AND (
    name LIKE 'Example%' OR
    email LIKE 'Example%' OR
    phone LIKE 'Example%'
)
```

De manera similar, el método `whereAll` se puede utilizar para recuperar registros donde todas las columnas dadas coinciden con una restricción dada:

```php
$posts = DB::table('posts')
    ->where('published', true)
    ->whereAll([
        'title',
        'content',
    ], 'like', '%Laravel%')
    ->get();
```

La consulta anterior dará como resultado el siguiente SQL:

```sql
SELECT *
FROM posts
WHERE published = true AND (
    title LIKE '%Laravel%' AND
    content LIKE '%Laravel%'
)
```

El método `whereNone` se puede utilizar para recuperar registros donde ninguna de las columnas dadas coincide con una restricción dada:

```php
$albums = DB::table('albums')
    ->where('published', true)
    ->whereNone([
        'title',
        'lyrics',
        'tags',
    ], 'like', '%explicit%')
    ->get();
```

La consulta anterior dará como resultado el siguiente SQL:

```sql
SELECT *
FROM albums
WHERE published = true AND NOT (
    title LIKE '%explicit%' OR
    lyrics LIKE '%explicit%' OR
    tags LIKE '%explicit%'
)
```

<a name="json-where-clauses"></a>
### Cláusulas WHERE de JSON

Laravel también admite consultar tipos de columna JSON en bases de datos que proporcionan compatibilidad con tipos de columna JSON. Actualmente, esto incluye MariaDB 10.3+, MySQL 8.0+, PostgreSQL 12.0+, SQL Server 2017+ y SQLite 3.39.0+. Para consultar una columna JSON, utilice el operador `->`:

```php
$users = DB::table('users')
    ->where('preferences->dining->meal', 'salad')
    ->get();

$users = DB::table('users')
    ->whereIn('preferences->dining->meal', ['pasta', 'salad', 'sandwiches'])
    ->get();
```

Puede utilizar los métodos `whereJsonContains` y `whereJsonDoesntContain` para consultar arreglos JSON:

```php
$users = DB::table('users')
    ->whereJsonContains('options->languages', 'en')
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContain('options->languages', 'en')
    ->get();
```

Si su aplicación utiliza las bases de datos MariaDB, MySQL o PostgreSQL, puede pasar un arreglo de valores a los métodos `whereJsonContains` y `whereJsonDoesntContain`:

```php
$users = DB::table('users')
    ->whereJsonContains('options->languages', ['en', 'de'])
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContain('options->languages', ['en', 'de'])
    ->get();
```

Además, puede utilizar los métodos `whereJsonContainsKey` o `whereJsonDoesntContainKey` para recuperar los resultados que incluyen o no incluyen una clave JSON:

```php
$users = DB::table('users')
    ->whereJsonContainsKey('preferences->dietary_requirements')
    ->get();

$users = DB::table('users')
    ->whereJsonDoesntContainKey('preferences->dietary_requirements')
    ->get();
```

Finalmente, puede utilizar el método `whereJsonLength` para consultar arreglos JSON por su longitud:

```php
$users = DB::table('users')
    ->whereJsonLength('options->languages', 0)
    ->get();

$users = DB::table('users')
    ->whereJsonLength('options->languages', '>', 1)
    ->get();
```

<a name="additional-where-clauses"></a>
### Cláusulas WHERE adicionales

**whereLike / orWhereLike / whereNotLike / orWhereNotLike**

El método `whereLike` permite agregar cláusulas «LIKE» a la consulta para buscar patrones. Estos métodos ofrecen una forma independiente del motor de base de datos de realizar búsquedas de cadenas y permiten activar la distinción entre mayúsculas y minúsculas. De forma predeterminada, las búsquedas no distinguen entre mayúsculas y minúsculas:

```php
$users = DB::table('users')
    ->whereLike('name', '%John%')
    ->get();
```

Puede habilitar una búsqueda que distinga mayúsculas de minúsculas mediante el argumento `caseSensitive`:

```php
$users = DB::table('users')
    ->whereLike('name', '%John%', caseSensitive: true)
    ->get();
```

El método `orWhereLike` le permite agregar una cláusula "or" con una condición LIKE:

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhereLike('name', '%John%')
    ->get();
```

El método `whereNotLike` le permite agregar cláusulas "NOT LIKE" a su consulta:

```php
$users = DB::table('users')
    ->whereNotLike('name', '%John%')
    ->get();
```

De manera similar, puede utilizar `orWhereNotLike` para agregar una cláusula "or" con una condición NOT LIKE:

```php
$users = DB::table('users')
    ->where('votes', '>', 100)
    ->orWhereNotLike('name', '%John%')
    ->get();
```

> [!WARNING]
> La opción de búsqueda que distingue mayúsculas de minúsculas de `whereLike` actualmente no es compatible con SQL Server.

**whereIn / whereNotIn / orWhereIn / orWhereNotIn**

El método `whereIn` verifica que el valor de una columna dada esté contenido en el arreglo dado:

```php
$users = DB::table('users')
    ->whereIn('id', [1, 2, 3])
    ->get();
```

El método `whereNotIn` verifica que el valor de la columna dada no esté contenido en el arreglo dado:

```php
$users = DB::table('users')
    ->whereNotIn('id', [1, 2, 3])
    ->get();
```

También puede proporcionar un objeto de consulta como el segundo argumento del método `whereIn`:

```php
$activeUsers = DB::table('users')->select('id')->where('is_active', 1);

$comments = DB::table('comments')
    ->whereIn('user_id', $activeUsers)
    ->get();
```

El ejemplo anterior producirá el siguiente SQL:

```sql
select * from comments where user_id in (
    select id
    from users
    where is_active = 1
)
```

> [!NOTE]
> Si está agregando un arreglo grande de valores enteros vinculados a su consulta, los métodos `whereIntegerInRaw` o `whereIntegerNotInRaw` se pueden utilizar para reducir enormemente su uso de memoria.

**whereBetween / orWhereBetween**

El método `whereBetween` verifica que el valor de una columna esté entre dos valores:

```php
$users = DB::table('users')
    ->whereBetween('votes', [1, 100])
    ->get();
```

**whereNotBetween / orWhereNotBetween**

El método `whereNotBetween` comprueba que el valor de una columna quede fuera del intervalo delimitado por dos valores:

```php
$users = DB::table('users')
    ->whereNotBetween('votes', [1, 100])
    ->get();
```

**whereBetweenColumns / whereNotBetweenColumns / orWhereBetweenColumns / orWhereNotBetweenColumns**

El método `whereBetweenColumns` verifica que el valor de una columna esté entre los dos valores de dos columnas en la misma fila de la tabla:

```php
$patients = DB::table('patients')
    ->whereBetweenColumns('weight', ['minimum_allowed_weight', 'maximum_allowed_weight'])
    ->get();
```

El método `whereNotBetweenColumns` comprueba que el valor de una columna quede fuera del intervalo delimitado por los valores de otras dos columnas de la misma fila de la tabla:

```php
$patients = DB::table('patients')
    ->whereNotBetweenColumns('weight', ['minimum_allowed_weight', 'maximum_allowed_weight'])
    ->get();
```

**whereValueBetween / whereValueNotBetween / orWhereValueBetween / orWhereValueNotBetween**

El método `whereValueBetween` verifica que un valor dado esté entre los valores de dos columnas del mismo tipo en la misma fila de tabla:

```php
$products = DB::table('products')
    ->whereValueBetween(100, ['min_price', 'max_price'])
    ->get();
```

El método `whereValueNotBetween` comprueba que un valor quede fuera del intervalo delimitado por los valores de dos columnas de la misma fila de la tabla:

```php
$products = DB::table('products')
    ->whereValueNotBetween(100, ['min_price', 'max_price'])
    ->get();
```

**whereNull / whereNotNull / orWhereNull / orWhereNotNull**

El método `whereNull` verifica que el valor de la columna dada sea `NULL`:

```php
$users = DB::table('users')
    ->whereNull('updated_at')
    ->get();
```

El método `whereNotNull` verifica que el valor de la columna no sea `NULL`:

```php
$users = DB::table('users')
    ->whereNotNull('updated_at')
    ->get();
```

**whereNullSafeEquals / orWhereNullSafeEquals**

Los métodos `whereNullSafeEquals` y `orWhereNullSafeEquals` se pueden utilizar para comparar el valor de una columna contra un valor dado tratando dos valores `NULL` como iguales:

```php
$lastLoginIp = $request->input('last_login_ip');

$users = DB::table('users')
    ->whereNullSafeEquals('last_login_ip', $lastLoginIp)
    ->get();
```

**whereDate / whereMonth / whereDay / whereYear / whereTime**

El método `whereDate` se puede utilizar para comparar el valor de una columna contra una fecha:

```php
$users = DB::table('users')
    ->whereDate('created_at', '2016-12-31')
    ->get();
```

El método `whereMonth` se puede utilizar para comparar el valor de una columna contra un mes específico:

```php
$users = DB::table('users')
    ->whereMonth('created_at', '12')
    ->get();
```

El método `whereDay` se puede utilizar para comparar el valor de una columna contra un día específico del mes:

```php
$users = DB::table('users')
    ->whereDay('created_at', '31')
    ->get();
```

El método `whereYear` se puede utilizar para comparar el valor de una columna contra un año específico:

```php
$users = DB::table('users')
    ->whereYear('created_at', '2016')
    ->get();
```

El método `whereTime` se puede utilizar para comparar el valor de una columna contra una hora específica:

```php
$users = DB::table('users')
    ->whereTime('created_at', '=', '11:20:45')
    ->get();
```

**wherePast / whereFuture / whereToday / whereBeforeToday / whereAfterToday**

Los métodos `wherePast` y `whereFuture` se pueden utilizar para determinar si el valor de una columna está en el pasado o en el futuro:

```php
$invoices = DB::table('invoices')
    ->wherePast('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereFuture('due_at')
    ->get();
```

Los métodos `whereNowOrPast` y `whereNowOrFuture` permiten determinar si el valor de una columna está en el pasado o en el futuro, incluida la fecha y la hora actuales:

```php
$invoices = DB::table('invoices')
    ->whereNowOrPast('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereNowOrFuture('due_at')
    ->get();
```

Los métodos `whereToday`, `whereBeforeToday` y `whereAfterToday` se pueden utilizar para determinar si el valor de una columna es hoy, antes de hoy o después de hoy, respectivamente:

```php
$invoices = DB::table('invoices')
    ->whereToday('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereBeforeToday('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereAfterToday('due_at')
    ->get();
```

De manera similar, los métodos `whereTodayOrBefore` y `whereTodayOrAfter` permiten determinar si el valor de una columna corresponde a una fecha anterior o posterior a hoy, incluida la fecha de hoy:

```php
$invoices = DB::table('invoices')
    ->whereTodayOrBefore('due_at')
    ->get();

$invoices = DB::table('invoices')
    ->whereTodayOrAfter('due_at')
    ->get();
```

**whereColumn / orWhereColumn**

El método `whereColumn` se puede utilizar para verificar que dos columnas sean iguales:

```php
$users = DB::table('users')
    ->whereColumn('first_name', 'last_name')
    ->get();
```

También puede pasar un operador de comparación al método `whereColumn`:

```php
$users = DB::table('users')
    ->whereColumn('updated_at', '>', 'created_at')
    ->get();
```

También puede pasar un arreglo de comparaciones de columnas al método `whereColumn`. Estas condiciones se unirán utilizando el operador `and`:

```php
$users = DB::table('users')
    ->whereColumn([
        ['first_name', '=', 'last_name'],
        ['updated_at', '>', 'created_at'],
    ])->get();
```

<a name="logical-grouping"></a>
### Agrupación lógica

A veces puede necesitar agrupar varias cláusulas "where" entre paréntesis para lograr la agrupación lógica deseada de su consulta. De hecho, en general siempre debe agrupar las llamadas al método `orWhere` entre paréntesis para evitar un comportamiento de consulta inesperado. Para lograr esto, puede pasar una clausura al método `where`:

```php
$users = DB::table('users')
    ->where('name', '=', 'John')
    ->where(function (Builder $query) {
        $query->where('votes', '>', 100)
            ->orWhere('title', '=', 'Admin');
    })
    ->get();
```

Como puede ver, pasar una clausura al método `where` indica al constructor de consultas que inicie un grupo de restricciones. La clausura recibe una instancia del constructor que permite establecer las restricciones que deben quedar dentro del grupo entre paréntesis. El ejemplo anterior genera el siguiente SQL:

```sql
select * from users where name = 'John' and (votes > 100 or title = 'Admin')
```

> [!WARNING]
> Siempre debe agrupar las llamadas a `orWhere` para evitar un comportamiento inesperado cuando se aplican alcances globales.

<a name="advanced-where-clauses"></a>
## Cláusulas WHERE avanzadas

<a name="where-exists-clauses"></a>
### Cláusulas WHERE EXISTS

El método `whereExists` le permite escribir cláusulas SQL "where exists". El método `whereExists` acepta una clausura que recibirá una instancia del constructor de consultas, lo que le permite definir la consulta que debe colocarse dentro de la cláusula "exists":

```php
$users = DB::table('users')
    ->whereExists(function (Builder $query) {
        $query->select(DB::raw(1))
            ->from('orders')
            ->whereColumn('orders.user_id', 'users.id');
    })
    ->get();
```

Como alternativa, puede proporcionar un objeto de consulta al método `whereExists` en lugar de una clausura:

```php
$orders = DB::table('orders')
    ->select(DB::raw(1))
    ->whereColumn('orders.user_id', 'users.id');

$users = DB::table('users')
    ->whereExists($orders)
    ->get();
```

Ambos ejemplos anteriores producirán el siguiente SQL:

```sql
select * from users
where exists (
    select 1
    from orders
    where orders.user_id = users.id
)
```

<a name="subquery-where-clauses"></a>
### Cláusulas WHERE de subconsulta

A veces puede necesitar construir una cláusula "where" que compare los resultados de una subconsulta con un valor dado. Puede lograr esto pasando una clausura y un valor al método `where`. Por ejemplo, la siguiente consulta recuperará todos los usuarios que tengan una "membresía" reciente de un tipo dado;

```php
use App\Models\User;
use Illuminate\Database\Query\Builder;

$users = User::where(function (Builder $query) {
    $query->select('type')
        ->from('membership')
        ->whereColumn('membership.user_id', 'users.id')
        ->orderByDesc('membership.start_date')
        ->limit(1);
}, 'Pro')->get();
```

O bien, puede necesitar construir una cláusula "where" que compare una columna con los resultados de una subconsulta. Puede lograr esto pasando una columna, un operador y una clausura al método `where`. Por ejemplo, la siguiente consulta recuperará todos los registros de ingresos donde el monto es menor que el promedio;

```php
use App\Models\Income;
use Illuminate\Database\Query\Builder;

$incomes = Income::where('amount', '<', function (Builder $query) {
    $query->selectRaw('avg(i.amount)')->from('incomes as i');
})->get();
```

<a name="full-text-where-clauses"></a>
### Cláusulas WHERE de texto completo

> [!WARNING]
> Actualmente, las cláusulas where de texto completo son compatibles con MariaDB, MySQL y PostgreSQL.

Los métodos `whereFullText` y `orWhereFullText` se pueden utilizar para agregar cláusulas "where" de texto completo a una consulta para columnas que tienen [índices de texto completo](/docs/{{version}}/migrations#available-index-types). Laravel transformará estos métodos en el SQL apropiado para el sistema de base de datos subyacente. Por ejemplo, se generará una cláusula `MATCH AGAINST` para las aplicaciones que utilizan MariaDB o MySQL:

```php
$users = DB::table('users')
    ->whereFullText('bio', 'web developer')
    ->get();
```

<a name="vector-similarity-clauses"></a>
### Cláusulas WHERE de similitud vectorial

> [!NOTE]
> Actualmente, las cláusulas de similitud vectorial son compatibles con conexiones PostgreSQL que utilizan la extensión `pgvector` y con MariaDB 11.7 o posterior. Para obtener información sobre cómo definir columnas e índices vectoriales, consulte la [documentación de migraciones](/docs/{{version}}/migrations#available-column-types).

El método `whereVectorSimilarTo` filtra los resultados según su similitud coseno con un vector dado y los ordena por relevancia. El umbral `minSimilarity` debe estar entre `0.0` y `1.0`; `1.0` representa una coincidencia exacta:

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

Cuando se proporciona una cadena simple como el argumento vectorial, Laravel generará automáticamente embeddings para ella utilizando el [SDK de IA de Laravel](/docs/{{version}}/ai-sdk#embeddings):

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', 'Best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

Por defecto, `whereVectorSimilarTo` también ordena los resultados por distancia (los más similares primero). Puede desactivar este ordenamiento pasando `false` como el argumento `order`:

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4, order: false)
    ->orderBy('created_at', 'desc')
    ->limit(10)
    ->get();
```

Si necesita más control, puede utilizar los métodos `selectVectorDistance`, `whereVectorDistanceLessThan` y `orderByVectorDistance` de forma independiente:

```php
$documents = DB::table('documents')
    ->select('*')
    ->selectVectorDistance('embedding', $queryEmbedding, as: 'distance')
    ->whereVectorDistanceLessThan('embedding', $queryEmbedding, maxDistance: 0.3)
    ->orderByVectorDistance('embedding', $queryEmbedding)
    ->limit(10)
    ->get();
```

Al utilizar PostgreSQL, la extensión `pgvector` debe cargarse antes de que se puedan crear columnas `vector`:

```php
Schema::ensureVectorExtensionExists();
```

<a name="ordering-grouping-limit-and-offset"></a>
## Ordenamiento, agrupación, límite y desplazamiento

<a name="ordering"></a>
### Ordenamiento

<a name="orderby"></a>
#### El método `orderBy`

El método `orderBy` le permite ordenar los resultados de la consulta por una columna dada. El primer argumento aceptado por el método `orderBy` debe ser la columna por la que desea ordenar, mientras que el segundo argumento determina la dirección del ordenamiento y puede ser `asc` o `desc`:

```php
$users = DB::table('users')
    ->orderBy('name', 'desc')
    ->get();
```

Para ordenar por múltiples columnas, simplemente puede invocar `orderBy` tantas veces como sea necesario:

```php
$users = DB::table('users')
    ->orderBy('name', 'desc')
    ->orderBy('email', 'asc')
    ->get();
```

La dirección de ordenamiento es opcional y es ascendente por defecto. Si desea ordenar en orden descendente, puede especificar el segundo argumento para el método `orderBy`, o simplemente utilizar `orderByDesc`:

```php
$users = DB::table('users')
    ->orderByDesc('verified_at')
    ->get();
```

Finalmente, utilizando el operador `->`, los resultados se pueden ordenar por un valor dentro de una columna JSON:

```php
$corporations = DB::table('corporations')
    ->where('country', 'US')
    ->orderBy('location->state')
    ->get();
```

<a name="latest-oldest"></a>
#### Los métodos `latest` y `oldest`

Los métodos `latest` y `oldest` le permiten ordenar fácilmente los resultados por fecha. Por defecto, el resultado se ordenará por la columna `created_at` de la tabla. O bien, puede pasar el nombre de la columna por la que desea ordenar:

```php
$user = DB::table('users')
    ->latest()
    ->first();
```

<a name="sequence-ordering"></a>
#### Ordenamiento por secuencia

El método `inOrderOf` le permite ordenar los resultados de la consulta utilizando una secuencia de valores, como cadenas o enumeraciones:

```php
$orders = DB::table('orders')
    ->inOrderOf('status', [OrderStatus::Shipped, OrderStatus::Delivered, OrderStatus::Cancelled])
    ->get();
```

<a name="random-ordering"></a>
#### Ordenamiento aleatorio

El método `inRandomOrder` se puede utilizar para ordenar los resultados de la consulta aleatoriamente. Por ejemplo, puede utilizar este método para obtener un usuario aleatorio:

```php
$randomUser = DB::table('users')
    ->inRandomOrder()
    ->first();
```

<a name="removing-existing-orderings"></a>
#### Eliminación de ordenamientos existentes

El método `reorder` elimina todas las cláusulas de "order by" que se han aplicado previamente a la consulta:

```php
$query = DB::table('users')->orderBy('name');

$unorderedUsers = $query->reorder()->get();
```

Puede pasar una columna y una dirección al llamar al método `reorder` para eliminar todas las cláusulas de "order by" existentes y aplicar un orden completamente nuevo a la consulta:

```php
$query = DB::table('users')->orderBy('name');

$usersOrderedByEmail = $query->reorder('email', 'desc')->get();
```

Por conveniencia, puede utilizar el método `reorderDesc` para reordenar los resultados de la consulta en orden descendente:

```php
$query = DB::table('users')->orderBy('name');

$usersOrderedByEmail = $query->reorderDesc('email')->get();
```

<a name="grouping"></a>
### Agrupación

<a name="groupby-having"></a>
#### Los métodos `groupBy` y `having`

Los métodos `groupBy` y `having` se pueden utilizar para agrupar los resultados de la consulta. La firma del método `having` es similar a la del método `where`:

```php
$users = DB::table('users')
    ->groupBy('account_id')
    ->having('account_id', '>', 100)
    ->get();
```

Puede utilizar el método `havingBetween` para filtrar los resultados dentro de un rango dado:

```php
$report = DB::table('orders')
    ->selectRaw('count(id) as number_of_orders, customer_id')
    ->groupBy('customer_id')
    ->havingBetween('number_of_orders', [5, 15])
    ->get();
```

Puede pasar múltiples argumentos al método `groupBy` para agrupar por múltiples columnas:

```php
$users = DB::table('users')
    ->groupBy('first_name', 'status')
    ->having('account_id', '>', 100)
    ->get();
```

Para construir instrucciones `having` más avanzadas, consulte el método [havingRaw](#raw-methods).

<a name="limit-and-offset"></a>
### Límite y desplazamiento

Puede utilizar los métodos `limit` y `offset` para limitar el número de resultados devueltos por la consulta o para omitir un determinado número de resultados en la consulta:

```php
$users = DB::table('users')
    ->offset(10)
    ->limit(5)
    ->get();
```

<a name="conditional-clauses"></a>
## Cláusulas condicionales

A veces puede querer que ciertas cláusulas de consulta se apliquen a una consulta según otra condición. Por ejemplo, puede querer aplicar una instrucción `where` solo si un valor de entrada dado está presente en la solicitud HTTP entrante. Puede lograr esto utilizando el método `when`:

```php
$role = $request->input('role');

$users = DB::table('users')
    ->when($role, function (Builder $query, string $role) {
        $query->where('role_id', $role);
    })
    ->get();
```

El método `when` solo ejecuta la clausura dada cuando el primer argumento es `true`. Si el primer argumento es `false`, la clausura no se ejecutará. Por lo tanto, en el ejemplo anterior, la clausura dada al método `when` solo se invocará si el campo `role` está presente en la solicitud entrante y se evalúa como `true`.

Puede pasar otra clausura como el tercer argumento al método `when`. Esta clausura solo se ejecutará si el primer argumento se evalúa como `false`. Para ilustrar cómo se puede utilizar esta característica, la usaremos para configurar el ordenamiento predeterminado de una consulta:

```php
$sortByVotes = $request->boolean('sort_by_votes');

$users = DB::table('users')
    ->when($sortByVotes, function (Builder $query, bool $sortByVotes) {
        $query->orderBy('votes');
    }, function (Builder $query) {
        $query->orderBy('name');
    })
    ->get();
```

<a name="insert-statements"></a>
## Instrucciones INSERT

El constructor de consultas también proporciona un método `insert` que se puede utilizar para insertar registros en la tabla de la base de datos. El método `insert` acepta un arreglo de nombres de columna y valores:

```php
DB::table('users')->insert([
    'email' => 'kayla@example.com',
    'votes' => 0
]);
```

Puede insertar varios registros a la vez pasando un arreglo de arreglos. Cada arreglo representa un registro que debe insertarse en la tabla:

```php
DB::table('users')->insert([
    ['email' => 'picard@example.com', 'votes' => 0],
    ['email' => 'janeway@example.com', 'votes' => 0],
]);
```

El método `insertOrIgnore` ignorará los errores al insertar registros en la base de datos. Al utilizar este método, debe ser consciente de que se ignorarán los errores de registro duplicado y es posible que también se ignoren otros tipos de errores según el motor de base de datos. Por ejemplo, `insertOrIgnore` [omitirá el modo estricto de MySQL](https://dev.mysql.com/doc/refman/en/sql-mode.html#ignore-effect-on-execution):

```php
DB::table('users')->insertOrIgnore([
    ['id' => 1, 'email' => 'sisko@example.com'],
    ['id' => 2, 'email' => 'archer@example.com'],
]);
```

El método `insertUsing` insertará nuevos registros en la tabla utilizando una subconsulta para determinar los datos que deben insertarse:

```php
DB::table('pruned_users')->insertUsing([
    'id', 'name', 'email', 'email_verified_at'
], DB::table('users')->select(
    'id', 'name', 'email', 'email_verified_at'
)->where('updated_at', '<=', now()->minus(months: 1)));
```

<a name="auto-incrementing-ids"></a>
#### ID con incremento automático

Si la tabla tiene un `id` con incremento automático, utilice el método `insertGetId` para insertar un registro y luego recuperar el ID:

```php
$id = DB::table('users')->insertGetId(
    ['email' => 'john@example.com', 'votes' => 0]
);
```

> [!WARNING]
> Al utilizar PostgreSQL, el método `insertGetId` espera que la columna con incremento automático se llame `id`. Si desea recuperar el ID de una "secuencia" diferente, puede pasar el nombre de la columna como el segundo parámetro al método `insertGetId`.

<a name="upserts"></a>
### Upserts

El método `upsert` insertará los registros que no existen y actualizará los registros que ya existen con nuevos valores que puede especificar. El primer argumento del método consiste en los valores que se insertarán o actualizarán, mientras que el segundo argumento enumera las columnas que identifican de forma única los registros dentro de la tabla asociada. El tercer y último argumento del método es un arreglo de columnas que deben actualizarse si ya existe un registro coincidente en la base de datos:

```php
DB::table('flights')->upsert(
    [
        ['departure' => 'Oakland', 'destination' => 'San Diego', 'price' => 99],
        ['departure' => 'Chicago', 'destination' => 'New York', 'price' => 150]
    ],
    ['departure', 'destination'],
    ['price']
);
```

En el ejemplo anterior, Laravel intentará insertar dos registros. Si ya existe un registro con los mismos valores de columna `departure` y `destination`, Laravel actualizará la columna `price` de ese registro.

> [!WARNING]
> Todas las bases de datos excepto SQL Server requieren que las columnas del segundo argumento del método `upsert` tengan un índice "primary" o "unique". Además, los controladores de base de datos MariaDB y MySQL ignoran el segundo argumento del método `upsert` y siempre utilizan los índices "primary" y "unique" de la tabla para detectar registros existentes.

<a name="update-statements"></a>
## Instrucciones UPDATE

Además de insertar registros en la base de datos, el constructor de consultas también puede actualizar registros existentes utilizando el método `update`. El método `update`, como el método `insert`, acepta un arreglo de pares de columna y valor que indican las columnas que se actualizarán. El método `update` devuelve el número de filas afectadas. Puede restringir la consulta `update` utilizando cláusulas `where`:

```php
$affected = DB::table('users')
    ->where('id', 1)
    ->update(['votes' => 1]);
```

<a name="update-or-insert"></a>
#### Actualizar o insertar

A veces puede querer actualizar un registro existente en la base de datos o crearlo si no existe ninguno que coincida. En ese caso, puede utilizar el método `updateOrInsert`. El método `updateOrInsert` acepta dos argumentos: un arreglo de condiciones para buscar el registro y otro de pares de columnas y valores que indica qué columnas actualizar.

El método `updateOrInsert` intentará localizar un registro coincidente en la base de datos utilizando los pares de columna y valor del primer argumento. Si el registro existe, se actualizará con los valores del segundo argumento. Si no se puede encontrar el registro, se insertará un nuevo registro con los atributos combinados de ambos argumentos:

```php
DB::table('users')
    ->updateOrInsert(
        ['email' => 'john@example.com', 'name' => 'John'],
        ['votes' => '2']
    );
```

Puede proporcionar una clausura al método `updateOrInsert` para personalizar los atributos que se actualizan o insertan en la base de datos según la existencia de un registro coincidente:

```php
DB::table('users')->updateOrInsert(
    ['user_id' => $user_id],
    fn ($exists) => $exists ? [
        'name' => $data['name'],
        'email' => $data['email'],
    ] : [
        'name' => $data['name'],
        'email' => $data['email'],
        'marketable' => true,
    ],
);
```

<a name="updating-json-columns"></a>
### Actualización de columnas JSON

Al actualizar una columna JSON, debe utilizar la sintaxis `->` para actualizar la clave apropiada en el objeto JSON. Esta operación es compatible con MariaDB 10.3+, MySQL 5.7+ y PostgreSQL 9.5+:

```php
$affected = DB::table('users')
    ->where('id', 1)
    ->update(['options->enabled' => true]);
```

<a name="increment-and-decrement"></a>
### Incremento y decremento

El constructor de consultas también proporciona métodos convenientes para incrementar o decrementar el valor de una columna dada. Ambos métodos aceptan al menos un argumento: la columna que se modificará. Se puede proporcionar un segundo argumento para especificar la cantidad en que debe incrementarse o decrementarse la columna:

```php
DB::table('users')->increment('votes');

DB::table('users')->increment('votes', 5);

DB::table('users')->decrement('votes');

DB::table('users')->decrement('votes', 5);
```

Si es necesario, también puede especificar columnas adicionales para actualizar durante la operación de incremento o decremento:

```php
DB::table('users')->increment('votes', 1, ['name' => 'John']);
```

Además, puede incrementar o decrementar múltiples columnas a la vez utilizando los métodos `incrementEach` y `decrementEach`:

```php
DB::table('users')->incrementEach([
    'votes' => 5,
    'balance' => 100,
]);
```

<a name="delete-statements"></a>
## Instrucciones DELETE

El método `delete` del constructor de consultas se puede utilizar para eliminar registros de la tabla. El método `delete` devuelve el número de filas afectadas. Puede restringir las instrucciones `delete` agregando cláusulas "where" antes de llamar al método `delete`:

```php
$deleted = DB::table('users')->delete();

$deleted = DB::table('users')->where('votes', '>', 100)->delete();
```

<a name="pessimistic-locking"></a>
## Bloqueo pesimista

El constructor de consultas también incluye algunas funciones para ayudarle a lograr un "bloqueo pesimista" al ejecutar sus instrucciones `select`. Para ejecutar una instrucción con un "bloqueo compartido", puede llamar al método `sharedLock`. Un bloqueo compartido evita que las filas seleccionadas se modifiquen hasta que su transacción se confirme:

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->sharedLock()
    ->get();
```

Como alternativa, puede utilizar el método `lockForUpdate`. Un bloqueo "for update" evita que los registros seleccionados se modifiquen o se seleccionen con otro bloqueo compartido:

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->lockForUpdate()
    ->get();
```

Al utilizar PostgreSQL, puede usar el método `lockForNoKeyUpdate` para adquirir un bloqueo "for no key update" más débil. Este bloqueo sigue evitando que los registros seleccionados se modifiquen, pero no bloquea las inserciones en otras tablas cuyas claves foráneas hagan referencia a esos registros. En otras bases de datos, este método se comporta igual que `lockForUpdate`:

```php
DB::table('users')
    ->where('votes', '>', 100)
    ->lockForNoKeyUpdate()
    ->get();
```

Si bien no es obligatorio, se recomienda incluir los bloqueos pesimistas en una [transacción](/docs/{{version}}/database#database-transactions). Esto garantiza que los datos recuperados permanezcan sin cambios en la base de datos hasta que se complete toda la operación. En caso de falla, la transacción revertirá cualquier cambio y liberará los bloqueos automáticamente:

```php
DB::transaction(function () {
    $sender = DB::table('users')
        ->lockForUpdate()
        ->find(1);

    $receiver = DB::table('users')
        ->lockForUpdate()
        ->find(2);

    if ($sender->balance < 100) {
        throw new RuntimeException('Balance too low.');
    }

    DB::table('users')
        ->where('id', $sender->id)
        ->update([
            'balance' => $sender->balance - 100
        ]);

    DB::table('users')
        ->where('id', $receiver->id)
        ->update([
            'balance' => $receiver->balance + 100
        ]);
});
```

<a name="reusable-query-components"></a>
## Componentes de consulta reutilizables

Si tiene lógica de consulta repetida en toda su aplicación, puede extraer la lógica a objetos reutilizables utilizando los métodos `tap` y `pipe` del constructor de consultas. Imagine que tiene estas dos consultas diferentes en su aplicación:

```php
use Illuminate\Database\Query\Builder;
use Illuminate\Support\Facades\DB;

$destination = $request->query('destination');

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) {
        $query->where('destination', $destination);
    })
    ->orderByDesc('price')
    ->get();

// ...

$destination = $request->query('destination');

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) {
        $query->where('destination', $destination);
    })
    ->where('user', $request->user()->id)
    ->orderBy('destination')
    ->get();
```

Es posible que desee extraer el filtrado por destino que es común entre las consultas en un objeto reutilizable:

```php
<?php

namespace App\Scopes;

use Illuminate\Database\Query\Builder;

class DestinationFilter
{
    public function __construct(
        private ?string $destination,
    ) {
        //
    }

    public function __invoke(Builder $query): void
    {
        $query->when($this->destination, function (Builder $query) {
            $query->where('destination', $this->destination);
        });
    }
}
```

Luego, puede utilizar el método `tap` del constructor de consultas para aplicar la lógica del objeto a la consulta:

```php
use App\Scopes\DestinationFilter;
use Illuminate\Database\Query\Builder;
use Illuminate\Support\Facades\DB;

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) { // [tl! remove]
        $query->where('destination', $destination); // [tl! remove]
    }) // [tl! remove]
    ->tap(new DestinationFilter($destination)) // [tl! add]
    ->orderByDesc('price')
    ->get();

// ...

DB::table('flights')
    ->when($destination, function (Builder $query, string $destination) { // [tl! remove]
        $query->where('destination', $destination); // [tl! remove]
    }) // [tl! remove]
    ->tap(new DestinationFilter($destination)) // [tl! add]
    ->where('user', $request->user()->id)
    ->orderBy('destination')
    ->get();
```

<a name="query-pipes"></a>
#### Pipes de consulta (Query Pipes)

El método `tap` siempre devolverá el constructor de consultas. Si desea extraer un objeto que ejecuta la consulta y devuelve otro valor, puede utilizar el método `pipe` en su lugar.

Considere el siguiente objeto de consulta que contiene la lógica compartida de [paginación](/docs/{{version}}/pagination) utilizada en toda una aplicación. A diferencia de `DestinationFilter`, que aplica condiciones de consulta a la consulta, el objeto `Paginate` ejecuta la consulta y devuelve una instancia de paginador:

```php
<?php

namespace App\Scopes;

use Illuminate\Contracts\Pagination\LengthAwarePaginator;
use Illuminate\Database\Query\Builder;

class Paginate
{
    public function __construct(
        private string $sortBy = 'timestamp',
        private string $sortDirection = 'desc',
        private int $perPage = 25,
    ) {
        //
    }

    public function __invoke(Builder $query): LengthAwarePaginator
    {
        return $query->orderBy($this->sortBy, $this->sortDirection)
            ->paginate($this->perPage, pageName: 'p');
    }
}
```

Utilizando el método `pipe` del constructor de consultas, puede aprovechar este objeto para aplicar su lógica de paginación compartida:

```php
$flights = DB::table('flights')
    ->tap(new DestinationFilter($destination))
    ->pipe(new Paginate);
```

<a name="debugging"></a>
## Depuración

Puede utilizar los métodos `dd` y `dump` mientras construye una consulta para volcar los vínculos de consulta actuales y el SQL. El método `dd` mostrará la información de depuración y luego detendrá la ejecución de la solicitud. El método `dump` mostrará la información de depuración pero permitirá que la solicitud continúe ejecutándose:

```php
DB::table('users')->where('votes', '>', 100)->dd();

DB::table('users')->where('votes', '>', 100)->dump();
```

Los métodos `dumpRawSql` y `ddRawSql` se pueden invocar en una consulta para volcar el SQL de la consulta con todos los parámetros correctamente sustituidos:

```php
DB::table('users')->where('votes', '>', 100)->dumpRawSql();

DB::table('users')->where('votes', '>', 100)->ddRawSql();
```
