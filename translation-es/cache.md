# Caché

- [Introducción](#introduction)
- [Configuración](#configuration)
    - [Requisitos previos de los controladores](#driver-prerequisites)
- [Uso de la caché](#cache-usage)
    - [Obtener una instancia de caché](#obtaining-a-cache-instance)
    - [Recuperar elementos de la caché](#retrieving-items-from-the-cache)
    - [Almacenar elementos en la caché](#storing-items-in-the-cache)
    - [Ampliar el tiempo de vida de un elemento](#extending-item-lifetime)
    - [Eliminar elementos de la caché](#removing-items-from-the-cache)
    - [Memoización de la caché](#cache-memoization)
    - [La función auxiliar de caché](#the-cache-helper)
- [Etiquetas de caché](#cache-tags)
    - [Almacenar elementos de caché etiquetados](#storing-tagged-cache-items)
    - [Acceder a elementos de caché etiquetados](#accessing-tagged-cache-items)
    - [Eliminar elementos de caché etiquetados](#removing-tagged-cache-items)
- [Bloqueos atómicos](#atomic-locks)
    - [Administrar bloqueos](#managing-locks)
    - [Administrar bloqueos entre procesos](#managing-locks-across-processes)
    - [Actualizar bloqueos](#refreshing-locks)
    - [Limitación de la concurrencia](#concurrency-limiting)
- [Conmutación por error de la caché](#cache-failover)
- [Agregar controladores de caché personalizados](#adding-custom-cache-drivers)
    - [Escribir el controlador](#writing-the-driver)
    - [Registrar el controlador](#registering-the-driver)
- [Eventos](#events)

<a name="introduction"></a>
## Introducción

Algunas de las tareas de recuperación o procesamiento de datos que realiza su aplicación pueden requerir mucho uso de CPU o tardar varios segundos en completarse. Cuando esto ocurre, es habitual almacenar en caché los datos recuperados durante un tiempo para poder recuperarlos rápidamente en solicitudes posteriores de los mismos datos. Los datos almacenados en caché suelen guardarse en un almacén de datos muy rápido, como [Memcached](https://memcached.org) o [Redis](https://redis.io).

Afortunadamente, Laravel proporciona una API expresiva y unificada para diversos backends de caché, lo que le permite aprovechar su recuperación de datos rapidísima y acelerar su aplicación web.

<a name="configuration"></a>
## Configuración

El archivo de configuración de caché de su aplicación se encuentra en `config/cache.php`. En este archivo puede especificar qué almacén de caché desea utilizar de forma predeterminada en toda su aplicación. Laravel admite de forma predeterminada backends de caché populares como [Memcached](https://memcached.org), [Redis](https://redis.io), [DynamoDB](https://aws.amazon.com/dynamodb), bases de datos relacionales y discos del sistema de archivos. Además, hay disponible un controlador de caché basado en archivos, mientras que los controladores de caché `array` y `null` proporcionan backends de caché cómodos para sus pruebas automatizadas.

El archivo de configuración de caché también contiene diversas opciones adicionales que puede revisar. De forma predeterminada, Laravel está configurado para utilizar el controlador de caché `database`, que almacena los objetos en caché serializados en la base de datos de su aplicación.

<a name="driver-prerequisites"></a>
### Requisitos previos de los controladores

<a name="prerequisites-database"></a>
#### Base de datos

Cuando utilice el controlador de caché `database`, necesitará una tabla de base de datos para contener los datos de la caché. Por lo general, esta se incluye en la [migración de base de datos](/docs/{{version}}/migrations) predeterminada `0001_01_01_000001_create_cache_table.php` de Laravel; sin embargo, si su aplicación no contiene esta migración, puede utilizar el comando Artisan `make:cache-table` para crearla:

```shell
php artisan make:cache-table

php artisan migrate
```

<a name="memcached"></a>
#### Memcached

Utilizar el controlador de Memcached requiere que esté instalado el [paquete PECL de Memcached](https://pecl.php.net/package/memcached). Puede enumerar todos sus servidores de Memcached en el archivo de configuración `config/cache.php`. Este archivo ya contiene una entrada `memcached.servers` para ayudarle a empezar:

```php
'memcached' => [
    // ...

    'servers' => [
        [
            'host' => env('MEMCACHED_HOST', '127.0.0.1'),
            'port' => env('MEMCACHED_PORT', 11211),
            'weight' => 100,
        ],
    ],
],
```

Si es necesario, puede establecer la opción `host` en una ruta de socket UNIX. Si hace esto, la opción `port` debe establecerse en `0`:

```php
'memcached' => [
    // ...

    'servers' => [
        [
            'host' => '/var/run/memcached/memcached.sock',
            'port' => 0,
            'weight' => 100
        ],
    ],
],
```

<a name="redis"></a>
#### Redis

Antes de utilizar una caché de Redis con Laravel, debe instalar la extensión de PHP PhpRedis mediante PECL o instalar el paquete `predis/predis` mediante Composer. [Laravel Sail](/docs/{{version}}/sail) ya incluye esta extensión. Además, las plataformas oficiales de aplicaciones de Laravel, como [Laravel Cloud](https://cloud.laravel.com) y [Laravel Forge](https://forge.laravel.com), tienen la extensión PhpRedis instalada de forma predeterminada.

Para obtener más información sobre la configuración de Redis, consulte su [página de documentación de Laravel](/docs/{{version}}/redis#configuration).

<a name="storage"></a>
#### Almacenamiento

El controlador de caché `storage` le permite almacenar valores en caché en cualquiera de los [discos del sistema de archivos](/docs/{{version}}/filesystem) configurados en su aplicación. Esto puede ser útil cuando desea utilizar un disco existente, como un disco S3, como almacén de caché de clave / valor:

```php
'storage' => [
    'driver' => 'storage',
    'disk' => env('CACHE_STORAGE_DISK'),
    'path' => env('CACHE_STORAGE_PATH', 'framework/cache/data'),
],
```

<a name="dynamodb"></a>
#### DynamoDB

Antes de utilizar el controlador de caché [DynamoDB](https://aws.amazon.com/dynamodb), debe crear una tabla de DynamoDB para almacenar todos los datos en caché. Por lo general, esta tabla debería llamarse `cache`. Sin embargo, debe nombrar la tabla según el valor de configuración `stores.dynamodb.table` dentro del archivo de configuración `cache`. El nombre de la tabla también puede establecerse mediante la variable de entorno `DYNAMODB_CACHE_TABLE`.

Esta tabla también debe tener una clave de partición de tipo cadena con un nombre que corresponda al valor del elemento de configuración `stores.dynamodb.attributes.key` dentro del archivo de configuración `cache` de su aplicación. De forma predeterminada, la clave de partición debe llamarse `key`.

Por lo general, DynamoDB no eliminará de forma proactiva los elementos caducados de una tabla. Por lo tanto, debe [habilitar el tiempo de vida (TTL)](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/TTL.html) en la tabla. Al configurar los ajustes de TTL de la tabla, debe establecer el nombre del atributo de TTL en `expires_at`.

A continuación, instale el AWS SDK para que su aplicación de Laravel pueda comunicarse con DynamoDB:

```shell
composer require aws/aws-sdk-php
```

Además, debe asegurarse de que se proporcionen valores para las opciones de configuración del almacén de caché de DynamoDB. Por lo general, estas opciones, como `AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY`, deben definirse en el archivo de configuración `.env` de su aplicación:

```php
'dynamodb' => [
    'driver' => 'dynamodb',
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'table' => env('DYNAMODB_CACHE_TABLE', 'cache'),
    'endpoint' => env('DYNAMODB_ENDPOINT'),
],
```

<a name="mongodb"></a>
#### MongoDB

Si utiliza MongoDB, el paquete oficial `mongodb/laravel-mongodb` proporciona un controlador de caché `mongodb`, que puede configurarse mediante una conexión de base de datos `mongodb`. MongoDB admite índices TTL, que pueden utilizarse para borrar automáticamente los elementos de caché caducados.

Para obtener más información sobre la configuración de MongoDB, consulte la [documentación de Caché y bloqueos](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/cache/) de MongoDB.

<a name="cache-usage"></a>
## Uso de la caché

<a name="obtaining-a-cache-instance"></a>
### Obtener una instancia de caché

Para obtener una instancia de almacén de caché, puede utilizar la fachada `Cache`, que es la que utilizaremos en toda esta documentación. La fachada `Cache` proporciona acceso cómodo y conciso a las implementaciones subyacentes de los contratos de caché de Laravel:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Cache;

class UserController extends Controller
{
    /**
     * Mostrar una lista de todos los usuarios de la aplicación
     */
    public function index(): array
    {
        $value = Cache::get('key');

        return [
            // ...
        ];
    }
}
```

<a name="accessing-multiple-cache-stores"></a>
#### Acceder a varios almacenes de caché

Utilizando la fachada `Cache`, puede acceder a diversos almacenes de caché mediante el método `store`. La clave pasada al método `store` debe corresponder a uno de los almacenes enumerados en el arreglo de configuración `stores` de su archivo de configuración `cache`:

```php
$value = Cache::store('file')->get('foo');

Cache::store('redis')->put('bar', 'baz', 600); // 10 Minutes
```

<a name="retrieving-items-from-the-cache"></a>
### Recuperar elementos de la caché

El método `get` de la fachada `Cache` se utiliza para recuperar elementos de la caché. Si el elemento no existe en la caché, se devolverá `null`. Si lo desea, puede pasar un segundo argumento al método `get` que especifique el valor predeterminado que desea que se devuelva si el elemento no existe:

```php
$value = Cache::get('key');

$value = Cache::get('key', 'default');
```

Incluso puede pasar un closure como valor predeterminado. El resultado del closure se devolverá si el elemento especificado no existe en la caché. Pasar un closure le permite diferir la recuperación de valores predeterminados desde una base de datos u otro servicio externo:

```php
$value = Cache::get('key', function () {
    return DB::table(/* ... */)->get();
});
```

<a name="determining-item-existence"></a>
#### Determinar si existe un elemento

El método `has` puede utilizarse para determinar si un elemento existe en la caché. Este método también devolverá `false` si el elemento existe pero su valor es `null`:

```php
if (Cache::has('key')) {
    // ...
}
```

<a name="incrementing-decrementing-values"></a>
#### Incrementar / disminuir valores

Los métodos `increment` y `decrement` pueden utilizarse para ajustar el valor de elementos enteros en la caché. Ambos métodos aceptan un segundo argumento opcional que indica la cantidad en la que se incrementará o disminuirá el valor del elemento:

```php
// Inicializar el valor si no existe
Cache::add('key', 0, now()->plus(hours: 4));

// Increment or decrement the value...
Cache::increment('key');
Cache::increment('key', $amount);
Cache::decrement('key');
Cache::decrement('key', $amount);
```

<a name="retrieve-store"></a>
#### Recuperar y almacenar

A veces puede que desee recuperar un elemento de la caché, pero también almacenar un valor predeterminado si el elemento solicitado no existe. Por ejemplo, puede que desee recuperar todos los usuarios de la caché o, si no existen, recuperarlos de la base de datos y agregarlos a la caché. Puede hacerlo utilizando el método `Cache::remember`:

```php
$value = Cache::remember('users', $seconds, function () {
    return DB::table('users')->get();
});
```

Si el elemento no existe en la caché, se ejecutará la clausura pasada al método `remember` y su resultado se colocará en la caché.

Si necesita saber si el elemento se recuperó de la caché en lugar de ejecutar la clausura proporcionada, puede utilizar el método `rememberWithWarmth`. Este método devuelve un arreglo que contiene el valor en caché y un booleano que indica si el elemento estaba "warm", es decir, si se recuperó de la caché y no se resolvió desde la clausura:

```php
[$value, $warm] = Cache::rememberWithWarmth('users', $seconds, function () {
    return DB::table('users')->get();
});
```

Puede utilizar el método `rememberForever` para recuperar un elemento de la caché o almacenarlo para siempre si no existe:

```php
$value = Cache::rememberForever('users', function () {
    return DB::table('users')->get();
});
```

<a name="swr"></a>
#### Obsoleto mientras se revalida

Cuando utiliza el método `Cache::remember`, algunos usuarios pueden experimentar tiempos de respuesta lentos si el valor en caché ha caducado. Para ciertos tipos de datos, puede ser útil permitir que se sirvan datos parcialmente obsoletos mientras el valor en caché se recalcula en segundo plano, evitando que algunos usuarios experimenten tiempos de respuesta lentos mientras se calculan los valores en caché. Esto se suele denominar el patrón "stale-while-revalidate", y el método `Cache::flexible` proporciona una implementación de este patrón.

El método flexible acepta un arreglo que especifica cuánto tiempo se considera que el valor en caché está "fresco" y cuándo pasa a estar "obsoleto". El primer valor del arreglo representa el número de segundos durante los que la caché se considera fresca, mientras que el segundo valor define cuánto tiempo puede servirse como datos obsoletos antes de que sea necesario recalcularlo.

Si se realiza una solicitud dentro del período de frescura (antes del primer valor), la caché se devuelve de inmediato sin recalcularla. Si se realiza una solicitud durante el período obsoleto (entre los dos valores), el valor obsoleto se sirve al usuario y se registra una [función diferida](/docs/{{version}}/helpers#deferred-functions) para actualizar el valor en caché después de enviar la respuesta al usuario. Si se realiza una solicitud después del segundo valor, se considera que la caché ha caducado y el valor se recalcula de inmediato, lo que puede dar lugar a una respuesta más lenta para el usuario:

```php
$value = Cache::flexible('users', [5, 10], function () {
    return DB::table('users')->get();
});
```

<a name="retrieve-delete"></a>
#### Recuperar y eliminar

Si necesita recuperar un elemento de la caché y luego eliminar el elemento, puede utilizar el método `pull`. Al igual que el método `get`, se devolverá `null` si el elemento no existe en la caché:

```php
$value = Cache::pull('key');

$value = Cache::pull('key', 'default');
```

<a name="storing-items-in-the-cache"></a>
### Almacenar elementos en la caché

Puede utilizar el método `put` de la fachada `Cache` para almacenar elementos en la caché:

```php
Cache::put('key', 'value', $seconds = 10);
```

Si no se pasa el tiempo de almacenamiento al método `put`, el elemento se almacenará indefinidamente:

```php
Cache::put('key', 'value');
```

En lugar de pasar el número de segundos como un entero, también puede pasar una instancia de `DateTime` que represente el tiempo de caducidad deseado del elemento en caché:

```php
Cache::put('key', 'value', now()->plus(minutes: 10));
```

<a name="store-if-not-present"></a>
#### Almacenar si no está presente

El método `add` solo agregará el elemento a la caché si aún no existe en el almacén de caché. El método devolverá `true` si el elemento se agrega realmente a la caché. En caso contrario, el método devolverá `false`. El método `add` es una operación atómica:

```php
Cache::add('key', 'value', $seconds);
```

<a name="extending-item-lifetime"></a>
### Ampliar el tiempo de vida de un elemento

El método `touch` le permite ampliar el tiempo de vida (TTL) de un elemento de caché existente. El método `touch` devolverá `true` si el elemento de caché existe y su tiempo de caducidad se amplió correctamente. Si el elemento no existe en la caché, el método devolverá `false`:

```php
Cache::touch('key', 3600);
```

Puede proporcionar una instancia de `DateTimeInterface`, `DateInterval` o `Carbon` para especificar un tiempo de caducidad exacto:

```php
Cache::touch('key', now()->addHours(2));
```

<a name="storing-items-forever"></a>
#### Almacenar elementos para siempre

El método `forever` puede utilizarse para almacenar un elemento en la caché de forma permanente. Dado que estos elementos no caducarán, deben eliminarse manualmente de la caché utilizando el método `forget`:

```php
Cache::forever('key', 'value');
```

> [!NOTE]
> Si utiliza el controlador de Memcached, los elementos almacenados "para siempre" pueden eliminarse cuando la caché alcanza su límite de tamaño.

<a name="removing-items-from-the-cache"></a>
### Eliminar elementos de la caché

Puede eliminar elementos de la caché utilizando el método `forget`:

```php
Cache::forget('key');
```

También puede eliminar elementos proporcionando cero o un número negativo de segundos de caducidad:

```php
Cache::put('key', 'value', 0);

Cache::put('key', 'value', -5);
```

Puede vaciar toda la caché utilizando el método `flush`:

```php
Cache::flush();
```

Puede vaciar todos los bloqueos atómicos de la caché utilizando el método `flushLocks`:

```php
Cache::flushLocks();
```

> [!WARNING]
> Vaciar la caché no respeta el "prefijo" de caché configurado y eliminará todas las entradas de la caché. Tenga esto en cuenta al vaciar una caché que comparten otras aplicaciones.

<a name="cache-memoization"></a>
### Memoización de la caché

El controlador de caché `memo` de Laravel le permite almacenar temporalmente los valores de caché resueltos en memoria durante una sola solicitud o ejecución de un trabajo. Esto evita accesos repetidos a la caché dentro de la misma ejecución, lo que mejora significativamente el rendimiento.

Para utilizar la caché memorizada, invoque el método `memo`:

```php
use Illuminate\Support\Facades\Cache;

$value = Cache::memo()->get('key');
```

El método `memo` acepta opcionalmente el nombre de un almacén de caché, que especifica el almacén de caché subyacente que decorará el controlador memorizado:

```php
// Using the default cache store...
$value = Cache::memo()->get('key');

// Using the Redis cache store...
$value = Cache::memo('redis')->get('key');
```

La primera llamada a `get` para una clave determinada recupera el valor de su almacén de caché, pero las llamadas posteriores dentro de la misma solicitud o trabajo recuperarán el valor de la memoria:

```php
// Hits the cache...
$value = Cache::memo()->get('key');

// Does not hit the cache, returns memoized value...
$value = Cache::memo()->get('key');
```

Cuando se llaman métodos que modifican valores de la caché (como `put`, `increment`, `remember`, etc.), la caché memorizada olvida automáticamente el valor memorizado y delega la llamada al método de mutación en el almacén de caché subyacente:

```php
Cache::memo()->put('name', 'Taylor'); // Writes to underlying cache...
Cache::memo()->get('name');           // Hits underlying cache...
Cache::memo()->get('name');           // Memoized, does not hit cache...

Cache::memo()->put('name', 'Tim');    // Forgets memoized value, writes new value...
Cache::memo()->get('name');           // Hits underlying cache again...
```

<a name="the-cache-helper"></a>
### La función auxiliar de caché

Además de utilizar la fachada `Cache`, también puede utilizar la función global `cache` para recuperar y almacenar datos mediante la caché. Cuando la función `cache` se llama con un solo argumento de tipo cadena, devolverá el valor de la clave indicada:

```php
$value = cache('key');
```

Si proporciona a la función un arreglo de pares de clave / valor y un tiempo de caducidad, esta almacenará valores en la caché durante la duración especificada:

```php
cache(['key' => 'value'], $seconds);

cache(['key' => 'value'], now()->plus(minutes: 10));
```

Cuando la función `cache` se llama sin ningún argumento, devuelve una instancia de la implementación de `Illuminate\Contracts\Cache\Factory`, lo que le permite llamar a otros métodos de caché:

```php
cache()->remember('users', $seconds, function () {
    return DB::table('users')->get();
});
```

> [!NOTE]
> Al probar llamadas a la función global `cache`, puede utilizar el método `Cache::shouldReceive` como si estuviera [probando la fachada](/docs/{{version}}/mocking#mocking-facades).

<a name="cache-tags"></a>
## Etiquetas de caché

> [!WARNING]
> Las etiquetas de caché no son compatibles cuando se utilizan los controladores de caché `file`, `dynamodb`, `database` o `storage`.

<a name="storing-tagged-cache-items"></a>
### Almacenar elementos de caché etiquetados

Las etiquetas de caché le permiten etiquetar elementos relacionados en la caché y luego vaciar todos los valores en caché a los que se les haya asignado una etiqueta determinada. Puede acceder a una caché etiquetada pasando un arreglo ordenado de nombres de etiquetas. Por ejemplo, vamos a acceder a una caché etiquetada y poner un valor en la caché usando `put`:

```php
use Illuminate\Support\Facades\Cache;

Cache::tags(['people', 'artists'])->put('John', $john, $seconds);
Cache::tags(['people', 'authors'])->put('Anne', $anne, $seconds);
```

<a name="accessing-tagged-cache-items"></a>
### Acceder a elementos de caché etiquetados

A los elementos almacenados mediante etiquetas no se puede acceder sin proporcionar también las etiquetas que se utilizaron para almacenar el valor. Para recuperar un elemento de caché etiquetado, pase la misma lista ordenada de etiquetas al método `tags` y luego llame al método `get` con la clave que desea recuperar:

```php
$john = Cache::tags(['people', 'artists'])->get('John');

$anne = Cache::tags(['people', 'authors'])->get('Anne');
```

<a name="removing-tagged-cache-items"></a>
### Eliminar elementos de caché etiquetados

Puede vaciar todos los elementos a los que se les haya asignado una etiqueta o una lista de etiquetas. Por ejemplo, el código siguiente eliminaría todas las cachés etiquetadas con `people`, `authors`, o ambas. Así, tanto `Anne` como `John` se eliminarían de la caché:

```php
Cache::tags(['people', 'authors'])->flush();
```

En cambio, el código siguiente eliminaría solo los valores en caché etiquetados con `authors`, por lo que `Anne` se eliminaría, pero no `John`:

```php
Cache::tags('authors')->flush();
```

<a name="atomic-locks"></a>
## Bloqueos atómicos

> [!WARNING]
> Para utilizar esta función, su aplicación debe utilizar el controlador de caché `memcached`, `redis`, `dynamodb`, `database`, `file` o `array` como controlador de caché predeterminado de su aplicación. Además, todos los servidores deben comunicarse con el mismo servidor central de caché.

<a name="managing-locks"></a>
### Administrar bloqueos

Los bloqueos atómicos permiten manipular bloqueos distribuidos sin preocuparse por las condiciones de carrera. Por ejemplo, [Laravel Cloud](https://cloud.laravel.com) utiliza bloqueos atómicos para garantizar que solo se ejecute una tarea remota en un servidor a la vez. Puede crear y administrar bloqueos utilizando el método `Cache::lock`:

```php
use Illuminate\Support\Facades\Cache;

$lock = Cache::lock('foo', 10);

if ($lock->get()) {
    // Bloqueo adquirido durante 10 segundos

    $lock->release();
}
```

El método `get` también acepta una clausura. Después de ejecutar la clausura, Laravel liberará automáticamente el bloqueo:

```php
Cache::lock('foo', 10)->get(function () {
    // Lock acquired for 10 seconds and automatically released...
});
```

Si el bloqueo no está disponible en el momento en que lo solicita, puede indicar a Laravel que espere un número determinado de segundos. Si el bloqueo no puede adquirirse dentro del límite de tiempo especificado, se lanzará una `Illuminate\Contracts\Cache\LockTimeoutException`:

```php
use Illuminate\Contracts\Cache\LockTimeoutException;

$lock = Cache::lock('foo', 10);

try {
    $lock->block(5);

    // Lock acquired after waiting a maximum of 5 seconds...
} catch (LockTimeoutException $e) {
    // Unable to acquire lock...
} finally {
    $lock->release();
}
```

El ejemplo anterior puede simplificarse pasando una clausura al método `block`. Cuando se pasa una clausura a este método, Laravel intentará adquirir el bloqueo durante el número de segundos especificado y liberará automáticamente el bloqueo una vez que se haya ejecutado la clausura:

```php
Cache::lock('foo', 10)->block(5, function () {
    // Lock acquired for 10 seconds after waiting a maximum of 5 seconds...
});
```

<a name="managing-locks-across-processes"></a>
### Administrar bloqueos entre procesos

A veces puede que desee adquirir un bloqueo en un proceso y liberarlo en otro proceso. Por ejemplo, puede adquirir un bloqueo durante una solicitud web y desear liberar el bloqueo al final de un trabajo en cola que se activa mediante esa solicitud. En este escenario, debe pasar al trabajo en cola el "token de propietario" asociado al bloqueo para que el trabajo pueda reinstanciar el bloqueo utilizando el token indicado.

En el ejemplo siguiente, enviaremos un trabajo en cola si un bloqueo se adquiere correctamente. Además, pasaremos el token de propietario del bloqueo al trabajo en cola mediante el método `owner` del bloqueo:

```php
$podcast = Podcast::find($id);

$lock = Cache::lock('processing', 120);

if ($lock->get()) {
    ProcessPodcast::dispatch($podcast, $lock->owner());
}
```

Dentro del trabajo `ProcessPodcast` de nuestra aplicación, podemos restaurar y liberar el bloqueo utilizando el token de propietario:

```php
Cache::restoreLock('processing', $this->owner)->release();
```

Si desea liberar un bloqueo sin respetar su propietario actual, puede utilizar el método `forceRelease`:

```php
Cache::lock('processing')->forceRelease();
```

<a name="refreshing-locks"></a>
### Actualizar bloqueos

Si necesita ampliar la caducidad de un bloqueo que posee actualmente, puede utilizar el método `refresh`. Si no se proporciona ningún número de segundos, se utilizará la duración original del bloqueo. Esto es útil para operaciones de larga duración en las que prefiere adquirir un bloqueo corto y ampliarlo periódicamente en lugar de adquirir un bloqueo con un tiempo de caducidad muy largo:

```php
$lock = Cache::lock('generate-reports', 60);

if ($lock->get()) {
    foreach ($reports as $report) {
        $report->generate();

        // Extend the lock for another 60 seconds...
        $lock->refresh();
    }

    $lock->release();
}
```

<a name="concurrency-limiting"></a>
### Limitación de la concurrencia

La funcionalidad de bloqueos atómicos de Laravel también ofrece varias formas de limitar la ejecución concurrente de closures. Utilice `withoutOverlapping` cuando desee permitir solo una instancia en ejecución en toda su infraestructura:

```php
Cache::withoutOverlapping('foo', function () {
    // Bloqueo adquirido tras esperar un máximo de 10 segundos
});
```

De forma predeterminada, el bloqueo se mantiene hasta que la clausura termina de ejecutarse, y el método espera hasta 10 segundos para adquirir el bloqueo. Puede personalizar estos valores utilizando argumentos adicionales:

```php
Cache::withoutOverlapping('foo', function () {
    // Lock acquired for 120 seconds after waiting a maximum of 5 seconds...
}, lockFor: 120, waitFor: 5);
```

Si el bloqueo no puede adquirirse dentro del tiempo de espera especificado, se lanzará una `Illuminate\Contracts\Cache\LockTimeoutException`.

Si desea un paralelismo controlado, utilice el método `funnel` para establecer un número máximo de ejecuciones concurrentes. El método `funnel` funciona con cualquier controlador de caché que admita bloqueos:

```php
Cache::funnel('foo')
    ->limit(3)
    ->releaseAfter(60)
    ->block(10)
    ->then(function () {
        // Bloqueo de concurrencia adquirido
    }, function () {
        // Could not acquire concurrency lock...
    });
```

La clave de `funnel` identifica el recurso que se está limitando. El método `limit` define el máximo de ejecuciones concurrentes. El método `releaseAfter` establece un tiempo de espera de seguridad en segundos antes de que un espacio adquirido se libere automáticamente. El método `block` establece cuántos segundos debe esperar para obtener un espacio disponible.

Si prefiere gestionar el tiempo de espera mediante excepciones en lugar de proporcionar una clausura de error, puede omitir la segunda clausura. Se lanzará una `Illuminate\Cache\Limiters\LimiterTimeoutException` si el bloqueo no puede adquirirse dentro del tiempo de espera especificado:

```php
use Illuminate\Cache\Limiters\LimiterTimeoutException;

try {
    Cache::funnel('foo')
        ->limit(3)
        ->releaseAfter(60)
        ->block(10)
        ->then(function () {
            // Bloqueo de concurrencia adquirido
        });
} catch (LimiterTimeoutException $e) {
    // Unable to acquire concurrency lock...
}
```

Si desea utilizar un almacén de caché específico para el limitador de concurrencia, puede invocar el método `funnel` en el almacén deseado:

```php
Cache::store('redis')->funnel('foo')
    ->limit(3)
    ->block(10)
    ->then(function () {
        // Concurrency lock acquired using the "redis" store...
    });
```

> [!NOTE]
> El método `funnel` requiere que el almacén de caché implemente la interfaz `Illuminate\Contracts\Cache\LockProvider`. Si intenta utilizar `funnel` con un almacén de caché que no admite bloqueos, se lanzará una `BadMethodCallException`.

<a name="cache-failover"></a>
## Conmutación por error de la caché

El controlador de caché `failover` proporciona funcionalidad automática de conmutación por error al interactuar con la caché. Si el almacén de caché principal del almacén `failover` falla por cualquier motivo, Laravel intentará automáticamente utilizar el siguiente almacén configurado de la lista. Esto es especialmente útil para garantizar una alta disponibilidad en entornos de producción donde la fiabilidad de la caché es fundamental.

Para configurar un almacén de caché con conmutación por error, especifique el controlador `failover` y proporcione un arreglo de nombres de almacenes que se intentarán en orden. De forma predeterminada, Laravel incluye una configuración de ejemplo de conmutación por error en el archivo de configuración `config/cache.php` de su aplicación:

```php
'failover' => [
    'driver' => 'failover',
    'stores' => [
        'database',
        'array',
    ],
],
```

Una vez que haya configurado un almacén que utiliza el controlador `failover`, deberá establecer el almacén de conmutación por error como almacén de caché predeterminado en el archivo `.env` de su aplicación para aprovechar la funcionalidad de conmutación por error:

```ini
CACHE_STORE=failover
```

Cuando una operación de almacén de caché falla y se activa la conmutación por error, Laravel enviará el evento `Illuminate\Cache\Events\CacheFailedOver`, lo que le permite informar o registrar que un almacén de caché ha fallado.

<a name="adding-custom-cache-drivers"></a>
## Agregar controladores de caché personalizados

<a name="writing-the-driver"></a>
### Escribir el controlador

Para crear nuestro controlador de caché personalizado, primero debemos implementar el [contrato](/docs/{{version}}/contracts) `Illuminate\Contracts\Cache\Store`. Por lo tanto, una implementación de caché de MongoDB podría verse así:

```php
<?php

namespace App\Extensions;

use Illuminate\Contracts\Cache\Store;

class MongoStore implements Store
{
    public function get($key) {}
    public function many(array $keys) {}
    public function put($key, $value, $seconds) {}
    public function putMany(array $values, $seconds) {}
    public function increment($key, $value = 1) {}
    public function decrement($key, $value = 1) {}
    public function forever($key, $value) {}
    public function touch($key, $seconds) {}
    public function forget($key) {}
    public function flush() {}
    public function getPrefix() {}
}
```

Solo tenemos que implementar cada uno de estos métodos utilizando una conexión de MongoDB. Para ver un ejemplo de cómo implementar cada uno de estos métodos, consulte `Illuminate\Cache\MemcachedStore` en el [código fuente del framework de Laravel](https://github.com/laravel/framework). Una vez que nuestra implementación esté completa, podemos finalizar el registro de nuestro controlador personalizado llamando al método `extend` de la fachada `Cache`:

```php
Cache::extend('mongo', function (Application $app) {
    return Cache::repository(new MongoStore);
});
```

> [!NOTE]
> Si se pregunta dónde colocar el código de su controlador de caché personalizado, podría crear un espacio de nombres `Extensions` dentro de su directorio `app`. Sin embargo, tenga en cuenta que Laravel no tiene una estructura de aplicación rígida y puede organizar su aplicación según sus preferencias.

<a name="registering-the-driver"></a>
### Registrar el controlador

Para registrar el controlador de caché personalizado en Laravel, utilizaremos el método `extend` de la fachada `Cache`. Dado que otros proveedores de servicios pueden intentar leer valores en caché dentro de su método `boot`, registraremos nuestro controlador personalizado dentro de una devolución de llamada `booting`. Al utilizar la devolución de llamada `booting`, podemos garantizar que el controlador personalizado se registre justo antes de que se llame al método `boot` en los proveedores de servicios de nuestra aplicación, pero después de que se llame al método `register` en todos los proveedores de servicios. Registraremos nuestra devolución de llamada `booting` dentro del método `register` de la clase `App\Providers\AppServiceProvider` de nuestra aplicación:

```php
<?php

namespace App\Providers;

use App\Extensions\MongoStore;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Registrar los servicios de la aplicación
     */
    public function register(): void
    {
        $this->app->booting(function () {
             Cache::extend('mongo', function (Application $app) {
                 return Cache::repository(new MongoStore);
             });
         });
    }

    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        // ...
    }
}
```

El primer argumento pasado al método `extend` es el nombre del controlador. Esto corresponderá a su opción `driver` en el archivo de configuración `config/cache.php`. El segundo argumento es una clausura que debe devolver una instancia de `Illuminate\Cache\Repository`. A la clausura se le pasará una instancia de `$app`, que es una instancia del [contenedor de servicios](/docs/{{version}}/container).

Una vez que su extensión esté registrada, actualice la variable de entorno `CACHE_STORE` o la opción `default` dentro del archivo de configuración `config/cache.php` de su aplicación con el nombre de su extensión.

<a name="events"></a>
## Eventos

Para ejecutar código en cada operación de caché, puede escuchar diversos [eventos](/docs/{{version}}/events) despachados por la caché:

<div class="overflow-auto">

| Nombre del evento                                      |
|-------------------------------------------------|
| `Illuminate\Cache\Events\CacheFlushed`          |
| `Illuminate\Cache\Events\CacheFlushing`         |
| `Illuminate\Cache\Events\CacheFlushFailed`      |
| `Illuminate\Cache\Events\CacheLocksFlushed`     |
| `Illuminate\Cache\Events\CacheLocksFlushing`    |
| `Illuminate\Cache\Events\CacheLocksFlushFailed` |
| `Illuminate\Cache\Events\CacheHit`              |
| `Illuminate\Cache\Events\CacheMissed`           |
| `Illuminate\Cache\Events\ForgettingKey`         |
| `Illuminate\Cache\Events\KeyForgetFailed`       |
| `Illuminate\Cache\Events\KeyForgotten`          |
| `Illuminate\Cache\Events\KeyWriteFailed`        |
| `Illuminate\Cache\Events\KeyWritten`            |
| `Illuminate\Cache\Events\RetrievingKey`         |
| `Illuminate\Cache\Events\RetrievingManyKeys`    |
| `Illuminate\Cache\Events\WritingKey`            |
| `Illuminate\Cache\Events\WritingManyKeys`       |

</div>

Para aumentar el rendimiento, puede deshabilitar los eventos de caché estableciendo la opción de configuración `events` en `false` para un almacén de caché determinado en el archivo de configuración `config/cache.php` de su aplicación:

```php
'database' => [
    'driver' => 'database',
    // ...
    'events' => false,
],
```
