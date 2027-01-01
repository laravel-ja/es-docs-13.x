# Base de datos: Migraciones

- [Introducción](#introduction)
- [Generación de migraciones](#generating-migrations)
    - [Compactación de migraciones](#squashing-migrations)
- [Estructura de una migración](#migration-structure)
- [Ejecución de migraciones](#running-migrations)
    - [Reversión de migraciones](#rolling-back-migrations)
- [Tablas](#tables)
    - [Creación de tablas](#creating-tables)
    - [Actualización de tablas](#updating-tables)
    - [Cambio de nombre / eliminación de tablas](#renaming-and-dropping-tables)
- [Columnas](#columns)
    - [Creación de columnas](#creating-columns)
    - [Tipos de columna disponibles](#available-column-types)
    - [Modificadores de columna](#column-modifiers)
    - [Modificación de columnas](#modifying-columns)
    - [Cambio de nombre de columnas](#renaming-columns)
    - [Eliminación de columnas](#dropping-columns)
- [Índices](#indexes)
    - [Creación de índices](#creating-indexes)
    - [Cambio de nombre de índices](#renaming-indexes)
    - [Eliminación de índices](#dropping-indexes)
    - [Restricciones de clave foránea](#foreign-key-constraints)
- [Eventos](#events)

<a name="introduction"></a>
## Introducción

Las migraciones son como el control de versiones de su base de datos: permiten que su equipo defina y comparta la definición del esquema de la base de datos de la aplicación. Si alguna vez ha tenido que pedir a un compañero de equipo que agregue manualmente una columna al esquema local de su base de datos después de incorporar sus cambios desde el control de código fuente, ha enfrentado el problema que resuelven las migraciones de base de datos.

La [fachada](/docs/{{version}}/facades) `Schema` de Laravel ofrece soporte independiente de la base de datos para crear y manipular tablas en todos los sistemas de bases de datos compatibles con Laravel. Normalmente, las migraciones usarán esta fachada para crear y modificar tablas y columnas de la base de datos.

<a name="generating-migrations"></a>
## Generación de migraciones

Puede usar el [comando de Artisan](/docs/{{version}}/artisan) `make:migration` para generar una migración de base de datos. La nueva migración se ubicará en el directorio `database/migrations` de su aplicación. Cada nombre de archivo de migración contiene una marca de tiempo que permite a Laravel determinar el orden de las migraciones:

```shell
php artisan make:migration create_flights_table
```

Laravel usará el nombre de la migración para intentar adivinar el nombre de la tabla y si la migración creará o no una nueva tabla. Si Laravel puede determinar el nombre de la tabla a partir del nombre de la migración, rellenará previamente el archivo de migración generado con la tabla especificada. De lo contrario, simplemente puede especificar la tabla manualmente en el archivo de migración.

Si desea especificar una ruta personalizada para la migración generada, puede usar la opción `--path` al ejecutar el comando `make:migration`. La ruta indicada debe ser relativa a la ruta base de su aplicación.

> [!NOTE]
> Los stubs de migración se pueden personalizar mediante la [publicación de stub](/docs/{{version}}/artisan#stub-customization).

<a name="squashing-migrations"></a>
### Compactación de migraciones

A medida que construye su aplicación, puede acumular cada vez más migraciones con el tiempo. Esto puede hacer que el directorio `database/migrations` se llene en exceso, con cientos de migraciones potenciales. Si lo desea, puede «compactar» sus migraciones en un solo archivo SQL. Para comenzar, ejecute el comando `schema:dump`:

```shell
php artisan schema:dump

# Dump the current database schema and prune all existing migrations...
php artisan schema:dump --prune
```

Cuando ejecuta este comando, Laravel escribirá un archivo de esquema en el directorio `database/schema` de su aplicación. El nombre del archivo de esquema corresponderá a la conexión de la base de datos. Ahora, cuando intente migrar su base de datos y no se haya ejecutado ninguna otra migración, Laravel ejecutará primero las sentencias SQL del archivo de esquema de la conexión de base de datos que esté usando. Después de ejecutar las sentencias SQL del archivo de esquema, Laravel ejecutará todas las migraciones restantes que no formaban parte del volcado del esquema.

Si las pruebas de su aplicación usan una conexión de base de datos diferente a la que suele usar durante el desarrollo local, debe asegurarse de haber volcado un archivo de esquema usando esa conexión de base de datos para que sus pruebas puedan construir su base de datos. Puede hacerlo después de volcar la conexión de base de datos que suele usar durante el desarrollo local:

```shell
php artisan schema:dump
php artisan schema:dump --database=testing --prune
```

Debe registrar su archivo de esquema de la base de datos en el control de código fuente para que otros desarrolladores nuevos de su equipo puedan crear rápidamente la estructura inicial de la base de datos de su aplicación.

> [!WARNING]
> La compactación de migraciones solo está disponible para las bases de datos MariaDB, MySQL, PostgreSQL y SQLite, y utiliza el cliente de línea de comandos de la base de datos.

<a name="migration-structure"></a>
## Estructura de una migración

Una clase de migración contiene dos métodos: `up` y `down`. El método `up` se usa para agregar nuevas tablas, columnas o índices a su base de datos, mientras que el método `down` debe revertir las operaciones realizadas por el método `up`.

Dentro de ambos métodos, puede usar el constructor de esquema de Laravel para crear y modificar tablas de forma expresiva. Para conocer todos los métodos disponibles en el constructor `Schema`, [consulte su documentación](#creating-tables). Por ejemplo, la migración siguiente crea una tabla `flights`:

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('flights', function (Blueprint $table) {
            $table->id();
            $table->string('name');
            $table->string('airline');
            $table->timestamps();
        });
    }

    /**
     * Revertir las migraciones
     */
    public function down(): void
    {
        Schema::drop('flights');
    }
};
```

<a name="setting-the-migration-connection"></a>
#### Configuración de la conexión de la migración

Si su migración va a interactuar con una conexión de base de datos distinta de la conexión de base de datos predeterminada de su aplicación, debe establecer la propiedad `$connection` de su migración:

```php
/**
 * The database connection that should be used by the migration.
 *
 * @var string
 */
protected $connection = 'pgsql';

/**
 * Run the migrations.
 */
public function up(): void
{
    // ...
}
```

<a name="skipping-migrations"></a>
#### Omitir migraciones

A veces, una migración puede estar destinada a admitir una característica que aún no está activa y usted no desea que se ejecute todavía. En ese caso, puede definir un método `shouldRun` en la migración. Si el método `shouldRun` devuelve `false`, la migración se omitirá:

```php
use App\Models\Flight;
use Laravel\Pennant\Feature;

/**
 * Determine if this migration should run.
 */
public function shouldRun(): bool
{
    return Feature::active(Flight::class);
}
```

<a name="running-migrations"></a>
## Ejecución de migraciones

Para ejecutar todas las migraciones pendientes, ejecute el comando de Artisan `migrate`:

```shell
php artisan migrate
```

Si desea ver qué migraciones ya se ejecutaron y cuáles siguen pendientes, puede usar el comando de Artisan `migrate:status`:

```shell
php artisan migrate:status
```

Si proporciona la opción `--step` al comando `migrate`, el comando ejecutará cada migración como su propio lote, lo que le permitirá revertir migraciones individuales más adelante usando el comando `migrate:rollback`:

```shell
php artisan migrate --step
```

Si desea ver las sentencias SQL que ejecutarán las migraciones sin ejecutarlas realmente, puede proporcionar la opción `--pretend` al comando `migrate`:

```shell
php artisan migrate --pretend
```

<a name="isolating-migration-execution"></a>
#### Aislamiento de la ejecución de migraciones

Si está desplegando su aplicación en varios servidores y ejecutando migraciones como parte del proceso de despliegue, probablemente no desee que dos servidores intenten migrar la base de datos al mismo tiempo. Para evitarlo, puede usar la opción `isolated` al invocar el comando `migrate`.

Cuando se proporciona la opción `isolated`, Laravel adquirirá un bloqueo atómico usando el controlador de caché de su aplicación antes de intentar ejecutar sus migraciones. Todos los demás intentos de ejecutar el comando `migrate` mientras se mantenga ese bloqueo no se ejecutarán; sin embargo, el comando terminará igualmente con un código de salida correcto:

```shell
php artisan migrate --isolated
```

> [!WARNING]
> Para utilizar esta función, la aplicación debe usar uno de los controladores de caché `memcached`, `redis`, `dynamodb`, `database`, `file` o `array` como controlador de caché predeterminado de la aplicación. Además, todos los servidores deben comunicarse con el mismo servidor de caché central.

<a name="forcing-migrations-to-run-in-production"></a>
#### Forzar la ejecución de migraciones en producción

Algunas operaciones de migración son destructivas, es decir, pueden hacer que pierda datos. Para protegerle de ejecutar estos comandos en su base de datos de producción, se le pedirá confirmación antes de ejecutar los comandos. Para forzar la ejecución de los comandos sin que se le pida confirmación, use la opción `--force`:

```shell
php artisan migrate --force
```

<a name="rolling-back-migrations"></a>
### Reversión de migraciones

Para revertir la operación de migración más reciente, puede usar el comando de Artisan `rollback`. Este comando revierte el último «lote» de migraciones, que puede incluir varios archivos de migración:

```shell
php artisan migrate:rollback
```

Puede revertir un número limitado de migraciones proporcionando la opción `step` al comando `rollback`. Por ejemplo, el comando siguiente revertirá las últimas cinco migraciones:

```shell
php artisan migrate:rollback --step=5
```

Puede revertir un «lote» específico de migraciones proporcionando la opción `batch` al comando `rollback`, donde la opción `batch` corresponde a un valor de lote dentro de la tabla de base de datos `migrations` de su aplicación. Por ejemplo, el comando siguiente revertirá todas las migraciones del lote tres:

```shell
php artisan migrate:rollback --batch=3
```

Si desea ver las sentencias SQL que ejecutarán las migraciones sin ejecutarlas realmente, puede proporcionar la opción `--pretend` al comando `migrate:rollback`:

```shell
php artisan migrate:rollback --pretend
```

El comando `migrate:reset` revertirá todas las migraciones de su aplicación:

```shell
php artisan migrate:reset
```

<a name="roll-back-migrate-using-a-single-command"></a>
#### Revertir y migrar con un solo comando

El comando `migrate:refresh` revertirá todas sus migraciones y luego ejecutará el comando `migrate`. Este comando recrea en la práctica toda su base de datos:

```shell
php artisan migrate:refresh

# Refresh the database and run all database seeds...
php artisan migrate:refresh --seed
```

Puede revertir y volver a migrar un número limitado de migraciones proporcionando la opción `step` al comando `refresh`. Por ejemplo, el comando siguiente revertirá y volverá a migrar las últimas cinco migraciones:

```shell
php artisan migrate:refresh --step=5
```

<a name="drop-all-tables-migrate"></a>
#### Eliminar todas las tablas y migrar

El comando `migrate:fresh` eliminará todas las tablas de la base de datos y luego ejecutará el comando `migrate`:

```shell
php artisan migrate:fresh

php artisan migrate:fresh --seed
```

De forma predeterminada, el comando `migrate:fresh` solo elimina las tablas de la conexión de base de datos predeterminada. Sin embargo, puede usar la opción `--database` para especificar la conexión de base de datos que debe migrarse. El nombre de la conexión de base de datos debe corresponder a una conexión definida en el [archivo de configuración](/docs/{{version}}/configuration) `database` de su aplicación:

```shell
php artisan migrate:fresh --database=admin
```

> [!WARNING]
> El comando `migrate:fresh` eliminará todas las tablas de la base de datos independientemente de su prefijo. Este comando debe usarse con precaución al desarrollar en una base de datos que se comparte con otras aplicaciones.

<a name="tables"></a>
## Tablas

<a name="creating-tables"></a>
### Creación de tablas

Para crear una nueva tabla de la base de datos, use el método `create` de la fachada `Schema`. El método `create` acepta dos argumentos: el primero es el nombre de la tabla, mientras que el segundo es una closure que recibe un objeto `Blueprint` que puede usarse para definir la nueva tabla:

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::create('users', function (Blueprint $table) {
    $table->id();
    $table->string('name');
    $table->string('email');
    $table->timestamps();
});
```

Al crear la tabla, puede usar cualquiera de los [métodos de columna](#creating-columns) del constructor de esquema para definir las columnas de la tabla.

<a name="determining-table-column-existence"></a>
#### Determinación de la existencia de tablas y columnas

Puede determinar la existencia de una tabla, una columna o un índice usando los métodos `hasTable`, `hasColumn` y `hasIndex`:

```php
if (Schema::hasTable('users')) {
    // The "users" table exists...
}

if (Schema::hasColumn('users', 'email')) {
    // The "users" table exists and has an "email" column...
}

if (Schema::hasIndex('users', ['email'], 'unique')) {
    // The "users" table exists and has a unique index on the "email" column...
}
```

<a name="database-connection-table-options"></a>
#### Opciones de conexión a la base de datos y de tabla

Si desea realizar una operación de esquema en una conexión de base de datos que no sea la conexión predeterminada de su aplicación, use el método `connection`:

```php
Schema::connection('sqlite')->create('users', function (Blueprint $table) {
    $table->id();
});
```

Además, se pueden usar algunas otras propiedades y métodos para definir otros aspectos de la creación de la tabla. La propiedad `engine` se puede usar para especificar el motor de almacenamiento de la tabla al usar MariaDB o MySQL:

```php
Schema::create('users', function (Blueprint $table) {
    $table->engine('InnoDB');

    // ...
});
```

Las propiedades `charset` y `collation` se pueden usar para especificar el conjunto de caracteres y la intercalación de la tabla creada al usar MariaDB o MySQL:

```php
Schema::create('users', function (Blueprint $table) {
    $table->charset('utf8mb4');
    $table->collation('utf8mb4_unicode_ci');

    // ...
});
```

El método `temporary` se puede usar para indicar que la tabla debe ser «temporal». Las tablas temporales solo son visibles para la sesión de base de datos de la conexión actual y se eliminan automáticamente cuando se cierra la conexión:

```php
Schema::create('calculations', function (Blueprint $table) {
    $table->temporary();

    // ...
});
```

Si desea agregar un «comentario» a una tabla de la base de datos, puede invocar el método `comment` en la instancia de la tabla. Los comentarios de tabla actualmente solo son compatibles con MariaDB, MySQL y PostgreSQL:

```php
Schema::create('calculations', function (Blueprint $table) {
    $table->comment('Business calculations');

    // ...
});
```

<a name="updating-tables"></a>
### Actualización de tablas

El método `table` de la fachada `Schema` se puede usar para actualizar tablas existentes. Al igual que el método `create`, el método `table` acepta dos argumentos: el nombre de la tabla y una closure que recibe una instancia de `Blueprint` que puede usar para agregar columnas o índices a la tabla:

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->integer('votes');
});
```

<a name="renaming-and-dropping-tables"></a>
### Cambio de nombre / eliminación de tablas

Para cambiar el nombre de una tabla de base de datos existente, use el método `rename`:

```php
use Illuminate\Support\Facades\Schema;

Schema::rename($from, $to);
```

Para eliminar una tabla existente, puede usar los métodos `drop` o `dropIfExists`:

```php
Schema::drop('users');

Schema::dropIfExists('users');
```

<a name="renaming-tables-with-foreign-keys"></a>
#### Cambio de nombre de tablas con claves foráneas

Antes de cambiar el nombre de una tabla, debe verificar que todas las restricciones de clave foránea de la tabla tengan un nombre explícito en sus archivos de migración en lugar de permitir que Laravel asigne un nombre basado en una convención. De lo contrario, el nombre de la restricción de clave foránea hará referencia al nombre antiguo de la tabla.

<a name="columns"></a>
## Columnas

<a name="creating-columns"></a>
### Creación de columnas

El método `table` de la fachada `Schema` se puede usar para actualizar tablas existentes. Al igual que el método `create`, el método `table` acepta dos argumentos: el nombre de la tabla y una closure que recibe una instancia de `Illuminate\Database\Schema\Blueprint` que puede usar para agregar columnas a la tabla:

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->integer('votes');
});
```

<a name="available-column-types"></a>
### Tipos de columna disponibles

El objeto Blueprint del constructor de esquema ofrece una variedad de métodos que corresponden a los diferentes tipos de columnas que puede agregar a las tablas de su base de datos. Cada uno de los métodos disponibles se enumera en la tabla siguiente:

<style>
    .collection-method-list > p {
        columns: 10.8em 3; -moz-columns: 10.8em 3; -webkit-columns: 10.8em 3;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }

    .collection-method code {
        font-size: 14px;
    }

    .collection-method:not(.first-collection-method) {
        margin-top: 50px;
    }
</style>

<a name="booleans-method-list"></a>
#### Tipos booleanos

<div class="collection-method-list" markdown="1">

[boolean](#column-method-boolean)

</div>

<a name="strings-and-texts-method-list"></a>
#### Tipos de cadena y texto

<div class="collection-method-list" markdown="1">

[char](#column-method-char)
[longText](#column-method-longText)
[mediumText](#column-method-mediumText)
[string](#column-method-string)
[text](#column-method-text)
[tinyText](#column-method-tinyText)

</div>

<a name="numbers--method-list"></a>
#### Tipos numéricos

<div class="collection-method-list" markdown="1">

[bigIncrements](#column-method-bigIncrements)
[bigInteger](#column-method-bigInteger)
[decimal](#column-method-decimal)
[double](#column-method-double)
[float](#column-method-float)
[id](#column-method-id)
[increments](#column-method-increments)
[integer](#column-method-integer)
[mediumIncrements](#column-method-mediumIncrements)
[mediumInteger](#column-method-mediumInteger)
[smallIncrements](#column-method-smallIncrements)
[smallInteger](#column-method-smallInteger)
[tinyIncrements](#column-method-tinyIncrements)
[tinyInteger](#column-method-tinyInteger)
[unsignedBigInteger](#column-method-unsignedBigInteger)
[unsignedInteger](#column-method-unsignedInteger)
[unsignedMediumInteger](#column-method-unsignedMediumInteger)
[unsignedSmallInteger](#column-method-unsignedSmallInteger)
[unsignedTinyInteger](#column-method-unsignedTinyInteger)

</div>

<a name="dates-and-times-method-list"></a>
#### Tipos de fecha y hora

<div class="collection-method-list" markdown="1">

[dateTime](#column-method-dateTime)
[dateTimeTz](#column-method-dateTimeTz)
[date](#column-method-date)
[time](#column-method-time)
[timeTz](#column-method-timeTz)
[timestamp](#column-method-timestamp)
[timestamps](#column-method-timestamps)
[timestampsTz](#column-method-timestampsTz)
[softDeletes](#column-method-softDeletes)
[softDeletesTz](#column-method-softDeletesTz)
[year](#column-method-year)

</div>

<a name="binaries-method-list"></a>
#### Tipos binarios

<div class="collection-method-list" markdown="1">

[binary](#column-method-binary)

</div>

<a name="object-and-jsons-method-list"></a>
#### Tipos de objeto y Json

<div class="collection-method-list" markdown="1">

[json](#column-method-json)
[jsonb](#column-method-jsonb)

</div>

<a name="uuids-and-ulids-method-list"></a>
#### Tipos UUID & ULID

<div class="collection-method-list" markdown="1">

[ulid](#column-method-ulid)
[ulidMorphs](#column-method-ulidMorphs)
[uuid](#column-method-uuid)
[uuidMorphs](#column-method-uuidMorphs)
[nullableUlidMorphs](#column-method-nullableUlidMorphs)
[nullableUuidMorphs](#column-method-nullableUuidMorphs)

</div>

<a name="spatials-method-list"></a>
#### Tipos espaciales

<div class="collection-method-list" markdown="1">

[geography](#column-method-geography)
[geometry](#column-method-geometry)

</div>

<a name="relationship-method-list"></a>
#### Tipos de relación

<div class="collection-method-list" markdown="1">

[foreignId](#column-method-foreignId)
[foreignIdFor](#column-method-foreignIdFor)
[foreignUlid](#column-method-foreignUlid)
[foreignUuid](#column-method-foreignUuid)
[foreignUuidFor](#column-method-foreignUuidFor)
[morphs](#column-method-morphs)
[nullableMorphs](#column-method-nullableMorphs)

</div>

<a name="specifics-method-list"></a>
#### Tipos especiales

<div class="collection-method-list" markdown="1">

[enum](#column-method-enum)
[set](#column-method-set)
[macAddress](#column-method-macAddress)
[ipAddress](#column-method-ipAddress)
[rememberToken](#column-method-rememberToken)
[vector](#column-method-vector)

</div>

<a name="column-method-bigIncrements"></a>
#### `bigIncrements()` {.collection-method .first-collection-method}

El método `bigIncrements` crea una columna equivalente a `UNSIGNED BIGINT` (clave primaria) con autoincremento:

```php
$table->bigIncrements('id');
```

<a name="column-method-bigInteger"></a>
#### `bigInteger()` {.collection-method}

El método `bigInteger` crea una columna equivalente a `BIGINT`:

```php
$table->bigInteger('votes');
```

<a name="column-method-binary"></a>
#### `binary()` {.collection-method}

El método `binary` crea una columna equivalente a `BLOB`:

```php
$table->binary('photo');
```

Cuando se utiliza MySQL, MariaDB o SQL Server, puede pasar los argumentos `length` y `fixed` para crear una columna equivalente a `VARBINARY` o `BINARY`:

```php
$table->binary('data', length: 16); // VARBINARY(16)

$table->binary('data', length: 16, fixed: true); // BINARY(16)
```

<a name="column-method-boolean"></a>
#### `boolean()` {.collection-method}

El método `boolean` crea una columna equivalente a `BOOLEAN`:

```php
$table->boolean('confirmed');
```

<a name="column-method-char"></a>
#### `char()` {.collection-method}

El método `char` crea una columna equivalente a `CHAR` con una longitud determinada:

```php
$table->char('name', length: 100);
```

<a name="column-method-dateTimeTz"></a>
#### `dateTimeTz()` {.collection-method}

El método `dateTimeTz` crea una columna equivalente a `DATETIME` (con zona horaria) con una precisión opcional de segundos fraccionarios:

```php
$table->dateTimeTz('created_at', precision: 0);
```

<a name="column-method-dateTime"></a>
#### `dateTime()` {.collection-method}

El método `dateTime` crea una columna equivalente a `DATETIME` con una precisión opcional de segundos fraccionarios:

```php
$table->dateTime('created_at', precision: 0);
```

<a name="column-method-date"></a>
#### `date()` {.collection-method}

El método `date` crea una columna equivalente a `DATE`:

```php
$table->date('created_at');
```

<a name="column-method-decimal"></a>
#### `decimal()` {.collection-method}

El método `decimal` crea una columna equivalente a `DECIMAL` con la precisión indicada (número total de dígitos) y la escala (dígitos decimales):

```php
$table->decimal('amount', total: 8, places: 2);
```

<a name="column-method-double"></a>
#### `double()` {.collection-method}

El método `double` crea una columna equivalente a `DOUBLE`:

```php
$table->double('amount');
```

<a name="column-method-enum"></a>
#### `enum()` {.collection-method}

El método `enum` crea una columna equivalente a `ENUM` con los valores válidos indicados:

```php
$table->enum('difficulty', ['easy', 'hard']);
```

Por supuesto, puede usar el método `Enum::cases()` en lugar de definir manualmente un arreglo de valores permitidos:

```php
use App\Enums\Difficulty;

$table->enum('difficulty', Difficulty::cases());
```

<a name="column-method-float"></a>
#### `float()` {.collection-method}

El método `float` crea una columna equivalente a `FLOAT` con la precisión indicada:

```php
$table->float('amount', precision: 53);
```

<a name="column-method-foreignId"></a>
#### `foreignId()` {.collection-method}

El método `foreignId` crea una columna equivalente a `UNSIGNED BIGINT`:

```php
$table->foreignId('user_id');
```

<a name="column-method-foreignIdFor"></a>
#### `foreignIdFor()` {.collection-method}

El método `foreignIdFor` agrega una columna equivalente a `{column}_id` para una clase de modelo determinada. El tipo de columna será `UNSIGNED BIGINT`, `CHAR(36)` o `CHAR(26)` según el tipo de clave del modelo:

```php
$table->foreignIdFor(User::class);
```

<a name="column-method-foreignUlid"></a>
#### `foreignUlid()` {.collection-method}

El método `foreignUlid` crea una columna equivalente a `ULID`:

```php
$table->foreignUlid('user_id');
```

<a name="column-method-foreignUuid"></a>
#### `foreignUuid()` {.collection-method}

El método `foreignUuid` crea una columna equivalente a `UUID`:

```php
$table->foreignUuid('user_id');
```

<a name="column-method-foreignUuidFor"></a>
#### `foreignUuidFor()` {.collection-method}

El método `foreignUuidFor` agrega una columna UUID equivalente a `{column}_id` para una clase de modelo determinada:

```php
$table->foreignUuidFor(User::class);
```

<a name="column-method-geography"></a>
#### `geography()` {.collection-method}

El método `geography` crea una columna equivalente a `GEOGRAPHY` con el tipo espacial y el SRID (Spatial Reference System Identifier) indicados:

```php
$table->geography('coordinates', subtype: 'point', srid: 4326);
```

> [!NOTE]
> El soporte de los tipos espaciales depende del controlador de su base de datos. Consulte la documentación de su base de datos. Si su aplicación utiliza una base de datos PostgreSQL, debe instalar la extensión [PostGIS](https://postgis.net) antes de poder usar el método `geography`.

<a name="column-method-geometry"></a>
#### `geometry()` {.collection-method}

El método `geometry` crea una columna equivalente a `GEOMETRY` con el tipo espacial y el SRID (Spatial Reference System Identifier) indicados:

```php
$table->geometry('positions', subtype: 'point', srid: 0);
```

> [!NOTE]
> El soporte de los tipos espaciales depende del controlador de su base de datos. Consulte la documentación de su base de datos. Si su aplicación utiliza una base de datos PostgreSQL, debe instalar la extensión [PostGIS](https://postgis.net) antes de poder usar el método `geometry`.

<a name="column-method-id"></a>
#### `id()` {.collection-method}

El método `id` es un alias del método `bigIncrements`. De forma predeterminada, el método crea una columna `id`; sin embargo, puede pasar un nombre de columna si desea asignar un nombre distinto a la columna:

```php
$table->id();
```

<a name="column-method-increments"></a>
#### `increments()` {.collection-method}

El método `increments` crea una columna equivalente a `UNSIGNED INTEGER` con autoincremento como clave primaria:

```php
$table->increments('id');
```

<a name="column-method-integer"></a>
#### `integer()` {.collection-method}

El método `integer` crea una columna equivalente a `INTEGER`:

```php
$table->integer('votes');
```

<a name="column-method-ipAddress"></a>
#### `ipAddress()` {.collection-method}

El método `ipAddress` crea una columna equivalente a `VARCHAR`:

```php
$table->ipAddress('visitor');
```

Al usar PostgreSQL, se creará una columna `INET`.

<a name="column-method-json"></a>
#### `json()` {.collection-method}

El método `json` crea una columna equivalente a `JSON`:

```php
$table->json('options');
```

Al usar SQLite, se creará una columna `TEXT`.

<a name="column-method-jsonb"></a>
#### `jsonb()` {.collection-method}

El método `jsonb` crea una columna equivalente a `JSONB`:

```php
$table->jsonb('options');
```

Al usar SQLite, se creará una columna `TEXT`.

<a name="column-method-longText"></a>
#### `longText()` {.collection-method}

El método `longText` crea una columna equivalente a `LONGTEXT`:

```php
$table->longText('description');
```

Cuando se utiliza MySQL o MariaDB, puede aplicar un conjunto de caracteres `binary` a la columna para crear una columna equivalente a `LONGBLOB`:

```php
$table->longText('data')->charset('binary'); // LONGBLOB
```

<a name="column-method-macAddress"></a>
#### `macAddress()` {.collection-method}

El método `macAddress` crea una columna destinada a contener una dirección MAC. Algunos sistemas de bases de datos, como PostgreSQL, tienen un tipo de columna dedicado para este tipo de datos. Otros sistemas de bases de datos usarán una columna equivalente de tipo cadena:

```php
$table->macAddress('device');
```

<a name="column-method-mediumIncrements"></a>
#### `mediumIncrements()` {.collection-method}

El método `mediumIncrements` crea una columna equivalente a `UNSIGNED MEDIUMINT` con autoincremento como clave primaria:

```php
$table->mediumIncrements('id');
```

<a name="column-method-mediumInteger"></a>
#### `mediumInteger()` {.collection-method}

El método `mediumInteger` crea una columna equivalente a `MEDIUMINT`:

```php
$table->mediumInteger('votes');
```

<a name="column-method-mediumText"></a>
#### `mediumText()` {.collection-method}

El método `mediumText` crea una columna equivalente a `MEDIUMTEXT`:

```php
$table->mediumText('description');
```

Cuando se utiliza MySQL o MariaDB, puede aplicar un conjunto de caracteres `binary` a la columna para crear una columna equivalente a `MEDIUMBLOB`:

```php
$table->mediumText('data')->charset('binary'); // MEDIUMBLOB
```

<a name="column-method-morphs"></a>
#### `morphs()` {.collection-method}

El método `morphs` es un método auxiliar que agrega una columna equivalente a `{column}_type` de tipo `VARCHAR` y una columna equivalente a `{column}_id`. El tipo de columna de `{column}_id` será `UNSIGNED BIGINT`, `CHAR(36)` o `CHAR(26)` según el tipo de clave del modelo.

Este método está pensado para usarse al definir las columnas necesarias para una [relación polimórfica de Eloquent](/docs/{{version}}/eloquent-relationships). En el ejemplo siguiente se crearían las columnas `taggable_type` y `taggable_id`:

```php
$table->morphs('taggable');
```

<a name="column-method-nullableMorphs"></a>
#### `nullableMorphs()` {.collection-method}

El método es similar al método [morphs](#column-method-morphs); sin embargo, las columnas creadas serán «nullable»:

```php
$table->nullableMorphs('taggable');
```

<a name="column-method-nullableUlidMorphs"></a>
#### `nullableUlidMorphs()` {.collection-method}

El método es similar al método [ulidMorphs](#column-method-ulidMorphs); sin embargo, las columnas creadas serán «nullable»:

```php
$table->nullableUlidMorphs('taggable');
```

<a name="column-method-nullableUuidMorphs"></a>
#### `nullableUuidMorphs()` {.collection-method}

El método es similar al método [uuidMorphs](#column-method-uuidMorphs); sin embargo, las columnas creadas serán «nullable»:

```php
$table->nullableUuidMorphs('taggable');
```

<a name="column-method-rememberToken"></a>
#### `rememberToken()` {.collection-method}

El método `rememberToken` crea una columna equivalente a `VARCHAR(100)` anulable, destinada a almacenar el [token de autenticación](/docs/{{version}}/authentication#remembering-users) actual «remember me»:

```php
$table->rememberToken();
```

<a name="column-method-set"></a>
#### `set()` {.collection-method}

El método `set` crea una columna equivalente a `SET` con la lista de valores válidos indicada:

```php
$table->set('flavors', ['strawberry', 'vanilla']);
```

<a name="column-method-smallIncrements"></a>
#### `smallIncrements()` {.collection-method}

El método `smallIncrements` crea una columna equivalente a `UNSIGNED SMALLINT` con autoincremento como clave primaria:

```php
$table->smallIncrements('id');
```

<a name="column-method-smallInteger"></a>
#### `smallInteger()` {.collection-method}

El método `smallInteger` crea una columna equivalente a `SMALLINT`:

```php
$table->smallInteger('votes');
```

<a name="column-method-softDeletesTz"></a>
#### `softDeletesTz()` {.collection-method}

El método `softDeletesTz` agrega una columna equivalente a `TIMESTAMP` (con zona horaria) `deleted_at` anulable con una precisión opcional de segundos fraccionarios. Esta columna está destinada a almacenar la marca de tiempo `deleted_at` necesaria para la funcionalidad de «eliminación suave» de Eloquent:

```php
$table->softDeletesTz('deleted_at', precision: 0);
```

<a name="column-method-softDeletes"></a>
#### `softDeletes()` {.collection-method}

El método `softDeletes` agrega una columna equivalente a `TIMESTAMP` `deleted_at` anulable con una precisión opcional de segundos fraccionarios. Esta columna está destinada a almacenar la marca de tiempo `deleted_at` necesaria para la funcionalidad de «eliminación suave» de Eloquent:

```php
$table->softDeletes('deleted_at', precision: 0);
```

<a name="column-method-string"></a>
#### `string()` {.collection-method}

El método `string` crea una columna equivalente a `VARCHAR` de la longitud indicada:

```php
$table->string('name', length: 100);
```

<a name="column-method-text"></a>
#### `text()` {.collection-method}

El método `text` crea una columna equivalente a `TEXT`:

```php
$table->text('description');
```

Cuando se utiliza MySQL o MariaDB, puede aplicar un conjunto de caracteres `binary` a la columna para crear una columna equivalente a `BLOB`:

```php
$table->text('data')->charset('binary'); // BLOB
```

<a name="column-method-timeTz"></a>
#### `timeTz()` {.collection-method}

El método `timeTz` crea una columna equivalente a `TIME` (con zona horaria) con una precisión opcional de segundos fraccionarios:

```php
$table->timeTz('sunrise', precision: 0);
```

<a name="column-method-time"></a>
#### `time()` {.collection-method}

El método `time` crea una columna equivalente a `TIME` con una precisión opcional de segundos fraccionarios:

```php
$table->time('sunrise', precision: 0);
```

<a name="column-method-timestampTz"></a>
#### `timestampTz()` {.collection-method}

El método `timestampTz` crea una columna equivalente a `TIMESTAMP` (con zona horaria) con una precisión opcional de segundos fraccionarios:

```php
$table->timestampTz('added_at', precision: 0);
```

<a name="column-method-timestamp"></a>
#### `timestamp()` {.collection-method}

El método `timestamp` crea una columna equivalente a `TIMESTAMP` con una precisión opcional de segundos fraccionarios:

```php
$table->timestamp('added_at', precision: 0);
```

<a name="column-method-timestampsTz"></a>
#### `timestampsTz()` {.collection-method}

El método `timestampsTz` crea columnas equivalentes a `TIMESTAMP` (con zona horaria) `created_at` y `updated_at` con una precisión opcional de segundos fraccionarios:

```php
$table->timestampsTz(precision: 0);
```

<a name="column-method-timestamps"></a>
#### `timestamps()` {.collection-method}

El método `timestamps` crea columnas equivalentes a `TIMESTAMP` `created_at` y `updated_at` con una precisión opcional de segundos fraccionarios:

```php
$table->timestamps(precision: 0);
```

<a name="column-method-tinyIncrements"></a>
#### `tinyIncrements()` {.collection-method}

El método `tinyIncrements` crea una columna equivalente a `UNSIGNED TINYINT` con autoincremento como clave primaria:

```php
$table->tinyIncrements('id');
```

<a name="column-method-tinyInteger"></a>
#### `tinyInteger()` {.collection-method}

El método `tinyInteger` crea una columna equivalente a `TINYINT`:

```php
$table->tinyInteger('votes');
```

<a name="column-method-tinyText"></a>
#### `tinyText()` {.collection-method}

El método `tinyText` crea una columna equivalente a `TINYTEXT`:

```php
$table->tinyText('notes');
```

Cuando se utiliza MySQL o MariaDB, puede aplicar un conjunto de caracteres `binary` a la columna para crear una columna equivalente a `TINYBLOB`:

```php
$table->tinyText('data')->charset('binary'); // TINYBLOB
```

<a name="column-method-unsignedBigInteger"></a>
#### `unsignedBigInteger()` {.collection-method}

El método `unsignedBigInteger` crea una columna equivalente a `UNSIGNED BIGINT`:

```php
$table->unsignedBigInteger('votes');
```

<a name="column-method-unsignedInteger"></a>
#### `unsignedInteger()` {.collection-method}

El método `unsignedInteger` crea una columna equivalente a `UNSIGNED INTEGER`:

```php
$table->unsignedInteger('votes');
```

<a name="column-method-unsignedMediumInteger"></a>
#### `unsignedMediumInteger()` {.collection-method}

El método `unsignedMediumInteger` crea una columna equivalente a `UNSIGNED MEDIUMINT`:

```php
$table->unsignedMediumInteger('votes');
```

<a name="column-method-unsignedSmallInteger"></a>
#### `unsignedSmallInteger()` {.collection-method}

El método `unsignedSmallInteger` crea una columna equivalente a `UNSIGNED SMALLINT`:

```php
$table->unsignedSmallInteger('votes');
```

<a name="column-method-unsignedTinyInteger"></a>
#### `unsignedTinyInteger()` {.collection-method}

El método `unsignedTinyInteger` crea una columna equivalente a `UNSIGNED TINYINT`:

```php
$table->unsignedTinyInteger('votes');
```

<a name="column-method-ulidMorphs"></a>
#### `ulidMorphs()` {.collection-method}

El método `ulidMorphs` es un método auxiliar que agrega una columna equivalente a `{column}_type` de tipo `VARCHAR` y una columna equivalente a `{column}_id` de tipo `CHAR(26)`.

Este método está pensado para usarse al definir las columnas necesarias para una [relación polimórfica de Eloquent](/docs/{{version}}/eloquent-relationships) que usan identificadores ULID. En el ejemplo siguiente se crearían las columnas `taggable_type` y `taggable_id`:

```php
$table->ulidMorphs('taggable');
```

<a name="column-method-uuidMorphs"></a>
#### `uuidMorphs()` {.collection-method}

El método `uuidMorphs` es un método de conveniencia que agrega una columna equivalente a `{column}_type` de tipo `VARCHAR` y una columna equivalente a `{column}_id` `CHAR(36)`.

Este método está pensado para usarse al definir las columnas necesarias para una [relación polimórfica de Eloquent](/docs/{{version}}/eloquent-relationships#polymorphic-relationships) que usan identificadores UUID. En el ejemplo siguiente se crearían las columnas `taggable_type` y `taggable_id`:

```php
$table->uuidMorphs('taggable');
```

<a name="column-method-ulid"></a>
#### `ulid()` {.collection-method}

El método `ulid` crea una columna equivalente a `ULID`:

```php
$table->ulid('id');
```

<a name="column-method-uuid"></a>
#### `uuid()` {.collection-method}

El método `uuid` crea una columna equivalente a `UUID`:

```php
$table->uuid('id');
```

<a name="column-method-vector"></a>
#### `vector()` {.collection-method}

El método `vector` crea una columna equivalente a `vector`:

```php
$table->vector('embedding', dimensions: 1536);
```

Las columnas vectoriales son compatibles con las conexiones de PostgreSQL que usan la extensión `pgvector` y con MariaDB 11.7 o posterior. Al utilizar PostgreSQL, debe cargarse `pgvector` antes de poder crear columnas `vector`:

```php
Schema::ensureVectorExtensionExists();
```

Para acelerar las [consultas de similitud vectorial](/docs/{{version}}/queries#vector-similarity-clauses), puede agregar un índice vectorial a la columna. Al llamar al método `index` en una columna `vector` se crea un índice vectorial con distancia coseno:

```php
$table->vector('embedding', dimensions: 1536)->index();
```

<a name="column-method-year"></a>
#### `year()` {.collection-method}

El método `year` crea una columna equivalente a `YEAR`:

```php
$table->year('birth_year');
```

<a name="column-modifiers"></a>
### Modificadores de columna

Además de los tipos de columna enumerados anteriormente, hay varios «modificadores» de columna que puede usar al agregar una columna a una tabla de la base de datos. Por ejemplo, para hacer que la columna sea «nullable», puede usar el método `nullable`:

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->string('email')->nullable();
});
```

La tabla siguiente contiene todos los modificadores de columna disponibles. Esta lista no incluye los [modificadores de índice](#creating-indexes):

<div class="overflow-auto">

| Modificador | Descripción |
| ----------------------------------- | ---------------------------------------------------------------------------------------------- |
| `->after('column')`                 | Colocar la columna después de otra columna (MariaDB / MySQL). |
| `->autoIncrement()`                 | Establecer las columnas `INTEGER` como autoincrementables (clave primaria). |
| `->charset('utf8mb4')`              | Especificar un conjunto de caracteres para la columna (MariaDB / MySQL). |
| `->collation('utf8mb4_unicode_ci')` | Especificar una intercalación para la columna. |
| `->comment('my comment')`           | Agregar un comentario a una columna (MariaDB / MySQL / PostgreSQL). |
| `->default($value)`                 | Especificar un valor predeterminado para la columna. |
| `->first()`                         | Colocar la columna al principio de la tabla (MariaDB / MySQL). |
| `->from($integer)`                  | Establecer el valor inicial de un campo autoincrementable (MariaDB / MySQL / PostgreSQL). |
| `->instant()`                       | Agregar o modificar la columna mediante una operación instantánea (MySQL). |
| `->invisible()`                     | Hacer que la columna sea invisible para las consultas `SELECT *` (MariaDB / MySQL). |
| `->lock($mode)`                     | Especificar un modo de bloqueo para la operación en la columna (MySQL). |
| `->nullable($value = true)`         | Permitir que se inserten valores `NULL` en la columna. |
| `->storedAs($expression)`           | Crear una columna generada almacenada (MariaDB / MySQL / PostgreSQL / SQLite). |
| `->unsigned()`                      | Establecer las columnas `INTEGER` como `UNSIGNED` (MariaDB / MySQL). |
| `->using($expression)`              | Especificar una expresión de conversión al cambiar el tipo de columna (PostgreSQL). |
| `->useCurrent()`                    | Establecer las columnas `TIMESTAMP` para usar `CURRENT_TIMESTAMP` como valor predeterminado. |
| `->useCurrentOnUpdate()`            | Establecer las columnas `TIMESTAMP` para usar `CURRENT_TIMESTAMP` cuando se actualiza un registro (MariaDB / MySQL). |
| `->virtualAs($expression)`          | Crear una columna generada virtual (MariaDB / MySQL / SQLite). |
| `->generatedAs($expression)`        | Crear una columna de identidad con las opciones de secuencia especificadas (PostgreSQL). |
| `->always()`                        | Definir la precedencia de los valores de la secuencia sobre la entrada para una columna de identidad (PostgreSQL). |

</div>

<a name="default-expressions"></a>
#### Expresiones predeterminadas

El modificador `default` acepta un valor o una instancia de `Illuminate\Database\Query\Expression`. El uso de una instancia de `Expression` impedirá que Laravel envuelva el valor entre comillas y le permitirá usar funciones específicas de la base de datos. Una situación en la que esto es especialmente útil es cuando necesita asignar valores predeterminados a columnas JSON:

```php
<?php

use Illuminate\Support\Facades\Schema;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Database\Query\Expression;
use Illuminate\Database\Migrations\Migration;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('flights', function (Blueprint $table) {
            $table->id();
            $table->json('movies')->default(new Expression('(JSON_ARRAY())'));
            $table->timestamps();
        });
    }
};
```

> [!NOTE]
> El soporte de las expresiones predeterminadas depende del controlador de la base de datos, la versión de la base de datos y el tipo de campo. Consulte la documentación de su base de datos.

<a name="column-order"></a>
#### Orden de las columnas

Al usar la base de datos MariaDB o MySQL, el método `after` se puede usar para agregar columnas después de una columna existente en el esquema:

```php
$table->after('password', function (Blueprint $table) {
    $table->string('address_line1');
    $table->string('address_line2');
    $table->string('city');
});
```

<a name="instant-column-operations"></a>
#### Operaciones instantáneas en columnas

Al usar MySQL, puede encadenar el modificador `instant` a una definición de columna para indicar que la columna debe agregarse o modificarse con el algoritmo «instant» de MySQL. Este algoritmo permite realizar ciertos cambios en el esquema sin reconstruir por completo la tabla, lo que los hace prácticamente instantáneos independientemente del tamaño de la tabla:

```php
$table->string('name')->nullable()->instant();
```

Las agregaciones instantáneas de columnas solo pueden anexar columnas al final de la tabla, por lo que el modificador `instant` no se puede combinar con los modificadores `after` ni `first`. Además, el algoritmo no admite todos los tipos de columna ni todas las operaciones. Si la operación solicitada es incompatible, MySQL producirá un error.

Consulte la [documentación de MySQL](https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html) para determinar qué operaciones son compatibles con las modificaciones instantáneas de columnas.

<a name="ddl-locking"></a>
#### Bloqueo DDL

Al usar MySQL, puede encadenar el modificador `lock` a definiciones de columna, índice o clave foránea para controlar el bloqueo de la tabla durante las operaciones de esquema. MySQL admite varios modos de bloqueo: `none` permite lecturas y escrituras concurrentes, `shared` permite lecturas concurrentes pero bloquea las escrituras, `exclusive` bloquea todo el acceso concurrente y `default` permite que MySQL elija el modo más apropiado:

```php
$table->string('name')->lock('none');

$table->index('email')->lock('shared');
```

Si el modo de bloqueo solicitado es incompatible con la operación, MySQL producirá un error. El modificador `lock` se puede combinar con el modificador `instant` para optimizar aún más los cambios en el esquema:

```php
$table->string('name')->instant()->lock('none');
```

<a name="modifying-columns"></a>
### Modificación de columnas

El método `change` le permite modificar el tipo y los atributos de las columnas existentes. Por ejemplo, es posible que desee aumentar el tamaño de una columna `string`. Para ver el método `change` en acción, aumente el tamaño de la columna `name` de 25 a 50. Para lograrlo, solo debe definir el nuevo estado de la columna y luego llamar al método `change`:

```php
Schema::table('users', function (Blueprint $table) {
    $table->string('name', 50)->change();
});
```

Al modificar una columna, debe incluir explícitamente todos los modificadores que desee conservar en la definición de la columna; cualquier atributo omitido se eliminará. Por ejemplo, para conservar los atributos `unsigned`, `default` y `comment`, debe llamar explícitamente a cada modificador al cambiar la columna:

```php
Schema::table('users', function (Blueprint $table) {
    $table->integer('votes')->unsigned()->default(1)->comment('my comment')->change();
});
```

El método `change` no modifica los índices de la columna. Por lo tanto, puede usar los modificadores de índice para agregar o eliminar explícitamente un índice al modificar la columna:

```php
// Add an index...
$table->bigIncrements('id')->primary()->change();

// Drop an index...
$table->char('postal_code', 10)->unique(false)->change();
```

<a name="postgresql-column-modifications"></a>
#### Modificaciones de columnas en PostgreSQL

Al cambiar el tipo de una columna en PostgreSQL, puede usar el modificador `using` para especificar la expresión que se usará para convertir los valores existentes:

```php
Schema::table('users', function (Blueprint $table) {
    $table->date('birthday')->using('birthday::date')->change();
});
```

<a name="renaming-columns"></a>
### Cambio de nombre de columnas

Para cambiar el nombre de una columna, puede usar el método `renameColumn` que proporciona el constructor de esquema:

```php
Schema::table('users', function (Blueprint $table) {
    $table->renameColumn('from', 'to');
});
```

<a name="dropping-columns"></a>
### Eliminación de columnas

Para eliminar una columna, puede usar el método `dropColumn` del constructor de esquema:

```php
Schema::table('users', function (Blueprint $table) {
    $table->dropColumn('votes');
});
```

Puede eliminar varias columnas de una tabla pasando una matriz de nombres de columna al método `dropColumn`:

```php
Schema::table('users', function (Blueprint $table) {
    $table->dropColumn(['votes', 'avatar', 'location']);
});
```

<a name="available-command-aliases"></a>
#### Alias de comandos disponibles

Laravel proporciona varios métodos cómodos relacionados con la eliminación de tipos comunes de columnas. Cada uno de estos métodos se describe en la tabla siguiente:

<div class="overflow-auto">

| Comando | Descripción |
| ----------------------------------- | ----------------------------------------------------- |
| `$table->dropMorphs('morphable');`  | Elimina las columnas `morphable_type` y `morphable_id`. |
| `$table->dropRememberToken();`      | Elimina la columna `remember_token`. |
| `$table->dropSoftDeletes();`        | Elimina la columna `deleted_at`. |
| `$table->dropSoftDeletesTz();`      | Alias del método `dropSoftDeletes()`. |
| `$table->dropTimestamps();`         | Elimina las columnas `created_at` y `updated_at`. |
| `$table->dropTimestampsTz();`       | Alias del método `dropTimestamps()`. |

</div>

<a name="indexes"></a>
## Índices

<a name="creating-indexes"></a>
### Creación de índices

El constructor de esquema de Laravel admite varios tipos de índices. El ejemplo siguiente crea una nueva columna `email` y especifica que sus valores deben ser únicos. Para crear el índice, puede encadenar el método `unique` a la definición de la columna:

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('users', function (Blueprint $table) {
    $table->string('email')->unique();
});
```

Como alternativa, puede crear el índice después de definir la columna. Para ello, debe llamar al método `unique` en el blueprint del constructor de esquema. Este método acepta el nombre de la columna que debe recibir un índice único:

```php
$table->unique('email');
```

Incluso puede pasar una matriz de columnas a un método de índice para crear un índice compuesto (o combinado):

```php
$table->index(['account_id', 'created_at']);
```

Al crear un índice, Laravel generará automáticamente un nombre de índice basado en la tabla, los nombres de las columnas y el tipo de índice, pero puede pasar un segundo argumento al método para especificar usted mismo el nombre del índice:

```php
$table->unique('email', 'unique_email');
```

<a name="available-index-types"></a>
#### Tipos de índice disponibles

La clase blueprint del constructor de esquema de Laravel proporciona métodos para crear cada tipo de índice admitido por Laravel. Cada método de índice acepta un segundo argumento opcional para especificar el nombre del índice. Si se omite, el nombre se derivará de los nombres de la tabla y las columnas utilizadas para el índice, así como del tipo de índice. Cada uno de los métodos de índice disponibles se describe en la tabla siguiente:

<div class="overflow-auto">

| Comando | Descripción |
| ------------------------------------------------ | -------------------------------------------------------------- |
| `$table->primary('id');`                         | Agrega una clave primaria. |
| `$table->primary(['id', 'parent_id']);`          | Agrega claves compuestas. |
| `$table->unique('email');`                       | Agrega un índice único. |
| `$table->index('state');`                        | Agrega un índice. |
| `$table->fullText('body');`                      | Agrega un índice de texto completo (MariaDB / MySQL / PostgreSQL). |
| `$table->fullText('body')->language('english');` | Agrega un índice de texto completo del idioma especificado (PostgreSQL). |
| `$table->spatialIndex('location');`              | Agrega un índice espacial (excepto SQLite). |
| `$table->vectorIndex('embedding');`              | Agrega un índice vectorial (MariaDB / PostgreSQL). |

</div>

<a name="online-index-creation"></a>
#### Creación de índices en línea

De forma predeterminada, crear un índice en una tabla grande puede bloquear la tabla y detener las lecturas o escrituras mientras se construye el índice. Al usar PostgreSQL o SQL Server, puede encadenar el método `online` a una definición de índice para crear el índice sin bloquear la tabla, lo que permite que la aplicación siga leyendo y escribiendo datos durante la creación del índice:

```php
$table->unique('email')->online();
```

Al usar PostgreSQL, esto agrega la opción `CONCURRENTLY` a la sentencia de creación del índice. Al usar SQL Server, esto agrega la opción `WITH (online = on)`.

Al usar MySQL, puede encadenar el modificador `inplace` a una definición de índice o de clave foránea para especificar que la operación debe usar el algoritmo `INPLACE`:

```php
$table->index('email')->inplace();

$table->foreign('user_id')->references('id')->on('users')->inplace();
```

El modificador `inplace` se puede combinar con el modificador `lock` para controlar el bloqueo de la tabla durante la operación:

```php
$table->index('email')->inplace()->lock('none');
```

Al usar el modificador `inplace` para una operación de clave foránea, las comprobaciones de claves foráneas deben estar deshabilitadas.

Consulte la [documentación de MySQL](https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html) para determinar qué operaciones admiten el algoritmo `INPLACE` y los modos de bloqueo.

<a name="renaming-indexes"></a>
### Cambio de nombre de índices

Para cambiar el nombre de un índice, puede usar el método `renameIndex` que proporciona el blueprint del constructor de esquema. Este método acepta el nombre actual del índice como primer argumento y el nombre deseado como segundo argumento:

```php
$table->renameIndex('from', 'to');
```

<a name="dropping-indexes"></a>
### Eliminación de índices

Para eliminar un índice, debe especificar el nombre del índice. De forma predeterminada, Laravel asigna automáticamente un nombre de índice basado en el nombre de la tabla, el nombre de la columna indexada y el tipo de índice. Estos son algunos ejemplos:

<div class="overflow-auto">

| Comando | Descripción |
| ------------------------------------------------------------- | ----------------------------------------------------------- |
| `$table->dropPrimary('users_id_primary');`                    | Elimina una clave primaria de la tabla «users». |
| `$table->dropUnique('users_email_unique');`                   | Elimina un índice único de la tabla «users». |
| `$table->dropIndex('geo_state_index');`                       | Elimina un índice básico de la tabla «geo». |
| `$table->dropFullText('posts_body_fulltext');`                | Elimina un índice de texto completo de la tabla «posts». |
| `$table->dropSpatialIndex('geo_location_spatialindex');`      | Elimina un índice espacial de la tabla «geo» (excepto SQLite). |
| `$table->dropVectorIndex('documents_embedding_vectorindex');` | Elimina un índice vectorial de la tabla «documents». |

</div>

Si pasa una matriz de columnas a un método que elimina índices, se generará el nombre de índice convencional basado en el nombre de la tabla, las columnas y el tipo de índice:

```php
Schema::table('geo', function (Blueprint $table) {
    $table->dropIndex(['state']); // Drops index 'geo_state_index'
});
```

<a name="foreign-key-constraints"></a>
### Restricciones de clave foránea

Laravel también ofrece soporte para crear restricciones de clave foránea, que se usan para forzar la integridad referencial a nivel de la base de datos. Por ejemplo, definamos una columna `user_id` en la tabla `posts` que haga referencia a la columna `id` de una tabla `users`:

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('posts', function (Blueprint $table) {
    $table->unsignedBigInteger('user_id');

    $table->foreign('user_id')->references('id')->on('users');
});
```

Como esta sintaxis es bastante verbosa, Laravel proporciona métodos adicionales y más concisos que usan convenciones para ofrecer una mejor experiencia de desarrollo. Al usar el método `foreignId` para crear la columna, el ejemplo anterior puede reescribirse así:

```php
Schema::table('posts', function (Blueprint $table) {
    $table->foreignId('user_id')->constrained();
});
```

El método `foreignId` crea una columna equivalente a `UNSIGNED BIGINT`, mientras que el método `constrained` usará convenciones para determinar la tabla y la columna a las que se hace referencia. Si el nombre de su tabla no coincide con las convenciones de Laravel, puede proporcionarlo manualmente al método `constrained`. Además, también se puede especificar el nombre que debe asignarse al índice generado:

```php
Schema::table('posts', function (Blueprint $table) {
    $table->foreignId('user_id')->constrained(
        table: 'users', indexName: 'posts_user_id'
    );
});
```

También puede especificar la acción deseada para las propiedades «on delete» y «on update» de la restricción:

```php
$table->foreignId('user_id')
    ->constrained()
    ->onUpdate('cascade')
    ->onDelete('cascade');
```

También se proporciona una sintaxis alternativa y expresiva para estas acciones:

<div class="overflow-auto">

| Método | Descripción |
| ----------------------------- | ------------------------------------------------- |
| `$table->cascadeOnUpdate();`  | Las actualizaciones deben propagarse en cascada. |
| `$table->restrictOnUpdate();` | Las actualizaciones deben estar restringidas. |
| `$table->nullOnUpdate();`     | Las actualizaciones deben establecer el valor de la clave foránea en null. |
| `$table->noActionOnUpdate();` | Sin acción en las actualizaciones. |
| `$table->cascadeOnDelete();`  | Las eliminaciones deben aplicar la cascada. |
| `$table->restrictOnDelete();` | Las eliminaciones deben estar restringidas. |
| `$table->nullOnDelete();`     | Las eliminaciones deben establecer el valor de la clave foránea en null. |
| `$table->noActionOnDelete();` | Impide las eliminaciones si existen registros secundarios. |

</div>

Todos los [modificadores de columna](#column-modifiers) adicionales deben llamarse antes del método `constrained`:

```php
$table->foreignId('user_id')
    ->nullable()
    ->constrained();
```

<a name="dropping-foreign-keys"></a>
#### Eliminación de claves foráneas

Para eliminar una clave foránea, puede usar el método `dropForeign`, pasando como argumento el nombre de la restricción de clave foránea que se eliminará. Las restricciones de clave foránea usan la misma convención de nombres que los índices. En otras palabras, el nombre de la restricción de clave foránea se basa en el nombre de la tabla y en las columnas de la restricción, seguido del sufijo «\_foreign»:

```php
$table->dropForeign('posts_user_id_foreign');
```

Como alternativa, puede pasar al método `dropForeign` una matriz que contenga el nombre de la columna que contiene la clave foránea. La matriz se convertirá en un nombre de restricción de clave foránea usando las convenciones de nombres de restricciones de Laravel:

```php
$table->dropForeign(['user_id']);
```

<a name="toggling-foreign-key-constraints"></a>
#### Activación y desactivación de restricciones de clave foránea

Puede habilitar o deshabilitar las restricciones de clave foránea dentro de sus migraciones usando los métodos siguientes:

```php
Schema::enableForeignKeyConstraints();

Schema::disableForeignKeyConstraints();

Schema::withoutForeignKeyConstraints(function () {
    // Constraints disabled within this closure...
});
```

> [!WARNING]
> SQLite deshabilita las restricciones de clave foránea de forma predeterminada. Al usar SQLite, asegúrese de [habilitar el soporte de claves foráneas](/docs/{{version}}/database#configuration) en la configuración de su base de datos antes de intentar crearlas en sus migraciones.

<a name="events"></a>
## Eventos

Por conveniencia, cada operación de migración despachará un [evento](/docs/{{version}}/events). Con la excepción de `SchemaDumped` y `SchemaLoaded`, todos los eventos siguientes implementan la interfaz `Illuminate\Contracts\Database\Events\MigrationEvent`:

<div class="overflow-auto">

| Clase | Descripción |
| ------------------------------------------------ | ------------------------------------------------ |
| `Illuminate\Database\Events\DatabaseRefreshed`   | El comando `migrate:fresh` o `migrate:refresh` ha terminado. |
| `Illuminate\Database\Events\MigrationsStarted`   | Un lote de migraciones está a punto de ejecutarse. |
| `Illuminate\Database\Events\MigrationsEnded`     | Un lote de migraciones ha terminado. |
| `Illuminate\Database\Events\MigrationStarted`    | Una sola migración está a punto de ejecutarse. |
| `Illuminate\Database\Events\MigrationEnded`      | Una sola migración ha terminado. |
| `Illuminate\Database\Events\MigrationFailed`     | Una sola migración ha fallado. |
| `Illuminate\Database\Events\NoPendingMigrations` | Un comando de migración no encontró migraciones pendientes. |
| `Illuminate\Database\Events\SchemaDumped`        | Un volcado del esquema de la base de datos ha terminado. |
| `Illuminate\Database\Events\SchemaLoaded`        | Un volcado existente del esquema de la base de datos se ha cargado. |

</div>
