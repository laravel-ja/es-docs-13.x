# Base de datos: Primeros pasos

- [Introducción](#introduction)
    - [Configuración](#configuration)
    - [Conexiones de lectura y escritura](#read-and-write-connections)
    - [Conexiones PostgreSQL en pool](#pooled-postgresql-connections)
- [Ejecución de consultas SQL](#running-queries)
    - [Uso de varias conexiones de base de datos](#using-multiple-database-connections)
    - [Ejecución de consultas analíticas en Vitess](#running-analytical-queries-on-vitess)
    - [Escucha de eventos de consulta](#listening-for-query-events)
    - [Supervisión del tiempo acumulado de consulta](#monitoring-cumulative-query-time)
- [Transacciones de base de datos](#database-transactions)
- [Conexión a la CLI de la base de datos](#connecting-to-the-database-cli)
- [Inspección de tus bases de datos](#inspecting-your-databases)
- [Supervisión de tus bases de datos](#monitoring-your-databases)

<a name="introduction"></a>
## Introducción

Casi todas las aplicaciones web modernas interactúan con una base de datos. Laravel hace que interactuar con bases de datos sea extremadamente sencillo en una amplia variedad de bases de datos compatibles mediante SQL sin procesar, un [constructor de consultas fluido](/docs/{{version}}/queries) y el [ORM Eloquent](/docs/{{version}}/eloquent). Actualmente, Laravel ofrece compatibilidad oficial con cinco bases de datos:

<div class="content-list" markdown="1">

- MariaDB 10.3+ ([Política de versiones](https://mariadb.org/about/#maintenance-policy))
- MySQL 5.7+ ([Política de versiones](https://en.wikipedia.org/wiki/MySQL#Release_history))
- PostgreSQL 10.0+ ([Política de versiones](https://www.postgresql.org/support/versioning/))
- SQLite 3.26.0+
- SQL Server 2017+ ([Política de versiones](https://docs.microsoft.com/en-us/lifecycle/products/?products=sql-server))

</div>

Además, MongoDB es compatible mediante el paquete `mongodb/laravel-mongodb`, mantenido oficialmente por MongoDB. Consulta la documentación de [Laravel MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/) para obtener más información.

<a name="configuration"></a>
### Configuración

La configuración de los servicios de base de datos de Laravel se encuentra en el archivo de configuración `config/database.php` de tu aplicación. En este archivo, puedes definir todas tus conexiones de base de datos, así como especificar qué conexión debe usarse de forma predeterminada. La mayoría de las opciones de configuración de este archivo se basan en los valores de las variables de entorno de tu aplicación. En este archivo se ofrecen ejemplos para la mayoría de los sistemas de base de datos compatibles con Laravel.

De forma predeterminada, la [configuración de entorno](/docs/{{version}}/configuration#environment-configuration) de ejemplo de Laravel está lista para usarse con [Laravel Sail](/docs/{{version}}/sail), que es una configuración de Docker para desarrollar aplicaciones de Laravel en tu equipo local. Sin embargo, puedes modificar tu configuración de base de datos según sea necesario para tu base de datos local.

<a name="sqlite-configuration"></a>
#### Configuración de SQLite

Las bases de datos de SQLite se guardan en un solo archivo en tu sistema de archivos. Puedes crear una nueva base de datos de SQLite con el comando `touch` en tu terminal: `touch database/database.sqlite`. Una vez creada la base de datos, puedes configurar fácilmente tus variables de entorno para que apunten a esta base de datos colocando la ruta absoluta de la base de datos en la variable de entorno `DB_DATABASE`:

```ini
DB_CONNECTION=sqlite
DB_DATABASE=/absolute/path/to/database.sqlite
```

De forma predeterminada, las restricciones de clave externa están habilitadas para las conexiones de SQLite. Si quieres deshabilitarlas, debes establecer la variable de entorno `DB_FOREIGN_KEYS` en `false`:

```ini
DB_FOREIGN_KEYS=false
```

> [!NOTE]
> Si utilizas el [instalador de Laravel](/docs/{{version}}/installation#creating-a-laravel-project) para crear tu aplicación de Laravel y seleccionas SQLite como tu base de datos, Laravel creará automáticamente un archivo `database/database.sqlite` y ejecutará las [migraciones de base de datos](/docs/{{version}}/migrations) predeterminadas por ti.

<a name="mssql-configuration"></a>
#### Configuración de Microsoft SQL Server

Para usar una base de datos de Microsoft SQL Server, debes asegurarte de tener instaladas las extensiones de PHP `sqlsrv` y `pdo_sqlsrv`, así como cualquier dependencia que puedan requerir, como el controlador ODBC de Microsoft SQL.

<a name="configuration-using-urls"></a>
#### Configuración mediante URL

Normalmente, las conexiones de base de datos se configuran con varios valores de configuración, como `host`, `database`, `username`, `password`, etc. Cada uno de estos valores de configuración tiene su propia variable de entorno correspondiente. Esto significa que, al configurar la información de conexión de tu base de datos en un servidor de producción, debes administrar varias variables de entorno.

Algunos proveedores de bases de datos administradas, como AWS y Heroku, ofrecen una única "URL" de base de datos que contiene toda la información de conexión de la base de datos en una sola cadena. Un ejemplo de URL de base de datos podría tener un aspecto como el siguiente:

```html
mysql://root:password@127.0.0.1/forge?charset=UTF-8
```

Estas URL suelen seguir una convención de esquema estándar:

```html
driver://username:password@host:port/database?options
```

Por comodidad, Laravel admite estas URL como alternativa a configurar tu base de datos con varias opciones de configuración. Si está presente la opción de configuración `url` (o la variable de entorno correspondiente `DB_URL`), se utilizará para extraer la información de conexión y las credenciales de la base de datos.

<a name="read-and-write-connections"></a>
### Conexiones de lectura y escritura

A veces es posible que quieras usar una conexión de base de datos para las sentencias SELECT y otra para las sentencias INSERT, UPDATE y DELETE. Laravel hace que esto sea muy sencillo, y siempre se usarán las conexiones adecuadas, ya sea que utilices consultas sin procesar, el constructor de consultas o el ORM Eloquent.

Para ver cómo se deben configurar las conexiones de lectura y escritura, veamos este ejemplo:

```php
'mysql' => [
    'driver' => 'mysql',
    
    'read' => [
        'host' => [
            '192.168.1.1',
            '196.168.1.2',
        ],
    ],
    'write' => [
        'host' => [
            '192.168.1.3',
        ],
    ],
    'sticky' => true,
    
    'port' => env('DB_PORT', '3306'),
    'database' => env('DB_DATABASE', 'laravel'),
    'username' => env('DB_USERNAME', 'root'),
    'password' => env('DB_PASSWORD', ''),
    'unix_socket' => env('DB_SOCKET', ''),
    'charset' => env('DB_CHARSET', 'utf8mb4'),
    'collation' => env('DB_COLLATION', 'utf8mb4_unicode_ci'),
    'prefix' => '',
    'prefix_indexes' => true,
    'strict' => true,
    'engine' => null,
    'options' => extension_loaded('pdo_mysql') ? array_filter([
        (PHP_VERSION_ID >= 80500 ? \Pdo\Mysql::ATTR_SSL_CA : \PDO::MYSQL_ATTR_SSL_CA) => env('MYSQL_ATTR_SSL_CA'),
    ]) : [],
],
```

Ten en cuenta que se han agregado tres claves al arreglo de configuración: `read`, `write` y `sticky`. Las claves `read` y `write` tienen valores de arreglo que contienen una sola clave: `host`. El resto de las opciones de base de datos de las conexiones `read` y `write` se combinará con las del arreglo principal de configuración `mysql`.

Solo necesitas colocar elementos en los arreglos `read` y `write` si quieres reemplazar los valores del arreglo principal `mysql`. Por lo tanto, en este caso, `192.168.1.1` se usará como host para la conexión de "lectura", mientras que `192.168.1.3` se usará para la conexión de "escritura". Las credenciales de la base de datos, el prefijo, el juego de caracteres y todas las demás opciones del arreglo principal `mysql` se compartirán entre ambas conexiones. Cuando existan varios valores en el arreglo de configuración `host`, se elegirá aleatoriamente un host de base de datos para cada solicitud.

<a name="the-sticky-option"></a>
#### La opción `sticky`

La opción `sticky` es un valor *opcional* que se puede usar para permitir la lectura inmediata de los registros que se han escrito en la base de datos durante el ciclo de la solicitud actual. Si la opción `sticky` está habilitada y se ha realizado una operación de "escritura" en la base de datos durante el ciclo de la solicitud actual, cualquier operación adicional de "lectura" usará la conexión de "escritura". Esto garantiza que cualquier dato escrito durante el ciclo de la solicitud pueda leerse de inmediato desde la base de datos durante esa misma solicitud. Tú decides si este es el comportamiento deseado para tu aplicación.

Si necesitas realizar operaciones de escritura sin activar la persistencia (sticky) para las lecturas posteriores (por ejemplo, actualizar el progreso de un trabajo o registrar marcas de tiempo de auditoría), puedes ejecutar las operaciones dentro del método `withoutAffectingStickiness`:

```php
use Illuminate\Support\Facades\DB;

DB::withoutAffectingStickiness(function () {
    DB::table('jobs')->where('id', $jobId)->update(['started_at' => now()]);
});

// Subsequent reads will continue using the read connection...
```

<a name="preventing-stale-database-reads"></a>
#### Prevención de lecturas obsoletas de la base de datos

Aunque la opción `sticky` solo afecta a la solicitud actual, el middleware `Illuminate\Foundation\Http\Middleware\PreventStaleDatabaseReads` permite que las solicitudes posteriores en la misma sesión lean los datos escritos recientemente desde la conexión de escritura. Esto puede ayudar a evitar que los usuarios vean datos obsoletos mientras tus réplicas de lectura se ponen al día con la base de datos de escritura.

Para habilitar este comportamiento, agrega el middleware al grupo de middleware `web` en el archivo `bootstrap/app.php` de tu aplicación:

```php
use Illuminate\Foundation\Configuration\Middleware;
use Illuminate\Foundation\Http\Middleware\PreventStaleDatabaseReads;

->withMiddleware(function (Middleware $middleware): void {
    $middleware->web(append: [
        PreventStaleDatabaseReads::class,
    ]);
})
```

El middleware realiza un seguimiento de las escrituras en la conexión de base de datos predeterminada en la sesión del usuario. De forma predeterminada, las solicitudes realizadas dentro de los dos segundos posteriores a una escritura usarán la conexión de escritura para las lecturas en esa conexión. Puedes personalizar esta duración con el método `for` del middleware:

```php
$middleware->web(append: [
    PreventStaleDatabaseReads::for(5),
]);
```

Dado que este middleware depende de la sesión, debe ejecutarse después del middleware `Illuminate\Session\Middleware\StartSession`. No afecta a las lecturas realizadas por otras sesiones ni en otras conexiones de base de datos.

<a name="using-the-write-connection-for-reads"></a>
#### Uso de la conexión de escritura para lecturas

Si necesitas asegurarte de que todas las lecturas en una conexión usen la base de datos de escritura mientras se ejecuta un callback, puedes usar el método `usingWritePdo` de la conexión:

```php
use Illuminate\Support\Facades\DB;

$users = DB::connection()->usingWritePdo(fn ($connection) => $connection->table('users')->get());
```

Esto también se aplica a las consultas de Eloquent y a las consultas de relaciones ejecutadas dentro del callback con la misma conexión. El método devuelve el resultado del callback y restaura la preferencia de lectura anterior de la conexión cuando el callback finaliza, incluso si se produce una excepción.

<a name="pooled-postgresql-connections"></a>
### Conexiones PostgreSQL en pool

Muchos proveedores administrados de PostgreSQL ofrecen agrupación de conexiones en modo de transacción mediante servicios como PgBouncer o mediante proxy de conexiones. Estos agrupadores son ideales para las consultas de la aplicación, pero algunas operaciones de esquema, migraciones y comandos de mantenimiento requieren una conexión directa a la base de datos.

Para usar un agrupador de transacciones con PostgreSQL, configura la conexión agrupada como de costumbre y proporciona los detalles de la conexión directa mediante la opción de configuración `direct`:

```php
'pgsql' => [
    'driver' => 'pgsql',
    // ...
    'pooled' => env('DB_POOLED', false),
    'direct' => array_filter([
        'host' => env('DB_DIRECT_HOST'),
        'port' => env('DB_DIRECT_PORT'),
        'username' => env('DB_DIRECT_USERNAME'),
        'password' => env('DB_DIRECT_PASSWORD'),
        'sslmode' => env('DB_DIRECT_SSLMODE'),
    ]),
],
```

Cuando una conexión de PostgreSQL está configurada como agrupada, Laravel habilita automáticamente las sentencias preparadas emuladas para la conexión agrupada. La conexión directa hereda cualquier opción no definida explícitamente en la configuración `direct` y utiliza sentencias preparadas nativas de forma predeterminada.

Laravel utiliza automáticamente la conexión directa para las migraciones, volcados y restauraciones de esquema, `db:wipe`, `db:show` y `db:table`. El comando `db` también utiliza la conexión directa de forma predeterminada cuando el modo agrupado está habilitado y hay una conexión directa configurada; puedes pasar la opción `--pooled` para conectarte en su lugar a la conexión agrupada:

```shell
php artisan db --pooled
```

Si necesitas usar explícitamente la conexión directa en tu aplicación, agrega el sufijo `::direct` al nombre de la conexión:

```php
DB::connection('pgsql::direct')->statement('create extension if not exists "uuid-ossp"');
```

<a name="running-queries"></a>
## Ejecución de consultas SQL

Una vez que hayas configurado tu conexión de base de datos, puedes ejecutar consultas con la fachada `DB`. La fachada `DB` ofrece métodos para cada tipo de consulta: `select`, `update`, `insert`, `delete` y `statement`.

<a name="running-a-select-query"></a>
#### Ejecución de una consulta SELECT

Para ejecutar una consulta SELECT básica, puedes usar el método `select` en la fachada `DB`:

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
        $users = DB::select('select * from users where active = ?', [1]);

        return view('user.index', ['users' => $users]);
    }
}
```

El primer argumento pasado al método `select` es la consulta SQL, mientras que el segundo argumento son las vinculaciones de parámetros que deben vincularse a la consulta. Normalmente, estos son los valores de las restricciones de la cláusula `where`. La vinculación de parámetros ofrece protección contra la inyección de SQL.

El método `select` siempre devolverá un `arreglo` de resultados. Cada resultado dentro del arreglo será un objeto PHP `stdClass` que representa un registro de la base de datos:

```php
use Illuminate\Support\Facades\DB;

$users = DB::select('select * from users');

foreach ($users as $user) {
    echo $user->name;
}
```

<a name="selecting-scalar-values"></a>
#### Selección de valores escalares

A veces tu consulta a la base de datos puede dar como resultado un solo valor escalar. En lugar de tener que recuperar el resultado escalar de la consulta desde un objeto de registro, Laravel te permite recuperar este valor directamente con el método `scalar`:

```php
$burgers = DB::scalar(
    "select count(case when food = 'burger' then 1 end) as burgers from menu"
);
```

<a name="selecting-multiple-result-sets"></a>
#### Selección de varios conjuntos de resultados

Si tu aplicación llama a procedimientos almacenados que devuelven varios conjuntos de resultados, puedes usar el método `selectResultSets` para recuperar todos los conjuntos de resultados devueltos por el procedimiento almacenado:

```php
[$options, $notifications] = DB::selectResultSets(
    "CALL get_user_options_and_notifications(?)", [$request->user()->id]
);
```

<a name="using-named-bindings"></a>
#### Uso de vinculaciones con nombre

En lugar de usar `?` para representar tus vinculaciones de parámetros, puedes ejecutar una consulta con vinculaciones con nombre:

```php
$results = DB::select('select * from users where id = :id', ['id' => 1]);
```

<a name="running-an-insert-statement"></a>
#### Ejecución de una sentencia INSERT

Para ejecutar una sentencia `insert`, puedes usar el método `insert` en la fachada `DB`. Al igual que `select`, este método acepta la consulta SQL como primer argumento y las vinculaciones como segundo argumento:

```php
use Illuminate\Support\Facades\DB;

DB::insert('insert into users (id, name) values (?, ?)', [1, 'Marc']);
```

<a name="running-an-update-statement"></a>
#### Ejecución de una sentencia UPDATE

El método `update` debe usarse para actualizar los registros existentes en la base de datos. El número de filas afectadas por la sentencia lo devuelve el método:

```php
use Illuminate\Support\Facades\DB;

$affected = DB::update(
    'update users set votes = 100 where name = ?',
    ['Anita']
);
```

<a name="running-a-delete-statement"></a>
#### Ejecución de una sentencia DELETE

El método `delete` debe usarse para eliminar registros de la base de datos. Al igual que `update`, el número de filas afectadas lo devuelve el método:

```php
use Illuminate\Support\Facades\DB;

$deleted = DB::delete('delete from users');
```

<a name="running-a-general-statement"></a>
#### Ejecución de una sentencia general

Algunas sentencias de base de datos no devuelven ningún valor. Para este tipo de operaciones, puedes usar el método `statement` en la fachada `DB`:

```php
DB::statement('drop table users');
```

<a name="running-an-unprepared-statement"></a>
#### Ejecución de una sentencia sin preparar

A veces es posible que quieras ejecutar una sentencia SQL sin vincular ningún valor. Puedes lograrlo con el método `unprepared` de la fachada `DB`:

```php
DB::unprepared('update users set votes = 100 where name = "Dries"');
```

> [!WARNING]
> Dado que las sentencias sin preparar no vinculan parámetros, pueden ser vulnerables a la inyección de SQL. Nunca debes permitir valores controlados por el usuario dentro de una sentencia sin preparar.

<a name="implicit-commits-in-transactions"></a>
#### Confirmaciones implícitas

Al usar los métodos `statement` y `unprepared` de la fachada `DB` dentro de transacciones debes tener cuidado de evitar sentencias que provoquen [confirmaciones implícitas](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html). Estas sentencias harán que el motor de la base de datos confirme indirectamente toda la transacción, haciendo que Laravel desconozca el nivel de transacción de la base de datos. Un ejemplo de tal sentencia es crear una tabla de base de datos:

```php
DB::unprepared('create table a (col varchar(1) null)');
```

Consulta el manual de MySQL para obtener [una lista de todas las sentencias](https://dev.mysql.com/doc/refman/8.0/en/implicit-commit.html) que activan confirmaciones implícitas.

<a name="using-multiple-database-connections"></a>
### Uso de varias conexiones de base de datos

Si tu aplicación define varias conexiones en tu archivo de configuración `config/database.php`, puedes acceder a cada conexión mediante el método `connection` proporcionado por la fachada `DB`. El nombre de conexión pasado al método `connection` debe corresponder a una de las conexiones enumeradas en tu archivo de configuración `config/database.php` o configuradas en tiempo de ejecución con la función auxiliar `config`:

```php
use Illuminate\Support\Facades\DB;

$users = DB::connection('sqlite')->select(/* ... */);
```

Puedes acceder a la instancia PDO subyacente sin procesar de una conexión con el método `getPdo` en una instancia de conexión:

```php
$pdo = DB::connection()->getPdo();
```

<a name="running-analytical-queries-on-vitess"></a>
### Ejecución de consultas analíticas en Vitess

Al usar una base de datos Vitess, como PlanetScale, puedes usar el método `olap` para ejecutar consultas analíticas con la carga de trabajo OLAP:

```php
use Illuminate\Support\Facades\DB;

$totals = DB::connection('mysql')->olap(fn ($connection) => $connection->table('orders')
    ->selectRaw('customer_id, sum(total) as total')
    ->groupBy('customer_id')
    ->get()
);
```

Laravel establece la carga de trabajo tanto en la conexión de lectura como en la de escritura, y luego la restablece a OLTP cuando finaliza el callback, incluso si se produce una excepción. El método `olap` devuelve el resultado del callback. En las conexiones MySQL que no usan Vitess, el callback se ejecuta sin cambiar la carga de trabajo.

Puedes determinar si una conexión MySQL usa Vitess mediante el método `isVitess`:

```php
$isVitess = DB::connection('mysql')->isVitess();
```

<a name="listening-for-query-events"></a>
### Escucha de eventos de consulta

Si quieres especificar un closure que se invoque para cada consulta SQL ejecutada por tu aplicación, puedes usar el método `listen` de la fachada `DB`. Este método puede ser útil para registrar consultas o depurar. Puedes registrar tu closure de escucha de consultas en el método `boot` de un [proveedor de servicios](/docs/{{version}}/providers):

```php
<?php

namespace App\Providers;

use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Support\Facades\DB;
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
        DB::listen(function (QueryExecuted $query) {
            // $query->sql;
            // $query->bindings;
            // $query->time;
            // $query->toRawSql();
        });
    }
}
```

<a name="monitoring-cumulative-query-time"></a>
### Supervisión del tiempo acumulado de consulta

Un cuello de botella habitual del rendimiento en las aplicaciones web modernas es el tiempo que dedican a consultar bases de datos. Por suerte, Laravel puede invocar un closure o un callback de tu elección cuando dedica demasiado tiempo a consultar la base de datos durante una sola solicitud. Para empezar, proporciona un umbral de tiempo de consulta (en milisegundos) y el closure al método `whenQueryingForLongerThan`. Puedes invocar este método en el método `boot` de un [proveedor de servicios](/docs/{{version}}/providers):

```php
<?php

namespace App\Providers;

use Illuminate\Database\Connection;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\ServiceProvider;
use Illuminate\Database\Events\QueryExecuted;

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
        DB::whenQueryingForLongerThan(500, function (Connection $connection, QueryExecuted $event) {
            // Notificar al equipo de desarrollo
        });
    }
}
```

<a name="database-transactions"></a>
## Transacciones de base de datos

Puedes usar el método `transaction` proporcionado por la fachada `DB` para ejecutar un conjunto de operaciones dentro de una transacción de base de datos. Si se produce una excepción dentro de la clausura de la transacción, la transacción se revertirá automáticamente y la excepción se volverá a lanzar. Si la clausura se ejecuta correctamente, la transacción se confirmará automáticamente. No necesitas preocuparte por revertir o confirmar manualmente mientras usas el método `transaction`:

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function () {
    DB::update('update users set votes = 1');

    DB::delete('delete from posts');
});
```

<a name="handling-deadlocks"></a>
#### Gestión de interbloqueos

El método `transaction` acepta un segundo argumento opcional que define el número de veces que se debe reintentar una transacción cuando se produce un interbloqueo. Una vez agotados estos intentos, se lanzará una excepción:

```php
use Illuminate\Support\Facades\DB;

DB::transaction(function () {
    DB::update('update users set votes = 1');

    DB::delete('delete from posts');
}, attempts: 5);
```

<a name="manually-using-transactions"></a>
#### Uso manual de transacciones

Si quieres iniciar una transacción manualmente y tener un control completo sobre las reversiones y confirmaciones, puedes usar el método `beginTransaction` proporcionado por la fachada `DB`:

```php
use Illuminate\Support\Facades\DB;

DB::beginTransaction();
```

Puedes revertir la transacción con el método `rollBack`:

```php
DB::rollBack();
```

Por último, puedes confirmar una transacción con el método `commit`:

```php
DB::commit();
```

> [!NOTE]
> Los métodos de transacción de la fachada `DB` controlan las transacciones tanto del [constructor de consultas](/docs/{{version}}/queries) como del [ORM Eloquent](/docs/{{version}}/eloquent).

<a name="connecting-to-the-database-cli"></a>
## Conexión a la CLI de la base de datos

Si quieres conectarte a la CLI de tu base de datos, puedes usar el comando de Artisan `db`:

```shell
php artisan db
```

Si es necesario, puedes especificar un nombre de conexión de base de datos para conectarte a una conexión de base de datos que no sea la predeterminada:

```shell
php artisan db mysql
```

<a name="inspecting-your-databases"></a>
## Inspección de tus bases de datos

Con los comandos de Artisan `db:show` y `db:table`, puedes obtener información valiosa sobre tu base de datos y sus tablas asociadas. Para ver una descripción general de tu base de datos, incluido su tamaño, tipo, número de conexiones abiertas y un resumen de sus tablas, puedes usar el comando `db:show`:

```shell
php artisan db:show
```

Puedes especificar qué conexión de base de datos debe inspeccionarse proporcionando el nombre de la conexión de base de datos al comando mediante la opción `--database`:

```shell
php artisan db:show --database=pgsql
```

Si quieres incluir el recuento de filas de las tablas y los detalles de las vistas de la base de datos en la salida del comando, puedes proporcionar las opciones `--counts` y `--views`, respectivamente. En bases de datos grandes, recuperar el recuento de filas y los detalles de las vistas puede ser lento:

```shell
php artisan db:show --counts --views
```

Además, puedes usar los siguientes métodos `Schema` para inspeccionar tu base de datos:

```php
use Illuminate\Support\Facades\Schema;

$tables = Schema::getTables();
$views = Schema::getViews();
$columns = Schema::getColumns('users');
$indexes = Schema::getIndexes('users');
$foreignKeys = Schema::getForeignKeys('users');
```

Si quieres inspeccionar una conexión de base de datos que no sea la predeterminada de tu aplicación, puedes usar el método `connection`:

```php
$columns = Schema::connection('sqlite')->getColumns('users');
```

<a name="table-overview"></a>
#### Descripción general de la tabla

Si quieres obtener una descripción general de una tabla individual dentro de tu base de datos, puedes ejecutar el comando de Artisan `db:table`. Este comando ofrece una descripción general de una tabla de base de datos, incluidas sus columnas, tipos, atributos, claves e índices:

```shell
php artisan db:table users
```

<a name="monitoring-your-databases"></a>
## Supervisión de tus bases de datos

Con el comando de Artisan `db:monitor`, puedes indicar a Laravel que envíe un evento `Illuminate\Database\Events\DatabaseBusy` si tu base de datos gestiona más de un número especificado de conexiones abiertas.

Para empezar, debes programar el comando `db:monitor` para que [se ejecute cada minuto](/docs/{{version}}/scheduling). El comando acepta los nombres de las configuraciones de conexión de base de datos que quieres supervisar, así como el número máximo de conexiones abiertas que deben tolerarse antes de enviar un evento:

```shell
php artisan db:monitor --databases=mysql,pgsql --max=100
```

Programar este comando por sí solo no basta para activar una notificación que te avise del número de conexiones abiertas. Cuando el comando encuentra una base de datos cuyo recuento de conexiones abiertas supera tu umbral, se enviará un evento `DatabaseBusy`. Debes escuchar este evento dentro de `AppServiceProvider` de tu aplicación para enviar una notificación a ti o a tu equipo de desarrollo:

```php
use App\Notifications\DatabaseApproachingMaxConnections;
use Illuminate\Database\Events\DatabaseBusy;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Event::listen(function (DatabaseBusy $event) {
        Notification::route('mail', 'dev@example.com')
            ->notify(new DatabaseApproachingMaxConnections(
                $event->connectionName,
                $event->connections
            ));
    });
}
```
