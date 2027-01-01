# Manipulación de imágenes

- [Introducción](#introduction)
- [Instalación](#installation)
    - [Configuración](#configuration)
- [Lectura de imágenes](#reading-images)
    - [Archivos subidos](#uploaded-files)
    - [Archivos almacenados](#storage-files)
    - [Otras fuentes](#other-sources)
- [Manipulación de imágenes](#manipulating-images)
    - [Cambio de tamaño de imágenes](#resizing-images)
    - [Otras transformaciones](#other-transformations)
- [Codificación de imágenes](#encoding-images)
- [Almacenamiento de imágenes](#storing-images)
- [Inspección de imágenes](#inspecting-images)
- [Drivers de imágenes](#image-drivers)
    - [Drivers de imágenes personalizados](#custom-image-drivers)
    - [Transformaciones personalizadas](#custom-transformations)

<a name="introduction"></a>
## Introducción

Laravel proporciona una API fluida de manipulación de imágenes que te permite cambiar el tamaño, recortar, codificar y almacenar imágenes usando las mismas convenciones expresivas presentes en todo el framework. Las funciones de imagen de Laravel se basan en [Intervention Image](https://image.intervention.io/) y admiten las extensiones PHP GD e Imagick.

La API de imágenes es útil al trabajar con archivos subidos, archivos almacenados en [discos de sistema de archivos](/docs/{{version}}/filesystem) de Laravel, archivos locales, URL remotas o bytes de imagen sin procesar:

```php
use Illuminate\Support\Facades\Image;

$path = Image::fromStorage('avatars/photo.jpg', 'public')
    ->cover(400, 400)
    ->toWebp()
    ->quality(80)
    ->storePublicly('avatars', 'public');
```

> [!NOTE]
> La manipulación de imágenes puede consumir muchos recursos de CPU y memoria. Considera ejecutar cargas de trabajo grandes de procesamiento de imágenes en un [trabajo en cola](/docs/{{version}}/queues) en lugar de durante la solicitud HTTP que recibe la subida.

<a name="installation"></a>
## Instalación

Antes de usar las funciones de manipulación de imágenes de Laravel, instala el paquete Intervention Image mediante Composer:

```shell
composer require intervention/image:^4.0
```

También debes asegurarte de que tu instalación de PHP tenga instalada la extensión GD o Imagick, según el driver que vaya a usar tu aplicación.

<a name="configuration"></a>
### Configuración

El archivo de configuración de imágenes de Laravel se encuentra en `config/images.php`. Si tu aplicación no tiene un archivo de configuración `images`, puedes publicarlo usando el comando Artisan `config:publish`:

```shell
php artisan config:publish images
```

El archivo de configuración de imágenes te permite especificar el controlador de imágenes predeterminado de tu aplicación. También puedes especificar el controlador predeterminado usando la variable de entorno `IMAGE_DRIVER`. Los controladores admitidos son `gd` e `imagick`:

```ini
IMAGE_DRIVER=imagick
```

<a name="reading-images"></a>
## Lectura de imágenes

La fachada `Image` proporciona varios métodos para leer imágenes desde fuentes comunes. El contenido de la imagen se carga de forma diferida, por lo que normalmente la fuente no se lee hasta que la imagen se procesa o se solicitan sus bytes.

<a name="uploaded-files"></a>
### Archivos subidos

Puedes recuperar una imagen subida desde una solicitud entrante usando el método `image`. Este método devuelve una instancia de `Illuminate\Image\Image` para el archivo subido, o `null` si el archivo no está presente:

```php
use Illuminate\Http\Request;

Route::post('/avatar', function (Request $request) {
    $request->validate(['avatar' => ['required', 'image']]);

    $path = $request->image('avatar')
        ->cover(400, 400)
        ->toWebp()
        ->storePublicly('avatars', 'public');

    // ...
});
```

Alternativamente, puedes crear una instancia de imagen desde una instancia de `Illuminate\Http\UploadedFile` usando el método `fromUpload`:

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromUpload($request->file('avatar'));
```

Cuando se crea una imagen desde un archivo subido, puedes recuperar el archivo subido subyacente usando el método `file`:

```php
$file = $image->file();
```

<a name="storage-files"></a>
### Archivos almacenados

Puedes crear una instancia de imagen desde un archivo almacenado en uno de los [discos de sistema de archivos](/docs/{{version}}/filesystem) de tu aplicación usando el método `fromStorage`. El primer argumento es la ruta al archivo, mientras que el segundo argumento es el nombre del disco:

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromStorage('avatars/photo.jpg', disk: 'public');
```

También puedes crear instancias de imagen directamente desde una instancia de disco del sistema de archivos usando el método `image`:

```php
use Illuminate\Support\Facades\Storage;

$image = Storage::disk('public')->image('avatars/photo.jpg');
```

<a name="other-sources"></a>
### Otras fuentes

La facade `Image` también incluye métodos para crear instancias de imagen desde bytes sin procesar, rutas de archivos locales, URL remotas y cadenas codificadas en Base64:

```php
use Illuminate\Support\Facades\Image;

$image = Image::fromBytes($contents);
$image = Image::fromBase64($base64);
$image = Image::fromPath(storage_path('app/avatars/photo.jpg'));
$image = Image::fromUrl('https://example.com/photo.jpg');
```

<a name="manipulating-images"></a>
## Manipulación de imágenes

Las instancias de imagen son inmutables. Cada método de manipulación devuelve una nueva instancia de imagen con la transformación agregada a su flujo de procesamiento, lo que permite encadenar los métodos de forma fluida:

```php
$image = $request->image('avatar')
    ->orient()
    ->cover(400, 400)
    ->sharpen(10);
```

Las transformaciones se procesan en el orden en que se agregan al canal de procesamiento de la imagen y la imagen solo se codifica una vez al final.

<a name="resizing-images"></a>
### Cambio de tamaño de imágenes

El método `resize` cambia el tamaño de una imagen a las dimensiones dadas. Puedes proporcionar tanto un ancho como un alto, o proporcionar solo una dimensión usando argumentos con nombre:

```php
$image = $image->resize(800, 600);
$image = $image->resize(width: 800);
$image = $image->resize(height: 600);
```

El método `scale` reduce proporcionalmente una imagen para que se ajuste dentro de las dimensiones dadas. Este método nunca aumentará el tamaño de una imagen:

```php
$image = $image->scale(800, 600);
$image = $image->scale(width: 800);
$image = $image->scale(height: 600);
```

El método `cover` cambia el tamaño y recorta una imagen para cubrir completamente las dimensiones dadas:

```php
$image = $image->cover(400, 400);
```

El método `contain` cambia el tamaño de una imagen para que se ajuste dentro de las dimensiones dadas preservando la imagen completa. Si es necesario, el espacio vacío se rellenará usando el color de fondo opcional:

```php
$image = $image->contain(400, 400);
$image = $image->contain(400, 400, '#ffffff');
$image = $image->contain(400, 400, 'dominant');
```

Puedes especificar `dominant` como color de fondo para rellenar el espacio vacío usando el color dominante de la imagen.

Puedes recortar una imagen usando el método `crop`. Los dos primeros argumentos son el ancho y el alto deseados, y los argumentos tercero y cuarto, opcionales, especifican las coordenadas `x` e `y` del recorte:

```php
$image = $image->crop(300, 200);
$image = $image->crop(300, 200, x: 50, y: 25);
```

<a name="other-transformations"></a>
### Otras transformaciones

Laravel también proporciona una variedad de métodos adicionales de transformación de imágenes:

```php
$image = $image->orient();
$image = $image->rotate(90);
$image = $image->rotate(90, '#ffffff');
$image = $image->rotate(90, 'dominant');
$image = $image->blur(5);
$image = $image->grayscale();
$image = $image->sharpen(10);
$image = $image->flipVertically();
$image = $image->flipHorizontally();
```

El método `orient` rota la imagen según sus datos de orientación EXIF. El método `rotate` rota la imagen en el sentido de las agujas del reloj según el ángulo dado y acepta un color de fondo opcional. Los métodos `blur` y `sharpen` aceptan valores entre `0` y `100`.

<a name="conditional-transformations"></a>
#### Transformaciones condicionales

Las instancias de imagen admiten el trait `Conditionable` de Laravel, lo que te permite aplicar transformaciones condicionalmente usando los métodos `when` y `unless`:

```php
$image = $request->image('avatar')
    ->when($request->boolean('crop'), fn ($image) => $image->cover(400, 400))
    ->unless($request->boolean('preserve_format'), fn ($image) => $image->toWebp());
```

<a name="encoding-images"></a>
## Codificación de imágenes

De forma predeterminada, las imágenes procesadas se codifican usando su formato original. Sin embargo, puedes convertir la imagen a otro formato admitido antes de recuperarla o almacenarla:

```php
$image = $image->toWebp();
$image = $image->toJpg();
$image = $image->toJpeg();
$image = $image->toPng();
$image = $image->toGif();
$image = $image->toAvif();
$image = $image->toBmp();
```

Puedes usar el método `quality` para establecer la calidad de salida. La calidad se limitará entre `1` y `100`:

```php
$image = $image->toWebp()->quality(80);
```

El método `optimize` es un atajo práctico para convertir la imagen a un formato dado y establecer su calidad. De forma predeterminada, las imágenes se optimizan como imágenes WebP con una calidad de `70`:

```php
$image = $image->optimize();

$image = $image->optimize(format: 'jpg', quality: 85);
```

Puedes recuperar el contenido de la imagen procesada como una cadena de bytes, una cadena codificada en base64 o un URI de datos:

```php
$bytes = $image->toBytes();
$base64 = $image->toBase64();
$dataUri = $image->toDataUri();
```

Una instancia de imagen también puede convertirse a una cadena para recuperar un URI de datos:

```php
$dataUri = (string) $image;
```

<a name="storing-images"></a>
## Almacenamiento de imágenes

El método `store` almacena la imagen procesada en uno de los discos del sistema de archivos de tu aplicación. Al igual que con los archivos subidos, Laravel generará un nombre de archivo único y devolverá la ruta almacenada. El segundo argumento puede usarse para especificar el disco:

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->store(path: 'avatars');

$path = $request->image('avatar')
    ->cover(400, 400)
    ->store(path: 'avatars', disk: 's3');
```

Puedes usar el método `storeAs` para especificar el nombre del archivo almacenado:

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->storeAs(path: 'avatars', name: 'avatar.jpg', disk: 'public');
```

Los métodos `storePublicly` y `storePubliclyAs` almacenan la imagen con visibilidad `public`:

```php
$path = $request->image('avatar')
    ->cover(400, 400)
    ->storePublicly(path: 'avatars', disk: 'public');

$path = $request->image('avatar')
    ->cover(400, 400)
    ->storePubliclyAs(path: 'avatars', name: 'avatar.webp', disk: 'public');
```

Si la imagen no pudo almacenarse, los métodos de almacenamiento devuelven `false`.

<a name="inspecting-images"></a>
## Inspección de imágenes

Puedes recuperar el tipo MIME, la extensión, las dimensiones, el ancho, el alto y el color dominante de la imagen usando los siguientes métodos:

```php
$mimeType = $image->mimeType();
$extension = $image->extension();

[$width, $height] = $image->dimensions();
$width = $image->width();
$height = $image->height();

$dominantColor = $image->dominantColor();
```

Estos métodos operan sobre la imagen procesada. Por ejemplo, llamar a `width` después de `cover(400, 400)` devolverá `400`.

<a name="image-drivers"></a>
## Controladores de imágenes

<a name="custom-image-drivers"></a>
### Drivers de imágenes personalizados

El administrador de imágenes de Laravel extiende la clase base `Illuminate\Support\Manager` de Laravel. Esto significa que puedes registrar drivers de imágenes personalizados usando el método `extend` disponible en el administrador de imágenes y en la facade `Image`.

Los drivers de imágenes personalizados deben implementar la interfaz `Illuminate\Contracts\Image\Driver`. El método `process` recibe el contenido original de la imagen y el `Illuminate\Image\ImagePipeline` ordenado que debe aplicarse a la imagen, y debe devolver los bytes de la imagen procesada. El método `dimensions` debe devolver el ancho y el alto de la imagen, mientras que el método `dominantColor` debe devolver el color promedio de la imagen como una cadena hexadecimal:

```php
<?php

namespace App\Images;

use Illuminate\Contracts\Image\Driver;
use Illuminate\Image\ImagePipeline;

class VipsDriver implements Driver
{
    /**
     * Process the given image contents with the specified pipeline.
     */
    public function process(string $contents, ImagePipeline $pipeline): string
    {
        // Aplicar las transformaciones y opciones de salida de la canalización

        return $contents;
    }

    /**
     * Obtener las dimensiones del contenido de la imagen proporcionada
     */
    public function dimensions(string $contents): array
    {
        // Leer el ancho y el alto de la imagen

        return [0, 0];
    }

    /**
     * Obtener el color dominante (promedio) de la imagen como una cadena hexadecimal
     */
    public function dominantColor(string $contents): string
    {
        // Calculate the image's average color...

        return '#000000';
    }

    /**
     * Registrar un manejador de transformación
     */
    public function transformUsing(string $transformation, callable $callback): static
    {
        // Almacenar el manejador para que se pueda aplicar durante el procesamiento de la canalización

        return $this;
    }
}
```

Una vez que haya implementado su driver personalizado, puede registrarlo utilizando el método `extend` de la fachada `Image`. Normalmente, esto debe hacerse en el método `boot` de un proveedor de servicios. Si su aplicación utiliza trabajadores de cola, registre los drivers personalizados con `Image::resolved()` para que se vuelvan a aplicar después de que las instancias con ámbito se vacíen entre trabajos:


```php
use App\Images\VipsDriver;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\Facades\Image;
use Illuminate\Image\ImageManager;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Image::resolved(function (ImageManager $images) {
        $images->extend('vips', function (Application $app) {
            return new VipsDriver;
        });
    });
}
```

Después de registrar el driver, puedes usarlo para una imagen específica usando el método `using`:

```php
$image = $request->image('avatar')
    ->using('vips')
    ->cover(400, 400);
```

También puedes configurar un driver personalizado como driver de imágenes predeterminado de tu aplicación usando la opción `default` en el archivo de configuración `config/images.php` de tu aplicación o la variable de entorno `IMAGE_DRIVER`:

```ini
IMAGE_DRIVER=vips
```

<a name="custom-transformations"></a>
### Transformaciones personalizadas

Las aplicaciones y los paquetes pueden definir transformaciones personalizadas creando una clase que implemente el contrato `Illuminate\Contracts\Image\Transformation`. Las transformaciones personalizadas pueden agregarse luego a un canal de procesamiento de imágenes usando el método `transform`:

```php
<?php

namespace App\Images\Transformations;

use Illuminate\Contracts\Image\Transformation;

class Pixelate implements Transformation
{
    public function __construct(
        public readonly int $size,
    ) {
        //
    }
}
```

A continuación, registre un manejador para la transformación y el driver utilizando el método `transformUsing` de la fachada `Image`. Normalmente, esto debe hacerse en el método `boot` de un proveedor de servicios. Si su aplicación utiliza trabajadores de cola, registre los manejadores de transformación con `Image::resolved()` para que se vuelvan a aplicar después de que las instancias con ámbito se vacíen entre trabajos:

```php
use App\Images\Transformations\Pixelate;
use Illuminate\Image\ImageManager;
use Illuminate\Support\Facades\Image;
use Intervention\Image\Interfaces\ImageInterface;

Image::resolved(function (ImageManager $images) {
    $images->transformUsing('gd', Pixelate::class, function (ImageInterface $image, Pixelate $transformation) {
        return $image->pixelate($transformation->size);
    });
});
```

Una vez que el manejador de la transformación se haya registrado, puedes aplicar la transformación a una imagen:

```php
use App\Images\Transformations\Pixelate;

$image = $request->image('avatar')
    ->transform(new Pixelate(12))
    ->store('avatars');
```
