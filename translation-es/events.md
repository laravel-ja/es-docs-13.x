# Eventos

- [Introducción](#introduction)
- [Generación de eventos y escuchadores](#generating-events-and-listeners)
- [Registro de eventos y escuchadores](#registering-events-and-listeners)
    - [Descubrimiento de eventos](#event-discovery)
    - [Registro manual de eventos](#manually-registering-events)
    - [Escuchadores tipo closure](#closure-listeners)
- [Definición de eventos](#defining-events)
- [Definición de escuchadores](#defining-listeners)
- [Escuchadores de eventos en cola](#queued-event-listeners)
    - [Interacción manual con la cola](#manually-interacting-with-the-queue)
    - [Escuchadores de eventos en cola y transacciones de base de datos](#queued-event-listeners-and-database-transactions)
    - [Middleware de escuchadores en cola](#queued-listener-middleware)
    - [Escuchadores en cola cifrados](#encrypted-queued-listeners)
    - [Escuchadores de eventos únicos](#unique-event-listeners)
        - [Mantener los escuchadores únicos hasta que comience el procesamiento](#keeping-listeners-unique-until-processing-begins)
        - [Bloqueos de escuchadores únicos](#unique-listener-locks)
    - [Escuchadores de eventos con debounce](#debounced-event-listeners)
    - [Manejo de trabajos fallidos](#handling-failed-jobs)
- [Envío de eventos](#dispatching-events)
    - [Envío de eventos después de transacciones de base de datos](#dispatching-events-after-database-transactions)
    - [Diferimiento de eventos](#deferring-events)
- [Suscriptores de eventos](#event-subscribers)
    - [Escritura de suscriptores de eventos](#writing-event-subscribers)
    - [Registro de suscriptores de eventos](#registering-event-subscribers)
- [Pruebas](#testing)
    - [Fingir un subconjunto de eventos](#faking-a-subset-of-events)
    - [Falsificaciones de eventos con ámbito](#scoped-event-fakes)

<a name="introduction"></a>
## Introducción

Los eventos de Laravel proporcionan una implementación sencilla del patrón observador, lo que le permite suscribirse y escuchar varios eventos que ocurren dentro de su aplicación. Las clases de eventos suelen almacenarse en el directorio `app/Events`, mientras que sus escuchadores se almacenan en `app/Listeners`. No se preocupe si no ve estos directorios en su aplicación, ya que se crearán automáticamente cuando genere eventos y escuchadores usando los comandos de consola de Artisan.

Los eventos son una excelente manera de desacoplar varios aspectos de su aplicación, ya que un solo evento puede tener varios escuchadores que no dependen entre sí. Por ejemplo, es posible que desee enviar una notificación de Slack a su usuario cada vez que se envíe un pedido. En lugar de acoplar su código de procesamiento de pedidos a su código de notificación de Slack, puede generar un evento `App\Events\OrderShipped` que un escuchador puede recibir y utilizar para enviar una notificación de Slack.

<a name="generating-events-and-listeners"></a>
## Generación de eventos y escuchadores

Para generar rápidamente eventos y escuchadores, puede usar los comandos de Artisan `make:event` y `make:listener`:

```shell
php artisan make:event PodcastProcessed

php artisan make:listener SendPodcastNotification --event=PodcastProcessed
```

Por conveniencia, también puede invocar los comandos de Artisan `make:event` y `make:listener` sin argumentos adicionales. Cuando lo haga, Laravel le solicitará automáticamente el nombre de la clase y, al crear un escuchador, el evento al que debe escuchar:

```shell
php artisan make:event

php artisan make:listener
```

<a name="registering-events-and-listeners"></a>
## Registro de eventos y escuchadores

<a name="event-discovery"></a>
### Descubrimiento de eventos

De forma predeterminada, Laravel encontrará y registrará automáticamente sus escuchadores de eventos escaneando el directorio `Listeners` de su aplicación. Cuando Laravel encuentre algún método de clase escuchadora que comience con `handle` o `__invoke`, registrará esos métodos como escuchadores de eventos para el evento cuyo tipo se declara en la firma del método:

```php
use App\Events\PodcastProcessed;

class SendPodcastNotification
{
    /**
     * Handle the event.
     */
    public function handle(PodcastProcessed $event): void
    {
        // ...
    }
}
```

Puede escuchar varios eventos usando los tipos de unión de PHP:

```php
/**
 * Handle the event.
 */
public function handle(PodcastProcessed|PodcastPublished $event): void
{
    // ...
}
```

Si planea almacenar sus escuchadores en un directorio diferente o dentro de varios directorios, puede instruir a Laravel para que escanee esos directorios usando el método `withEvents` en el archivo `bootstrap/app.php` de su aplicación:

```php
->withEvents(discover: [
    __DIR__.'/../app/Domain/Orders/Listeners',
])
```

Puede escanear escuchadores en varios directorios similares usando el carácter `*` como comodín:

```php
->withEvents(discover: [
    __DIR__.'/../app/Domain/*/Listeners',
])
```

El comando `event:list` puede usarse para enumerar todos los escuchadores registrados dentro de su aplicación:

```shell
php artisan event:list
```

<a name="event-discovery-in-production"></a>
#### Descubrimiento de eventos en producción

Para acelerar su aplicación, debe almacenar en caché un manifiesto de todos los escuchadores de su aplicación usando los comandos de Artisan `optimize` o `event:cache`. Por lo general, este comando debe ejecutarse como parte del [proceso de despliegue](/docs/{{version}}/deployment#optimization) de su aplicación. El framework usará este manifiesto para acelerar el proceso de registro de eventos. El comando `event:clear` puede usarse para eliminar la caché de eventos.

<a name="dynamic-event-discovery"></a>
#### Descubrimiento dinámico de eventos

Para controlar dinámicamente si un escuchador determinado es descubierto, puede implementar la interfaz `ShouldBeDiscovered` en la clase escuchadora y definir un método `shouldBeDiscovered` que devuelva un valor booleano. Si el método devuelve `false`, el escuchador no se registrará durante el descubrimiento de eventos:

```php
use Illuminate\Contracts\Events\ShouldBeDiscovered;

class SendPodcastNotification implements ShouldBeDiscovered
{
    /**
     * Handle the event.
     */
    public function handle(PodcastProcessed $event): void
    {
        // ...
    }

    /**
     * Determinar si el oyente debe ser descubierto
     */
    public static function shouldBeDiscovered(): bool
    {
        return app()->environment('production');
    }
}
```

<a name="manually-registering-events"></a>
### Registro manual de eventos

Usando la fachada `Event`, puede registrar manualmente eventos y sus escuchadores correspondientes dentro del método `boot` de su `AppServiceProvider`:

```php
use App\Domain\Orders\Events\PodcastProcessed;
use App\Domain\Orders\Listeners\SendPodcastNotification;
use Illuminate\Support\Facades\Event;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Event::listen(
        PodcastProcessed::class,
        SendPodcastNotification::class,
    );
}
```

El comando `event:list` puede usarse para enumerar todos los escuchadores registrados dentro de su aplicación:

```shell
php artisan event:list
```

<a name="closure-listeners"></a>
### Escuchadores tipo closure

Normalmente, los escuchadores se definen como clases; sin embargo, también puede registrar manualmente escuchadores de eventos basados en closures en el método `boot` de su `AppServiceProvider`:

```php
use App\Events\PodcastProcessed;
use Illuminate\Support\Facades\Event;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Event::listen(function (PodcastProcessed $event) {
        // ...
    });
}
```

<a name="queueable-anonymous-event-listeners"></a>
#### Escuchadores de eventos anónimos encolables

Al registrar escuchadores de eventos basados en closures, puede envolver la closure del escuchador dentro de la función `Illuminate\Events\queueable` para instruir a Laravel a ejecutar el escuchador usando la [cola](/docs/{{version}}/queues):

```php
use App\Events\PodcastProcessed;
use function Illuminate\Events\queueable;
use Illuminate\Support\Facades\Event;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Event::listen(queueable(function (PodcastProcessed $event) {
        // ...
    }));
}
```

Al igual que los trabajos en cola, puede usar los métodos `onConnection`, `onQueue` y `delay` para personalizar la ejecución del escuchador en cola:

```php
Event::listen(queueable(function (PodcastProcessed $event) {
    // ...
})->onConnection('redis')->onQueue('podcasts')->delay(now()->plus(seconds: 10)));
```

Si desea manejar los fallos de escuchadores anónimos en cola, puede proporcionar una closure al método `catch` mientras define el escuchador `queueable`. Esta closure recibirá la instancia del evento y la instancia de `Throwable` que causó el fallo del escuchador:

```php
use App\Events\PodcastProcessed;
use function Illuminate\Events\queueable;
use Illuminate\Support\Facades\Event;
use Throwable;

Event::listen(queueable(function (PodcastProcessed $event) {
    // ...
})->catch(function (PodcastProcessed $event, Throwable $e) {
    // El oyente en cola falló
}));
```

<a name="wildcard-event-listeners"></a>
#### Escuchadores de eventos comodín

También puede registrar escuchadores usando el carácter `*` como parámetro comodín, lo que le permite capturar varios eventos en el mismo escuchador. Los escuchadores comodín reciben el nombre del evento como primer argumento y todo el arreglo de datos del evento como segundo argumento:

```php
Event::listen('event.*', function (string $eventName, array $data) {
    // ...
});
```

<a name="defining-events"></a>
## Definición de eventos

Una clase de evento es esencialmente un contenedor de datos que contiene la información relacionada con el evento. Por ejemplo, supongamos que un evento `App\Events\OrderShipped` recibe un objeto [ORM de Eloquent](/docs/{{version}}/eloquent):

```php
<?php

namespace App\Events;

use App\Models\Order;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class OrderShipped
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    /**
     * Crear una nueva instancia de evento
     */
    public function __construct(
        public Order $order,
    ) {}
}
```

Como puede ver, esta clase de evento no contiene lógica. Es un contenedor para la instancia de `App\Models\Order` que fue comprada. El rasgo `SerializesModels` utilizado por el evento serializará correctamente cualquier modelo de Eloquent si el objeto del evento se serializa usando la función `serialize` de PHP, como cuando se utilizan [escuchadores en cola](#queued-event-listeners).

<a name="defining-listeners"></a>
## Definición de escuchadores

A continuación, echemos un vistazo al escuchador de nuestro evento de ejemplo. Los escuchadores de eventos reciben instancias de eventos en su método `handle`. El comando de Artisan `make:listener`, cuando se invoca con la opción `--event`, importará automáticamente la clase de evento adecuada y declarará el tipo del evento en el método `handle`. Dentro del método `handle`, puede realizar cualquier acción necesaria para responder al evento:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;

class SendShipmentNotification
{
    /**
     * Create the event listener.
     */
    public function __construct() {}

    /**
     * Handle the event.
     */
    public function handle(OrderShipped $event): void
    {
        // Access the order using $event->order...
    }
}
```

> [!NOTE]
> Sus escuchadores de eventos también pueden declarar el tipo de cualquier dependencia que necesiten en sus constructores. Todos los escuchadores de eventos se resuelven a través del [contenedor de servicios](/docs/{{version}}/container) de Laravel, por lo que las dependencias se inyectarán automáticamente.

<a name="stopping-the-propagation-of-an-event"></a>
#### Detener la propagación de un evento

En ocasiones, es posible que desee detener la propagación de un evento a otros escuchadores. Puede hacerlo devolviendo `false` desde el método `handle` de su escuchador.

<a name="queued-event-listeners"></a>
## Escuchadores de eventos en cola

Poner escuchadores en cola puede ser beneficioso si su escuchador va a realizar una tarea lenta, como enviar un correo electrónico o realizar una solicitud HTTP. Antes de usar escuchadores en cola, asegúrese de [configurar su cola](/docs/{{version}}/queues) e iniciar un trabajador de cola en su servidor o entorno de desarrollo local.

Para especificar que un escuchador debe ir en cola, agregue la interfaz `ShouldQueue` a la clase escuchadora. Los escuchadores generados por los comandos de Artisan `make:listener` ya tienen esta interfaz importada en el espacio de nombres actual, por lo que puede usarla inmediatamente:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;

class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

¡Eso es todo! Ahora, cuando se envía un evento manejado por este escuchador, el escuchador se pondrá en cola automáticamente mediante el despachador de eventos usando el [sistema de colas](/docs/{{version}}/queues) de Laravel. Si no se lanzan excepciones cuando la cola ejecuta el escuchador, el trabajo en cola se eliminará automáticamente después de terminar su procesamiento.

<a name="customizing-the-queue-connection-queue-name"></a>
#### Personalización de la conexión de la cola, el nombre y el retraso

Si desea personalizar la conexión de la cola, el nombre de la cola o el tiempo de retraso de la cola de un escuchador de eventos, puede usar los atributos `Connection`, `Queue` y `Delay` en su clase escuchadora:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Connection;
use Illuminate\Queue\Attributes\Delay;
use Illuminate\Queue\Attributes\Queue;

#[Connection('sqs')]
#[Queue('listeners')]
#[Delay(60)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```
Si desea definir la conexión de la cola, el nombre de la cola o el retraso del escuchador en tiempo de ejecución, puede definir métodos `viaConnection`, `viaQueue` o `withDelay` en el escuchador:

```php
/**
 * Get the name of the listener's queue connection.
 */
public function viaConnection(): string
{
    return 'sqs';
}

/**
 * Obtener el nombre de la cola del oyente
 */
public function viaQueue(): string
{
    return 'listeners';
}

/**
 * Obtener el número de segundos antes de que se deba procesar el trabajo
 */
public function withDelay(OrderShipped $event): int
{
    return $event->highPriority ? 0 : 60;
}
```

Si desea que todos sus escuchadores en cola usen la misma cola sin personalizar cada clase escuchadora, puede [enrutar el contrato `ShouldQueue` a una cola](/docs/{{version}}/queues#queue-routing) en su lugar.

<a name="conditionally-queueing-listeners"></a>
#### Poner escuchadores en cola condicionalmente

En ocasiones, es posible que necesite determinar si un escuchador debe ponerse en cola según algunos datos que solo están disponibles en tiempo de ejecución. Para lograrlo, se puede agregar un método `shouldQueue` a un escuchador para determinar si el escuchador debe ponerse en cola. Si el método `shouldQueue` devuelve `false`, el escuchador no se pondrá en cola:

```php
<?php

namespace App\Listeners;

use App\Events\OrderCreated;
use Illuminate\Contracts\Queue\ShouldQueue;

class RewardGiftCard implements ShouldQueue
{
    /**
     * Reward a gift card to the customer.
     */
    public function handle(OrderCreated $event): void
    {
        // ...
    }

    /**
     * Determinar si el oyente debe ponerse en cola
     */
    public function shouldQueue(OrderCreated $event): bool
    {
        return $event->order->subtotal >= 5000;
    }
}
```

<a name="manually-interacting-with-the-queue"></a>
### Interacción manual con la cola

Si necesita acceder manualmente a los métodos `delete` y `release` del trabajo subyacente en cola del escuchador, puede hacerlo usando el rasgo `Illuminate\Queue\InteractsWithQueue`. Este rasgo se importa de forma predeterminada en los escuchadores generados y proporciona acceso a estos métodos:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;

class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    /**
     * Manejar el evento
     */
    public function handle(OrderShipped $event): void
    {
        if ($condition) {
            $this->release(30);
        }
    }
}
```

<a name="queued-event-listeners-and-database-transactions"></a>
### Escuchadores de eventos en cola y transacciones de base de datos

Cuando los escuchadores en cola se envían dentro de transacciones de base de datos, la cola puede procesarlos antes de que la transacción de base de datos se confirme. Cuando esto ocurre, cualquier actualización que haya realizado en modelos o registros de base de datos durante la transacción de base de datos puede que aún no se refleje en la base de datos. Además, cualquier modelo o registro de base de datos creado dentro de la transacción puede que no exista en la base de datos. Si su escuchador depende de estos modelos, pueden producirse errores inesperados cuando se procese el trabajo que envía el escuchador en cola.

Si la opción de configuración `after_commit` de su conexión de cola está establecida en `false`, aún puede indicar que un escuchador en cola determinado debe enviarse después de que todas las transacciones de base de datos abiertas se hayan confirmado implementando la interfaz `ShouldQueueAfterCommit` en la clase escuchadora:

```php
<?php

namespace App\Listeners;

use Illuminate\Contracts\Queue\ShouldQueueAfterCommit;
use Illuminate\Queue\InteractsWithQueue;

class SendShipmentNotification implements ShouldQueueAfterCommit
{
    use InteractsWithQueue;
}
```

> [!NOTE]
> Para obtener más información sobre cómo sortear estos problemas, revise la documentación sobre [trabajos en cola y transacciones de base de datos](/docs/{{version}}/queues#jobs-and-database-transactions).

<a name="queued-listener-middleware"></a>
### Middleware de escuchadores en cola

Los escuchadores en cola también pueden utilizar [middleware de trabajos](/docs/{{version}}/queues#job-middleware). El middleware de trabajos le permite envolver con lógica personalizada la ejecución de escuchadores en cola, lo que reduce el código repetitivo en los propios escuchadores. Después de crear el middleware de trabajos, pueden adjuntarse a un escuchador devolviéndolos desde el método `middleware` del escuchador:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use App\Jobs\Middleware\RateLimited;
use Illuminate\Contracts\Queue\ShouldQueue;

class SendShipmentNotification implements ShouldQueue
{
    /**
     * Handle the event.
     */
    public function handle(OrderShipped $event): void
    {
        // Process the event...
    }

    /**
     * Obtener el middleware que debe atravesar el oyente
     *
     * @return array<int, object>
     */
    public function middleware(OrderShipped $event): array
    {
        return [new RateLimited];
    }
}
```

<a name="encrypted-queued-listeners"></a>
#### Escuchadores en cola cifrados

Laravel le permite garantizar la privacidad y la integridad de los datos de un escuchador en cola mediante el [cifrado](/docs/{{version}}/encryption). Para comenzar, simplemente agregue la interfaz `ShouldBeEncrypted` a la clase escuchadora. Una vez que esta interfaz se haya agregado a la clase, Laravel cifrará automáticamente su escuchador antes de ponerlo en una cola:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;

class SendShipmentNotification implements ShouldQueue, ShouldBeEncrypted
{
    // ...
}
```

<a name="unique-event-listeners"></a>
### Escuchadores de eventos únicos

> [!WARNING]
> Los escuchadores únicos requieren un controlador de caché que admita [bloqueos](/docs/{{version}}/cache#atomic-locks). Actualmente, los controladores de caché `memcached`, `redis`, `dynamodb`, `database`, `file` y `array` admiten bloqueos atómicos.

En ocasiones, es posible que desee asegurarse de que solo haya una instancia de un escuchador específico en la cola en cualquier momento. Puede hacerlo implementando la interfaz `ShouldBeUnique` en su clase escuchadora:

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Contracts\Queue\ShouldQueue;

class AcquireProductKey implements ShouldQueue, ShouldBeUnique
{
    public function __invoke(LicenseSaved $event): void
    {
        // ...
    }
}
```

En el ejemplo anterior, el escuchador `AcquireProductKey` es único. Por lo tanto, el escuchador no se pondrá en cola si otra instancia del escuchador ya está en la cola y no ha terminado su procesamiento. Esto garantiza que solo se adquiera una clave de producto para cada licencia, incluso si la licencia se guarda varias veces en rápida sucesión.

En ciertos casos, es posible que desee definir una "clave" específica que haga que el escuchador sea único o puede que desee especificar un tiempo de espera más allá del cual el escuchador ya no seguirá siendo único. Para lograrlo, puede definir propiedades o métodos `uniqueId` y `uniqueFor` en su clase escuchadora. Los métodos reciben la instancia del evento, lo que le permite usar los datos del evento para construir el valor devuelto:

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Queue\ShouldBeUnique;
use Illuminate\Contracts\Queue\ShouldQueue;

class AcquireProductKey implements ShouldQueue, ShouldBeUnique
{
    /**
     * El número de segundos tras los cuales se liberará el bloqueo único del oyente
     *
     * @var int
     */
    public $uniqueFor = 3600;

    public function __invoke(LicenseSaved $event): void
    {
        // ...
    }

    /**
     * Obtener el ID único del oyente
     */
    public function uniqueId(LicenseSaved $event): string
    {
        return 'listener:'.$event->license->id;
    }
}
```

En el ejemplo anterior, el escuchador `AcquireProductKey` es único por ID de licencia. Por lo tanto, cualquier nuevo envío del escuchador para la misma licencia será ignorado hasta que el escuchador existente haya completado su procesamiento. Esto evita que se adquieran claves de producto duplicadas para la misma licencia. Además, si el escuchador existente no se procesa en una hora, el bloqueo único se liberará y se podrá poner en cola otro escuchador con la misma clave única.

> [!WARNING]
> Si su aplicación envía eventos desde varios servidores web o contenedores, debe asegurarse de que todos sus servidores se comuniquen con el mismo servidor central de caché para que Laravel pueda determinar con precisión si un escuchador es único.

<a name="keeping-listeners-unique-until-processing-begins"></a>
#### Mantener los escuchadores únicos hasta que comience el procesamiento

De forma predeterminada, los escuchadores únicos se "desbloquean" después de que un escuchador completa su procesamiento o falla en todos sus reintentos. Sin embargo, puede haber situaciones en las que desee que su escuchador se desbloquee inmediatamente antes de procesarlo. Para lograrlo, su escuchador debe implementar el contrato `ShouldBeUniqueUntilProcessing` en lugar del contrato `ShouldBeUnique`:

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Queue\ShouldBeUniqueUntilProcessing;
use Illuminate\Contracts\Queue\ShouldQueue;

class AcquireProductKey implements ShouldQueue, ShouldBeUniqueUntilProcessing
{
    // ...
}
```

<a name="unique-listener-locks"></a>
#### Bloqueos de escuchadores únicos

Internamente, cuando se envía un escuchador `ShouldBeUnique`, Laravel intenta adquirir un [bloqueo](/docs/{{version}}/cache#atomic-locks) con la clave `uniqueId`. Si el bloqueo ya está retenido, el escuchador no se envía. Este bloqueo se libera cuando el escuchador completa su procesamiento o falla en todos sus reintentos. De forma predeterminada, Laravel utilizará el controlador de caché predeterminado para obtener este bloqueo. Sin embargo, si desea utilizar otro controlador para adquirir el bloqueo, puede definir un método `uniqueVia` que devuelva el controlador de caché que se debe utilizar:

```php
<?php

namespace App\Listeners;

use App\Events\LicenseSaved;
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

class AcquireProductKey implements ShouldQueue, ShouldBeUnique
{
    // ...

    /**
     * Obtener el driver de caché para el bloqueo único del oyente
     */
    public function uniqueVia(LicenseSaved $event): Repository
    {
        return Cache::driver('redis');
    }
}
```

> [!NOTE]
> Si solo necesita limitar el procesamiento concurrente de un escuchador, utilice en su lugar el middleware de trabajos [WithoutOverlapping](/docs/{{version}}/queues#preventing-job-overlaps).

<a name="debounced-event-listeners"></a>
### Escuchadores de eventos con debounce

En ocasiones, es posible que desee manejar solo la instancia más reciente de un evento enviado repetidamente dentro de un período corto. Puede hacerlo agregando el atributo `DebounceFor` a un escuchador en cola:

```php
<?php

namespace App\Listeners;

use App\Events\ProductUpdated;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\DebounceFor;

#[DebounceFor(30)]
class UpdateProductSearchIndex implements ShouldQueue
{
    /**
     * Manejar el evento
     */
    public function handle(ProductUpdated $event): void
    {
        // Actualizar el índice de búsqueda del producto
    }

    /**
     * Obtener el ID de debounce del oyente
     */
    public function debounceId(ProductUpdated $event): string
    {
        return (string) $event->product->getKey();
    }
}
```

En el ejemplo anterior, enviar repetidamente eventos `ProductUpdated` para el mismo producto dentro de `30` segundos aplicará debounce al escuchador para que solo se maneje el evento más reciente. Los diferentes ID de debounce se manejan de forma independiente.

Si desea limitar el tiempo que un evento enviado con frecuencia puede aplazar la ejecución de un escuchador, puede proporcionar el argumento `maxWait` al atributo `DebounceFor`:

```php
#[DebounceFor(30, maxWait: 120)]
class UpdateProductSearchIndex implements ShouldQueue
{
    // ...
}
```

Puede personalizar el almacén de caché utilizado para el seguimiento del debounce definiendo un método `debounceVia` en su escuchador. El método recibe la instancia del evento y debe devolver un repositorio de caché:

```php
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Support\Facades\Cache;

public function debounceVia(ProductUpdated $event): Repository
{
    return Cache::driver('redis');
}
```

Los escuchadores con debounce y los escuchadores únicos son mutuamente excluyentes. Un escuchador que use el atributo `DebounceFor` no debe implementar `ShouldBeUnique`.

> [!WARNING]
> Si su aplicación envía eventos desde varios servidores web o contenedores, debe asegurarse de que todos sus servidores se comuniquen con el mismo servidor central de caché.

<a name="handling-failed-jobs"></a>
### Manejo de trabajos fallidos

En ocasiones, sus escuchadores de eventos en cola pueden fallar. Si el escuchador en cola supera el número máximo de intentos definido por su trabajador de cola, se llamará al método `failed` en su escuchador. El método `failed` recibe la instancia del evento y el `Throwable` que causó el fallo:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\InteractsWithQueue;
use Throwable;

class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    /**
     * Manejar el evento
     */
    public function handle(OrderShipped $event): void
    {
        // ...
    }

    /**
     * Manejar un fallo del trabajo
     */
    public function failed(OrderShipped $event, Throwable $exception): void
    {
        // ...
    }
}
```

<a name="specifying-queued-listener-maximum-attempts"></a>
#### Especificación del número máximo de intentos del escuchador en cola

Si uno de sus escuchadores en cola está experimentando un error, probablemente no desee que siga reintentando indefinidamente. Por lo tanto, Laravel proporciona diversas maneras de especificar cuántas veces o durante cuánto tiempo se puede intentar un escuchador.

Puede usar el atributo `Tries` en su clase escuchadora para especificar cuántas veces se puede intentar el escuchador antes de considerarlo fallido:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\InteractsWithQueue;

#[Tries(5)]
class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    // ...
}
```

Como alternativa a definir cuántas veces se puede intentar un escuchador antes de que falle, puede definir un momento a partir del cual el escuchador ya no debe intentarse. Esto permite intentar un escuchador cualquier número de veces dentro de un plazo determinado. Para definir el momento a partir del cual un escuchador ya no debe intentarse, agregue un método `retryUntil` a su clase escuchadora. Este método debe devolver una instancia de `DateTimeInterface`:

```php
use DateTimeInterface;

/**
 * Determine the time at which the listener should timeout.
 */
public function retryUntil(): DateTimeInterface
{
    return now()->plus(minutes: 5);
}
```

Si están definidos tanto `retryUntil` como `tries`, Laravel da precedencia al método `retryUntil`.

Alternativamente, puede definir una ventana de reintento relativa usando el atributo `RetryFor` en su clase escuchadora:

```php
use Illuminate\Queue\Attributes\RetryFor;

#[RetryFor(minutes: 5)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

<a name="specifying-queued-listener-backoff"></a>
#### Especificación del backoff del escuchador en cola

Si desea configurar cuántos segundos debe esperar Laravel antes de reintentar un escuchador que ha encontrado una excepción, puede usar el atributo `Backoff` en su clase escuchadora:

```php
<?php

namespace App\Listeners;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Backoff;

#[Backoff(3)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

Si requiere una lógica más compleja para determinar el tiempo de backoff del escuchador, puede definir un método `backoff` en su clase escuchadora:

```php
/**
 * Calcular el número de segundos de espera antes de reintentar el oyente en cola
 */
public function backoff(OrderShipped $event): int
{
    return 3;
}
```

Puede configurar fácilmente backoffs "exponenciales" devolviendo un arreglo de valores de backoff desde el método `backoff`. En este ejemplo, el retraso de reintento será de 1 segundo para el primer reintento, 5 segundos para el segundo reintento, 10 segundos para el tercer reintento y 10 segundos para cada reintento posterior si quedan más intentos:

```php
/**
 * Calcular el número de segundos de espera antes de reintentar el oyente en cola
 *
 * @return list<int>
 */
public function backoff(OrderShipped $event): array
{
    return [1, 5, 10];
}
```

<a name="specifying-queued-listener-max-exceptions"></a>
#### Especificación del número máximo de excepciones del escuchador en cola

En ocasiones, es posible que desee especificar que un escuchador en cola puede intentarse muchas veces, pero debe fallar si los reintentos son provocados por un número determinado de excepciones no manejadas (a diferencia de cuando se libera directamente mediante el método `release`). Para lograrlo, puede usar los atributos `Tries` y `MaxExceptions` en su clase escuchadora:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Tries;
use Illuminate\Queue\InteractsWithQueue;

#[Tries(25)]
#[MaxExceptions(3)]
class SendShipmentNotification implements ShouldQueue
{
    use InteractsWithQueue;

    /**
     * Manejar el evento
     */
    public function handle(OrderShipped $event): void
    {
        // Process the event...
    }
}
```

En este ejemplo, el escuchador se reintentará hasta 25 veces. Sin embargo, el escuchador fallará si el escuchador lanza tres excepciones no manejadas.

<a name="specifying-queued-listener-timeout"></a>
#### Especificación del tiempo de espera del escuchador en cola

A menudo, sabe aproximadamente cuánto tiempo espera que tarden sus escuchadores en cola. Por esta razón, Laravel le permite especificar un valor de "tiempo de espera". Si un escuchador tarda en procesarse más que el número de segundos especificado por el valor de tiempo de espera, el trabajador que procesa el escuchador saldrá con un error. Puede definir el número máximo de segundos que se debe permitir que un escuchador se ejecute usando el atributo `Timeout` en su clase escuchadora:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\Timeout;

#[Timeout(120)]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

Si desea indicar que un escuchador debe marcarse como fallido al agotarse el tiempo de espera, puede usar el atributo `FailOnTimeout` en la clase escuchadora:

```php
<?php

namespace App\Listeners;

use App\Events\OrderShipped;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Queue\Attributes\FailOnTimeout;

#[FailOnTimeout]
class SendShipmentNotification implements ShouldQueue
{
    // ...
}
```

<a name="dispatching-events"></a>
## Envío de eventos

Para enviar un evento, puede llamar al método estático `dispatch` en el evento. Este método está disponible en el evento mediante el rasgo `Illuminate\Foundation\Events\Dispatchable`. Cualquier argumento pasado al método `dispatch` se pasará al constructor del evento:

```php
<?php

namespace App\Http\Controllers;

use App\Events\OrderShipped;
use App\Models\Order;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;

class OrderShipmentController extends Controller
{
    /**
     * Ship the given order.
     */
    public function store(Request $request): RedirectResponse
    {
        $order = Order::findOrFail($request->order_id);

        // Lógica de envío de pedidos

        OrderShipped::dispatch($order);

        return redirect('/orders');
    }
}
```

Si desea enviar un evento condicionalmente, puede usar los métodos `dispatchIf` y `dispatchUnless`:

```php
OrderShipped::dispatchIf($condition, $order);

OrderShipped::dispatchUnless($condition, $order);
```

> [!NOTE]
> Al realizar pruebas, puede ser útil verificar que ciertos eventos se enviaron sin activar realmente sus escuchadores. Las [funciones auxiliares de pruebas integradas](#testing) de Laravel lo hacen muy sencillo.

<a name="dispatching-events-after-database-transactions"></a>
### Envío de eventos después de transacciones de base de datos

En ocasiones, es posible que desee instruir a Laravel para que solo envíe un evento después de que la transacción de base de datos activa se confirme. Para hacerlo, puede implementar la interfaz `ShouldDispatchAfterCommit` en la clase del evento.

Esta interfaz instruye a Laravel para que no envíe el evento hasta que se confirme la transacción de base de datos actual. Si la transacción falla, el evento se descartará. Si no hay ninguna transacción de base de datos en curso cuando se envía el evento, el evento se enviará inmediatamente:

```php
<?php

namespace App\Events;

use App\Models\Order;
use Illuminate\Broadcasting\InteractsWithSockets;
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Foundation\Events\Dispatchable;
use Illuminate\Queue\SerializesModels;

class OrderShipped implements ShouldDispatchAfterCommit
{
    use Dispatchable, InteractsWithSockets, SerializesModels;

    /**
     * Crear una nueva instancia de evento
     */
    public function __construct(
        public Order $order,
    ) {}
}
```

<a name="deferring-events"></a>
### Diferimiento de eventos

Los eventos diferidos le permiten retrasar el envío de eventos de modelo y la ejecución de escuchadores de eventos hasta después de que se haya completado un bloque de código específico. Esto es particularmente útil cuando necesita asegurarse de que todos los registros relacionados se hayan creado antes de activar los escuchadores de eventos.

Para diferir eventos, proporcione una closure al método `Event::defer()`:

```php
use App\Models\User;
use Illuminate\Support\Facades\Event;

Event::defer(function () {
    $user = User::create(['name' => 'Victoria Otwell']);

    $user->posts()->create(['title' => 'My first post!']);
});
```

Todos los eventos activados dentro de la closure se enviarán después de ejecutar la closure. Esto garantiza que los escuchadores de eventos tengan acceso a todos los registros relacionados que se crearon durante la ejecución diferida. Si ocurre una excepción dentro de la closure, los eventos diferidos no se enviarán.

Para diferir solo eventos específicos, pase un arreglo de eventos como segundo argumento al método `defer`:

```php
use App\Models\User;
use Illuminate\Support\Facades\Event;

Event::defer(function () {
    $user = User::create(['name' => 'Victoria Otwell']);

    $user->posts()->create(['title' => 'My first post!']);
}, ['eloquent.created: '.User::class]);
```

<a name="event-subscribers"></a>
## Suscriptores de eventos

<a name="writing-event-subscribers"></a>
### Escritura de suscriptores de eventos

Los suscriptores de eventos son clases que pueden suscribirse a varios eventos desde dentro de la propia clase suscriptora, lo que le permite definir varios manejadores de eventos dentro de una sola clase. Los suscriptores deben definir un método `subscribe`, que recibe una instancia de despachador de eventos. Puede llamar al método `listen` en el despachador dado para registrar escuchadores de eventos:

```php
<?php

namespace App\Listeners;

use Illuminate\Auth\Events\Login;
use Illuminate\Auth\Events\Logout;
use Illuminate\Events\Dispatcher;

class UserEventSubscriber
{
    /**
     * Handle user login events.
     */
    public function handleUserLogin(Login $event): void {}

    /**
     * Handle user logout events.
     */
    public function handleUserLogout(Logout $event): void {}

    /**
     * Registrar los oyentes para el suscriptor
     */
    public function subscribe(Dispatcher $events): void
    {
        $events->listen(
            Login::class,
            [UserEventSubscriber::class, 'handleUserLogin']
        );

        $events->listen(
            Logout::class,
            [UserEventSubscriber::class, 'handleUserLogout']
        );
    }
}
```

Si sus métodos escuchadores de eventos están definidos dentro del propio suscriptor, puede resultarle más conveniente devolver un arreglo de eventos y nombres de métodos desde el método `subscribe` del suscriptor. Laravel determinará automáticamente el nombre de la clase del suscriptor al registrar los escuchadores de eventos:

```php
<?php

namespace App\Listeners;

use Illuminate\Auth\Events\Login;
use Illuminate\Auth\Events\Logout;
use Illuminate\Events\Dispatcher;

class UserEventSubscriber
{
    /**
     * Handle user login events.
     */
    public function handleUserLogin(Login $event): void {}

    /**
     * Handle user logout events.
     */
    public function handleUserLogout(Logout $event): void {}

    /**
     * Registrar los oyentes para el suscriptor
     *
     * @return array<string, string>
     */
    public function subscribe(Dispatcher $events): array
    {
        return [
            Login::class => 'handleUserLogin',
            Logout::class => 'handleUserLogout',
        ];
    }
}
```

<a name="registering-event-subscribers"></a>
### Registro de suscriptores de eventos

Después de escribir el suscriptor, Laravel registrará automáticamente los métodos manejadores dentro del suscriptor si siguen las [convenciones de descubrimiento de eventos](#event-discovery) de Laravel. De lo contrario, puede registrar manualmente su suscriptor usando el método `subscribe` de la fachada `Event`. Por lo general, esto debe hacerse dentro del método `boot` de su `AppServiceProvider`:

```php
<?php

namespace App\Providers;

use App\Listeners\UserEventSubscriber;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        Event::subscribe(UserEventSubscriber::class);
    }
}
```

<a name="testing"></a>
## Pruebas

Al probar código que envía eventos, es posible que desee instruir a Laravel para que no ejecute realmente los escuchadores del evento, ya que el código del escuchador puede probarse directamente y por separado del código que envía el evento correspondiente. Por supuesto, para probar el propio escuchador, puede instanciar un escuchador e invocar el método `handle` directamente en su prueba.

Usando el método `fake` de la fachada `Event`, puede evitar que los escuchadores se ejecuten, ejecutar el código bajo prueba y luego verificar qué eventos envió su aplicación usando los métodos `assertDispatched`, `assertNotDispatched` y `assertNothingDispatched`:

```php tab=Pest
<?php

use App\Events\OrderFailedToShip;
use App\Events\OrderShipped;
use Illuminate\Support\Facades\Event;

test('orders can be shipped', function () {
    Event::fake();

    // Realizar el envío del pedido

    // Comprobar que se despachó un evento
    Event::assertDispatched(OrderShipped::class);

    // Assert an event was dispatched twice...
    Event::assertDispatched(OrderShipped::class, 2);

    // Assert an event was dispatched once...
    Event::assertDispatchedOnce(OrderShipped::class);

    // Assert an event was not dispatched...
    Event::assertNotDispatched(OrderFailedToShip::class);

    // Assert that no events were dispatched...
    Event::assertNothingDispatched();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Events\OrderFailedToShip;
use App\Events\OrderShipped;
use Illuminate\Support\Facades\Event;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * Test order shipping.
     */
    public function test_orders_can_be_shipped(): void
    {
        Event::fake();

        // Perform order shipping...

        // Comprobar que se despachó un evento
        Event::assertDispatched(OrderShipped::class);

        // Assert an event was dispatched twice...
        Event::assertDispatched(OrderShipped::class, 2);

        // Assert an event was dispatched once...
        Event::assertDispatchedOnce(OrderShipped::class);

        // Assert an event was not dispatched...
        Event::assertNotDispatched(OrderFailedToShip::class);

        // Assert that no events were dispatched...
        Event::assertNothingDispatched();
    }
}
```

Puede pasar una closure a los métodos `assertDispatched` o `assertNotDispatched` para verificar que se envió un evento que supera una determinada "prueba de veracidad". Si al menos un evento enviado supera la prueba de veracidad dada, la verificación será exitosa:

```php
Event::assertDispatched(function (OrderShipped $event) use ($order) {
    return $event->order->id === $order->id;
});
```

Alternativamente, puede pasar un arreglo de valores de propiedad esperados como segundo argumento a `assertDispatched` o `assertNotDispatched`:

```php
Event::assertDispatched(OrderShipped::class, ['order' => $order]);
```

Todas las propiedades especificadas deben coincidir. Los valores se comparan usando igualdad estricta, mientras que los modelos de Eloquent se comparan usando su método `is`.

Si simplemente desea verificar que un escuchador de eventos está escuchando un evento determinado, puede usar el método `assertListening`:

```php
Event::assertListening(
    OrderShipped::class,
    SendShipmentNotification::class
);
```

> [!WARNING]
> Después de llamar a `Event::fake()`, no se ejecutará ningún escuchador de eventos. Por lo tanto, si sus pruebas utilizan fábricas de modelos que dependen de eventos, como crear un UUID durante el evento `creating` de un modelo, debe llamar a `Event::fake()` **después** de usar sus fábricas.

<a name="faking-a-subset-of-events"></a>
### Falsificación de un subconjunto de eventos

Si solo desea fingir escuchadores de eventos para un conjunto específico de eventos, puede pasarlos al método `fake` o `fakeFor`:

```php tab=Pest
test('orders can be processed', function () {
    Event::fake([
        OrderCreated::class,
    ]);

    $order = Order::factory()->create();

    Event::assertDispatched(OrderCreated::class);

    // Other events are dispatched as normal...
    $order->update([
        // ...
    ]);
});
```

```php tab=PHPUnit
/**
 * Probar el proceso de pedido
 */
public function test_orders_can_be_processed(): void
{
    Event::fake([
        OrderCreated::class,
    ]);

    $order = Order::factory()->create();

    Event::assertDispatched(OrderCreated::class);

    // Other events are dispatched as normal...
    $order->update([
        // ...
    ]);
}
```

Puede fingir todos los eventos excepto un conjunto de eventos especificados usando el método `except`:

```php
Event::fake()->except([
    OrderCreated::class,
]);
```

<a name="scoped-event-fakes"></a>
### Falsificaciones de eventos con ámbito

Si solo desea fingir escuchadores de eventos para una parte de su prueba, puede usar el método `fakeFor`:

```php tab=Pest
<?php

use App\Events\OrderCreated;
use App\Models\Order;
use Illuminate\Support\Facades\Event;

test('orders can be processed', function () {
    $order = Event::fakeFor(function () {
        $order = Order::factory()->create();

        Event::assertDispatched(OrderCreated::class);

        return $order;
    });

    // Los eventos se despachan con normalidad y los observadores se ejecutarán
    $order->update([
        // ...
    ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Events\OrderCreated;
use App\Models\Order;
use Illuminate\Support\Facades\Event;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * Test order process.
     */
    public function test_orders_can_be_processed(): void
    {
        $order = Event::fakeFor(function () {
            $order = Order::factory()->create();

            Event::assertDispatched(OrderCreated::class);

            return $order;
        });

        // Los eventos se despachan con normalidad y los observadores se ejecutarán
        $order->update([
            // ...
        ]);
    }
}
```
