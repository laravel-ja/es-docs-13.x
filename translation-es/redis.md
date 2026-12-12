# Redis

- [Introducción](#introduction)
- [Configuración](#configuration)
    - [Clústeres](#clusters)
    - [Predis](#predis)
    - [PhpRedis](#phpredis)
- [Interacción con Redis](#interacting-with-redis)
    - [Transacciones](#transactions)
    - [Canalización de comandos](#pipelining-commands)
- [Pub / Sub](#pubsub)

<a name="introduction"></a>
## Introducción

[Redis](https://redis.io) es un almacén clave-valor avanzado de código abierto. A menudo se lo conoce como un servidor de estructuras de datos, ya que las claves pueden contener [cadenas](https://redis.io/docs/latest/develop/data-types/strings/), [hashes](https://redis.io/docs/latest/develop/data-types/hashes/), [listas](https://redis.io/docs/latest/develop/data-types/lists/), [conjuntos](https://redis.io/docs/latest/develop/data-types/sets/) y [conjuntos ordenados](https://redis.io/docs/latest/develop/data-types/sorted-sets/).

Antes de usar Redis con Laravel, le recomendamos instalar y usar la extensión de PHP [PhpRedis](https://github.com/phpredis/phpredis) mediante PECL. La extensión es más compleja de instalar en comparación con los paquetes de PHP para "espacio de usuario", pero puede ofrecer un mejor rendimiento para las aplicaciones que hacen un uso intensivo de Redis. Si utiliza [Laravel Sail](/docs/{{version}}/sail), esta extensión ya está instalada en el contenedor de Docker de su aplicación.

Si no puede instalar la extensión PhpRedis, puede instalar el paquete `predis/predis` mediante Composer. Predis es un cliente de Redis escrito completamente en PHP y no requiere ninguna extensión adicional:

```shell
composer require predis/predis
```

<a name="configuration"></a>
## Configuración

Puede configurar los ajustes de Redis de su aplicación mediante el archivo de configuración `config/database.php`. En este archivo, verá un arreglo `redis` que contiene los servidores de Redis utilizados por su aplicación:

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    'options' => [
        'cluster' => env('REDIS_CLUSTER', 'redis'),
        'prefix' => env('REDIS_PREFIX', Str::slug((string) env('APP_NAME', 'laravel')).'-database-'),
    ],

    'default' => [
        'url' => env('REDIS_URL'),
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'username' => env('REDIS_USERNAME'),
        'password' => env('REDIS_PASSWORD'),
        'port' => env('REDIS_PORT', '6379'),
        'database' => env('REDIS_DB', '0'),
    ],

    'cache' => [
        'url' => env('REDIS_URL'),
        'host' => env('REDIS_HOST', '127.0.0.1'),
        'username' => env('REDIS_USERNAME'),
        'password' => env('REDIS_PASSWORD'),
        'port' => env('REDIS_PORT', '6379'),
        'database' => env('REDIS_CACHE_DB', '1'),
    ],

],
```

Cada servidor de Redis definido en su archivo de configuración debe tener un nombre, un host y un puerto, a menos que defina una sola URL para representar la conexión de Redis:

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    'options' => [
        'cluster' => env('REDIS_CLUSTER', 'redis'),
        'prefix' => env('REDIS_PREFIX', Str::slug((string) env('APP_NAME', 'laravel')).'-database-'),
    ],

    'default' => [
        'url' => 'tcp://127.0.0.1:6379?database=0',
    ],

    'cache' => [
        'url' => 'tls://user:password@127.0.0.1:6380?database=1',
    ],

],
```

<a name="key-prefixes"></a>
#### Prefijos de claves

Laravel antepone un prefijo a cada clave que almacena en Redis mediante la opción `prefix` de su configuración de Redis. De forma predeterminada, este prefijo se deriva del nombre de su aplicación. Si varias instancias de la misma aplicación comparten un servidor de Redis, como un entorno de producción y uno de staging alojados en la misma máquina, utilizarán el mismo prefijo y leerán los datos de las demás. Por ejemplo, el worker de cola de una instancia puede procesar trabajos que fueron enviados por otra instancia.

Para evitar esto, asigne a cada instancia un prefijo único mediante la variable de entorno `REDIS_PREFIX`, o apunte cada instancia a sus propias bases de datos de Redis mediante las variables de entorno `REDIS_DB` y `REDIS_CACHE_DB`:

```ini
REDIS_PREFIX=laravel-staging-database-
```

Si su aplicación utiliza [Horizon](/docs/{{version}}/horizon), Horizon almacena sus propios datos bajo un prefijo independiente, que puede configurarse mediante la variable de entorno `HORIZON_PREFIX`.

> [!WARNING]
> Cambiar el prefijo de una aplicación existente hará que se ignoren los trabajos en cola y los valores en caché almacenados bajo el prefijo anterior.

<a name="configuring-the-connection-scheme"></a>
#### Configuración del esquema de conexión

De forma predeterminada, los clientes de Redis utilizarán el esquema `tcp` al conectarse a sus servidores de Redis; sin embargo, puede usar cifrado TLS / SSL especificando una opción de configuración `scheme` en el arreglo de configuración del servidor de Redis:

```php
'default' => [
    'scheme' => 'tls',
    'url' => env('REDIS_URL'),
    'host' => env('REDIS_HOST', '127.0.0.1'),
    'username' => env('REDIS_USERNAME'),
    'password' => env('REDIS_PASSWORD'),
    'port' => env('REDIS_PORT', '6379'),
    'database' => env('REDIS_DB', '0'),
],
```

<a name="clusters"></a>
### Clústeres

Si su aplicación utiliza un clúster de servidores de Redis, debe definir estos clústeres dentro de una clave `clusters` en su configuración de Redis. Esta clave de configuración no existe de forma predeterminada, por lo que deberá crearla en el archivo de configuración `config/database.php` de su aplicación:

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    'options' => [
        'cluster' => env('REDIS_CLUSTER', 'redis'),
        'prefix' => env('REDIS_PREFIX', Str::slug((string) env('APP_NAME', 'laravel')).'-database-'),
    ],

    'clusters' => [
        'default' => [
            [
                'url' => env('REDIS_URL'),
                'host' => env('REDIS_HOST', '127.0.0.1'),
                'username' => env('REDIS_USERNAME'),
                'password' => env('REDIS_PASSWORD'),
                'port' => env('REDIS_PORT', '6379'),
                'database' => env('REDIS_DB', '0'),
            ],
        ],
    ],

    // ...
],
```

De forma predeterminada, Laravel utilizará la agrupación nativa de Redis en clúster, ya que el valor de configuración `options.cluster` está establecido en `redis`. La agrupación de Redis en clúster es una excelente opción predeterminada, ya que gestiona la conmutación por error de forma elegante.

Laravel también admite la fragmentación en el lado del cliente cuando se utiliza Predis. Sin embargo, la fragmentación en el lado del cliente no gestiona la conmutación por error; por lo tanto, es adecuada principalmente para datos en caché transitorios que están disponibles en otro almacén de datos principal.

Si desea utilizar la fragmentación en el lado del cliente en lugar de la agrupación nativa de Redis en clúster, puede eliminar el valor de configuración `options.cluster` en el archivo de configuración `config/database.php` de su aplicación:

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    'clusters' => [
        // ...
    ],

    // ...
],
```

<a name="predis"></a>
### Predis

Si desea que su aplicación interactúe con Redis mediante el paquete Predis, debe asegurarse de que el valor de la variable de entorno `REDIS_CLIENT` sea `predis`:

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'predis'),

    // ...
],
```

Además de las opciones de configuración predeterminadas, Predis admite [parámetros de conexión](https://github.com/nrk/predis/wiki/Connection-Parameters) adicionales que pueden definirse para cada uno de sus servidores de Redis. Para utilizar estas opciones de configuración adicionales, agréguelas a la configuración de su servidor de Redis en el archivo de configuración `config/database.php` de su aplicación:

```php
'default' => [
    'url' => env('REDIS_URL'),
    'host' => env('REDIS_HOST', '127.0.0.1'),
    'username' => env('REDIS_USERNAME'),
    'password' => env('REDIS_PASSWORD'),
    'port' => env('REDIS_PORT', '6379'),
    'database' => env('REDIS_DB', '0'),
    'read_write_timeout' => 60,
],
```

<a name="phpredis"></a>
### PhpRedis

De forma predeterminada, Laravel utilizará la extensión PhpRedis para comunicarse con Redis. El cliente que Laravel utilizará para comunicarse con Redis lo determina el valor de la opción de configuración `redis.client`, que normalmente refleja el valor de la variable de entorno `REDIS_CLIENT`:

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    // ...
],
```

Además de las opciones de configuración predeterminadas, PhpRedis admite los siguientes parámetros de conexión adicionales: `name`, `persistent`, `persistent_id`, `prefix`, `read_timeout`, `retry_interval`, `max_retries`, `backoff_algorithm`, `backoff_base`, `backoff_cap`, `timeout` y `context`. Puede agregar cualquiera de estas opciones a la configuración de su servidor de Redis en el archivo de configuración `config/database.php`:

```php
'default' => [
    'url' => env('REDIS_URL'),
    'host' => env('REDIS_HOST', '127.0.0.1'),
    'username' => env('REDIS_USERNAME'),
    'password' => env('REDIS_PASSWORD'),
    'port' => env('REDIS_PORT', '6379'),
    'database' => env('REDIS_DB', '0'),
    'read_timeout' => 60,
    'context' => [
        // 'auth' => ['username', 'secret'],
        // 'stream' => ['verify_peer' => false],
    ],
],
```

<a name="retry-and-backoff-configuration"></a>
#### Configuración de reintentos y backoff

Las opciones `retry_interval`, `max_retries`, `backoff_algorithm`, `backoff_base` y `backoff_cap` pueden utilizarse para configurar cómo debe intentar el cliente PhpRedis volver a conectarse a un servidor de Redis. Se admiten los siguientes algoritmos de backoff: `default`, `decorrelated_jitter`, `equal_jitter`, `exponential`, `uniform` y `constant`:

```php
'default' => [
    'url' => env('REDIS_URL'),
    'host' => env('REDIS_HOST', '127.0.0.1'),
    'username' => env('REDIS_USERNAME'),
    'password' => env('REDIS_PASSWORD'),
    'port' => env('REDIS_PORT', '6379'),
    'database' => env('REDIS_DB', '0'),
    'max_retries' => env('REDIS_MAX_RETRIES', 3),
    'backoff_algorithm' => env('REDIS_BACKOFF_ALGORITHM', 'decorrelated_jitter'),
    'backoff_base' => env('REDIS_BACKOFF_BASE', 100),
    'backoff_cap' => env('REDIS_BACKOFF_CAP', 1000),
],
```

Laravel reintenta automáticamente una vez los comandos seguros de lectura después de un fallo transitorio de conexión. Puede utilizar la opción `command_retries` para configurar el número de reintentos para todos los comandos de Redis:

```php
'default' => [
    // ...
    'command_retries' => env('REDIS_COMMAND_RETRIES', 0),
],
```

Predis 3.4.0 y versiones posteriores admite la configuración integrada de reintentos y backoff mediante la clase `Retry`. Puede configurar los reintentos mediante la opción `max_retries` y configurar la estrategia de backoff mediante la opción `retry`. La opción `retry` debe ser un arreglo indexado por una de las siguientes clases de estrategia: `NoBackoff`, `EqualBackoff` o `ExponentialBackoff`:

```php
use Predis\Retry\Strategy\ExponentialBackoff;

'default' => [
    'url' => env('REDIS_URL'),
    // ...
    'retry' => [
        ExponentialBackoff::class => [
            env('REDIS_BACKOFF_BASE', 100),
            env('REDIS_BACKOFF_CAP', 1000),
            true, // Enable jitter...
        ],
    ],
    'max_retries' => env('REDIS_MAX_RETRIES', 3),
],
```

Al utilizar Predis con un clúster de Redis, puede definir la configuración de reintentos en la opción `parameters` de la configuración de su clúster:

```php
use Predis\Retry\Strategy\NoBackoff;

'clusters' => [
    'default' => [
        // ...
    ],
],

'options' => [
    'cluster' => env('REDIS_CLUSTER', 'redis'),
    'parameters' => [
        'retry' => [
            NoBackoff::class => [],
        ],
        'max_retries' => env('REDIS_MAX_RETRIES', 3),
    ],
],
```

<a name="unix-socket-connections"></a>
#### Conexiones por socket Unix

Las conexiones de Redis también pueden configurarse para utilizar sockets Unix en lugar de TCP. Esto puede ofrecer un mejor rendimiento al eliminar la sobrecarga de TCP para las conexiones a instancias de Redis en el mismo servidor que su aplicación. Para configurar Redis para que utilice un socket Unix, establezca su variable de entorno `REDIS_HOST` en la ruta del socket de Redis y la variable de entorno `REDIS_PORT` en `0`:

```env
REDIS_HOST=/run/redis/redis.sock
REDIS_PORT=0
```

<a name="phpredis-serialization"></a>
#### Serialización y compresión de PhpRedis

La extensión PhpRedis también puede configurarse para utilizar una variedad de serializadores y algoritmos de compresión. Estos algoritmos pueden configurarse mediante el arreglo `options` de su configuración de Redis:

```php
'redis' => [

    'client' => env('REDIS_CLIENT', 'phpredis'),

    'options' => [
        'cluster' => env('REDIS_CLUSTER', 'redis'),
        'prefix' => env('REDIS_PREFIX', Str::slug((string) env('APP_NAME', 'laravel')).'-database-'),
        'serializer' => Redis::SERIALIZER_MSGPACK,
        'compression' => Redis::COMPRESSION_LZ4,
    ],

    // ...
],
```

Actualmente, los serializadores compatibles incluyen: `Redis::SERIALIZER_NONE` (predeterminado), `Redis::SERIALIZER_PHP`, `Redis::SERIALIZER_JSON`, `Redis::SERIALIZER_IGBINARY` y `Redis::SERIALIZER_MSGPACK`.

Los algoritmos de compresión compatibles incluyen: `Redis::COMPRESSION_NONE` (predeterminado), `Redis::COMPRESSION_LZF`, `Redis::COMPRESSION_ZSTD` y `Redis::COMPRESSION_LZ4`.

<a name="interacting-with-redis"></a>
## Interacción con Redis

Puede interactuar con Redis llamando a varios métodos en la [fachada](/docs/{{version}}/facades) `Redis`. La fachada `Redis` admite métodos dinámicos, lo que significa que puede llamar a cualquier [comando de Redis](https://redis.io/commands) en la fachada y el comando se pasará directamente a Redis. En este ejemplo, llamaremos al comando `GET` de Redis llamando al método `get` en la fachada `Redis`:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Support\Facades\Redis;
use Illuminate\View\View;

class UserController extends Controller
{
    /**
     * Show the profile for the given user.
     */
    public function show(string $id): View
    {
        return view('user.profile', [
            'user' => Redis::get('user:profile:'.$id)
        ]);
    }
}
```

Como se mencionó anteriormente, puede llamar a cualquiera de los comandos de Redis en la fachada `Redis`. Laravel utiliza métodos mágicos para pasar los comandos al servidor de Redis. Si un comando de Redis espera argumentos, debe pasarlos al método correspondiente de la fachada:

```php
use Illuminate\Support\Facades\Redis;

Redis::set('name', 'Taylor');

$values = Redis::lrange('names', 5, 10);
```

Como alternativa, puede pasar comandos al servidor mediante el método `command` de la fachada `Redis`, que acepta el nombre del comando como su primer argumento y un arreglo de valores como su segundo argumento:

```php
$values = Redis::command('lrange', ['name', 5, 10]);
```

<a name="using-multiple-redis-connections"></a>
#### Uso de múltiples conexiones de Redis

El archivo de configuración `config/database.php` de su aplicación le permite definir múltiples conexiones / servidores de Redis. Puede obtener una conexión a una conexión de Redis específica mediante el método `connection` de la fachada `Redis`:

```php
$redis = Redis::connection('connection-name');
```

Para obtener una instancia de la conexión de Redis predeterminada, puede llamar al método `connection` sin ningún argumento adicional:

```php
$redis = Redis::connection();
```

<a name="transactions"></a>
### Transacciones

El método `transaction` de la fachada `Redis` proporciona un contenedor conveniente alrededor de los comandos nativos `MULTI` y `EXEC` de Redis. El método `transaction` acepta un closure como su único argumento. Este closure recibirá una instancia de conexión de Redis y puede emitir cualquier comando que desee a esta instancia. Todos los comandos de Redis emitidos dentro del closure se ejecutarán en una sola transacción atómica:

```php
use Redis;
use Illuminate\Support\Facades;

Facades\Redis::transaction(function (Redis $redis) {
    $redis->incr('user_visits', 1);
    $redis->incr('total_visits', 1);
});
```

> [!WARNING]
> Al definir una transacción de Redis, no puede recuperar ningún valor de la conexión de Redis. Recuerde que su transacción se ejecuta como una sola operación atómica y esa operación no se ejecuta hasta que todo su closure haya terminado de ejecutar sus comandos.

#### Scripts Lua

El método `eval` proporciona otro método para ejecutar múltiples comandos de Redis en una sola operación atómica. Sin embargo, el método `eval` tiene la ventaja de poder interactuar con los valores de clave de Redis e inspeccionarlos durante esa operación. Los scripts de Redis se escriben en el [lenguaje de programación Lua](https://www.lua.org).

El método `eval` puede dar un poco de miedo al principio, pero exploraremos un ejemplo básico para romper el hielo. El método `eval` espera varios argumentos. Primero, debe pasar el script Lua (como una cadena) al método. En segundo lugar, debe pasar el número de claves (como un entero) con las que interactúa el script. En tercer lugar, debe pasar los nombres de esas claves. Por último, puede pasar cualquier otro argumento adicional al que necesite acceder dentro de su script.

En este ejemplo, incrementaremos un contador, inspeccionaremos su nuevo valor e incrementaremos un segundo contador si el valor del primer contador es mayor que cinco. Por último, devolveremos el valor del primer contador:

```php
$value = Redis::eval(<<<'LUA'
    local counter = redis.call("incr", KEYS[1])

    if counter > 5 then
        redis.call("incr", KEYS[2])
    end

    return counter
LUA, 2, 'first-counter', 'second-counter');
```

> [!NOTE]
> Consulte la [documentación de Redis](https://redis.io/commands/eval) para obtener más información sobre los scripts de Redis.

<a name="pipelining-commands"></a>
### Canalización de comandos

A veces es posible que necesite ejecutar decenas de comandos de Redis. En lugar de hacer un viaje por la red a su servidor de Redis por cada comando, puede utilizar el método `pipeline`. El método `pipeline` acepta un argumento: un closure que recibe una instancia de Redis. Puede emitir todos sus comandos a esta instancia de Redis y todos se enviarán al servidor de Redis al mismo tiempo para reducir los viajes por la red al servidor. Los comandos seguirán ejecutándose en el orden en que fueron emitidos:

```php
use Redis;
use Illuminate\Support\Facades;

Facades\Redis::pipeline(function (Redis $pipe) {
    for ($i = 0; $i < 1000; $i++) {
        $pipe->set("key:$i", $i);
    }
});
```

<a name="pubsub"></a>
## Pub / Sub

Laravel proporciona una interfaz conveniente para los comandos `publish` y `subscribe` de Redis. Estos comandos de Redis le permiten escuchar mensajes en un "canal" determinado. Puede publicar mensajes en el canal desde otra aplicación, o incluso utilizando otro lenguaje de programación, lo que permite una comunicación sencilla entre aplicaciones y procesos.

Primero, configuremos un listener de canal mediante el método `subscribe`. Colocaremos esta llamada al método dentro de un [comando de Artisan](/docs/{{version}}/artisan), ya que llamar al método `subscribe` inicia un proceso de larga duración:

```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\Redis;

class RedisSubscribe extends Command
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'redis:subscribe';

    /**
     * The console command description.
     *
     * @var string
     */
    protected $description = 'Subscribe to a Redis channel';

    /**
     * Execute the console command.
     */
    public function handle(): void
    {
        Redis::subscribe(['test-channel'], function (string $message) {
            echo $message;
        });
    }
}
```

Ahora podemos publicar mensajes en el canal mediante el método `publish`:

```php
use Illuminate\Support\Facades\Redis;

Route::get('/publish', function () {
    // ...

    Redis::publish('test-channel', json_encode([
        'name' => 'Adam Wathan'
    ]));
});
```

<a name="wildcard-subscriptions"></a>
#### Suscripciones con comodín

Mediante el método `psubscribe`, puede suscribirse a un canal con comodín, lo que puede resultar útil para capturar todos los mensajes en todos los canales. El nombre del canal se pasará como el segundo argumento al closure proporcionado:

```php
Redis::psubscribe(['*'], function (string $message, string $channel) {
    echo $message;
});

Redis::psubscribe(['users.*'], function (string $message, string $channel) {
    echo $message;
});
```
