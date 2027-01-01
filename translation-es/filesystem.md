# Almacenamiento de archivos

- [Introducción](#introduction)
- [Configuración](#configuration)
    - [El driver local](#the-local-driver)
    - [El disco público](#the-public-disk)
    - [Requisitos previos del driver](#driver-prerequisites)
    - [Sistemas de archivos con ámbito, de solo lectura y de lectura a través](#scoped-and-read-only-filesystems)
    - [Sistemas de archivos compatibles con Amazon S3](#amazon-s3-compatible-filesystems)
- [Obtención de instancias de disco](#obtaining-disk-instances)
    - [Discos bajo demanda](#on-demand-disks)
- [Recuperación de archivos](#retrieving-files)
    - [Descarga de archivos](#downloading-files)
    - [URL de archivos](#file-urls)
    - [URL temporales](#temporary-urls)
    - [Metadatos de archivos](#file-metadata)
- [Almacenamiento de archivos](#storing-files)
    - [Incorporación al principio y al final de los archivos](#prepending-appending-to-files)
    - [Copia y traslado de archivos](#copying-moving-files)
    - [Streaming automático](#automatic-streaming)
    - [Subida de archivos](#file-uploads)
    - [Visibilidad de archivos](#file-visibility)
    - [Manipulación de imágenes](#image-manipulation)
- [Eliminación de archivos](#deleting-files)
- [Directorios](#directories)
- [Pruebas](#testing)
- [Sistemas de archivos personalizados](#custom-filesystems)

<a name="introduction"></a>
## Introducción

Laravel proporciona una potente abstracción de sistemas de archivos gracias al maravilloso paquete PHP [Flysystem](https://github.com/thephpleague/flysystem) de Frank de Jonge. La integración de Laravel con Flysystem proporciona drivers sencillos para trabajar con sistemas de archivos locales, SFTP y Amazon S3. Y lo mejor es que es sorprendentemente sencillo cambiar entre estas opciones de almacenamiento, ya sea en tu máquina de desarrollo local o en el servidor de producción, ya que la API se mantiene igual en cada sistema.

<a name="configuration"></a>
## Configuración

El archivo de configuración del sistema de archivos de Laravel se encuentra en `config/filesystems.php`. En este archivo puedes configurar todos tus «discos» del sistema de archivos. Cada disco representa un controlador de almacenamiento y una ubicación. El archivo de configuración incluye ejemplos para cada controlador compatible, que puedes adaptar a tus preferencias de almacenamiento y credenciales.

El driver `local` interactúa con los archivos almacenados localmente en el servidor que ejecuta la aplicación de Laravel, mientras que el driver de almacenamiento `sftp` se utiliza para FTP basado en claves SSH. El driver `s3` se utiliza para escribir en el servicio de almacenamiento en la nube S3 de Amazon.

> [!NOTE]
> Puedes configurar tantos discos como quieras e incluso tener varios discos que utilicen el mismo driver.

<a name="the-local-driver"></a>
### El driver local

Al utilizar el driver `local`, todas las operaciones con archivos son relativas al directorio `root` definido en tu archivo de configuración `filesystems`. Por defecto, este valor se establece en el directorio `storage/app/private`. Por lo tanto, el siguiente método escribiría en `storage/app/private/example.txt`:

```php
use Illuminate\Support\Facades\Storage;

Storage::disk('local')->put('example.txt', 'Contents');
```

<a name="the-public-disk"></a>
### El disco público

El disco `public` incluido en el archivo de configuración `filesystems` de tu aplicación está pensado para archivos que van a ser accesibles públicamente. Por defecto, el disco `public` utiliza el driver `local` y almacena sus archivos en `storage/app/public`.

Si tu disco `public` utiliza el driver `local` y quieres que estos archivos sean accesibles desde la web, debes crear un enlace simbólico desde el directorio de origen `storage/app/public` hasta el directorio de destino `public/storage`:

Para crear el enlace simbólico puedes utilizar el comando de Artisan `storage:link`:

```shell
php artisan storage:link
```

Una vez que un archivo se ha almacenado y el enlace simbólico se ha creado, puedes crear una URL a los archivos utilizando la función auxiliar `asset`:

```php
echo asset('storage/file.txt');
```

Puedes configurar enlaces simbólicos adicionales en tu archivo de configuración `filesystems`. Cada uno de los enlaces configurados se creará cuando ejecutes el comando `storage:link`:

```php
'links' => [
    public_path('storage') => storage_path('app/public'),
    public_path('images') => storage_path('app/images'),
],
```

El comando `storage:unlink` puede utilizarse para eliminar tus enlaces simbólicos configurados:

```shell
php artisan storage:unlink
```

<a name="driver-prerequisites"></a>
### Requisitos previos del driver

<a name="s3-driver-configuration"></a>
#### Configuración del driver S3

Antes de utilizar el driver S3, necesitarás instalar el paquete S3 de Flysystem mediante el gestor de paquetes Composer:

```shell
composer require league/flysystem-aws-s3-v3 "^3.0" --with-all-dependencies
```

En tu archivo de configuración `config/filesystems.php` se encuentra un array de configuración de disco S3. Normalmente, debes configurar tu información y credenciales de S3 utilizando las siguientes variables de entorno, a las que hace referencia el archivo de configuración `config/filesystems.php`:

```ini
AWS_ACCESS_KEY_ID=<your-key-id>
AWS_SECRET_ACCESS_KEY=<your-secret-access-key>
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=<your-bucket-name>
AWS_USE_PATH_STYLE_ENDPOINT=false
```

Por comodidad, estas variables de entorno coinciden con la convención de nombres utilizada por la AWS CLI.

<a name="ftp-driver-configuration"></a>
#### Configuración del driver FTP

Antes de utilizar el driver FTP, necesitarás instalar el paquete FTP de Flysystem mediante el gestor de paquetes Composer:

```shell
composer require league/flysystem-ftp "^3.0"
```

Las integraciones de Laravel con Flysystem funcionan muy bien con FTP; sin embargo, el archivo de configuración `config/filesystems.php` por defecto del framework no incluye una configuración de ejemplo. Si necesitas configurar un sistema de archivos FTP, puedes utilizar el ejemplo de configuración siguiente:

```php
'ftp' => [
    'driver' => 'ftp',
    'host' => env('FTP_HOST'),
    'username' => env('FTP_USERNAME'),
    'password' => env('FTP_PASSWORD'),

    // Optional FTP Settings...
    // 'port' => env('FTP_PORT', 21),
    // 'root' => env('FTP_ROOT'),
    // 'passive' => true,
    // 'ssl' => true,
    // 'timeout' => 30,
],
```

<a name="sftp-driver-configuration"></a>
#### Configuración del driver SFTP

Antes de utilizar el driver SFTP, necesitarás instalar el paquete SFTP de Flysystem mediante el gestor de paquetes Composer:

```shell
composer require league/flysystem-sftp-v3 "^3.0"
```

Las integraciones de Laravel con Flysystem funcionan muy bien con SFTP; sin embargo, el archivo de configuración `config/filesystems.php` por defecto del framework no incluye una configuración de ejemplo. Si necesitas configurar un sistema de archivos SFTP, puedes utilizar el ejemplo de configuración siguiente:

```php
'sftp' => [
    'driver' => 'sftp',
    'host' => env('SFTP_HOST'),

    // Configuración para autenticación básica
    'username' => env('SFTP_USERNAME'),
    'password' => env('SFTP_PASSWORD'),

    // Settings for SSH key-based authentication with encryption password...
    'privateKey' => env('SFTP_PRIVATE_KEY'),
    'passphrase' => env('SFTP_PASSPHRASE'),

    // Configuración para permisos de archivo / directorio
    'visibility' => 'private', // `private` = 0600, `public` = 0644
    'directory_visibility' => 'private', // `private` = 0700, `public` = 0755

    // Optional SFTP Settings...
    // 'hostFingerprint' => env('SFTP_HOST_FINGERPRINT'),
    // 'maxTries' => 4,
    // 'passphrase' => env('SFTP_PASSPHRASE'),
    // 'port' => (int) env('SFTP_PORT', 22),
    // 'root' => env('SFTP_ROOT', ''),
    // 'timeout' => 30,
    // 'useAgent' => true,
],
```

<a name="scoped-and-read-only-filesystems"></a>
### Sistemas de archivos con ámbito, de solo lectura y de lectura a través

Los discos con ámbito te permiten definir un sistema de archivos en el que todas las rutas se prefijan automáticamente con un prefijo de ruta determinado. Antes de crear un disco de sistema de archivos con ámbito, necesitarás instalar un paquete adicional de Flysystem mediante el gestor de paquetes Composer:

```shell
composer require league/flysystem-path-prefixing "^3.0"
```

Puedes crear una instancia con ámbito de ruta de cualquier disco de sistema de archivos existente definiendo un disco que utilice el driver `scoped`. Por ejemplo, puedes crear un disco que limite tu disco `s3` existente a un prefijo de ruta específico, y entonces toda operación con archivos que utilice tu disco con ámbito utilizará el prefijo especificado:

```php
's3-videos' => [
    'driver' => 'scoped',
    'disk' => 's3',
    'prefix' => 'path/to/videos',
],
```

"Los discos de solo lectura" te permiten crear discos de sistema de archivos que no admiten operaciones de escritura. Antes de utilizar la opción de configuración `read-only`, necesitarás instalar un paquete adicional de Flysystem mediante el gestor de paquetes Composer:

```shell
composer require league/flysystem-read-only "^3.0"
```

A continuación, puedes incluir la opción de configuración `read-only` en uno o más de los arreglos de configuración de tus discos:

```php
's3-videos' => [
    'driver' => 's3',
    // ...
    'read-only' => true,
],
```

Los discos de lectura a través (read-through) te permiten migrar archivos entre discos sin tiempo de inactividad. Al leer un archivo, Laravel comprueba primero el disco principal. Si el archivo solo existe en el disco de respaldo, Laravel lee el archivo desde el disco de respaldo y lo copia al disco principal para futuras solicitudes:

```php
'assets' => [
    'driver' => 'read-through',
    'primary' => 's3',
    'fallback' => 'legacy-s3',
],
```

Las escrituras y los listados de directorios se dirigen al disco principal. Las comprobaciones de existencia y de metadatos de archivos utilizan cualquiera de los dos discos sin copiar archivos al disco principal. Si copiar un archivo de respaldo al disco principal falla, la lectura sigue teniendo éxito por defecto. Para lanzar una excepción en su lugar, establece la opción de configuración `throw_on_promotion_failure` en `true`.

<a name="amazon-s3-compatible-filesystems"></a>
### Sistemas de archivos compatibles con Amazon S3

Por defecto, el archivo de configuración `filesystems` de tu aplicación contiene una configuración de disco para el disco `s3`. Además de utilizar este disco para interactuar con [Amazon S3](https://aws.amazon.com/s3/), puedes utilizarlo para interactuar con cualquier servicio de almacenamiento de archivos compatible con S3, como [RustFS](https://github.com/rustfs/rustfs), [DigitalOcean Spaces](https://www.digitalocean.com/products/spaces/), [Vultr Object Storage](https://www.vultr.com/products/object-storage/), [Cloudflare R2](https://www.cloudflare.com/developer-platform/products/r2/) o [Hetzner Cloud Storage](https://www.hetzner.com/storage/object-storage/).

Normalmente, después de actualizar las credenciales del disco para que coincidan con las credenciales del servicio que planeas utilizar, solo necesitas actualizar el valor de la opción de configuración `endpoint`. El valor de esta opción suele definirse mediante la variable de entorno `AWS_ENDPOINT`:

```php
'endpoint' => env('AWS_ENDPOINT', 'https://rustfs:9000'),
```

<a name="obtaining-disk-instances"></a>
## Obtención de instancias de disco

La fachada `Storage` puede utilizarse para interactuar con cualquiera de tus discos configurados. Por ejemplo, puedes utilizar el método `put` de la fachada para almacenar un avatar en el disco por defecto. Si llamas a métodos de la fachada `Storage` sin llamar antes al método `disk`, el método se pasará automáticamente al disco por defecto:

```php
use Illuminate\Support\Facades\Storage;

Storage::put('avatars/1', $content);
```

Si tu aplicación interactúa con varios discos, puedes utilizar el método `disk` de la fachada `Storage` para trabajar con archivos en un disco concreto:

```php
Storage::disk('s3')->put('avatars/1', $content);
```

<a name="on-demand-disks"></a>
### Discos bajo demanda

A veces puede que quieras crear un disco en tiempo de ejecución utilizando una configuración determinada sin que esa configuración esté presente realmente en el archivo de configuración `filesystems` de tu aplicación. Para lograrlo, puedes pasar un array de configuración al método `build` de la fachada `Storage`:

```php
use Illuminate\Support\Facades\Storage;

$disk = Storage::build([
    'driver' => 'local',
    'root' => '/path/to/root',
]);

$disk->put('image.jpg', $content);
```

<a name="retrieving-files"></a>
## Recuperación de archivos

El método `get` puede utilizarse para obtener el contenido de un archivo. El método devolverá el contenido del archivo como cadena sin procesar. Recuerda que todas las rutas de archivo deben especificarse de forma relativa a la ubicación "root" del disco:

```php
$contents = Storage::get('file.jpg');
```

Si el archivo que estás obteniendo contiene JSON, puedes utilizar el método `json` para obtener el archivo y decodificar su contenido:

```php
$orders = Storage::json('orders.json');
```

El método `exists` puede utilizarse para determinar si un archivo existe en el disco:

```php
if (Storage::disk('s3')->exists('file.jpg')) {
    // ...
}
```

El método `missing` puede utilizarse para determinar si un archivo falta en el disco:

```php
if (Storage::disk('s3')->missing('file.jpg')) {
    // ...
}
```

<a name="downloading-files"></a>
### Descarga de archivos

El método `download` puede utilizarse para generar una respuesta que obligue al navegador del usuario a descargar el archivo en la ruta indicada. El método `download` acepta un nombre de archivo como segundo argumento del método, que determinará el nombre de archivo que verá el usuario que descarga el archivo. Por último, puedes pasar un array de encabezados HTTP como tercer argumento del método:

```php
return Storage::download('file.jpg');

return Storage::download('file.jpg', $name, $headers);
```

<a name="file-urls"></a>
### URL de archivos

Puedes utilizar el método `url` para obtener la URL de un archivo determinado. Si utilizas el driver `local`, normalmente esto solo antepondrá `/storage` a la ruta indicada y devolverá una URL relativa al archivo. Si utilizas el driver `s3`, se devolverá la URL remota completa:

```php
use Illuminate\Support\Facades\Storage;

$url = Storage::url('file.jpg');
```

Al utilizar el driver `local`, todos los archivos que deben ser accesibles públicamente deben colocarse en el directorio `storage/app/public`. Además, debes [crear un enlace simbólico](#the-public-disk) en `public/storage` que apunte al directorio `storage/app/public`.

> [!WARNING]
> Al utilizar el driver `local`, el valor devuelto por `url` no está codificado en URL. Por este motivo, recomendamos almacenar siempre tus archivos con nombres que creen URL válidas.

<a name="url-host-customization"></a>
#### Personalización del host de la URL

Si quieres modificar el host de las URL generadas utilizando la fachada `Storage`, puedes añadir o cambiar la opción `url` en el array de configuración del disco:

```php
'public' => [
    'driver' => 'local',
    'root' => storage_path('app/public'),
    'url' => env('APP_URL').'/storage',
    'visibility' => 'public',
    'throw' => false,
],
```

<a name="temporary-urls"></a>
### URL temporales

Utilizando el método `temporaryUrl`, puedes crear URL temporales a archivos almacenados utilizando los drivers `local` y `s3`. Este método acepta una ruta y una instancia de `DateTime` que especifica cuándo debe caducar la URL:

```php
use Illuminate\Support\Facades\Storage;

$url = Storage::temporaryUrl(
    'file.jpg', now()->plus(minutes: 5)
);
```

<a name="enabling-local-temporary-urls"></a>
#### Habilitación de URL temporales locales

Si empezaste a desarrollar tu aplicación antes de que se introdujera la compatibilidad con URL temporales en el driver `local`, puede que necesites habilitar las URL temporales locales. Para hacerlo, añade la opción `serve` al array de configuración de tu disco `local` dentro del archivo de configuración `config/filesystems.php`:

```php
'local' => [
    'driver' => 'local',
    'root' => storage_path('app/private'),
    'serve' => true, // [tl! add]
    'throw' => false,
],
```

<a name="s3-request-parameters"></a>
#### Parámetros de solicitud S3

Si necesitas especificar [parámetros de solicitud S3](https://docs.aws.amazon.com/AmazonS3/latest/API/RESTObjectGET.html#RESTObjectGET-requests) adicionales, puedes pasar el array de parámetros de solicitud como tercer argumento del método `temporaryUrl`:

```php
$url = Storage::temporaryUrl(
    'file.jpg',
    now()->plus(minutes: 5),
    [
        'ResponseContentType' => 'application/octet-stream',
        'ResponseContentDisposition' => 'attachment; filename=file2.jpg',
    ]
);
```

<a name="customizing-temporary-urls"></a>
#### Personalización de URL temporales

Si necesitas personalizar cómo se crean las URL temporales para un disco de almacenamiento concreto, puedes utilizar el método `buildTemporaryUrlsUsing`. Por ejemplo, esto puede ser útil si tienes un controlador que te permite descargar archivos almacenados mediante un disco que normalmente no admite URL temporales. Normalmente, este método debe llamarse desde el método `boot` de un proveedor de servicios:

```php
<?php

namespace App\Providers;

use DateTime;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Facades\URL;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        Storage::disk('local')->buildTemporaryUrlsUsing(
            function (string $path, DateTime $expiration, array $options) {
                return URL::temporarySignedRoute(
                    'files.download',
                    $expiration,
                    array_merge($options, ['path' => $path])
                );
            }
        );
    }
}
```

<a name="temporary-upload-urls"></a>
#### URL temporales de subida

> [!WARNING]
> La capacidad de generar URL temporales de subida solo es compatible con los drivers `s3` y `local`.

Si necesitas generar una URL temporal que pueda utilizarse para subir un archivo directamente desde tu aplicación del lado del cliente, puedes utilizar el método `temporaryUploadUrl`. Este método acepta una ruta y una instancia de `DateTime` que especifica cuándo debe caducar la URL. El método `temporaryUploadUrl` devuelve un array asociativo que puede desestructurarse en la URL de subida y los encabezados que deben incluirse en la solicitud de subida:

```php
use Illuminate\Support\Facades\Storage;

['url' => $url, 'headers' => $headers] = Storage::temporaryUploadUrl(
    'file.jpg', now()->plus(minutes: 5)
);
```

Este método es principalmente útil en entornos sin servidor que requieren que la aplicación del lado del cliente suba archivos directamente a un sistema de almacenamiento en la nube como Amazon S3.

<a name="file-metadata"></a>
### Metadatos de archivos

Además de leer y escribir archivos, Laravel también puede proporcionar información sobre los propios archivos. Por ejemplo, el método `size` puede utilizarse para obtener el tamaño de un archivo en bytes:

```php
use Illuminate\Support\Facades\Storage;

$size = Storage::size('file.jpg');
```

El método `lastModified` devuelve la marca de tiempo UNIX de la última vez que se modificó el archivo:

```php
$time = Storage::lastModified('file.jpg');
```

El tipo MIME de un archivo determinado puede obtenerse mediante el método `mimeType`:

```php
$mime = Storage::mimeType('file.jpg');
```

<a name="file-paths"></a>
#### Rutas de archivo

Puedes utilizar el método `path` para obtener la ruta de un archivo determinado. Si utilizas el driver `local`, esto devolverá la ruta absoluta al archivo. Si utilizas el driver `s3`, este método devolverá la ruta relativa al archivo en el bucket de S3:

```php
use Illuminate\Support\Facades\Storage;

$path = Storage::path('file.jpg');
```

<a name="storing-files"></a>
## Almacenamiento de archivos

El método `put` puede utilizarse para almacenar el contenido de un archivo en un disco. También puedes pasar un `resource` de PHP al método `put`, que utilizará la compatibilidad con flujos subyacente de Flysystem. Recuerda que todas las rutas de archivo deben especificarse de forma relativa a la ubicación "root" configurada para el disco:

```php
use Illuminate\Support\Facades\Storage;

Storage::put('file.jpg', $contents);

Storage::put('file.jpg', $resource);
```

<a name="failed-writes"></a>
#### Escrituras fallidas

Si el método `put` (u otras operaciones de "escritura") no puede escribir el archivo en el disco, se devolverá `false`:

```php
if (! Storage::put('file.jpg', $contents)) {
    // The file could not be written to disk...
}
```

Si lo deseas, puedes definir la opción `throw` dentro del array de configuración del disco de tu sistema de archivos. Cuando esta opción se define como `true`, los métodos de "escritura" como `put` lanzarán una instancia de `League\Flysystem\UnableToWriteFile` cuando fallen las operaciones de escritura:

```php
'public' => [
    'driver' => 'local',
    // ...
    'throw' => true,
],
```

Como alternativa, puedes definir la opción `report` dentro del array de configuración del disco de tu sistema de archivos. Cuando esta opción se define como `true`, Laravel registrará la excepción subyacente utilizando el manejador de excepciones de tu aplicación cuando falle una operación de "escritura", sin lanzar la excepción ni interrumpir el valor devuelto por la operación de escritura:

```php
'public' => [
    'driver' => 'local',
    // ...
    'report' => true,
],
```

Si no se define ninguna de las opciones `throw` o `report`, el disco devolverá silenciosamente `false` en caso de fallo y la excepción subyacente no se lanzará ni se registrará.

<a name="prepending-appending-to-files"></a>
### Incorporar contenido al principio y al final de los archivos

Los métodos `prepend` y `append` te permiten escribir al principio o al final de un archivo:

```php
Storage::prepend('file.log', 'Prepended Text');

Storage::append('file.log', 'Appended Text');
```

<a name="copying-moving-files"></a>
### Copia y traslado de archivos

El método `copy` puede utilizarse para copiar un archivo existente a una nueva ubicación en el disco, mientras que el método `move` puede utilizarse para renombrar o mover un archivo existente a una nueva ubicación:

```php
Storage::copy('old/file.jpg', 'new/file.jpg');

Storage::move('old/file.jpg', 'new/file.jpg');
```

Puedes utilizar los métodos `copyToDisk` y `moveToDisk` para copiar o mover un archivo a otro disco. Se utilizará la ruta del archivo de origen en el disco de destino, a menos que proporciones un tercer argumento:

```php
Storage::disk('local')->copyToDisk('s3', 'reports/report.csv');

Storage::disk('local')->moveToDisk(
    's3', 'reports/report.csv', 'archive/report.csv'
);
```

Si necesitas especificar la [visibilidad](#file-visibility) u opciones específicas del driver, como el encabezado `CacheControl` de S3, para el archivo en el disco de destino, puedes pasarlas como cuarto argumento. Puedes proporcionar una cadena para especificar solo la visibilidad, o un array de opciones:

```php
Storage::disk('local')->moveToDisk('s3', 'tmp/avatar.jpg', 'avatars/1.jpg', 'public');

Storage::disk('local')->copyToDisk('s3', 'tmp/report.pdf', 'reports/report.pdf', [
    'visibility' => 'private',
    'CacheControl' => 'max-age=31536000',
]);
```

<a name="automatic-streaming"></a>
### Streaming automático

Transmitir archivos al almacenamiento ofrece un uso de memoria significativamente reducido. Si quieres que Laravel gestione automáticamente la transmisión de un archivo determinado a tu ubicación de almacenamiento, puedes utilizar el método `putFile` o `putFileAs`. Este método acepta una instancia de `Illuminate\Http\File` o de `Illuminate\Http\UploadedFile` y transmitirá automáticamente el archivo a la ubicación que desees:

```php
use Illuminate\Http\File;
use Illuminate\Support\Facades\Storage;

// Generar automáticamente un ID único para el nombre de archivo
$path = Storage::putFile('photos', new File('/path/to/photo'));

// Especificar manualmente un nombre de archivo
$path = Storage::putFileAs('photos', new File('/path/to/photo'), 'photo.jpg');
```

Hay algunas cosas importantes que debes tener en cuenta sobre el método `putFile`. Ten en cuenta que solo especificamos un nombre de directorio y no un nombre de archivo. Por defecto, el método `putFile` generará un ID único que servirá como nombre de archivo. La extensión del archivo se determinará examinando el tipo MIME del archivo. El método `putFile` devolverá la ruta al archivo, para que puedas almacenar la ruta, incluido el nombre de archivo generado, en tu base de datos.

Los métodos `putFile` y `putFileAs` también aceptan un argumento para especificar la "visibilidad" del archivo almacenado. Esto es especialmente útil si almacenas el archivo en un disco en la nube como Amazon S3 y quieres que el archivo sea accesible públicamente mediante URL generadas:

```php
Storage::putFile('photos', new File('/path/to/photo'), 'public');
```

<a name="file-uploads"></a>
### Subida de archivos

En las aplicaciones web, uno de los casos de uso más comunes para almacenar archivos es almacenar archivos subidos por el usuario, como fotos y documentos. Laravel hace que almacenar archivos subidos sea muy sencillo utilizando el método `store` en una instancia de archivo subido. Llama al método `store` con la ruta en la que deseas almacenar el archivo subido:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;

class UserAvatarController extends Controller
{
    /**
     * Update the avatar for the user.
     */
    public function update(Request $request): string
    {
        $path = $request->file('avatar')->store('avatars');

        return $path;
    }
}
```

Hay algunas cosas importantes que debes tener en cuenta sobre este ejemplo. Ten en cuenta que solo especificamos un nombre de directorio, no un nombre de archivo. Por defecto, el método `store` generará un ID único que servirá como nombre de archivo. La extensión del archivo se determinará examinando el tipo MIME del archivo. El método `store` devolverá la ruta al archivo, para que puedas almacenar la ruta, incluido el nombre de archivo generado, en tu base de datos.

También puedes llamar al método `putFile` de la fachada `Storage` para realizar la misma operación de almacenamiento de archivos que el ejemplo anterior:

```php
$path = Storage::putFile('avatars', $request->file('avatar'));
```

<a name="specifying-a-file-name"></a>
#### Especificación de un nombre de archivo

Si no quieres que se asigne automáticamente un nombre de archivo a tu archivo almacenado, puedes utilizar el método `storeAs`, que recibe la ruta, el nombre de archivo y el disco (opcional) como argumentos:

```php
$path = $request->file('avatar')->storeAs(
    'avatars', $request->user()->id
);
```

También puedes utilizar el método `putFileAs` de la fachada `Storage`, que realizará la misma operación de almacenamiento de archivos que el ejemplo anterior:

```php
$path = Storage::putFileAs(
    'avatars', $request->file('avatar'), $request->user()->id
);
```

> [!WARNING]
> Nunca bases el argumento de nombre de archivo de `storeAs` o `putFileAs` en una entrada suministrada por el usuario. Un atacante podría suministrar un nombre como `shell.php`, lo que haría que el archivo almacenado se ejecutara como PHP si es accesible desde la web. Utiliza `hashName()` o un identificador generado por el sistema para el nombre de archivo almacenado, y conserva el nombre original por separado si necesitas mostrarlo.

> [!WARNING]
> Los caracteres Unicode no imprimibles y no válidos se eliminarán automáticamente de las rutas de archivo. Por lo tanto, puede que quieras sanear tus rutas de archivo antes de pasarlas a los métodos de almacenamiento de archivos de Laravel. Las rutas de archivo se normalizan utilizando el método `League\Flysystem\WhitespacePathNormalizer::normalizePath`.

<a name="specifying-a-disk"></a>
#### Especificación de un disco

Por defecto, el método `store` de este archivo subido utilizará tu disco por defecto. Si quieres especificar otro disco, pasa el nombre del disco como segundo argumento al método `store`:

```php
$path = $request->file('avatar')->store(
    'avatars/'.$request->user()->id, 's3'
);
```

Si utilizas el método `storeAs`, puedes pasar el nombre del disco como tercer argumento del método:

```php
$path = $request->file('avatar')->storeAs(
    'avatars',
    $request->user()->id,
    's3'
);
```

<a name="other-uploaded-file-information"></a>
#### Otra información sobre el archivo subido

Si quieres obtener el nombre y la extensión originales del archivo subido, puedes hacerlo utilizando los métodos `getClientOriginalName` y `getClientOriginalExtension`:

```php
$file = $request->file('avatar');

$name = $file->getClientOriginalName();
$extension = $file->getClientOriginalExtension();
```

Sin embargo, ten en cuenta que los métodos `getClientOriginalName` y `getClientOriginalExtension` se consideran inseguros, ya que el usuario malintencionado puede manipular el nombre de archivo y la extensión. Por este motivo, normalmente debes preferir los métodos `hashName` y `extension` para obtener el nombre y la extensión de la subida de archivo en cuestión:

```php
$file = $request->file('avatar');

$name = $file->hashName(); // Generar un nombre único y aleatorio
$extension = $file->extension(); // Determinar la extensión del archivo según su tipo MIME
```

<a name="file-visibility"></a>
### Visibilidad de archivos

En la integración de Laravel con Flysystem, la "visibilidad" es una abstracción de los permisos de archivo en múltiples plataformas. Los archivos pueden declararse `public` o `private`. Cuando un archivo se declara `public`, estás indicando que el archivo debe ser generalmente accesible para otros. Por ejemplo, cuando utilizas el driver S3, puedes recuperar URL para archivos `public`.

Puedes establecer la visibilidad al escribir el archivo mediante el método `put`:

```php
use Illuminate\Support\Facades\Storage;

Storage::put('file.jpg', $contents, 'public');
```

Si el archivo ya se ha almacenado, su visibilidad puede recuperarse y establecerse mediante los métodos `getVisibility` y `setVisibility`:

```php
$visibility = Storage::getVisibility('file.jpg');

Storage::setVisibility('file.jpg', 'public');
```

Al interactuar con archivos subidos, puedes utilizar los métodos `storePublicly` y `storePubliclyAs` para almacenar el archivo subido con visibilidad `public`:

```php
$path = $request->file('avatar')->storePublicly('avatars', 's3');

$path = $request->file('avatar')->storePubliclyAs(
    'avatars',
    $request->user()->id,
    's3'
);
```

<a name="image-manipulation"></a>
### Manipulación de imágenes

Si necesitas redimensionar, recortar o convertir una imagen subida antes de almacenarla, puedes utilizar las [funciones de manipulación de imágenes](/docs/{{version}}/images) de Laravel:

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->toWebp()
    ->storePublicly('avatars', 'public');
```

También puedes crear una instancia de imagen a partir de un archivo ya almacenado en uno de tus discos del sistema de archivos:

```php
$image = Storage::disk('public')->image('avatars/photo.jpg');
```

<a name="local-files-and-visibility"></a>
#### Archivos locales y visibilidad

Al utilizar el driver `local`, la [visibilidad](#file-visibility) `public` se traduce en permisos `0755` para directorios y permisos `0644` para archivos. Puedes modificar las asignaciones de permisos en el archivo de configuración `filesystems` de tu aplicación:

```php
'local' => [
    'driver' => 'local',
    'root' => storage_path('app'),
    'permissions' => [
        'file' => [
            'public' => 0644,
            'private' => 0600,
        ],
        'dir' => [
            'public' => 0755,
            'private' => 0700,
        ],
    ],
    'throw' => false,
],
```

<a name="deleting-files"></a>
## Eliminación de archivos

El método `delete` acepta un único nombre de archivo o un array de archivos para eliminar:

```php
use Illuminate\Support\Facades\Storage;

Storage::delete('file.jpg');

Storage::delete(['file.jpg', 'file2.jpg']);
```

Si es necesario, puedes especificar el disco desde el que debe eliminarse el archivo:

```php
use Illuminate\Support\Facades\Storage;

Storage::disk('s3')->delete('path/file.jpg');
```

<a name="directories"></a>
## Directorios

<a name="get-all-files-within-a-directory"></a>
#### Obtener todos los archivos dentro de un directorio

El método `files` devuelve un array de todos los archivos dentro de un directorio determinado. Si quieres recuperar una lista de todos los archivos dentro de un directorio determinado, incluidos los subdirectorios, puedes utilizar el método `allFiles`:

```php
use Illuminate\Support\Facades\Storage;

$files = Storage::files($directory);

$files = Storage::allFiles($directory);
```

<a name="get-all-directories-within-a-directory"></a>
#### Obtener todos los directorios dentro de un directorio

El método `directories` devuelve un array de todos los directorios dentro de un directorio determinado. Si quieres recuperar una lista de todos los directorios dentro de un directorio determinado, incluidos los subdirectorios, puedes utilizar el método `allDirectories`:

```php
$directories = Storage::directories($directory);

$directories = Storage::allDirectories($directory);
```

<a name="create-a-directory"></a>
#### Crear un directorio

El método `makeDirectory` creará el directorio indicado, incluidos los subdirectorios necesarios:

```php
Storage::makeDirectory($directory);
```

<a name="delete-a-directory"></a>
#### Eliminar un directorio

Por último, el método `deleteDirectory` puede utilizarse para eliminar un directorio y todos sus archivos:

```php
Storage::deleteDirectory($directory);
```

<a name="testing"></a>
## Pruebas

El método `fake` de la fachada `Storage` te permite generar fácilmente un disco falso que, combinado con las utilidades de generación de archivos de la clase `Illuminate\Http\UploadedFile`, simplifica enormemente la prueba de la subida de archivos. Por ejemplo:

```php tab=Pest
<?php

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

test('albums can be uploaded', function () {
    Storage::fake('photos');

    $response = $this->json('POST', '/photos', [
        UploadedFile::fake()->image('photo1.jpg'),
        UploadedFile::fake()->image('photo2.jpg')
    ]);

    // Comprobar que se almacenaron uno o más archivos
    Storage::disk('photos')->assertExists('photo1.jpg');
    Storage::disk('photos')->assertExists(['photo1.jpg', 'photo2.jpg']);

    // Assert one or more files were not stored...
    Storage::disk('photos')->assertMissing('missing.jpg');
    Storage::disk('photos')->assertMissing(['missing.jpg', 'non-existing.jpg']);

    // Comprobar que el número de archivos en un directorio dado coincide con el recuento esperado
    Storage::disk('photos')->assertCount('/wallpapers', 2);

    // Assert that a given directory is empty...
    Storage::disk('photos')->assertDirectoryEmpty('/wallpapers');

    // Assert that the disk contains no files...
    Storage::disk('photos')->assertEmpty();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_albums_can_be_uploaded(): void
    {
        Storage::fake('photos');

        $response = $this->json('POST', '/photos', [
            UploadedFile::fake()->image('photo1.jpg'),
            UploadedFile::fake()->image('photo2.jpg')
        ]);

        // Comprobar que se almacenaron uno o más archivos
        Storage::disk('photos')->assertExists('photo1.jpg');
        Storage::disk('photos')->assertExists(['photo1.jpg', 'photo2.jpg']);

        // Assert one or more files were not stored...
        Storage::disk('photos')->assertMissing('missing.jpg');
        Storage::disk('photos')->assertMissing(['missing.jpg', 'non-existing.jpg']);

        // Comprobar que el número de archivos en un directorio dado coincide con el recuento esperado
        Storage::disk('photos')->assertCount('/wallpapers', 2);

        // Assert that a given directory is empty...
        Storage::disk('photos')->assertDirectoryEmpty('/wallpapers');

        // Assert that the disk contains no files...
        Storage::disk('photos')->assertEmpty();
    }
}
```

Por defecto, el método `fake` eliminará todos los archivos de su directorio temporal. Si quieres conservar estos archivos, puedes utilizar el método "persistentFake" en su lugar. Para obtener más información sobre la prueba de la subida de archivos, puedes consultar la [información sobre la subida de archivos de la documentación de pruebas HTTP](/docs/{{version}}/http-tests#testing-file-uploads).

> [!WARNING]
> El método `image` requiere la [extensión GD](https://www.php.net/manual/en/book.image.php).

<a name="custom-filesystems"></a>
## Sistemas de archivos personalizados

La integración de Laravel con Flysystem proporciona compatibilidad con varios "drivers" de serie; sin embargo, Flysystem no se limita a estos y tiene adaptadores para muchos otros sistemas de almacenamiento. Puedes crear un driver personalizado si quieres utilizar uno de estos adaptadores adicionales en tu aplicación de Laravel.

Para definir un sistema de archivos personalizado necesitarás un adaptador de Flysystem. Añadamos un adaptador de Dropbox mantenido por la comunidad a nuestro proyecto:

```shell
composer require spatie/flysystem-dropbox
```

A continuación, puedes registrar el driver dentro del método `boot` de uno de los [proveedores de servicios](/docs/{{version}}/providers) de tu aplicación. Para lograrlo, debes utilizar el método `extend` de la fachada `Storage`:

```php
<?php

namespace App\Providers;

use Illuminate\Contracts\Foundation\Application;
use Illuminate\Filesystem\FilesystemAdapter;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\ServiceProvider;
use League\Flysystem\Filesystem;
use Spatie\Dropbox\Client as DropboxClient;
use Spatie\FlysystemDropbox\DropboxAdapter;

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
        Storage::extend('dropbox', function (Application $app, array $config) {
            $adapter = new DropboxAdapter(new DropboxClient(
                $config['authorization_token']
            ));

            return new FilesystemAdapter(
                new Filesystem($adapter, $config),
                $adapter,
                $config
            );
        });
    }
}
```

El primer argumento del método `extend` es el nombre del driver y el segundo es un closure que recibe las variables `$app` y `$config`. El closure debe devolver una instancia de `Illuminate\Filesystem\FilesystemAdapter`. La variable `$config` contiene los valores definidos en `config/filesystems.php` para el disco especificado.

Una vez que hayas creado y registrado el proveedor de servicios de la extensión, puedes utilizar el driver `dropbox` en tu archivo de configuración `config/filesystems.php`.
