# Correo

- [Introducción](#introduction)
    - [Configuración](#configuration)
    - [Requisitos previos de controlador / transporte](#driver-prerequisites)
    - [Configuración de failover](#failover-configuration)
    - [Configuración round robin](#round-robin-configuration)
- [Generar mailables](#generating-mailables)
- [Escribir mailables](#writing-mailables)
    - [Configurar el remitente](#configuring-the-sender)
    - [Configurar la vista](#configuring-the-view)
    - [Datos de la vista](#view-data)
    - [Adjuntos](#attachments)
    - [Adjuntos en línea](#inline-attachments)
    - [Objetos adjuntables](#attachable-objects)
    - [Encabezados](#headers)
    - [Etiquetas y metadatos](#tags-and-metadata)
    - [Personalizar el mensaje de Symfony](#customizing-the-symfony-message)
- [Mailables Markdown](#markdown-mailables)
    - [Generar mailables Markdown](#generating-markdown-mailables)
    - [Escribir mensajes Markdown](#writing-markdown-messages)
    - [Personalizar los componentes](#customizing-the-components)
- [Enviar correo](#sending-mail)
    - [Poner correo en cola](#queueing-mail)
- [Renderizar mailables](#rendering-mailables)
    - [Obtener una vista previa de mailables en el navegador](#previewing-mailables-in-the-browser)
- [Localizar mailables](#localizing-mailables)
- [Pruebas](#testing-mailables)
    - [Probar el contenido del mailable](#testing-mailable-content)
    - [Probar el envío del mailable](#testing-mailable-sending)
- [Correo y desarrollo local](#mail-and-local-development)
- [Eventos](#events)
- [Transportes personalizados](#custom-transports)
    - [Transportes de Symfony adicionales](#additional-symfony-transports)

<a name="introduction"></a>
## Introducción

Enviar correo electrónico no tiene por qué ser complicado. Laravel ofrece una API de correo electrónico limpia y sencilla impulsada por el popular componente [Symfony Mailer](https://symfony.com/doc/current/mailer.html). Laravel y Symfony Mailer ofrecen controladores para enviar correo electrónico mediante SMTP, Cloudflare, Mailgun, Postmark, Resend, Amazon SES y `sendmail`, lo que te permite comenzar rápidamente a enviar correo a través de un servicio local o basado en la nube de tu elección.

<a name="configuration"></a>
### Configuración

Los servicios de correo electrónico de Laravel pueden configurarse mediante el archivo de configuración `config/mail.php` de tu aplicación. Cada mailer configurado dentro de este archivo puede tener su propia configuración única e incluso su propio "transporte" único, lo que permite a tu aplicación usar diferentes servicios de correo electrónico para enviar determinados mensajes de correo electrónico. Por ejemplo, tu aplicación podría usar Postmark para enviar correos electrónicos transaccionales mientras usa Amazon SES para enviar correos electrónicos masivos.

Dentro de tu archivo de configuración `mail`, encontrarás un array de configuración `mailers`. Este array contiene una entrada de configuración de ejemplo para cada uno de los principales controladores de correo / transportes admitidos por Laravel, mientras que el valor de configuración `default` determina qué mailer se usará de forma predeterminada cuando tu aplicación necesite enviar un mensaje de correo electrónico.

<a name="driver-prerequisites"></a>
### Requisitos previos de controlador / transporte

Los controladores basados en API, como Mailgun, Postmark y Resend, suelen ser más sencillos y rápidos que enviar correo mediante servidores SMTP. Siempre que sea posible, recomendamos que uses uno de estos controladores.

<a name="cloudflare-driver"></a>
#### Controlador de Cloudflare

Para usar el controlador de Cloudflare, instala el cliente HTTP de Symfony mediante Composer:

```shell
composer require symfony/http-client
```

A continuación, deberás hacer dos cambios en el archivo de configuración `config/mail.php` de tu aplicación. Primero, establece tu mailer predeterminado en `cloudflare`:

```php
'default' => env('MAIL_MAILER', 'cloudflare'),
```

En segundo lugar, agrega el siguiente array de configuración a tu array de `mailers`:

```php
'cloudflare' => [
    'transport' => 'cloudflare',
],
```

Después de configurar el mailer predeterminado de tu aplicación, agrega las siguientes opciones a tu archivo de configuración `config/services.php`:

```php
'cloudflare' => [
    'account_id' => env('CLOUDFLARE_ACCOUNT_ID'),
    'key' => env('CLOUDFLARE_KEY'),
],
```

<a name="mailgun-driver"></a>
#### Controlador de Mailgun

Para usar el controlador de Mailgun, instala el transporte Mailgun Mailer de Symfony mediante Composer:

```shell
composer require symfony/mailgun-mailer symfony/http-client
```

A continuación, deberás hacer dos cambios en el archivo de configuración `config/mail.php` de tu aplicación. Primero, establece tu mailer predeterminado en `mailgun`:

```php
'default' => env('MAIL_MAILER', 'mailgun'),
```

En segundo lugar, agrega el siguiente array de configuración a tu array de `mailers`:

```php
'mailgun' => [
    'transport' => 'mailgun',
    // 'client' => [
    //     'timeout' => 5,
    // ],
],
```

Después de configurar el mailer predeterminado de tu aplicación, agrega las siguientes opciones a tu archivo de configuración `config/services.php`:

```php
'mailgun' => [
    'domain' => env('MAILGUN_DOMAIN'),
    'secret' => env('MAILGUN_SECRET'),
    'endpoint' => env('MAILGUN_ENDPOINT', 'api.mailgun.net'),
    'scheme' => 'https',
],
```

Si no estás usando la [región de Mailgun](https://documentation.mailgun.com/docs/mailgun/api-reference/api-overview#mailgun-regions) de Estados Unidos, puedes definir el endpoint de tu región en el archivo de configuración `services`:

```php
'mailgun' => [
    'domain' => env('MAILGUN_DOMAIN'),
    'secret' => env('MAILGUN_SECRET'),
    'endpoint' => env('MAILGUN_ENDPOINT', 'api.eu.mailgun.net'),
    'scheme' => 'https',
],
```

<a name="postmark-driver"></a>
#### Controlador de Postmark

Para usar el controlador de [Postmark](https://postmarkapp.com/), instala el transporte Postmark Mailer de Symfony mediante Composer:

```shell
composer require symfony/postmark-mailer symfony/http-client
```

A continuación, establece la opción `default` en el archivo de configuración `config/mail.php` de tu aplicación en `postmark`. Después de configurar el mailer predeterminado de tu aplicación, asegúrate de que tu archivo de configuración `config/services.php` contenga las siguientes opciones:

```php
'postmark' => [
    'key' => env('POSTMARK_API_KEY'),
],
```

Si deseas especificar el flujo de mensajes de Postmark que debe usar un mailer determinado, puedes agregar la opción de configuración `message_stream_id` al array de configuración del mailer. Este array de configuración se encuentra en el archivo de configuración `config/mail.php` de tu aplicación:

```php
'postmark' => [
    'transport' => 'postmark',
    'message_stream_id' => env('POSTMARK_MESSAGE_STREAM_ID'),
    // 'client' => [
    //     'timeout' => 5,
    // ],
],
```

De esta manera también podrás configurar múltiples mailers de Postmark con diferentes flujos de mensajes.

<a name="resend-driver"></a>
#### Controlador de Resend

Para usar el controlador de [Resend](https://resend.com/), instala el SDK de PHP de Resend mediante Composer:

```shell
composer require resend/resend-php
```

A continuación, establece la opción `default` en el archivo de configuración `config/mail.php` de tu aplicación en `resend`. Después de configurar el mailer predeterminado de tu aplicación, asegúrate de que tu archivo de configuración `config/services.php` contenga las siguientes opciones:

```php
'resend' => [
    'key' => env('RESEND_API_KEY'),
],
```

<a name="ses-driver"></a>
#### Controlador de SES

Para usar el controlador de Amazon SES, primero debes instalar el SDK de AWS para PHP de Amazon. Puedes instalar esta biblioteca mediante el gestor de paquetes Composer:

```shell
composer require aws/aws-sdk-php
```

A continuación, establece la opción `default` en tu archivo de configuración `config/mail.php` en `ses` y verifica que tu archivo de configuración `config/services.php` contenga las siguientes opciones:

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
],
```

Para utilizar las [credenciales temporales](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html) de AWS mediante un token de sesión, puedes agregar una clave `token` a la configuración de SES de tu aplicación:

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'token' => env('AWS_SESSION_TOKEN'),
],
```

Para interactuar con las [funciones de gestión de suscripciones](https://docs.aws.amazon.com/ses/latest/dg/sending-email-subscription-management.html) de SES, puedes devolver el encabezado `X-Ses-List-Management-Options` en el array devuelto por el método [headers](#headers) de un mensaje de correo:

```php
/**
 * Get the message headers.
 */
public function headers(): Headers
{
    return new Headers(
        text: [
            'X-Ses-List-Management-Options' => 'contactListName=MyContactList;topicName=MyTopic',
        ],
    );
}
```

Para enviar un correo electrónico a través de un [tenant](https://docs.aws.amazon.com/ses/latest/dg/tenants.html) de SES, puedes devolver el encabezado `X-Ses-Tenant-Name` desde el método `headers`. Laravel pasará el valor del encabezado como la opción `TenantName` a SES al enviar el mensaje:

```php
public function headers(): Headers
{
    return new Headers(
        text: [
            'X-Ses-Tenant-Name' => 'tenant-id',
        ],
    );
}
```

Si deseas definir [opciones adicionales](https://docs.aws.amazon.com/aws-sdk-php/v3/api/api-sesv2-2019-09-27.html#sendemail) que Laravel debe pasar al método `SendEmail` del SDK de AWS al enviar un correo electrónico, puedes definir un array `options` dentro de tu configuración `ses`:

```php
'ses' => [
    'key' => env('AWS_ACCESS_KEY_ID'),
    'secret' => env('AWS_SECRET_ACCESS_KEY'),
    'region' => env('AWS_DEFAULT_REGION', 'us-east-1'),
    'options' => [
        'ConfigurationSetName' => 'MyConfigurationSet',
        'EmailTags' => [
            ['Name' => 'foo', 'Value' => 'bar'],
        ],
    ],
],
```

<a name="failover-configuration"></a>
### Configuración de failover

A veces, un servicio externo que hayas configurado para enviar el correo de tu aplicación puede estar caído. En estos casos, puede ser útil definir una o más configuraciones de entrega de correo de respaldo que se usarán en caso de que tu controlador de entrega principal esté caído.

Para lograr esto, debes definir un mailer dentro del archivo de configuración `mail` de tu aplicación que use el transporte `failover`. El array de configuración del mailer `failover` de tu aplicación debe contener un array de `mailers` que haga referencia al orden en que deben elegirse los mailers configurados para la entrega:

```php
'mailers' => [
    'failover' => [
        'transport' => 'failover',
        'mailers' => [
            'postmark',
            'mailgun',
            'sendmail',
        ],
        'retry_after' => 60,
    ],

    // ...
],
```

Una vez que hayas configurado un mailer que usa el transporte `failover`, deberás establecer el mailer de failover como tu mailer predeterminado en el archivo `.env` de tu aplicación para aprovechar la funcionalidad de failover:

```ini
MAIL_MAILER=failover
```

<a name="round-robin-configuration"></a>
### Configuración round robin

El transporte `roundrobin` te permite distribuir tu carga de trabajo de correo entre múltiples mailers. Para comenzar, define un mailer dentro del archivo de configuración `mail` de tu aplicación que use el transporte `roundrobin`. El array de configuración del mailer `roundrobin` de tu aplicación debe contener un array de `mailers` que haga referencia a qué mailers configurados deben usarse para la entrega:

```php
'mailers' => [
    'roundrobin' => [
        'transport' => 'roundrobin',
        'mailers' => [
            'ses',
            'postmark',
        ],
        'retry_after' => 60,
    ],

    // ...
],
```

Una vez que hayas definido tu mailer round robin, debes establecer este mailer como el mailer predeterminado usado por tu aplicación especificando su nombre como valor de la clave de configuración `default` dentro del archivo de configuración `mail` de tu aplicación:

```php
'default' => env('MAIL_MAILER', 'roundrobin'),
```

El transporte round robin selecciona un mailer aleatorio de la lista de mailers configurados y luego cambia al siguiente mailer disponible para cada correo electrónico posterior. A diferencia del transporte `failover`, que ayuda a lograr una *[alta disponibilidad](https://en.wikipedia.org/wiki/High_availability)*, el transporte `roundrobin` proporciona *[equilibrio de carga](https://en.wikipedia.org/wiki/Load_balancing_(computing))*.

<a name="generating-mailables"></a>
## Generar mailables

Al crear aplicaciones de Laravel, cada tipo de correo electrónico enviado por tu aplicación está representado por una clase "mailable". Estas clases se almacenan en el directorio `app/Mail`. No te preocupes si no ves este directorio en tu aplicación, ya que se generará para ti cuando crees tu primera clase mailable usando el comando de Artisan `make:mail`:

```shell
php artisan make:mail OrderShipped
```

<a name="writing-mailables"></a>
## Escribir mailables

Una vez que hayas generado una clase mailable, ábrela para que podamos explorar su contenido. La configuración de la clase mailable se realiza en varios métodos, incluidos los métodos `envelope`, `content` y `attachments`.

El método `envelope` devuelve un objeto `Illuminate\Mail\Mailables\Envelope` que define el asunto y, en ocasiones, los destinatarios del mensaje. El método `content` devuelve un objeto `Illuminate\Mail\Mailables\Content` que define la [plantilla Blade](/docs/{{version}}/blade) que se usará para generar el contenido del mensaje.

<a name="configuring-the-sender"></a>
### Configurar el remitente

<a name="using-the-envelope"></a>
#### Usar el Envelope

Primero, exploremos cómo configurar el remitente del correo electrónico. O, en otras palabras, quién es el "from" del correo electrónico. Hay dos maneras de configurar el remitente. Primero, puedes especificar la dirección "from" en el envelope de tu mensaje:

```php
use Illuminate\Mail\Mailables\Address;
use Illuminate\Mail\Mailables\Envelope;

/**
 * Get the message envelope.
 */
public function envelope(): Envelope
{
    return new Envelope(
        from: new Address('jeffrey@example.com', 'Jeffrey Way'),
        subject: 'Order Shipped',
    );
}
```

Si lo deseas, también puedes especificar una dirección `replyTo`:

```php
return new Envelope(
    from: new Address('jeffrey@example.com', 'Jeffrey Way'),
    replyTo: [
        new Address('taylor@example.com', 'Taylor Otwell'),
    ],
    subject: 'Order Shipped',
);
```

<a name="using-a-global-from-address"></a>
#### Usar una dirección `from` global

Sin embargo, si tu aplicación usa la misma dirección "from" para todos sus correos electrónicos, puede resultar engorroso agregarla a cada clase mailable que generes. En cambio, puedes especificar una dirección "from" global en tu archivo de configuración `config/mail.php`. Esta dirección se usará si no se especifica ninguna otra dirección "from" dentro de la clase mailable:

```php
'from' => [
    'address' => env('MAIL_FROM_ADDRESS', 'hello@example.com'),
    'name' => env('MAIL_FROM_NAME', 'Example'),
],
```

Además, puedes definir una dirección global "reply_to" dentro de tu archivo de configuración `config/mail.php`:

```php
'reply_to' => [
    'address' => 'example@example.com',
    'name' => 'App Name',
],
```

<a name="configuring-the-view"></a>
### Configurar la vista

Dentro del método `content` de una clase mailable, puedes definir la `view`, es decir, qué plantilla debe usarse al renderizar el contenido del correo electrónico. Como cada correo electrónico suele usar una [plantilla Blade](/docs/{{version}}/blade) para renderizar su contenido, cuando crees el HTML de tu correo electrónico tendrás todo el poder y la comodidad del motor de plantillas Blade:

```php
/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        view: 'mail.orders.shipped',
    );
}
```

> [!NOTE]
> Quizá desees crear un directorio `resources/views/mail` para alojar todas tus plantillas de correo electrónico; sin embargo, eres libre de colocarlas donde desees dentro de tu directorio `resources/views`.

<a name="plain-text-emails"></a>
#### Correos electrónicos de texto plano

Si deseas definir una versión en texto plano de tu correo electrónico, puedes especificar la plantilla de texto plano al crear la definición `Content` del mensaje. Al igual que el parámetro `view`, el parámetro `text` debe ser el nombre de una plantilla que se usará para renderizar el contenido del correo electrónico. Eres libre de definir tanto una versión en HTML como una en texto plano de tu mensaje:

```php
/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        view: 'mail.orders.shipped',
        text: 'mail.orders.shipped-text'
    );
}
```

Por mayor claridad, el parámetro `html` puede usarse como alias del parámetro `view`:

```php
return new Content(
    html: 'mail.orders.shipped',
    text: 'mail.orders.shipped-text'
);
```

<a name="view-data"></a>
### Datos de la vista

<a name="via-public-properties"></a>
#### Mediante propiedades públicas

Normalmente, querrás pasar algunos datos a tu vista que puedas utilizar al renderizar el HTML del correo electrónico. Hay dos maneras de hacer que los datos estén disponibles para tu vista. Primero, cualquier propiedad pública definida en tu clase mailable estará disponible automáticamente para la vista. Así, por ejemplo, puedes pasar datos al constructor de tu clase mailable y establecer esos datos en las propiedades públicas definidas en la clase:

```php
<?php

namespace App\Mail;

use App\Models\Order;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct(
        public Order $order,
    ) {}

    /**
     * Get the message content definition.
     */
    public function content(): Content
    {
        return new Content(
            view: 'mail.orders.shipped',
        );
    }
}
```

Una vez que los datos se hayan establecido en una propiedad pública, estarán disponibles automáticamente en tu vista, por lo que puedes acceder a ellos como accederías a cualquier otro dato en tus plantillas Blade:

```blade
<div>
    Price: {{ $order->price }}
</div>
```

<a name="via-the-with-parameter"></a>
#### Mediante el parámetro `with`:

Si deseas personalizar el formato de los datos de tu correo electrónico antes de enviarlo a la plantilla, puedes pasar manualmente tus datos a la vista mediante el parámetro `with` de la definición `Content`. Normalmente seguirás pasando datos mediante el constructor de la clase mailable; sin embargo, debes establecer estos datos en propiedades `protected` o `private` para que no estén disponibles automáticamente para la plantilla:

```php
<?php

namespace App\Mail;

use App\Models\Order;
use Illuminate\Bus\Queueable;
use Illuminate\Mail\Mailable;
use Illuminate\Mail\Mailables\Content;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct(
        protected Order $order,
    ) {}

    /**
     * Get the message content definition.
     */
    public function content(): Content
    {
        return new Content(
            view: 'mail.orders.shipped',
            with: [
                'orderName' => $this->order->name,
                'orderPrice' => $this->order->price,
            ],
        );
    }
}
```

Una vez que los datos se hayan pasado mediante el parámetro `with`, estarán disponibles automáticamente en tu vista, por lo que puedes acceder a ellos como accederías a cualquier otro dato en tus plantillas Blade:

```blade
<div>
    Price: {{ $orderPrice }}
</div>
```

<a name="attachments"></a>
### Adjuntos

Para agregar adjuntos a un correo electrónico, deberás agregar adjuntos al array devuelto por el método `attachments` del mensaje. Primero, puedes agregar un adjunto proporcionando una ruta de archivo al método `fromPath` proporcionado por la clase `Attachment`:

```php
use Illuminate\Mail\Mailables\Attachment;

/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromPath('/path/to/file'),
    ];
}
```

Al adjuntar archivos a un mensaje, también puedes especificar el nombre para mostrar y / o el tipo MIME del adjunto usando los métodos `as` y `withMime`:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromPath('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="attaching-files-from-disk"></a>
#### Adjuntar archivos desde el disco

Si has almacenado un archivo en uno de tus [discos del sistema de archivos](/docs/{{version}}/filesystem), puedes adjuntarlo al correo electrónico usando el método de adjunto `fromStorage`:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file'),
    ];
}
```

Por supuesto, también puedes especificar el nombre del adjunto y su tipo MIME:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

El método `fromStorageDisk` puede usarse si necesitas especificar un disco de almacenamiento distinto de tu disco predeterminado:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromStorageDisk('s3', '/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="raw-data-attachments"></a>
#### Adjuntos de datos sin formato

El método de adjunto `fromData` puede usarse para adjuntar una cadena sin formato de bytes como adjunto. Por ejemplo, podrías usar este método si has generado un PDF en memoria y quieres adjuntarlo al correo electrónico sin escribirlo en el disco. El método `fromData` acepta una closure que resuelve los bytes de datos sin formato, así como el nombre que debe asignarse al adjunto:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [
        Attachment::fromData(fn () => $this->pdf, 'Report.pdf')
            ->withMime('application/pdf'),
    ];
}
```

<a name="inline-attachments"></a>
### Adjuntos en línea

Incrustar imágenes en línea en tus correos electrónicos suele ser engorroso; sin embargo, Laravel ofrece una manera conveniente de adjuntar imágenes a tus correos electrónicos. Para incrustar una imagen en línea, usa el método `embed` en la variable `$message` dentro de tu plantilla de correo electrónico. Laravel pone automáticamente la variable `$message` a disposición en todas tus plantillas de correo electrónico, por lo que no necesitas preocuparte por pasarla manualmente:

```blade
<body>
    Here is an image:

    <img src="{{ $message->embed($pathToImage) }}">
</body>
```

> [!WARNING]
> La variable `$message` no está disponible en las plantillas de mensaje en texto plano, ya que los mensajes en texto plano no utilizan adjuntos en línea.

<a name="embedding-raw-data-attachments"></a>
#### Incrustar adjuntos de datos sin formato

Si ya tienes una cadena de datos de imagen sin formato que deseas incrustar en una plantilla de correo electrónico, puedes llamar al método `embedData` en la variable `$message`. Al llamar al método `embedData`, deberás proporcionar un nombre de archivo que deba asignarse a la imagen incrustada:

```blade
<body>
    Here is an image from raw data:

    <img src="{{ $message->embedData($data, 'example-image.jpg') }}">
</body>
```

<a name="attachable-objects"></a>
### Objetos adjuntables

Si bien adjuntar archivos a mensajes mediante simples rutas de cadena suele ser suficiente, en muchos casos las entidades adjuntables de tu aplicación están representadas por clases. Por ejemplo, si tu aplicación está adjuntando una foto a un mensaje, tu aplicación también puede tener un modelo `Photo` que representa esa foto. Cuando ese es el caso, ¿no sería conveniente simplemente pasar el modelo `Photo` al método `attach`? Los objetos adjuntables te permiten hacer precisamente eso.

Para comenzar, implementa la interfaz `Illuminate\Contracts\Mail\Attachable` en el objeto que podrá adjuntarse a los mensajes. Esta interfaz establece que tu clase define un método `toMailAttachment` que devuelve una instancia de `Illuminate\Mail\Attachment`:

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Mail\Attachable;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Mail\Attachment;

class Photo extends Model implements Attachable
{
    /**
     * Get the attachable representation of the model.
     */
    public function toMailAttachment(): Attachment
    {
        return Attachment::fromPath('/path/to/file');
    }
}
```

Una vez que hayas definido tu objeto adjuntable, puedes devolver una instancia de ese objeto desde el método `attachments` al construir un mensaje de correo electrónico:

```php
/**
 * Get the attachments for the message.
 *
 * @return array<int, \Illuminate\Mail\Mailables\Attachment>
 */
public function attachments(): array
{
    return [$this->photo];
}
```

Por supuesto, los datos del adjunto pueden almacenarse en un servicio remoto de almacenamiento de archivos como Amazon S3. Así que Laravel también te permite generar instancias de adjunto a partir de datos almacenados en uno de los [discos del sistema de archivos](/docs/{{version}}/filesystem) de tu aplicación:

```php
// Create an attachment from a file on your default disk...
return Attachment::fromStorage($this->path);

// Create an attachment from a file on a specific disk...
return Attachment::fromStorageDisk('backblaze', $this->path);
```

Además, puedes crear instancias de adjunto mediante datos que tengas en memoria. Para lograr esto, proporciona una closure al método `fromData`. La closure debe devolver los datos sin formato que representan el adjunto:

```php
return Attachment::fromData(fn () => $this->content, 'Photo Name');
```

Laravel también ofrece métodos adicionales que puedes usar para personalizar tus adjuntos. Por ejemplo, puedes usar los métodos `as` y `withMime` para personalizar el nombre del archivo y el tipo MIME:

```php
return Attachment::fromPath('/path/to/file')
    ->as('Photo Name')
    ->withMime('image/jpeg');
```

<a name="headers"></a>
### Encabezados

A veces puede que necesites adjuntar encabezados adicionales al mensaje saliente. Por ejemplo, puede que necesites establecer un `Message-Id` personalizado u otros encabezados de texto arbitrarios.

Para lograr esto, define un método `headers` en tu mailable. El método `headers` debe devolver una instancia de `Illuminate\Mail\Mailables\Headers`. Esta clase acepta los parámetros `messageId`, `references` y `text`. Por supuesto, puedes proporcionar solo los parámetros que necesite tu mensaje concreto:

```php
use Illuminate\Mail\Mailables\Headers;

/**
 * Get the message headers.
 */
public function headers(): Headers
{
    return new Headers(
        messageId: 'custom-message-id@example.com',
        references: ['previous-message@example.com'],
        text: [
            'X-Custom-Header' => 'Custom Value',
        ],
    );
}
```

<a name="tags-and-metadata"></a>
### Etiquetas y metadatos

Algunos proveedores de correo electrónico de terceros, como Mailgun y Postmark, admiten "etiquetas" y "metadatos" de mensaje, que pueden usarse para agrupar y rastrear los correos electrónicos enviados por tu aplicación. Puedes agregar etiquetas y metadatos a un mensaje de correo electrónico mediante tu definición `Envelope`:

```php
use Illuminate\Mail\Mailables\Envelope;

/**
 * Get the message envelope.
 *
 * @return \Illuminate\Mail\Mailables\Envelope
 */
public function envelope(): Envelope
{
    return new Envelope(
        subject: 'Order Shipped',
        tags: ['shipment'],
        metadata: [
            'order_id' => $this->order->id,
        ],
    );
}
```

Si tu aplicación está usando el controlador de Mailgun, puedes consultar la documentación de Mailgun para obtener más información sobre las [etiquetas](https://documentation.mailgun.com/docs/mailgun/user-manual/tracking-messages/#tags) y los [metadatos](https://documentation.mailgun.com/docs/mailgun/user-manual/sending-messages/#attaching-metadata-to-messages). Asimismo, también puedes consultar la documentación de Postmark para obtener más información sobre su compatibilidad con las [etiquetas](https://postmarkapp.com/blog/tags-support-for-smtp) y los [metadatos](https://postmarkapp.com/support/article/1125-custom-metadata-faq).

Si tu aplicación está usando Amazon SES para enviar correos electrónicos, debes usar el método `metadata` para adjuntar ["etiquetas" de SES](https://docs.aws.amazon.com/ses/latest/APIReference/API_MessageTag.html) al mensaje.

<a name="customizing-the-symfony-message"></a>
### Personalizar el mensaje de Symfony

Las capacidades de correo de Laravel están impulsadas por Symfony Mailer. Laravel te permite registrar callbacks personalizados que se invocarán con la instancia del mensaje de Symfony antes de enviar el mensaje. Esto te brinda la oportunidad de personalizar profundamente el mensaje antes de enviarlo. Para lograr esto, define un parámetro `using` en tu definición `Envelope`:

```php
use Illuminate\Mail\Mailables\Envelope;
use Symfony\Component\Mime\Email;

/**
 * Get the message envelope.
 */
public function envelope(): Envelope
{
    return new Envelope(
        subject: 'Order Shipped',
        using: [
            function (Email $message) {
                // ...
            },
        ]
    );
}
```

<a name="markdown-mailables"></a>
## Mailables Markdown

Los mensajes mailable Markdown te permiten aprovechar las plantillas y componentes predefinidos de las [notificaciones por correo](/docs/{{version}}/notifications#mail-notifications) en tus mailables. Como los mensajes están escritos en Markdown, Laravel es capaz de renderizar plantillas HTML hermosas y adaptables para los mensajes, al tiempo que genera automáticamente una versión equivalente en texto plano.

<a name="generating-markdown-mailables"></a>
### Generar mailables Markdown

Para generar un mailable con una plantilla Markdown correspondiente, puedes usar la opción `--markdown` del comando de Artisan `make:mail`:

```shell
php artisan make:mail OrderShipped --markdown=mail.orders.shipped
```

Luego, al configurar la definición `Content` del mailable dentro de su método `content`, usa el parámetro `markdown` en lugar del parámetro `view`:

```php
use Illuminate\Mail\Mailables\Content;

/**
 * Get the message content definition.
 */
public function content(): Content
{
    return new Content(
        markdown: 'mail.orders.shipped',
        with: [
            'url' => $this->orderUrl,
        ],
    );
}
```

<a name="writing-markdown-messages"></a>
### Escribir mensajes Markdown

Los mailables Markdown usan una combinación de componentes Blade y sintaxis Markdown que te permiten construir fácilmente mensajes de correo mientras aprovechas los componentes de interfaz de correo predefinidos de Laravel:

```blade
<x-mail::message>
# Order Shipped

Your order has been shipped!

<x-mail::button :url="$url">
View Order
</x-mail::button>

Thanks,<br>
{{ config('app.name') }}
</x-mail::message>
```

> [!NOTE]
> No uses una sangría excesiva al escribir correos Markdown. Según los estándares de Markdown, los analizadores de Markdown renderizarán el contenido sangrado como bloques de código.

> [!WARNING]
> Las sentencias echo `{{ }}` de Blade escapan el HTML pero no el Markdown, por lo que la sintaxis Markdown dentro de los datos suministrados por el usuario, como enlaces e imágenes, se renderizará en el correo electrónico. Para escapar la sintaxis de enlaces e imágenes, invoca `Illuminate\Mail\Markdown::withSecuredEncoding()` en el método `boot` de tu `AppServiceProvider`.

<a name="button-component"></a>
#### Componente de botón

El componente de botón renderiza un enlace de botón centrado. El componente acepta dos argumentos: una `url` y un `color` opcional. Los colores admitidos son `primary`, `success` y `error`. Puedes agregar a un mensaje tantos componentes de botón como desees:

```blade
<x-mail::button :url="$url" color="success">
View Order
</x-mail::button>
```

<a name="panel-component"></a>
#### Componente de panel

El componente de panel renderiza el bloque de texto dado en un panel que tiene un color de fondo ligeramente diferente al del resto del mensaje. Esto te permite llamar la atención sobre un determinado bloque de texto:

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

Puedes exportar todos los componentes de correo Markdown a tu propia aplicación para personalizarlos. Para exportar los componentes, usa el comando de Artisan `vendor:publish` para publicar la etiqueta de recurso `laravel-mail`:

```shell
php artisan vendor:publish --tag=laravel-mail
```

Este comando publicará los componentes de correo Markdown en el directorio `resources/views/vendor/mail`. El directorio `mail` contendrá un directorio `html` y un directorio `text`, cada uno con su respectiva representación de cada componente disponible. Eres libre de personalizar estos componentes como desees.

<a name="customizing-the-css"></a>
#### Personalizar el CSS

Después de exportar los componentes, el directorio `resources/views/vendor/mail/html/themes` contendrá un archivo `default.css`. Puedes personalizar el CSS en este archivo y tus estilos se convertirán automáticamente en estilos CSS en línea dentro de las representaciones HTML de tus mensajes de correo Markdown.

Si deseas crear un tema completamente nuevo para los componentes Markdown de Laravel, puedes colocar un archivo CSS dentro del directorio `html/themes`. Después de nombrar y guardar tu archivo CSS, actualiza la opción `theme` del archivo de configuración `config/mail.php` de tu aplicación para que coincida con el nombre de tu nuevo tema.

Para personalizar el tema de un mailable concreto, puedes establecer la propiedad `$theme` de la clase mailable en el nombre del tema que debe usarse al enviar ese mailable.

<a name="sending-mail"></a>
## Enviar correo

Para enviar un mensaje, usa el método `to` en la [fachada](/docs/{{version}}/facades) `Mail`. El método `to` acepta una dirección de correo electrónico, una instancia de usuario o una colección de usuarios. Si pasas un objeto o una colección de objetos, el mailer usará automáticamente sus propiedades `email` y `name` al determinar los destinatarios del correo electrónico, así que asegúrate de que estos atributos estén disponibles en tus objetos. Una vez que hayas especificado tus destinatarios, puedes pasar una instancia de tu clase mailable al método `send`:

```php
<?php

namespace App\Http\Controllers;

use App\Mail\OrderShipped;
use App\Models\Order;
use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Mail;

class OrderShipmentController extends Controller
{
    /**
     * Ship the given order.
     */
    public function store(Request $request): RedirectResponse
    {
        $order = Order::findOrFail($request->order_id);

        // Ship the order...

        Mail::to($request->user())->send(new OrderShipped($order));

        return redirect('/orders');
    }
}
```

No te limitas a especificar solo los destinatarios "to" al enviar un mensaje. Eres libre de establecer destinatarios "to", "cc" y "bcc" encadenando sus respectivos métodos entre sí:

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->send(new OrderShipped($order));
```

<a name="looping-over-recipients"></a>
#### Iterar sobre los destinatarios

En ocasiones, puede que necesites enviar un mailable a una lista de destinatarios iterando sobre un array de destinatarios / direcciones de correo electrónico. Sin embargo, como el método `to` agrega direcciones de correo electrónico a la lista de destinatarios del mailable, cada iteración del bucle enviará otro correo electrónico a cada destinatario anterior. Por lo tanto, debes volver a crear siempre la instancia del mailable para cada destinatario:

```php
foreach (['taylor@example.com', 'dries@example.com'] as $recipient) {
    Mail::to($recipient)->send(new OrderShipped($order));
}
```

<a name="sending-mail-via-a-specific-mailer"></a>
#### Enviar correo mediante un mailer específico

De forma predeterminada, Laravel enviará el correo electrónico usando el mailer configurado como mailer `default` en el archivo de configuración `mail` de tu aplicación. Sin embargo, puedes usar el método `mailer` para enviar un mensaje usando una configuración de mailer específica:

```php
Mail::mailer('postmark')
    ->to($request->user())
    ->send(new OrderShipped($order));
```

<a name="queueing-mail"></a>
### Poner correo en cola

<a name="queueing-a-mail-message"></a>
#### Poner un mensaje de correo en cola

Como enviar mensajes de correo electrónico puede afectar negativamente al tiempo de respuesta de tu aplicación, muchos desarrolladores eligen poner los mensajes de correo en cola para enviarlos en segundo plano. Laravel lo hace fácil usando su [API de colas unificada](/docs/{{version}}/queues) integrada. Para poner un mensaje de correo en cola, usa el método `queue` en la fachada `Mail` después de especificar los destinatarios del mensaje:

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->queue(new OrderShipped($order));
```

Este método se encargará automáticamente de enviar un trabajo a la cola para que el mensaje se envíe en segundo plano. Deberás [configurar tus colas](/docs/{{version}}/queues) antes de usar esta funcionalidad.

<a name="delayed-message-queueing"></a>
#### Puesta en cola con retraso del mensaje

Si deseas retrasar la entrega de un mensaje de correo en cola, puedes usar el método `later`. Como su primer argumento, el método `later` acepta una instancia de `DateTime` que indica cuándo debe enviarse el mensaje:

```php
Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->later(now()->plus(minutes: 10), new OrderShipped($order));
```

<a name="pushing-to-specific-queues"></a>
#### Enviar a colas específicas

Como todas las clases mailable generadas usando el comando `make:mail` utilizan el trait `Illuminate\Bus\Queueable`, puedes llamar a los métodos `onQueue` y `onConnection` en cualquier instancia de clase mailable, lo que te permite especificar la conexión y el nombre de la cola del mensaje:

```php
$message = (new OrderShipped($order))
    ->onConnection('sqs')
    ->onQueue('emails');

Mail::to($request->user())
    ->cc($moreUsers)
    ->bcc($evenMoreUsers)
    ->queue($message);
```

Como alternativa, puedes especificar la conexión y la cola usando los atributos `Connection` y `Queue` en la clase mailable:

```php
use Illuminate\Queue\Attributes\Connection;
use Illuminate\Queue\Attributes\Queue;

#[Connection('sqs')]
#[Queue('emails')]
class OrderShipped extends Mailable
{
    // ...
}
```

<a name="queueing-by-default"></a>
#### Puesta en cola de forma predeterminada

Si tienes clases mailable que deseas que siempre estén en cola, puedes implementar el contrato `ShouldQueue` en la clase. Ahora, incluso si llamas al método `send` al enviar correo, el mailable seguirá poniéndose en cola, porque implementa el contrato:

```php
use Illuminate\Contracts\Queue\ShouldQueue;

class OrderShipped extends Mailable implements ShouldQueue
{
    // ...
}
```

<a name="queued-mailables-and-database-transactions"></a>
#### Mailables en cola y transacciones de base de datos

Cuando los mailables en cola se despachan dentro de transacciones de base de datos, la cola puede procesarlos antes de que la transacción de base de datos se haya confirmado. Cuando esto sucede, es posible que cualquier actualización que hayas hecho en modelos o registros de base de datos durante la transacción de base de datos aún no se refleje en la base de datos. Además, es posible que los modelos o registros de base de datos creados dentro de la transacción aún no existan en la base de datos. Si tu mailable depende de estos modelos, pueden producirse errores inesperados cuando se procese el trabajo que envía el mailable en cola.

Si la opción de configuración `after_commit` de tu conexión de cola está establecida en `false`, aún puedes indicar que un determinado mailable en cola debe despacharse después de que se hayan confirmado todas las transacciones de base de datos abiertas llamando al método `afterCommit` al enviar el mensaje de correo:

```php
Mail::to($request->user())->send(
    (new OrderShipped($order))->afterCommit()
);
```

Como alternativa, puedes llamar al método `afterCommit` desde el constructor de tu mailable:

```php
<?php

namespace App\Mail;

use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;

class OrderShipped extends Mailable implements ShouldQueue
{
    use Queueable, SerializesModels;

    /**
     * Create a new message instance.
     */
    public function __construct()
    {
        $this->afterCommit();
    }
}
```

> [!NOTE]
> Para obtener más información sobre cómo resolver estos problemas, consulta la documentación sobre [trabajos en cola y transacciones de base de datos](/docs/{{version}}/queues#jobs-and-database-transactions).

<a name="queued-email-failures"></a>
#### Fallos de correo en cola

Cuando un correo en cola falla, se invocará el método `failed` de la clase mailable en cola si se ha definido. La instancia de `Throwable` que causó el fallo del correo en cola se pasará al método `failed`:

```php
<?php

namespace App\Mail;

use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Mail\Mailable;
use Illuminate\Queue\SerializesModels;
use Throwable;

class OrderDelayed extends Mailable implements ShouldQueue
{
    use SerializesModels;

    /**
     * Handle a queued email's failure.
     */
    public function failed(Throwable $exception): void
    {
        // ...
    }
}
```

<a name="rendering-mailables"></a>
## Renderizar mailables

A veces puede que desees capturar el contenido HTML de un mailable sin enviarlo. Para lograr esto, puedes llamar al método `render` del mailable. Este método devolverá el contenido HTML evaluado del mailable como una cadena:

```php
use App\Mail\InvoicePaid;
use App\Models\Invoice;

$invoice = Invoice::find(1);

return (new InvoicePaid($invoice))->render();
```

<a name="previewing-mailables-in-the-browser"></a>
### Obtener una vista previa de mailables en el navegador

Al diseñar la plantilla de un mailable, es conveniente obtener rápidamente una vista previa del mailable renderizado en tu navegador como si fuera una plantilla Blade típica. Por este motivo, Laravel te permite devolver cualquier mailable directamente desde una closure de ruta o un controlador. Cuando se devuelve un mailable, se renderizará y mostrará en el navegador, lo que te permite obtener rápidamente una vista previa de su diseño sin necesidad de enviarlo a una dirección de correo electrónico real:

```php
Route::get('/mailable', function () {
    $invoice = App\Models\Invoice::find(1);

    return new App\Mail\InvoicePaid($invoice);
});
```

<a name="localizing-mailables"></a>
## Localizar mailables

Laravel te permite enviar mailables en una configuración regional distinta de la configuración regional actual de la solicitud, e incluso recordará esta configuración regional si el correo se pone en cola.

Para lograr esto, la fachada `Mail` ofrece un método `locale` para establecer el idioma deseado. La aplicación cambiará a esta configuración regional cuando se esté evaluando la plantilla del mailable y luego volverá a la configuración regional anterior cuando finalice la evaluación:

```php
Mail::to($request->user())->locale('es')->send(
    new OrderShipped($order)
);
```

<a name="user-preferred-locales"></a>
#### Configuraciones regionales preferidas del usuario

A veces, las aplicaciones almacenan la configuración regional preferida de cada usuario. Al implementar el contrato `HasLocalePreference` en uno o más de tus modelos, puedes indicar a Laravel que use esta configuración regional almacenada al enviar correo:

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

Una vez que hayas implementado la interfaz, Laravel usará automáticamente la configuración regional preferida al enviar mailables y notificaciones al modelo. Por lo tanto, no es necesario llamar al método `locale` cuando se usa esta interfaz:

```php
Mail::to($request->user())->send(new OrderShipped($order));
```

<a name="testing-mailables"></a>
## Pruebas

<a name="testing-mailable-content"></a>
### Probar el contenido del mailable

Laravel ofrece una variedad de métodos para inspeccionar la estructura de tu mailable. Además, Laravel ofrece varios métodos convenientes para probar que tu mailable contiene el contenido que esperas:

```php tab=Pest
use App\Mail\InvoicePaid;
use App\Models\User;

test('mailable content', function () {
    $user = User::factory()->create();

    $mailable = new InvoicePaid($user);

    $mailable->assertFrom('jeffrey@example.com');
    $mailable->assertTo('taylor@example.com');
    $mailable->assertHasCc('abigail@example.com');
    $mailable->assertHasBcc('victoria@example.com');
    $mailable->assertHasReplyTo('tyler@example.com');
    $mailable->assertHasSubject('Invoice Paid');
    $mailable->assertHasTag('example-tag');
    $mailable->assertHasMetadata('key', 'value');

    $mailable->assertSeeInHtml($user->email);
    $mailable->assertDontSeeInHtml('Invoice Not Paid');
    $mailable->assertSeeInOrderInHtml(['Invoice Paid', 'Thanks']);

    $mailable->assertSeeInText($user->email);
    $mailable->assertDontSeeInText('Invoice Not Paid');
    $mailable->assertSeeInOrderInText(['Invoice Paid', 'Thanks']);

    $mailable->assertHasAttachment('/path/to/file');
    $mailable->assertHasAttachment(Attachment::fromPath('/path/to/file'));
    $mailable->assertHasAttachedData($pdfData, 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorage('/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorageDisk('s3', '/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
});
```

```php tab=PHPUnit
use App\Mail\InvoicePaid;
use App\Models\User;

public function test_mailable_content(): void
{
    $user = User::factory()->create();

    $mailable = new InvoicePaid($user);

    $mailable->assertFrom('jeffrey@example.com');
    $mailable->assertTo('taylor@example.com');
    $mailable->assertHasCc('abigail@example.com');
    $mailable->assertHasBcc('victoria@example.com');
    $mailable->assertHasReplyTo('tyler@example.com');
    $mailable->assertHasSubject('Invoice Paid');
    $mailable->assertHasTag('example-tag');
    $mailable->assertHasMetadata('key', 'value');

    $mailable->assertSeeInHtml($user->email);
    $mailable->assertDontSeeInHtml('Invoice Not Paid');
    $mailable->assertSeeInOrderInHtml(['Invoice Paid', 'Thanks']);

    $mailable->assertSeeInText($user->email);
    $mailable->assertDontSeeInText('Invoice Not Paid');
    $mailable->assertSeeInOrderInText(['Invoice Paid', 'Thanks']);

    $mailable->assertHasAttachment('/path/to/file');
    $mailable->assertHasAttachment(Attachment::fromPath('/path/to/file'));
    $mailable->assertHasAttachedData($pdfData, 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorage('/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
    $mailable->assertHasAttachmentFromStorageDisk('s3', '/path/to/file', 'name.pdf', ['mime' => 'application/pdf']);
}
```

Como puedes esperar, las aserciones "HTML" afirman que la versión HTML de tu mailable contiene una cadena determinada, mientras que las aserciones "text" afirman que la versión en texto plano de tu mailable contiene una cadena determinada.

<a name="testing-mailable-sending"></a>
### Probar el envío del mailable

Sugerimos probar el contenido de tus mailables por separado de tus pruebas que afirman que un determinado mailable fue "enviado" a un usuario concreto. Normalmente, el contenido de los mailables no es relevante para el código que estás probando, y es suficiente con afirmar que se instruyó a Laravel para enviar un determinado mailable.

Puedes usar el método `fake` de la fachada `Mail` para evitar que el correo se envíe. Después de llamar al método `fake` de la fachada `Mail`, entonces puedes afirmar que se instruyó el envío de mailables a los usuarios e incluso inspeccionar los datos que recibieron los mailables:

```php tab=Pest
<?php

use App\Mail\OrderShipped;
use Illuminate\Support\Facades\Mail;

test('orders can be shipped', function () {
    Mail::fake();

    // Perform order shipping...

    // Assert that no mailables were sent...
    Mail::assertNothingSent();

    // Assert that a mailable was sent...
    Mail::assertSent(OrderShipped::class);

    // Assert a mailable was sent twice...
    Mail::assertSent(OrderShipped::class, 2);

    // Assert a mailable was sent to an email address...
    Mail::assertSent(OrderShipped::class, 'example@laravel.com');

    // Assert a mailable was sent to multiple email addresses...
    Mail::assertSent(OrderShipped::class, ['example@laravel.com', '...']);

    // Assert a mailable was not sent...
    Mail::assertNotSent(AnotherMailable::class);

    // Assert a mailable was sent twice...
    Mail::assertSentTimes(OrderShipped::class, 2);

    // Assert that a mailable was sent exactly once...
    Mail::assertSentOnce(OrderShipped::class);

    // Assert 3 total mailables were sent...
    Mail::assertSentCount(3);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Mail\OrderShipped;
use Illuminate\Support\Facades\Mail;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_orders_can_be_shipped(): void
    {
        Mail::fake();

        // Perform order shipping...

        // Assert that no mailables were sent...
        Mail::assertNothingSent();

        // Assert that a mailable was sent...
        Mail::assertSent(OrderShipped::class);

        // Assert a mailable was sent twice...
        Mail::assertSent(OrderShipped::class, 2);

        // Assert a mailable was sent to an email address...
        Mail::assertSent(OrderShipped::class, 'example@laravel.com');

        // Assert a mailable was sent to multiple email addresses...
        Mail::assertSent(OrderShipped::class, ['example@laravel.com', '...']);

        // Assert a mailable was not sent...
        Mail::assertNotSent(AnotherMailable::class);

        // Assert a mailable was sent twice...
        Mail::assertSentTimes(OrderShipped::class, 2);

        // Assert that a mailable was sent exactly once...
        Mail::assertSentOnce(OrderShipped::class);

        // Assert 3 total mailables were sent...
        Mail::assertSentCount(3);
    }
}
```

Si estás poniendo mailables en cola para su entrega en segundo plano, debes usar el método `assertQueued` en lugar de `assertSent`:

```php
Mail::assertQueued(OrderShipped::class);
Mail::assertQueuedOnce(OrderShipped::class);
Mail::assertNotQueued(OrderShipped::class);
Mail::assertNothingQueued();
Mail::assertQueuedCount(3);
```

También puedes afirmar el número total de mailables que se han enviado o puesto en cola usando el método `assertOutgoingCount`:

```php
Mail::assertOutgoingCount(3);
```

Puedes pasar una closure a los métodos `assertSent`, `assertNotSent`, `assertQueued` o `assertNotQueued` para afirmar que se envió un mailable que supera una determinada "prueba de veracidad". Si al menos un mailable enviado supera la prueba de veracidad dada, la aserción tendrá éxito:

```php
Mail::assertSent(function (OrderShipped $mail) use ($order) {
    return $mail->order->id === $order->id;
});
```

Al llamar a los métodos de aserción de la fachada `Mail`, la instancia del mailable aceptada por la closure proporcionada expone métodos útiles para examinar el mailable:

```php
Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) use ($user) {
    return $mail->hasTo($user->email) &&
           $mail->hasCc('...') &&
           $mail->hasBcc('...') &&
           $mail->hasReplyTo('...') &&
           $mail->hasFrom('...') &&
           $mail->hasSubject('...') &&
           $mail->hasMetadata('order_id', $mail->order->id) &&
           $mail->usesMailer('ses');
});
```

La instancia del mailable también incluye varios métodos útiles para examinar los adjuntos de un mailable:

```php
use Illuminate\Mail\Mailables\Attachment;

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) {
    return $mail->hasAttachment(
        Attachment::fromPath('/path/to/file')
            ->as('name.pdf')
            ->withMime('application/pdf')
    );
});

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) {
    return $mail->hasAttachment(
        Attachment::fromStorageDisk('s3', '/path/to/file')
    );
});

Mail::assertSent(OrderShipped::class, function (OrderShipped $mail) use ($pdfData) {
    return $mail->hasAttachment(
        Attachment::fromData(fn () => $pdfData, 'name.pdf')
    );
});
```

Quizá hayas notado que hay dos métodos para afirmar que el correo no se envió: `assertNotSent` y `assertNotQueued`. A veces puede que desees afirmar que no se envió **ni** se puso en cola ningún correo. Para lograr esto, puedes usar los métodos `assertNothingOutgoing` y `assertNotOutgoing`:

```php
Mail::assertNothingOutgoing();

Mail::assertNotOutgoing(function (OrderShipped $mail) use ($order) {
    return $mail->order->id === $order->id;
});
```

<a name="mail-and-local-development"></a>
## Correo y desarrollo local

Al desarrollar una aplicación que envía correo electrónico, probablemente no quieras enviar correos electrónicos realmente a direcciones de correo electrónico reales. Laravel ofrece varias maneras de "desactivar" el envío real de correos electrónicos durante el desarrollo local.

<a name="log-driver"></a>
#### Controlador de registro

En lugar de enviar tus correos electrónicos, el controlador de correo `log` escribirá todos los mensajes de correo en tus archivos de registro para su inspección. Normalmente, este controlador solo se usaría durante el desarrollo local. Para obtener más información sobre cómo configurar tu aplicación por entorno, consulta la [documentación de configuración](/docs/{{version}}/configuration#environment-configuration).

<a name="mailtrap"></a>
#### HELO / Mailtrap Email Sandbox / Mailpit

Como alternativa, puedes usar un servicio como [HELO](https://usehelo.com) o [Mailtrap Email Sandbox](https://mailtrap.io/email-sandbox/) y el controlador `smtp` para enviar tus mensajes de correo a un buzón "ficticio" donde puedes verlos en un cliente de correo real. Este enfoque tiene la ventaja de permitirte inspeccionar realmente los correos electrónicos finales en el visor de mensajes de Mailtrap Email Sandbox.

Si estás usando [Laravel Sail](/docs/{{version}}/sail), puedes obtener una vista previa de tus mensajes usando [Mailpit](https://github.com/axllent/mailpit). Cuando Sail esté en funcionamiento, puedes acceder a la interfaz de Mailpit en: `http://localhost:8025`.

<a name="using-a-global-to-address"></a>
#### Usar una dirección `to` global

Por último, puedes especificar una dirección "to" global invocando el método `alwaysTo` ofrecido por la fachada `Mail`. Normalmente, este método debe llamarse desde el método `boot` de uno de los proveedores de servicios de tu aplicación:

```php
use Illuminate\Support\Facades\Mail;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    if ($this->app->environment('local')) {
        Mail::alwaysTo('taylor@example.com');
    }
}
```

Al usar el método `alwaysTo`, se eliminará cualquier dirección adicional "cc" o "bcc" de los mensajes de correo.

<a name="events"></a>
## Eventos

Laravel despacha dos eventos al enviar mensajes de correo. El evento `MessageSending` se despacha antes de enviar un mensaje, mientras que el evento `MessageSent` se despacha después de enviar un mensaje. Recuerda, estos eventos se despachan cuando el correo se está *enviando*, no cuando se pone en cola. Puedes crear [escuchadores de eventos](/docs/{{version}}/events) para estos eventos dentro de tu aplicación:

```php
use Illuminate\Mail\Events\MessageSending;
// use Illuminate\Mail\Events\MessageSent;

class LogMessage
{
    /**
     * Handle the event.
     */
    public function handle(MessageSending $event): void
    {
        // ...
    }
}
```

<a name="custom-transports"></a>
## Transportes personalizados

Laravel incluye una variedad de transportes de correo; sin embargo, puede que desees escribir tus propios transportes para entregar correo mediante otros servicios que Laravel no admite de forma predeterminada. Para comenzar, define una clase que extienda la clase `Symfony\Component\Mailer\Transport\AbstractTransport`. Luego, implementa los métodos `doSend` y `__toString` en tu transporte:

```php
<?php

namespace App\Mail;

use MailchimpTransactional\ApiClient;
use Symfony\Component\Mailer\SentMessage;
use Symfony\Component\Mailer\Transport\AbstractTransport;
use Symfony\Component\Mime\Address;
use Symfony\Component\Mime\MessageConverter;

class MailchimpTransport extends AbstractTransport
{
    /**
     * Create a new Mailchimp transport instance.
     */
    public function __construct(
        protected ApiClient $client,
    ) {
        parent::__construct();
    }

    /**
     * {@inheritDoc}
     */
    protected function doSend(SentMessage $message): void
    {
        $email = MessageConverter::toEmail($message->getOriginalMessage());

        $this->client->messages->send(['message' => [
            'from_email' => $email->getFrom(),
            'to' => collect($email->getTo())->map(function (Address $email) {
                return ['email' => $email->getAddress(), 'type' => 'to'];
            })->all(),
            'subject' => $email->getSubject(),
            'text' => $email->getTextBody(),
        ]]);
    }

    /**
     * Get the string representation of the transport.
     */
    public function __toString(): string
    {
        return 'mailchimp';
    }
}
```

Una vez que hayas definido tu transporte personalizado, puedes registrarlo mediante el método `extend` proporcionado por la fachada `Mail`. Normalmente, esto debe hacerse dentro del método `boot` del `AppServiceProvider` de tu aplicación. Se pasará un argumento `$config` a la closure proporcionada al método `extend`. Este argumento contendrá el array de configuración definido para el mailer en el archivo de configuración `config/mail.php` de la aplicación:

```php
use App\Mail\MailchimpTransport;
use Illuminate\Support\Facades\Mail;
use MailchimpTransactional\ApiClient;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Mail::extend('mailchimp', function (array $config = []) {
        $client = new ApiClient;

        $client->setApiKey($config['key']);

        return new MailchimpTransport($client);
    });
}
```

Una vez que tu transporte personalizado se haya definido y registrado, puedes crear una definición de mailer dentro del archivo de configuración `config/mail.php` de tu aplicación que utilice el nuevo transporte:

```php
'mailchimp' => [
    'transport' => 'mailchimp',
    'key' => env('MAILCHIMP_API_KEY'),
    // ...
],
```

<a name="additional-symfony-transports"></a>
### Transportes de Symfony adicionales

Laravel incluye compatibilidad con algunos transportes de correo de Symfony existentes mantenidos por Symfony, como Mailgun y Postmark. Sin embargo, puede que desees ampliar Laravel con compatibilidad con transportes adicionales mantenidos por Symfony. Puedes hacerlo instalando el mailer de Symfony necesario mediante Composer y registrando el transporte en Laravel. Por ejemplo, puedes instalar y registrar el mailer de Symfony "Brevo" (antes "Sendinblue"):

```shell
composer require symfony/brevo-mailer symfony/http-client
```

Una vez instalado el paquete de mailer de Brevo, puedes agregar una entrada para tus credenciales de API de Brevo al archivo de configuración `services` de tu aplicación:

```php
'brevo' => [
    'key' => env('BREVO_API_KEY'),
],
```

A continuación, puedes usar el método `extend` de la fachada `Mail` para registrar el transporte en Laravel. Normalmente, esto debe hacerse dentro del método `boot` de un proveedor de servicios:

```php
use Illuminate\Support\Facades\Mail;
use Symfony\Component\Mailer\Bridge\Brevo\Transport\BrevoTransportFactory;
use Symfony\Component\Mailer\Transport\Dsn;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Mail::extend('brevo', function () {
        return (new BrevoTransportFactory)->create(
            new Dsn(
                'brevo+api',
                'default',
                config('services.brevo.key')
            )
        );
    });
}
```

Una vez que tu transporte se haya registrado, puedes crear una definición de mailer dentro del archivo de configuración `config/mail.php` de tu aplicación que utilice el nuevo transporte:

```php
'brevo' => [
    'transport' => 'brevo',
    // ...
],
```
