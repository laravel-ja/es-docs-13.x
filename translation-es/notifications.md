# Notificaciones

- [Introducción](#introduction)
- [Generar notificaciones](#generating-notifications)
- [Enviar notificaciones](#sending-notifications)
    - [Uso del trait Notifiable](#using-the-notifiable-trait)
    - [Uso de la fachada Notification](#using-the-notification-facade)
    - [Especificar canales de entrega](#specifying-delivery-channels)
    - [Poner notificaciones en cola](#queueing-notifications)
    - [Notificaciones bajo demanda](#on-demand-notifications)
- [Notificaciones por correo](#mail-notifications)
    - [Formatear mensajes de correo](#formatting-mail-messages)
    - [Personalizar el remitente](#customizing-the-sender)
    - [Personalizar el destinatario](#customizing-the-recipient)
    - [Personalizar el asunto](#customizing-the-subject)
    - [Personalizar el mailer](#customizing-the-mailer)
    - [Personalizar las plantillas](#customizing-the-templates)
    - [Adjuntos](#mail-attachments)
    - [Agregar etiquetas y metadatos](#adding-tags-metadata)
    - [Personalizar el mensaje de Symfony](#customizing-the-symfony-message)
    - [Uso de mailables](#using-mailables)
    - [Vista previa de notificaciones por correo](#previewing-mail-notifications)
- [Notificaciones por correo Markdown](#markdown-mail-notifications)
    - [Generar el mensaje](#generating-the-message)
    - [Escribir el mensaje](#writing-the-message)
    - [Personalizar los componentes](#customizing-the-components)
- [Notificaciones en la base de datos](#database-notifications)
    - [Requisitos previos](#database-prerequisites)
    - [Formatear notificaciones en la base de datos](#formatting-database-notifications)
    - [Acceder a las notificaciones](#accessing-the-notifications)
    - [Marcar notificaciones como leídas](#marking-notifications-as-read)
- [Notificaciones por difusión](#broadcast-notifications)
    - [Requisitos previos](#broadcast-prerequisites)
    - [Formatear notificaciones por difusión](#formatting-broadcast-notifications)
    - [Escuchar notificaciones](#listening-for-notifications)
- [Notificaciones SMS](#sms-notifications)
    - [Requisitos previos](#sms-prerequisites)
    - [Formatear notificaciones SMS](#formatting-sms-notifications)
    - [Personalizar el número "From"](#customizing-the-from-number)
    - [Agregar una referencia de cliente](#adding-a-client-reference)
    - [Enrutamiento de notificaciones SMS](#routing-sms-notifications)
- [Notificaciones de Slack](#slack-notifications)
    - [Requisitos previos](#slack-prerequisites)
    - [Formatear notificaciones de Slack](#formatting-slack-notifications)
    - [Interactividad de Slack](#slack-interactivity)
    - [Enrutamiento de notificaciones de Slack](#routing-slack-notifications)
    - [Notificar espacios de trabajo externos de Slack](#notifying-external-slack-workspaces)
- [Localización de notificaciones](#localizing-notifications)
- [Pruebas](#testing)
- [Eventos de notificación](#notification-events)
- [Canales personalizados](#custom-channels)

<a name="introduction"></a>
## Introducción

Además del soporte para [enviar correo electrónico](/docs/{{version}}/mail), Laravel ofrece soporte para enviar notificaciones mediante una variedad de canales de entrega, como el correo electrónico, los SMS (a través de [Vonage](https://www.vonage.com/communications-apis/), antes conocido como Nexmo) y [Slack](https://slack.com). Además, la comunidad ha creado una gran variedad de [canales de notificación](https://laravel-notification-channels.com/about/#suggesting-a-new-channel) para enviar notificaciones por docenas de canales diferentes. Las notificaciones también pueden almacenarse en una base de datos para que puedan mostrarse en tu interfaz web.

Normalmente, las notificaciones deben ser mensajes breves e informativos que avisen a los usuarios de algo que ocurrió en tu aplicación. Por ejemplo, si estás escribiendo una aplicación de facturación, podrías enviar una notificación de "Factura pagada" a tus usuarios a través de los canales de correo electrónico y SMS.

<a name="generating-notifications"></a>
## Generar notificaciones

En Laravel, cada notificación está representada por una única clase que normalmente se almacena en el directorio `app/Notifications`. No te preocupes si no ves este directorio en tu aplicación: se creará para ti cuando ejecutes el comando de Artisan `make:notification`:

```shell
php artisan make:notification InvoicePaid
```

Este comando colocará una nueva clase de notificación en tu directorio `app/Notifications`. Cada clase de notificación contiene un método `via` y un número variable de métodos para construir el mensaje, como `toMail` o `toDatabase`, que convierten la notificación en un mensaje adaptado a ese canal concreto.

<a name="sending-notifications"></a>
## Enviar notificaciones

<a name="using-the-notifiable-trait"></a>
### Uso del trait Notifiable

Las notificaciones se pueden enviar de dos maneras: usando el método `notify` del trait `Notifiable` o usando la [fachada](/docs/{{version}}/facades) `Notification`. El trait `Notifiable` está incluido de forma predeterminada en el modelo `App\Models\User` de tu aplicación:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use Notifiable;
}
```

El método `notify` que proporciona este trait espera recibir una instancia de notificación:

```php
use App\Notifications\InvoicePaid;

$user->notify(new InvoicePaid($invoice));
```

> [!NOTE]
> Recuerda que puedes usar el trait `Notifiable` en cualquiera de tus modelos. No te limitas a incluirlo solo en tu modelo `User`.

<a name="using-the-notification-facade"></a>
### Uso de la fachada Notification

Como alternativa, puedes enviar notificaciones a través de la [fachada](/docs/{{version}}/facades) `Notification`. Este enfoque es útil cuando necesitas enviar una notificación a varias entidades notificables, como una colección de usuarios. Para enviar notificaciones usando la fachada, pasa todas las entidades notificables y la instancia de notificación al método `send`:

```php
use Illuminate\Support\Facades\Notification;

Notification::send($users, new InvoicePaid($invoice));
```

También puedes enviar notificaciones inmediatamente usando el método `sendNow`. Este método enviará la notificación de inmediato incluso si la notificación implementa la interfaz `ShouldQueue`:

```php
Notification::sendNow($developers, new DeploymentCompleted($deployment));
```

<a name="specifying-delivery-channels"></a>
### Especificar canales de entrega

Cada clase de notificación tiene un método `via` que determina en qué canales se entregará la notificación. Las notificaciones se pueden enviar por los canales `mail`, `database`, `broadcast`, `vonage` y `slack`.

> [!NOTE]
> Si quieres usar otros canales de entrega, como Telegram o Pusher, consulta el sitio web [Laravel Notification Channels](http://laravel-notification-channels.com), impulsado por la comunidad.

El método `via` recibe una instancia `$notifiable`, que será una instancia de la clase a la que se le está enviando la notificación. Puedes usar `$notifiable` para determinar en qué canales debe entregarse la notificación:

```php
/**
 * Get the notification's delivery channels.
 *
 * @return array<int, string>
 */
public function via(object $notifiable): array
{
    return $notifiable->prefers_sms ? ['vonage'] : ['mail', 'database'];
}
```

<a name="queueing-notifications"></a>
### Poner notificaciones en cola

> [!WARNING]
> Antes de poner notificaciones en cola, debes configurar tu cola e [iniciar un trabajador de la cola](/docs/{{version}}/queues#running-the-queue-worker).

Enviar notificaciones puede llevar tiempo, especialmente si el canal necesita hacer una llamada a una API externa para entregar la notificación. Para acelerar el tiempo de respuesta de tu aplicación, puedes poner en cola la notificación añadiendo la interfaz `ShouldQueue` y el trait `Queueable` a tu clase. La interfaz y el trait ya están importados en todas las notificaciones generadas con el comando `make:notification`, así que basta con añadirlos a la declaración de la clase:

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    // ...
}
```

Una vez que la interfaz `ShouldQueue` se haya agregado a tu notificación, puedes enviar la notificación como de costumbre. Laravel detectará la interfaz `ShouldQueue` en la clase y pondrá automáticamente la entrega de la notificación en cola:

```php
$user->notify(new InvoicePaid($invoice));
```

Al poner notificaciones en cola, se creará un trabajo en cola por cada combinación de destinatario y canal. Por ejemplo, se enviarán seis trabajos a la cola si tu notificación tiene tres destinatarios y dos canales.

<a name="delaying-notifications"></a>
#### Retrasar notificaciones

Si quieres retrasar la entrega de la notificación, puedes encadenar el método `delay` a la instancia de la notificación:

```php
$delay = now()->plus(minutes: 10);

$user->notify((new InvoicePaid($invoice))->delay($delay));
```

Puedes pasar un arreglo al método `delay` para especificar la cantidad de retraso para canales específicos:

```php
$user->notify((new InvoicePaid($invoice))->delay([
    'mail' => now()->plus(minutes: 5),
    'sms' => now()->plus(minutes: 10),
]));
```

Como alternativa, puedes definir un método `withDelay` en la propia clase de notificación. El método `withDelay` debe devolver un array de nombres de canal y valores de retraso:

```php
/**
 * Determine the notification's delivery delay.
 *
 * @return array<string, \Illuminate\Support\Carbon>
 */
public function withDelay(object $notifiable): array
{
    return [
        'mail' => now()->plus(minutes: 5),
        'sms' => now()->plus(minutes: 10),
    ];
}
```

> [!WARNING]
> El servicio de cola Amazon SQS tiene un tiempo máximo de retraso de 15 minutos.

<a name="customizing-the-notification-queue-connection"></a>
#### Personalizar la conexión de cola de la notificación

De forma predeterminada, las notificaciones se ponen en cola mediante la conexión de cola predeterminada de tu aplicación. Si quieres usar otra conexión para una notificación concreta, puedes llamar al método `onConnection` desde su constructor:

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    /**
     * Crear una nueva instancia de notificación
     */
    public function __construct()
    {
        $this->onConnection('redis');
    }
}
```

O, si quieres especificar una conexión de cola concreta que se debe usar para cada canal de notificación admitido por la notificación, puedes definir un método `viaConnections` en tu notificación. Este método debe devolver un array de pares de nombre de canal/nombre de conexión de cola:

```php
/**
 * Determine which connections should be used for each notification channel.
 *
 * @return array<string, string>
 */
public function viaConnections(): array
{
    return [
        'mail' => 'redis',
        'database' => 'sync',
    ];
}
```

<a name="customizing-notification-channel-queues"></a>
#### Personalizar las colas de los canales de notificación

Si quieres especificar una cola concreta que se debe usar para cada canal de notificación admitido por la notificación, puedes definir un método `viaQueues` en tu notificación. Este método debe devolver un array de pares de nombre de canal / nombre de cola:

```php
/**
 * Determine which queues should be used for each notification channel.
 *
 * @return array<string, string>
 */
public function viaQueues(): array
{
    return [
        'mail' => 'mail-queue',
        'slack' => 'slack-queue',
    ];
}
```

<a name="customizing-queued-notification-job-properties"></a>
#### Personalizar los atributos del trabajo de notificación en cola

Puedes personalizar el comportamiento del trabajo en cola subyacente definiendo atributos de cola en tu clase de notificación. El trabajo en cola que envía la notificación heredará estos atributos:

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;
use Illuminate\Queue\Attributes\FailOnTimeout;
use Illuminate\Queue\Attributes\MaxExceptions;
use Illuminate\Queue\Attributes\Timeout;
use Illuminate\Queue\Attributes\Tries;

#[Tries(5)]
#[Timeout(120)]
#[MaxExceptions(3)]
#[FailOnTimeout]
class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    // ...
}
```

Si quieres garantizar la privacidad y la integridad de los datos de una notificación en cola mediante [cifrado](/docs/{{version}}/encryption), agrega la interfaz `ShouldBeEncrypted` a tu clase de notificación:

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldBeEncrypted;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue, ShouldBeEncrypted
{
    use Queueable;

    // ...
}
```

Además de definir estos atributos directamente en tu clase de notificación, también puedes definir el atributo `RetryFor` o definir los métodos `backoff` y `retryUntil` para especificar la estrategia de backoff y el tiempo límite de reintento para el trabajo de notificación en cola:

```php
use DateTime;

/**
 * Calcular el número de segundos que hay que esperar antes de reintentar la notificación
 */
public function backoff(): int
{
    return 3;
}

/**
 * Determinar el momento en que la notificación debe agotar el tiempo de espera
 */
public function retryUntil(): DateTime
{
    return now()->plus(minutes: 5);
}
```

> [!NOTE]
> Para obtener más información sobre estos atributos y métodos de trabajo, consulta la documentación sobre [trabajos en cola](/docs/{{version}}/queues#max-job-attempts-and-timeout).

<a name="queued-notification-middleware"></a>
#### Middleware de notificaciones en cola

Las notificaciones en cola pueden definir middleware [igual que los trabajos en cola](/docs/{{version}}/queues#job-middleware). Para empezar, define un método `middleware` en tu clase de notificación. El método `middleware` recibirá las variables `$notifiable` y `$channel`, que te permiten personalizar el middleware devuelto según el destino de la notificación:

```php
use Illuminate\Queue\Middleware\RateLimited;

/**
 * Get the middleware the notification job should pass through.
 *
 * @return array<int, object>
 */
public function middleware(object $notifiable, string $channel)
{
    return match ($channel) {
        'mail' => [new RateLimited('postmark')],
        'slack' => [new RateLimited('slack')],
        default => [],
    };
}
```

<a name="queued-notifications-and-database-transactions"></a>
#### Notificaciones en cola y transacciones de base de datos

Cuando las notificaciones en cola se envían dentro de transacciones de base de datos, la cola puede procesarlas antes de que la transacción de base de datos se confirme. Cuando esto ocurre, es posible que las actualizaciones que hayas realizado en modelos o registros de la base de datos durante la transacción de base de datos aún no se reflejen en la base de datos. Además, es posible que los modelos o registros de la base de datos creados dentro de la transacción aún no existan en la base de datos. Si tu notificación depende de estos modelos, pueden producirse errores inesperados cuando se procese el trabajo que envía la notificación en cola.

Si la opción de configuración `after_commit` de tu conexión de cola está establecida en `false`, aun así puedes indicar que una notificación en cola concreta debe enviarse después de que todas las transacciones de base de datos abiertas se hayan confirmado, llamando al método `afterCommit` al enviar la notificación:

```php
use App\Notifications\InvoicePaid;

$user->notify((new InvoicePaid($invoice))->afterCommit());
```

Como alternativa, puedes llamar al método `afterCommit` desde el constructor de tu notificación:

```php
<?php

namespace App\Notifications;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification implements ShouldQueue
{
    use Queueable;

    /**
     * Crear una nueva instancia de notificación
     */
    public function __construct()
    {
        $this->afterCommit();
    }
}
```

> [!NOTE]
> Para saber más sobre cómo evitar estos problemas, consulta la documentación sobre [trabajos en cola y transacciones de base de datos](/docs/{{version}}/queues#jobs-and-database-transactions).

<a name="determining-if-the-queued-notification-should-be-sent"></a>
#### Determinar si debe enviarse una notificación en cola

Después de que una notificación en cola se haya enviado a la cola para su procesamiento en segundo plano, normalmente será aceptada por un trabajador de la cola y enviada a su destinatario previsto.

Sin embargo, si quieres tomar la decisión final sobre si la notificación en cola debe enviarse después de que la esté procesando un worker de cola, puedes definir un método `shouldSend` en la clase de notificación. Si este método devuelve `false`, la notificación no se enviará:

```php
/**
 * Determine if the notification should be sent.
 */
public function shouldSend(object $notifiable, string $channel): bool
{
    return $this->invoice->isPaid();
}
```

<a name="after-sending-notifications"></a>
#### Después de enviar notificaciones

Si quieres ejecutar código después de que se haya enviado una notificación, puedes definir un método `afterSending` en la clase de notificación. Este método recibirá la entidad notificable, el nombre del canal y la respuesta del canal:

```php
/**
 * Handle the notification after it has been sent.
 */
public function afterSending(object $notifiable, string $channel, mixed $response): void
{
    // ...
}
```

<a name="on-demand-notifications"></a>
### Notificaciones bajo demanda

A veces puede que necesites enviar una notificación a alguien que no está almacenado como "usuario" de tu aplicación. Usando el método `route` de la fachada `Notification`, puedes especificar información de enrutamiento de notificaciones ad hoc antes de enviar la notificación:

```php
use Illuminate\Broadcasting\Channel;
use Illuminate\Support\Facades\Notification;

Notification::route('mail', 'taylor@example.com')
    ->route('vonage', '5555555555')
    ->route('slack', '#slack-channel')
    ->route('broadcast', [new Channel('channel-name')])
    ->notify(new InvoicePaid($invoice));
```

Si quieres proporcionar el nombre del destinatario al enviar una notificación bajo demanda a la ruta `mail`, puedes proporcionar un array que contenga la dirección de correo electrónico como clave y el nombre como valor del primer elemento del array:

```php
Notification::route('mail', [
    'barrett@example.com' => 'Barrett Blair',
])->notify(new InvoicePaid($invoice));
```

Usando el método `routes`, puedes proporcionar información de enrutamiento ad hoc para varios canales de notificación a la vez:

```php
Notification::routes([
    'mail' => ['barrett@example.com' => 'Barrett Blair'],
    'vonage' => '5555555555',
])->notify(new InvoicePaid($invoice));
```

<a name="mail-notifications"></a>
## Notificaciones por correo

<a name="formatting-mail-messages"></a>
### Formatear mensajes de correo

Si una notificación admite enviarse como correo electrónico, debes definir un método `toMail` en la clase de notificación. Este método recibirá una entidad `$notifiable` y debe devolver una instancia de `Illuminate\Notifications\Messages\MailMessage`.

La clase `MailMessage` contiene algunos métodos simples para ayudarte a construir mensajes de correo electrónico transaccionales. Los mensajes de correo pueden contener líneas de texto, así como una "llamada a la acción". Veamos un ejemplo de método `toMail`:

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    $url = url('/invoice/'.$this->invoice->id);

    return (new MailMessage)
        ->greeting('Hello!')
        ->line('One of your invoices has been paid!')
        ->lineIf($this->amount > 0, "Amount paid: {$this->amount}")
        ->action('View Invoice', $url)
        ->line('Thank you for using our application!');
}
```

> [!NOTE]
> Ten en cuenta que estamos usando `$this->invoice->id` en nuestro método `toMail`. Puedes pasar cualquier dato que tu notificación necesite para generar su mensaje al constructor de la notificación.

En este ejemplo, registramos un saludo, una línea de texto, una llamada a la acción y después otra línea de texto. Los métodos proporcionados por el objeto `MailMessage` hacen que sea simple y rápido formatear pequeños correos electrónicos transaccionales. Entonces, el canal de correo convertirá los componentes del mensaje en una hermosa plantilla de correo HTML adaptable, con su equivalente en texto plano. Aquí tienes un ejemplo de un correo electrónico generado por el canal `mail`:

<img src="https://laravel.com/img/docs/notification-example-2.png">

> [!NOTE]
> Al enviar notificaciones por correo, asegúrate de establecer la opción de configuración `name` en tu archivo de configuración `config/app.php`. Este valor se utilizará en el encabezado y el pie de página de tus mensajes de notificación por correo.

<a name="error-messages"></a>
#### Mensajes de error

Algunas notificaciones informan a los usuarios de errores, como un pago de factura fallido. Puedes indicar que un mensaje de correo trata sobre un error llamando al método `error` al construir tu mensaje. Cuando se usa el método `error` en un mensaje de correo, el botón de llamada a la acción será rojo en lugar de negro:

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->error()
        ->subject('Invoice Payment Failed')
        ->line('...');
}
```

<a name="other-mail-notification-formatting-options"></a>
#### Otras opciones de formato de notificaciones por correo

En lugar de definir las "líneas" de texto en la clase de notificación, puedes usar el método `view` para especificar una plantilla personalizada que se debe usar para renderizar el correo electrónico de la notificación:

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)->view(
        'mail.invoice.paid', ['invoice' => $this->invoice]
    );
}
```

Puedes especificar una vista de texto plano para el mensaje de correo pasando el nombre de la vista como segundo elemento de un array que se pasa al método `view`:

```php
/**
 * Obtener la representación de correo de la notificación
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)->view(
        ['mail.invoice.paid', 'mail.invoice.paid-text'],
        ['invoice' => $this->invoice]
    );
}
```

O, si tu mensaje solo tiene una vista de texto plano, puedes utilizar el método `text`:

```php
/**
 * Obtener la representación de correo de la notificación
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)->text(
        'mail.invoice.paid-text', ['invoice' => $this->invoice]
    );
}
```

<a name="customizing-the-sender"></a>
### Personalizar el remitente

De forma predeterminada, el remitente del correo electrónico se define en el archivo de configuración `config/mail.php`. Sin embargo, puedes especificar la dirección "from" para una notificación concreta usando el método `from`:

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->from('barrett@example.com', 'Barrett Blair')
        ->line('...');
}
```

<a name="customizing-the-recipient"></a>
### Personalizar el destinatario

Al enviar notificaciones a través del canal `mail`, el sistema de notificaciones buscará automáticamente una propiedad `email` en tu entidad notificable. Puedes personalizar qué dirección de correo electrónico se utiliza para entregar la notificación definiendo un método `routeNotificationForMail` en la entidad notificable:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Enrutar las notificaciones para el canal de correo
     *
     * @return  array<string, string>|string
     */
    public function routeNotificationForMail(Notification $notification): array|string
    {
        // Return email address only...
        return $this->email_address;

        // Return email address and name...
        return [$this->email_address => $this->name];
    }
}
```

<a name="customizing-the-subject"></a>
### Personalizar el asunto

De forma predeterminada, el asunto del correo electrónico es el nombre de clase de la notificación formateado en "Title Case". Así, si tu clase de notificación se llama `InvoicePaid`, el asunto del correo electrónico será `Invoice Paid`. Si quieres especificar un asunto diferente para el mensaje, puedes llamar al método `subject` al construir tu mensaje:

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->subject('Notification Subject')
        ->line('...');
}
```

<a name="customizing-the-mailer"></a>
### Personalizar el mailer

De forma predeterminada, la notificación por correo electrónico se enviará usando el mailer predeterminado definido en el archivo de configuración `config/mail.php`. Sin embargo, puedes especificar un mailer diferente en tiempo de ejecución llamando al método `mailer` al construir tu mensaje:

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->mailer('postmark')
        ->line('...');
}
```

<a name="customizing-the-templates"></a>
### Personalizar las plantillas

Puedes modificar la plantilla HTML y de texto plano utilizada por las notificaciones por correo publicando los recursos del paquete de notificaciones. Después de ejecutar este comando, las plantillas de notificaciones por correo se ubicarán en el directorio `resources/views/vendor/notifications`:

```shell
php artisan vendor:publish --tag=laravel-notifications
```

<a name="mail-attachments"></a>
### Adjuntos

Para agregar adjuntos a una notificación por correo electrónico, usa el método `attach` mientras construyes tu mensaje. El método `attach` acepta la ruta absoluta al archivo como primer argumento:

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attach('/path/to/file');
}
```

> [!NOTE]
> El método `attach` ofrecido por los mensajes de correo de notificación también acepta [objetos adjuntables](/docs/{{version}}/mail#attachable-objects). Consulta la documentación completa sobre [objetos adjuntables](/docs/{{version}}/mail#attachable-objects) para obtener más información.

Al adjuntar archivos a un mensaje, también puedes especificar el nombre para mostrar y/o el tipo MIME pasando un `array` como segundo argumento al método `attach`:

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attach('/path/to/file', [
            'as' => 'name.pdf',
            'mime' => 'application/pdf',
        ]);
}
```

Cuando sea necesario, se pueden adjuntar varios archivos a un mensaje usando el método `attachMany`:

```php
/**
 * Obtener la representación de correo de la notificación
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attachMany([
            '/path/to/forge.svg',
            '/path/to/vapor.svg' => [
                'as' => 'Logo.svg',
                'mime' => 'image/svg+xml',
            ],
        ]);
}
```

Puedes usar el método `attachFromStorageDisk` para adjuntar un archivo que existe en un [disco de sistema de archivos](/docs/{{version}}/filesystem) concreto. Este método acepta el nombre del disco y la ruta al archivo en ese disco:

```php
use App\Mail\InvoicePaid as InvoicePaidMailable;

/**
 * Obtener la representación de correo de la notificación
 */
public function toMail(object $notifiable): Mailable
{
    return (new InvoicePaidMailable($this->invoice))
        ->to($notifiable->email)
        ->attachFromStorageDisk('s3', '/path/to/file', 'invoice.pdf', [
            'mime' => 'application/pdf',
        ]);
}
```

<a name="raw-data-attachments"></a>
#### Adjuntos de datos sin formato

El método `attachData` se puede usar para adjuntar una cadena sin formato de bytes como adjunto. Al llamar al método `attachData`, debes proporcionar el nombre de archivo que se debe asignar al adjunto:

```php
/**
 * Obtener la representación de correo de la notificación
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Hello!')
        ->attachData($this->pdf, 'name.pdf', [
            'mime' => 'application/pdf',
        ]);
}
```

<a name="adding-tags-metadata"></a>
### Agregar etiquetas y metadatos

Algunos proveedores de correo electrónico de terceros, como Mailgun y Postmark, admiten "etiquetas" y "metadatos" de mensaje, que pueden usarse para agrupar y rastrear los correos electrónicos enviados por tu aplicación. Puedes agregar etiquetas y metadatos a un mensaje de correo electrónico a través de los métodos `tag` y `metadata`:

```php
/**
 * Obtener la representación de correo de la notificación
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->greeting('Comment Upvoted!')
        ->tag('upvote')
        ->metadata('comment_id', $this->comment->id);
}
```

Si tu aplicación está usando el controlador de Mailgun, puedes consultar la documentación de Mailgun para obtener más información sobre [etiquetas](https://documentation.mailgun.com/docs/mailgun/user-manual/tracking-messages/#tags) y [metadatos](https://documentation.mailgun.com/docs/mailgun/user-manual/sending-messages/#attaching-metadata-to-messages). Del mismo modo, también puedes consultar la documentación de Postmark para obtener más información sobre su compatibilidad con [etiquetas](https://postmarkapp.com/blog/tags-support-for-smtp) y [metadatos](https://postmarkapp.com/support/article/1125-custom-metadata-faq).

Si tu aplicación está usando Amazon SES para enviar correos electrónicos, debes usar el método `metadata` para adjuntar [etiquetas de SES](https://docs.aws.amazon.com/ses/latest/APIReference/API_MessageTag.html) al mensaje.

<a name="customizing-the-symfony-message"></a>
### Personalizar el mensaje de Symfony

El método `withSymfonyMessage` de la clase `MailMessage` te permite registrar un closure que se invocará con la instancia del mensaje de Symfony antes de enviarlo. Así, puedes personalizar el mensaje en detalle antes de que se entregue:

```php
use Symfony\Component\Mime\Email;

/**
 * Obtener la representación de correo de la notificación
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->withSymfonyMessage(function (Email $message) {
            $message->getHeaders()->addTextHeader(
                'Custom-Header', 'Header Value'
            );
        });
}
```

<a name="using-mailables"></a>
### Uso de mailables

Si es necesario, puedes devolver un [objeto mailable](/docs/{{version}}/mail) completo desde el método `toMail` de tu notificación. Al devolver un `Mailable` en lugar de un `MailMessage`, deberás especificar el destinatario del mensaje usando el método `to` del objeto mailable:

```php
use App\Mail\InvoicePaid as InvoicePaidMailable;
use Illuminate\Mail\Mailable;

/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): Mailable
{
    return (new InvoicePaidMailable($this->invoice))
        ->to($notifiable->email);
}
```

<a name="mailables-and-on-demand-notifications"></a>
#### Mailables y notificaciones bajo demanda

Si estás enviando una [notificación bajo demanda](#on-demand-notifications), la instancia `$notifiable` proporcionada al método `toMail` será una instancia de `Illuminate\Notifications\AnonymousNotifiable`, que ofrece un método `routeNotificationFor` que se puede usar para recuperar la dirección de correo electrónico a la que debe enviarse la notificación bajo demanda:

```php
use App\Mail\InvoicePaid as InvoicePaidMailable;
use Illuminate\Notifications\AnonymousNotifiable;
use Illuminate\Mail\Mailable;

/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): Mailable
{
    $address = $notifiable instanceof AnonymousNotifiable
        ? $notifiable->routeNotificationFor('mail')
        : $notifiable->email;

    return (new InvoicePaidMailable($this->invoice))
        ->to($address);
}
```

<a name="previewing-mail-notifications"></a>
### Vista previa de notificaciones por correo

Al diseñar una plantilla de notificación por correo, resulta útil previsualizar rápidamente en el navegador el mensaje renderizado, como se hace con una plantilla Blade. Por este motivo, Laravel te permite devolver directamente desde el closure de una ruta o desde un controlador cualquier mensaje generado por una notificación por correo. Cuando se devuelve un `MailMessage`, este se renderiza y se muestra en el navegador, de modo que puedes previsualizar su diseño sin enviarlo a una dirección de correo real:

```php
use App\Models\Invoice;
use App\Notifications\InvoicePaid;

Route::get('/notification', function () {
    $invoice = Invoice::find(1);

    return (new InvoicePaid($invoice))
        ->toMail($invoice->user);
});
```

<a name="markdown-mail-notifications"></a>
## Notificaciones por correo Markdown

Las notificaciones por correo Markdown te permiten aprovechar las plantillas predefinidas de las notificaciones por correo, a la vez que te dan más libertad para escribir mensajes más largos y personalizados. Como los mensajes están escritos en Markdown, Laravel puede renderizar hermosas plantillas HTML adaptables para los mensajes, generando también automáticamente su equivalente en texto plano.

<a name="generating-the-message"></a>
### Generar el mensaje

Para generar una notificación con su plantilla Markdown correspondiente, puedes usar la opción `--markdown` del comando de Artisan `make:notification`:

```shell
php artisan make:notification InvoicePaid --markdown=mail.invoice.paid
```

Como todas las demás notificaciones por correo, las notificaciones que usan plantillas Markdown deben definir un método `toMail` en su clase de notificación. Sin embargo, en lugar de usar los métodos `line` y `action` para construir la notificación, usa el método `markdown` para especificar el nombre de la plantilla Markdown que se debe usar. Puedes pasar como segundo argumento del método un array de datos que desees poner a disposición de la plantilla:

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    $url = url('/invoice/'.$this->invoice->id);

    return (new MailMessage)
        ->subject('Invoice Paid')
        ->markdown('mail.invoice.paid', ['url' => $url]);
}
```

<a name="writing-the-message"></a>
### Escribir el mensaje

Las notificaciones por correo Markdown utilizan una combinación de componentes Blade y sintaxis Markdown que te permite construir notificaciones fácilmente aprovechando los componentes de notificación preconstruidos de Laravel:

```blade
<x-mail::message>
# Invoice Paid

Your invoice has been paid!

<x-mail::button :url="$url">
View Invoice
</x-mail::button>

Thanks,<br>
{{ config('app.name') }}
</x-mail::message>
```

> [!NOTE]
> No uses una sangría excesiva al escribir correos Markdown. Según los estándares de Markdown, los analizadores de Markdown renderizarán el contenido sangrado como bloques de código.

<a name="button-component"></a>
#### Componente de botón

El componente de botón renderiza un enlace de botón centrado. El componente acepta dos argumentos, una `url` y un `color` opcional. Los colores admitidos son `primary`, `green` y `red`. Puedes agregar tantos componentes de botón a una notificación como desees:

```blade
<x-mail::button :url="$url" color="green">
View Invoice
</x-mail::button>
```

<a name="panel-component"></a>
#### Componente de panel

El componente de panel renderiza el bloque de texto dado en un panel que tiene un color de fondo ligeramente diferente al resto de la notificación. Esto te permite llamar la atención sobre un bloque de texto concreto:

```blade
<x-mail::panel>
This is the panel content.
</x-mail::panel>
```

<a name="table-component"></a>
#### Componente de tabla

El componente de tabla te permite transformar una tabla Markdown en una tabla HTML. El componente acepta la tabla Markdown como su contenido. La alineación de columnas de la tabla se admite usando la sintaxis de alineación de tablas Markdown predeterminada:

```blade
<x-mail::table>
| Laravel       | Table         | Example       |
| ------------- | :-----------: | ------------: |
| Col 2 is      | Centered      | $10           |
| Col 3 is      | Right-Aligned | $20           |
</x-mail::table>
```

<a name="customizing-the-components"></a>
### Personalizar los componentes

Puedes exportar todos los componentes de notificación Markdown a tu propia aplicación para personalizarlos. Para exportar los componentes, usa el comando de Artisan `vendor:publish` para publicar la etiqueta de recurso `laravel-mail`:

```shell
php artisan vendor:publish --tag=laravel-mail
```

Este comando publicará los componentes de correo Markdown en el directorio `resources/views/vendor/mail`. El directorio `mail` contendrá un directorio `html` y un directorio `text`, cada uno con sus respectivas representaciones de cada componente disponible. Puedes personalizar estos componentes como desees.

<a name="customizing-the-css"></a>
#### Personalizar el CSS

Después de exportar los componentes, el directorio `resources/views/vendor/mail/html/themes` contendrá un archivo `default.css`. Puedes personalizar el CSS en este archivo y tus estilos se incorporarán automáticamente a las representaciones HTML de tus notificaciones Markdown.

Si quieres construir un tema completamente nuevo para los componentes Markdown de Laravel, puedes colocar un archivo CSS dentro del directorio `html/themes`. Después de nombrar y guardar tu archivo CSS, actualiza la opción `theme` del archivo de configuración `mail` para que coincida con el nombre de tu nuevo tema.

Para personalizar el tema de una notificación individual, puedes llamar al método `theme` mientras construyes el mensaje de correo de la notificación. El método `theme` acepta el nombre del tema que se debe usar al enviar la notificación:

```php
/**
 * Get the mail representation of the notification.
 */
public function toMail(object $notifiable): MailMessage
{
    return (new MailMessage)
        ->theme('invoice')
        ->subject('Invoice Paid')
        ->markdown('mail.invoice.paid', ['url' => $url]);
}
```

<a name="database-notifications"></a>
## Notificaciones en la base de datos

<a name="database-prerequisites"></a>
### Requisitos previos

El canal de notificación `database` almacena la información de la notificación en una tabla de la base de datos. Esta tabla contendrá información como el tipo de notificación, así como una estructura de datos JSON que describe la notificación.

Puedes consultar la tabla para mostrar las notificaciones en la interfaz de usuario de tu aplicación. Pero antes de poder hacer eso, deberás crear una tabla de base de datos para guardar tus notificaciones. Puedes usar el comando `make:notifications-table` para generar una [migración](/docs/{{version}}/migrations) con el esquema de tabla adecuado:

```shell
php artisan make:notifications-table

php artisan migrate
```

> [!NOTE]
> Si tus modelos notificables están usando [claves primarias UUID o ULID](/docs/{{version}}/eloquent#uuid-and-ulid-keys), debes reemplazar el método `morphs` por [uuidMorphs](/docs/{{version}}/migrations#column-method-uuidMorphs) o [ulidMorphs](/docs/{{version}}/migrations#column-method-ulidMorphs) en la migración de la tabla de notificaciones.

<a name="formatting-database-notifications"></a>
### Formatear notificaciones en la base de datos

Si una notificación admite almacenarse en una tabla de base de datos, debes definir un método `toDatabase` o `toArray` en la clase de notificación. Este método recibirá una entidad `$notifiable` y debe devolver un array PHP simple. El array devuelto se codificará como JSON y se almacenará en la columna `data` de tu tabla `notifications`. Veamos un ejemplo de método `toArray`:

```php
/**
 * Get the array representation of the notification.
 *
 * @return array<string, mixed>
 */
public function toArray(object $notifiable): array
{
    return [
        'invoice_id' => $this->invoice->id,
        'amount' => $this->invoice->amount,
    ];
}
```

Cuando una notificación se almacena en la base de datos de tu aplicación, la columna `type` se establecerá de forma predeterminada en el nombre de clase de la notificación, y la columna `read_at` será `null`. Sin embargo, puedes personalizar este comportamiento definiendo los métodos `databaseType` e `initialDatabaseReadAtValue` en tu clase de notificación:

```php
use Illuminate\Support\Carbon;

/**
 * Get the notification's database type.
 */
public function databaseType(object $notifiable): string
{
    return 'invoice-paid';
}

/**
 * Obtener el valor inicial de la columna "read_at"
 */
public function initialDatabaseReadAtValue(): ?Carbon
{
    return null;
}
```

<a name="todatabase-vs-toarray"></a>
#### `toDatabase` frente a `toArray`

El método `toArray` también lo utiliza el canal `broadcast` para determinar qué datos se deben difundir a tu frontend basado en JavaScript. Si quieres tener dos representaciones distintas en forma de arreglo para los canales `database` y `broadcast`, debes definir un método `toDatabase` en lugar de un método `toArray`.

<a name="accessing-the-notifications"></a>
### Acceder a las notificaciones

Una vez que las notificaciones se almacenan en la base de datos, necesitas una forma conveniente de acceder a ellas desde tus entidades notificables. El trait `Illuminate\Notifications\Notifiable`, que está incluido en el modelo `App\Models\User` predeterminado de Laravel, incluye una [relación de Eloquent](/docs/{{version}}/eloquent-relationships) `notifications` que devuelve las notificaciones de la entidad. Para obtener notificaciones, puedes acceder a este método como cualquier otra relación de Eloquent. De forma predeterminada, las notificaciones se ordenarán por la marca de tiempo `created_at`, con las notificaciones más recientes al principio de la colección:

```php
$user = App\Models\User::find(1);

foreach ($user->notifications as $notification) {
    echo $notification->type;
}
```

Si quieres recuperar solo las notificaciones "no leídas", puedes usar la relación `unreadNotifications`. De nuevo, estas notificaciones se ordenarán por la marca de tiempo `created_at`, con las notificaciones más recientes al principio de la colección:

```php
$user = App\Models\User::find(1);

foreach ($user->unreadNotifications as $notification) {
    echo $notification->type;
}
```

Si quieres recuperar solo las notificaciones "leídas", puedes usar la relación `readNotifications`:

```php
$user = App\Models\User::find(1);

foreach ($user->readNotifications as $notification) {
    echo $notification->type;
}
```

> [!NOTE]
> Para acceder a tus notificaciones desde tu cliente JavaScript, debes definir un controlador de notificaciones para tu aplicación que devuelva las notificaciones de una entidad notificable, como el usuario actual. Después puedes hacer una solicitud HTTP a la URL de ese controlador desde tu cliente JavaScript.

<a name="marking-notifications-as-read"></a>
### Marcar notificaciones como leídas

Normalmente, querrás marcar una notificación como "leída" cuando un usuario la vea. El trait `Illuminate\Notifications\Notifiable` proporciona el método `markAsRead`, que actualiza la columna `read_at` en el registro de la notificación en la base de datos:

```php
$user = App\Models\User::find(1);

foreach ($user->unreadNotifications as $notification) {
    $notification->markAsRead();
}
```

Sin embargo, en lugar de recorrer cada notificación en un bucle, puedes usar el método `markAsRead` directamente en una colección de notificaciones:

```php
$user->unreadNotifications->markAsRead();
```

También puedes usar una consulta de actualización masiva para marcar todas las notificaciones como leídas sin recuperarlas de la base de datos:

```php
$user = App\Models\User::find(1);

$user->unreadNotifications()->update(['read_at' => now()]);
```

Puedes `delete` las notificaciones para eliminarlas por completo de la tabla:

```php
$user->notifications()->delete();
```

<a name="broadcast-notifications"></a>
## Notificaciones por difusión

<a name="broadcast-prerequisites"></a>
### Requisitos previos

Antes de difundir notificaciones, debes configurar y familiarizarte con los servicios de [difusión de eventos](/docs/{{version}}/broadcasting) de Laravel. La difusión de eventos proporciona una forma de reaccionar a eventos de Laravel del lado del servidor desde tu frontend basado en JavaScript.

<a name="formatting-broadcast-notifications"></a>
### Formatear notificaciones por difusión

El canal `broadcast` difunde notificaciones usando los servicios de [difusión de eventos](/docs/{{version}}/broadcasting) de Laravel, lo que permite a tu frontend basado en JavaScript recibir notificaciones en tiempo real. Si una notificación admite difusión, puedes definir un método `toBroadcast` en la clase de notificación. Este método recibirá una entidad `$notifiable` y debe devolver una instancia de `BroadcastMessage`. Si no existe el método `toBroadcast`, se usará el método `toArray` para reunir los datos que se deben difundir. Los datos devueltos se codificarán como JSON y se difundirán a tu frontend basado en JavaScript. Veamos un ejemplo de método `toBroadcast`:

```php
use Illuminate\Notifications\Messages\BroadcastMessage;

/**
 * Get the broadcastable representation of the notification.
 */
public function toBroadcast(object $notifiable): BroadcastMessage
{
    return new BroadcastMessage([
        'invoice_id' => $this->invoice->id,
        'amount' => $this->invoice->amount,
    ]);
}
```

<a name="broadcast-queue-configuration"></a>
#### Configuración de la cola de difusión

Todas las notificaciones por difusión se ponen en cola para su difusión. Si quieres configurar la conexión de cola o el nombre de cola que se utiliza para poner en cola la operación de difusión, puedes usar los métodos `onConnection` y `onQueue` de `BroadcastMessage`:

```php
return (new BroadcastMessage($data))
    ->onConnection('sqs')
    ->onQueue('broadcasts');
```

<a name="customizing-the-notification-type"></a>
#### Personalizar el tipo de notificación

Además de los datos que especificas, todas las notificaciones por difusión también tienen un campo `type` que contiene el nombre de clase completo de la notificación. Si quieres personalizar el `type` de la notificación, puedes definir un método `broadcastType` en la clase de notificación:

```php
/**
 * Get the type of the notification being broadcast.
 */
public function broadcastType(): string
{
    return 'broadcast.message';
}
```

<a name="listening-for-notifications"></a>
### Escuchar notificaciones

Las notificaciones se difundirán en un canal privado formateado usando la convención `{notifiable}.{id}`. Así, si estás enviando una notificación a una instancia de `App\Models\User` con un ID de `1`, la notificación se difundirá en el canal privado `App.Models.User.1`. Cuando uses [Laravel Echo](/docs/{{version}}/broadcasting#client-side-installation), puedes escuchar fácilmente notificaciones en un canal usando el método `notification`:

```js
Echo.private('App.Models.User.' + userId)
    .notification((notification) => {
        console.log(notification.type);
    });
```

<a name="using-react-or-vue"></a>
#### Uso de React, Vue o Svelte

Laravel Echo incluye hooks de React, Vue y Svelte que hacen que escuchar notificaciones sea muy sencillo. Para empezar, invoca el hook `useEchoNotification`, que se utiliza para escuchar notificaciones. El hook `useEchoNotification` abandonará automáticamente los canales cuando el componente que lo consume se desmonte:

```js tab=React
import { useEchoNotification } from "@laravel/echo-react";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoNotification } from "@laravel/echo-vue";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
);
</script>
```

```svelte tab=Svelte
<script>
import { useEchoNotification } from "@laravel/echo-svelte";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
);
</script>
```

De forma predeterminada, el hook escucha todas las notificaciones. Para especificar los tipos de notificación que quieres escuchar, puedes proporcionar una cadena o un array de tipos a `useEchoNotification`:

```js tab=React
import { useEchoNotification } from "@laravel/echo-react";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
```

```vue tab=Vue
<script setup lang="ts">
import { useEchoNotification } from "@laravel/echo-vue";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
</script>
```

```svelte tab=Svelte
<script>
import { useEchoNotification } from "@laravel/echo-svelte";

useEchoNotification(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
</script>
```

También puedes especificar la forma de los datos del payload de la notificación, proporcionando mayor seguridad de tipos y comodidad al editar:

```ts
type InvoicePaidNotification = {
    invoice_id: number;
    created_at: string;
};

useEchoNotification<InvoicePaidNotification>(
    `App.Models.User.${userId}`,
    (notification) => {
        console.log(notification.invoice_id);
        console.log(notification.created_at);
        console.log(notification.type);
    },
    'App.Notifications.InvoicePaid',
);
```

<a name="customizing-the-notification-channel"></a>
#### Personalizar el canal de notificación

Si quieres personalizar en qué canal se difunden las notificaciones por difusión de una entidad, puedes definir un método `receivesBroadcastNotificationsOn` en la entidad notificable:

```php
<?php

namespace App\Models;

use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Los canales en los que el usuario recibe difusiones de notificaciones
     */
    public function receivesBroadcastNotificationsOn(): string
    {
        return 'users.'.$this->id;
    }
}
```

<a name="sms-notifications"></a>
## Notificaciones SMS

<a name="sms-prerequisites"></a>
### Requisitos previos

El envío de notificaciones SMS en Laravel funciona gracias a [Vonage](https://www.vonage.com/) (antes conocido como Nexmo). Antes de poder enviar notificaciones a través de Vonage, debes instalar los paquetes `laravel/vonage-notification-channel` y `guzzlehttp/guzzle`:

```shell
composer require laravel/vonage-notification-channel guzzlehttp/guzzle
```

El paquete incluye un [archivo de configuración](https://github.com/laravel/vonage-notification-channel/blob/3.x/config/vonage.php). Sin embargo, no es necesario que exportes este archivo de configuración a tu propia aplicación. Simplemente puedes usar las variables de entorno `VONAGE_KEY` y `VONAGE_SECRET` para definir tus claves pública y secreta de Vonage.

Después de definir tus claves, debes establecer una variable de entorno `VONAGE_SMS_FROM` que defina el número de teléfono desde el que deben enviarse tus mensajes SMS de forma predeterminada. Puedes generar este número de teléfono dentro del panel de control de Vonage:

```ini
VONAGE_SMS_FROM=15556666666
```

<a name="formatting-sms-notifications"></a>
### Formatear notificaciones SMS

Si una notificación admite ser enviada como un SMS, debes definir un método `toVonage` en la clase de notificación. Este método recibirá una entidad `$notifiable` y debe devolver una instancia de `Illuminate\Notifications\Messages\VonageMessage`:

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->content('Your SMS message content');
}
```

<a name="unicode-content"></a>
#### Contenido Unicode

Si tu mensaje SMS contendrá caracteres unicode, debes llamar al método `unicode` al construir la instancia de `VonageMessage`:

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->content('Your unicode message')
        ->unicode();
}
```

<a name="customizing-the-from-number"></a>
### Personalizar el número "From"

Si quieres enviar algunas notificaciones desde un número de teléfono diferente al especificado por tu variable de entorno `VONAGE_SMS_FROM`, puedes llamar al método `from` en una instancia de `VonageMessage`:

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->content('Your SMS message content')
        ->from('15554443333');
}
```

<a name="adding-a-client-reference"></a>
### Agregar una referencia de cliente

Si quieres llevar un registro de los costos por usuario, equipo o cliente, puedes agregar una "referencia de cliente" a la notificación. Vonage te permitirá generar informes usando esta referencia de cliente para que puedas entender mejor el uso de SMS de un cliente concreto. La referencia de cliente puede ser cualquier cadena de hasta 40 caracteres:

```php
use Illuminate\Notifications\Messages\VonageMessage;

/**
 * Get the Vonage / SMS representation of the notification.
 */
public function toVonage(object $notifiable): VonageMessage
{
    return (new VonageMessage)
        ->clientReference((string) $notifiable->id)
        ->content('Your SMS message content');
}
```

<a name="routing-sms-notifications"></a>
### Enrutamiento de notificaciones SMS

Para dirigir las notificaciones de Vonage al número de teléfono correcto, define un método `routeNotificationForVonage` en tu entidad notificable:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Enrutar las notificaciones para el canal de Vonage
     */
    public function routeNotificationForVonage(Notification $notification): string
    {
        return $this->phone_number;
    }
}
```

<a name="slack-notifications"></a>
## Notificaciones de Slack

<a name="slack-prerequisites"></a>
### Requisitos previos

Antes de enviar notificaciones de Slack, debes instalar el canal de notificación de Slack a través de Composer:

```shell
composer require laravel/slack-notification-channel
```

Además, debes crear una [aplicación de Slack](https://api.slack.com/apps?new_app=1) para tu espacio de trabajo de Slack.

Si solo necesitas enviar notificaciones al mismo espacio de trabajo de Slack en el que se creó la aplicación, debes asegurarte de que tu aplicación tenga los alcances `chat:write`, `chat:write.public` y `chat:write.customize`. Estos alcances se pueden agregar desde la pestaña de gestión de la aplicación "OAuth & Permissions" dentro de Slack.

A continuación, copia el "Bot User OAuth Token" de la aplicación y colócalo dentro de un array de configuración `slack` en el archivo de configuración `services.php` de tu aplicación. Este token se puede encontrar en la pestaña "OAuth & Permissions" dentro de Slack:

```php
'slack' => [
    'notifications' => [
        'bot_user_oauth_token' => env('SLACK_BOT_USER_OAUTH_TOKEN'),
        'channel' => env('SLACK_BOT_USER_DEFAULT_CHANNEL'),
    ],
],
```

<a name="slack-app-distribution"></a>
#### Distribución de la aplicación

Si tu aplicación enviará notificaciones a espacios de trabajo externos de Slack propiedad de los usuarios de tu aplicación, deberás "distribuir" tu aplicación a través de Slack. La distribución de aplicaciones se puede gestionar desde la pestaña "Manage Distribution" de tu aplicación dentro de Slack. Una vez que tu aplicación se haya distribuido, puedes usar [Socialite](/docs/{{version}}/socialite) para [obtener tokens de bot de Slack](/docs/{{version}}/socialite#slack-bot-scopes) en nombre de los usuarios de tu aplicación.

<a name="formatting-slack-notifications"></a>
### Formatear notificaciones de Slack

Si una notificación admite ser enviada como un mensaje de Slack, debes definir un método `toSlack` en la clase de notificación. Este método recibirá una entidad `$notifiable` y debe devolver una instancia de `Illuminate\Notifications\Slack\SlackMessage`. Puedes construir notificaciones enriquecidas usando la [API Block Kit de Slack](https://api.slack.com/block-kit). El siguiente ejemplo puede previsualizarse en el [constructor de Block Kit de Slack](https://app.slack.com/block-kit-builder/T01KWS6K23Z#%7B%22blocks%22:%5B%7B%22type%22:%22header%22,%22text%22:%7B%22type%22:%22plain_text%22,%22text%22:%22Invoice%20Paid%22%7D%7D,%7B%22type%22:%22context%22,%22elements%22:%5B%7B%22type%22:%22plain_text%22,%22text%22:%22Customer%20%231234%22%7D%5D%7D,%7B%22type%22:%22section%22,%22text%22:%7B%22type%22:%22plain_text%22,%22text%22:%22An%20invoice%20has%20been%20paid.%22%7D,%22fields%22:%5B%7B%22type%22:%22mrkdwn%22,%22text%22:%22*Invoice%20No:*%5Cn1000%22%7D,%7B%22type%22:%22mrkdwn%22,%22text%22:%22*Invoice%20Recipient:*%5Cntaylor@laravel.com%22%7D%5D%7D,%7B%22type%22:%22divider%22%7D,%7B%22type%22:%22section%22,%22text%22:%7B%22type%22:%22plain_text%22,%22text%22:%22Congratulations!%22%7D%7D%5D%7D):

```php
use Illuminate\Notifications\Slack\BlockKit\Blocks\ContextBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\SectionBlock;
use Illuminate\Notifications\Slack\SlackMessage;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    return (new SlackMessage)
        ->text('One of your invoices has been paid!')
        ->headerBlock('Invoice Paid')
        ->contextBlock(function (ContextBlock $block) {
            $block->text('Customer #1234');
        })
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('An invoice has been paid.');
            $block->field("*Invoice No:*\n1000")->markdown();
            $block->field("*Invoice Recipient:*\ntaylor@laravel.com")->markdown();
        })
        ->dividerBlock()
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('Congratulations!');
        });
}
```

<a name="using-slacks-block-kit-builder-template"></a>
#### Uso de la plantilla Block Kit Builder de Slack

En lugar de usar los métodos fluidos de construcción de mensajes para construir tu mensaje Block Kit, puedes proporcionar el payload JSON sin formato generado por el Block Kit Builder de Slack al método `usingBlockKitTemplate`:

```php
use Illuminate\Notifications\Slack\SlackMessage;
use Illuminate\Support\Str;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    $template = <<<JSON
        {
          "blocks": [
            {
              "type": "header",
              "text": {
                "type": "plain_text",
                "text": "Team Announcement"
              }
            },
            {
              "type": "section",
              "text": {
                "type": "plain_text",
                "text": "We are hiring!"
              }
            }
          ]
        }
    JSON;

    return (new SlackMessage)
        ->usingBlockKitTemplate($template);
}
```

<a name="slack-interactivity"></a>
### Interactividad de Slack

El sistema de notificaciones Block Kit de Slack proporciona funciones potentes para [gestionar la interacción del usuario](https://api.slack.com/interactivity/handling). Para utilizar estas funciones, tu aplicación de Slack debe tener "Interactivity" habilitado y una "Request URL" configurada que apunte a una URL servida por tu aplicación. Estos ajustes se pueden gestionar desde la pestaña de gestión de la aplicación "Interactivity & Shortcuts" dentro de Slack.

En el siguiente ejemplo, que utiliza el método `actionsBlock`, Slack enviará una solicitud `POST` a tu "Request URL" con un payload que contiene el usuario de Slack que hizo clic en el botón, el ID del botón en el que se hizo clic y mucho más. Tu aplicación puede entonces determinar la acción a realizar basándose en el payload. También debes [verificar que la solicitud](https://api.slack.com/authentication/verifying-requests-from-slack) fue realizada por Slack:

```php
use Illuminate\Notifications\Slack\BlockKit\Blocks\ActionsBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\ContextBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\SectionBlock;
use Illuminate\Notifications\Slack\SlackMessage;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    return (new SlackMessage)
        ->text('One of your invoices has been paid!')
        ->headerBlock('Invoice Paid')
        ->contextBlock(function (ContextBlock $block) {
            $block->text('Customer #1234');
        })
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('An invoice has been paid.');
        })
        ->actionsBlock(function (ActionsBlock $block) {
             // El ID tiene como valor predeterminado "button_acknowledge_invoice"
            $block->button('Acknowledge Invoice')->primary();

            // Configurar manualmente el ID
            $block->button('Deny')->danger()->id('deny_invoice');
        });
}
```

<a name="slack-confirmation-modals"></a>
#### Modales de confirmación

Si quieres que los usuarios tengan que confirmar una acción antes de que se realice, puedes invocar el método `confirm` al definir tu botón. El método `confirm` acepta un mensaje y un closure que recibe una instancia de `ConfirmObject`:

```php
use Illuminate\Notifications\Slack\BlockKit\Blocks\ActionsBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\ContextBlock;
use Illuminate\Notifications\Slack\BlockKit\Blocks\SectionBlock;
use Illuminate\Notifications\Slack\BlockKit\Composites\ConfirmObject;
use Illuminate\Notifications\Slack\SlackMessage;

/**
 * Get the Slack representation of the notification.
 */
public function toSlack(object $notifiable): SlackMessage
{
    return (new SlackMessage)
        ->text('One of your invoices has been paid!')
        ->headerBlock('Invoice Paid')
        ->contextBlock(function (ContextBlock $block) {
            $block->text('Customer #1234');
        })
        ->sectionBlock(function (SectionBlock $block) {
            $block->text('An invoice has been paid.');
        })
        ->actionsBlock(function (ActionsBlock $block) {
            $block->button('Acknowledge Invoice')
                ->primary()
                ->confirm(
                    'Acknowledge the payment and send a thank you email?',
                    function (ConfirmObject $dialog) {
                        $dialog->confirm('Yes');
                        $dialog->deny('No');
                    }
                );
        });
}
```

<a name="inspecting-slack-blocks"></a>
#### Inspeccionar bloques de Slack

Si quieres inspeccionar rápidamente los bloques que has estado construyendo, puedes invocar el método `dd` en la instancia de `SlackMessage`. El método `dd` generará y volcará una URL al [Block Kit Builder de Slack](https://app.slack.com/block-kit-builder/), que muestra una vista previa del payload y la notificación en tu navegador. Puedes pasar `true` al método `dd` para volcar el payload sin formato:

```php
return (new SlackMessage)
    ->text('One of your invoices has been paid!')
    ->headerBlock('Invoice Paid')
    ->dd();
```

<a name="routing-slack-notifications"></a>
### Enrutamiento de notificaciones de Slack

Para dirigir las notificaciones de Slack al equipo y canal de Slack adecuados, define un método `routeNotificationForSlack` en tu modelo notificable. Este método puede devolver uno de tres valores:

- `null` - que deja el enrutamiento en manos del canal configurado en la propia notificación. Puedes usar el método `to` al construir tu `SlackMessage` para configurar el canal dentro de la notificación.
- Una cadena que especifica el canal de Slack al que enviar la notificación, p. ej., `#support-channel`.
- Una instancia de `SlackRoute`, que te permite especificar un token de OAuth y un nombre de canal, p. ej., `SlackRoute::make($this->slack_channel, $this->slack_token)`. Este método debe usarse para enviar notificaciones a espacios de trabajo externos.

Por ejemplo, devolver `#support-channel` desde el método `routeNotificationForSlack` enviará la notificación al canal `#support-channel` en el espacio de trabajo asociado con el Bot User OAuth token ubicado en el archivo de configuración `services.php` de tu aplicación:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Enrutar las notificaciones para el canal de Slack
     */
    public function routeNotificationForSlack(Notification $notification): mixed
    {
        return '#support-channel';
    }
}
```

<a name="notifying-external-slack-workspaces"></a>
### Notificar espacios de trabajo externos de Slack

> [!NOTE]
> Antes de enviar notificaciones a espacios de trabajo externos de Slack, tu aplicación de Slack debe estar [distribuida](#slack-app-distribution).

Por supuesto, a menudo querrás enviar notificaciones a los espacios de trabajo de Slack propiedad de los usuarios de tu aplicación. Para hacerlo, primero necesitarás obtener un token OAuth de Slack para el usuario. Afortunadamente, [Laravel Socialite](/docs/{{version}}/socialite) incluye un controlador de Slack que te permitirá autenticar fácilmente a los usuarios de tu aplicación con Slack y [obtener un token de bot](/docs/{{version}}/socialite#slack-bot-scopes).

Una vez que hayas obtenido el token de bot y lo hayas almacenado en la base de datos de tu aplicación, puedes utilizar el método `SlackRoute::make` para enrutar una notificación al espacio de trabajo del usuario. Además, es probable que tu aplicación necesite ofrecer al usuario la oportunidad de especificar a qué canal deben enviarse las notificaciones:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Notifications\Notification;
use Illuminate\Notifications\Slack\SlackRoute;

class User extends Authenticatable
{
    use Notifiable;

    /**
     * Route notifications for the Slack channel.
     */
    public function routeNotificationForSlack(Notification $notification): mixed
    {
        return SlackRoute::make($this->slack_channel, $this->slack_token);
    }
}
```

<a name="localizing-notifications"></a>
## Localización de notificaciones

Laravel te permite enviar notificaciones en una configuración regional distinta de la actual de la solicitud HTTP, e incluso recordará esta configuración regional si la notificación se pone en cola.

Para lograrlo, la clase `Illuminate\Notifications\Notification` ofrece un método `locale` para establecer la configuración regional deseada. La aplicación cambiará a esta configuración regional cuando se evalúe la notificación y luego volverá a la configuración regional anterior cuando finalice la evaluación:

```php
$user->notify((new InvoicePaid($invoice))->locale('es'));
```

También puedes establecer la configuración regional de varias entidades notificables mediante la fachada `Notification`:

```php
Notification::locale('es')->send(
    $users, new InvoicePaid($invoice)
);
```

<a name="user-preferred-locales"></a>
#### Configuraciones regionales preferidas del usuario

A veces, las aplicaciones almacenan la configuración regional preferida de cada usuario. Implementando el contrato `HasLocalePreference` en tu modelo notificable, puedes indicar a Laravel que use esta configuración regional almacenada al enviar una notificación:

```php
use Illuminate\Contracts\Translation\HasLocalePreference;

class User extends Model implements HasLocalePreference
{
    /**
     * Get the user's preferred locale.
     */
    public function preferredLocale(): string
    {
        return $this->locale;
    }
}
```

Una vez que hayas implementado la interfaz, Laravel utilizará automáticamente la configuración regional preferida al enviar notificaciones y mailables al modelo. Por lo tanto, no es necesario llamar al método `locale` cuando se usa esta interfaz:

```php
$user->notify(new InvoicePaid($invoice));
```

<a name="testing"></a>
## Pruebas

Puedes usar el método `fake` de la fachada `Notification` para evitar que se envíen notificaciones. Normalmente, enviar notificaciones no está relacionado con el código que realmente estás probando. Lo más probable es que sea suficiente simplemente afirmar que se instruyó a Laravel para que enviara una notificación dada.

Después de llamar al método `fake` de la fachada `Notification`, puedes afirmar que se instruyó el envío de notificaciones a usuarios e incluso inspeccionar los datos que recibieron las notificaciones:

```php tab=Pest
<?php

use App\Notifications\OrderShipped;
use Illuminate\Support\Facades\Notification;

test('orders can be shipped', function () {
    Notification::fake();

    // Realizar el envío del pedido

    // Afirmar que no se enviaron notificaciones
    Notification::assertNothingSent();

    // Assert a notification was sent to the given users...
    Notification::assertSentTo(
        [$user], OrderShipped::class
    );

    // Assert a notification was not sent...
    Notification::assertNotSentTo(
        [$user], AnotherNotification::class
    );

    // Assert a notification was sent twice...
    Notification::assertSentTimes(WeeklyReminder::class, 2);

    // Assert that a notification was sent to a user exactly once...
    Notification::assertSentToOnce($user, OrderShipped::class);

    // Assert that a given number of notifications were sent...
    Notification::assertCount(3);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Notifications\OrderShipped;
use Illuminate\Support\Facades\Notification;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_orders_can_be_shipped(): void
    {
        Notification::fake();

        // Realizar el envío del pedido

        // Afirmar que no se enviaron notificaciones
        Notification::assertNothingSent();

        // Assert a notification was sent to the given users...
        Notification::assertSentTo(
            [$user], OrderShipped::class
        );

        // Assert a notification was not sent...
        Notification::assertNotSentTo(
            [$user], AnotherNotification::class
        );

        // Assert a notification was sent twice...
        Notification::assertSentTimes(WeeklyReminder::class, 2);

        // Assert that a notification was sent to a user exactly once...
        Notification::assertSentToOnce($user, OrderShipped::class);

        // Assert that a given number of notifications were sent...
        Notification::assertCount(3);
    }
}
```

Puedes pasar un closure a los métodos `assertSentTo` o `assertNotSentTo` para afirmar que se envió una notificación que supera una determinada "prueba de veracidad". Si se envió al menos una notificación que supera la prueba de veracidad dada, la afirmación tendrá éxito:

```php
Notification::assertSentTo(
    $user,
    function (OrderShipped $notification, array $channels) use ($order) {
        return $notification->order->id === $order->id;
    }
);
```

Como alternativa, puedes pasar un array de valores de propiedad esperados como tercer argumento a `assertSentTo` o `assertNotSentTo`:

```php
Notification::assertSentTo($user, OrderShipped::class, ['order' => $order]);
```

Todas las propiedades especificadas deben coincidir. Los valores se comparan usando igualdad estricta, mientras que los modelos de Eloquent se comparan usando su método `is`. También puedes pasar un array de valores de propiedad esperados como segundo argumento a `assertSentOnDemand`.

<a name="testing-on-demand-notifications"></a>
#### Notificaciones bajo demanda

Si el código que estás probando envía [notificaciones bajo demanda](#on-demand-notifications), puedes comprobar que la notificación bajo demanda se envió mediante el método `assertSentOnDemand`:

```php
Notification::assertSentOnDemand(OrderShipped::class);
Notification::assertSentOnDemandOnce(OrderShipped::class);
```

Si pasas un closure como segundo argumento al método `assertSentOnDemand`, puedes determinar si una notificación bajo demanda se envió a la dirección de "ruta" correcta:

```php
Notification::assertSentOnDemand(
    OrderShipped::class,
    function (OrderShipped $notification, array $channels, object $notifiable) use ($user) {
        return $notifiable->routes['mail'] === $user->email;
    }
);
```

<a name="notification-events"></a>
## Eventos de notificación

<a name="notification-sending-event"></a>
#### Evento de envío de notificación

Cuando se está enviando una notificación, el sistema de notificaciones envía el evento `Illuminate\Notifications\Events\NotificationSending`. Esto contiene la entidad "notificable" y la propia instancia de notificación. Puedes crear [escuchadores de eventos](/docs/{{version}}/events) para este evento dentro de tu aplicación:

```php
use Illuminate\Notifications\Events\NotificationSending;

class CheckNotificationStatus
{
    /**
     * Handle the event.
     */
    public function handle(NotificationSending $event): void
    {
        // ...
    }
}
```

La notificación no se enviará si un listener de eventos para el evento `NotificationSending` devuelve `false` desde su método `handle`:

```php
/**
 * Handle the event.
 */
public function handle(NotificationSending $event): bool
{
    return false;
}
```

Dentro de un listener de eventos, puedes acceder a las propiedades `notifiable`, `notification` y `channel` en el evento para obtener más información sobre el destinatario de la notificación o sobre la propia notificación:

```php
/**
 * Handle the event.
 */
public function handle(NotificationSending $event): void
{
    // $event->channel
    // $event->notifiable
    // $event->notification
}
```

<a name="notification-sent-event"></a>
#### Evento de notificación enviada

Cuando se envía una notificación, el sistema de notificaciones envía el [evento](/docs/{{version}}/events) `Illuminate\Notifications\Events\NotificationSent`. Esto contiene la entidad "notificable" y la propia instancia de notificación. Puedes crear [listeners de eventos](/docs/{{version}}/events) para este evento dentro de tu aplicación:

```php
use Illuminate\Notifications\Events\NotificationSent;

class LogNotification
{
    /**
     * Handle the event.
     */
    public function handle(NotificationSent $event): void
    {
        // ...
    }
}
```

Dentro de un listener de eventos, puedes acceder a las propiedades `notifiable`, `notification`, `channel` y `response` en el evento para obtener más información sobre el destinatario de la notificación o sobre la propia notificación:

```php
/**
 * Handle the event.
 */
public function handle(NotificationSent $event): void
{
    // $event->channel
    // $event->notifiable
    // $event->notification
    // $event->response
}
```

<a name="custom-channels"></a>
## Canales personalizados

Laravel incluye algunos canales de notificación, pero es posible que quieras escribir tus propios controladores para entregar notificaciones a través de otros canales. Laravel lo hace simple. Para empezar, define una clase que contenga un método `send`. El método debe recibir dos argumentos: un `$notifiable` y una `$notification`.

Dentro del método `send`, puedes llamar a métodos de la notificación para recuperar un objeto de mensaje que tu canal entienda y luego enviar la notificación a la instancia `$notifiable` como desees:

```php
<?php

namespace App\Notifications;

use Illuminate\Notifications\Notification;

class VoiceChannel
{
    /**
     * Enviar la notificación dada
     */
    public function send(object $notifiable, Notification $notification): void
    {
        $message = $notification->toVoice($notifiable);

        // Send notification to the $notifiable instance...
    }
}
```

Una vez definida tu clase de canal de notificación, puedes devolver el nombre de clase desde el método `via` de cualquiera de tus notificaciones. En este ejemplo, el método `toVoice` de tu notificación puede devolver cualquier objeto que elijas para representar los mensajes de voz. Por ejemplo, podrías definir tu propia clase `VoiceMessage` para representar estos mensajes:

```php
<?php

namespace App\Notifications;

use App\Notifications\Messages\VoiceMessage;
use App\Notifications\VoiceChannel;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Notifications\Notification;

class InvoicePaid extends Notification
{
    use Queueable;

    /**
     * Obtener los canales de notificación
     */
    public function via(object $notifiable): string
    {
        return VoiceChannel::class;
    }

    /**
     * Obtener la representación de voz de la notificación
     */
    public function toVoice(object $notifiable): VoiceMessage
    {
        // ...
    }
}
```
