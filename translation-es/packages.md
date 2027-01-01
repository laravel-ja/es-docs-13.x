# Desarrollo de paquetes

- [Introducción](#introduction)
    - [Creación de un paquete](#creating-a-package)
    - [Una nota sobre las fachadas](#a-note-on-facades)
- [Descubrimiento de paquetes](#package-discovery)
- [Proveedores de servicios](#service-providers)
- [Recursos](#resources)
    - [Configuración](#configuration)
    - [Rutas](#routes)
    - [Migraciones](#migrations)
    - [Archivos de idioma](#language-files)
    - [Vistas](#views)
    - [Componentes de vista](#view-components)
    - [Comando Artisan "About"](#about-artisan-command)
- [Comandos](#commands)
    - [Comandos de optimización](#optimize-commands)
    - [Comandos de recarga](#reload-commands)
- [Recursos públicos](#public-assets)
- [Publicación de grupos de archivos](#publishing-file-groups)

<a name="introduction"></a>
## Introducción

Los paquetes son la principal manera de agregar funcionalidad a Laravel. Los paquetes pueden ser cualquier cosa, desde una excelente manera de trabajar con fechas como [Carbon](https://github.com/briannesbitt/Carbon) o un paquete que permite asociar archivos con modelos de Eloquent como [Laravel Media Library](https://github.com/spatie/laravel-medialibrary) de Spatie.

Existen diferentes tipos de paquetes. Algunos paquetes son independientes, es decir, funcionan con cualquier framework de PHP. Carbon y Pest son ejemplos de paquetes independientes. Cualquiera de estos paquetes puede usarse con Laravel requiriéndolo en tu archivo `composer.json`.

Por otro lado, otros paquetes están destinados específicamente para su uso con Laravel. Estos paquetes pueden tener rutas, controladores, vistas y configuración destinados específicamente a mejorar una aplicación de Laravel. Esta guía cubre principalmente el desarrollo de aquellos paquetes que son específicos de Laravel.

<a name="creating-a-package"></a>
### Creación de un paquete

La manera más sencilla de empezar a crear un nuevo paquete de Laravel es usar el [esqueleto oficial de paquetes de Laravel](https://github.com/laravel/package-skeleton). El esqueleto proporciona todo lo necesario para crear un paquete de Laravel, incluyendo un proveedor de servicios, pruebas mediante Pest, análisis estático mediante Larastan, formato de código mediante Pint y una aplicación de workbench para el desarrollo integral del paquete y las pruebas de extremo a extremo. Puedes crear un nuevo paquete usando el comando `package` de la [CLI del instalador de Laravel](/docs/{{version}}/installation#creating-a-laravel-project):

```shell
laravel package my-package
```

Un script interactivo de configuración personalizará el esqueleto para tu paquete, configurando tu espacio de nombres, proveedor de servicios y solo las funciones que necesitas, como archivos de configuración, rutas, vistas, traducciones, migraciones, recursos, comandos y una fachada.

<a name="a-note-on-facades"></a>
### Una nota sobre las fachadas

Al escribir una aplicación de Laravel, generalmente no importa si usas contratos o fachadas, ya que ambos proporcionan niveles esencialmente iguales de facilidad de prueba. Sin embargo, al escribir paquetes, tu paquete normalmente no tendrá acceso a todas las funciones auxiliares de prueba de Laravel. Si deseas poder escribir las pruebas de tu paquete como si el paquete estuviera instalado dentro de una aplicación típica de Laravel, puedes usar el paquete [Orchestral Testbench](https://github.com/orchestral/testbench).

<a name="package-discovery"></a>
## Descubrimiento de paquetes

El archivo `bootstrap/providers.php` de una aplicación de Laravel contiene la lista de proveedores de servicios que Laravel debe cargar. Sin embargo, en lugar de exigir a los usuarios que agreguen manualmente tu proveedor de servicios a la lista, puedes definir el proveedor en la sección `extra` del archivo `composer.json` de tu paquete para que Laravel lo cargue automáticamente. Además de los proveedores de servicios, también puedes enumerar cualquier [fachada](/docs/{{version}}/facades) que desees que se registre:

```json
"extra": {
    "laravel": {
        "providers": [
            "Barryvdh\\Debugbar\\ServiceProvider"
        ],
        "aliases": {
            "Debugbar": "Barryvdh\\Debugbar\\Facade"
        }
    }
},
```

Una vez que tu paquete haya sido configurado para el descubrimiento, Laravel registrará automáticamente sus proveedores de servicios y fachadas cuando se instale, lo que creará una experiencia de instalación cómoda para los usuarios de tu paquete.

<a name="opting-out-of-package-discovery"></a>
#### Cómo excluirse del descubrimiento de paquetes

Si eres el consumidor de un paquete y deseas desactivar el descubrimiento de paquetes para un paquete, puedes enumerar el nombre del paquete en la sección `extra` del archivo `composer.json` de tu aplicación:

```json
"extra": {
    "laravel": {
        "dont-discover": [
            "barryvdh/laravel-debugbar"
        ]
    }
},
```

Puedes desactivar el descubrimiento de paquetes para todos los paquetes usando el carácter `*` dentro de la directiva `dont-discover` de tu aplicación:

```json
"extra": {
    "laravel": {
        "dont-discover": [
            "*"
        ]
    }
},
```

<a name="service-providers"></a>
## Proveedores de servicios

[Los proveedores de servicios](/docs/{{version}}/providers) son el punto de conexión entre tu paquete y Laravel. Un proveedor de servicios es responsable de enlazar elementos en el [contenedor de servicios](/docs/{{version}}/container) de Laravel e informar a Laravel dónde cargar los recursos del paquete, como vistas, configuración y archivos de idioma.

Un proveedor de servicios extiende la clase `Illuminate\Support\ServiceProvider` y contiene dos métodos: `register` y `boot`. La clase base `ServiceProvider` se encuentra en el paquete Composer `illuminate/support`, que debes agregar a las dependencias de tu propio paquete. Para obtener más información sobre la estructura y el propósito de los proveedores de servicios, consulta [su documentación](/docs/{{version}}/providers).

<a name="resources"></a>
## Recursos

<a name="configuration"></a>
### Configuración

Normalmente, deberás publicar el archivo de configuración de tu paquete en el directorio `config` de la aplicación. Esto permitirá a los usuarios de tu paquete sobrescribir fácilmente tus opciones de configuración predeterminadas. Para permitir que tus archivos de configuración se publiquen, llama al método `publishes` desde el método `boot` de tu proveedor de servicios:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../config/courier.php' => config_path('courier.php'),
    ]);
}
```

Ahora, cuando los usuarios de tu paquete ejecuten el comando `vendor:publish` de Laravel, tu archivo se copiará a la ubicación de publicación especificada. Una vez que tu configuración se haya publicado, sus valores se podrán obtener como cualquier otro archivo de configuración:

```php
$value = config('courier.option');
```

> [!WARNING]
> No debes definir closures en tus archivos de configuración. No se pueden serializar correctamente cuando los usuarios ejecuten el comando Artisan `config:cache`.

<a name="default-package-configuration"></a>
#### Configuración predeterminada del paquete

También puedes fusionar tu propio archivo de configuración del paquete con la copia publicada de la aplicación. Esto permitirá a tus usuarios definir solo las opciones que realmente desean sobrescribir en la copia publicada del archivo de configuración. Para fusionar los valores del archivo de configuración, usa el método `mergeConfigFrom` dentro del método `register` de tu proveedor de servicios.

El método `mergeConfigFrom` acepta la ruta a tu archivo de configuración del paquete como su primer argumento y el nombre de la copia de la aplicación del archivo de configuración como su segundo argumento:

```php
/**
 * Register any package services.
 */
public function register(): void
{
    $this->mergeConfigFrom(
        __DIR__.'/../config/courier.php', 'courier'
    );
}
```

> [!WARNING]
> Este método solo fusiona el primer nivel del arreglo de configuración. Si tus usuarios definen parcialmente un arreglo de configuración multidimensional, las opciones faltantes no se fusionarán.

<a name="routes"></a>
### Rutas

Si tu paquete contiene rutas, puedes cargarlas usando el método `loadRoutesFrom`. Este método determinará automáticamente si las rutas de la aplicación están en caché y no cargará tu archivo de rutas si las rutas ya están en caché:

```php
/**
 * Inicializar los servicios de cualquier paquete
 */
public function boot(): void
{
    $this->loadRoutesFrom(__DIR__.'/../routes/web.php');
}
```

<a name="migrations"></a>
### Migraciones

Si tu paquete contiene [migraciones de base de datos](/docs/{{version}}/migrations), puedes usar el método `publishesMigrations` para informar a Laravel que el directorio o archivo dado contiene migraciones. Cuando Laravel publique las migraciones, actualizará automáticamente la marca de tiempo dentro de su nombre de archivo para reflejar la fecha y hora actuales:

```php
/**
 * Inicializar los servicios de cualquier paquete
 */
public function boot(): void
{
    $this->publishesMigrations([
        __DIR__.'/../database/migrations' => database_path('migrations'),
    ]);
}
```

<a name="language-files"></a>
### Archivos de idioma

Si tu paquete contiene [archivos de idioma](/docs/{{version}}/localization), puedes usar el método `loadTranslationsFrom` para informar a Laravel cómo cargarlos. Por ejemplo, si tu paquete se llama `courier`, debes agregar lo siguiente al método `boot` de tu proveedor de servicios:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadTranslationsFrom(__DIR__.'/../lang', 'courier');
}
```

Las líneas de traducción del paquete se referencian usando la convención de sintaxis `package::file.line`. Por lo tanto, puedes cargar la línea `welcome` del paquete `courier` desde el archivo `messages` de la siguiente manera:

```php
echo trans('courier::messages.welcome');
```

Puedes registrar archivos de traducción JSON para tu paquete usando el método `loadJsonTranslationsFrom`. Este método acepta la ruta al directorio que contiene los archivos de traducción JSON de tu paquete:

```php
/**
 * Inicializar los servicios de cualquier paquete
 */
public function boot(): void
{
    $this->loadJsonTranslationsFrom(__DIR__.'/../lang');
}
```

<a name="publishing-language-files"></a>
#### Publicación de archivos de idioma

Si deseas publicar los archivos de idioma de tu paquete en el directorio `lang/vendor` de la aplicación, puedes usar el método `publishes` del proveedor de servicios. El método `publishes` acepta un arreglo de rutas del paquete y sus ubicaciones de publicación deseadas. Por ejemplo, para publicar los archivos de idioma del paquete `courier`, puedes hacer lo siguiente:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadTranslationsFrom(__DIR__.'/../lang', 'courier');

    $this->publishes([
        __DIR__.'/../lang' => $this->app->langPath('vendor/courier'),
    ]);
}
```

Ahora, cuando los usuarios de tu paquete ejecuten el comando Artisan `vendor:publish` de Laravel, los archivos de idioma de tu paquete se publicarán en la ubicación de publicación especificada.

<a name="views"></a>
### Vistas

Para registrar las [vistas](/docs/{{version}}/views) de tu paquete en Laravel, debes decirle a Laravel dónde se encuentran las vistas. Puedes hacer esto usando el método `loadViewsFrom` del proveedor de servicios. El método `loadViewsFrom` acepta dos argumentos: la ruta a tus plantillas de vista y el nombre de tu paquete. Por ejemplo, si el nombre de tu paquete es `courier`, agregarías lo siguiente al método `boot` de tu proveedor de servicios:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->loadViewsFrom(__DIR__.'/../resources/views', 'courier');
}
```

Las vistas del paquete se referencian usando la convención de sintaxis `package::view`. Por lo tanto, una vez que la ruta de tu vista esté registrada en un proveedor de servicios, puedes cargar la vista `dashboard` del paquete `courier` de la siguiente manera:

```php
Route::get('/dashboard', function () {
    return view('courier::dashboard');
});
```

<a name="overriding-package-views"></a>
#### Sobrescritura de vistas del paquete

Cuando usas el método `loadViewsFrom`, Laravel en realidad registra dos ubicaciones para tus vistas: el directorio `resources/views/vendor` de la aplicación y el directorio que tú especificas. Por lo tanto, usando el paquete `courier` como ejemplo, Laravel primero verificará si el desarrollador ha colocado una versión personalizada de la vista en el directorio `resources/views/vendor/courier`. Luego, si la vista no ha sido personalizada, Laravel buscará en el directorio de vistas del paquete que especificaste en tu llamada a `loadViewsFrom`. Esto facilita que los usuarios del paquete personalicen / sobrescriban las vistas de tu paquete.

<a name="publishing-views"></a>
#### Publicación de vistas

Si deseas que tus vistas estén disponibles para su publicación en el directorio `resources/views/vendor` de la aplicación, puedes usar el método `publishes` del proveedor de servicios. El método `publishes` acepta un arreglo de rutas de vistas del paquete y sus ubicaciones de publicación deseadas:

```php
/**
 * Bootstrap the package services.
 */
public function boot(): void
{
    $this->loadViewsFrom(__DIR__.'/../resources/views', 'courier');

    $this->publishes([
        __DIR__.'/../resources/views' => resource_path('views/vendor/courier'),
    ]);
}
```

Ahora, cuando los usuarios de tu paquete ejecuten el comando Artisan `vendor:publish` de Laravel, tus vistas se copiarán a la ubicación de publicación especificada.

<a name="view-components"></a>
### Componentes de vista

Si estás creando un paquete que utiliza componentes de Blade o colocando componentes en directorios no convencionales, deberás registrar manualmente la clase de tu componente y su alias de etiqueta HTML para que Laravel sepa dónde encontrar el componente. Normalmente debes registrar tus componentes en el método `boot` del proveedor de servicios de tu paquete:

```php
use Illuminate\Support\Facades\Blade;
use VendorPackage\View\Components\AlertComponent;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::component('package-alert', AlertComponent::class);
}
```

Una vez que tu componente haya sido registrado, se podrá renderizar usando su alias de etiqueta:

```blade
<x-package-alert/>
```

<a name="autoloading-package-components"></a>
#### Carga automática de componentes del paquete

Como alternativa, puedes usar el método `componentNamespace` para cargar automáticamente las clases de componentes por convención. Por ejemplo, un paquete `Nightshade` podría tener componentes `Calendar` y `ColorPicker` que residen dentro del espacio de nombres `Nightshade\Views\Components`:

```php
use Illuminate\Support\Facades\Blade;

/**
 * Inicializar los servicios de tu paquete
 */
public function boot(): void
{
    Blade::componentNamespace('Nightshade\\Views\\Components', 'nightshade');
}
```

Esto permitirá el uso de componentes del paquete por su espacio de nombres del proveedor usando la sintaxis `package-name::`:

```blade
<x-nightshade::calendar />
<x-nightshade::color-picker />
```

Blade detectará automáticamente la clase vinculada a este componente convirtiendo el nombre del componente a PascalCase. Los subdirectorios también son compatibles usando la notación de puntos.

<a name="anonymous-components"></a>
#### Componentes anónimos

Si tu paquete contiene componentes anónimos, deben colocarse dentro de un directorio `components` del directorio "views" de tu paquete (como se especifica en el [método loadViewsFrom](#views)). Luego, puedes renderizarlos anteponiendo al nombre del componente el espacio de nombres de vista del paquete:

```blade
<x-courier::alert />
```

<a name="about-artisan-command"></a>
### Comando Artisan "About"

El comando Artisan `about` integrado de Laravel proporciona una sinopsis del entorno y la configuración de la aplicación. Los paquetes pueden agregar información adicional a la salida de este comando a través de la clase `AboutCommand`. Normalmente, esta información se puede agregar desde el método `boot` del proveedor de servicios de tu paquete:

```php
use Illuminate\Foundation\Console\AboutCommand;

/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    AboutCommand::add('My Package', fn () => ['Version' => '1.0.0']);
}
```

<a name="commands"></a>
## Comandos

Para registrar los comandos Artisan de tu paquete en Laravel, puedes usar el método `commands`. Este método espera un arreglo de nombres de clase de comandos. Una vez que los comandos se hayan registrado, puedes ejecutarlos usando la [CLI de Artisan](/docs/{{version}}/artisan):

```php
use Courier\Console\Commands\InstallCommand;
use Courier\Console\Commands\NetworkCommand;

/**
 * Inicializar los servicios de cualquier paquete
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->commands([
            InstallCommand::class,
            NetworkCommand::class,
        ]);
    }
}
```

<a name="optimize-commands"></a>
### Comandos de optimización

El [comando optimize](/docs/{{version}}/deployment#optimization) de Laravel almacena en caché la configuración, los eventos, las rutas y las vistas de la aplicación. Usando el método `optimizes`, puedes registrar tus propios comandos Artisan del paquete que deben invocarse cuando se ejecuten los comandos `optimize` y `optimize:clear`:

```php
/**
 * Inicializar los servicios de cualquier paquete
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->optimizes(
            optimize: 'package:optimize',
            clear: 'package:clear-optimizations',
        );
    }
}
```

<a name="reload-commands"></a>
### Comandos de recarga

El [comando reload](/docs/{{version}}/deployment#reloading-services) de Laravel termina cualquier servicio en ejecución para que puedan ser reiniciados automáticamente por un monitor de procesos del sistema. Usando el método `reloads`, puedes registrar tus propios comandos Artisan del paquete que deben invocarse cuando se ejecute el comando `reload`:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    if ($this->app->runningInConsole()) {
        $this->reloads('package:reload');
    }
}
```

<a name="public-assets"></a>
## Recursos públicos

Tu paquete puede tener recursos como JavaScript, CSS e imágenes. Para publicar estos recursos en el directorio `public` de la aplicación, usa el método `publishes` del proveedor de servicios. En este ejemplo, también agregaremos una etiqueta de grupo de recursos `public`, que se puede usar para publicar fácilmente grupos de recursos relacionados:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../public' => public_path('vendor/courier'),
    ], 'public');
}
```

Ahora, cuando los usuarios de tu paquete ejecuten el comando `vendor:publish`, tus recursos se copiarán a la ubicación de publicación especificada. Dado que los usuarios normalmente necesitarán sobrescribir los recursos cada vez que se actualice el paquete, pueden usar la marca `--force`:

```shell
php artisan vendor:publish --tag=public --force
```

<a name="publishing-file-groups"></a>
## Publicación de grupos de archivos

Es posible que desees publicar grupos de recursos y recursos del paquete por separado. Por ejemplo, es posible que desees permitir a tus usuarios publicar los archivos de configuración de tu paquete sin verse obligados a publicar los recursos de tu paquete. Puedes hacer esto "etiquetándolos" cuando llames al método `publishes` desde un proveedor de servicios del paquete. Por ejemplo, usemos etiquetas para definir dos grupos de publicación para el paquete `courier` (`courier-config` y `courier-migrations`) en el método `boot` del proveedor de servicios del paquete:

```php
/**
 * Bootstrap any package services.
 */
public function boot(): void
{
    $this->publishes([
        __DIR__.'/../config/package.php' => config_path('package.php')
    ], 'courier-config');

    $this->publishesMigrations([
        __DIR__.'/../database/migrations/' => database_path('migrations')
    ], 'courier-migrations');
}
```

Ahora tus usuarios pueden publicar estos grupos por separado haciendo referencia a su etiqueta cuando ejecuten el comando `vendor:publish`:

```shell
php artisan vendor:publish --tag=courier-config
```

Tus usuarios también pueden publicar todos los archivos publicables definidos por el proveedor de servicios de tu paquete usando la marca `--provider`:

```shell
php artisan vendor:publish --provider="Your\Package\ServiceProvider"
```
