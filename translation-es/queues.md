# Colas

- [Introducción](#introduction)
    - [Conexiones versus colas](#connections-vs-queues)
    - [Notas sobre los controladores y requisitos previos](#driver-prerequisites)
- [Creación de trabajos](#creating-jobs)
    - [Generando clases de trabajo](#generating-job-classes)
    - [Estructura de clase](#class-structure)
    - [Trabajos únicos](#unique-jobs)
    - [Trabajos con debounce](#debounced-jobs)
    - [Trabajos cifrados](#encrypted-jobs)
- [Middleware de trabajo](#job-middleware)
    - [Limitación de tasa](#rate-limiting)
    - [Prevención de superposiciones de trabajos](#preventing-job-overlaps)
    - [Excepciones de limitación](#throttling-exceptions)
    - [Liberar trabajos](#releasing-jobs)
    - [Saltarse trabajos](#skipping-jobs)
- [Despacho de trabajos](#dispatching-jobs)
    - [Envío retrasado](#delayed-dispatching)
    - [Envío sincrónico](#synchronous-dispatching)
    - [Envío masivo](#bulk-dispatching)
    - [Preparación de trabajos antes del envío](#preparing-jobs-before-dispatch)
    - [Trabajos y transacciones de bases de datos](#jobs-and-database-transactions)
    - [Encadenamiento de trabajos](#job-chaining)
    - [Personalizando la cola y la conexión](#customizing-the-queue-and-connection)
    - [Especificación de valores máximos de intentos de trabajo/tiempo de espera](#max-job-attempts-and-timeout)
    - [SQS FIFO y colas justas](#sqs-fifo-and-fair-queues)
    - [Conmutación por error de cola](#queue-failover)
    - [Manejo de errores](#error-handling)
- [Procesamiento por lotes de trabajos](#job-batching)
    - [Definición de trabajos aptos para lotes](#defining-batchable-jobs)
    - [Envío de lotes](#dispatching-batches)
    - [Cadenas y lotes](#chains-and-batches)
    - [Agregar trabajos a lotes](#adding-jobs-to-batches)
    - [Inspeccionar lotes](#inspecting-batches)
    - [Cancelación de lotes](#cancelling-batches)
    - [Fallos de lotes](#batch-failures)
    - [Poda de lotes](#pruning-batches)
    - [Almacenamiento de lotes en DynamoDB](#storing-batches-in-dynamodb)
- [Cierre de colas (closures)](#queueing-closures)
- [Ejecución del trabajador de cola](#running-the-queue-worker)
    - [El comando `queue:work`](#the-queue-work-command)
    - [Prioridades de cola](#queue-priorities)
    - [Trabajadores de cola y despliegue](#queue-workers-and-deployment)
    - [Reacción a las señales del trabajador](#reacting-to-worker-signals)
    - [Vencimientos y tiempos de espera de trabajos](#job-expirations-and-timeouts)
    - [Pausa y reanudación de trabajadores de cola](#pausing-and-resuming-queue-workers)
- [Configuración del supervisor](#supervisor-configuration)
- [Trabajos fallidos](#dealing-with-failed-jobs)
    - [Limpieza después de trabajos fallidos](#cleaning-up-after-failed-jobs)
    - [Reintentar trabajos fallidos](#retrying-failed-jobs)
    - [Ignorar los modelos faltantes](#ignoring-missing-models)
    - [Poda de trabajos fallidos](#pruning-failed-jobs)
    - [Almacenamiento de trabajos fallidos en DynamoDB](#storing-failed-jobs-in-dynamodb)
    - [Deshabilitar el almacenamiento de trabajos fallidos](#disabling-failed-job-storage)
    - [Eventos de trabajo fallidos](#failed-job-events)
- [Borrar trabajos de colas](#clearing-jobs-from-queues)
- [Monitoreando sus colas](#monitoring-your-queues)
- [Pruebas](#testing)
    - [Fingir un subconjunto de trabajos](#faking-a-subset-of-jobs)
    - [Prueba de cadenas de trabajo](#testing-job-chains)
    - [Prueba de lotes de trabajo](#testing-job-batches)
    - [Prueba de interacciones entre trabajos y colas](#testing-job-queue-interactions)
- [Eventos de trabajo](#job-events)

<a name="introduction"></a>
## Introducción

Mientras crea su aplicación web, es posible que tenga algunas tareas, como analizar y almacenar un archivo CSV cargado, que demoren demasiado en realizarse durante una solicitud web típica. Afortunadamente, Laravel le permite crear fácilmente trabajos en cola que pueden procesarse en segundo plano. Al mover las tareas que requieren mucho tiempo a una cola, su aplicación puede responder a las solicitudes web con una velocidad increíble y brindar una mejor experiencia de usuario a sus clientes.

Las colas de Laravel proporcionan una API de colas unificada en una variedad de backends de colas diferentes, como [Amazon SQS](https://aws.amazon.com/sqs/), [Redis](https://redis.io) o incluso una base de datos relacional.

Las opciones de configuración de la cola de Laravel se almacenan en el archivo de configuración `config/queue.php` de su aplicación. En este archivo, encontrará configuraciones de conexión para cada uno de los controladores de cola que se incluyen con el framework, incluida la base de datos, los controladores [Amazon SQS](https://aws.amazon.com/sqs/), [Redis](https://redis.io) y [Beanstalkd](https://beanstalkd.github.io/), así como un controlador sincrónico que ejecutará trabajos inmediatamente (para usar durante el desarrollo o las pruebas). También se incluye un controlador de cola `null` que descarta los trabajos en cola.

> [!NOTE]
> Laravel Horizon es un hermoso panel y sistema de configuración para sus colas impulsadas por Redis. Consulte la [documentación de Horizon](/docs/{{version}}/horizon) completa para obtener más información.

<a name="connections-vs-queues"></a>
### Conexiones versus colas

Antes de comenzar con las colas de Laravel, es importante comprender la distinción entre "conexiones" y "colas". En su archivo de configuración `config/queue.php`, hay un arreglo de configuración `connections`. Esta opción define las conexiones a servicios de cola backend como Amazon SQS, Beanstalk o Redis. Sin embargo, cualquier conexión de cola determinada puede tener múltiples "colas" que pueden considerarse como diferentes pilas o montones de trabajos en cola.

Tenga en cuenta que cada ejemplo de configuración de conexión en el archivo de configuración `queue` contiene un atributo `queue`. Esta es la cola predeterminada a la que se enviarán los trabajos cuando se envíen a una conexión determinada. En otras palabras, si envía un trabajo sin definir explícitamente a qué cola debe enviarse, el trabajo se colocará en la cola definida en el atributo `queue` de la configuración de la conexión:

```php
use App\Jobs\ProcessPodcast;

// This job is sent to the default connection's default queue...
ProcessPodcast::dispatch();

// This job is sent to the default connection's "emails" queue...
ProcessPodcast::dispatch()->onQueue('emails');
```

Es posible que algunas aplicaciones no necesiten enviar trabajos a varias colas, sino que prefieran tener una cola sencilla. Sin embargo, enviar trabajos a varias colas puede ser especialmente útil para las aplicaciones que desean priorizar o segmentar el procesamiento de los trabajos, ya que el trabajador de cola de Laravel permite especificar qué colas debe procesar y en qué orden de prioridad. Por ejemplo, si envía trabajos a una cola `high`, puede ejecutar un trabajador que les dé mayor prioridad de procesamiento:

```shell
php artisan queue:work --queue=high,default
```

<a name="driver-prerequisites"></a>
### Notas sobre los controladores y requisitos previos

<a name="database"></a>
#### Base de datos

Para utilizar el controlador de cola `database`, necesitará una tabla de base de datos para contener los trabajos. Normalmente, esto se incluye en la [migración de base de datos](/docs/{{version}}/migrations) predeterminada `0001_01_01_000002_create_jobs_table.php` de Laravel; sin embargo, si su aplicación no contiene esta migración, puede usar el comando Artisan `make:queue-table` para crearla:

```shell
php artisan make:queue-table

php artisan migrate
```

<a name="redis"></a>
#### Redis

Para utilizar el controlador de cola `redis`, debe configurar una conexión de base de datos Redis en su archivo de configuración `config/database.php`.

Si varias instancias de su aplicación comparten un servidor Redis, cada instancia debe usar su propio [prefijo de clave](/docs/{{version}}/redis#key-prefixes) o su propia base de datos de Redis. De lo contrario, el trabajador de la cola de una instancia puede procesar trabajos enviados por otra instancia.

> [!WARNING]
> Las opciones de Redis `serializer` y `compression` no son compatibles con el controlador de cola `redis`.

<a name="redis-cluster"></a>
##### Clúster de Redis

Si su conexión de cola de Redis utiliza un [Clúster de Redis](https://redis.io/docs/latest/operate/rs/databases/durability-ha/clustering), los nombres de su cola deben contener una [etiqueta hash de clave](https://redis.io/docs/latest/develop/using-commands/keyspace/#hashtags). Esto es necesario para garantizar que todas las claves de Redis para una cola determinada se coloquen en la misma ranura hash:

```php
'redis' => [
    'driver' => 'redis',
    'connection' => env('REDIS_QUEUE_CONNECTION', 'default'),
    'queue' => env('REDIS_QUEUE', '{default}'),
    'retry_after' => env('REDIS_QUEUE_RETRY_AFTER', 90),
    'block_for' => null,
    'after_commit' => false,
],
```

<a name="blocking"></a>
##### Bloqueo

Cuando utilice la cola de Redis, puede utilizar la opción de configuración `block_for` para especificar cuánto tiempo debe esperar el controlador hasta que un trabajo esté disponible antes de recorrer el bucle de trabajo y volver a sondear la base de datos de Redis.

Ajustar este valor en función de la carga de la cola puede ser más eficiente que sondear continuamente la base de datos de Redis en busca de nuevos trabajos. Por ejemplo, puede establecer el valor en `5` para indicar que el controlador debe bloquearse durante cinco segundos mientras espera que un trabajo esté disponible:

```php
'redis' => [
    'driver' => 'redis',
    'connection' => env('REDIS_QUEUE_CONNECTION', 'default'),
    'queue' => env('REDIS_QUEUE', 'default'),
    'retry_after' => env('REDIS_QUEUE_RETRY_AFTER', 90),
    'block_for' => 5,
    'after_commit' => false,
],
```

> [!WARNING]
> Configurar `block_for` en `0` hará que los trabajadores de la cola se bloqueen indefinidamente hasta que haya un trabajo disponible. Esto también evitará que señales como `SIGTERM` se manejen hasta que se haya procesado el siguiente trabajo.

<a name="sqs-overflow-storage"></a>
#### Almacenamiento de desbordamiento SQS

Amazon SQS limita el tamaño máximo de una carga útil de mensajes en cola. Si necesita enviar trabajos con cargas útiles que puedan exceder este límite, puede configurar Laravel para almacenar cargas útiles SQS de gran tamaño en un almacén de caché y, en su lugar, enviar un puntero a través de SQS. Para habilitar esta característica, agregue una matriz `overflow` a su configuración de conexión de cola SQS:

```php
'sqs' => [
    'driver' => 'sqs',
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'prefix' => env('SQS_PREFIX', 'https://sqs.us-east-1.amazonaws.com/your-account-id'),
    'queue' => env('SQS_QUEUE', 'default'),
    'suffix' => env('SQS_SUFFIX'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'after_commit' => false,
    'overflow' => [
        'enabled' => env('SQS_OVERFLOW_ENABLED', false),
        'store' => env('SQS_OVERFLOW_STORE'),
        'always' => false,
        'delete_after_processing' => true,
        'flush_on_clear' => env('SQS_OVERFLOW_FLUSH_ON_CLEAR', false),
    ],
],
```

Cuando se habilita el almacenamiento de desbordamiento, Laravel guardará en el almacén de caché configurado las cargas útiles de al menos 1 MB. Si la opción `always` es `true`, todas las cargas útiles de SQS se guardarán en la caché, sea cual sea su tamaño. Como los trabajos en cola deberán recuperar sus cargas útiles del almacén de caché al procesarse, debe elegir uno que pueda conservarlas hasta que los trabajadores las procesen. De forma predeterminada, las cargas útiles almacenadas se eliminan cuando los trabajos correspondientes se han procesado correctamente y se han eliminado de SQS.

Si la opción `flush_on_clear` es `true`, el almacén de caché de desbordamiento configurado se vaciará cuando el comando `queue:clear` borre la cola SQS. Dado que vaciar un almacén de caché puede eliminar todos los elementos de ese almacén, debe configurar el almacenamiento de desbordamiento de SQS para utilizar un almacén de caché dedicado al habilitar esta opción.

<a name="other-driver-prerequisites"></a>
#### Otros requisitos previos de los controladores

Se necesitan las siguientes dependencias para los controladores de cola enumerados. Estas dependencias se pueden instalar a través del administrador de paquetes de Composer:

<div class="content-list" markdown="1">

- Amazon SQS: `aws/aws-sdk-php ~3.0`
- Beanstalkd: `pda/pheanstalk ^7.0|^8.0`
- Redis: `predis/predis ~3.0` o extensión PHP phpredis
- [MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/queues/): `mongodb/laravel-mongodb`

</div>

<a name="creating-jobs"></a>
## Creación de trabajos

<a name="generating-job-classes"></a>
### Generando clases de trabajo

De forma predeterminada, todos los trabajos en cola para su aplicación se almacenan en el directorio `app/Jobs`. Si el directorio `app/Jobs` no existe, se creará cuando ejecute el comando `make:job` Artisan:

```shell
php artisan make:job ProcessPodcast
```

La clase generada implementará la interfaz `Illuminate\Contracts\Queue\ShouldQueue`, indicando a Laravel que el trabajo debe colocarse en la cola para ejecutarse de forma asincrónica.

> [!NOTE]
> Los stubs de trabajos se pueden personalizar usando [publicación de stubs](/docs/{{version}}/artisan#stub-customization).

<a name="class-structure"></a>
### Estructura de clase

Las clases de trabajo son muy simples y normalmente contienen solo un método `handle` que se invoca cuando la cola procesa el trabajo. Para comenzar, echemos un vistazo a una clase de trabajo de ejemplo. En este ejemplo, supondremos que administramos un servicio de publicación de podcasts y necesitamos procesar los archivos de podcast cargados antes de publicarlos:

```php
<?php

namespace App\Jobs;

use App\Models\Podcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Crear una nueva instancia de trabajo
     */
    public function __construct(
        public Podcast $podcast,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(AudioProcessor $processor): void
    {
        // Procesar el podcast subido
    }
}
```

En este ejemplo, tenga en cuenta que pudimos pasar un [modelo de Eloquent](/docs/{{version}}/eloquent) directamente al constructor del trabajo en cola. Debido al trait `Queueable` que utiliza el trabajo, los modelos de Eloquent y sus relaciones cargadas se serializarán y deserializarán correctamente cuando se procese el trabajo.

Si el constructor de su trabajo en cola acepta un modelo Eloquent, solo se serializará en la cola el identificador del modelo. Cuando se procese el trabajo, el sistema de colas recuperará automáticamente de la base de datos la instancia completa del modelo y sus relaciones cargadas. Este enfoque de serialización permite enviar cargas útiles mucho más pequeñas al controlador de cola.

<a name="handle-method-dependency-injection"></a>
#### Inyección de dependencia del método `handle`

El método `handle` se invoca cuando la cola procesa el trabajo. Tenga en cuenta que podemos declarar los tipos de las dependencias en el método `handle` del trabajo. El [contenedor de servicios](/docs/{{version}}/container) de Laravel inyecta automáticamente estas dependencias.

Si desea tener control total sobre cómo el contenedor inyecta dependencias en el método `handle`, puede utilizar el método `bindMethod` del contenedor. El método `bindMethod` acepta una devolución de llamada que recibe el trabajo y el contenedor. Dentro de la devolución de llamada, puede invocar el método `handle` como desee. Normalmente, debe llamar a este método desde el método `boot` de su `App\Providers\AppServiceProvider` [proveedor de servicios](/docs/{{version}}/providers):

```php
use App\Jobs\ProcessPodcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Foundation\Application;

$this->app->bindMethod([ProcessPodcast::class, 'handle'], function (ProcessPodcast $job, Application $app) {
    return $job->handle($app->make(AudioProcessor::class));
});
```

> [!WARNING]
> Los datos binarios, como el contenido sin procesar de una imagen, deben codificarse con la función `base64_encode` antes de pasarlos a un trabajo en cola. De lo contrario, es posible que el trabajo no se serialice correctamente en JSON al colocarlo en la cola.

<a name="handling-relationships"></a>
#### Relaciones en cola

Debido a que todas las relaciones del modelo Eloquent cargadas también se serializan cuando un trabajo está en cola, la cadena del trabajo serializado a veces puede volverse bastante grande. Además, cuando se deserializa un trabajo y se vuelven a recuperar las relaciones del modelo de la base de datos, se recuperarán en su totalidad. Cualquier restricción de relación anterior que se haya aplicado antes de que se serializara el modelo durante el proceso de puesta en cola del trabajo no se aplicará cuando se deserialice el trabajo. Por lo tanto, si desea trabajar con un subconjunto de una relación determinada, debe volver a restringir esa relación dentro de su trabajo en cola.

O, para evitar que las relaciones se serialicen, puede llamar al método `withoutRelations` en el modelo al establecer un valor de propiedad. Este método devolverá una instancia del modelo sin sus relaciones cargadas:

```php
/**
 * Create a new job instance.
 */
public function __construct(
    Podcast $podcast,
) {
    $this->podcast = $podcast->withoutRelations();
}
```

Si solo necesita eliminar relaciones específicas y conservar el resto, puede utilizar el método `withoutRelation`:

```php
$this->podcast = $podcast->withoutRelation('comments');
```

Si está utilizando [Promoción de propiedad del constructor PHP](https://www.php.net/manual/en/language.oop5.decon.php#language.oop5.decon.constructor.promotion) y desea indicar que un modelo Eloquent no debe tener sus relaciones serializadas, puede utilizar el atributo `WithoutRelations`:

```php
use Illuminate\Queue\Attributes\WithoutRelations;

/**
 * Crear una nueva instancia de trabajo
 */
public function __construct(
    #[WithoutRelations]
    public Podcast $podcast,
) {}
```

Para mayor comodidad, si desea serializar todos los modelos sin relaciones, puede aplicar el atributo `WithoutRelations` a toda la clase en lugar de aplicar el atributo a cada modelo:

```php
<?php

namespace App\Jobs;

use App\Models\DistributionPlatform;
use App\Models\Podcast;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\WithoutRelations;

#[WithoutRelations]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Crear una nueva instancia de trabajo
     */
    public function __construct(
        public Podcast $podcast,
        public DistributionPlatform $platform,
    ) {}
}
```

Si un trabajo recibe una colección o matriz de modelos Eloquent en lugar de un solo modelo, las relaciones de los modelos dentro de esa colección no se restaurarán cuando el trabajo se deserialice y ejecute. Esto es para evitar el uso excesivo de recursos en trabajos que tratan con una gran cantidad de modelos.

<a name="unique-jobs"></a>
### Trabajos únicos

> [!WARNING]
> Los trabajos únicos requieren un controlador de caché que admita [bloqueos](/docs/{{version}}/cache#atomic-locks). Actualmente, los controladores de caché `memcached`, `redis`, `dynamodb`, `database`, `file` y `array` admiten bloqueos atómicos.

> [!WARNING]
> Las restricciones de trabajos únicos no se aplican a los trabajos dentro de lotes.

A veces, es posible que desee asegurarse de que solo haya una instancia de un trabajo específico en la cola en cualquier momento. Puede hacerlo implementando la interfaz `ShouldBeUnique` en su clase de trabajo. Esta interfaz no requiere que usted defina ningún método adicional en su clase:

```php
<?php

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUnique;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    // ...
}
```

En el ejemplo anterior, el trabajo `UpdateSearchIndex` es único. Por lo tanto, el trabajo no se enviará si ya hay otra instancia del trabajo en la cola y no ha terminado de procesarse.

En ciertos casos, es posible que desee definir una "clave" específica que haga que el trabajo sea único o puede que desee especificar un tiempo de espera más allá del cual el trabajo ya no seguirá siendo único. Para lograr esto, puede usar el atributo `UniqueFor` y definir un método `uniqueId` en su clase de trabajo:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Queue\Attributes\UniqueFor;

#[UniqueFor(3600)]
class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    /**
     * La instancia del producto
     *
     * @var \App\Models\Product
     */
    public $product;

    /**
     * Obtener el ID único para el trabajo
     */
    public function uniqueId(): string
    {
        return $this->product->id;
    }
}
```
En el ejemplo anterior, el trabajo `UpdateSearchIndex` es único mediante un ID de producto. Por lo tanto, cualquier envío nuevo del trabajo con el mismo ID de producto se ignorará hasta que el trabajo existente haya completado su procesamiento. Además, si el trabajo existente no se procesa dentro de una hora, se liberará el bloqueo único y se podrá enviar a la cola otro trabajo con la misma clave única.

> [!WARNING]
> Si su aplicación envía trabajos desde múltiples servidores web o contenedores, debe asegurarse de que todos sus servidores se comuniquen con el mismo servidor de caché central para que Laravel pueda determinar con precisión si un trabajo es único.

<a name="keeping-jobs-unique-until-processing-begins"></a>
#### Mantener los trabajos únicos hasta que comience el procesamiento

De forma predeterminada, los trabajos únicos se "desbloquean" después de que un trabajo completa su procesamiento o falla en todos sus reintentos. Sin embargo, puede haber situaciones en las que desee que su trabajo se desbloquee inmediatamente antes de procesarlo. Para lograr esto, su trabajo debe implementar el contrato `ShouldBeUniqueUntilProcessing` en lugar del contrato `ShouldBeUnique`:

```php
<?php

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Contracts\Queue\ShouldBeUniqueUntilProcessing;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUniqueUntilProcessing
{
    // ...
}
```

<a name="unique-job-locks"></a>
#### Bloqueos de trabajo únicos

Detrás de escena, cuando se envía un trabajo `ShouldBeUnique`, Laravel intenta adquirir un [bloqueo](/docs/{{version}}/cache#atomic-locks) con la clave `uniqueId`. Si el bloqueo ya está retenido, el trabajo no se envía. Este bloqueo se libera cuando el trabajo completa el procesamiento o falla en todos sus reintentos. De forma predeterminada, Laravel utilizará el controlador de caché predeterminado para obtener este bloqueo. Sin embargo, si desea utilizar otro controlador para adquirir el bloqueo, puede definir un método `uniqueVia` que devuelva el controlador de caché que se debe utilizar:

```php
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

class UpdateSearchIndex implements ShouldQueue, ShouldBeUnique
{
    // ...

    /**
     * Obtener el controlador de caché para el bloqueo único del trabajo
     */
    public function uniqueVia(): Repository
    {
        return Cache::driver('redis');
    }
}
```

> [!NOTE]
> Si solo necesita limitar el procesamiento simultáneo de un trabajo, utilice el middleware de trabajo [Sin superposición](/docs/{{version}}/queues#preventing-job-overlaps).

<a name="debounced-jobs"></a>
### Trabajos con debounce

A veces, es posible que desee asegurarse de que cuando el mismo trabajo se envíe muchas veces en un período corto, solo se ejecute el último envío. Puede hacerlo agregando el atributo `DebounceFor` a su trabajo:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\DebounceFor;

#[DebounceFor(30)]
class UpdateSearchIndex implements ShouldQueue
{
    use Queueable;

    /**
     * Crear una nueva instancia de trabajo
     */
    public function __construct(public int $productId)
    {
    }

    /**
     * Obtener el ID de debounce para el trabajo
     */
    public function debounceId(): string
    {
        return (string) $this->productId;
    }
}
```

En el ejemplo anterior, enviar repetidamente `UpdateSearchIndex` para el mismo producto dentro de `30` segundos aplicará debounce al trabajo para que solo se ejecute el último envío.

Si desea limitar el tiempo que se puede aplazar un trabajo reenviado con frecuencia, puede proporcionar el argumento `maxWait` al atributo `DebounceFor`:

```php
#[DebounceFor(30, maxWait: 120)]
class UpdateSearchIndex implements ShouldQueue
{
    use Queueable;

    // ...
}
```

Puede personalizar el almacén de caché utilizado para el seguimiento antirrebote definiendo un método `debounceVia` en su trabajo:

```php
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

public function debounceVia(): Repository
{
    return Cache::driver('redis');
}
```

Si un trabajo con debounce es sustituido por un envío más reciente, Laravel despachará el evento `Illuminate\Queue\Events\JobDebounced` y eliminará de la cola el trabajo sustituido.

> [!WARNING]
> Los trabajos con debounce y los trabajos únicos son incompatibles entre sí. Un trabajo que usa el atributo `DebounceFor` no debe implementar `ShouldBeUnique`.

> [!WARNING]
> Si su aplicación envía trabajos antirrebote desde varios servidores web o contenedores, debe asegurarse de que todos sus servidores se comuniquen con el mismo servidor de caché central.

<a name="encrypted-jobs"></a>
### Trabajos cifrados

Laravel le permite garantizar la privacidad e integridad de los datos de un trabajo a través de [cifrado](/docs/{{version}}/encryption). Para comenzar, simplemente agregue la interfaz `ShouldBeEncrypted` a la clase de trabajo. Una vez que esta interfaz se haya agregado a la clase, Laravel cifrará automáticamente su trabajo antes de enviarlo a una cola:

```php
<?php

use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;

class UpdateSearchIndex implements ShouldQueue, ShouldBeEncrypted
{
    // ...
}
```

<a name="job-middleware"></a>
## Middleware de trabajo

El middleware de trabajos le permite envolver la ejecución de trabajos en cola con lógica personalizada, reduciendo el texto repetitivo en los trabajos mismos. Por ejemplo, considere el siguiente método `handle` que aprovecha las funciones de limitación de velocidad de Redis de Laravel para permitir que solo se procese un trabajo cada cinco segundos:

```php
use Illuminate\Support\Facades\Redis;

/**
 * Execute the job.
 */
public function handle(): void
{
    Redis::throttle('key')->block(0)->allow(1)->every(5)->then(function () {
        info('Lock obtained...');

        // Handle job...
    }, function () {
        // Could not obtain lock...

        return $this->release(5);
    });
}
```

Si bien este código es válido, la implementación del método `handle` se vuelve confusa ya que está recargada de lógica de limitación de velocidad de Redis. Además, esta lógica de limitación de velocidad se debe duplicar para cualquier otro trabajo al que queramos limitar la velocidad. En lugar de limitar la velocidad en el método handle, podríamos definir un middleware de trabajo que maneje la limitación de la velocidad:

```php
<?php

namespace App\Jobs\Middleware;

use Closure;
use Illuminate\Support\Facades\Redis;

class RateLimited
{
    /**
     * Procesar el trabajo en cola
     *
     * @param  \Closure(object): void  $next
     */
    public function handle(object $job, Closure $next): void
    {
        Redis::throttle('key')
            ->block(0)->allow(1)->every(5)
            ->then(function () use ($job, $next) {
                // Lock obtained...

                $next($job);
            }, function () use ($job) {
                // Could not obtain lock...

                $job->release(5);
            });
    }
}
```

Como puede ver, al igual que [middleware de ruta](/docs/{{version}}/middleware), el middleware del trabajo recibe el trabajo que se está procesando y una devolución de llamada que debe invocarse para continuar procesando el trabajo.

Puede generar una nueva clase de middleware de trabajo utilizando el comando Artisan `make:job-middleware`. Después de crear el middleware de trabajo, se puede adjuntar un middleware de trabajo a un trabajo devolviéndolo desde el método `middleware` del trabajo. Este método no existe en trabajos estructurados por el comando Artisan `make:job`, por lo que deberá agregarlo manualmente a su clase de trabajo:

```php
use App\Jobs\Middleware\RateLimited;

/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new RateLimited];
}
```

> [!NOTE]
> El middleware de trabajo también se puede asignar a [escuchadores de eventos en cola](/docs/{{version}}/events#queued-event-listeners), [correos electrónicos](/docs/{{version}}/mail#queueing-mail) y [notificaciones](/docs/{{version}}/notifications#queueing-notifications).

<a name="rate-limiting"></a>
### Limitación de tasa

Aunque acabamos de mostrar cómo escribir su propio middleware de trabajo para limitar la tasa, Laravel incluye un middleware de limitación de tasa que puede usar para limitar los trabajos. Al igual que los [limitadores de tasa de rutas](/docs/{{version}}/routing#defining-rate-limiters), los limitadores de tasa de trabajos se definen mediante el método `for` de la fachada `RateLimiter`.

Por ejemplo, es posible que desee permitir a los usuarios hacer una copia de seguridad de sus datos una vez por hora sin imponer dicho límite a los clientes premium. Para lograr esto, puede definir un `RateLimiter` en el método `boot` de su `AppServiceProvider`:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    RateLimiter::for('backups', function (object $job) {
        return $job->user->vipCustomer()
            ? Limit::none()
            : Limit::perHour(1)->by($job->user->id);
    });
}
```

En el ejemplo anterior, definimos un límite de tarifa por hora; sin embargo, puede definir fácilmente un límite de tarifa basado en minutos utilizando el método `perMinute`. Además, puede pasar cualquier valor que desee al método `by` del límite de tasa; sin embargo, este valor se utiliza con mayor frecuencia para segmentar los límites de tarifas por cliente:

```php
return Limit::perMinute(50)->by($job->user->id);
```

Una vez definido el límite de tasa, puede adjuntar el limitador de tasa a su trabajo mediante el middleware `Illuminate\Queue\Middleware\RateLimited`. Cada vez que el trabajo supere el límite, este middleware lo liberará de nuevo en la cola con el retraso adecuado según la duración del límite de tasa:

```php
use Illuminate\Queue\Middleware\RateLimited;

/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new RateLimited('backups')];
}
```

Liberar de nuevo a la cola un trabajo limitado por velocidad seguirá incrementando el número total de `attempts` del trabajo. Es posible que desee ajustar sus atributos `Tries` y `MaxExceptions` en su clase de trabajo en consecuencia. O tal vez desee utilizar [método retryUntil](#time-based-attempts) para definir la cantidad de tiempo hasta que ya no se deba intentar el trabajo.

Usando el método `releaseAfter`, también puede especificar la cantidad de segundos que deben transcurrir antes de que se intente nuevamente el trabajo liberado:

```php
/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new RateLimited('backups'))->releaseAfter(60)];
}
```

Si no desea volver a intentar un trabajo cuando alcance el límite de tasa, puede usar el método `dontRelease`:

```php
/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new RateLimited('backups'))->dontRelease()];
}
```

<a name="rate-limiting-with-redis"></a>
#### Limitación de velocidad con Redis

Si está utilizando Redis, puede utilizar el middleware `Illuminate\Queue\Middleware\RateLimitedWithRedis`, que está optimizado para Redis y es más eficiente que el middleware básico que limita la velocidad:

```php
use Illuminate\Queue\Middleware\RateLimitedWithRedis;

public function middleware(): array
{
    return [new RateLimitedWithRedis('backups')];
}
```

El método `connection` se puede utilizar para especificar qué conexión de Redis debe utilizar el middleware:

```php
return [(new RateLimitedWithRedis('backups'))->connection('limiter')];
```

<a name="preventing-job-overlaps"></a>
### Prevención de superposiciones de trabajos

Laravel incluye un middleware `Illuminate\Queue\Middleware\WithoutOverlapping` que le permite evitar superposiciones de trabajos en función de una clave arbitraria. Esto puede resultar útil cuando un trabajo en cola modifica un recurso que solo debe ser modificado por un trabajo a la vez.

Por ejemplo, imaginemos que tiene un trabajo en cola que actualiza el puntaje crediticio de un usuario y desea evitar que el trabajo de actualización del puntaje crediticio se superponga para el mismo ID de usuario. Para lograr esto, puede devolver el middleware `WithoutOverlapping` del método `middleware` de su trabajo:

```php
use Illuminate\Queue\Middleware\WithoutOverlapping;

/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new WithoutOverlapping($this->user->id)];
}
```

Liberar un trabajo superpuesto nuevamente a la cola seguirá incrementando el número total de intentos del trabajo. Es posible que desee ajustar sus atributos `Tries` y `MaxExceptions` en su clase de trabajo en consecuencia. Por ejemplo, dejar `Tries` en 1 como está de forma predeterminada evitaría que se vuelva a intentar cualquier trabajo superpuesto más adelante.

Cualquier trabajo superpuesto del mismo tipo se devolverá a la cola. También puede especificar la cantidad de segundos que deben transcurrir antes de que se intente nuevamente el trabajo liberado:

```php
/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->releaseAfter(60)];
}
```

Si desea eliminar inmediatamente cualquier trabajo superpuesto para que no se vuelva a intentar, puede utilizar el método `dontRelease`:

```php
/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->dontRelease()];
}
```

El middleware `WithoutOverlapping` funciona con la función de bloqueo atómico de Laravel. A veces, su trabajo puede fallar inesperadamente o expirar de tal manera que el bloqueo no se libera. Por lo tanto, puede definir explícitamente un tiempo de vencimiento de bloqueo utilizando el método `expireAfter`. Por ejemplo, el siguiente ejemplo le indicará a Laravel que libere el bloqueo `WithoutOverlapping` tres minutos después de que el trabajo haya comenzado a procesarse:

```php
/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new WithoutOverlapping($this->order->id))->expireAfter(180)];
}
```

> [!WARNING]
> El middleware `WithoutOverlapping` requiere un controlador de caché que admita [bloqueos](/docs/{{version}}/cache#atomic-locks). Actualmente, los controladores de caché `memcached`, `redis`, `dynamodb`, `database`, `file` y `array` admiten bloqueos atómicos.

<a name="sharing-lock-keys"></a>
#### Compartir claves de bloqueo entre clases de trabajo

De forma predeterminada, el middleware `WithoutOverlapping` solo evitará la superposición de trabajos de la misma clase. Por lo tanto, aunque dos clases de trabajo diferentes pueden usar la misma clave de bloqueo, no se evitará que se superpongan. Sin embargo, puede indicarle a Laravel que aplique la clave en todas las clases de trabajo usando el método `shared`:

```php
use Illuminate\Queue\Middleware\WithoutOverlapping;

class ProviderIsDown
{
    // ...

    public function middleware(): array
    {
        return [
            (new WithoutOverlapping("status:{$this->provider}"))->shared(),
        ];
    }
}

class ProviderIsUp
{
    // ...

    public function middleware(): array
    {
        return [
            (new WithoutOverlapping("status:{$this->provider}"))->shared(),
        ];
    }
}
```

<a name="throttling-exceptions"></a>
### Excepciones de limitación

Laravel incluye un middleware `Illuminate\Queue\Middleware\ThrottlesExceptions` que le permite limitar las excepciones. Una vez que el trabajo genera un número determinado de excepciones, todos los intentos posteriores de ejecutar el trabajo se retrasan hasta que transcurra un intervalo de tiempo específico. Este middleware es particularmente útil para trabajos que interactúan con servicios de terceros que son inestables.

Por ejemplo, imaginemos un trabajo en cola que interactúa con una API de terceros que comienza a generar excepciones. Para limitar las excepciones, puede devolver el middleware `ThrottlesExceptions` del método `middleware` de su trabajo. Normalmente, este middleware debe combinarse con un trabajo que implemente [intentos basados en el tiempo](#time-based-attempts):

```php
use DateTime;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [new ThrottlesExceptions(10, 5 * 60)];
}

/**
 * Determinar el momento en que el trabajo debe agotar el tiempo de espera
 */
public function retryUntil(): DateTime
{
    return now()->plus(minutes: 30);
}
```

En este middleware, el primer argumento del constructor indica cuántas excepciones puede lanzar el trabajo antes de que se aplique el límite, y el segundo indica cuántos segundos deben transcurrir antes de volver a intentar el trabajo una vez aplicado el límite. En el ejemplo anterior, si el trabajo lanza 10 excepciones consecutivas, esperaremos 5 minutos antes de volver a intentarlo, sin superar el límite total de 30 minutos.

Cuando un trabajo genera una excepción pero aún no se ha alcanzado el umbral de excepción, normalmente el trabajo se reintentará inmediatamente. Sin embargo, puede especificar la cantidad de minutos que dicho trabajo debe retrasarse llamando al método `backoff` al adjuntar el middleware al trabajo:

```php
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 5 * 60))->backoff(5)];
}
```

El método `backoff` también acepta un closure que recibe la excepción lanzada, lo que permite determinar dinámicamente el retraso:

```php
use App\Exceptions\RateLimitedException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;
use Throwable;

/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 5 * 60))->backoff(
        fn (Throwable $throwable) => $throwable instanceof RateLimitedException
            ? $throwable->retryAfterMinutes()
            : 5
    )];
}
```

Internamente, este middleware usa el sistema de caché de Laravel para limitar la tasa y utiliza el nombre de la clase del trabajo como «clave» de caché. Puede sustituir esta clave llamando al método `by` al añadir el middleware al trabajo. Esto puede ser útil si varios trabajos interactúan con el mismo servicio de terceros y desea que compartan un mismo grupo de limitación para respetar un único límite común:

```php
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->by('key')];
}
```

De forma predeterminada, este middleware limitará todas las excepciones. Puede modificar este comportamiento invocando el método `when` al adjuntar el middleware a su trabajo. La excepción solo se limitará si el cierre proporcionado al método `when` devuelve `true`:

```php
use Illuminate\Http\Client\HttpClientException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->when(
        fn (Throwable $throwable) => $throwable instanceof HttpClientException
    )];
}
```

A diferencia del método `when`, que libera el trabajo nuevamente en la cola o genera una excepción, el método `deleteWhen` le permite eliminar el trabajo por completo cuando ocurre una excepción determinada:

```php
use App\Exceptions\CustomerDeletedException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(2, 10 * 60))->deleteWhen(CustomerDeletedException::class)];
}
```

Si desea que las excepciones limitadas se informen al controlador de excepciones de su aplicación, puede hacerlo invocando el método `report` al adjuntar el middleware a su trabajo. Opcionalmente, puede proporcionar un cierre al método `report` y la excepción solo se informará si el cierre dado devuelve `true`:

```php
use Illuminate\Http\Client\HttpClientException;
use Illuminate\Queue\Middleware\ThrottlesExceptions;

/**
 * Obtener el middleware que el trabajo debe atravesar
 *
 * @return array<int, object>
 */
public function middleware(): array
{
    return [(new ThrottlesExceptions(10, 10 * 60))->report(
        fn (Throwable $throwable) => $throwable instanceof HttpClientException
    )];
}
```

<a name="throttling-exceptions-with-redis"></a>
#### Limitación de excepciones con Redis

Si está utilizando Redis, puede utilizar el middleware `Illuminate\Queue\Middleware\ThrottlesExceptionsWithRedis`, que está optimizado para Redis y es más eficiente que el middleware básico de limitación de excepciones:

```php
use Illuminate\Queue\Middleware\ThrottlesExceptionsWithRedis;

public function middleware(): array
{
    return [new ThrottlesExceptionsWithRedis(10, 10 * 60)];
}
```

El método `connection` se puede utilizar para especificar qué conexión de Redis debe utilizar el middleware:

```php
return [(new ThrottlesExceptionsWithRedis(10, 10 * 60))->connection('limiter')];
```

<a name="releasing-jobs"></a>
### Liberar trabajos

El middleware `Release` le permite devolver un trabajo a la cola sin ejecutarlo. El método `Release::when` liberará el trabajo si la condición dada se evalúa como `true`, mientras que el método `Release::unless` liberará el trabajo si la condición se evalúa como `false`:

```php
use Illuminate\Queue\Middleware\Release;

/**
 * Obtener el middleware que el trabajo debe atravesar
 */
public function middleware(): array
{
    return [
        Release::when($condition, releaseAfter: 60),
    ];
}
```

Liberar un trabajo nuevamente a la cola seguirá incrementando el número total de intentos del trabajo. Es posible que desee ajustar sus atributos `Tries` y `MaxExceptions` en su clase de trabajo en consecuencia.

También puede pasar un `Closure` a los métodos `when` y `unless` para una evaluación condicional más compleja:

```php
use Illuminate\Queue\Middleware\Release;

/**
 * Get the middleware the job should pass through.
 */
public function middleware(): array
{
    return [
        Release::when(function (): bool {
            return ! $this->order->isPaid();
        }, releaseAfter: 60),
    ];
}
```

<a name="skipping-jobs"></a>
### Saltarse trabajos

El middleware `Skip` le permite especificar que un trabajo debe omitirse o eliminarse sin necesidad de modificar la lógica del trabajo. El método `Skip::when` eliminará el trabajo si la condición dada se evalúa como `true`, mientras que el método `Skip::unless` eliminará el trabajo si la condición se evalúa como `false`:

```php
use Illuminate\Queue\Middleware\Skip;

/**
 * Obtener el middleware que el trabajo debe atravesar
 */
public function middleware(): array
{
    return [
        Skip::when($condition),
    ];
}
```

También puede pasar un `Closure` a los métodos `when` y `unless` para una evaluación condicional más compleja:

```php
use Illuminate\Queue\Middleware\Skip;

/**
 * Obtener el middleware que el trabajo debe atravesar
 */
public function middleware(): array
{
    return [
        Skip::when(function (): bool {
            return $this->shouldSkip();
        }),
    ];
}
```

<a name="dispatching-jobs"></a>
## Envío de trabajos

Una vez que haya escrito su clase de trabajo, puede enviarla utilizando el método `dispatch` en el trabajo mismo. Los argumentos pasados al método `dispatch` se entregarán al constructor del trabajo:

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Almacenar un nuevo podcast
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // ...

        ProcessPodcast::dispatch($podcast);

        return redirect('/podcasts');
    }
}
```

Si desea enviar un trabajo de forma condicional, puede utilizar los métodos `dispatchIf` y `dispatchUnless`:

```php
ProcessPodcast::dispatchIf($accountActive, $podcast);

ProcessPodcast::dispatchUnless($accountSuspended, $podcast);
```

En las nuevas aplicaciones de Laravel, la conexión `database` se define como la conexión de cola predeterminada. Puede especificar una conexión de cola predeterminada diferente cambiando la variable de entorno `QUEUE_CONNECTION` en el archivo `.env` de su aplicación.

<a name="delayed-dispatching"></a>
### Envío con retraso

Si desea especificar que un trabajo no debe estar disponible inmediatamente para que un trabajador de la cola lo procese, puede utilizar el método `delay` al enviar el trabajo. Por ejemplo, especifiquemos que un trabajo no debería estar disponible para su procesamiento hasta 10 minutos después de haber sido enviado:

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Almacenar un nuevo podcast
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // ...

        ProcessPodcast::dispatch($podcast)
            ->delay(now()->plus(minutes: 10));

        return redirect('/podcasts');
    }
}
```

En algunos casos, los trabajos pueden tener configurado un retraso predeterminado. Si necesita evitar este retraso y enviar un trabajo para su procesamiento inmediato, puede utilizar el método `withoutDelay`:

```php
ProcessPodcast::dispatch($podcast)->withoutDelay();
```

> [!WARNING]
> El servicio de cola de Amazon SQS tiene un tiempo de demora máximo de 15 minutos.

<a name="synchronous-dispatching"></a>
### Envío sincrónico

Si desea enviar un trabajo inmediatamente (sincrónicamente), puede utilizar el método `dispatchSync`. Al utilizar este método, el trabajo no se pondrá en cola y se ejecutará inmediatamente dentro del proceso actual:

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Almacenar un nuevo podcast
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatchSync($podcast);

        return redirect('/podcasts');
    }
}
```

<a name="deferred-dispatching"></a>
#### Envío diferido

Al utilizar el envío síncrono diferido, puede enviar un trabajo para que se procese durante el proceso actual, pero después de que se haya enviado la respuesta HTTP al usuario. Esto le permite procesar trabajos "en cola" de forma sincrónica sin ralentizar la experiencia de la aplicación del usuario. Para aplazar la ejecución de un trabajo sincrónico, envíe el trabajo a la conexión `deferred`:

```php
RecordDelivery::dispatch($order)->onConnection('deferred');
```

La conexión `deferred` también sirve como [cola de conmutación por error](#queue-failover) predeterminada.

De manera similar, la conexión `background` procesa trabajos después de que se haya enviado la respuesta HTTP al usuario; sin embargo, el trabajo se procesa en un proceso PHP generado por separado, lo que permite que el trabajador de aplicación/PHP-FPM esté disponible para manejar otra solicitud HTTP entrante:

```php
RecordDelivery::dispatch($order)->onConnection('background');
```

<a name="bulk-dispatching"></a>
### Envío en lote

Si necesita enviar muchos trabajos independientes a la vez y no necesita seguimiento ni devoluciones de llamada [lote](#job-batching), puede utilizar el método `bulk` de la fachada `Bus`. Laravel agrupará los trabajos por su conexión de cola configurada y nombre de cola y enviará cada grupo a la cola apropiada de forma masiva:

```php
use App\Jobs\ProcessUser;
use Illuminate\Support\Facades\Bus;

Bus::bulk(
    $users->map(fn ($user) => new ProcessUser($user))
);
```

<a name="preparing-jobs-before-dispatch"></a>
### Preparación de trabajos antes del envío

Si un trabajo necesita preparar o inspeccionar su estado antes de enviarlo a la cola, el trabajo puede implementar la interfaz `Illuminate\Contracts\Queue\PreparesForDispatch`. Laravel invocará el método `prepareForDispatch` del trabajo antes de enviarlo. Si este método devuelve `false`, el trabajo no se enviará:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\PreparesForDispatch;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Support\Facades\Cache;

class SyncPodcasts implements PreparesForDispatch, ShouldQueue
{
    use Queueable;

    /**
     * Crear una nueva instancia de trabajo
     */
    public function __construct(
        public array $podcastIds,
    ) {}

    /**
     * Preparar el trabajo antes de despacharlo
     */
    public function prepareForDispatch(): bool
    {
        return collect($this->podcastIds)
            ->reject(fn (int $id) => Cache::has("podcast-syncing:{$id}"))
            ->isNotEmpty();
    }
}
```

<a name="jobs-and-database-transactions"></a>
### Trabajos y transacciones de bases de datos

Aunque no hay problema en enviar trabajos dentro de transacciones de base de datos, debe asegurarse de que el trabajo pueda ejecutarse correctamente. Si se envía un trabajo durante una transacción, un trabajador podría procesarlo antes de que se confirme la transacción principal. En ese caso, es posible que los cambios realizados en los modelos o registros de la base de datos durante la transacción aún no se hayan reflejado en ella, y que los modelos o registros creados durante esa transacción todavía no existan en la base de datos.

Afortunadamente, Laravel proporciona varios métodos para solucionar este problema. Primero, puede configurar la opción de conexión `after_commit` en la matriz de configuración de su conexión de cola:

```php
'redis' => [
    'driver' => 'redis',
    // ...
    'after_commit' => true,
],
```

Cuando la opción `after_commit` es `true`, puede enviar trabajos dentro de transacciones de base de datos; sin embargo, Laravel esperará hasta que se hayan confirmado las transacciones abiertas de la base de datos principal antes de enviar el trabajo. Por supuesto, si no hay ninguna transacción de base de datos abierta actualmente, el trabajo se enviará inmediatamente.

Si una transacción se revierte debido a una excepción que ocurre durante la transacción, los trabajos que se enviaron durante esa transacción se descartarán.

> [!NOTE]
> Establecer la opción de configuración `after_commit` en `true` también hará que los escuchadores de eventos en cola, los correos electrónicos, las notificaciones y los eventos de difusión se envíen después de que se hayan confirmado todas las transacciones abiertas de la base de datos.

<a name="specifying-commit-dispatch-behavior-inline"></a>
#### Especificación del comportamiento de envío de confirmación en línea

Si no establece la opción de configuración de conexión de cola `after_commit` en `true`, aún puede indicar que se debe enviar un trabajo específico después de que se hayan confirmado todas las transacciones de la base de datos abierta. Para lograr esto, puede encadenar el método `afterCommit` en su operación de envío:

```php
use App\Jobs\ProcessPodcast;

ProcessPodcast::dispatch($podcast)->afterCommit();
```

Del mismo modo, si la opción de configuración `after_commit` está establecida en `true`, puede indicar que un trabajo específico debe enviarse inmediatamente sin esperar a que se confirme ninguna transacción de base de datos abierta:

```php
ProcessPodcast::dispatch($podcast)->beforeCommit();
```

<a name="job-chaining"></a>
### Encadenamiento de trabajos

El encadenamiento de trabajos le permite especificar una lista de trabajos en cola que deben ejecutarse en secuencia después de que el trabajo principal se haya ejecutado correctamente. Si un trabajo de la secuencia falla, el resto de los trabajos no se ejecutarán. Para ejecutar una cadena de trabajos en cola, puede utilizar el método `chain` proporcionado por la fachada `Bus`. El bus de comandos de Laravel es un componente de nivel inferior sobre el que se construye el despacho de trabajos en cola:

```php
use App\Jobs\OptimizePodcast;
use App\Jobs\ProcessPodcast;
use App\Jobs\ReleasePodcast;
use Illuminate\Support\Facades\Bus;

Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->dispatch();
```

Además de encadenar instancias de clases de trabajo, también puede encadenar cierres:

```php
Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    function () {
        Podcast::update(/* ... */);
    },
])->dispatch();
```

> [!WARNING]
> La eliminación de trabajos utilizando el método `$this->delete()` dentro del trabajo no impedirá que se procesen los trabajos encadenados. La cadena solo dejará de ejecutarse si falla un trabajo de la cadena.

<a name="chain-connection-queue"></a>
#### Conexión en cadena y cola

Si desea especificar la conexión y la cola que se deben usar para los trabajos encadenados, puede usar los métodos `onConnection` y `onQueue`. Estos métodos especifican la conexión de la cola y el nombre de la cola que se deben usar a menos que al trabajo en cola se le asigne explícitamente una conexión/cola diferente:

```php
Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->onConnection('redis')->onQueue('podcasts')->dispatch();
```

<a name="adding-jobs-to-the-chain"></a>
#### Agregar trabajos a la cadena

En ocasiones, es posible que necesite anteponer o agregar un trabajo a una cadena de trabajos existente desde otro trabajo de esa cadena. Puede lograr esto utilizando los métodos `prependToChain` y `appendToChain`:

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    // Anteponer a la cadena actual, ejecutar el trabajo inmediatamente después del trabajo actual
    $this->prependToChain(new TranscribePodcast);

    // Append to the current chain, run job at end of chain...
    $this->appendToChain(new TranscribePodcast);
}
```

<a name="chain-failures"></a>
#### Fallos de cadena

Al encadenar trabajos, puede utilizar el método `catch` para especificar un cierre que debe invocarse si falla un trabajo dentro de la cadena. La devolución de llamada proporcionada recibirá la instancia `Throwable` que provocó el error del trabajo:

```php
use Illuminate\Support\Facades\Bus;
use Throwable;

Bus::chain([
    new ProcessPodcast,
    new OptimizePodcast,
    new ReleasePodcast,
])->catch(function (Throwable $e) {
    // Un trabajo dentro de la cadena ha fallado
})->dispatch();
```

> [!WARNING]
> Dado que las devoluciones de llamada en cadena son serializadas y ejecutadas posteriormente por la cola de Laravel, no debe usar la variable `$this` dentro de las devoluciones de llamada en cadena.

<a name="customizing-the-queue-and-connection"></a>
### Personalización de la cola y la conexión

<a name="dispatching-to-a-particular-queue"></a>
#### Envío a una cola determinada

Al distribuir trabajos entre distintas colas, puede categorizarlos e incluso decidir cuántos trabajadores asignar a cada una. Tenga en cuenta que esto no envía los trabajos a distintas «conexiones» de cola, como las definidas en el archivo de configuración, sino únicamente a colas específicas dentro de una misma conexión. Para especificar la cola, use el método `onQueue` al enviar el trabajo:

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Almacenar un nuevo podcast
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatch($podcast)->onQueue('processing');

        return redirect('/podcasts');
    }
}
```

Alternativamente, puede especificar la cola del trabajo llamando al método `onQueue` dentro del constructor del trabajo:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Crear una nueva instancia de trabajo
     */
    public function __construct()
    {
        $this->onQueue('processing');
    }
}
```

<a name="dispatching-to-a-particular-connection"></a>
#### Envío a una conexión determinada

Si su aplicación interactúa con varias conexiones de cola, puede especificar a qué conexión enviar un trabajo utilizando el método `onConnection`:

```php
<?php

namespace App\Http\Controllers;

use App\Jobs\ProcessPodcast;
use App\Models\Podcast;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class PodcastController extends Controller
{
    /**
     * Almacenar un nuevo podcast
     */
    public function store(Request $request): RedirectResponse
    {
        $podcast = Podcast::create(/* ... */);

        // Create podcast...

        ProcessPodcast::dispatch($podcast)->onConnection('sqs');

        return redirect('/podcasts');
    }
}
```

Puede encadenar los métodos `onConnection` y `onQueue` para especificar la conexión y la cola para un trabajo:

```php
ProcessPodcast::dispatch($podcast)
    ->onConnection('sqs')
    ->onQueue('processing');
```

Alternativamente, puede especificar la conexión del trabajo llamando al método `onConnection` dentro del constructor del trabajo:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Crear una nueva instancia de trabajo
     */
    public function __construct()
    {
        $this->onConnection('sqs');
    }
}
```

<a name="queue-routing"></a>
#### Enrutamiento de cola

Puede utilizar el método `route` de la fachada `Queue` para definir una conexión y una cola predeterminadas para clases de trabajo específicas. Esto es útil cuando desea garantizar que ciertos trabajos siempre utilicen colas específicas sin necesidad de especificar la conexión o cola en el trabajo.

Además de enrutar clases de trabajo específicas, también puede pasar una interfaz, un rasgo o una clase principal al método `route`. Cuando haga esto, cualquier trabajo que implemente la interfaz, use el rasgo o extienda la clase principal usará automáticamente la conexión y la cola configuradas.

Normalmente, deberías llamar al método `route` desde el método `boot` de un proveedor de servicios:

```php
use App\Concerns\RequiresVideo;
use App\Jobs\ProcessPodcast;
use App\Jobs\ProcessVideo;
use Illuminate\Contracts\Broadcasting\ShouldBroadcast;
use Illuminate\Support\Facades\Queue;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Queue::route(ProcessPodcast::class, connection: 'redis', queue: 'podcasts');
    Queue::route(RequiresVideo::class, queue: 'video');
    Queue::route(ShouldBroadcast::class, queue: 'events');
}
```

Cuando se especifica una conexión sin cola, el trabajo se enviará a la cola predeterminada:

```php
Queue::route(ProcessPodcast::class, connection: 'redis');
```

También puede enrutar varias clases de trabajo a la vez pasando una matriz al método `route`:

```php
Queue::route([
    ProcessPodcast::class => ['redis', 'podcasts'], // Connection and queue
    ProcessVideo::class => 'videos', // Queue only (uses default connection)
]);
```

> [!NOTE]
> Cada trabajo puede seguir anulando individualmente el enrutamiento de la cola.

Puede utilizar el método `forward` para reenviar trabajos de una cola a otra cola y/o conexión. Esto resulta útil cuando necesita cambiar la infraestructura de la cola sin modificar trabajos individuales o ubicaciones de envío:

```php
Queue::forward('reports', 'reports.fifo', 'sqs');
Queue::forward('payments', connection: 'sqs');
Queue::forward('updates', 'notifications');
```

También puede reenviar varias colas a la vez pasando una matriz:

```php
Queue::forward([
    'reports' => 'reports.fifo',
    'emails' => 'emails.fifo',
], connection: 'sqs');
```

Una conexión explícita configurada en un trabajo tiene prioridad sobre una conexión reenviada.

<a name="max-job-attempts-and-timeout"></a>
### Especificación de valores máximos de intentos de trabajo/tiempo de espera

<a name="max-attempts"></a>
#### Intentos máximos

Los intentos de trabajo son un concepto central del sistema de colas de Laravel y potencian muchas funciones avanzadas. Si bien pueden parecer confusos al principio, es importante comprender cómo funcionan antes de modificar la configuración predeterminada.

Cuando se envía un trabajo, se coloca en la cola. Luego, un trabajador lo recoge e intenta ejecutarlo. Este es un intento de trabajo.

Sin embargo, un intento no significa necesariamente que se haya ejecutado el método `handle` del trabajo. Los intentos también se pueden "consumir" de varias formas:

<div class="content-list" markdown="1">

- El trabajo encuentra una excepción no controlada durante la ejecución.
- El trabajo se devuelve manualmente a la cola mediante `$this->release()`.
- El middleware como `WithoutOverlapping` o `RateLimited` no logra adquirir un bloqueo y libera el trabajo.
- El trabajo expiró.
- El método `handle` del trabajo se ejecuta y completa sin generar una excepción.

</div>

Probablemente no quiera seguir reintentando un trabajo indefinidamente. Por ello, Laravel ofrece varias formas de especificar cuántas veces o durante cuánto tiempo se puede intentar ejecutar un trabajo.

> [!NOTE]
> De forma predeterminada, Laravel solo intentará ejecutar cada trabajo una vez. Si el trabajo usa middleware como `WithoutOverlapping` o `RateLimited`, o si libera trabajos manualmente, probablemente tendrá que aumentar el número de intentos permitidos mediante la opción `tries`.

Una forma de especificar el número máximo de veces que se puede intentar un trabajo es mediante la opción `--tries` en la línea de comando de Artisan. Esto se aplicará a todos los trabajos procesados por el trabajador a menos que el trabajo que se procesa especifique la cantidad de veces que se puede intentar:

```shell
php artisan queue:work --tries=3
```

Si un trabajo excede su número máximo de intentos, se considerará un trabajo "fallido". Para obtener más información sobre cómo manejar trabajos fallidos, consulte la [documentación sobre trabajos fallidos](#dealing-with-failed-jobs). Si se proporciona `--tries=0` al comando `queue:work`, el trabajo se reintentará indefinidamente.

Puede adoptar un enfoque más granular definiendo el número máximo de veces que se puede intentar un trabajo en la propia clase de trabajo utilizando el atributo `Tries`. Si se especifica el número máximo de intentos en el trabajo, tendrá prioridad sobre el valor `--tries` proporcionado en la línea de comando:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Tries;

#[Tries(5)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

Si necesita control dinámico sobre los intentos máximos de un trabajo en particular, puede definir un método `tries` en el trabajo:

```php
/**
 * Determine number of times the job may be attempted.
 */
public function tries(): int
{
    return 5;
}
```

<a name="time-based-attempts"></a>
#### Intentos basados en el tiempo

Como alternativa a definir cuántas veces se puede reintentar un trabajo antes de que falle, puede establecer el momento a partir del cual ya no se intentará ejecutarlo. Esto permite reintentar el trabajo tantas veces como sea necesario dentro de un período determinado. Para fijar ese límite, añada un método `retryUntil` a la clase del trabajo. Este método debe devolver una instancia de `DateTime`:

```php
use DateTime;

/**
 * Determine the time at which the job should timeout.
 */
public function retryUntil(): DateTime
{
    return now()->plus(minutes: 10);
}
```

Si se definen tanto `retryUntil` como `tries`, Laravel da prioridad al método `retryUntil`.

Alternativamente, puede definir una ventana de reintento relativa usando el atributo `RetryFor` en su clase de trabajo:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\RetryFor;

#[RetryFor(hours: 1)]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;
}
```

El primer argumento especifica la duración en segundos, o puede pasar los argumentos denominados `minutes` y `hours`:

```php
#[RetryFor(90)]
#[RetryFor(minutes: 10)]
#[RetryFor(hours: 4)]
#[RetryFor(hours: 1, minutes: 30)]
```

Si se define un método o propiedad `retryUntil` en la clase de trabajo, tiene prioridad sobre el atributo `RetryFor`.

> [!NOTE]
> También puede definir un atributo `Tries` o `RetryFor` o un método `retryUntil` en sus [oyentes de eventos en cola](/docs/{{version}}/events#queued-event-listeners) y [notificaciones en cola](/docs/{{version}}/notifications#queueing-notifications).

<a name="max-exceptions"></a>
#### Excepciones máximas

A veces es posible que desee especificar que un trabajo se puede intentar muchas veces, pero debería fallar si los reintentos se activan por un número determinado de excepciones no controladas (en lugar de ser liberados directamente por el método `release`). Para lograr esto, puede utilizar los atributos `Tries` y `MaxExceptions` en su clase de trabajo:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Support\Facades\Redis;

#[Tries(25)]
#[MaxExceptions(3)]
class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Ejecutar el trabajo
     */
    public function handle(): void
    {
        Redis::throttle('key')->allow(10)->every(60)->then(function () {
            // Bloqueo obtenido, procesar el podcast
        }, function () {
            // Unable to obtain lock...
            return $this->release(10);
        });
    }
}
```

En este ejemplo, si la aplicación no puede obtener un bloqueo de Redis, el trabajo se libera durante diez segundos y se reintenta hasta 25 veces. Sin embargo, fallará si genera tres excepciones no controladas.

De forma predeterminada, un intento que termina porque el proceso del trabajador falla o se termina, por ejemplo, al quedarse sin memoria, no cuenta para el número máximo de excepciones del trabajo. Si desea que estos intentos cuenten como excepciones, puede añadir el atributo `CountCrashesAsExceptions` a la clase del trabajo:

```php
use Illuminate\Queue\Attributes\CountCrashesAsExceptions;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;

#[Tries(25)]
#[MaxExceptions(3)]
#[CountCrashesAsExceptions]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

Cuando este atributo está presente, el trabajador guarda un marcador en la caché de la aplicación mientras se procesa el trabajo. Si el marcador sigue existiendo cuando se vuelva a intentar el trabajo, el intento anterior contará como una excepción.

<a name="stopping-retries-by-exception"></a>
#### Detener reintentos por excepción

A veces, una excepción indica que un trabajo en cola debe fallar de inmediato en lugar de liberarse para otro intento. En el archivo `bootstrap/app.php` de su aplicación, puede configurar los tipos de excepción que deben detener los reintentos mediante el método `dontRetry`:

```php
use App\Exceptions\InvalidPodcastSourceException;
use Illuminate\Foundation\Configuration\Exceptions;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontRetry([
        InvalidPodcastSourceException::class,
    ]);
})
```

Si necesita más control sobre cuándo deben detenerse los reintentos, puede proporcionar un cierre al método `dontRetryWhen`. Cuando el cierre devuelva `true`, el trabajo se marcará como fallido y no se volverá a intentar:

```php
use App\Exceptions\PodcastProcessingException;
use Illuminate\Foundation\Configuration\Exceptions;

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->dontRetryWhen(function (PodcastProcessingException $e) {
        return $e->reason() === 'Subscription expired';
    });
})
```

<a name="timeout"></a>
#### Tiempo de espera

A menudo, sabe aproximadamente cuánto tardarán los trabajos en cola. Por ello, Laravel permite especificar un valor de «tiempo de espera», que de forma predeterminada es de 60 segundos. Si un trabajo tarda más que el límite especificado, el trabajador que lo procesa finalizará con un error. Normalmente, un [administrador de procesos configurado en su servidor](#supervisor-configuration) reiniciará automáticamente el trabajador.

Puede especificar el tiempo máximo de ejecución de los trabajos mediante la opción `--timeout` en la línea de comandos de Artisan:

```shell
php artisan queue:work --timeout=30
```

Si el trabajo supera el máximo de intentos porque agota el tiempo de espera repetidamente, se marcará como fallido.

También puede definir la cantidad máxima de segundos que se debe permitir que se ejecute un trabajo usando el atributo `Timeout` en la clase de trabajo. Si se especifica el tiempo de espera en el trabajo, tendrá prioridad sobre cualquier tiempo de espera especificado en la línea de comando:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Timeout;

#[Timeout(120)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

A veces, es posible que los procesos de bloqueo de E/S, como sockets o conexiones HTTP salientes, no respeten el tiempo de espera especificado. Por lo tanto, cuando utilice estas funciones, siempre debe intentar especificar un tiempo de espera utilizando también sus API. Por ejemplo, cuando utilice [Guzzle](https://docs.guzzlephp.org), siempre debe especificar una conexión y solicitar un valor de tiempo de espera.

> [!WARNING]
> Se debe instalar la extensión PHP [PCNTL](https://www.php.net/manual/en/book.pcntl.php) para poder especificar los tiempos de espera de los trabajos. Además, el valor de "tiempo de espera" de un trabajo siempre debe ser menor que su valor ["reintentar después"](#job-expiration). De lo contrario, es posible que se vuelva a intentar el trabajo antes de que haya terminado de ejecutarse o antes de que se agote el tiempo de espera. La opción `--timeout` no tiene ningún efecto cuando se invoca el comando `queue:work` con la opción `--once`.

<a name="failing-on-timeout"></a>
#### Fallar en el tiempo de espera

Si desea indicar que un trabajo debe marcarse como [fallido](#dealing-with-failed-jobs) en el tiempo de espera, puede usar el atributo `FailOnTimeout` en la clase de trabajo:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\FailOnTimeout;

#[FailOnTimeout]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

> [!NOTE]
> De forma predeterminada, cuando se agota el tiempo de espera de un trabajo, consume un intento y se devuelve a la cola (si se permiten reintentos). Sin embargo, si configura el trabajo para que falle en el tiempo de espera, no se volverá a intentar, independientemente del valor establecido para los intentos.

<a name="sqs-fifo-and-fair-queues"></a>
### SQS FIFO y colas justas

Laravel admite colas [Amazon SQS FIFO (primero en entrar, primero en salir)](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fifo-queues.html) y [colas justas](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-fair-queues.html). Las colas FIFO le permiten procesar trabajos en el orden exacto en que se enviaron y, al mismo tiempo, garantizan un procesamiento exactamente una vez mediante la deduplicación de mensajes.

Las colas FIFO requieren un ID de grupo de mensajes para determinar qué trabajos se pueden procesar en paralelo. Los trabajos con el mismo ID de grupo se procesan secuencialmente, mientras que los mensajes con diferentes ID de grupo se pueden procesar simultáneamente.

Laravel proporciona un método fluido `onGroup` para especificar el ID del grupo de mensajes al enviar trabajos:

```php
ProcessOrder::dispatch($order)
    ->onGroup("customer-{$order->customer_id}");
```

Si envía un trabajo a una cola SQS FIFO sin especificar un grupo de mensajes, Laravel usará el nombre de la cola como ID del grupo de mensajes.

Las colas SQS FIFO admiten la deduplicación de mensajes para garantizar un procesamiento exactamente una vez. Implemente un método `deduplicationId` en su clase de trabajo para proporcionar un ID de deduplicación personalizado:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessSubscriptionRenewal implements ShouldQueue
{
    use Queueable;

    // ...

    /**
     * Obtener el ID de deduplicación del trabajo
     */
    public function deduplicationId(): string
    {
        return "renewal-{$this->subscription->id}";
    }
}
```

<a name="fair-queues"></a>
#### Colas justas

Si está utilizando una cola estándar SQS, configurar un grupo de mensajes permite una cola justa. En otras palabras, una vez que asigne grupos, SQS los utilizará para mantener una entrega justa entre inquilinos/cargas de trabajo. No se requiere ninguna configuración adicional de Laravel.

En lugar de llamar a `onGroup` en el momento del envío, también puede definir un método `messageGroup` directamente en el trabajo:

```php
<?php

namespace App\Jobs;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ProcessOrder implements ShouldQueue
{
    use Queueable;

    // ...

    /**
     * Obtener el grupo de mensajes del trabajo
     */
    public function messageGroup(): string
    {
        return "customer-{$this->order->customer_id}";
    }
}
```

<a name="fifo-listeners-mail-and-notifications"></a>
#### Escuchadores, correo y notificaciones FIFO

Al utilizar colas FIFO, también deberá definir grupos de mensajes en oyentes, correo y notificaciones. Como alternativa, puede enviar instancias en cola de estos objetos a una cola que no sea FIFO.

Para definir el grupo de mensajes para [listener de eventos en cola](/docs/{{version}}/events#queued-event-listeners), defina un método `messageGroup` en el listener. Opcionalmente, también puede definir un método `deduplicator`, que recibe el evento y debe devolver un cierre que genere el ID de deduplicación:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Closure;

class SendShipmentNotification
{
    // ...

    /**
     * Obtener el grupo de mensajes del trabajo
     */
    public function messageGroup(): string
    {
        return 'shipments';
    }

    /**
     * Obtener el deduplicador del trabajo
     */
    public function deduplicator(OrderShipped $event): Closure
    {
        return fn () => "shipment-notification-{$event->order->id}";
    }
}
```

Al enviar un [mensaje de correo](/docs/{{version}}/mail) que se pondrá en cola en una cola FIFO, debe invocar el método `onGroup` y opcionalmente el método `withDeduplicator` al enviar la notificación:

```php
use App\Mail\InvoicePaid;
use Illuminate\Support\Facades\Mail;

$invoicePaid = (new InvoicePaid($invoice))
    ->onGroup('invoices')
    ->withDeduplicator(fn () => 'invoices-'.$invoice->id);

Mail::to($request->user())->send($invoicePaid);
```

Al enviar una [notificación](/docs/{{version}}/notifications) que se pondrá en cola en una cola FIFO, debe invocar el método `onGroup` y opcionalmente el método `withDeduplicator` al enviar la notificación:

```php
use App\Notifications\InvoicePaid;

$invoicePaid = (new InvoicePaid($invoice))
    ->onGroup('invoices')
    ->withDeduplicator(fn () => 'invoices-'.$invoice->id);

$user->notify($invoicePaid);
```

<a name="queue-failover"></a>
### Conmutación por error de cola

El controlador de cola `failover` proporciona una funcionalidad de conmutación por error automática al enviar trabajos a la cola. Si la conexión de la cola principal de la configuración `failover` falla por algún motivo, Laravel intentará automáticamente enviar el trabajo a la siguiente conexión configurada en la lista. Esto es particularmente útil para garantizar una alta disponibilidad en entornos de producción donde la confiabilidad de la cola es crítica.

Para configurar una conexión de cola de conmutación por error, especifique el controlador `failover` y proporcione una serie de nombres de conexión para intentar en orden. De forma predeterminada, Laravel incluye un ejemplo de configuración de conmutación por error en el archivo de configuración `config/queue.php` de su aplicación:

```php
'failover' => [
    'driver' => 'failover',
    'connections' => [
        'redis',
        'database',
        'sync',
    ],
],
```

Una vez que haya configurado una conexión que utiliza el controlador `failover`, deberá configurar la conexión de conmutación por error como su conexión de cola predeterminada en el archivo `.env` de su aplicación para utilizar la funcionalidad de conmutación por error:

```ini
QUEUE_CONNECTION=failover
```

A continuación, inicie al menos un trabajador para cada conexión en su lista de conexiones de conmutación por error:

```shell
php artisan queue:work redis
php artisan queue:work database
```

> [!NOTE]
> No es necesario ejecutar un trabajador para las conexiones que utilizan los controladores de cola `sync`, `background` o `deferred`, ya que esos controladores procesan trabajos dentro del proceso PHP actual.

Cuando falla una operación de conexión de cola y se activa la conmutación por error, Laravel enviará el evento `Illuminate\Queue\Events\QueueFailedOver`, lo que le permitirá informar o registrar que una conexión de cola ha fallado.

> [!NOTE]
> Si usa Laravel Horizon, recuerde que Horizon solo administra colas de Redis. Si su lista de conmutación por error incluye `database`, debe ejecutar un proceso `php artisan queue:work database` normal junto con Horizon.

<a name="error-handling"></a>
### Manejo de errores

Si se produce una excepción mientras se procesa el trabajo, este se devolverá automáticamente a la cola para que pueda intentarse de nuevo. El trabajo seguirá liberándose hasta que se haya intentado el número máximo de veces permitido por la aplicación. El número máximo de intentos está definido por la opción `--tries` utilizada en el comando Artisan `queue:work`. Como alternativa, el número máximo de intentos puede definirse en la propia clase del trabajo. Puede encontrar más información sobre cómo ejecutar el trabajador de cola [a continuación](#running-the-queue-worker).

<a name="manually-releasing-a-job"></a>
#### Liberación manual de un trabajo

A veces es posible que desee volver a liberar manualmente un trabajo en la cola para poder intentarlo nuevamente más adelante. Puede lograr esto llamando al método `release`:

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    $this->release();
}
```

De forma predeterminada, el método `release` devolverá el trabajo a la cola para su procesamiento inmediato. Sin embargo, puede indicarle a la cola que no haga que el trabajo esté disponible para su procesamiento hasta que haya transcurrido un número determinado de segundos pasando un número entero o una instancia de fecha al método `release`:

```php
$this->release(10);

$this->release(now()->plus(seconds: 10));
```

Si su trabajo define un [backoff](#dealing-with-failed-jobs), puede usar el método `releaseUsingBackoff` para liberar el trabajo usando el retraso que su backoff especifica para el intento actual. Cuando el backoff es un arreglo y el trabajo se ha intentado más veces que los valores que tiene el arreglo, se utiliza el último valor. Si el trabajo no define un backoff, se libera para su procesamiento inmediato:

```php
use Illuminate\Queue\Attributes\Backoff;

#[Backoff([10, 30, 60])]
class CheckPaymentStatus implements ShouldQueue
{
    /**
     * Ejecutar el trabajo
     */
    public function handle(): void
    {
        if ($this->payment->isPending()) {
            $this->releaseUsingBackoff();

            return;
        }

        // ...
    }
}
```

<a name="manually-failing-a-job"></a>
#### Fallar manualmente un trabajo

En ocasiones, es posible que necesite marcar manualmente un trabajo como "fallido". Para hacerlo, puede llamar al método `fail`:

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    // ...

    $this->fail();
}
```

Si desea marcar su trabajo como fallido debido a una excepción que detectó, puede pasar la excepción al método `fail`. O, para mayor comodidad, puede pasar un mensaje de error de cadena que se convertirá en una excepción para usted:

```php
$this->fail($exception);

$this->fail('Something went wrong.');
```

> [!NOTE]
> Para obtener más información sobre trabajos fallidos, consulte la [documentación sobre cómo manejar los trabajos fallidos](#dealing-with-failed-jobs).

<a name="fail-jobs-on-exceptions"></a>
#### Trabajos fallidos en excepciones específicas

El [middleware de trabajo](#job-middleware) `FailOnException` permite detener los reintentos cuando se lanzan excepciones específicas. Así, se puede reintentar el trabajo ante excepciones transitorias, como errores de API externas, y marcarlo como fallido definitivamente ante excepciones persistentes, como la revocación de los permisos de un usuario:

```php
<?php

namespace App\Jobs;

use App\Models\User;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\Middleware\FailOnException;
use Illuminate\Support\Facades\Http;

#[Tries(3)]
class SyncChatHistory implements ShouldQueue
{
    use Queueable;

    /**
     * Crear una nueva instancia de trabajo
     */
    public function __construct(
        public User $user,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        $this->user->authorize('sync-chat-history');

        $response = Http::throw()->get(
            "https://chat.laravel.test/?user={$this->user->uuid}"
        );

        // ...
    }

    /**
     * Obtener el middleware que el trabajo debe atravesar
     */
    public function middleware(): array
    {
        return [
            new FailOnException([AuthorizationException::class])
        ];
    }
}
```

<a name="job-batching"></a>
## Procesamiento por lotes de trabajos

La función de procesamiento por lotes de trabajos de Laravel le permite ejecutar fácilmente un grupo de trabajos en paralelo y luego realizar alguna acción cuando el lote de trabajos haya completado su ejecución.

Antes de comenzar, debe crear una migración de base de datos para crear una tabla que contendrá metainformación sobre sus lotes de trabajo, como su porcentaje de finalización. Esta migración se puede generar usando el comando `make:queue-batches-table` Artisan:

```shell
php artisan make:queue-batches-table

php artisan migrate
```

<a name="defining-batchable-jobs"></a>
### Definición de trabajos aptos para lotes

Para definir un trabajo por lotes, debe [crear un trabajo en cola](#creating-jobs) como de costumbre; sin embargo, debe agregar el rasgo `Illuminate\Bus\Batchable` a la clase de trabajo. Este rasgo proporciona acceso a un método `batch` que se puede utilizar para recuperar el lote actual en el que se está ejecutando el trabajo:

```php
<?php

namespace App\Jobs;

use Illuminate\Bus\Batchable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ImportCsv implements ShouldQueue
{
    use Batchable, Queueable;

    /**
     * Ejecutar el trabajo
     */
    public function handle(): void
    {
        if ($this->batch()->cancelled()) {
            // Determine if the batch has been cancelled...

            return;
        }

        // Importar una parte del archivo CSV
    }
}
```

<a name="dispatching-batches"></a>
### Envío de lotes

Para enviar un lote de trabajos, debe utilizar el método `batch` de la fachada `Bus`. Por supuesto, el procesamiento por lotes es principalmente útil cuando se combina con devoluciones de llamada de finalización. Por lo tanto, puede utilizar los métodos `then`, `catch` y `finally` para definir devoluciones de llamada de finalización para el lote. Cada una de estas devoluciones de llamada recibirá una instancia `Illuminate\Bus\Batch` cuando se invoquen.

Cuando se ejecutan varios trabajadores en cola, los trabajos del lote se procesarán en paralelo. Por lo tanto, el orden en que se completan los trabajos puede no ser el mismo que el orden en que se agregaron al lote. Consulte nuestra documentación sobre [cadenas de trabajo y lotes](#chains-and-batches) para obtener información sobre cómo ejecutar una serie de trabajos en secuencia.

En este ejemplo, imaginaremos que estamos poniendo en cola un lote de trabajos y cada uno de ellos procesa un número determinado de filas de un archivo CSV:

```php
use App\Jobs\ImportCsv;
use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;
use Throwable;

$batch = Bus::batch([
    new ImportCsv(1, 100),
    new ImportCsv(101, 200),
    new ImportCsv(201, 300),
    new ImportCsv(301, 400),
    new ImportCsv(401, 500),
])->before(function (Batch $batch) {
    // El lote se ha creado pero no se han agregado trabajos
})->progress(function (Batch $batch) {
    // Un solo trabajo se ha completado correctamente
})->then(function (Batch $batch) {
    // All jobs completed successfully...
})->catch(function (Batch $batch, Throwable $e) {
    // Batch job failure detected...
})->finally(function (Batch $batch) {
    // El lote ha terminado de ejecutarse
})->dispatch();

return $batch->id;
```

El ID del lote, al que se puede acceder a través de la propiedad `$batch->id`, se puede utilizar para [consultar el bus de comandos de Laravel](#inspecting-batches) para obtener información sobre el lote una vez enviado.

> [!WARNING]
> Dado que las devoluciones de llamada por lotes se serializan y la cola de Laravel las ejecuta más adelante, no debe utilizar la variable `$this` dentro de ellas. Además, como los trabajos por lotes se ejecutan dentro de transacciones de base de datos, no deben ejecutarse en esos trabajos instrucciones que provoquen confirmaciones implícitas.

<a name="naming-batches"></a>
#### Nombrar lotes

Algunas herramientas como [Laravel Horizon](/docs/{{version}}/horizon) y [Laravel Telescope](/docs/{{version}}/telescope) pueden proporcionar información de depuración más fácil de usar para lotes si se nombran los lotes. Para asignar un nombre arbitrario a un lote, puede llamar al método `name` mientras define el lote:

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // Todos los trabajos se completaron correctamente
})->name('Import CSV')->dispatch();
```

<a name="batch-connection-queue"></a>
#### Conexión por lotes y cola

Si desea especificar la conexión y la cola que se deben usar para los trabajos por lotes, puede usar los métodos `onConnection` y `onQueue`. Todos los trabajos por lotes deben ejecutarse dentro de la misma conexión y cola:

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // Todos los trabajos se completaron correctamente
})->onConnection('redis')->onQueue('imports')->dispatch();
```

<a name="chains-and-batches"></a>
### Cadenas y lotes

Puede definir un conjunto de [trabajos encadenados](#job-chaining) dentro de un lote colocando los trabajos encadenados dentro de una matriz. Por ejemplo, podemos ejecutar dos cadenas de trabajos en paralelo y ejecutar una devolución de llamada cuando ambas cadenas de trabajos hayan terminado de procesarse:

```php
use App\Jobs\ReleasePodcast;
use App\Jobs\SendPodcastReleaseNotification;
use Illuminate\Bus\Batch;
use Illuminate\Support\Facades\Bus;

Bus::batch([
    [
        new ReleasePodcast(1),
        new SendPodcastReleaseNotification(1),
    ],
    [
        new ReleasePodcast(2),
        new SendPodcastReleaseNotification(2),
    ],
])->then(function (Batch $batch) {
    // Todos los trabajos se completaron correctamente
})->dispatch();
```

Por el contrario, puede ejecutar lotes de trabajos dentro de una [cadena](#job-chaining) definiendo lotes dentro de la cadena. Por ejemplo, primero podría ejecutar un lote de trabajos para publicar varios podcasts y luego un lote de trabajos para enviar las notificaciones de lanzamiento:

```php
use App\Jobs\FlushPodcastCache;
use App\Jobs\ReleasePodcast;
use App\Jobs\SendPodcastReleaseNotification;
use Illuminate\Support\Facades\Bus;

Bus::chain([
    new FlushPodcastCache,
    Bus::batch([
        new ReleasePodcast(1),
        new ReleasePodcast(2),
    ]),
    Bus::batch([
        new SendPodcastReleaseNotification(1),
        new SendPodcastReleaseNotification(2),
    ]),
])->dispatch();
```

<a name="adding-jobs-to-batches"></a>
### Agregar trabajos a lotes

A veces puede resultar útil agregar trabajos a un lote desde otro trabajo del mismo lote. Este patrón resulta útil cuando necesita agrupar miles de trabajos cuyo envío durante una solicitud web podría tardar demasiado. En ese caso, puede enviar primero un lote de trabajos «cargadores» que llenen el lote con más trabajos:

```php
$batch = Bus::batch([
    new LoadImportBatch,
    new LoadImportBatch,
    new LoadImportBatch,
])->then(function (Batch $batch) {
    // Todos los trabajos se completaron correctamente
})->name('Import Contacts')->dispatch();
```

En este ejemplo, usaremos el trabajo `LoadImportBatch` para llenar el lote con trabajos adicionales. Para ello, podemos usar el método `add` de la instancia del lote, a la que se accede mediante el método `batch` del trabajo:

```php
use App\Jobs\ImportContacts;
use Illuminate\Support\Collection;

/**
 * Execute the job.
 */
public function handle(): void
{
    if ($this->batch()->cancelled()) {
        return;
    }

    $this->batch()->add(Collection::times(1000, function () {
        return new ImportContacts;
    }));
}
```

> [!WARNING]
> Sólo puede agregar trabajos a un lote desde un trabajo que pertenezca al mismo lote.

<a name="inspecting-batches"></a>
### Inspeccionar lotes

La instancia `Illuminate\Bus\Batch` que se proporciona para las devoluciones de llamadas de finalización por lotes tiene una variedad de propiedades y métodos para ayudarlo a interactuar e inspeccionar un lote determinado de trabajos:

```php
// The UUID of the batch...
$batch->id;

// The name of the batch (if applicable)...
$batch->name;

// The number of jobs assigned to the batch...
$batch->totalJobs;

// The number of jobs that have not been processed by the queue...
$batch->pendingJobs;

// The number of jobs that have failed...
$batch->failedJobs;

// The number of jobs that have been processed thus far...
$batch->processedJobs();

// El porcentaje de finalización del lote (0-100)
$batch->progress();

// Indica si el lote ha terminado de ejecutarse
$batch->finished();

// Cancel the execution of the batch...
$batch->cancel();

// Indicates if the batch has been cancelled...
$batch->cancelled();
```

<a name="returning-batches-from-routes"></a>
#### Devolver lotes desde las rutas

Todas las instancias `Illuminate\Bus\Batch` son serializables en JSON, lo que significa que puede devolverlas directamente desde una de las rutas de su aplicación para recuperar una carga útil JSON que contiene información sobre el lote, incluido su progreso de finalización. Esto hace que sea conveniente mostrar información sobre el progreso de finalización del lote en la interfaz de usuario de su aplicación.

Para recuperar un lote por su ID, puede utilizar el método `findBatch` de la fachada `Bus`:

```php
use Illuminate\Support\Facades\Bus;
use Illuminate\Support\Facades\Route;

Route::get('/batch/{batchId}', function (string $batchId) {
    return Bus::findBatch($batchId);
});
```

<a name="cancelling-batches"></a>
### Cancelación de lotes

A veces es posible que necesite cancelar la ejecución de un lote determinado. Esto se puede lograr llamando al método `cancel` en la instancia `Illuminate\Bus\Batch`:

```php
/**
 * Execute the job.
 */
public function handle(): void
{
    if ($this->user->exceedsImportLimit()) {
        $this->batch()->cancel();

        return;
    }

    if ($this->batch()->cancelled()) {
        return;
    }
}
```

Como habrá notado en los ejemplos anteriores, los trabajos por lotes normalmente deben determinar si su lote correspondiente se canceló antes de continuar con la ejecución. Sin embargo, para mayor comodidad, puede asignar `SkipIfBatchCancelled` [middleware](#job-middleware) al trabajo. Como su nombre indica, este middleware le indicará a Laravel que no procese el trabajo si su lote correspondiente ha sido cancelado:

```php
use Illuminate\Queue\Middleware\SkipIfBatchCancelled;

/**
 * Obtener el middleware que el trabajo debe atravesar
 */
public function middleware(): array
{
    return [new SkipIfBatchCancelled];
}
```

<a name="batch-failures"></a>
### Fallos de lotes

Cuando falla un trabajo por lotes, se invocará la devolución de llamada `catch` (si está asignada). Esta devolución de llamada solo se invoca para el primer trabajo que falla dentro del lote.

<a name="allowing-failures"></a>
#### Permitir fallas

Cuando falla un trabajo dentro de un lote, Laravel marcará automáticamente el lote como "cancelado". Si lo desea, puede desactivar este comportamiento para que un error en el trabajo no marque automáticamente el lote como cancelado. Esto se puede lograr llamando al método `allowFailures` mientras se envía el lote:

```php
$batch = Bus::batch([
    // ...
])->then(function (Batch $batch) {
    // Todos los trabajos se completaron correctamente
})->allowFailures()->dispatch();
```

Opcionalmente, puede proporcionar un cierre al método `allowFailures`, que se ejecutará en cada falla del trabajo:

```php
$batch = Bus::batch([
    // ...
])->allowFailures(function (Batch $batch, $exception) {
    // Handle individual job failures...
})->dispatch();
```

<a name="retrying-failed-batch-jobs"></a>
#### Reintentar trabajos por lotes fallidos

Para mayor comodidad, Laravel proporciona un comando Artisan `queue:retry-batch` que le permite reintentar fácilmente todos los trabajos fallidos para un lote determinado. Este comando acepta el UUID del lote cuyos trabajos fallidos se deben reintentar:

```shell
php artisan queue:retry-batch 32dbc76c-4f82-4749-b610-a639fe0099b5
```

<a name="pruning-batches"></a>
### Poda de lotes

Sin poda, la tabla `job_batches` puede acumular registros muy rápidamente. Para mitigar esto, debe [programar](/docs/{{version}}/scheduling) el comando Artisan `queue:prune-batches` para que se ejecute diariamente:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches')->daily();
```

De forma predeterminada, se eliminarán todos los lotes terminados que tengan más de 24 horas. Puede utilizar la opción `hours` al llamar al comando para determinar durante cuánto tiempo se conservarán los datos del lote. Por ejemplo, el siguiente comando eliminará todos los lotes que finalizaron hace más de 48 horas:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48')->daily();
```

A veces, su tabla `job_batches` puede acumular registros de lotes para lotes que nunca se completaron exitosamente, como lotes en los que un trabajo falló y ese trabajo nunca se volvió a intentar exitosamente. Puede indicarle al comando `queue:prune-batches` que elimine estos registros de lotes sin terminar usando la opción `unfinished`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48 --unfinished=72')->daily();
```

Asimismo, su tabla `job_batches` también puede acumular registros de lotes para lotes cancelados. Puede indicarle al comando `queue:prune-batches` que elimine estos registros de lote cancelados usando la opción `cancelled`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('queue:prune-batches --hours=48 --cancelled=72')->daily();
```

<a name="storing-batches-in-dynamodb"></a>
### Almacenamiento de lotes en DynamoDB

Laravel también permite almacenar metainformación de los lotes en [DynamoDB](https://aws.amazon.com/dynamodb) en lugar de una base de datos relacional. Sin embargo, deberá crear manualmente una tabla de DynamoDB para almacenar todos los registros de los lotes.

Normalmente, esta tabla debe denominarse `job_batches`, pero debe nombrar la tabla según el valor de configuración `queue.batching.table` dentro del archivo de configuración `queue` de su aplicación.

<a name="dynamodb-batch-table-configuration"></a>
#### Configuración de la tabla por lotes de DynamoDB

La tabla `job_batches` debe tener una clave de partición primaria de cadena denominada `application` y una clave de clasificación primaria de cadena denominada `id`. La parte `application` de la clave contendrá el nombre de su aplicación según lo definido por el valor de configuración `name` dentro del archivo de configuración `app` de su aplicación. Dado que el nombre de la aplicación es parte de la clave de la tabla de DynamoDB, puede usar la misma tabla para almacenar lotes de trabajos para múltiples aplicaciones de Laravel.

Además, puede definir el atributo `ttl` para su tabla si desea aprovechar [poda automática por lotes](#pruning-batches-in-dynamodb).

<a name="dynamodb-configuration"></a>
#### Configuración de DynamoDB

A continuación, instale el SDK de AWS para que su aplicación Laravel pueda comunicarse con Amazon DynamoDB:

```shell
composer require aws/aws-sdk-php
```

Luego, establezca el valor de la opción de configuración `queue.batching.driver` en `dynamodb`. Además, debe definir las opciones de configuración `key`, `secret` y `region` dentro de la matriz de configuración `batching`. Estas opciones se utilizarán para autenticarse con AWS. Cuando se utiliza el controlador `dynamodb`, la opción de configuración `queue.batching.database` no es necesaria:

```php
'batching' => [
    'driver' => env('QUEUE_BATCHING_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'job_batches',
],
```

<a name="pruning-batches-in-dynamodb"></a>
#### Poda de lotes en DynamoDB

Al utilizar [DynamoDB](https://aws.amazon.com/dynamodb) para almacenar información de lotes de trabajos, los comandos de depuración habituales para lotes guardados en una base de datos relacional no funcionarán. En su lugar, puede utilizar la [funcionalidad TTL nativa de DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) para eliminar automáticamente los registros de los lotes antiguos.

Si definió su tabla de DynamoDB con un atributo `ttl`, puede definir parámetros de configuración para indicarle a Laravel cómo podar registros por lotes. El valor de configuración `queue.batching.ttl_attribute` define el nombre del atributo que contiene el TTL, mientras que el valor de configuración `queue.batching.ttl` define la cantidad de segundos después de los cuales se puede eliminar un registro por lotes de la tabla de DynamoDB, en relación con la última vez que se actualizó el registro:

```php
'batching' => [
    'driver' => env('QUEUE_BATCHING_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'job_batches',
    'ttl_attribute' => 'ttl',
    'ttl' => 60 * 60 * 24 * 7, // 7 días
],
```

<a name="queueing-closures"></a>
## Encolar closures

En lugar de enviar una clase de trabajo a la cola, también puede enviar un cierre. Esto es excelente para tareas rápidas y simples que deben ejecutarse fuera del ciclo de solicitud actual. Al enviar cierres a la cola, el contenido del código del cierre está firmado criptográficamente para que no se pueda modificar en tránsito:

```php
use App\Models\Podcast;

$podcast = Podcast::find(1);

dispatch(function () use ($podcast) {
    $podcast->publish();
});
```

Para asignar un nombre al cierre encolado, que puede aparecer en los paneles de informes de colas y también en la salida del comando `queue:work`, puede utilizar el método `name`:

```php
dispatch(function () {
    // ...
})->name('Publish Podcast');
```

Usando el método `catch`, puede proporcionar un cierre que debe ejecutarse si el cierre de la cola no se completa exitosamente después de agotar todos los [intentos de reintento configurados](#max-job-attempts-and-timeout) de su cola:

```php
use Throwable;

dispatch(function () use ($podcast) {
    $podcast->publish();
})->catch(function (Throwable $e) {
    // This job has failed...
});
```

> [!WARNING]
> Dado que las devoluciones de llamada `catch` son serializadas y ejecutadas posteriormente por la cola de Laravel, no debe usar la variable `$this` dentro de las devoluciones de llamada `catch`.

<a name="running-the-queue-worker"></a>
## Ejecución del trabajador de cola

<a name="the-queue-work-command"></a>
### El comando `queue:work`

Laravel incluye un comando Artisan que iniciará un trabajador en cola y procesará nuevos trabajos a medida que se inserten en la cola. Puede ejecutar el trabajador usando el comando `queue:work` Artisan. Tenga en cuenta que una vez que se haya iniciado el comando `queue:work`, continuará ejecutándose hasta que se detenga manualmente o cierre su terminal:

```shell
php artisan queue:work
```

> [!NOTE]
> Para mantener el proceso `queue:work` ejecutándose permanentemente en segundo plano, debe utilizar un monitor de proceso como [Supervisor](#supervisor-configuration) para asegurarse de que el trabajador de la cola no deje de ejecutarse.

Puede incluir el indicador `-v` al invocar el comando `queue:work` si desea que los ID de trabajo procesados, los nombres de conexión y los nombres de cola se incluyan en la salida del comando:

```shell
php artisan queue:work -v
```

Recuerde, los trabajadores de la cola son procesos de larga duración y almacenan el estado de la aplicación iniciada en la memoria. Como resultado, no notarán cambios en su código base una vez iniciados. Por lo tanto, durante el proceso de implementación, asegúrese de [reiniciar sus trabajadores de cola](#queue-workers-and-deployment). Además, recuerde que cualquier estado estático creado o modificado por su aplicación no se restablecerá automáticamente entre trabajos.

Alternativamente, puede ejecutar el comando `queue:listen`. Al utilizar el comando `queue:listen`, no es necesario reiniciar manualmente el trabajador cuando desee recargar el código actualizado o restablecer el estado de la aplicación; sin embargo, este comando es significativamente menos eficiente que el comando `queue:work`:

```shell
php artisan queue:listen
```

<a name="running-multiple-queue-workers"></a>
#### Ejecución de múltiples trabajadores de cola

Para asignar varios trabajadores a una cola y procesar trabajos al mismo tiempo, simplemente debe iniciar varios procesos `queue:work`. Esto se puede hacer localmente a través de múltiples pestañas en su terminal o en producción usando los ajustes de configuración de su administrador de procesos. [Cuando se utiliza Supervisor](#supervisor-configuration), puede utilizar el valor de configuración `numprocs`.

<a name="specifying-the-connection-queue"></a>
#### Especificación de la conexión y la cola

También puede especificar qué conexión de cola debe utilizar el trabajador. El nombre de la conexión pasado al comando `work` debe corresponder a una de las conexiones definidas en su archivo de configuración `config/queue.php`:

```shell
php artisan queue:work redis
```

De forma predeterminada, el comando `queue:work` solo procesa trabajos para la cola predeterminada en una conexión determinada. Sin embargo, puede personalizar aún más su trabajador de cola procesando solo colas particulares para una conexión determinada. Por ejemplo, si todos sus correos electrónicos se procesan en una cola `emails` en su conexión de cola `redis`, puede emitir el siguiente comando para iniciar un trabajador que solo procese esa cola:

```shell
php artisan queue:work redis --queue=emails
```

<a name="processing-a-specified-number-of-jobs"></a>
#### Procesar un número específico de trabajos

La opción `--once` se puede utilizar para indicarle al trabajador que solo procese un único trabajo de la cola:

```shell
php artisan queue:work --once
```

La opción `--max-jobs` se puede utilizar para indicarle al trabajador que procese la cantidad dada de trabajos y luego salga. Esta opción puede ser útil cuando se combina con [Supervisor](#supervisor-configuration) para que sus trabajadores se reinicien automáticamente después de procesar una cantidad determinada de trabajos, liberando cualquier memoria que puedan haber acumulado:

```shell
php artisan queue:work --max-jobs=1000
```

<a name="processing-all-queued-jobs-then-exiting"></a>
#### Procesar todos los trabajos en cola y luego salir

La opción `--stop-when-empty` se puede utilizar para indicarle al trabajador que procese todos los trabajos y luego salga correctamente. Esta opción puede resultar útil al procesar colas de Laravel dentro de un contenedor Docker si desea cerrar el contenedor después de que la cola esté vacía:

```shell
php artisan queue:work --stop-when-empty
```

<a name="processing-jobs-for-a-given-number-of-seconds"></a>
#### Procesamiento de trabajos durante un número determinado de segundos

La opción `--max-time` se puede utilizar para indicarle al trabajador que procese trabajos durante la cantidad de segundos especificada y luego salga. Esta opción puede ser útil cuando se combina con [Supervisor](#supervisor-configuration) para que sus trabajadores se reinicien automáticamente después de procesar trabajos durante un período de tiempo determinado, liberando cualquier memoria que puedan haber acumulado:

```shell
# Process jobs for one hour and then exit...
php artisan queue:work --max-time=3600
```

<a name="worker-sleep-duration"></a>
#### Duración de suspensión del trabajador

Cuando haya trabajos disponibles en la cola, el trabajador seguirá procesando los trabajos sin demora entre trabajos. Sin embargo, la opción `sleep` determina cuántos segundos "dormirá" el trabajador si no hay trabajos disponibles. Por supuesto, mientras duerme, el trabajador no procesará ningún trabajo nuevo:

```shell
php artisan queue:work --sleep=3
```

<a name="maintenance-mode-queues"></a>
#### Modo de mantenimiento y colas

Mientras su aplicación esté en [modo de mantenimiento](/docs/{{version}}/configuration#maintenance-mode), no se manejarán trabajos en cola. Los trabajos continuarán manejándose normalmente una vez que la aplicación salga del modo de mantenimiento.

Para obligar a los trabajadores de su cola a procesar trabajos incluso si el modo de mantenimiento está habilitado, puede usar la opción `--force`:

```shell
php artisan queue:work --force
```

<a name="resource-considerations"></a>
#### Consideraciones de recursos

La opción `--memory` especifica el límite de memoria en megabytes al que debe salir el trabajador. Por defecto, este límite es de 128 megas. También puede especificar un porcentaje del `memory_limit` configurado en PHP:

```shell
php artisan queue:work --memory=60%
```

Los límites basados en porcentajes requieren que el valor `memory_limit` de PHP sea finito. Si el límite de memoria de PHP es ilimitado (`-1`), utilice en su lugar un límite en megabytes. Un monitor de procesos como [Supervisor](#supervisor-configuration) puede reiniciar automáticamente al trabajador cuando termine.

Los trabajadores de cola en modo daemon no "reinician" el framework antes de procesar cada trabajo. Por lo tanto, debe liberar todos los recursos pesados después de que se complete cada trabajo. Por ejemplo, si está haciendo [manipulación de imágenes](/docs/{{version}}/images) con [biblioteca GD](https://www.php.net/manual/en/book.image.php), debe liberar la memoria con `imagedestroy` cuando haya terminado de procesar la imagen.

<a name="queue-priorities"></a>
### Prioridades de cola

A veces puede que desee priorizar la forma en que se procesan sus colas. Por ejemplo, en el archivo de configuración `config/queue.php`, puede establecer en `low` la `queue` predeterminada de su conexión `redis`. Sin embargo, en ocasiones puede que desee enviar un trabajo a una cola de prioridad `high`, como se muestra a continuación:

```php
dispatch((new Job)->onQueue('high'));
```

Para iniciar un trabajador que verifique que todos los trabajos de la cola `high` se procesan antes de continuar con cualquier trabajo en la cola `low`, pase una lista delimitada por comas de nombres de cola al comando `work`:

```shell
php artisan queue:work --queue=high,low
```

<a name="queue-workers-and-deployment"></a>
### Trabajadores en cola y despliegue

Dado que los trabajadores de la cola son procesos de larga duración, no notarán cambios en su código sin ser reiniciados. Por lo tanto, la forma más sencilla de implementar una aplicación utilizando trabajadores en cola es reiniciarlos durante el proceso de implementación. Puede reiniciar de forma ordenada a todos los trabajadores emitiendo el comando `queue:restart`:

```shell
php artisan queue:restart
```

Este comando indicará a todos los trabajadores de cola que finalicen de forma ordenada después de procesar el trabajo actual, para que no se pierda ningún trabajo pendiente. Como los trabajadores de cola finalizarán al ejecutarse el comando `queue:restart`, debe ejecutar un administrador de procesos como [Supervisor](#supervisor-configuration) para que los reinicie automáticamente.

> [!NOTE]
> La cola utiliza [cache](/docs/{{version}}/cache) para almacenar señales de reinicio, por lo que debe verificar que un controlador de caché esté configurado correctamente para su aplicación antes de usar esta función.

<a name="reacting-to-worker-signals"></a>
### Reaccionar a las señales de los trabajadores

Cuando un trabajador de la cola recibe una señal de terminación como `SIGQUIT`, `SIGTERM` o `SIGINT` mientras procesa un trabajo, el trabajador finalizará su trabajo actual antes de salir. Sin embargo, es posible que su trabajo deba reaccionar a la señal antes de que su servidor u orquestador de contenedores detenga el proceso. Por ejemplo, es posible que un trabajo de importación de larga duración deba dejar de extraer nuevos registros y guardar su progreso actual.

Para reaccionar a las señales de los trabajadores desde un trabajo, implemente la interfaz `Illuminate\Contracts\Queue\Interruptible` y defina un método `interrupted` en su trabajo. El número de señal recibido por el trabajador se pasará al método `interrupted`:

```php
<?php

namespace App\Jobs;

use App\Models\Import;
use Illuminate\Contracts\Queue\Interruptible;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class ImportProducts implements ShouldQueue, Interruptible
{
    use Queueable;

    protected bool $shouldStop = false;

    /**
     * Crear una nueva instancia de trabajo
     */
    public function __construct(
        public Import $import,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        foreach ($this->import->pendingRows() as $row) {
            if ($this->shouldStop) {
                break;
            }

            // Import the product row...
        }

        $this->import->saveProgress();
    }

    /**
     * Manejar una señal recibida por el trabajador de la cola
     */
    public function interrupted(int $signal): void
    {
        $this->shouldStop = true;
    }
}
```

El método `interrupted` solo se invoca cuando el trabajador recibe una señal de proceso mientras el trabajo está en ejecución. No sustituye a los [tiempos de espera](#worker-timeouts) ni al [método `failed`](#cleaning-up-after-failed-jobs) del trabajo.

<a name="job-expirations-and-timeouts"></a>
### Vencimientos y tiempos de espera de trabajos

<a name="job-expiration"></a>
#### Vencimiento del trabajo

En su archivo de configuración `config/queue.php`, cada conexión de cola define una opción `retry_after`. Esta opción especifica cuántos segundos debe esperar la conexión de la cola antes de volver a intentar un trabajo que se está procesando. Por ejemplo, si el valor de `retry_after` se establece en `90`, el trabajo se devolverá a la cola si se ha estado procesando durante 90 segundos sin liberarse ni eliminarse. Normalmente, debe establecer el valor `retry_after` en el número máximo de segundos que sus trabajos deberían tardar razonablemente en completar el procesamiento.

> [!WARNING]
> La única conexión de cola que no contiene un valor `retry_after` es Amazon SQS. SQS volverá a intentar el trabajo según [Tiempo de espera de visibilidad predeterminado](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/AboutVT.html) que se administra dentro de la consola de AWS.

<a name="worker-timeouts"></a>
#### Tiempos de espera de los trabajadores

El comando `queue:work` Artisan expone una opción `--timeout`. De forma predeterminada, el valor `--timeout` es 60 segundos. Si un trabajo se procesa durante más tiempo que el número de segundos especificado por el valor de tiempo de espera, el trabajador que procesa el trabajo saldrá con un error. Normalmente, un [administrador de procesos configurado en su servidor](#supervisor-configuration) reiniciará automáticamente al trabajador:

```shell
php artisan queue:work --timeout=60
```

La opción de configuración `retry_after` y la opción CLI `--timeout` son diferentes, pero funcionan juntas para garantizar que los trabajos no se pierdan y que los trabajos solo se procesen correctamente una vez.

> [!WARNING]
> El valor `--timeout` siempre debe ser al menos varios segundos más corto que su valor de configuración `retry_after`. Esto garantizará que un trabajador que procesa un trabajo congelado siempre finalice antes de volver a intentarlo. Si su opción `--timeout` es más larga que su valor de configuración `retry_after`, sus trabajos pueden procesarse dos veces.

<a name="pausing-and-resuming-queue-workers"></a>
### Pausar y reanudar trabajadores en cola

En ocasiones, es posible que necesite impedir temporalmente que un trabajador de la cola procese nuevos trabajos sin detenerlo por completo. Por ejemplo, es posible que desee pausar el procesamiento de trabajos durante el mantenimiento del sistema. Laravel proporciona los comandos Artisan `queue:pause` y `queue:continue` para pausar y reanudar los trabajadores de la cola.

Para pausar una cola específica, proporcione el nombre de la conexión de la cola y el nombre de la cola:

```shell
php artisan queue:pause database:default
```

En este ejemplo, `database` es el nombre de la conexión de la cola y `default` es el nombre de la cola. Una vez que se pausa una cola, cualquier trabajador que procese trabajos de esa cola continuará terminando su trabajo actual, pero no retomará ningún trabajo nuevo hasta que se reanude la cola.

Para pausar el procesamiento de trabajos para cada cola en cada conexión, use la opción `--all`:

```shell
php artisan queue:pause --all
```

Para reanudar el procesamiento de trabajos en una cola en pausa, utilice el comando `queue:continue`:

```shell
php artisan queue:continue database:default
```

Para reanudar el procesamiento de trabajos para cada cola en cada conexión, use la opción `--all` con el comando `queue:resume`:

```shell
php artisan queue:resume --all
```

Después de reanudar una cola, los trabajadores comenzarán a procesar nuevos trabajos de esa cola inmediatamente. Reanudar todas las colas no reanuda las colas que se pausaron individualmente. Tenga en cuenta que pausar una cola no detiene el proceso del trabajador en sí; solo evita que el trabajador procese nuevos trabajos de la cola especificada.

<a name="worker-restart-and-pause-signals"></a>
#### Señales de reinicio y pausa del trabajador

De forma predeterminada, los trabajadores de la cola sondean el controlador de caché para detectar señales de reinicio y pausa en cada iteración del trabajo. Si bien este sondeo es esencial para responder a los comandos `queue:restart` y `queue:pause`, introduce una pequeña sobrecarga de rendimiento.

Si necesita optimizar el rendimiento y no necesita estas funciones de interrupción, puede desactivar este sondeo globalmente llamando al método `withoutInterruptionPolling` en la fachada `Queue`. Normalmente, esto se debe hacer en el método `boot` de su `AppServiceProvider`:

```php
use Illuminate\Support\Facades\Queue;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Queue::withoutInterruptionPolling();
}
```

Como alternativa, puede desactivar por separado el sondeo de reinicio o el de pausa configurando las propiedades estáticas `$restartable` o `$pausable` de la clase `Illuminate\Queue\Worker`:

```php
use Illuminate\Queue\Worker;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Worker::$restartable = false;
    Worker::$pausable = false;
}
```

> [!WARNING]
> Cuando el sondeo de interrupción está deshabilitado, los trabajadores no responderán a los comandos `queue:restart` o `queue:pause` (según las funciones que estén deshabilitadas).

<a name="supervisor-configuration"></a>
## Configuración del supervisor

En producción, necesita una forma de mantener en ejecución sus procesos `queue:work`. Un proceso `queue:work` puede dejar de ejecutarse por diversos motivos, como un tiempo de espera excedido del trabajador o la ejecución del comando `queue:restart`.

Por este motivo, necesita configurar un monitor de procesos que pueda detectar cuándo salen sus procesos `queue:work` y reiniciarlos automáticamente. Además, los monitores de procesos pueden permitirle especificar cuántos procesos `queue:work` desea ejecutar simultáneamente. Supervisor es un monitor de procesos comúnmente utilizado en entornos Linux y discutiremos cómo configurarlo en la siguiente documentación.

<a name="installing-supervisor"></a>
#### Instalación de Supervisor

Supervisor es un monitor de procesos para el sistema operativo Linux y reiniciará automáticamente sus procesos `queue:work` si fallan. Para instalar Supervisor en Ubuntu, puede usar el siguiente comando:

```shell
sudo apt-get install supervisor
```

> [!NOTE]
> Si configurar y administrar Supervisor usted mismo le parece abrumador, considere usar [Laravel Cloud](https://cloud.laravel.com), que proporciona una plataforma completamente administrada para ejecutar trabajadores de cola de Laravel.

<a name="configuring-supervisor"></a>
#### Configurar supervisor

Los archivos de configuración del supervisor normalmente se almacenan en el directorio `/etc/supervisor/conf.d`. Dentro de este directorio, puede crear cualquier número de archivos de configuración que indiquen al supervisor cómo se deben monitorear sus procesos. Por ejemplo, creemos un archivo `laravel-worker.conf` que inicia y monitorea los procesos `queue:work`:

```ini
[program:laravel-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /home/forge/app.com/artisan queue:work --sleep=3 --tries=3 --max-time=3600
autostart=true
autorestart=true
stopasgroup=true
killasgroup=true
user=forge
numprocs=8
redirect_stderr=true
stdout_logfile=/home/forge/app.com/worker.log
stopwaitsecs=3600
```

En este ejemplo, la directiva `numprocs` indicará a Supervisor que ejecute ocho procesos `queue:work` y los supervise todos, reiniciándolos automáticamente si fallan. Debe cambiar la directiva `command` de la configuración para reflejar la conexión de cola deseada y las opciones del trabajador.

> [!WARNING]
> Debe asegurarse de que el valor de `stopwaitsecs` sea mayor que la cantidad de segundos consumidos por el trabajo de ejecución más larga. De lo contrario, Supervisor puede finalizar el trabajo antes de que termine de procesarse.

<a name="starting-supervisor"></a>
#### Inicio de Supervisor

Una vez creado el archivo de configuración, puede actualizar la configuración del Supervisor e iniciar los procesos usando los siguientes comandos:

```shell
sudo supervisorctl reread

sudo supervisorctl update

sudo supervisorctl start "laravel-worker:*"
```

Para obtener más información sobre Supervisor, consulte la [documentación de Supervisor](http://supervisord.org/index.html).

<a name="dealing-with-failed-jobs"></a>
## Trabajos fallidos

A veces, los trabajos en cola fallarán. ¡No se preocupe, las cosas no siempre salen según lo planeado! Laravel incluye una forma conveniente de [especificar el número máximo de veces que se debe intentar un trabajo](#max-job-attempts-and-timeout). Después de que un trabajo asincrónico haya superado este número de intentos, se insertará en la tabla de base de datos `failed_jobs`. [Trabajos enviados sincrónicamente](/docs/{{version}}/queues#synchronous-dispatching) que fallan no se almacenan en esta tabla y la aplicación maneja inmediatamente sus excepciones.

Por lo general, ya está presente una migración para crear la tabla `failed_jobs` en las nuevas aplicaciones de Laravel. Sin embargo, si su aplicación no contiene una migración para esta tabla, puede usar el comando `make:queue-failed-table` para crear la migración:

```shell
php artisan make:queue-failed-table

php artisan migrate
```

Al ejecutar un proceso [trabajador de cola](#running-the-queue-worker), puede especificar la cantidad máxima de veces que se debe intentar un trabajo usando la opción `--tries` en el comando `queue:work`. Si no especifica un valor para la opción `--tries`, los trabajos solo se intentarán una vez o tantas veces como especifique el atributo `Tries` de la clase de trabajo:

```shell
php artisan queue:work redis --tries=3
```

Usando la opción `--backoff`, puede especificar cuántos segundos debe esperar Laravel antes de volver a intentar un trabajo que ha encontrado una excepción. De forma predeterminada, un trabajo se devuelve inmediatamente a la cola para que se pueda intentar nuevamente:

```shell
php artisan queue:work redis --tries=3 --backoff=3
```

Si desea configurar, para cada trabajo, cuántos segundos debe esperar Laravel antes de volver a intentarlo tras una excepción, puede usar el atributo `Backoff` en la clase del trabajo:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Backoff;

#[Backoff(3)]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

Si necesita una lógica más compleja para determinar el tiempo de espera del trabajo, puede definir un método `backoff` en su clase de trabajo:

```php
/**
 * Calcular el número de segundos de espera antes de reintentar el trabajo
 */
public function backoff(): int
{
    return 3;
}
```

Puede configurar fácilmente backoffs «exponenciales» definiendo un arreglo de valores de backoff. En este ejemplo, el retraso será de 1 segundo para el primer reintento, 5 segundos para el segundo, 10 segundos para el tercero y 10 segundos para cada reintento posterior si quedan más intentos:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\Backoff;

#[Backoff([1, 5, 10])]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

> [!NOTE]
> Al utilizar Amazon SQS, el tiempo de espera antes de reintentar un trabajo puede ser de hasta 12 horas.

<a name="cleaning-up-after-failed-jobs"></a>
### Limpieza después de trabajos fallidos

Cuando falla un trabajo en particular, es posible que desee enviar una alerta a sus usuarios o revertir cualquier acción que el trabajo haya completado parcialmente. Para lograr esto, puede definir un método `failed` en su clase de trabajo. La instancia `Throwable` que provocó que el trabajo fallara se pasará al método `failed`:

```php
<?php

namespace App\Jobs;

use App\Models\Podcast;
use App\Services\AudioProcessor;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;
use Throwable;

class ProcessPodcast implements ShouldQueue
{
    use Queueable;

    /**
     * Crear una nueva instancia de trabajo
     */
    public function __construct(
        public Podcast $podcast,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(AudioProcessor $processor): void
    {
        // Procesar el podcast subido
    }

    /**
     * Manejar un fallo del trabajo
     */
    public function failed(?Throwable $exception): void
    {
        // Enviar notificación al usuario del fallo, entre otros
    }
}
```

> [!WARNING]
> Se crea una nueva instancia del trabajo antes de invocar el método `failed`; por lo tanto, se perderá cualquier modificación de propiedad de clase que pueda haber ocurrido dentro del método `handle`.

Un trabajo fallido no es necesariamente aquel que encontró una excepción no controlada. También se puede considerar fallido un trabajo cuando ha agotado todos sus intentos permitidos. Estos intentos se pueden consumir de varias maneras:

<div class="content-list" markdown="1">

- El trabajo expiró.
- El trabajo encuentra una excepción no controlada durante la ejecución.
- El trabajo se devuelve a la cola de forma manual o mediante un middleware.

</div>

Si el último intento falla debido a una excepción lanzada durante la ejecución del trabajo, esa excepción se pasará al método `failed` del trabajo. Sin embargo, si el trabajo falla porque ha alcanzado el número máximo de intentos permitidos, `$exception` será una instancia de `Illuminate\Queue\MaxAttemptsExceededException`. De manera similar, si el trabajo falla debido a que se excede el tiempo de espera configurado, `$exception` será una instancia de `Illuminate\Queue\TimeoutExceededException`.

<a name="retrying-failed-jobs"></a>
### Reintentar trabajos fallidos

Para ver todos los trabajos fallidos que se han insertado en su tabla de base de datos `failed_jobs`, puede usar el comando `queue:failed` Artisan:

```shell
php artisan queue:failed
```

El comando `queue:failed` enumerará el ID del trabajo, la conexión, la cola, el tiempo de falla y otra información sobre el trabajo. El ID del trabajo se puede utilizar para volver a intentar el trabajo fallido. Por ejemplo, para volver a intentar un trabajo fallido que tiene un ID de `ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece`, emita el siguiente comando:

```shell
php artisan queue:retry ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece
```

Si es necesario, puede pasar múltiples ID al comando:

```shell
php artisan queue:retry ce7bb17c-cdd8-41f0-a8ec-7b4fef4e5ece 91401d2c-0784-4f43-824c-34f94a33c24d
```

También puede volver a intentar todos los trabajos fallidos para una cola en particular:

```shell
php artisan queue:retry --queue=name
```

Para volver a intentar todos los trabajos fallidos, ejecute el comando `queue:retry` y pase `all` como ID:

```shell
php artisan queue:retry all
```

Si desea eliminar un trabajo fallido, puede utilizar el comando `queue:forget`:

```shell
php artisan queue:forget 91401d2c-0784-4f43-824c-34f94a33c24d
```

> [!NOTE]
> Cuando utilice [Horizon](/docs/{{version}}/horizon), debe utilizar el comando `horizon:forget` para eliminar un trabajo fallido en lugar del comando `queue:forget`.

Para eliminar todos sus trabajos fallidos de la tabla `failed_jobs`, puede usar el comando `queue:flush`:

```shell
php artisan queue:flush
```

El comando `queue:flush` elimina todos los registros de trabajos fallidos de su cola, sin importar la antigüedad del trabajo fallido. Puede usar la opción `--hours` para eliminar solo trabajos que fallaron hace una determinada cantidad de horas o antes:

```shell
php artisan queue:flush --hours=48
```

<a name="ignoring-missing-models"></a>
### Ignorar los modelos faltantes

Al inyectar un modelo de Eloquent en un trabajo, el modelo se serializa automáticamente antes de colocarse en la cola y volver a recuperarse de la base de datos cuando se procesa el trabajo. Sin embargo, si el modelo se eliminó mientras el trabajo esperaba ser procesado por un trabajador, su trabajo puede fallar con un `ModelNotFoundException`.

Para mayor comodidad, puede optar por eliminar automáticamente los trabajos a los que les faltan modelos utilizando el atributo `DeleteWhenMissingModels` en su clase de trabajo. Cuando este atributo está presente, Laravel descartará silenciosamente el trabajo sin generar una excepción:

```php
<?php

namespace App\Jobs;

use Illuminate\Queue\Attributes\DeleteWhenMissingModels;

#[DeleteWhenMissingModels]
class ProcessPodcast implements ShouldQueue
{
    // ...
}
```

<a name="pruning-failed-jobs"></a>
### Poda de trabajos fallidos

Puede podar los registros en la tabla `failed_jobs` de su aplicación invocando el comando `queue:prune-failed` Artisan:

```shell
php artisan queue:prune-failed
```

De forma predeterminada, se eliminarán todos los registros de trabajos fallidos que tengan más de 24 horas. Si proporciona la opción `--hours` al comando, solo se conservarán los registros de trabajo fallidos que se insertaron dentro de las últimas N horas. Por ejemplo, el siguiente comando eliminará todos los registros de trabajos fallidos que se insertaron hace más de 48 horas:

```shell
php artisan queue:prune-failed --hours=48
```

<a name="storing-failed-jobs-in-dynamodb"></a>
### Almacenamiento de trabajos fallidos en DynamoDB

Laravel también brinda soporte para almacenar los registros de trabajos fallidos en [DinamoDB](https://aws.amazon.com/dynamodb) en lugar de una tabla de base de datos relacional. Sin embargo, debe crear manualmente una tabla de DynamoDB para almacenar todos los registros de trabajos fallidos. Normalmente, esta tabla debe denominarse `failed_jobs`, pero debe nombrar la tabla según el valor de configuración `queue.failed.table` dentro del archivo de configuración `queue` de su aplicación.

La tabla `failed_jobs` debe tener una clave de partición primaria de cadena denominada `application` y una clave de clasificación primaria de cadena denominada `uuid`. La parte `application` de la clave contendrá el nombre de su aplicación según lo definido por el valor de configuración `name` dentro del archivo de configuración `app` de su aplicación. Dado que el nombre de la aplicación es parte de la clave de la tabla de DynamoDB, puede usar la misma tabla para almacenar trabajos fallidos para múltiples aplicaciones de Laravel.

Además, asegúrese de instalar AWS SDK para que su aplicación Laravel pueda comunicarse con Amazon DynamoDB:

```shell
composer require aws/aws-sdk-php
```

A continuación, establezca el valor de la opción de configuración `queue.failed.driver` en `dynamodb`. Además, debe definir las opciones de configuración `key`, `secret` y `region` dentro de la matriz de configuración del trabajo fallido. Estas opciones se utilizarán para autenticarse con AWS. Cuando se utiliza el controlador `dynamodb`, la opción de configuración `queue.failed.database` no es necesaria:

```php
'failed' => [
    'driver' => env('QUEUE_FAILED_DRIVER', 'dynamodb'),
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => 'failed_jobs',
],
```

<a name="disabling-failed-job-storage"></a>
### Deshabilitar el almacenamiento de trabajos fallidos

Puede indicarle a Laravel que descarte los trabajos fallidos sin almacenarlos estableciendo el valor de la opción de configuración `queue.failed.driver` en `null`. Normalmente, esto se puede lograr mediante la variable de entorno `QUEUE_FAILED_DRIVER`:

```ini
QUEUE_FAILED_DRIVER=null
```

<a name="failed-job-events"></a>
### Eventos de trabajo fallidos

Si desea registrar un listener de eventos que se invocará cuando falle un trabajo, puede utilizar el método `failing` de la fachada `Queue`. Por ejemplo, podemos adjuntar un cierre a este evento desde el método `boot` del `AppServiceProvider` que se incluye con Laravel:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Queue;
use Illuminate\Support\ServiceProvider;
use Illuminate\Queue\Events\JobFailed;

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
        Queue::failing(function (JobFailed $event) {
            // $event->connectionName
            // $event->job
            // $event->exception
        });
    }
}
```

<a name="clearing-jobs-from-queues"></a>
## Borrar trabajos de colas

> [!NOTE]
> Cuando utilice [Horizon](/docs/{{version}}/horizon), debe utilizar el comando `horizon:clear` para borrar trabajos de la cola en lugar del comando `queue:clear`.

Si desea eliminar todos los trabajos de la cola predeterminada de la conexión predeterminada, puede hacerlo usando el comando `queue:clear` Artisan:

```shell
php artisan queue:clear
```

También puede proporcionar el argumento `connection` y la opción `queue` para eliminar trabajos de una conexión y cola específicas:

```shell
php artisan queue:clear redis --queue=emails
```

> [!WARNING]
> La eliminación de trabajos de las colas solo está disponible para los controladores de colas de bases de datos, SQS y Redis. Además, el proceso de eliminación de mensajes SQS tarda hasta 60 segundos, por lo que es posible que también se eliminen los trabajos enviados a la cola SQS hasta 60 segundos después de borrar la cola.

<a name="monitoring-your-queues"></a>
## Monitoreando sus colas

Si su cola recibe una afluencia repentina de trabajos, podría verse abrumada, lo que provocaría un largo tiempo de espera para que se completen los trabajos. Si lo desea, Laravel puede alertarle cuando el recuento de trabajos en cola supere un umbral específico.

Para comenzar, debe programar el comando `queue:monitor` para que se [ejecute cada minuto](/docs/{{version}}/scheduling). El comando acepta los nombres de las colas que desea monitorear, así como el umbral de recuento de trabajos deseado:

```shell
php artisan queue:monitor redis:default,redis:deployments --max=100
```

Programar este comando por sí solo no es suficiente para activar una notificación que le avise del estado desbordado de la cola. Cuando el comando encuentra una cola que tiene un recuento de trabajos que excede su umbral, se enviará un evento `Illuminate\Queue\Events\QueueBusy`. Puede escuchar este evento dentro del `AppServiceProvider` de su aplicación para enviarle una notificación a usted o a su equipo de desarrollo:

```php
use App\Notifications\QueueHasLongWaitTime;
use Illuminate\Queue\Events\QueueBusy;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Notification;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Event::listen(function (QueueBusy $event) {
        Notification::route('mail', 'dev@example.com')
            ->notify(new QueueHasLongWaitTime(
                $event->connectionName,
                $event->queue,
                $event->size
            ));
    });
}
```

<a name="testing"></a>
## Pruebas

Al probar el código que envía trabajos, es posible que desee indicarle a Laravel que no ejecute el trabajo en sí, ya que el código del trabajo se puede probar directamente y por separado del código que lo envía. Por supuesto, para probar el trabajo en sí, puede crear una instancia de trabajo e invocar el método `handle` directamente en su prueba.

Puede utilizar el método `fake` de la fachada `Queue` para evitar que los trabajos en cola se envíen a la cola. Después de llamar al método `fake` de la fachada `Queue`, puede afirmar que la aplicación intentó enviar trabajos a la cola:

```php tab=Pest
<?php

use App\Jobs\AnotherJob;
use App\Jobs\ShipOrder;
use Illuminate\Support\Facades\Queue;

test('orders can be shipped', function () {
    Queue::fake();

    // Realizar el envío del pedido

    // Afirmar que no se insertaron trabajos
    Queue::assertNothingPushed();

    // Assert a job was pushed to a given queue...
    Queue::assertPushedOn('queue-name', ShipOrder::class);

    // Assert a job was pushed
    Queue::assertPushed(ShipOrder::class);

    // Assert a job was pushed exactly once...
    Queue::assertPushedOnce(ShipOrder::class);

    // Assert a job was pushed twice...
    Queue::assertPushedTimes(ShipOrder::class, 2);

    // Assert a job was not pushed...
    Queue::assertNotPushed(AnotherJob::class);

    // Assert that a closure was pushed to the queue...
    Queue::assertClosurePushed();

    // Assert that a closure was not pushed...
    Queue::assertClosureNotPushed();

    // Assert the total number of jobs that were pushed...
    Queue::assertCount(3);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Jobs\AnotherJob;
use App\Jobs\ShipOrder;
use Illuminate\Support\Facades\Queue;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_orders_can_be_shipped(): void
    {
        Queue::fake();

        // Realizar el envío del pedido

        // Afirmar que no se insertaron trabajos
        Queue::assertNothingPushed();

        // Assert a job was pushed to a given queue...
        Queue::assertPushedOn('queue-name', ShipOrder::class);

        // Assert a job was pushed
        Queue::assertPushed(ShipOrder::class);

        // Assert a job was pushed exactly once...
        Queue::assertPushedOnce(ShipOrder::class);

        // Assert a job was pushed twice...
        Queue::assertPushedTimes(ShipOrder::class, 2);

        // Assert a job was not pushed...
        Queue::assertNotPushed(AnotherJob::class);

        // Assert that a closure was pushed to the queue...
        Queue::assertClosurePushed();

        // Assert that a closure was not pushed...
        Queue::assertClosureNotPushed();

        // Assert the total number of jobs that were pushed...
        Queue::assertCount(3);
    }
}
```

Puede pasar un closure a los métodos `assertPushed`, `assertNotPushed`, `assertClosurePushed` o `assertClosureNotPushed` para afirmar que se envió un trabajo que pasa una "prueba de veracidad" determinada. Si se envió al menos un trabajo que pasa la prueba de veracidad dada, entonces la afirmación será exitosa:

```php
use Illuminate\Queue\CallQueuedClosure;

Queue::assertPushed(function (ShipOrder $job) use ($order) {
    return $job->order->id === $order->id;
});

Queue::assertClosurePushed(function (CallQueuedClosure $job) {
    return $job->name === 'validate-order';
});
```

Alternativamente, puede pasar una matriz de valores de propiedad esperados como segundo argumento de `assertPushed` o `assertNotPushed`, o como tercer argumento de `assertPushedOn`:

```php
Queue::assertPushed(ShipOrder::class, ['order' => $order]);

Queue::assertPushedOn('shipping', ShipOrder::class, ['order' => $order]);
```

Todas las propiedades especificadas deben coincidir. Los valores se comparan mediante igualdad estricta, mientras que los modelos Eloquent se comparan mediante su método `is`. Los métodos `assertDispatched`, `assertNotDispatched`, `assertDispatchedSync` y `assertDispatchedAfterResponse` de la fachada `Bus` también aceptan una matriz de valores de propiedad esperados como segundo argumento.

<a name="faking-a-subset-of-jobs"></a>
### Fingir un subconjunto de trabajos

Si solo necesita simular trabajos específicos y permitir que los demás se ejecuten normalmente, puede pasar al método `fake` los nombres de clase de los trabajos que deben simularse:

```php tab=Pest
test('orders can be shipped', function () {
    Queue::fake([
        ShipOrder::class,
    ]);

    // Realizar el envío del pedido

    // Afirmar que un trabajo se insertó dos veces
    Queue::assertPushedTimes(ShipOrder::class, 2);
});
```

```php tab=PHPUnit
public function test_orders_can_be_shipped(): void
{
    Queue::fake([
        ShipOrder::class,
    ]);

    // Realizar el envío del pedido

    // Afirmar que un trabajo se insertó dos veces
    Queue::assertPushedTimes(ShipOrder::class, 2);
}
```

Puede falsificar todos los trabajos excepto un conjunto de trabajos específicos utilizando el método `except`:

```php
Queue::fake()->except([
    ShipOrder::class,
]);
```

<a name="testing-job-chains"></a>
### Prueba de cadenas de trabajo

Para probar las cadenas de trabajo, deberá utilizar las capacidades de falsificación de la fachada `Bus`. El método `assertChained` de la fachada `Bus` se puede utilizar para afirmar que se envió una [cadena de trabajos](/docs/{{version}}/queues#job-chaining). El método `assertChained` acepta una serie de trabajos encadenados como primer argumento:

```php
use App\Jobs\RecordShipment;
use App\Jobs\ShipOrder;
use App\Jobs\UpdateInventory;
use Illuminate\Support\Facades\Bus;

Bus::fake();

// ...

Bus::assertChained([
    ShipOrder::class,
    RecordShipment::class,
    UpdateInventory::class
]);
```

Como puede ver en el ejemplo anterior, el arreglo de trabajos encadenados puede contener los nombres de clase de los trabajos. También puede proporcionar un arreglo de instancias reales de trabajos. En ese caso, Laravel comprobará que las instancias sean de la misma clase y tengan los mismos valores de propiedad que los trabajos encadenados enviados por la aplicación:

```php
Bus::assertChained([
    new ShipOrder,
    new RecordShipment,
    new UpdateInventory,
]);
```

Puede utilizar el método `assertDispatchedWithoutChain` para afirmar que un trabajo se envió sin una cadena de trabajos:

```php
Bus::assertDispatchedWithoutChain(ShipOrder::class);
```

<a name="testing-chain-modifications"></a>
#### Prueba de modificaciones de la cadena

Si un trabajo encadenado [añade otros trabajos al inicio o al final de una cadena existente](#adding-jobs-to-the-chain), puede usar el método `assertHasChain` del trabajo para comprobar que tenga la cadena esperada de trabajos pendientes:

```php
$job = new ProcessPodcast;

$job->handle();

$job->assertHasChain([
    new TranscribePodcast,
    new OptimizePodcast,
    new ReleasePodcast,
]);
```

El método `assertDoesntHaveChain` se puede utilizar para afirmar que la cadena restante del trabajo está vacía:

```php
$job->assertDoesntHaveChain();
```

<a name="testing-chained-batches"></a>
#### Prueba de lotes encadenados

Si su cadena de trabajos [contiene un lote de trabajos](#chains-and-batches), puede afirmar que el lote encadenado coincide con sus expectativas insertando una definición `Bus::chainedBatch` dentro de su afirmación de cadena:

```php
use App\Jobs\ShipOrder;
use App\Jobs\UpdateInventory;
use Illuminate\Bus\PendingBatch;
use Illuminate\Support\Facades\Bus;

Bus::assertChained([
    new ShipOrder,
    Bus::chainedBatch(function (PendingBatch $batch) {
        return $batch->jobs->count() === 3;
    }),
    new UpdateInventory,
]);
```

<a name="testing-job-batches"></a>
### Prueba de lotes de trabajo

El método `assertBatched` de la fachada `Bus` se puede utilizar para afirmar que se envió un [lote de trabajos](/docs/{{version}}/queues#job-batching). El cierre dado al método `assertBatched` recibe una instancia de `Illuminate\Bus\PendingBatch`, que puede usarse para inspeccionar los trabajos dentro del lote:

```php
use Illuminate\Bus\PendingBatch;
use Illuminate\Support\Facades\Bus;

Bus::fake();

// ...

Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->name == 'Import CSV' &&
           $batch->jobs->count() === 10;
});
```

El método `hasJobs` permite verificar que el lote pendiente contenga los trabajos esperados. Acepta un arreglo de instancias de trabajo, nombres de clase o cierres:

```php
Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->hasJobs([
        new ProcessCsvRow(row: 1),
        new ProcessCsvRow(row: 2),
        new ProcessCsvRow(row: 3),
    ]);
});
```

Cuando se utilizan cierres, el cierre recibirá la instancia del trabajo. El tipo de trabajo esperado se inferirá de la sugerencia de tipo del cierre:

```php
Bus::assertBatched(function (PendingBatch $batch) {
    return $batch->hasJobs([
        fn (ProcessCsvRow $job) => $job->row === 1,
        fn (ProcessCsvRow $job) => $job->row === 2,
        fn (ProcessCsvRow $job) => $job->row === 3,
    ]);
});
```

Si solo necesita afirmar que un trabajo determinado se envió dentro de un lote, puede utilizar el método `assertBatchedJob`. Este método busca los trabajos en cada lote enviado, incluidos los trabajos dentro de cadenas. Al igual que el método `assertDispatched`, puede pasar un número entero para afirmar que el trabajo se incluyó en un lote un número determinado de veces, un arreglo de valores de propiedad esperados o un cierre que recibe la instancia del trabajo:

```php
Bus::assertBatchedJob(ProcessCsvRow::class, 3);

Bus::assertBatchedJob(ProcessCsvRow::class, ['row' => 1]);

Bus::assertBatchedJob(fn (ProcessCsvRow $job) => $job->row === 2);
```

Puede utilizar el método `assertBatchCount` para afirmar que se envió una cantidad determinada de lotes:

```php
Bus::assertBatchCount(3);
```

Puede utilizar `assertNothingBatched` para afirmar que no se enviaron lotes:

```php
Bus::assertNothingBatched();
```

<a name="testing-job-batch-interaction"></a>
#### Prueba de interacción entre trabajo y lote

Además, es posible que en ocasiones necesite probar la interacción de un trabajo individual con su lote subyacente. Por ejemplo, es posible que necesite probar si un trabajo canceló el procesamiento posterior de su lote. Para lograr esto, debe asignar un lote falso al trabajo mediante el método `withFakeBatch`. El método `withFakeBatch` devuelve una tupla que contiene la instancia del trabajo y el lote falso:

```php
[$job, $batch] = (new ShipOrder)->withFakeBatch();

$job->handle();

$this->assertTrue($batch->cancelled());
$this->assertEmpty($batch->added);
```

<a name="testing-job-queue-interactions"></a>
### Prueba de interacciones entre trabajos y colas

A veces, es posible que necesite probar que un trabajo en cola [se libera de nuevo en la cola](#manually-releasing-a-job). O bien, es posible que necesite comprobar que el trabajo se eliminó a sí mismo. Puede probar estas interacciones de cola creando una instancia del trabajo e invocando el método `withFakeQueueInteractions`.

Una vez que se hayan falsificado las interacciones de la cola del trabajo, puede invocar el método `handle` en el trabajo. Después de invocar el trabajo, hay varios métodos de aserción disponibles para verificar las interacciones de la cola del trabajo:

```php
use App\Exceptions\CorruptedAudioException;
use App\Jobs\ProcessPodcast;

$job = (new ProcessPodcast)->withFakeQueueInteractions();

$job->handle();

$job->assertReleased(delay: 30);
$job->assertDeleted();
$job->assertNotDeleted();
$job->assertFailed();
$job->assertFailedWith(CorruptedAudioException::class);
$job->assertNotFailed();
```

<a name="job-events"></a>
## Eventos de Trabajo

Al utilizar los métodos `before` y `after` en `Queue` [fachada](/docs/{{version}}/facades), puede especificar devoluciones de llamada que se ejecutarán antes o después de que se procese un trabajo en cola. Estas devoluciones de llamada son una gran oportunidad para realizar registros adicionales o incrementar estadísticas para un panel. Normalmente, deberías llamar a estos métodos desde el método `boot` de un [proveedor de servicios](/docs/{{version}}/providers). Por ejemplo, podemos usar el `AppServiceProvider` que se incluye con Laravel:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Queue;
use Illuminate\Support\ServiceProvider;
use Illuminate\Queue\Events\JobProcessed;
use Illuminate\Queue\Events\JobProcessing;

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
        Queue::before(function (JobProcessing $event) {
            // $event->connectionName
            // $event->job
            // $event->job->payload()
        });

        Queue::after(function (JobProcessed $event) {
            // $event->connectionName
            // $event->job
            // $event->job->payload()
        });
    }
}
```

Al utilizar el método `looping` en `Queue` [fachada](/docs/{{version}}/facades), puede especificar devoluciones de llamada que se ejecuten antes de que el trabajador intente recuperar un trabajo de una cola. Por ejemplo, puede registrar un cierre para revertir cualquier transacción que haya quedado abierta debido a un trabajo fallido anteriormente:

```php
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Queue;

Queue::looping(function () {
    while (DB::transactionLevel() > 0) {
        DB::rollBack();
    }
});
```

Laravel también envía un evento `Illuminate\Queue\Events\WorkerIdle` cuando un trabajador de la cola no puede recuperar un trabajo de la cola:

```php
use Illuminate\Queue\Events\WorkerIdle;
use Illuminate\Support\Facades\Event;

Event::listen(function (WorkerIdle $event) {
    // $event->connectionName
    // $event->queue
    // $event->workerOptions
});
```
