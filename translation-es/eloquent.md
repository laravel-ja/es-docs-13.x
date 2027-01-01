# Eloquent: Primeros pasos

- [Introducción](#introduction)
- [Generación de clases de modelo](#generating-model-classes)
- [Convenciones de modelos de Eloquent](#eloquent-model-conventions)
    - [Nombres de tablas](#table-names)
    - [Claves primarias](#primary-keys)
    - [Claves UUID y ULID](#uuid-and-ulid-keys)
    - [Marcas de tiempo](#timestamps)
    - [Conexiones a la base de datos](#database-connections)
    - [Valores de atributos predeterminados](#default-attribute-values)
    - [Actualización de atributos después de escrituras](#refreshing-attributes-after-writes)
    - [Configuración del rigor de Eloquent](#configuring-eloquent-strictness)
- [Obtención de modelos](#retrieving-models)
    - [Colecciones](#collections)
    - [Procesamiento de resultados por lotes](#chunking-results)
    - [Procesamiento por lotes con colecciones perezosas](#chunking-using-lazy-collections)
    - [Cursores](#cursors)
    - [Subconsultas avanzadas](#advanced-subqueries)
- [Obtención de modelos individuales / Agregados](#retrieving-single-models)
    - [Obtención o creación de modelos](#retrieving-or-creating-models)
    - [Obtención de agregados](#retrieving-aggregates)
- [Inserción y actualización de modelos](#inserting-and-updating-models)
    - [Inserciones](#inserts)
    - [Actualizaciones](#updates)
    - [Asignación masiva](#mass-assignment)
    - [Upserts](#upserts)
- [Eliminación de modelos](#deleting-models)
    - [Eliminación lógica](#soft-deleting)
    - [Consulta de modelos eliminados lógicamente](#querying-soft-deleted-models)
- [Poda de modelos](#pruning-models)
- [Replicación de modelos](#replicating-models)
- [Ámbitos de consulta](#query-scopes)
    - [Ámbitos globales](#global-scopes)
    - [Ámbitos locales](#local-scopes)
    - [Atributos pendientes](#pending-attributes)
    - [Devoluciones de llamada después de la consulta](#after-query-callbacks)
- [Comparación de modelos](#comparing-models)
- [Eventos](#events)
    - [Uso de closures](#events-using-closures)
    - [Observadores](#observers)
    - [Silenciar eventos](#muting-events)

<a name="introduction"></a>
## Introducción

Laravel incluye Eloquent, un mapeador objeto-relacional (ORM) que hace que interactuar con la base de datos sea agradable. Al usar Eloquent, cada tabla de la base de datos tiene un "Modelo" correspondiente que se utiliza para interactuar con esa tabla. Además de obtener registros de la tabla de la base de datos, los modelos de Eloquent también permiten insertar, actualizar y eliminar registros de la tabla.

> [!NOTE]
> Antes de comenzar, asegúrese de configurar una conexión a la base de datos en el archivo de configuración `config/database.php` de la aplicación. Para obtener más información sobre la configuración de la base de datos, consulte [la documentación de configuración de la base de datos](/docs/{{version}}/database#configuration).

<a name="generating-model-classes"></a>
## Generación de clases de modelo

Para comenzar, cree un modelo de Eloquent. Los modelos suelen estar en el directorio `app\Models` y extienden la clase `Illuminate\Database\Eloquent\Model`. Puede usar el [comando Artisan](/docs/{{version}}/artisan) `make:model` para generar un nuevo modelo:

```shell
php artisan make:model Flight
```

Si desea generar una [migración de la base de datos](/docs/{{version}}/migrations) al generar el modelo, puede usar la opción `--migration` o `-m`:

```shell
php artisan make:model Flight --migration
```

Puede generar varios otros tipos de clases al generar un modelo, como fábricas, sembradoras, políticas, controladores y solicitudes de formulario. Además, estas opciones se pueden combinar para crear varias clases a la vez:

```shell
# Generate a model and a FlightFactory class...
php artisan make:model Flight --factory
php artisan make:model Flight -f

# Generate a model and a FlightSeeder class...
php artisan make:model Flight --seed
php artisan make:model Flight -s

# Generate a model and a FlightController class...
php artisan make:model Flight --controller
php artisan make:model Flight -c

# Generate a model, FlightController resource class, and form request classes...
php artisan make:model Flight --controller --resource --requests
php artisan make:model Flight -crR

# Generate a model and a FlightPolicy class...
php artisan make:model Flight --policy

# Generate a model and a migration, factory, seeder, and controller...
php artisan make:model Flight -mfsc

# Shortcut to generate a model, migration, factory, seeder, policy, controller, and form requests...
php artisan make:model Flight --all
php artisan make:model Flight -a

# Generate a pivot model...
php artisan make:model Member --pivot
php artisan make:model Member -p
```

<a name="inspecting-models"></a>
#### Inspección de modelos

A veces puede ser difícil determinar todos los atributos y relaciones disponibles de un modelo con solo revisar su código. En su lugar, pruebe el comando de Artisan `model:show`, que proporciona una descripción general conveniente de todos los atributos y relaciones del modelo:

```shell
php artisan model:show Flight
```

<a name="eloquent-model-conventions"></a>
## Convenciones de modelos de Eloquent

Los modelos generados por el comando `make:model` se colocarán en el directorio `app/Models`. Examinemos una clase de modelo básica y analicemos algunas de las convenciones clave de Eloquent:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Flight extends Model
{
    // ...
}
```

<a name="table-names"></a>
### Nombres de tablas

Después de echar un vistazo al ejemplo anterior, es posible que haya notado que no le dijimos a Eloquent qué tabla de la base de datos corresponde a nuestro modelo `Flight`. Por convención, el nombre en "snake case" y en plural de la clase se usará como nombre de la tabla, a menos que se especifique explícitamente otro nombre. Por lo tanto, en este caso, Eloquent supondrá que el modelo `Flight` almacena registros en la tabla `flights`, mientras que un modelo `AirTrafficController` almacenaría registros en una tabla `air_traffic_controllers`.

Si la tabla de la base de datos correspondiente a un modelo no sigue esta convención, puede especificar manualmente el nombre de la tabla del modelo usando el atributo `Table`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table('my_flights')]
class Flight extends Model
{
    // ...
}
```


<a name="primary-keys"></a>
### Claves primarias

Eloquent también supondrá que la tabla de la base de datos correspondiente a cada modelo tiene una columna de clave primaria llamada `id`. Si es necesario, puede especificar una columna diferente que servirá como clave primaria del modelo usando el argumento `key` en el atributo `Table`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(key: 'flight_id')]
class Flight extends Model
{
    // ...
}
```

Además, Eloquent supone que la clave primaria es un valor entero con autoincremento, lo que significa que Eloquent convertirá automáticamente la clave primaria a un entero. Si desea usar una clave primaria sin autoincremento o no numérica, debe especificar los argumentos `keyType` e `incrementing` en el atributo `Table`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(key: 'uuid', keyType: 'string', incrementing: false)]
class Flight extends Model
{
    // ...
}
```

Si solo necesita desactivar los ID con autoincremento, puede usar el atributo `WithoutIncrementing`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\WithoutIncrementing;
use Illuminate\Database\Eloquent\Model;

#[WithoutIncrementing]
class Flight extends Model
{
    // ...
}
```

<a name="composite-primary-keys"></a>
#### Claves primarias "compuestas"

Eloquent requiere que cada modelo tenga al menos un "ID" que lo identifique de forma única y que pueda servir como su clave primaria. Los modelos de Eloquent no admiten las claves primarias "compuestas". Sin embargo, es libre de agregar índices únicos adicionales de varias columnas a las tablas de la base de datos además de la clave primaria que identifica de forma única la tabla.

<a name="uuid-and-ulid-keys"></a>
### Claves UUID y ULID

En lugar de usar enteros con autoincremento como claves primarias del modelo de Eloquent, puede optar por usar UUID en su lugar. Los UUID son identificadores alfanuméricos universales únicos que tienen 36 caracteres de longitud.

Si desea que un modelo use una clave UUID en lugar de una clave entera con autoincremento, puede usar el trait `Illuminate\Database\Eloquent\Concerns\HasUuids` en el modelo. Por supuesto, debe asegurarse de que el modelo tenga una [columna de clave primaria equivalente a UUID](/docs/{{version}}/migrations#column-method-uuid):

```php
use Illuminate\Database\Eloquent\Concerns\HasUuids;
use Illuminate\Database\Eloquent\Model;

class Article extends Model
{
    use HasUuids;

    // ...
}

$article = Article::create(['title' => 'Traveling to Europe']);

$article->id; // "018f2b5c-6a7f-7b12-9d6f-2f8a4e0c9c11"
```

De forma predeterminada, el trait `HasUuids` generará identificadores [UUIDv7](/docs/{{version}}/strings#method-str-uuid7) para los modelos. Estos UUID son más eficientes para el almacenamiento indexado en la base de datos porque se pueden ordenar lexicográficamente.

Puede reemplazar el proceso de generación de UUID para un modelo determinado definiendo un método `newUniqueId` en el modelo. Además, puede especificar qué columnas deben recibir UUID definiendo un método `uniqueIds` en el modelo:

```php
use Ramsey\Uuid\Uuid;

/**
 * Generate a new UUID for the model.
 */
public function newUniqueId(): string
{
    return (string) Uuid::uuid4();
}

/**
 * Obtener las columnas que deben recibir un identificador único
 *
 * @return array<int, string>
 */
public function uniqueIds(): array
{
    return ['id', 'discount_code'];
}
```

Si lo desea, puede optar por utilizar "ULID" en lugar de UUID. Los ULID son similares a los UUID; sin embargo, tienen solo 26 caracteres de longitud. Al igual que los UUID ordenados, los ULID se pueden ordenar lexicográficamente para una indexación eficiente en la base de datos. Para utilizar ULID, debe usar el trait `Illuminate\Database\Eloquent\Concerns\HasUlids` en el modelo. También debe asegurarse de que el modelo tenga una [columna de clave primaria equivalente a ULID](/docs/{{version}}/migrations#column-method-ulid):

```php
use Illuminate\Database\Eloquent\Concerns\HasUlids;
use Illuminate\Database\Eloquent\Model;

class Article extends Model
{
    use HasUlids;

    // ...
}

$article = Article::create(['title' => 'Traveling to Asia']);

$article->id; // "01gd4d3tgrrfqeda94gdbtdk5c"
```

<a name="timestamps"></a>
### Marcas de tiempo

De forma predeterminada, Eloquent espera que existan las columnas `created_at` y `updated_at` en la tabla de la base de datos correspondiente al modelo. Eloquent establecerá automáticamente los valores de estas columnas cuando los modelos se creen o actualicen. Si no desea que Eloquent administre estas columnas automáticamente, puede establecer `timestamps` en `false` en el atributo `Table` del modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(timestamps: false)]
class Flight extends Model
{
    // ...
}
```

Si solo necesita desactivar las marcas de tiempo, puede usar el atributo `WithoutTimestamps`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\WithoutTimestamps;
use Illuminate\Database\Eloquent\Model;

#[WithoutTimestamps]
class Flight extends Model
{
    // ...
}
```

Si necesita personalizar el formato de las marcas de tiempo del modelo, puede usar el argumento `dateFormat` en el atributo `Table`. Esto determina cómo se almacenan los atributos de fecha en la base de datos:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Model;

#[Table(dateFormat: 'U')]
class Flight extends Model
{
    // ...
}
```

Si solo necesita definir un formato de fecha, puede usar el atributo `DateFormat`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\DateFormat;
use Illuminate\Database\Eloquent\Model;

#[DateFormat('U')]
class Flight extends Model
{
    // ...
}
```

Si necesita personalizar los nombres de las columnas utilizadas para almacenar las marcas de tiempo, puede definir las constantes `CREATED_AT` y `UPDATED_AT` en el modelo:

```php
<?php

class Flight extends Model
{
    /**
     * The name of the "created at" column.
     *
     * @var string|null
     */
    public const CREATED_AT = 'creation_date';

    /**
     * The name of the "updated at" column.
     *
     * @var string|null
     */
    public const UPDATED_AT = 'updated_date';
}
```

Si desea realizar operaciones sobre un modelo sin que se modifique su marca de tiempo `updated_at`, puede operar sobre el modelo dentro de un closure proporcionado al método `withoutTimestamps`:

```php
Model::withoutTimestamps(fn () => $post->increment('reads'));
```

<a name="database-connections"></a>
### Conexiones a la base de datos

De forma predeterminada, todos los modelos de Eloquent usarán la conexión de base de datos predeterminada que esté configurada para la aplicación. Si desea especificar una conexión diferente que se debe usar al interactuar con un modelo en particular, puede usar el atributo `Connection`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Connection;
use Illuminate\Database\Eloquent\Model;

#[Connection('mysql')]
class Flight extends Model
{
    // ...
}
```

<a name="default-attribute-values"></a>
### Valores de atributos predeterminados

De forma predeterminada, una instancia de modelo recién creada no contendrá ningún valor de atributo. Si desea definir los valores predeterminados para algunos atributos del modelo, puede definir una propiedad `$attributes` en el modelo. Los valores de atributo colocados en el arreglo `$attributes` deben estar en su formato sin procesar y "almacenable", como si acabaran de leerse de la base de datos:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Flight extends Model
{
    /**
     * Los valores predeterminados del modelo para los atributos
     *
     * @var array<string, mixed>
     */
    protected $attributes = [
        'options' => '[]',
        'delayed' => false,
    ];
}
```

<a name="refreshing-attributes-after-writes"></a>
### Actualización de atributos después de escrituras

Si la base de datos contiene columnas generadas, puede configurar Eloquent para que actualice atributos específicos después de insertar o actualizar un modelo. Para hacerlo, defina el atributo `Refreshes` en el modelo:

```php
use Illuminate\Database\Eloquent\Attributes\Refreshes;

#[Refreshes('name')]
class User extends Model
{
    // ...
}
```

Puede especificar varios atributos como un arreglo:

```php
#[Refreshes(['name', 'slug'])]
```

Después de escribir el modelo, los atributos configurados se actualizarán desde la base de datos.

<a name="configuring-eloquent-strictness"></a>
### Configuración del rigor de Eloquent

Laravel ofrece varios métodos que permiten configurar el comportamiento y el "rigor" de Eloquent en diversas situaciones.

Primero, el método `preventLazyLoading` acepta un argumento booleano opcional que indica si se debe evitar la carga perezosa. Por ejemplo, es posible que desee desactivar la carga perezosa solo en entornos que no son de producción, para que el entorno de producción siga funcionando normalmente incluso si una relación con carga perezosa aparece accidentalmente en el código de producción. Por lo general, este método debe invocarse en el método `boot` del `AppServiceProvider` de la aplicación:

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Model::preventLazyLoading(! $this->app->isProduction());
}
```

Además, puede instruir a Laravel para que lance una excepción al intentar rellenar un atributo que no se puede rellenar invocando el método `preventSilentlyDiscardingAttributes`. Esto puede ayudar a evitar errores inesperados durante el desarrollo local al intentar establecer un atributo que no se ha agregado al arreglo `fillable` del modelo:

```php
Model::preventSilentlyDiscardingAttributes(! $this->app->isProduction());
```

<a name="retrieving-models"></a>
## Obtención de modelos

Una vez que haya creado un modelo y [su tabla de la base de datos asociada](/docs/{{version}}/migrations#generating-migrations), estará listo para comenzar a obtener datos de la base de datos. Puede pensar en cada modelo de Eloquent como un potente [generador de consultas](/docs/{{version}}/queries) que le permite consultar la tabla de la base de datos asociada al modelo de forma fluida. El método `all` del modelo obtendrá todos los registros de la tabla de la base de datos asociada al modelo:

```php
use App\Models\Flight;

foreach (Flight::all() as $flight) {
    echo $flight->name;
}
```

<a name="building-queries"></a>
#### Construcción de consultas

El método `all` de Eloquent devolverá todos los resultados de la tabla del modelo. Sin embargo, dado que cada modelo de Eloquent funciona como un [generador de consultas](/docs/{{version}}/queries), puede agregar restricciones adicionales a las consultas y luego invocar el método `get` para obtener los resultados:

```php
$flights = Flight::where('active', 1)
    ->orderBy('name')
    ->limit(10)
    ->get();
```

> [!NOTE]
> Dado que los modelos de Eloquent son generadores de consultas, debe revisar todos los métodos proporcionados por el [generador de consultas](/docs/{{version}}/queries) de Laravel. Puede usar cualquiera de estos métodos al escribir las consultas de Eloquent.

<a name="refreshing-models"></a>
#### Recarga de modelos

Si ya tiene una instancia de un modelo de Eloquent que se obtuvo de la base de datos, puede "actualizar" el modelo usando los métodos `fresh` y `refresh`. El método `fresh` volverá a obtener el modelo desde la base de datos. La instancia de modelo existente no se verá afectada:

```php
$flight = Flight::where('number', 'FR 900')->first();

$freshFlight = $flight->fresh();
```

El método `refresh` rehidratará el modelo existente con datos actualizados de la base de datos. Además, todas sus relaciones cargadas también se actualizarán:

```php
$flight = Flight::where('number', 'FR 900')->first();

$flight->number = 'FR 456';

$flight->refresh();

$flight->number; // "FR 900"
```

Si necesita actualizar un modelo y adquirir un bloqueo pesimista dentro de una transacción, puede usar el método `refreshForUpdate`. Este método recarga el modelo usando un bloqueo `FOR UPDATE`:

```php
DB::transaction(function () use ($flight) {
    $flight->refreshForUpdate();

    // Update the locked model...
});
```

<a name="collections"></a>
### Colecciones

Como hemos visto, los métodos de Eloquent como `all` y `get` obtienen varios registros de la base de datos. Sin embargo, estos métodos no devuelven un arreglo PHP simple. En su lugar, se devuelve una instancia de `Illuminate\Database\Eloquent\Collection`.

La clase `Collection` de Eloquent extiende la clase base `Illuminate\Support\Collection` de Laravel, que proporciona una [variedad de métodos útiles](/docs/{{version}}/collections#available-methods) para interactuar con colecciones de datos. Por ejemplo, el método `reject` se puede usar para eliminar modelos de una colección según los resultados de un closure invocado:

```php
$flights = Flight::where('destination', 'Paris')->get();

$flights = $flights->reject(function (Flight $flight) {
    return $flight->cancelled;
});
```

Además de los métodos proporcionados por la clase base de colecciones de Laravel, la clase de colección de Eloquent proporciona [algunos métodos adicionales](/docs/{{version}}/eloquent-collections#available-methods) que están diseñados específicamente para interactuar con colecciones de modelos de Eloquent.

Dado que todas las colecciones de Laravel implementan las interfaces iterables de PHP, puede recorrer las colecciones como si fueran un arreglo:

```php
foreach ($flights as $flight) {
    echo $flight->name;
}
```

<a name="chunking-results"></a>
### Procesamiento de resultados por lotes

La aplicación puede quedarse sin memoria si intenta cargar decenas de miles de registros de Eloquent mediante los métodos `all` o `get`. En lugar de usar estos métodos, se puede usar el método `chunk` para procesar grandes cantidades de modelos de forma más eficiente.

El método `chunk` obtendrá un subconjunto de modelos de Eloquent y los pasará a un closure para procesarlos. Dado que en cada momento solo se obtiene el lote actual de modelos de Eloquent, el método `chunk` consumirá mucha menos memoria al trabajar con una gran cantidad de modelos:

```php
use App\Models\Flight;
use Illuminate\Database\Eloquent\Collection;

Flight::chunk(200, function (Collection $flights) {
    foreach ($flights as $flight) {
        // ...
    }
});
```

El primer argumento pasado al método `chunk` es la cantidad de registros que desea recibir por "lote". El closure pasado como segundo argumento se invocará para cada lote obtenido de la base de datos. Se ejecutará una consulta a la base de datos para obtener cada lote de registros pasado al closure.

Si está filtrando los resultados del método `chunk` según una columna que también actualizará mientras recorre los resultados, debe usar el método `chunkById`. Usar el método `chunk` en estos escenarios podría conducir a resultados inesperados e inconsistentes. Internamente, el método `chunkById` siempre obtendrá modelos con una columna `id` mayor que el último modelo del lote anterior:

```php
Flight::where('departed', true)
    ->chunkById(200, function (Collection $flights) {
        $flights->each->update(['departed' => false]);
    }, column: 'id');
```

Dado que los métodos `chunkById` y `lazyById` agregan sus propias condiciones "where" a la consulta que se está ejecutando, normalmente debe [agrupar lógicamente](/docs/{{version}}/queries#logical-grouping) sus propias condiciones dentro de un closure:

```php
Flight::where(function ($query) {
    $query->where('delayed', true)->orWhere('cancelled', true);
})->chunkById(200, function (Collection $flights) {
    $flights->each->update([
        'departed' => false,
        'cancelled' => true
    ]);
}, column: 'id');
```

<a name="chunking-using-lazy-collections"></a>
### Procesamiento por lotes con colecciones perezosas

El método `lazy` funciona de forma similar al [método `chunk`](#chunking-results) en el sentido de que, entre bastidores, ejecuta la consulta por lotes. Sin embargo, en lugar de pasar cada lote directamente a una devolución de llamada tal cual, el método `lazy` devuelve una [LazyCollection](/docs/{{version}}/collections#lazy-collections) de modelos de Eloquent aplanada, que le permite interactuar con los resultados como un único flujo:

```php
use App\Models\Flight;

foreach (Flight::lazy() as $flight) {
    // ...
}
```

Si está filtrando los resultados del método `lazy` según una columna que también actualizará mientras recorre los resultados, debe usar el método `lazyById`. Internamente, el método `lazyById` siempre obtendrá modelos con una columna `id` mayor que el último modelo del lote anterior:

```php
Flight::where('departed', true)
    ->lazyById(200, column: 'id')
    ->each->update(['departed' => false]);
```

Puede filtrar los resultados según el orden descendente del `id` usando el método `lazyByIdDesc`.

<a name="cursors"></a>
### Cursores

De forma similar al método `lazy`, el método `cursor` se puede usar para reducir significativamente el consumo de memoria de la aplicación al recorrer decenas de miles de registros de modelos de Eloquent.

El método `cursor` ejecutará una sola consulta a la base de datos; sin embargo, los modelos individuales de Eloquent no se hidratarán hasta que realmente se recorran. Por lo tanto, en cualquier momento dado, solo se mantiene un modelo de Eloquent en memoria mientras se recorre el cursor.

> [!WARNING]
> Dado que el método `cursor` solo mantiene un único modelo de Eloquent en memoria a la vez, no puede cargar relaciones de forma anticipada. Si necesita cargar relaciones de forma anticipada, considere usar [el método `lazy`](#chunking-using-lazy-collections) en su lugar.

Internamente, el método `cursor` usa [generadores](https://www.php.net/manual/en/language.generators.overview.php) de PHP para implementar esta funcionalidad:

```php
use App\Models\Flight;

foreach (Flight::where('destination', 'Zurich')->cursor() as $flight) {
    // ...
}
```

El método `cursor` devuelve una instancia de `Illuminate\Support\LazyCollection`. Las [colecciones perezosas](/docs/{{version}}/collections#lazy-collections) le permiten usar muchos de los métodos de colección disponibles en las colecciones típicas de Laravel mientras solo carga un modelo en memoria a la vez:

```php
use App\Models\User;

$users = User::cursor()->filter(function (User $user) {
    return $user->id > 500;
});

foreach ($users as $user) {
    echo $user->id;
}
```

Aunque el método `cursor` usa mucha menos memoria que una consulta normal (al mantener solo un modelo de Eloquent en memoria a la vez), finalmente se quedará sin memoria. Esto se debe a [que el controlador PDO de PHP almacena internamente en caché todos los resultados sin procesar de la consulta en su búfer](https://www.php.net/manual/en/mysqlinfo.concepts.buffering.php). Si está trabajando con una cantidad muy grande de registros de Eloquent, considere usar [el método `lazy`](#chunking-using-lazy-collections) en su lugar.

<a name="advanced-subqueries"></a>
### Subconsultas avanzadas

<a name="subquery-selects"></a>
#### Selecciones de subconsultas

Eloquent también ofrece soporte avanzado para subconsultas, que le permite extraer información de tablas relacionadas en una sola consulta. Por ejemplo, imaginemos que tenemos una tabla de `destinations` de vuelos y una tabla de `flights` hacia destinos. La tabla `flights` contiene una columna `arrived_at` que indica cuándo llegó el vuelo al destino.

Usando la funcionalidad de subconsultas disponible en los métodos `select` y `addSelect` del generador de consultas, podemos seleccionar todos los `destinations` y el nombre del vuelo que llegó más recientemente a ese destino usando una sola consulta:

```php
use App\Models\Destination;
use App\Models\Flight;

return Destination::addSelect(['last_flight' => Flight::select('name')
    ->whereColumn('destination_id', 'destinations.id')
    ->orderByDesc('arrived_at')
    ->limit(1)
])->get();
```

<a name="subquery-ordering"></a>
#### Ordenamiento de subconsultas

Además, la función `orderBy` del generador de consultas admite subconsultas. Continuando con nuestro ejemplo de vuelos, podemos usar esta funcionalidad para ordenar todos los destinos según cuándo llegó el último vuelo a ese destino. Nuevamente, esto se puede hacer ejecutando una sola consulta a la base de datos:

```php
return Destination::orderByDesc(
    Flight::select('arrived_at')
        ->whereColumn('destination_id', 'destinations.id')
        ->orderByDesc('arrived_at')
        ->limit(1)
)->get();
```

<a name="retrieving-single-models"></a>
## Obtención de modelos individuales/Agregados

Además de obtener todos los registros que coinciden con una consulta determinada, también puede obtener registros individuales usando los métodos `find`, `first` o `firstWhere`. En lugar de devolver una colección de modelos, estos métodos devuelven una sola instancia de modelo:

```php
use App\Models\Flight;

// Retrieve a model by its primary key...
$flight = Flight::find(1);

// Retrieve the first model matching the query constraints...
$flight = Flight::where('active', 1)->first();

// Alternative to retrieving the first model matching the query constraints...
$flight = Flight::firstWhere('active', 1);
```

A veces es posible que desee realizar alguna otra acción si no se encuentran resultados. Los métodos `findOr` y `firstOr` devolverán una sola instancia de modelo o, si no se encuentran resultados, ejecutarán el closure proporcionado. El valor devuelto por el closure se considerará el resultado del método:

```php
$flight = Flight::findOr(1, function () {
    // ...
});

$flight = Flight::where('legs', '>', 3)->firstOr(function () {
    // ...
});
```

<a name="retrieving-single-column-values"></a>
#### Obtención de valores de una sola columna

Si no necesita un modelo completo, puede obtener el valor de una sola columna del primer modelo que coincida con la consulta usando el método `value`. Si no se encuentra ningún modelo coincidente, se devuelve `null`:

```php
$name = Flight::where('active', 1)->value('name');
```

El método `valueOrFail` se comporta como `value`; sin embargo, si no se encuentra ningún resultado, se lanzará una `Illuminate\Database\Eloquent\ModelNotFoundException`:

```php
$name = Flight::where('active', 1)->valueOrFail('name');
```

El método `soleValue` obtiene el valor de la columna solo si exactamente un modelo coincide con la consulta. Si no se encuentra ningún resultado, se lanzará una `Illuminate\Database\Eloquent\ModelNotFoundException`. Si más de un modelo coincide, se lanzará una `Illuminate\Database\MultipleRecordsFoundException`:

```php
$name = Flight::where('number', 'FR 900')->soleValue('name');
```

<a name="not-found-exceptions"></a>
#### Excepciones cuando no se encuentra

A veces es posible que desee lanzar una excepción si no se encuentra un modelo. Esto es particularmente útil en rutas o controladores. Los métodos `findOrFail` y `firstOrFail` obtendrán el primer resultado de la consulta; sin embargo, si no se encuentra ningún resultado, se lanzará una `Illuminate\Database\Eloquent\ModelNotFoundException`:

```php
$flight = Flight::findOrFail(1);

$flight = Flight::where('legs', '>', 3)->firstOrFail();
```

Si la `ModelNotFoundException` no se captura, se enviará automáticamente una respuesta HTTP 404 al cliente:

```php
use App\Models\Flight;

Route::get('/api/flights/{id}', function (string $id) {
    return Flight::findOrFail($id);
});
```

<a name="retrieving-or-creating-models"></a>
### Obtención o creación de modelos

El método `firstOrCreate` intentará localizar un registro de la base de datos usando los pares columna/valor proporcionados. Si el modelo no se puede encontrar en la base de datos, se insertará un registro con los atributos resultantes de fusionar el primer argumento de arreglo con el segundo argumento de arreglo opcional.

El método `firstOrNew`, al igual que `firstOrCreate`, intentará localizar un registro en la base de datos que coincida con los atributos proporcionados. Sin embargo, si no se encuentra un modelo, se devolverá una nueva instancia de modelo. Tenga en cuenta que el modelo devuelto por `firstOrNew` aún no se ha persistido en la base de datos. Deberá llamar manualmente al método `save` para persistirlo:

```php
use App\Models\Flight;

// Retrieve flight by name or create it if it doesn't exist...
$flight = Flight::firstOrCreate([
    'name' => 'London to Paris'
]);

// Retrieve flight by name or create it with the name, delayed, and arrival_time attributes...
$flight = Flight::firstOrCreate(
    ['name' => 'London to Paris'],
    ['delayed' => 1, 'arrival_time' => '11:30']
);

// Retrieve flight by name or instantiate a new Flight instance...
$flight = Flight::firstOrNew([
    'name' => 'London to Paris'
]);

// Retrieve flight by name or instantiate with the name, delayed, and arrival_time attributes...
$flight = Flight::firstOrNew(
    ['name' => 'Tokyo to Sydney'],
    ['delayed' => 1, 'arrival_time' => '11:30']
);
```

<a name="retrieving-aggregates"></a>
### Obtención de agregados

Al interactuar con modelos de Eloquent, también puede usar los métodos `count`, `sum`, `max` y otros [métodos agregados](/docs/{{version}}/queries#aggregates) proporcionados por el [generador de consultas](/docs/{{version}}/queries) de Laravel. Como podría esperar, estos métodos devuelven un valor escalar en lugar de una instancia de modelo de Eloquent:

```php
$count = Flight::where('active', 1)->count();

$max = Flight::where('active', 1)->max('price');
```

<a name="inserting-and-updating-models"></a>
## Inserción y actualización de modelos

<a name="inserts"></a>
### Inserciones

Por supuesto, al usar Eloquent, no solo necesitamos obtener modelos de la base de datos. También necesitamos insertar nuevos registros. Afortunadamente, Eloquent lo hace simple. Para insertar un nuevo registro en la base de datos, debe crear una nueva instancia de modelo y establecer atributos en el modelo. Luego, llame al método `save` en la instancia del modelo:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Flight;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class FlightController extends Controller
{
    /**
     * Almacenar un nuevo vuelo en la base de datos
     */
    public function store(Request $request): RedirectResponse
    {
        // Validate the request...

        $flight = new Flight;

        $flight->name = $request->name;

        $flight->save();

        return redirect('/flights');
    }
}
```

En este ejemplo, asignamos el campo `name` de la solicitud HTTP entrante al atributo `name` de la instancia del modelo `App\Models\Flight`. Cuando llamamos al método `save`, se insertará un registro en la base de datos. Las marcas de tiempo `created_at` y `updated_at` del modelo se establecerán automáticamente cuando se llame al método `save`, por lo que no es necesario establecerlas manualmente.

Si desea guardar el modelo dentro de una transacción de la base de datos, puede usar el método `saveOrFail`. Si se lanza una excepción durante el guardado, la transacción se revertirá automáticamente:

```php
$flight->saveOrFail();
```

Alternativamente, puede usar el método `create` para "guardar" un nuevo modelo con una sola instrucción PHP. La instancia del modelo insertado le será devuelta por el método `create`:

```php
use App\Models\Flight;

$flight = Flight::create([
    'name' => 'London to Paris',
]);
```

Sin embargo, antes de usar el método `create`, deberá especificar un atributo `Fillable` o `Guarded` en la clase del modelo. Estos atributos son necesarios porque, de forma predeterminada, todos los modelos de Eloquent están protegidos contra vulnerabilidades de asignación masiva. Para obtener más información sobre la asignación masiva, consulte la [documentación sobre asignación masiva](#mass-assignment).

<a name="updates"></a>
### Actualizaciones

El método `save` también se puede usar para actualizar modelos que ya existen en la base de datos. Para actualizar un modelo, debe obtenerlo y establecer los atributos que desea actualizar. Luego, debe llamar al método `save` del modelo. Nuevamente, la marca de tiempo `updated_at` se actualizará automáticamente, por lo que no es necesario establecer su valor manualmente:

```php
use App\Models\Flight;

$flight = Flight::find(1);

$flight->name = 'Paris to London';

$flight->save();
```

Si desea actualizar el modelo dentro de una transacción de la base de datos, puede usar el método `updateOrFail`. Si se lanza una excepción durante la actualización, la transacción se revertirá automáticamente:

```php
$flight->updateOrFail(['name' => 'Paris to London']);
```

Ocasionalmente, es posible que necesite actualizar un modelo existente o crear un nuevo modelo si no existe ninguno coincidente. Al igual que el método `firstOrCreate`, el método `updateOrCreate` persiste el modelo, por lo que no hay necesidad de llamar manualmente al método `save`.

En el ejemplo siguiente, si existe un vuelo con una ubicación de `departure` de `Oakland` y una ubicación de `destination` de `San Diego`, se actualizarán sus columnas `price` y `discounted`. Si tal vuelo no existe, se creará un nuevo vuelo que tendrá los atributos resultantes de fusionar el arreglo del primer argumento con el arreglo del segundo argumento:

```php
$flight = Flight::updateOrCreate(
    ['departure' => 'Oakland', 'destination' => 'San Diego'],
    ['price' => 99, 'discounted' => 1]
);
```

Al usar métodos como `firstOrCreate` o `updateOrCreate`, es posible que no sepa si se creó un nuevo modelo o se actualizó uno existente. La propiedad `wasRecentlyCreated` indica si el modelo se creó durante su ciclo de vida actual:

```php
$flight = Flight::updateOrCreate(
    // ...
);

if ($flight->wasRecentlyCreated) {
    // New flight record was inserted...
}
```

<a name="mass-updates"></a>
#### Actualizaciones masivas

Las actualizaciones también se pueden realizar sobre modelos que coinciden con una consulta determinada. En este ejemplo, todos los vuelos que están `active` y tienen un `destination` de `San Diego` se marcarán como retrasados:

```php
Flight::where('active', 1)
    ->where('destination', 'San Diego')
    ->update(['delayed' => 1]);
```

El método `update` espera un arreglo de pares columna y valor que representan las columnas que deben actualizarse. El método `update` devuelve la cantidad de filas afectadas.

> [!WARNING]
> Al emitir una actualización masiva mediante Eloquent, los eventos `saving`, `saved`, `updating` y `updated` del modelo no se enviarán para los modelos actualizados. Esto se debe a que los modelos nunca se obtienen realmente al emitir una actualización masiva.

<a name="examining-attribute-changes"></a>
#### Examen de cambios en atributos

Eloquent proporciona los métodos `isDirty`, `isClean` y `wasChanged` para examinar el estado interno del modelo y determinar cómo han cambiado sus atributos desde que el modelo se obtuvo originalmente.

El método `isDirty` determina si alguno de los atributos del modelo ha cambiado desde que se obtuvo el modelo. Puede pasar un nombre de atributo específico o un arreglo de atributos al método `isDirty` para determinar si alguno de los atributos está "dirty". El método `isClean` determinará si un atributo ha permanecido sin cambios desde que se obtuvo el modelo. Este método también acepta un argumento de atributo opcional:

```php
use App\Models\User;

$user = User::create([
    'first_name' => 'Taylor',
    'last_name' => 'Otwell',
    'title' => 'Developer',
]);

$user->title = 'Painter';

$user->isDirty(); // true
$user->isDirty('title'); // true
$user->isDirty('first_name'); // false
$user->isDirty(['first_name', 'title']); // true

$user->isClean(); // false
$user->isClean('title'); // false
$user->isClean('first_name'); // true
$user->isClean(['first_name', 'title']); // false

$user->save();

$user->isDirty(); // false
$user->isClean(); // true
```

El método `wasChanged` determina si algún atributo cambió cuando el modelo se guardó por última vez dentro del ciclo de solicitud actual. Si es necesario, puede pasar un nombre de atributo para ver si un atributo en particular cambió:

```php
$user = User::create([
    'first_name' => 'Taylor',
    'last_name' => 'Otwell',
    'title' => 'Developer',
]);

$user->title = 'Painter';

$user->save();

$user->wasChanged(); // true
$user->wasChanged('title'); // true
$user->wasChanged(['title', 'slug']); // true
$user->wasChanged('first_name'); // false
$user->wasChanged(['first_name', 'title']); // true
```

El método `getOriginal` devuelve un arreglo que contiene los atributos originales del modelo, independientemente de cualquier cambio en el modelo desde que se obtuvo. Si es necesario, puede pasar un nombre de atributo específico para obtener el valor original de un atributo en particular:

```php
$user = User::find(1);

$user->name; // John
$user->email; // john@example.com

$user->name = 'Jack';
$user->name; // Jack

$user->getOriginal('name'); // John
$user->getOriginal(); // Array de atributos originales
```

El método `getChanges` devuelve un arreglo que contiene los atributos que cambiaron cuando el modelo se guardó por última vez, mientras que el método `getPrevious` devuelve un arreglo que contiene los valores originales de los atributos antes de que el modelo se guardara por última vez:

```php
$user = User::find(1);

$user->name; // John
$user->email; // john@example.com

$user->update([
    'name' => 'Jack',
    'email' => 'jack@example.com',
]);

$user->getChanges();

/*
    [
        'name' => 'Jack',
        'email' => 'jack@example.com',
    ]
*/

$user->getPrevious();

/*
    [
        'name' => 'John',
        'email' => 'john@example.com',
    ]
*/
```

<a name="mass-assignment"></a>
### Asignación masiva

Puede usar el método `create` para "guardar" un nuevo modelo con una sola instrucción PHP. La instancia del modelo insertado le será devuelta por el método:

```php
use App\Models\Flight;

$flight = Flight::create([
    'name' => 'London to Paris',
]);
```

Sin embargo, antes de usar el método `create`, deberá especificar un atributo `Fillable` o `Guarded` en la clase del modelo. Estos atributos son necesarios porque, de forma predeterminada, todos los modelos de Eloquent están protegidos contra vulnerabilidades de asignación masiva.

Una vulnerabilidad de asignación masiva ocurre cuando un usuario pasa un campo inesperado en una solicitud HTTP y ese campo cambia una columna en la base de datos que usted no esperaba. Por ejemplo, un usuario malicioso podría enviar un parámetro `is_admin` a través de una solicitud HTTP, que luego se pasa al método `create` del modelo, lo que permite al usuario elevarse a administrador.

Por lo tanto, para comenzar, debe definir qué atributos del modelo desea hacer asignables masivamente. Puede hacerlo usando el atributo `Fillable` en el modelo. Por ejemplo, hagamos que el atributo `name` de nuestro modelo `Flight` sea asignable masivamente:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Fillable;
use Illuminate\Database\Eloquent\Model;

#[Fillable(['name'])]
class Flight extends Model
{
    // ...
}
```

Una vez que haya especificado qué atributos son asignables masivamente, puede usar el método `create` para insertar un nuevo registro en la base de datos. El método `create` devuelve la instancia del modelo recién creado:

```php
$flight = Flight::create(['name' => 'London to Paris']);
```

Si ya tiene una instancia de modelo, puede usar el método `fill` para rellenarla con un arreglo de atributos:

```php
$flight->fill(['name' => 'Amsterdam to Frankfurt']);
```

<a name="mass-assignment-json-columns"></a>
#### Asignación masiva y columnas JSON

Al asignar columnas JSON, cada clave asignable masivamente de la columna debe especificarse en el atributo `Fillable` del modelo. Por seguridad, Laravel no admite la actualización de atributos JSON anidados cuando se usa el atributo `Guarded`:

```php
use Illuminate\Database\Eloquent\Attributes\Fillable;

#[Fillable(['options->enabled'])]
class Flight extends Model
{
    // ...
}
```

<a name="allowing-mass-assignment"></a>
#### Permitir la asignación masiva

Si desea hacer que todos los atributos sean asignables masivamente, puede usar el atributo `Unguarded` en el modelo. Si elige desproteger el modelo, debe tener especial cuidado para crear siempre manualmente los arreglos pasados a los métodos `fill`, `create` y `update` de Eloquent:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Unguarded;
use Illuminate\Database\Eloquent\Model;

#[Unguarded]
class Flight extends Model
{
    // ...
}
```

<a name="mass-assignment-exceptions"></a>
#### Excepciones de asignación masiva

De forma predeterminada, los atributos que no están incluidos en el atributo `Fillable` se descartan silenciosamente al realizar operaciones de asignación masiva. En producción, este es el comportamiento esperado; sin embargo, durante el desarrollo local puede provocar confusión sobre por qué los cambios en el modelo no están surtiendo efecto.

Si lo desea, puede instruir a Laravel para que lance una excepción al intentar rellenar un atributo que no se puede rellenar invocando el método `preventSilentlyDiscardingAttributes`. Por lo general, este método debe invocarse en el método `boot` de la clase `AppServiceProvider` de la aplicación:

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Model::preventSilentlyDiscardingAttributes($this->app->isLocal());
}
```

<a name="upserts"></a>
### Upserts

El método `upsert` de Eloquent se puede usar para actualizar o crear registros en una sola operación atómica. El primer argumento del método consiste en los valores que se insertarán o actualizarán, mientras que el segundo argumento enumera las columnas que identifican de forma única los registros dentro de la tabla asociada. El tercer y último argumento del método es un arreglo de las columnas que deben actualizarse si ya existe un registro coincidente en la base de datos. El método `upsert` establecerá automáticamente las marcas de tiempo `created_at` y `updated_at` si las marcas de tiempo están habilitadas en el modelo:

```php
Flight::upsert([
    ['departure' => 'Oakland', 'destination' => 'San Diego', 'price' => 99],
    ['departure' => 'Chicago', 'destination' => 'New York', 'price' => 150]
], uniqueBy: ['departure', 'destination'], update: ['price']);
```

> [!WARNING]
> Todas las bases de datos excepto SQL Server requieren que las columnas del segundo argumento del método `upsert` tengan un índice "primary" o "unique". Además, los controladores de bases de datos MariaDB y MySQL ignoran el segundo argumento del método `upsert` y siempre usan los índices "primary" y "unique" de la tabla para detectar registros existentes.

<a name="deleting-models"></a>
## Eliminación de modelos

Para eliminar un modelo, puede llamar al método `delete` en la instancia del modelo:

```php
use App\Models\Flight;

$flight = Flight::find(1);

$flight->delete();
```

Si desea eliminar el modelo dentro de una transacción de la base de datos, puede usar el método `deleteOrFail`. Si se lanza una excepción durante la eliminación, la transacción se revertirá automáticamente:

```php
$flight->deleteOrFail();
```

<a name="deleting-an-existing-model-by-its-primary-key"></a>
#### Eliminación de un modelo existente por su clave primaria

En el ejemplo anterior, estamos obteniendo el modelo de la base de datos antes de llamar al método `delete`. Sin embargo, si conoce la clave primaria del modelo, puede eliminar el modelo sin obtenerlo explícitamente llamando al método `destroy`. Además de aceptar la clave primaria única, el método `destroy` aceptará varias claves primarias, un arreglo de claves primarias o una [colección](/docs/{{version}}/collections) de claves primarias:

```php
Flight::destroy(1);

Flight::destroy(1, 2, 3);

Flight::destroy([1, 2, 3]);

Flight::destroy(collect([1, 2, 3]));
```

Si está utilizando [modelos con eliminación lógica](#soft-deleting), puede eliminar permanentemente modelos mediante el método `forceDestroy`:

```php
Flight::forceDestroy(1);
```

> [!NOTE]
> El método `destroy` carga cada modelo individualmente y llama al método `delete` para que los eventos `deleting` y `deleted` se envíen correctamente para cada modelo.

<a name="deleting-models-using-queries"></a>
#### Eliminación de modelos mediante consultas

Por supuesto, puede construir una consulta de Eloquent para eliminar todos los modelos que coincidan con los criterios de la consulta. En este ejemplo, eliminaremos todos los vuelos marcados como inactivos. Al igual que con las actualizaciones masivas, las eliminaciones masivas no enviarán eventos del modelo para los modelos eliminados:

```php
$deleted = Flight::where('active', 0)->delete();
```

Para eliminar todos los modelos de una tabla, debe ejecutar una consulta sin agregar ninguna condición:

```php
$deleted = Flight::query()->delete();
```

> [!WARNING]
> Al ejecutar una instrucción de eliminación masiva mediante Eloquent, los eventos `deleting` y `deleted` del modelo no se enviarán para los modelos eliminados. Esto se debe a que los modelos nunca se obtienen realmente al ejecutar la instrucción de eliminación.

<a name="soft-deleting"></a>
### Eliminación lógica

Además de eliminar realmente registros de la base de datos, Eloquent también puede "eliminar lógicamente" modelos. Cuando los modelos se eliminan lógicamente, no se eliminan realmente de la base de datos. En su lugar, se establece un atributo `deleted_at` en el modelo que indica la fecha y hora en que el modelo fue "eliminado". Para habilitar las eliminaciones lógicas en un modelo, agregue el trait `Illuminate\Database\Eloquent\SoftDeletes` al modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\SoftDeletes;

class Flight extends Model
{
    use SoftDeletes;
}
```

> [!NOTE]
> El trait `SoftDeletes` convertirá automáticamente el atributo `deleted_at` a una instancia de `DateTime`/`Carbon` por usted.

También debe agregar la columna `deleted_at` a la tabla de la base de datos. El [constructor de esquemas](/docs/{{version}}/migrations) de Laravel contiene un método auxiliar para crear esta columna:

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('flights', function (Blueprint $table) {
    $table->softDeletes();
});

Schema::table('flights', function (Blueprint $table) {
    $table->dropSoftDeletes();
});
```

Ahora, cuando llame al método `delete` en el modelo, la columna `deleted_at` se establecerá en la fecha y hora actuales. Sin embargo, el registro del modelo en la base de datos permanecerá en la tabla. Al consultar un modelo que usa eliminaciones lógicas, los modelos eliminados lógicamente se excluirán automáticamente de todos los resultados de la consulta.

Para determinar si una instancia de modelo determinada ha sido eliminada lógicamente, puede usar el método `trashed`:

```php
if ($flight->trashed()) {
    // ...
}
```

<a name="restoring-soft-deleted-models"></a>
#### Restauración de modelos eliminados lógicamente

A veces es posible que desee "deseliminar" un modelo eliminado lógicamente. Para restaurar un modelo eliminado lógicamente, puede llamar al método `restore` en una instancia de modelo. El método `restore` establecerá la columna `deleted_at` del modelo en `null`:

```php
$flight->restore();
```

También puede usar el método `restore` en una consulta para restaurar varios modelos. Nuevamente, como ocurre con otras operaciones "masivas", esto no enviará ningún evento del modelo para los modelos restaurados:

```php
Flight::withTrashed()
    ->where('airline_id', 1)
    ->restore();
```

El método `restore` también se puede usar al construir consultas de [relación](/docs/{{version}}/eloquent-relationships):

```php
$flight->history()->restore();
```

<a name="permanently-deleting-models"></a>
#### Eliminación permanente de modelos

A veces es posible que necesite eliminar realmente un modelo de la base de datos. Puede usar el método `forceDelete` para eliminar permanentemente un modelo eliminado lógicamente de la tabla de la base de datos:

```php
$flight->forceDelete();
```

También puede usar el método `forceDelete` al construir consultas de relaciones de Eloquent:

```php
$flight->history()->forceDelete();
```

<a name="querying-soft-deleted-models"></a>
### Consulta de modelos eliminados lógicamente

<a name="including-soft-deleted-models"></a>
#### Inclusión de modelos eliminados lógicamente

Como se señaló anteriormente, los modelos eliminados lógicamente se excluirán automáticamente de los resultados de la consulta. Sin embargo, puede forzar que los modelos eliminados lógicamente se incluyan en los resultados de una consulta llamando al método `withTrashed` en la consulta:

```php
use App\Models\Flight;

$flights = Flight::withTrashed()
    ->where('account_id', 1)
    ->get();
```

El método `withTrashed` también se puede llamar al construir una consulta de [relación](/docs/{{version}}/eloquent-relationships):

```php
$flight->history()->withTrashed()->get();
```

<a name="retrieving-only-soft-deleted-models"></a>
#### Obtención solo de modelos eliminados lógicamente

El método `onlyTrashed` obtendrá **solo** modelos eliminados lógicamente:

```php
$flights = Flight::onlyTrashed()
    ->where('airline_id', 1)
    ->get();
```

<a name="pruning-models"></a>
## Poda de modelos

A veces es posible que desee eliminar periódicamente modelos que ya no se necesitan. Para lograrlo, puede agregar el trait `Illuminate\Database\Eloquent\Prunable` o `Illuminate\Database\Eloquent\MassPrunable` a los modelos que desea podar periódicamente. Después de agregar uno de los traits al modelo, implemente un método `prunable` que devuelve un generador de consultas de Eloquent que resuelve los modelos que ya no se necesitan:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Prunable;

class Flight extends Model
{
    use Prunable;

    /**
     * Get the prunable model query.
     */
    public function prunable(): Builder
    {
        return static::where('created_at', '<=', now()->minus(months: 1));
    }
}
```

Al marcar modelos como `Prunable`, también puede definir un método `pruning` en el modelo. Este método se llamará antes de que el modelo se elimine. Este método puede ser útil para eliminar cualquier recurso adicional asociado con el modelo, como archivos almacenados, antes de que el modelo se elimine permanentemente de la base de datos:

```php
/**
 * Prepare the model for pruning.
 */
protected function pruning(): void
{
    // ...
}
```

Después de configurar el modelo podable, debe programar el comando de Artisan `model:prune` en el archivo `routes/console.php` de la aplicación. Es libre de elegir el intervalo adecuado en el que debe ejecutarse este comando:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('model:prune')->daily();
```

Entre bastidores, el comando `model:prune` detectará automáticamente los modelos "podables" dentro del directorio `app/Models` de la aplicación. Si los modelos están en una ubicación diferente, puede usar la opción `--model` para especificar los nombres de las clases de modelo:

```php
Schedule::command('model:prune', [
    '--model' => [Address::class, Flight::class],
])->daily();
```

Si desea excluir ciertos modelos de la poda mientras poda todos los demás modelos detectados, puede usar la opción `--except`:

```php
Schedule::command('model:prune', [
    '--except' => [Address::class, Flight::class],
])->daily();
```

Puede probar la consulta `prunable` ejecutando el comando `model:prune` con la opción `--pretend`. Al simular, el comando `model:prune` simplemente informará cuántos registros se podarían si el comando realmente se ejecutara:

```shell
php artisan model:prune --pretend
```

> [!WARNING]
> Los modelos con eliminación lógica se eliminarán permanentemente (`forceDelete`) si coinciden con la consulta podable.

<a name="mass-pruning"></a>
#### Poda masiva

Cuando los modelos se marcan con el trait `Illuminate\Database\Eloquent\MassPrunable`, los modelos se eliminan de la base de datos usando consultas de eliminación masiva. Por lo tanto, el método `pruning` no se invocará, ni se enviarán los eventos `deleting` y `deleted` del modelo. Esto se debe a que los modelos nunca se obtienen realmente antes de la eliminación, lo que hace que el proceso de poda sea mucho más eficiente:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\MassPrunable;

class Flight extends Model
{
    use MassPrunable;

    /**
     * Get the prunable model query.
     */
    public function prunable(): Builder
    {
        return static::where('created_at', '<=', now()->minus(months: 1));
    }
}
```

<a name="replicating-models"></a>
## Replicación de modelos

Puede crear una copia sin guardar de una instancia de modelo existente usando el método `replicate`. Este método es particularmente útil cuando tiene instancias de modelo que comparten muchos de los mismos atributos:

```php
use App\Models\Address;

$shipping = Address::create([
    'type' => 'shipping',
    'line_1' => '123 Example Street',
    'city' => 'Victorville',
    'state' => 'CA',
    'postcode' => '90001',
]);

$billing = $shipping->replicate()->fill([
    'type' => 'billing'
]);

$billing->save();
```

Para excluir uno o más atributos de ser replicados al nuevo modelo, puede pasar un arreglo al método `replicate`:

```php
$flight = Flight::create([
    'destination' => 'LAX',
    'origin' => 'LHR',
    'last_flown' => '2020-03-04 11:00:00',
    'last_pilot_id' => 747,
]);

$flight = $flight->replicate([
    'last_flown',
    'last_pilot_id'
]);
```

<a name="query-scopes"></a>
## Ámbitos de consulta

<a name="global-scopes"></a>
### Ámbitos globales

Los ámbitos globales le permiten agregar restricciones a todas las consultas de un modelo determinado. La funcionalidad de [eliminación lógica](#soft-deleting) propia de Laravel utiliza ámbitos globales para obtener solo modelos "no eliminados" de la base de datos. Escribir sus propios ámbitos globales puede proporcionar una forma conveniente y sencilla de asegurarse de que cada consulta de un modelo determinado reciba ciertas restricciones.

<a name="generating-scopes"></a>
#### Generación de ámbitos

Para generar un nuevo ámbito global, puede invocar el comando de Artisan `make:scope`, que colocará el ámbito generado en el directorio `app/Models/Scopes` de la aplicación:

```shell
php artisan make:scope AncientScope
```

<a name="writing-global-scopes"></a>
#### Escritura de ámbitos globales

Escribir un ámbito global es simple. Primero, use el comando `make:scope` para generar una clase que implemente la interfaz `Illuminate\Database\Eloquent\Scope`. La interfaz `Scope` requiere que implemente un método: `apply`. El método `apply` puede agregar restricciones `where` u otros tipos de cláusulas a la consulta según sea necesario:

```php
<?php

namespace App\Models\Scopes;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Scope;

class AncientScope implements Scope
{
    /**
     * Apply the scope to a given Eloquent query builder.
     */
    public function apply(Builder $builder, Model $model): void
    {
        $builder->where('created_at', '<', now()->minus(years: 2000));
    }
}
```

> [!NOTE]
> Si el ámbito global está agregando columnas a la cláusula select de la consulta, debe usar el método `addSelect` en lugar de `select`. Esto evitará la sustitución involuntaria de la cláusula select existente de la consulta.

<a name="applying-global-scopes"></a>
#### Aplicación de ámbitos globales

Para asignar un ámbito global a un modelo, simplemente puede colocar el atributo `ScopedBy` en el modelo:

```php
<?php

namespace App\Models;

use App\Models\Scopes\AncientScope;
use Illuminate\Database\Eloquent\Attributes\ScopedBy;

#[ScopedBy([AncientScope::class])]
class User extends Model
{
    //
}
```

O bien, puede registrar manualmente el ámbito global reemplazando el método `booted` del modelo e invocando el método `addGlobalScope` del modelo. El método `addGlobalScope` acepta una instancia del ámbito como único argumento:

```php
<?php

namespace App\Models;

use App\Models\Scopes\AncientScope;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * El método "booted" del modelo
     */
    protected static function booted(): void
    {
        static::addGlobalScope(new AncientScope);
    }
}
```

Después de agregar el ámbito en el ejemplo anterior al modelo `App\Models\User`, una llamada al método `User::all()` ejecutará la siguiente consulta SQL:

```sql
select * from `users` where `created_at` < 0021-02-18 00:00:00
```

<a name="anonymous-global-scopes"></a>
#### Ámbitos globales anónimos

Eloquent también le permite definir ámbitos globales usando closures, lo que es particularmente útil para ámbitos simples que no justifican una clase separada por sí mismos. Al definir un ámbito global usando un closure, debe proporcionar un nombre de ámbito de su propia elección como primer argumento al método `addGlobalScope`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * El método "booted" del modelo
     */
    protected static function booted(): void
    {
        static::addGlobalScope('ancient', function (Builder $builder) {
            $builder->where('created_at', '<', now()->minus(years: 2000));
        });
    }
}
```

<a name="removing-global-scopes"></a>
#### Eliminación de ámbitos globales

Si desea eliminar un ámbito global para una consulta determinada, puede usar el método `withoutGlobalScope`. Este método acepta el nombre de la clase del ámbito global como único argumento:

```php
User::withoutGlobalScope(AncientScope::class)->get();
```

O bien, si definió el ámbito global usando un closure, debe pasar el nombre de cadena que asignó al ámbito global:

```php
User::withoutGlobalScope('ancient')->get();
```

Si desea eliminar varios o incluso todos los ámbitos globales de la consulta, puede usar los métodos `withoutGlobalScopes` y `withoutGlobalScopesExcept`:

```php
// Remove all of the global scopes...
User::withoutGlobalScopes()->get();

// Remove some of the global scopes...
User::withoutGlobalScopes([
    FirstScope::class, SecondScope::class
])->get();

// Remove all global scopes except the given ones...
User::withoutGlobalScopesExcept([
    SecondScope::class,
])->get();
```

<a name="local-scopes"></a>
### Ámbitos locales

Los ámbitos locales le permiten definir conjuntos comunes de restricciones de consulta que puede reutilizar fácilmente en toda la aplicación. Por ejemplo, es posible que necesite obtener con frecuencia todos los usuarios considerados "populares". Para definir un ámbito, agregue el atributo `Scope` a un método de Eloquent.

Los ámbitos siempre deben devolver la misma instancia del generador de consultas o `void`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Scope;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Limitar una consulta para incluir solo usuarios populares
     */
    #[Scope]
    protected function popular(Builder $query): void
    {
        $query->where('votes', '>', 100);
    }

    /**
     * Limitar una consulta para incluir solo usuarios activos
     */
    #[Scope]
    protected function active(Builder $query): void
    {
        $query->where('active', 1);
    }
}
```

<a name="utilizing-a-local-scope"></a>
#### Utilización de un ámbito local

Una vez definido el ámbito, puede llamar a los métodos de ámbito al consultar el modelo. Incluso puede encadenar llamadas a varios ámbitos:

```php
use App\Models\User;

$users = User::popular()->active()->orderBy('created_at')->get();
```

Combinar varios ámbitos de modelos de Eloquent mediante un operador de consulta `or` puede requerir el uso de closures para lograr la [agrupación lógica](/docs/{{version}}/queries#logical-grouping) correcta:

```php
$users = User::popular()->orWhere(function (Builder $query) {
    $query->active();
})->get();
```

Sin embargo, dado que esto puede resultar engorroso, Laravel proporciona un método "de orden superior" `orWhere` que le permite encadenar ámbitos de forma fluida sin usar closures:

```php
$users = User::popular()->orWhere->active()->get();
```

<a name="dynamic-scopes"></a>
#### Ámbitos dinámicos

A veces es posible que desee definir un ámbito que acepte parámetros. Para comenzar, simplemente agregue sus parámetros adicionales a la firma del método de ámbito. Los parámetros del ámbito deben definirse después del parámetro `$query`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Scope;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Limitar una consulta para incluir solo usuarios de un tipo dado
     */
    #[Scope]
    protected function ofType(Builder $query, string $type): void
    {
        $query->where('type', $type);
    }
}
```

Una vez que los argumentos esperados se hayan agregado a la firma del método de ámbito, puede pasar los argumentos al llamar al ámbito:

```php
$users = User::ofType('admin')->get();
```

Los métodos de ámbito con atributos deben ser `protected`. Al llamar a un ámbito con atributos desde dentro de la clase del modelo, llame al ámbito a través de una instancia del generador de consultas, como `static::query()->ofType('admin')`, para garantizar que la llamada se enrute a través del manejo de ámbitos de Eloquent.

<a name="pending-attributes"></a>
### Atributos pendientes

Si desea usar ámbitos para crear modelos que tengan los mismos atributos que los utilizados para restringir el ámbito, puede usar el método `withAttributes` al construir la consulta del ámbito:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Scope;
use Illuminate\Database\Eloquent\Builder;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    /**
     * Limitar la consulta para incluir solo borradores
     */
    #[Scope]
    protected function draft(Builder $query): void
    {
        $query->withAttributes([
            'hidden' => true,
        ]);
    }
}
```

El método `withAttributes` agregará condiciones `where` a la consulta usando los atributos proporcionados, y también agregará los atributos proporcionados a cualquier modelo creado mediante el ámbito:

```php
$draft = Post::draft()->create(['title' => 'In Progress']);

$draft->hidden; // true
```

Para instruir al método `withAttributes` para que no agregue condiciones `where` a la consulta, puede establecer el argumento `asConditions` en `false`:

```php
$query->withAttributes([
    'hidden' => true,
], asConditions: false);
```

<a name="after-query-callbacks"></a>
### Devoluciones de llamada después de la consulta

El método `afterQuery` le permite registrar un closure que se invocará con los resultados de la consulta después de que esta se haya ejecutado. Esto es particularmente útil dentro de [ámbitos locales](#local-scopes), ya que permite que el ámbito modifique los modelos que obtiene:

```php
#[Scope]
protected function matching(Builder $query, string $term): void
{
    // Agregar una propiedad de extracto de publicación de blog en cada Post de la colección resultante
    $query->whereFullText('body', $term)->afterQuery(function (Collection $posts) use ($term) {
        $posts->each(fn (Post $post) => $post->excerpt = Str::excerpt($post->body, $term));
    });
}
```

<a name="comparing-models"></a>
## Comparación de modelos

A veces es posible que necesite determinar si dos modelos son "el mismo" o no. Los métodos `is` e `isNot` se pueden usar para verificar rápidamente si dos modelos tienen la misma clave primaria, tabla y conexión a la base de datos o no:

```php
if ($post->is($anotherPost)) {
    // ...
}

if ($post->isNot($anotherPost)) {
    // ...
}
```

Los métodos `is` e `isNot` también están disponibles al usar las [relaciones](/docs/{{version}}/eloquent-relationships) `belongsTo`, `hasOne`, `morphTo` y `morphOne`. Este método es particularmente útil cuando desea comparar un modelo relacionado sin emitir una consulta para obtener ese modelo:

```php
if ($post->author()->is($user)) {
    // ...
}
```

<a name="events"></a>
## Eventos

> [!NOTE]
> ¿Desea difundir los eventos de Eloquent directamente a la aplicación del lado del cliente? Consulte la [difusión de eventos de modelo](/docs/{{version}}/broadcasting#model-broadcasting) de Laravel.

Los modelos de Eloquent envían varios eventos, lo que le permite conectarse a los siguientes momentos en el ciclo de vida de un modelo: `retrieved`, `creating`, `created`, `updating`, `updated`, `saving`, `saved`, `deleting`, `deleted`, `trashed`, `forceDeleting`, `forceDeleted`, `restoring`, `restored` y `replicating`.

El evento `retrieved` se enviará cuando un modelo existente se obtenga de la base de datos. Cuando un nuevo modelo se guarda por primera vez, se enviarán los eventos `creating` y `created`. Los eventos `updating` / `updated` se enviarán cuando un modelo existente se modifique y se llame al método `save`. Los eventos `saving` / `saved` se enviarán cuando un modelo se cree o actualice, incluso si los atributos del modelo no han cambiado. Los nombres de evento que terminan en `-ing` se envían antes de que cualquier cambio en el modelo se persista, mientras que los eventos que terminan en `-ed` se envían después de que los cambios en el modelo se persistan.

Para comenzar a escuchar eventos de modelo, defina una propiedad `$dispatchesEvents` en el modelo de Eloquent. Esta propiedad asigna varios puntos del ciclo de vida del modelo de Eloquent a sus propias [clases de evento](/docs/{{version}}/events). Cada clase de evento de modelo debe esperar recibir una instancia del modelo afectado a través de su constructor:

```php
<?php

namespace App\Models;

use App\Events\UserDeleted;
use App\Events\UserSaved;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * El mapa de eventos para el modelo
     *
     * @var array<string, string>
     */
    protected $dispatchesEvents = [
        'saved' => UserSaved::class,
        'deleted' => UserDeleted::class,
    ];
}
```

Después de definir y asignar los eventos de Eloquent, puede usar [escuchadores de eventos](/docs/{{version}}/events#defining-listeners) para manejar los eventos.

> [!WARNING]
> Al emitir una consulta de actualización o eliminación masiva mediante Eloquent, los eventos `saved`, `updated`, `deleting` y `deleted` del modelo no se enviarán para los modelos afectados. Esto se debe a que los modelos nunca se obtienen realmente al realizar actualizaciones o eliminaciones masivas.

<a name="events-using-closures"></a>
### Uso de closures

En lugar de usar clases de evento personalizadas, puede registrar closures que se ejecutan cuando se envían varios eventos de modelo. Por lo general, debe registrar estos closures en el método `booted` del modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * El método "booted" del modelo
     */
    protected static function booted(): void
    {
        static::created(function (User $user) {
            // ...
        });
    }
}
```

Si es necesario, puede utilizar [escuchadores de eventos anónimos encolables](/docs/{{version}}/events#queueable-anonymous-event-listeners) al registrar eventos de modelo. Esto instruirá a Laravel para que ejecute el escuchador de eventos del modelo en segundo plano usando la [cola](/docs/{{version}}/queues) de la aplicación:

```php
use function Illuminate\Events\queueable;

static::created(queueable(function (User $user) {
    // ...
}));
```

<a name="observers"></a>
### Observadores

<a name="defining-observers"></a>
#### Definición de observadores

Si está escuchando muchos eventos en un modelo determinado, puede usar observadores para agrupar todos los escuchadores en una sola clase. Las clases de observador tienen nombres de método que reflejan los eventos de Eloquent que desea escuchar. Cada uno de estos métodos recibe el modelo afectado como único argumento. El comando de Artisan `make:observer` es la forma más sencilla de crear una nueva clase de observador:

```shell
php artisan make:observer UserObserver --model=User
```

Este comando colocará el nuevo observador en el directorio `app/Observers`. Si este directorio no existe, Artisan lo creará por usted. El observador recién creado se parecerá a lo siguiente:

```php
<?php

namespace App\Observers;

use App\Models\User;

class UserObserver
{
    /**
     * Manejar el evento "created" de User
     */
    public function created(User $user): void
    {
        // ...
    }

    /**
     * Manejar el evento "updated" de User
     */
    public function updated(User $user): void
    {
        // ...
    }

    /**
     * Manejar el evento "deleted" de User
     */
    public function deleted(User $user): void
    {
        // ...
    }

    /**
     * Manejar el evento "restored" de User
     */
    public function restored(User $user): void
    {
        // ...
    }

    /**
     * Manejar el evento "forceDeleted" de User
     */
    public function forceDeleted(User $user): void
    {
        // ...
    }
}
```

Para registrar un observador, puede colocar el atributo `ObservedBy` en el modelo correspondiente:

```php
use App\Observers\UserObserver;
use Illuminate\Database\Eloquent\Attributes\ObservedBy;

#[ObservedBy([UserObserver::class])]
class User extends Authenticatable
{
    //
}
```

O bien, puede registrar manualmente un observador invocando el método `observe` en el modelo que desea observar. Puede registrar observadores en el método `boot` de la clase `AppServiceProvider` de la aplicación:

```php
use App\Models\User;
use App\Observers\UserObserver;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    User::observe(UserObserver::class);
}
```

> [!NOTE]
> Hay eventos adicionales que un observador puede escuchar, como `saving` y `retrieved`. Estos eventos se describen dentro de la documentación de [eventos](#events).

<a name="observers-and-database-transactions"></a>
#### Observadores y transacciones de la base de datos

Cuando los modelos se están creando dentro de una transacción de la base de datos, es posible que desee instruir a un observador para que ejecute sus controladores de eventos solo después de que la transacción de la base de datos se confirme. Puede lograrlo implementando la interfaz `ShouldHandleEventsAfterCommit` en el observador. Si no hay una transacción de la base de datos en curso, los controladores de eventos se ejecutarán inmediatamente:

```php
<?php

namespace App\Observers;

use App\Models\User;
use Illuminate\Contracts\Events\ShouldHandleEventsAfterCommit;

class UserObserver implements ShouldHandleEventsAfterCommit
{
    /**
     * Handle the User "created" event.
     */
    public function created(User $user): void
    {
        // ...
    }
}
```

<a name="muting-events"></a>
### Silenciar eventos

Ocasionalmente es posible que necesite "silenciar" temporalmente todos los eventos activados por un modelo. Puede lograrlo usando el método `withoutEvents`. El método `withoutEvents` acepta un closure como único argumento. Cualquier código ejecutado dentro de este closure no enviará eventos del modelo, y cualquier valor devuelto por el closure será devuelto por el método `withoutEvents`:

```php
use App\Models\User;

$user = User::withoutEvents(function () {
    User::findOrFail(1)->delete();

    return User::find(2);
});
```

<a name="saving-a-single-model-without-events"></a>
#### Guardar un solo modelo sin eventos

A veces es posible que desee "guardar" un modelo determinado sin enviar ningún evento. Puede lograrlo usando el método `saveQuietly`:

```php
$user = User::findOrFail(1);

$user->name = 'Victoria Faith';

$user->saveQuietly();
```

También puede "actualizar", "eliminar", "eliminar lógicamente", "restaurar" y "replicar" un modelo determinado sin enviar ningún evento:

```php
$user->deleteQuietly();
$user->forceDeleteQuietly();
$user->restoreQuietly();
```
