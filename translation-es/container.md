# Contenedor de servicios

- [Introducción](#introduction)
    - [Resolución sin configuración](#zero-configuration-resolution)
    - [Cuándo utilizar el contenedor](#when-to-use-the-container)
- [Vinculación](#binding)
    - [Conceptos básicos de vinculación](#binding-basics)
    - [Vincular interfaces a implementaciones](#binding-interfaces-to-implementations)
    - [Vinculación contextual](#contextual-binding)
    - [Atributos contextuales](#contextual-attributes)
    - [Vinculación de valores primitivos](#binding-primitives)
    - [Vinculación de argumentos variádicos tipados](#binding-typed-variadics)
    - [Etiquetado](#tagging)
    - [Extender vinculaciones](#extending-bindings)
- [Resolución](#resolving)
    - [El método `make`](#the-make-method)
    - [Inyección automática](#automatic-injection)
- [Invocación e inyección de métodos](#method-invocation-and-injection)
- [Eventos del contenedor](#container-events)
    - [Revinculación](#rebinding)
- [PSR-11](#psr-11)

<a name="introduction"></a>
## Introducción

El contenedor de servicios de Laravel es una herramienta potente para gestionar las dependencias de las clases y realizar la inyección de dependencias. La inyección de dependencias es una expresión rebuscada que, en esencia, significa lo siguiente: las dependencias de una clase se «inyectan» en la clase a través del constructor o, en algunos casos, de métodos «setter».

A continuación, se muestra un ejemplo sencillo:

```php
<?php

namespace App\Http\Controllers;

use App\Services\AppleMusic;
use Illuminate\View\View;

class PodcastController extends Controller
{
    /**
     * Crear una nueva instancia de controlador
     */
    public function __construct(
        protected AppleMusic $apple,
    ) {}

    /**
     * Mostrar información sobre el podcast indicado
     */
    public function show(string $id): View
    {
        return view('podcasts.show', [
            'podcast' => $this->apple->findPodcast($id)
        ]);
    }
}
```

En este ejemplo, `PodcastController` necesita recuperar podcasts de una fuente de datos como Apple Music. Por lo tanto, **inyectaremos** un servicio capaz de recuperar podcasts. Como el servicio se inyecta, puedes crear fácilmente un «mock», o una implementación ficticia, del servicio `AppleMusic` al probar tu aplicación.

Comprender a fondo el contenedor de servicios de Laravel es esencial para construir una aplicación grande y potente, así como para contribuir al núcleo mismo de Laravel.

<a name="zero-configuration-resolution"></a>
### Resolución sin configuración

Si una clase no tiene dependencias o solo depende de otras clases concretas (no de interfaces), el contenedor no necesita instrucciones sobre cómo resolver esa clase. Por ejemplo, puedes colocar el siguiente código en tu archivo `routes/web.php`:

```php
<?php

class Service
{
    // ...
}

Route::get('/', function (Service $service) {
    dd($service::class);
});
```

En este ejemplo, al acceder a la ruta `/` de tu aplicación, la clase `Service` se resolverá automáticamente y se inyectará en el manejador de tu ruta. Esto representa un cambio radical. Significa que puedes desarrollar tu aplicación y aprovechar la inyección de dependencias sin preocuparte por archivos de configuración voluminosos.

Afortunadamente, muchas de las clases que escribirás al construir una aplicación de Laravel recibirán sus dependencias automáticamente a través del contenedor, incluidos [controladores](/docs/{{version}}/controllers), [escuchadores de eventos](/docs/{{version}}/events), [middleware](/docs/{{version}}/middleware) y más. Además, puedes indicar el tipo de las dependencias en el método `handle` de [trabajos en cola](/docs/{{version}}/queues). Una vez que pruebes la potencia de la inyección de dependencias automática y sin configuración, te parecerá imposible desarrollar sin ella.

<a name="when-to-use-the-container"></a>
### Cuándo utilizar el contenedor

Gracias a la resolución sin configuración, a menudo indicarás el tipo de dependencias en rutas, controladores, escuchadores de eventos y otros lugares sin interactuar nunca manualmente con el contenedor. Por ejemplo, puedes indicar el tipo del objeto `Illuminate\Http\Request` en la definición de tu ruta para acceder fácilmente a la solicitud actual. Aunque nunca tenemos que interactuar con el contenedor para escribir este código, él gestiona la inyección de estas dependencias entre bastidores:

```php
use Illuminate\Http\Request;

Route::get('/', function (Request $request) {
    // ...
});
```

En muchos casos, gracias a la inyección de dependencias automática y a las [facades](/docs/{{version}}/facades), puedes construir aplicaciones de Laravel sin tener que vincular ni resolver nada manualmente desde el contenedor. **Entonces, ¿cuándo necesitarías interactuar manualmente con el contenedor?** Examinemos dos situaciones.

Primero, si escribes una clase que implementa una interfaz y deseas indicar el tipo de esa interfaz en una ruta o en el constructor de una clase, debes [indicarle al contenedor cómo resolver esa interfaz](#binding-interfaces-to-implementations). En segundo lugar, si estás [escribiendo un paquete de Laravel](/docs/{{version}}/packages) que planeas compartir con otros desarrolladores de Laravel, es posible que necesites vincular los servicios de tu paquete en el contenedor.

<a name="binding"></a>
## Vinculación

<a name="binding-basics"></a>
### Conceptos básicos de vinculación

<a name="simple-bindings"></a>
#### Vinculaciones simples

Casi todas las vinculaciones de tu contenedor de servicios se registrarán dentro de [proveedores de servicios](/docs/{{version}}/providers), por lo que la mayoría de estos ejemplos mostrarán el uso del contenedor en ese contexto.

Dentro de un proveedor de servicios, siempre tienes acceso al contenedor a través de la propiedad `$this->app`. Podemos registrar una vinculación usando el método `bind`, pasando el nombre de la clase o interfaz que deseas registrar junto con un closure que devuelve una instancia de la clase:

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

Ten en cuenta que recibimos el contenedor mismo como argumento del resolver. Luego podemos usar el contenedor para resolver las subdependencias del objeto que estamos construyendo.

Como se mencionó, normalmente interactuarás con el contenedor dentro de proveedores de servicios; sin embargo, si deseas interactuar con el contenedor fuera de un proveedor de servicios, puedes hacerlo a través de la [fachada](/docs/{{version}}/facades) `App`:

```php
use App\Services\Transistor;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\App;

App::bind(Transistor::class, function (Application $app) {
    // ...
});
```

Puedes usar el método `bindIf` para registrar una vinculación del contenedor solo si aún no se ha registrado ninguna vinculación para el tipo dado:

```php
$this->app->bindIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

Por comodidad, puedes omitir proporcionar el nombre de la clase o interfaz que deseas registrar como argumento separado y, en su lugar, permitir que Laravel infiera el tipo a partir del tipo de retorno del cierre que proporcionas al método `bind`:

```php
App::bind(function (Application $app): Transistor {
    return new Transistor($app->make(PodcastParser::class));
});
```

> [!NOTE]
> No es necesario vincular clases al contenedor si no dependen de ninguna interfaz. El contenedor no necesita instrucciones sobre cómo construir estos objetos, ya que puede resolverlos automáticamente mediante reflexión.

<a name="binding-a-singleton"></a>
#### Vincular un singleton

El método `singleton` vincula en el contenedor una clase o interfaz que solo debe resolverse una vez. Una vez que se resuelve una vinculación de singleton, se devolverá la misma instancia del objeto en llamadas posteriores al contenedor:

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->singleton(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

Puedes usar el método `singletonIf` para registrar una vinculación de singleton en el contenedor solo si aún no se ha registrado ninguna vinculación para el tipo dado:

```php
$this->app->singletonIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

<a name="singleton-attribute"></a>
#### Atributo Singleton

Alternativamente, puedes marcar una interfaz o clase con el atributo `#[Singleton]` para indicar al contenedor que solo debe resolverse una vez:

```php
<?php

namespace App\Services;

use Illuminate\Container\Attributes\Singleton;

#[Singleton]
class Transistor
{
    // ...
}
```

<a name="binding-scoped"></a>
#### Vinculación de singletons con alcance

El método `scoped` vincula en el contenedor una clase o interfaz que solo debe resolverse una vez dentro del ciclo de vida de una solicitud o trabajo determinado de Laravel. Aunque este método es similar al método `singleton`, las instancias registradas con el método `scoped` se vaciarán cada vez que la aplicación de Laravel inicie un nuevo «ciclo de vida», como cuando un trabajador de [Laravel Octane](/docs/{{version}}/octane) procesa una nueva solicitud o cuando un [trabajador de cola](/docs/{{version}}/queues) de Laravel procesa un nuevo trabajo:

```php
use App\Services\Transistor;
use App\Services\PodcastParser;
use Illuminate\Contracts\Foundation\Application;

$this->app->scoped(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

Puedes usar el método `scopedIf` para registrar una vinculación con alcance en el contenedor solo si aún no se ha registrado ninguna vinculación para el tipo dado:

```php
$this->app->scopedIf(Transistor::class, function (Application $app) {
    return new Transistor($app->make(PodcastParser::class));
});
```

<a name="scoped-attribute"></a>
#### Atributo Scoped

Alternativamente, puedes marcar una interfaz o clase con el atributo `#[Scoped]` para indicar al contenedor que solo debe resolverse una vez dentro del ciclo de vida de una solicitud o trabajo determinado de Laravel:

```php
<?php

namespace App\Services;

use Illuminate\Container\Attributes\Scoped;

#[Scoped]
class Transistor
{
    // ...
}
```

<a name="binding-instances"></a>
#### Vinculación de instancias

También puedes vincular una instancia de objeto existente en el contenedor usando el método `instance`. La instancia dada se devolverá siempre en llamadas posteriores al contenedor:

```php
use App\Services\Transistor;
use App\Services\PodcastParser;

$service = new Transistor(new PodcastParser);

$this->app->instance(Transistor::class, $service);
```

<a name="binding-interfaces-to-implementations"></a>
### Vincular interfaces a implementaciones

Una característica muy potente del contenedor de servicios es su capacidad para vincular una interfaz a una implementación dada. Por ejemplo, supongamos que tenemos una interfaz `EventPusher` y una implementación `RedisEventPusher`. Una vez que hayas codificado tu implementación `RedisEventPusher` de esta interfaz, puedes registrarla en el contenedor de servicios así:

```php
use App\Contracts\EventPusher;
use App\Services\RedisEventPusher;

$this->app->bind(EventPusher::class, RedisEventPusher::class);
```

Esta instrucción le indica al contenedor que debe inyectar `RedisEventPusher` cuando una clase necesite una implementación de `EventPusher`. Ahora podemos indicar el tipo de la interfaz `EventPusher` en el constructor de una clase que es resuelta por el contenedor. Recuerda: los controladores, los escuchadores de eventos, el middleware y varios otros tipos de clases dentro de las aplicaciones de Laravel siempre se resuelven usando el contenedor:

```php
use App\Contracts\EventPusher;

/**
 * Create a new class instance.
 */
public function __construct(
    protected EventPusher $pusher,
) {}
```

<a name="bind-attribute"></a>
#### Atributo Bind

Laravel también proporciona un atributo `Bind` para mayor comodidad. Puedes aplicar este atributo a cualquier interfaz para indicar a Laravel qué implementación debe inyectarse automáticamente cada vez que se solicite esa interfaz. Al usar el atributo `Bind`, no es necesario realizar ningún registro adicional de servicios en los proveedores de servicios de tu aplicación.

Además, se pueden colocar varios atributos `Bind` en una interfaz para configurar una implementación diferente que debe inyectarse para un conjunto determinado de entornos:

```php
<?php

namespace App\Contracts;

use App\Services\FakeEventPusher;
use App\Services\RedisEventPusher;
use Illuminate\Container\Attributes\Bind;

#[Bind(RedisEventPusher::class)]
#[Bind(FakeEventPusher::class, environments: ['local', 'testing'])]
interface EventPusher
{
    // ...
}
```

Además, se pueden aplicar los atributos [Singleton](#singleton-attribute) y [Scoped](#scoped-attribute) para indicar si las vinculaciones del contenedor deben resolverse una vez o una vez por ciclo de vida de solicitud o trabajo:

```php
use App\Services\RedisEventPusher;
use Illuminate\Container\Attributes\Bind;
use Illuminate\Container\Attributes\Singleton;

#[Bind(RedisEventPusher::class)]
#[Singleton]
interface EventPusher
{
    // ...
}
```

Para las vinculaciones que dependen de una condición arbitraria, puedes usar el atributo `BindWhen`. El cierre puede recibir el contenedor y debe devolver `true` cuando la vinculación debe aplicarse. Los atributos `Bind` y `BindWhen` se evalúan en el orden en que se declaran:

```php
use App\Services\BetaEventPusher;
use Illuminate\Container\Attributes\BindWhen;
use Laravel\Pennant\Feature;

#[BindWhen(BetaEventPusher::class, static fn () => Feature::active('beta-events'))]
interface EventPusher
{
    // ...
}
```

> [!NOTE]
> El atributo `BindWhen` requiere PHP 8.5 o superior.

<a name="contextual-binding"></a>
### Vinculación contextual

A veces puedes tener dos clases que utilizan la misma interfaz, pero deseas inyectar implementaciones diferentes en cada clase. Por ejemplo, dos controladores pueden depender de implementaciones diferentes del [contrato](/docs/{{version}}/contracts) `Illuminate\Contracts\Filesystem\Filesystem`. Laravel proporciona una interfaz sencilla y fluida para definir este comportamiento:

```php
use App\Http\Controllers\PhotoController;
use App\Http\Controllers\UploadController;
use App\Http\Controllers\VideoController;
use Illuminate\Contracts\Filesystem\Filesystem;
use Illuminate\Support\Facades\Storage;

$this->app->when(PhotoController::class)
    ->needs(Filesystem::class)
    ->give(function () {
        return Storage::disk('local');
    });

$this->app->when([VideoController::class, UploadController::class])
    ->needs(Filesystem::class)
    ->give(function () {
        return Storage::disk('s3');
    });
```

<a name="contextual-attributes"></a>
### Atributos contextuales

Dado que la vinculación contextual se utiliza a menudo para inyectar implementaciones de controladores o valores de configuración, Laravel ofrece una variedad de atributos de vinculación contextual que permiten inyectar estos tipos de valores sin definir manualmente las vinculaciones contextuales en tus proveedores de servicios.

Por ejemplo, el atributo `Storage` puede usarse para inyectar un [disco de almacenamiento](/docs/{{version}}/filesystem) específico:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Container\Attributes\Storage;
use Illuminate\Contracts\Filesystem\Filesystem;

class PhotoController extends Controller
{
    public function __construct(
        #[Storage('local')] protected Filesystem $filesystem
    ) {
        // ...
    }
}
```

Además del atributo `Storage`, Laravel ofrece los atributos `Auth`, `Cache`, `Config`, `Context`, `DB`, `Give`, `Log`, `RequestAttribute`, `RouteParameter` y [Tag](#tagging):

```php
<?php

namespace App\Http\Controllers;

use App\Contracts\UserRepository;
use App\Models\Organization;
use App\Models\Photo;
use App\Repositories\DatabaseRepository;
use Illuminate\Container\Attributes\Auth;
use Illuminate\Container\Attributes\Cache;
use Illuminate\Container\Attributes\Config;
use Illuminate\Container\Attributes\Context;
use Illuminate\Container\Attributes\DB;
use Illuminate\Container\Attributes\Give;
use Illuminate\Container\Attributes\Log;
use Illuminate\Container\Attributes\RequestAttribute;
use Illuminate\Container\Attributes\RouteParameter;
use Illuminate\Container\Attributes\Tag;
use Illuminate\Contracts\Auth\Guard;
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Database\Connection;
use Psr\Log\LoggerInterface;

class PhotoController extends Controller
{
    public function __construct(
        #[Auth('web')] protected Guard $auth,
        #[Cache('redis')] protected Repository $cache,
        #[Config('app.timezone')] protected string $timezone,
        #[Context('uuid')] protected string $uuid,
        #[Context('ulid', hidden: true)] protected string $ulid,
        #[DB('mysql')] protected Connection $connection,
        #[Give(DatabaseRepository::class)] protected UserRepository $users,
        #[Log('daily')] protected LoggerInterface $log,
        #[RequestAttribute('organization')] protected Organization $organization,
        #[RouteParameter] protected Photo $photo,
        #[Tag('reports')] protected iterable $reports,
    ) {
        // ...
    }
}
```

El atributo `RouteParameter` resolverá el parámetro de ruta que coincide con el nombre de la variable. Si es necesario, puedes especificar explícitamente el nombre del parámetro de ruta: `#[RouteParameter('photo')]`.

El atributo `RequestAttribute` resolverá el valor almacenado bajo la clave dada en la [bolsa de atributos](https://symfony.com/doc/current/components/http_foundation.html#accessing-request-data) de la solicitud actual: `#[RequestAttribute('organization')]`.

Además, Laravel proporciona un atributo `CurrentUser` para inyectar el usuario actualmente autenticado en una ruta o clase determinada:

```php
use App\Models\User;
use Illuminate\Container\Attributes\CurrentUser;

Route::get('/user', function (#[CurrentUser] User $user) {
    return $user;
})->middleware('auth');
```

<a name="defining-custom-attributes"></a>
#### Definir atributos personalizados

Puedes crear tus propios atributos contextuales implementando el contrato `Illuminate\Contracts\Container\ContextualAttribute`. El contenedor llamará al método `resolve` de tu atributo, que debe resolver el valor que se inyectará en la clase que utiliza el atributo. En el ejemplo siguiente, reimplementaremos el atributo `Config` integrado de Laravel:

```php
<?php

namespace App\Attributes;

use Attribute;
use Illuminate\Contracts\Container\Container;
use Illuminate\Contracts\Container\ContextualAttribute;
use ReflectionParameter;

#[Attribute(Attribute::TARGET_PARAMETER)]
class Config implements ContextualAttribute
{
    /**
     * Crear una nueva instancia de atributo
     */
    public function __construct(public string $key, public mixed $default = null)
    {
    }

    /**
     * Resolver el valor de configuración
     *
     * @param  self  $attribute
     * @param  \Illuminate\Contracts\Container\Container  $container
     * @param  \ReflectionParameter  $parameter
     * @return mixed
     */
    public static function resolve(self $attribute, Container $container, ReflectionParameter $parameter)
    {
        return $container->make('config')->get($attribute->key, $attribute->default);
    }
}
```

<a name="binding-primitives"></a>
### Vinculación de valores primitivos

A veces puedes tener una clase que recibe algunas clases inyectadas, pero también necesita un valor primitivo inyectado, como un entero. Puedes usar fácilmente la vinculación contextual para inyectar cualquier valor que tu clase pueda necesitar:

```php
use App\Http\Controllers\UserController;

$this->app->when(UserController::class)
    ->needs('$variableName')
    ->give($value);
```

A veces una clase puede depender de un arreglo de instancias [etiquetadas](#tagging). Usando el método `giveTagged`, puedes inyectar fácilmente todas las vinculaciones del contenedor con esa etiqueta:

```php
$this->app->when(ReportAggregator::class)
    ->needs('$reports')
    ->giveTagged('reports');
```

Si necesitas inyectar un valor de uno de los archivos de configuración de tu aplicación, puedes usar el método `giveConfig`:

```php
$this->app->when(ReportAggregator::class)
    ->needs('$timezone')
    ->giveConfig('app.timezone');
```

<a name="binding-typed-variadics"></a>
### Vinculación de argumentos variádicos tipados

Ocasionalmente, puedes tener una clase que recibe un arreglo de objetos tipados usando un argumento variádico del constructor:

```php
<?php

use App\Models\Filter;
use App\Services\Logger;

class Firewall
{
    /**
     * The filter instances.
     *
     * @var array
     */
    protected $filters;

    /**
     * Crear una nueva instancia de clase
     */
    public function __construct(
        protected Logger $logger,
        Filter ...$filters,
    ) {
        $this->filters = $filters;
    }
}
```

Usando la vinculación contextual, puedes resolver esta dependencia proporcionando al método `give` un cierre que devuelva un arreglo de instancias `Filter` resueltas:

```php
$this->app->when(Firewall::class)
    ->needs(Filter::class)
    ->give(function (Application $app) {
          return [
              $app->make(NullFilter::class),
              $app->make(ProfanityFilter::class),
              $app->make(TooLongFilter::class),
          ];
    });
```

Por comodidad, también puedes proporcionar simplemente un arreglo de nombres de clases que el contenedor resolverá cada vez que `Firewall` necesite instancias `Filter`:

```php
$this->app->when(Firewall::class)
    ->needs(Filter::class)
    ->give([
        NullFilter::class,
        ProfanityFilter::class,
        TooLongFilter::class,
    ]);
```

<a name="variadic-tag-dependencies"></a>
#### Dependencias de etiqueta variádica

A veces una clase puede tener una dependencia variádica cuyo tipo se declara como una clase determinada (`Report ...$reports`). Usando los métodos `needs` y `giveTagged`, puedes inyectar fácilmente todas las vinculaciones del contenedor con esa [etiqueta](#tagging) para la dependencia dada:

```php
$this->app->when(ReportAggregator::class)
    ->needs(Report::class)
    ->giveTagged('reports');
```

<a name="tagging"></a>
### Etiquetado

Ocasionalmente, es posible que necesites resolver todas las vinculaciones de una determinada «categoría». Por ejemplo, quizás estés construyendo un analizador de informes que recibe un arreglo de muchas implementaciones diferentes de la interfaz `Report`. Después de registrar las implementaciones de `Report`, puedes asignarles una etiqueta usando el método `tag`:

```php
$this->app->bind(CpuReport::class, function () {
    // ...
});

$this->app->bind(MemoryReport::class, function () {
    // ...
});

$this->app->tag([CpuReport::class, MemoryReport::class], 'reports');
```

Una vez que los servicios han sido etiquetados, puedes resolverlos todos fácilmente mediante el método `tagged` del contenedor:

```php
$this->app->bind(ReportAnalyzer::class, function (Application $app) {
    return new ReportAnalyzer($app->tagged('reports'));
});
```

<a name="extending-bindings"></a>
### Extender vinculaciones

El método `extend` permite modificar los servicios resueltos. Por ejemplo, cuando se resuelve un servicio, puedes ejecutar código adicional para decorar o configurar el servicio. El método `extend` acepta dos argumentos: la clase del servicio que estás extendiendo y un cierre que debe devolver el servicio modificado. El cierre recibe el servicio que se está resolviendo y la instancia del contenedor:

```php
$this->app->extend(Service::class, function (Service $service, Application $app) {
    return new DecoratedService($service);
});
```

<a name="resolving"></a>
## Resolución

<a name="the-make-method"></a>
### El método `make`

Puedes usar el método `make` para resolver una instancia de clase desde el contenedor. El método `make` acepta el nombre de la clase o interfaz que deseas resolver:

```php
use App\Services\Transistor;

$transistor = $this->app->make(Transistor::class);
```

Si algunas de las dependencias de tu clase no se pueden resolver mediante el contenedor, puedes inyectarlas pasando un arreglo asociativo al método `makeWith`. Por ejemplo, podemos pasar manualmente el argumento del constructor `$id` requerido por el servicio `Transistor`:

```php
use App\Services\Transistor;

$transistor = $this->app->makeWith(Transistor::class, ['id' => 1]);
```

El método `bound` puede usarse para determinar si una clase o interfaz ha sido vinculada explícitamente en el contenedor:

```php
if ($this->app->bound(Transistor::class)) {
    // ...
}
```

Si estás fuera de un proveedor de servicios, en una ubicación de tu código que no tiene acceso a la variable `$app`, puedes usar la [fachada](/docs/{{version}}/facades) `App` o la [función auxiliar](/docs/{{version}}/helpers#method-app) `app` para resolver una instancia de clase desde el contenedor:

```php
use App\Services\Transistor;
use Illuminate\Support\Facades\App;

$transistor = App::make(Transistor::class);

$transistor = app(Transistor::class);
```

Si deseas que la instancia misma del contenedor de Laravel se inyecte en una clase que está siendo resuelta por el contenedor, puedes indicar el tipo de la clase `Illuminate\Container\Container` en el constructor de tu clase:

```php
use Illuminate\Container\Container;

/**
 * Create a new class instance.
 */
public function __construct(
    protected Container $container,
) {}
```

<a name="automatic-injection"></a>
### Inyección automática

Alternativamente, y lo que es importante, puedes indicar el tipo de la dependencia en el constructor de una clase que es resuelta por el contenedor, incluidos [controladores](/docs/{{version}}/controllers), [escuchadores de eventos](/docs/{{version}}/events), [middleware](/docs/{{version}}/middleware) y más. Además, puedes indicar el tipo de dependencias en el método `handle` de [trabajos en cola](/docs/{{version}}/queues). En la práctica, así es como la mayoría de tus objetos deben ser resueltos por el contenedor.

Por ejemplo, puedes indicar el tipo de un servicio definido por tu aplicación en el constructor de un controlador. El servicio se resolverá e inyectará automáticamente en la clase:

```php
<?php

namespace App\Http\Controllers;

use App\Services\AppleMusic;

class PodcastController extends Controller
{
    /**
     * Crear una nueva instancia de controlador
     */
    public function __construct(
        protected AppleMusic $apple,
    ) {}

    /**
     * Mostrar información sobre el podcast indicado
     */
    public function show(string $id): Podcast
    {
        return $this->apple->findPodcast($id);
    }
}
```

<a name="method-invocation-and-injection"></a>
## Invocación e inyección de métodos

A veces es posible que desees invocar un método en una instancia de objeto permitiendo que el contenedor inyecte automáticamente las dependencias de ese método. Por ejemplo, dada la siguiente clase:

```php
<?php

namespace App;

use App\Services\AppleMusic;

class PodcastStats
{
    /**
     * Generar un nuevo informe de estadísticas del podcast
     */
    public function generate(AppleMusic $apple): array
    {
        return [
            // ...
        ];
    }
}
```

Puedes invocar el método `generate` a través del contenedor así:

```php
use App\PodcastStats;
use Illuminate\Support\Facades\App;

$stats = App::call([new PodcastStats, 'generate']);
```

El método `call` acepta cualquier callable de PHP. El método `call` del contenedor incluso puede usarse para invocar un cierre inyectando automáticamente sus dependencias:

```php
use App\Services\AppleMusic;
use Illuminate\Support\Facades\App;

$result = App::call(function (AppleMusic $apple) {
    // ...
});
```

<a name="container-events"></a>
## Eventos del contenedor

El contenedor de servicios dispara un evento cada vez que resuelve un objeto. Puedes escuchar este evento usando el método `resolving`:

```php
use App\Services\Transistor;
use Illuminate\Contracts\Foundation\Application;

$this->app->resolving(Transistor::class, function (Transistor $transistor, Application $app) {
    // Called when container resolves objects of type "Transistor"...
});

$this->app->resolving(function (mixed $object, Application $app) {
    // Called when container resolves object of any type...
});
```

Como puedes ver, el objeto que se está resolviendo se pasará al callback, lo que te permite establecer cualquier propiedad adicional en el objeto antes de entregarlo a su consumidor.

<a name="rebinding"></a>
### Revinculación

El método `rebinding` te permite escuchar cuándo un servicio se vuelve a vincular al contenedor, es decir, cuándo se registra de nuevo o se sobrescribe después de su vinculación inicial. Esto puede ser útil cuando necesitas actualizar dependencias o modificar el comportamiento cada vez que se actualiza una vinculación específica:

```php
use App\Contracts\PodcastPublisher;
use App\Services\SpotifyPublisher;
use App\Services\TransistorPublisher;
use Illuminate\Contracts\Foundation\Application;

$this->app->bind(PodcastPublisher::class, SpotifyPublisher::class);

$this->app->rebinding(
    PodcastPublisher::class,
    function (Application $app, PodcastPublisher $newInstance) {
        //
    },
);

// New binding will trigger rebinding closure...
$this->app->bind(PodcastPublisher::class, TransistorPublisher::class);
```

<a name="psr-11"></a>
## PSR-11

El contenedor de servicios de Laravel implementa la interfaz [PSR-11](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-11-container.md). Por lo tanto, puedes indicar el tipo de la interfaz de contenedor PSR-11 para obtener una instancia del contenedor de Laravel:

```php
use App\Services\Transistor;
use Psr\Container\ContainerInterface;

Route::get('/', function (ContainerInterface $container) {
    $service = $container->get(Transistor::class);

    // ...
});
```

Se lanza una excepción si el identificador dado no se puede resolver. La excepción será una instancia de `Psr\Container\NotFoundExceptionInterface` si el identificador nunca fue vinculado. Si el identificador fue vinculado pero no se pudo resolver, se lanzará una instancia de `Psr\Container\ContainerExceptionInterface`.
