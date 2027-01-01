# Laravel Dusk

- [Introducción](#introduction)
- [Instalación](#installation)
    - [Administración de instalaciones de ChromeDriver](#managing-chromedriver-installations)
    - [Uso de otros navegadores](#using-other-browsers)
- [Primeros pasos](#getting-started)
    - [Generación de pruebas](#generating-tests)
    - [Restablecimiento de la base de datos después de cada prueba](#resetting-the-database-after-each-test)
    - [Ejecución de pruebas](#running-tests)
    - [Gestión del entorno](#environment-handling)
- [Conceptos básicos del navegador](#browser-basics)
    - [Creación de navegadores](#creating-browsers)
    - [Navegación](#navigation)
    - [Redimensionamiento de ventanas del navegador](#resizing-browser-windows)
    - [Macros del navegador](#browser-macros)
    - [Autenticación](#authentication)
    - [Cookies](#cookies)
    - [Ejecución de JavaScript](#executing-javascript)
    - [Toma de una captura de pantalla](#taking-a-screenshot)
    - [Almacenamiento de la salida de la consola en disco](#storing-console-output-to-disk)
    - [Almacenamiento del código fuente de la página en disco](#storing-page-source-to-disk)
- [Interacción con elementos](#interacting-with-elements)
    - [Selectores de Dusk](#dusk-selectors)
    - [Texto, valores y atributos](#text-values-and-attributes)
    - [Interacción con formularios](#interacting-with-forms)
    - [Adjuntar archivos](#attaching-files)
    - [Presionar botones](#pressing-buttons)
    - [Hacer clic en enlaces](#clicking-links)
    - [Uso del teclado](#using-the-keyboard)
    - [Uso del mouse](#using-the-mouse)
    - [Diálogos de JavaScript](#javascript-dialogs)
    - [Interacción con marcos en línea](#interacting-with-iframes)
    - [Delimitación de selectores](#scoping-selectors)
    - [Espera de elementos](#waiting-for-elements)
    - [Desplazamiento de un elemento hasta dejarlo en vista](#scrolling-an-element-into-view)
- [Aserciones disponibles](#available-assertions)
- [Páginas](#pages)
    - [Generación de páginas](#generating-pages)
    - [Configuración de páginas](#configuring-pages)
    - [Navegación a páginas](#navigating-to-pages)
    - [Selectores abreviados](#shorthand-selectors)
    - [Métodos de página](#page-methods)
- [Componentes](#components)
    - [Generación de componentes](#generating-components)
    - [Uso de componentes](#using-components)
- [Integración continua](#continuous-integration)
    - [Heroku CI](#running-tests-on-heroku-ci)
    - [Travis CI](#running-tests-on-travis-ci)
    - [GitHub Actions](#running-tests-on-github-actions)
    - [Chipper CI](#running-tests-on-chipper-ci)

<a name="introduction"></a>
## Introducción

> [!WARNING]
> [Pest 4](https://pestphp.com/) ahora incluye pruebas automatizadas de navegador, que ofrecen mejoras significativas de rendimiento y usabilidad en comparación con Laravel Dusk. Para proyectos nuevos, recomendamos utilizar Pest para las pruebas de navegador.

[Laravel Dusk](https://github.com/laravel/dusk) proporciona una API expresiva y fácil de usar para la automatización y las pruebas de navegador. De forma predeterminada, Dusk no requiere que instale JDK ni Selenium en su equipo local. En su lugar, Dusk usa una instalación independiente de [ChromeDriver](https://sites.google.com/chromium.org/driver). Sin embargo, puede utilizar libremente cualquier otro controlador compatible con Selenium que desee.

<a name="installation"></a>
## Instalación

Para empezar, debe instalar [Google Chrome](https://www.google.com/chrome) y agregar la dependencia de Composer `laravel/dusk` a su proyecto:

```shell
composer require laravel/dusk --dev
```

> [!WARNING]
> Si está registrando manualmente el proveedor de servicios de Dusk, **nunca** debe registrarlo en su entorno de producción, ya que hacerlo podría permitir que cualquier usuario se autentique en su aplicación.

Después de instalar el paquete Dusk, ejecute el comando de Artisan `dusk:install`. El comando `dusk:install` creará un directorio `tests/Browser`, una prueba de Dusk de ejemplo e instalará el binario de Chrome Driver para su sistema operativo:

```shell
php artisan dusk:install
```

El siguiente paso es establecer la variable de entorno `APP_URL` en el archivo `.env` de su aplicación. Este valor debe coincidir con la URL que utiliza para acceder a su aplicación en un navegador.

> [!NOTE]
> Si está utilizando [Laravel Sail](/docs/{{version}}/sail) para administrar su entorno de desarrollo local, consulte también la documentación de Sail sobre [configurar y ejecutar pruebas de Dusk](/docs/{{version}}/sail#laravel-dusk).

<a name="managing-chromedriver-installations"></a>
### Administración de instalaciones de ChromeDriver

Si desea instalar una versión de ChromeDriver diferente de la que instala Laravel Dusk mediante el comando `dusk:install`, puede utilizar el comando `dusk:chrome-driver`:

```shell
# Install the latest version of ChromeDriver for your OS...
php artisan dusk:chrome-driver

# Install a given version of ChromeDriver for your OS...
php artisan dusk:chrome-driver 86

# Install a given version of ChromeDriver for all supported OSs...
php artisan dusk:chrome-driver --all

# Install the version of ChromeDriver that matches the detected version of Chrome / Chromium for your OS...
php artisan dusk:chrome-driver --detect
```

> [!WARNING]
> Dusk requiere que los binarios `chromedriver` sean ejecutables. Si tiene problemas para ejecutar Dusk, debe asegurarse de que los binarios sean ejecutables utilizando el siguiente comando: `chmod -R 0755 vendor/laravel/dusk/bin/`.

<a name="using-other-browsers"></a>
### Uso de otros navegadores

De forma predeterminada, Dusk utiliza Google Chrome y una instalación independiente de [ChromeDriver](https://sites.google.com/chromium.org/driver) para ejecutar sus pruebas de navegador. Sin embargo, puede iniciar su propio servidor de Selenium y ejecutar sus pruebas en cualquier navegador que desee.

Para empezar, abra su archivo `tests/DuskTestCase.php`, que es el caso de prueba base de Dusk para su aplicación. Dentro de este archivo, puede eliminar la llamada al método `startChromeDriver`. Esto evitará que Dusk inicie ChromeDriver automáticamente:

```php
/**
 * Prepare for Dusk test execution.
 *
 * @beforeClass
 */
public static function prepare(): void
{
    // static::startChromeDriver();
}
```

A continuación, puede modificar el método `driver` para conectarse a la URL y el puerto de su elección. Además, puede modificar las "capacidades deseadas" que deben pasarse al WebDriver:

```php
use Facebook\WebDriver\Remote\RemoteWebDriver;

/**
 * Crear la instancia de RemoteWebDriver
 */
protected function driver(): RemoteWebDriver
{
    return RemoteWebDriver::create(
        'http://localhost:4444/wd/hub', DesiredCapabilities::phantomjs()
    );
}
```

<a name="getting-started"></a>
## Primeros pasos

<a name="generating-tests"></a>
### Generación de pruebas

Para generar una prueba de Dusk, utilice el comando de Artisan `dusk:make`. La prueba generada se colocará en el directorio `tests/Browser`:

```shell
php artisan dusk:make LoginTest
```

<a name="resetting-the-database-after-each-test"></a>
### Restablecimiento de la base de datos después de cada prueba

La mayoría de las pruebas que escriba interactuarán con páginas que recuperan datos de la base de datos de su aplicación; sin embargo, sus pruebas de Dusk nunca deben utilizar el trait `RefreshDatabase`. El trait `RefreshDatabase` aprovecha las transacciones de la base de datos, que no serán aplicables ni estarán disponibles entre solicitudes HTTP. En su lugar, tiene dos opciones: el trait `DatabaseMigrations` y el trait `DatabaseTruncation`.

<a name="reset-migrations"></a>
#### Uso de migraciones de la base de datos

El trait `DatabaseMigrations` ejecutará las migraciones de su base de datos antes de cada prueba. Sin embargo, eliminar y volver a crear las tablas de su base de datos para cada prueba suele ser más lento que truncar las tablas:

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\DatabaseMigrations;

pest()->use(DatabaseMigrations::class);

//
```

```php tab=PHPUnit
<?php

namespace Tests\Browser;

use Illuminate\Foundation\Testing\DatabaseMigrations;
use Laravel\Dusk\Browser;
use Tests\DuskTestCase;

class ExampleTest extends DuskTestCase
{
    use DatabaseMigrations;

    //
}
```

> [!WARNING]
> Las bases de datos SQLite en memoria no pueden utilizarse al ejecutar pruebas de Dusk. Dado que el navegador se ejecuta dentro de su propio proceso, no podrá acceder a las bases de datos en memoria de otros procesos.

<a name="reset-truncation"></a>
#### Uso del truncamiento de la base de datos

El trait `DatabaseTruncation` migrará su base de datos en la primera prueba para garantizar que las tablas de su base de datos se hayan creado correctamente. Sin embargo, en las pruebas posteriores, las tablas de la base de datos simplemente se truncarán, lo que proporciona una mejora de velocidad frente a volver a ejecutar todas las migraciones de su base de datos:

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\DatabaseTruncation;

pest()->use(DatabaseTruncation::class);

//
```

```php tab=PHPUnit
<?php

namespace Tests\Browser;

use App\Models\User;
use Illuminate\Foundation\Testing\DatabaseTruncation;
use Laravel\Dusk\Browser;
use Tests\DuskTestCase;

class ExampleTest extends DuskTestCase
{
    use DatabaseTruncation;

    //
}
```

De forma predeterminada, este trait truncará todas las tablas excepto la tabla `migrations`. Si desea personalizar las tablas que deben truncarse, puede definir una propiedad `$tablesToTruncate` en su clase de prueba:

> [!NOTE]
> Si está utilizando Pest, debe definir propiedades o métodos en la clase base `DuskTestCase` o en cualquier clase de la que extienda su archivo de prueba.

```php
/**
 * Indicates which tables should be truncated.
 *
 * @var array
 */
protected $tablesToTruncate = ['users'];
```

Como alternativa, puede definir una propiedad `$exceptTables` en su clase de prueba para especificar qué tablas deben excluirse del truncamiento:

```php
/**
 * Indicates which tables should be excluded from truncation.
 *
 * @var array
 */
protected $exceptTables = ['users'];
```

Para especificar las conexiones de la base de datos cuyas tablas deben truncarse, puede definir una propiedad `$connectionsToTruncate` en su clase de prueba:

```php
/**
 * Indicates which connections should have their tables truncated.
 *
 * @var array
 */
protected $connectionsToTruncate = ['mysql'];
```

Si desea ejecutar código antes o después de que se realice el truncamiento de la base de datos, puede definir métodos `beforeTruncatingDatabase` o `afterTruncatingDatabase` en su clase de prueba:

```php
/**
 * Perform any work that should take place before the database has started truncating.
 */
protected function beforeTruncatingDatabase(): void
{
    //
}

/**
 * Realizar cualquier trabajo que deba llevarse a cabo después de que la base de datos haya terminado de truncarse
 */
protected function afterTruncatingDatabase(): void
{
    //
}
```

<a name="running-tests"></a>
### Ejecución de pruebas

Para ejecutar sus pruebas de navegador, ejecute el comando de Artisan `dusk`:

```shell
php artisan dusk
```

Si tuvo fallas en las pruebas la última vez que ejecutó el comando `dusk`, puede ahorrar tiempo volviendo a ejecutar primero las pruebas que fallaron utilizando el comando `dusk:fails`:

```shell
php artisan dusk:fails
```

El comando `dusk` acepta cualquier argumento que normalmente acepte el ejecutor de pruebas de Pest/PHPUnit, como permitirle ejecutar solo las pruebas de un [grupo](https://docs.phpunit.de/en/10.5/annotations.html#group) determinado:

```shell
php artisan dusk --group=foo
```

> [!NOTE]
> Si está utilizando [Laravel Sail](/docs/{{version}}/sail) para administrar su entorno de desarrollo local, consulte la documentación de Sail sobre [configurar y ejecutar pruebas de Dusk](/docs/{{version}}/sail#laravel-dusk).

<a name="manually-starting-chromedriver"></a>
#### Inicio manual de ChromeDriver

De forma predeterminada, Dusk intentará iniciar ChromeDriver automáticamente. Si esto no funciona en su sistema en particular, puede iniciar ChromeDriver manualmente antes de ejecutar el comando `dusk`. Si elige iniciar ChromeDriver manualmente, debe comentar la siguiente línea de su archivo `tests/DuskTestCase.php`:

```php
/**
 * Prepare for Dusk test execution.
 *
 * @beforeClass
 */
public static function prepare(): void
{
    // static::startChromeDriver();
}
```

Además, si inicia ChromeDriver en un puerto distinto de 9515, debe modificar el método `driver` de la misma clase para reflejar el puerto correcto:

```php
use Facebook\WebDriver\Remote\RemoteWebDriver;

/**
 * Crear la instancia de RemoteWebDriver
 */
protected function driver(): RemoteWebDriver
{
    return RemoteWebDriver::create(
        'http://localhost:9515', DesiredCapabilities::chrome()
    );
}
```

<a name="environment-handling"></a>
### Gestión del entorno

Para hacer que Dusk utilice su propio archivo de entorno al ejecutar pruebas, cree un archivo `.env.dusk.{environment}` en la raíz de su proyecto. Por ejemplo, si va a ejecutar el comando `dusk` desde el entorno `local`, debe crear un archivo `.env.dusk.local`.

Al ejecutar las pruebas, Dusk hará una copia de seguridad de su archivo `.env` y cambiará el nombre de su archivo de entorno de Dusk a `.env`. Una vez finalizadas las pruebas, restaurará el archivo `.env`.

<a name="browser-basics"></a>
## Conceptos básicos del navegador

<a name="creating-browsers"></a>
### Creación de navegadores

Para empezar, escriba una prueba que verifique que puede iniciar sesión en su aplicación. Después de generar una prueba, puede modificarla para navegar a la página de inicio de sesión, ingresar algunas credenciales y hacer clic en el botón "Login". Para crear una instancia del navegador, puede llamar al método `browse` dentro de su prueba de Dusk:

```php tab=Pest
<?php

use App\Models\User;
use Illuminate\Foundation\Testing\DatabaseMigrations;

pest()->use(DatabaseMigrations::class);

test('basic example', function () {
    $user = User::factory()->create([
        'email' => 'taylor@laravel.com',
    ]);

    $this->browse(function (Browser $browser) use ($user) {
        $browser->visit('/login')
            ->type('email', $user->email)
            ->type('password', 'password')
            ->press('Login')
            ->assertPathIs('/home');
    });
});
```

```php tab=PHPUnit
<?php

namespace Tests\Browser;

use App\Models\User;
use Illuminate\Foundation\Testing\DatabaseMigrations;
use Laravel\Dusk\Browser;
use Tests\DuskTestCase;

class ExampleTest extends DuskTestCase
{
    use DatabaseMigrations;

    /**
     * A basic browser test example.
     */
    public function test_basic_example(): void
    {
        $user = User::factory()->create([
            'email' => 'taylor@laravel.com',
        ]);

        $this->browse(function (Browser $browser) use ($user) {
            $browser->visit('/login')
                ->type('email', $user->email)
                ->type('password', 'password')
                ->press('Login')
                ->assertPathIs('/home');
        });
    }
}
```

Como puede ver en el ejemplo anterior, el método `browse` acepta un closure. Dusk pasará automáticamente una instancia del navegador a este closure, y es el objeto principal utilizado para interactuar con su aplicación y hacer aserciones sobre ella.

<a name="creating-multiple-browsers"></a>
#### Creación de varios navegadores

En ocasiones puede necesitar varios navegadores para realizar correctamente una prueba. Por ejemplo, puede necesitar varios navegadores para probar una pantalla de chat que interactúa con websockets. Para crear varios navegadores, simplemente agregue más parámetros de navegador a la firma de la clausura que se pasa al método `browse`:

```php
$this->browse(function (Browser $first, Browser $second) {
    $first->loginAs(User::find(1))
        ->visit('/home')
        ->waitForText('Message');

    $second->loginAs(User::find(2))
        ->visit('/home')
        ->waitForText('Message')
        ->type('message', 'Hey Taylor')
        ->press('Send');

    $first->waitForText('Hey Taylor')
        ->assertSee('Jeffrey Way');
});
```

<a name="navigation"></a>
### Navegación

El método `visit` puede utilizarse para navegar a una URI determinada dentro de su aplicación:

```php
$browser->visit('/login');
```

Puede utilizar el método `visitRoute` para navegar a una [ruta con nombre](/docs/{{version}}/routing#named-routes):

```php
$browser->visitRoute($routeName, $parameters);
```

Puede navegar "hacia atrás" y "hacia adelante" utilizando los métodos `back` y `forward`:

```php
$browser->back();

$browser->forward();
```

Puede utilizar el método `refresh` para actualizar la página:

```php
$browser->refresh();
```

<a name="resizing-browser-windows"></a>
### Redimensionamiento de ventanas del navegador

Puede utilizar el método `resize` para ajustar el tamaño de la ventana del navegador:

```php
$browser->resize(1920, 1080);
```

El método `maximize` puede utilizarse para maximizar la ventana del navegador:

```php
$browser->maximize();
```

El método `fitContent` redimensionará la ventana del navegador para que coincida con el tamaño de su contenido:

```php
$browser->fitContent();
```

Cuando una prueba falla, Dusk redimensionará automáticamente el navegador para que se ajuste al contenido antes de tomar una captura de pantalla. Puede deshabilitar esta característica llamando al método `disableFitOnFailure` dentro de su prueba:

```php
$browser->disableFitOnFailure();
```

Puede utilizar el método `move` para mover la ventana del navegador a una posición diferente de su pantalla:

```php
$browser->move($x = 100, $y = 100);
```

<a name="browser-macros"></a>
### Macros del navegador

Si desea definir un método de navegador personalizado que pueda reutilizar en diversas pruebas, puede utilizar el método `macro` en la clase `Browser`. Normalmente, debe llamar a este método desde el método `boot` de un [proveedor de servicios](/docs/{{version}}/providers):

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Laravel\Dusk\Browser;

class DuskServiceProvider extends ServiceProvider
{
    /**
     * Register Dusk's browser macros.
     */
    public function boot(): void
    {
        Browser::macro('scrollToElement', function (string $element = null) {
            $this->script("$('html, body').animate({ scrollTop: $('$element').offset().top }, 0);");

            return $this;
        });
    }
}
```

La función `macro` acepta un nombre como primer argumento y una clausura como segundo. La clausura de la macro se ejecutará al llamar a la macro como un método en una instancia de `Browser`:

```php
$this->browse(function (Browser $browser) use ($user) {
    $browser->visit('/pay')
        ->scrollToElement('#credit-card-details')
        ->assertSee('Enter Credit Card Details');
});
```

<a name="authentication"></a>
### Autenticación

A menudo estará probando páginas que requieren autenticación. Puede utilizar el método `loginAs` de Dusk para evitar interactuar con la pantalla de inicio de sesión de su aplicación en cada prueba. El método `loginAs` acepta una clave primaria asociada a su modelo autenticable o una instancia del modelo autenticable:

```php
use App\Models\User;
use Laravel\Dusk\Browser;

$this->browse(function (Browser $browser) {
    $browser->loginAs(User::find(1))
        ->visit('/home');
});
```

> [!WARNING]
> Después de utilizar el método `loginAs`, la sesión del usuario se mantendrá para todas las pruebas dentro del archivo.

<a name="cookies"></a>
### Cookies

Puede utilizar el método `cookie` para obtener o establecer el valor de una cookie cifrada. De forma predeterminada, todas las cookies creadas por Laravel están cifradas:

```php
$browser->cookie('name');

$browser->cookie('name', 'Taylor');
```

Puede utilizar el método `plainCookie` para obtener o establecer el valor de una cookie sin cifrar:

```php
$browser->plainCookie('name');

$browser->plainCookie('name', 'Taylor');
```

Puede utilizar el método `deleteCookie` para eliminar la cookie indicada:

```php
$browser->deleteCookie('name');
```

<a name="executing-javascript"></a>
### Ejecución de JavaScript

Puede utilizar el método `script` para ejecutar sentencias de JavaScript arbitrarias dentro del navegador:

```php
$browser->script('document.documentElement.scrollTop = 0');

$browser->script([
    'document.body.scrollTop = 0',
    'document.documentElement.scrollTop = 0',
]);

$output = $browser->script('return window.location.pathname');
```

<a name="taking-a-screenshot"></a>
### Toma de una captura de pantalla

Puede utilizar el método `screenshot` para tomar una captura de pantalla y almacenarla con el nombre de archivo indicado. Todas las capturas de pantalla se almacenarán dentro del directorio `tests/Browser/screenshots`:

```php
$browser->screenshot('filename');
```

El método `responsiveScreenshots` puede utilizarse para tomar una serie de capturas de pantalla en diversos anchos de pantalla:

```php
$browser->responsiveScreenshots('filename');
```

El método `screenshotElement` puede utilizarse para tomar una captura de pantalla de un elemento específico en la página:

```php
$browser->screenshotElement('#selector', 'filename');
```

<a name="storing-console-output-to-disk"></a>
### Almacenamiento de la salida de la consola en disco

Puede utilizar el método `storeConsoleLog` para escribir la salida de la consola del navegador actual en disco con el nombre de archivo indicado. La salida de la consola se almacenará dentro del directorio `tests/Browser/console`:

```php
$browser->storeConsoleLog('filename');
```

<a name="storing-page-source-to-disk"></a>
### Almacenamiento del código fuente de la página en disco

Puede utilizar el método `storeSource` para escribir el código fuente de la página actual en disco con el nombre de archivo indicado. El código fuente de la página se almacenará dentro del directorio `tests/Browser/source`:

```php
$browser->storeSource('filename');
```

<a name="interacting-with-elements"></a>
## Interacción con elementos

<a name="dusk-selectors"></a>
### Selectores de Dusk

Elegir buenos selectores CSS para interactuar con los elementos es una de las partes más difíciles de escribir pruebas de Dusk. Con el tiempo, los cambios en el frontend pueden hacer que selectores CSS como los siguientes rompan sus pruebas:

```html
// HTML...

<button>Login</button>
```

```php
// Test...

$browser->click('.login-page .container div > button');
```

Los selectores de Dusk le permiten centrarse en escribir pruebas eficaces en lugar de memorizar selectores CSS. Para definir un selector, agregue un atributo `dusk` a su elemento HTML. Luego, al interactuar con un navegador de Dusk, anteponga `@` al selector para manipular el elemento adjunto dentro de su prueba:

```html
// HTML...

<button dusk="login-button">Login</button>
```

```php
// Test...

$browser->click('@login-button');
```

Si lo desea, puede personalizar el atributo HTML que utiliza el selector de Dusk mediante el método `selectorHtmlAttribute`. Normalmente, este método debe llamarse desde el método `boot` del `AppServiceProvider` de su aplicación:

```php
use Laravel\Dusk\Dusk;

Dusk::selectorHtmlAttribute('data-dusk');
```

<a name="text-values-and-attributes"></a>
### Texto, valores y atributos

<a name="retrieving-setting-values"></a>
#### Obtención y establecimiento de valores

Dusk proporciona varios métodos para interactuar con el valor actual, el texto visible y los atributos de los elementos en la página. Por ejemplo, para obtener el "valor" de un elemento que coincida con un selector CSS o de Dusk determinado, utilice el método `value`:

```php
// Retrieve the value...
$value = $browser->value('selector');

// Set the value...
$browser->value('selector', 'value');
```

Puede utilizar el método `inputValue` para obtener el "valor" de un elemento de entrada que tenga un nombre de campo determinado:

```php
$value = $browser->inputValue('field');
```

<a name="retrieving-text"></a>
#### Obtención de texto

El método `text` puede utilizarse para recuperar el texto visible de un elemento que coincida con el selector indicado:

```php
$text = $browser->text('selector');
```

<a name="retrieving-attributes"></a>
#### Obtención de atributos

Por último, el método `attribute` puede utilizarse para recuperar el valor de un atributo de un elemento que coincida con el selector indicado:

```php
$attribute = $browser->attribute('selector', 'value');
```

<a name="interacting-with-forms"></a>
### Interacción con formularios

<a name="typing-values"></a>
#### Escritura de valores

Dusk proporciona diversos métodos para interactuar con formularios y elementos de entrada. Primero, veamos un ejemplo de escritura de texto en un campo de entrada:

```php
$browser->type('email', 'taylor@laravel.com');
```

Tenga en cuenta que, aunque el método acepta un selector si es necesario, no es obligatorio pasar un selector CSS al método `type`. Si no se proporciona un selector CSS, Dusk buscará un campo `input` o `textarea` con el atributo `name` indicado:

Para agregar texto a un campo sin borrar su contenido, puede utilizar el método `append`:

```php
$browser->type('tags', 'foo')
    ->append('tags', ', bar, baz');
```

Puede borrar el valor de una entrada utilizando el método `clear`:

```php
$browser->clear('email');
```

Puede indicar a Dusk que escriba lentamente utilizando el método `typeSlowly`. De forma predeterminada, Dusk hará una pausa de 100 milisegundos entre pulsaciones de teclas. Para personalizar la cantidad de tiempo entre pulsaciones de teclas, puede pasar el número de milisegundos adecuado como tercer argumento al método:

```php
$browser->typeSlowly('mobile', '+1 (202) 555-5555');

$browser->typeSlowly('mobile', '+1 (202) 555-5555', 300);
```

Puede utilizar el método `appendSlowly` para agregar texto lentamente:

```php
$browser->type('tags', 'foo')
    ->appendSlowly('tags', ', bar, baz');
```

<a name="dropdowns"></a>
#### Listas desplegables

Para seleccionar un valor disponible en un elemento `select`, puede utilizar el método `select`. Al igual que el método `type`, el método `select` no requiere un selector CSS completo. Al pasar un valor al método `select`, debe pasar el valor subyacente de la opción en lugar del texto visible:

```php
$browser->select('size', 'Large');
```

Puede seleccionar una opción aleatoria omitiendo el segundo argumento:

```php
$browser->select('size');
```

Al proporcionar un arreglo como segundo argumento al método `select`, puede indicar al método que seleccione varias opciones:

```php
$browser->select('categories', ['Art', 'Music']);
```

<a name="checkboxes"></a>
#### Casillas de verificación

Para "marcar" una entrada de casilla de verificación, puede utilizar el método `check`. Al igual que muchos otros métodos relacionados con entradas, no se requiere un selector CSS completo. Si no se encuentra ninguna coincidencia con el selector CSS, Dusk buscará una casilla de verificación con un atributo `name` coincidente:

```php
$browser->check('terms');
```

El método `uncheck` puede utilizarse para "desmarcar" una entrada de casilla de verificación:

```php
$browser->uncheck('terms');
```

<a name="radio-buttons"></a>
#### Botones de radio

Para "seleccionar" una opción de entrada `radio`, puede utilizar el método `radio`. Al igual que muchos otros métodos relacionados con entradas, no se requiere un selector CSS completo. Si no se encuentra ninguna coincidencia con el selector CSS, Dusk buscará una entrada `radio` con atributos `name` y `value` coincidentes:

```php
$browser->radio('size', 'large');
```

<a name="attaching-files"></a>
### Adjuntar archivos

El método `attach` puede utilizarse para adjuntar un archivo a un elemento de entrada `file`. Al igual que muchos otros métodos relacionados con entradas, no se requiere un selector CSS completo. Si no se encuentra ninguna coincidencia con el selector CSS, Dusk buscará una entrada `file` con un atributo `name` coincidente:

```php
$browser->attach('photo', __DIR__.'/photos/mountains.png');
```

> [!WARNING]
> La función attach requiere que la extensión PHP `Zip` esté instalada y habilitada en su servidor.

<a name="pressing-buttons"></a>
### Presionar botones

El método `press` puede utilizarse para hacer clic en un elemento de botón en la página. El argumento proporcionado al método `press` puede ser el texto visible del botón o un selector CSS / de Dusk:

```php
$browser->press('Login');
```

Cuando se envían formularios, muchas aplicaciones deshabilitan el botón de envío del formulario después de presionarlo y luego vuelven a habilitar el botón cuando la solicitud HTTP del envío del formulario se completa. Para presionar un botón y esperar a que el botón vuelva a habilitarse, puede utilizar el método `pressAndWaitFor`:

```php
// Press the button and wait a maximum of 5 seconds for it to be enabled...
$browser->pressAndWaitFor('Save');

// Press the button and wait a maximum of 1 second for it to be enabled...
$browser->pressAndWaitFor('Save', 1);
```

<a name="clicking-links"></a>
### Hacer clic en enlaces

Para hacer clic en un enlace, puede utilizar el método `clickLink` en la instancia del navegador. El método `clickLink` hará clic en el enlace que tenga el texto visible indicado:

```php
$browser->clickLink($linkText);
```

Puede utilizar el método `seeLink` para determinar si un enlace con el texto visible indicado es visible en la página:

```php
if ($browser->seeLink($linkText)) {
    // ...
}
```

> [!WARNING]
> Estos métodos interactúan con jQuery. Si jQuery no está disponible en la página, Dusk lo inyectará automáticamente en la página para que esté disponible durante la prueba:

<a name="using-the-keyboard"></a>
### Uso del teclado

El método `keys` le permite proporcionar secuencias de entrada más complejas a un elemento determinado de lo que normalmente permite el método `type`. Por ejemplo, puede indicar a Dusk que mantenga pulsadas teclas modificadoras mientras ingresa valores. En este ejemplo, la tecla `shift` se mantendrá pulsada mientras se ingresa `taylor` en el elemento que coincide con el selector indicado. Después de escribir `taylor`, se escribirá `swift` sin ninguna tecla modificadora:

```php
$browser->keys('selector', ['{shift}', 'taylor'], 'swift');
```

Otro caso de uso valioso del método `keys` es enviar una combinación de "atajo de teclado" al selector CSS principal de su aplicación:

```php
$browser->keys('.app', ['{command}', 'j']);
```

> [!NOTE]
> Todas las teclas modificadoras, como `{command}`, se incluyen entre caracteres `{}`, y coinciden con las constantes definidas en la clase `Facebook\WebDriver\WebDriverKeys`, que puede [encontrarse en GitHub](https://github.com/php-webdriver/php-webdriver/blob/master/lib/WebDriverKeys.php).

<a name="fluent-keyboard-interactions"></a>
#### Interacciones fluidas con el teclado

Dusk también proporciona un método `withKeyboard`, que le permite interactuar con el teclado de forma fluida, incluso en interacciones complejas, mediante la clase `Laravel\Dusk\Keyboard`. La clase `Keyboard` proporciona métodos `press`, `release`, `type` y `pause`:

```php
use Laravel\Dusk\Keyboard;

$browser->withKeyboard(function (Keyboard $keyboard) {
    $keyboard->press('c')
        ->pause(1000)
        ->release('c')
        ->type(['c', 'e', 'o']);
});
```

<a name="keyboard-macros"></a>
#### Macros de teclado

Si desea definir interacciones personalizadas con el teclado que pueda reutilizar fácilmente en su conjunto de pruebas, puede utilizar el método `macro` proporcionado por la clase `Keyboard`. Normalmente, debe llamar a este método desde el método `boot` de un [proveedor de servicios](/docs/{{version}}/providers):

```php
<?php

namespace App\Providers;

use Facebook\WebDriver\WebDriverKeys;
use Illuminate\Support\ServiceProvider;
use Laravel\Dusk\Keyboard;
use Laravel\Dusk\OperatingSystem;

class DuskServiceProvider extends ServiceProvider
{
    /**
     * Registrar las macros de navegador de Dusk
     */
    public function boot(): void
    {
        Keyboard::macro('copy', function (string $element = null) {
            $this->type([
                OperatingSystem::onMac() ? WebDriverKeys::META : WebDriverKeys::CONTROL, 'c',
            ]);

            return $this;
        });

        Keyboard::macro('paste', function (string $element = null) {
            $this->type([
                OperatingSystem::onMac() ? WebDriverKeys::META : WebDriverKeys::CONTROL, 'v',
            ]);

            return $this;
        });
    }
}
```

La función `macro` acepta un nombre como primer argumento y una clausura como segundo. La clausura de la macro se ejecutará al llamar a la macro como un método en una instancia de `Keyboard`:

```php
$browser->click('@textarea')
    ->withKeyboard(fn (Keyboard $keyboard) => $keyboard->copy())
    ->click('@another-textarea')
    ->withKeyboard(fn (Keyboard $keyboard) => $keyboard->paste());
```

<a name="using-the-mouse"></a>
### Uso del mouse

<a name="clicking-on-elements"></a>
#### Hacer clic en elementos

El método `click` puede utilizarse para hacer clic en un elemento que coincida con el selector CSS o de Dusk indicado:

```php
$browser->click('.selector');
```

El método `clickAtXPath` puede utilizarse para hacer clic en un elemento que coincida con la expresión XPath indicada:

```php
$browser->clickAtXPath('//div[@class = "selector"]');
```

El método `clickAtPoint` puede utilizarse para hacer clic en el elemento superior en un par de coordenadas determinado con respecto al área visible del navegador:

```php
$browser->clickAtPoint($x = 0, $y = 0);
```

El método `doubleClick` puede utilizarse para simular el doble clic de un mouse:

```php
$browser->doubleClick();

$browser->doubleClick('.selector');
```

El método `rightClick` puede utilizarse para simular el clic derecho de un mouse:

```php
$browser->rightClick();

$browser->rightClick('.selector');
```

El método `clickAndHold` puede utilizarse para simular que se hace clic y se mantiene pulsado un botón del mouse. Una llamada posterior al método `releaseMouse` deshará este comportamiento y soltará el botón del mouse:

```php
$browser->clickAndHold('.selector');

$browser->clickAndHold()
    ->pause(1000)
    ->releaseMouse();
```

El método `controlClick` puede utilizarse para simular el evento `ctrl+click` dentro del navegador:

```php
$browser->controlClick();

$browser->controlClick('.selector');
```

El método `clickWhenVisible` o `clickWhenEnabled` puede utilizarse para esperar a que un elemento esté listo antes de hacer clic en él exactamente una vez:

```php
$browser->clickWhenVisible('@save-button');
$browser->clickWhenEnabled('@submit-button');
```

<a name="mouseover"></a>
#### Pasar el mouse por encima

El método `mouseover` puede utilizarse cuando necesite mover el mouse sobre un elemento que coincida con el selector CSS o de Dusk indicado:

```php
$browser->mouseover('.selector');
```

<a name="drag-drop"></a>
#### Arrastrar y soltar

El método `drag` puede utilizarse para arrastrar un elemento que coincida con el selector indicado hasta otro elemento:

```php
$browser->drag('.from-selector', '.to-selector');
```

O bien, puede arrastrar un elemento en una sola dirección:

```php
$browser->dragLeft('.selector', $pixels = 10);
$browser->dragRight('.selector', $pixels = 10);
$browser->dragUp('.selector', $pixels = 10);
$browser->dragDown('.selector', $pixels = 10);
```

Por último, puede arrastrar un elemento según un desplazamiento determinado:

```php
$browser->dragOffset('.selector', $x = 10, $y = 10);
```

<a name="javascript-dialogs"></a>
### Diálogos de JavaScript

Dusk proporciona diversos métodos para interactuar con diálogos de JavaScript. Por ejemplo, puede utilizar el método `waitForDialog` para esperar a que aparezca un diálogo de JavaScript. Este método acepta un argumento opcional que indica cuántos segundos esperar a que aparezca el diálogo:

```php
$browser->waitForDialog($seconds = null);
```

El método `assertDialogOpened` puede utilizarse para afirmar que se ha mostrado un diálogo y que contiene el mensaje indicado:

```php
$browser->assertDialogOpened('Dialog message');
```

Si el diálogo de JavaScript contiene un prompt, puede utilizar el método `typeInDialog` para escribir un valor en el prompt:

```php
$browser->typeInDialog('Hello World');
```

Para cerrar un diálogo de JavaScript abierto haciendo clic en el botón "OK", puede invocar el método `acceptDialog`:

```php
$browser->acceptDialog();
```

Para cerrar un diálogo de JavaScript abierto haciendo clic en el botón "Cancel", puede invocar el método `dismissDialog`:

```php
$browser->dismissDialog();
```

<a name="interacting-with-iframes"></a>
### Interacción con iframes

Si necesita interactuar con elementos dentro de un iframe, puede utilizar el método `withinFrame`. Todas las interacciones con elementos que tengan lugar dentro de la clausura proporcionada al método `withinFrame` tendrán como ámbito el contexto del iframe especificado:

```php
$browser->withinFrame('#credit-card-details', function ($browser) {
    $browser->type('input[name="cardnumber"]', '4242424242424242')
        ->type('input[name="exp-date"]', '1224')
        ->type('input[name="cvc"]', '123')
        ->press('Pay');
});
```

<a name="scoping-selectors"></a>
### Delimitación de selectores

En ocasiones puede desear realizar varias operaciones delimitando todas ellas dentro de un selector determinado. Por ejemplo, puede desear afirmar que algún texto existe solo dentro de una tabla y luego hacer clic en un botón dentro de esa tabla. Puede utilizar el método `with` para lograrlo. Todas las operaciones realizadas dentro del closure proporcionado al método `with` tendrán como ámbito el selector original:

```php
$browser->with('.table', function (Browser $table) {
    $table->assertSee('Hello World')
        ->clickLink('Delete');
});
```

Ocasionalmente puede necesitar ejecutar aserciones fuera del ámbito actual. Puede utilizar los métodos `elsewhere` y `elsewhereWhenAvailable` para lograrlo:

```php
$browser->with('.table', function (Browser $table) {
    // Current scope is `body .table`...

    $browser->elsewhere('.page-title', function (Browser $title) {
        // Current scope is `body .page-title`...
        $title->assertSee('Hello World');
    });

    $browser->elsewhereWhenAvailable('.page-title', function (Browser $title) {
        // Current scope is `body .page-title`...
        $title->assertSee('Hello World');
    });
});
```

<a name="waiting-for-elements"></a>
### Espera de elementos

Al probar aplicaciones que hacen un uso intensivo de JavaScript, a menudo se hace necesario "esperar" a que ciertos elementos o datos estén disponibles antes de continuar con una prueba. Dusk lo hace muy sencillo. Utilizando diversos métodos, puede esperar a que los elementos se vuelvan visibles en la página o incluso esperar hasta que una expresión de JavaScript determinada se evalúe como `true`:

<a name="waiting"></a>
#### Espera

Si solo necesita pausar la prueba durante un número determinado de milisegundos, utilice el método `pause`:

```php
$browser->pause(1000);
```

Si necesita pausar la prueba solo si una condición determinada es `true`, utilice el método `pauseIf`:

```php
$browser->pauseIf(App::environment('production'), 1000);
```

Del mismo modo, si necesita pausar la prueba a menos que una condición determinada sea `true`, puede utilizar el método `pauseUnless`:

```php
$browser->pauseUnless(App::environment('testing'), 1000);
```

<a name="waiting-for-selectors"></a>
#### Espera de selectores

El método `waitFor` puede utilizarse para pausar la ejecución de la prueba hasta que el elemento que coincide con el selector CSS o de Dusk indicado se muestre en la página. De forma predeterminada, esto pausará la prueba durante un máximo de cinco segundos antes de lanzar una excepción. Si es necesario, puede pasar un umbral de tiempo de espera personalizado como segundo argumento al método:

```php
// Wait a maximum of five seconds for the selector...
$browser->waitFor('.selector');

// Wait a maximum of one second for the selector...
$browser->waitFor('.selector', 1);
```

También puede esperar hasta que el elemento que coincide con el selector indicado contenga el texto indicado:

```php
// Wait a maximum of five seconds for the selector to contain the given text...
$browser->waitForTextIn('.selector', 'Hello World');

// Wait a maximum of one second for the selector to contain the given text...
$browser->waitForTextIn('.selector', 'Hello World', 1);
```

También puede esperar hasta que el elemento que coincide con el selector indicado falte en la página:

```php
// Wait a maximum of five seconds until the selector is missing...
$browser->waitUntilMissing('.selector');

// Wait a maximum of one second until the selector is missing...
$browser->waitUntilMissing('.selector', 1);
```

O bien, puede esperar hasta que el elemento que coincide con el selector indicado esté habilitado o deshabilitado:

```php
// Wait a maximum of five seconds until the selector is enabled...
$browser->waitUntilEnabled('.selector');

// Wait a maximum of one second until the selector is enabled...
$browser->waitUntilEnabled('.selector', 1);

// Wait a maximum of five seconds until the selector is disabled...
$browser->waitUntilDisabled('.selector');

// Wait a maximum of one second until the selector is disabled...
$browser->waitUntilDisabled('.selector', 1);
```

<a name="scoping-selectors-when-available"></a>
#### Delimitación de selectores cuando están disponibles

En ocasiones puede desear esperar a que aparezca un elemento que coincida con un selector determinado y luego interactuar con el elemento. Por ejemplo, puede desear esperar hasta que una ventana modal esté disponible y luego presionar el botón "OK" dentro de la modal. El método `whenAvailable` puede utilizarse para lograrlo. Todas las operaciones con elementos realizadas dentro de la clausura indicada tendrán como ámbito el selector original:

```php
$browser->whenAvailable('.modal', function (Browser $modal) {
    $modal->assertSee('Hello World')
        ->press('OK');
});
```

<a name="waiting-for-text"></a>
#### Espera de texto

El método `waitForText` puede utilizarse para esperar hasta que el texto indicado se muestre en la página:

```php
// Esperar un máximo de cinco segundos por el texto
$browser->waitForText('Hello World');

// Wait a maximum of one second for the text...
$browser->waitForText('Hello World', 1);
```

Puede utilizar el método `waitUntilMissingText` para esperar hasta que el texto visible se haya eliminado de la página:

```php
// Wait a maximum of five seconds for the text to be removed...
$browser->waitUntilMissingText('Hello World');

// Wait a maximum of one second for the text to be removed...
$browser->waitUntilMissingText('Hello World', 1);
```

<a name="waiting-for-links"></a>
#### Espera de enlaces

El método `waitForLink` puede utilizarse para esperar hasta que el texto del enlace indicado se muestre en la página:

```php
// Esperar un máximo de cinco segundos por el enlace
$browser->waitForLink('Create');

// Wait a maximum of one second for the link...
$browser->waitForLink('Create', 1);
```

<a name="waiting-for-inputs"></a>
#### Espera de entradas

El método `waitForInput` puede utilizarse para esperar hasta que el campo de entrada indicado sea visible en la página:

```php
// Esperar un máximo de cinco segundos por la entrada
$browser->waitForInput($field);

// Wait a maximum of one second for the input...
$browser->waitForInput($field, 1);
```

<a name="waiting-on-the-page-location"></a>
#### Espera según la ubicación de la página

Al hacer una aserción de ruta como `$browser->assertPathIs('/home')`, la aserción puede fallar si `window.location.pathname` se está actualizando de forma asíncrona. Puede utilizar el método `waitForLocation` para esperar a que la ubicación sea un valor determinado:

```php
$browser->waitForLocation('/secret');
```

El método `waitForLocation` también puede utilizarse para esperar a que la ubicación actual de la ventana sea una URL completamente calificada:

```php
$browser->waitForLocation('https://example.com/path');
```

También puede esperar la ubicación de una [ruta con nombre](/docs/{{version}}/routing#named-routes):

```php
$browser->waitForRoute($routeName, $parameters);
```

<a name="waiting-for-page-reloads"></a>
#### Espera de recargas de página

Si necesita esperar a que una página se recargue después de realizar una acción, utilice el método `waitForReload`:

```php
use Laravel\Dusk\Browser;

$browser->waitForReload(function (Browser $browser) {
    $browser->press('Submit');
})
->assertSee('Success!');
```

Dado que la necesidad de esperar a que la página se recargue suele producirse después de hacer clic en un botón, puede utilizar el método `clickAndWaitForReload` por comodidad:

```php
$browser->clickAndWaitForReload('.selector')
    ->assertSee('something');
```

<a name="waiting-on-javascript-expressions"></a>
#### Espera según expresiones de JavaScript

En ocasiones puede desear pausar la ejecución de una prueba hasta que una expresión de JavaScript determinada se evalúe como `true`. Puede lograrlo fácilmente utilizando el método `waitUntil`. Al pasar una expresión a este método, no es necesario incluir la palabra clave `return` ni un punto y coma final:

```php
// Wait a maximum of five seconds for the expression to be true...
$browser->waitUntil('App.data.servers.length > 0');

// Wait a maximum of one second for the expression to be true...
$browser->waitUntil('App.data.servers.length > 0', 1);
```

<a name="waiting-on-vue-expressions"></a>
#### Espera según expresiones de Vue

Los métodos `waitUntilVue` y `waitUntilVueIsNot` pueden utilizarse para esperar hasta que un atributo de un [componente de Vue](https://vuejs.org) tenga un valor determinado:

```php
// Wait until the component attribute contains the given value...
$browser->waitUntilVue('user.name', 'Taylor', '@user');

// Wait until the component attribute doesn't contain the given value...
$browser->waitUntilVueIsNot('user.name', null, '@user');
```

<a name="waiting-for-javascript-events"></a>
#### Espera de eventos de JavaScript

El método `waitForEvent` puede utilizarse para pausar la ejecución de una prueba hasta que ocurra un evento de JavaScript:

```php
$browser->waitForEvent('load');
```

El escuchador de eventos se adjunta al ámbito actual, que de forma predeterminada es el elemento `body`. Al utilizar un selector delimitado, el escuchador de eventos se adjuntará al elemento coincidente:

```php
$browser->with('iframe', function (Browser $iframe) {
    // Wait for the iframe's load event...
    $iframe->waitForEvent('load');
});
```

También puede proporcionar un selector como segundo argumento al método `waitForEvent` para adjuntar el agente de eventos a un elemento específico:

```php
$browser->waitForEvent('load', '.selector');
```

También puede esperar eventos en los objetos `document` y `window`:

```php
// Wait until the document is scrolled...
$browser->waitForEvent('scroll', 'document');

// Esperar un máximo de cinco segundos hasta que se redimensione la ventana
$browser->waitForEvent('resize', 'window', 5);
```

<a name="waiting-with-a-callback"></a>
#### Espera con una función de retorno de llamada

Muchos de los métodos de "espera" en Dusk se basan en el método subyacente `waitUsing`. Puede utilizar este método directamente para esperar a que una clausura determinada devuelva `true`. El método `waitUsing` acepta el número máximo de segundos de espera, el intervalo en el que debe evaluarse la clausura, la clausura y un mensaje de falla opcional:

```php
$browser->waitUsing(10, 1, function () use ($something) {
    return $something->isReady();
}, "Something wasn't ready in time.");
```

<a name="scrolling-an-element-into-view"></a>
### Desplazamiento de un elemento hasta dejarlo en vista

En ocasiones puede que no pueda hacer clic en un elemento porque se encuentra fuera del área visible del navegador. El método `scrollIntoView` desplazará la ventana del navegador hasta que el elemento del selector indicado esté a la vista:

```php
$browser->scrollIntoView('.selector')
    ->click('.selector');
```

<a name="available-assertions"></a>
## Aserciones disponibles

Dusk proporciona diversas aserciones que puede realizar sobre su aplicación. Todas las aserciones disponibles se documentan en la lista siguiente:

<style>
    .collection-method-list > p {
        columns: 10.8em 3; -moz-columns: 10.8em 3; -webkit-columns: 10.8em 3;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }
</style>

<div class="collection-method-list" markdown="1">

[assertTitle](#assert-title)
[assertTitleContains](#assert-title-contains)
[assertUrlIs](#assert-url-is)
[assertSchemeIs](#assert-scheme-is)
[assertSchemeIsNot](#assert-scheme-is-not)
[assertHostIs](#assert-host-is)
[assertHostIsNot](#assert-host-is-not)
[assertPortIs](#assert-port-is)
[assertPortIsNot](#assert-port-is-not)
[assertPathBeginsWith](#assert-path-begins-with)
[assertPathEndsWith](#assert-path-ends-with)
[assertPathContains](#assert-path-contains)
[assertPathIs](#assert-path-is)
[assertPathIsNot](#assert-path-is-not)
[assertRouteIs](#assert-route-is)
[assertQueryStringHas](#assert-query-string-has)
[assertQueryStringMissing](#assert-query-string-missing)
[assertFragmentIs](#assert-fragment-is)
[assertFragmentBeginsWith](#assert-fragment-begins-with)
[assertFragmentIsNot](#assert-fragment-is-not)
[assertHasCookie](#assert-has-cookie)
[assertHasPlainCookie](#assert-has-plain-cookie)
[assertCookieMissing](#assert-cookie-missing)
[assertPlainCookieMissing](#assert-plain-cookie-missing)
[assertCookieValue](#assert-cookie-value)
[assertPlainCookieValue](#assert-plain-cookie-value)
[assertSee](#assert-see)
[assertDontSee](#assert-dont-see)
[assertSeeIn](#assert-see-in)
[assertDontSeeIn](#assert-dont-see-in)
[assertSeeAnythingIn](#assert-see-anything-in)
[assertSeeNothingIn](#assert-see-nothing-in)
[assertCount](#assert-count)
[assertScript](#assert-script)
[assertSourceHas](#assert-source-has)
[assertSourceMissing](#assert-source-missing)
[assertSeeLink](#assert-see-link)
[assertDontSeeLink](#assert-dont-see-link)
[assertInputValue](#assert-input-value)
[assertInputValueIsNot](#assert-input-value-is-not)
[assertChecked](#assert-checked)
[assertNotChecked](#assert-not-checked)
[assertIndeterminate](#assert-indeterminate)
[assertRadioSelected](#assert-radio-selected)
[assertRadioNotSelected](#assert-radio-not-selected)
[assertSelected](#assert-selected)
[assertNotSelected](#assert-not-selected)
[assertSelectHasOptions](#assert-select-has-options)
[assertSelectMissingOptions](#assert-select-missing-options)
[assertSelectHasOption](#assert-select-has-option)
[assertSelectMissingOption](#assert-select-missing-option)
[assertValue](#assert-value)
[assertValueIsNot](#assert-value-is-not)
[assertAttribute](#assert-attribute)
[assertAttributeMissing](#assert-attribute-missing)
[assertAttributeContains](#assert-attribute-contains)
[assertAttributeDoesntContain](#assert-attribute-doesnt-contain)
[assertAriaAttribute](#assert-aria-attribute)
[assertDataAttribute](#assert-data-attribute)
[assertVisible](#assert-visible)
[assertPresent](#assert-present)
[assertNotPresent](#assert-not-present)
[assertMissing](#assert-missing)
[assertInputPresent](#assert-input-present)
[assertInputMissing](#assert-input-missing)
[assertDialogOpened](#assert-dialog-opened)
[assertEnabled](#assert-enabled)
[assertDisabled](#assert-disabled)
[assertButtonEnabled](#assert-button-enabled)
[assertButtonDisabled](#assert-button-disabled)
[assertFocused](#assert-focused)
[assertNotFocused](#assert-not-focused)
[assertAuthenticated](#assert-authenticated)
[assertGuest](#assert-guest)
[assertAuthenticatedAs](#assert-authenticated-as)
[assertVue](#assert-vue)
[assertVueIsNot](#assert-vue-is-not)
[assertVueContains](#assert-vue-contains)
[assertVueDoesntContain](#assert-vue-doesnt-contain)

</div>

<a name="assert-title"></a>
#### assertTitle

Afirme que el título de la página coincide con el texto indicado:

```php
$browser->assertTitle($title);
```

<a name="assert-title-contains"></a>
#### assertTitleContains

Afirme que el título de la página contiene el texto indicado:

```php
$browser->assertTitleContains($title);
```

<a name="assert-url-is"></a>
#### assertUrlIs

Afirme que la URL actual (sin la cadena de consulta) coincide con la cadena indicada:

```php
$browser->assertUrlIs($url);
```

<a name="assert-scheme-is"></a>
#### assertSchemeIs

Afirme que el esquema de la URL actual coincide con el esquema indicado:

```php
$browser->assertSchemeIs($scheme);
```

<a name="assert-scheme-is-not"></a>
#### assertSchemeIsNot

Afirme que el esquema de la URL actual no coincide con el esquema indicado:

```php
$browser->assertSchemeIsNot($scheme);
```

<a name="assert-host-is"></a>
#### assertHostIs

Afirme que el host de la URL actual coincide con el host indicado:

```php
$browser->assertHostIs($host);
```

<a name="assert-host-is-not"></a>
#### assertHostIsNot

Afirme que el host de la URL actual no coincide con el host indicado:

```php
$browser->assertHostIsNot($host);
```

<a name="assert-port-is"></a>
#### assertPortIs

Afirme que el puerto de la URL actual coincide con el puerto indicado:

```php
$browser->assertPortIs($port);
```

<a name="assert-port-is-not"></a>
#### assertPortIsNot

Afirme que el puerto de la URL actual no coincide con el puerto indicado:

```php
$browser->assertPortIsNot($port);
```

<a name="assert-path-begins-with"></a>
#### assertPathBeginsWith

Afirme que la ruta de la URL actual comienza con la ruta indicada:

```php
$browser->assertPathBeginsWith('/home');
```

<a name="assert-path-ends-with"></a>
#### assertPathEndsWith

Afirme que la ruta de la URL actual termina con la ruta indicada:

```php
$browser->assertPathEndsWith('/home');
```

<a name="assert-path-contains"></a>
#### assertPathContains

Afirme que la ruta de la URL actual contiene la ruta indicada:

```php
$browser->assertPathContains('/home');
```

<a name="assert-path-is"></a>
#### assertPathIs

Afirme que la ruta actual coincide con la ruta indicada:

```php
$browser->assertPathIs('/home');
```

<a name="assert-path-is-not"></a>
#### assertPathIsNot

Afirme que la ruta actual no coincide con la ruta indicada:

```php
$browser->assertPathIsNot('/home');
```

<a name="assert-route-is"></a>
#### assertRouteIs

Afirme que la URL actual coincide con la URL de la [ruta con nombre](/docs/{{version}}/routing#named-routes) indicada:

```php
$browser->assertRouteIs($name, $parameters);
```

<a name="assert-query-string-has"></a>
#### assertQueryStringHas

Afirme que el parámetro de cadena de consulta indicado está presente:

```php
$browser->assertQueryStringHas($name);
```

Afirme que el parámetro de cadena de consulta indicado está presente y tiene un valor determinado:

```php
$browser->assertQueryStringHas($name, $value);
```

<a name="assert-query-string-missing"></a>
#### assertQueryStringMissing

Afirme que el parámetro de cadena de consulta indicado no está presente:

```php
$browser->assertQueryStringMissing($name);
```

<a name="assert-fragment-is"></a>
#### assertFragmentIs

Afirme que el fragmento hash actual de la URL coincide con el fragmento indicado:

```php
$browser->assertFragmentIs('anchor');
```

<a name="assert-fragment-begins-with"></a>
#### assertFragmentBeginsWith

Afirme que el fragmento hash actual de la URL comienza con el fragmento indicado:

```php
$browser->assertFragmentBeginsWith('anchor');
```

<a name="assert-fragment-is-not"></a>
#### assertFragmentIsNot

Afirme que el fragmento hash actual de la URL no coincide con el fragmento indicado:

```php
$browser->assertFragmentIsNot('anchor');
```

<a name="assert-has-cookie"></a>
#### assertHasCookie

Afirme que la cookie cifrada indicada está presente:

```php
$browser->assertHasCookie($name);
```

<a name="assert-has-plain-cookie"></a>
#### assertHasPlainCookie

Afirme que la cookie sin cifrar indicada está presente:

```php
$browser->assertHasPlainCookie($name);
```

<a name="assert-cookie-missing"></a>
#### assertCookieMissing

Afirme que la cookie cifrada indicada no está presente:

```php
$browser->assertCookieMissing($name);
```

<a name="assert-plain-cookie-missing"></a>
#### assertPlainCookieMissing

Afirme que la cookie sin cifrar indicada no está presente:

```php
$browser->assertPlainCookieMissing($name);
```

<a name="assert-cookie-value"></a>
#### assertCookieValue

Afirme que una cookie cifrada tiene un valor determinado:

```php
$browser->assertCookieValue($name, $value);
```

<a name="assert-plain-cookie-value"></a>
#### assertPlainCookieValue

Afirme que una cookie sin cifrar tiene un valor determinado:

```php
$browser->assertPlainCookieValue($name, $value);
```

<a name="assert-see"></a>
#### assertSee

Afirme que el texto indicado está presente en la página:

```php
$browser->assertSee($text);
```

<a name="assert-dont-see"></a>
#### assertDontSee

Afirme que el texto indicado no está presente en la página:

```php
$browser->assertDontSee($text);
```

<a name="assert-see-in"></a>
#### assertSeeIn

Afirme que el texto indicado está presente dentro del selector:

```php
$browser->assertSeeIn($selector, $text);
```

<a name="assert-dont-see-in"></a>
#### assertDontSeeIn

Afirme que el texto indicado no está presente dentro del selector:

```php
$browser->assertDontSeeIn($selector, $text);
```

<a name="assert-see-anything-in"></a>
#### assertSeeAnythingIn

Afirme que algún texto está presente dentro del selector:

```php
$browser->assertSeeAnythingIn($selector);
```

<a name="assert-see-nothing-in"></a>
#### assertSeeNothingIn

Afirme que ningún texto está presente dentro del selector:

```php
$browser->assertSeeNothingIn($selector);
```

<a name="assert-count"></a>
#### assertCount

Afirme que los elementos que coinciden con el selector indicado aparecen el número de veces especificado:

```php
$browser->assertCount($selector, $count);
```

<a name="assert-script"></a>
#### assertScript

Afirme que la expresión de JavaScript indicada se evalúa como el valor indicado:

```php
$browser->assertScript('window.isLoaded')
    ->assertScript('document.readyState', 'complete');
```

<a name="assert-source-has"></a>
#### assertSourceHas

Afirme que el código fuente indicado está presente en la página:

```php
$browser->assertSourceHas($code);
```

<a name="assert-source-missing"></a>
#### assertSourceMissing

Afirme que el código fuente indicado no está presente en la página:

```php
$browser->assertSourceMissing($code);
```

<a name="assert-see-link"></a>
#### assertSeeLink

Afirme que el enlace indicado está presente en la página:

```php
$browser->assertSeeLink($linkText);
```

<a name="assert-dont-see-link"></a>
#### assertDontSeeLink

Afirme que el enlace indicado no está presente en la página:

```php
$browser->assertDontSeeLink($linkText);
```

<a name="assert-input-value"></a>
#### assertInputValue

Afirme que el campo de entrada indicado tiene el valor indicado:

```php
$browser->assertInputValue($field, $value);
```

<a name="assert-input-value-is-not"></a>
#### assertInputValueIsNot

Afirme que el campo de entrada indicado no tiene el valor indicado:

```php
$browser->assertInputValueIsNot($field, $value);
```

<a name="assert-checked"></a>
#### assertChecked

Afirme que la casilla de verificación indicada está marcada:

```php
$browser->assertChecked($field);
```

<a name="assert-not-checked"></a>
#### assertNotChecked

Afirme que la casilla de verificación indicada no está marcada:

```php
$browser->assertNotChecked($field);
```

<a name="assert-indeterminate"></a>
#### assertIndeterminate

Afirme que la casilla de verificación indicada está en un estado indeterminado:

```php
$browser->assertIndeterminate($field);
```

<a name="assert-radio-selected"></a>
#### assertRadioSelected

Afirme que el campo de radio indicado está seleccionado:

```php
$browser->assertRadioSelected($field, $value);
```

<a name="assert-radio-not-selected"></a>
#### assertRadioNotSelected

Afirme que el campo de radio indicado no está seleccionado:

```php
$browser->assertRadioNotSelected($field, $value);
```

<a name="assert-selected"></a>
#### assertSelected

Afirme que la lista desplegable indicada tiene seleccionado el valor indicado:

```php
$browser->assertSelected($field, $value);
```

<a name="assert-not-selected"></a>
#### assertNotSelected

Afirme que la lista desplegable indicada no tiene seleccionado el valor indicado:

```php
$browser->assertNotSelected($field, $value);
```

<a name="assert-select-has-options"></a>
#### assertSelectHasOptions

Afirme que los valores del arreglo indicado están disponibles para seleccionarse:

```php
$browser->assertSelectHasOptions($field, $values);
```

<a name="assert-select-missing-options"></a>
#### assertSelectMissingOptions

Afirme que los valores del arreglo indicado no están disponibles para seleccionarse:

```php
$browser->assertSelectMissingOptions($field, $values);
```

<a name="assert-select-has-option"></a>
#### assertSelectHasOption

Afirme que el valor indicado está disponible para seleccionarse en el campo indicado:

```php
$browser->assertSelectHasOption($field, $value);
```

<a name="assert-select-missing-option"></a>
#### assertSelectMissingOption

Afirme que el valor indicado no está disponible para seleccionarse:

```php
$browser->assertSelectMissingOption($field, $value);
```

<a name="assert-value"></a>
#### assertValue

Afirme que el elemento que coincide con el selector indicado tiene el valor indicado:

```php
$browser->assertValue($selector, $value);
```

<a name="assert-value-is-not"></a>
#### assertValueIsNot

Afirme que el elemento que coincide con el selector indicado no tiene el valor indicado:

```php
$browser->assertValueIsNot($selector, $value);
```

<a name="assert-attribute"></a>
#### assertAttribute

Afirme que el elemento que coincide con el selector indicado tiene el valor indicado en el atributo proporcionado:

```php
$browser->assertAttribute($selector, $attribute, $value);
```

<a name="assert-attribute-missing"></a>
#### assertAttributeMissing

Afirme que al elemento que coincide con el selector indicado le falta el atributo proporcionado:

```php
$browser->assertAttributeMissing($selector, $attribute);
```

<a name="assert-attribute-contains"></a>
#### assertAttributeContains

Afirme que el elemento que coincide con el selector indicado contiene el valor indicado en el atributo proporcionado:

```php
$browser->assertAttributeContains($selector, $attribute, $value);
```

<a name="assert-attribute-doesnt-contain"></a>
#### assertAttributeDoesntContain

Afirme que el elemento que coincide con el selector indicado no contiene el valor indicado en el atributo proporcionado:

```php
$browser->assertAttributeDoesntContain($selector, $attribute, $value);
```

<a name="assert-aria-attribute"></a>
#### assertAriaAttribute

Afirme que el elemento que coincide con el selector indicado tiene el valor indicado en el atributo aria proporcionado:

```php
$browser->assertAriaAttribute($selector, $attribute, $value);
```

Por ejemplo, dado el marcado `<button aria-label="Add"></button>`, puede hacer una aserción sobre el atributo `aria-label` de la siguiente manera:

```php
$browser->assertAriaAttribute('button', 'label', 'Add');
```

<a name="assert-data-attribute"></a>
#### assertDataAttribute

Afirme que el elemento que coincide con el selector indicado tiene el valor indicado en el atributo data proporcionado:

```php
$browser->assertDataAttribute($selector, $attribute, $value);
```

Por ejemplo, dado el marcado `<tr id="row-1" data-content="attendees"></tr>`, puede afirmar sobre el atributo `data-content` de la siguiente manera:

```php
$browser->assertDataAttribute('#row-1', 'content', 'attendees');
```

<a name="assert-visible"></a>
#### assertVisible

Afirme que el elemento que coincide con el selector indicado es visible:

```php
$browser->assertVisible($selector);
```

<a name="assert-present"></a>
#### assertPresent

Afirme que el elemento que coincide con el selector indicado está presente en el código fuente:

```php
$browser->assertPresent($selector);
```

<a name="assert-not-present"></a>
#### assertNotPresent

Afirme que el elemento que coincide con el selector indicado no está presente en el código fuente:

```php
$browser->assertNotPresent($selector);
```

<a name="assert-missing"></a>
#### assertMissing

Afirme que el elemento que coincide con el selector indicado no es visible:

```php
$browser->assertMissing($selector);
```

<a name="assert-input-present"></a>
#### assertInputPresent

Afirme que una entrada con el nombre indicado está presente:

```php
$browser->assertInputPresent($name);
```

<a name="assert-input-missing"></a>
#### assertInputMissing

Afirme que una entrada con el nombre indicado no está presente en el código fuente:

```php
$browser->assertInputMissing($name);
```

<a name="assert-dialog-opened"></a>
#### assertDialogOpened

Afirme que se ha abierto un diálogo de JavaScript con el mensaje indicado:

```php
$browser->assertDialogOpened($message);
```

<a name="assert-enabled"></a>
#### assertEnabled

Afirme que el campo indicado está habilitado:

```php
$browser->assertEnabled($field);
```

<a name="assert-disabled"></a>
#### assertDisabled

Afirme que el campo indicado está deshabilitado:

```php
$browser->assertDisabled($field);
```

<a name="assert-button-enabled"></a>
#### assertButtonEnabled

Afirme que el botón indicado está habilitado:

```php
$browser->assertButtonEnabled($button);
```

<a name="assert-button-disabled"></a>
#### assertButtonDisabled

Afirme que el botón indicado está deshabilitado:

```php
$browser->assertButtonDisabled($button);
```

<a name="assert-focused"></a>
#### assertFocused

Afirme que el campo indicado tiene el foco:

```php
$browser->assertFocused($field);
```

<a name="assert-not-focused"></a>
#### assertNotFocused

Afirme que el campo indicado no tiene el foco:

```php
$browser->assertNotFocused($field);
```

<a name="assert-authenticated"></a>
#### assertAuthenticated

Afirme que el usuario está autenticado:

```php
$browser->assertAuthenticated();
```

<a name="assert-guest"></a>
#### assertGuest

Afirme que el usuario no está autenticado:

```php
$browser->assertGuest();
```

<a name="assert-authenticated-as"></a>
#### assertAuthenticatedAs

Afirme que el usuario está autenticado como el usuario indicado:

```php
$browser->assertAuthenticatedAs($user);
```

<a name="assert-vue"></a>
#### assertVue

Dusk incluso le permite hacer aserciones sobre el estado de los datos de un [componente de Vue](https://vuejs.org). Por ejemplo, imagine que su aplicación contiene el siguiente componente de Vue:

    // HTML...

    <profile dusk="profile-component"></profile>

    // Component Definition...

    Vue.component('profile', {
        template: '<div>{{ user.name }}</div>',

        data: function () {
            return {
                user: {
                    name: 'Taylor'
                }
            };
        }
    });

Puede afirmar sobre el estado del componente de Vue de la siguiente manera:

```php tab=Pest
test('vue', function () {
    $this->browse(function (Browser $browser) {
        $browser->visit('/')
            ->assertVue('user.name', 'Taylor', '@profile-component');
    });
});
```

```php tab=PHPUnit
/**
 * Un ejemplo básico de prueba de Vue
 */
public function test_vue(): void
{
    $this->browse(function (Browser $browser) {
        $browser->visit('/')
            ->assertVue('user.name', 'Taylor', '@profile-component');
    });
}
```

<a name="assert-vue-is-not"></a>
#### assertVueIsNot

Afirme que una propiedad de datos determinada de un componente de Vue no coincide con el valor indicado:

```php
$browser->assertVueIsNot($property, $value, $componentSelector = null);
```

<a name="assert-vue-contains"></a>
#### assertVueContains

Afirme que una propiedad de datos determinada de un componente de Vue es un arreglo y contiene el valor indicado:

```php
$browser->assertVueContains($property, $value, $componentSelector = null);
```

<a name="assert-vue-doesnt-contain"></a>
#### assertVueDoesntContain

Afirme que una propiedad de datos determinada de un componente de Vue es un arreglo y no contiene el valor indicado:

```php
$browser->assertVueDoesntContain($property, $value, $componentSelector = null);
```

<a name="pages"></a>
## Páginas

En ocasiones, las pruebas requieren que se realicen varias acciones complicadas en secuencia. Esto puede hacer que sus pruebas sean más difíciles de leer y comprender. Las páginas de Dusk le permiten definir acciones expresivas que luego pueden realizarse en una página determinada mediante un solo método. Las páginas también le permiten definir atajos para selectores comunes de su aplicación o de una sola página:

<a name="generating-pages"></a>
### Generación de páginas

Para generar un objeto de página, ejecute el comando de Artisan `dusk:page`. Todos los objetos de página se colocarán en el directorio `tests/Browser/Pages` de su aplicación:

```shell
php artisan dusk:page Login
```

<a name="configuring-pages"></a>
### Configuración de páginas

De forma predeterminada, las páginas tienen tres métodos: `url`, `assert` y `elements`. Ahora analizaremos los métodos `url` y `assert`. El método `elements` se [analizará con más detalle a continuación](#shorthand-selectors):

<a name="the-url-method"></a>
#### El método `url`

El método `url` debe devolver la ruta de la URL que representa la página. Dusk utilizará esta URL al navegar a la página en el navegador:

```php
/**
 * Get the URL for the page.
 */
public function url(): string
{
    return '/login';
}
```

<a name="the-assert-method"></a>
#### El método `assert`

El método `assert` puede realizar cualquier aserción necesaria para verificar que el navegador está realmente en la página indicada. En realidad, no es necesario colocar nada dentro de este método; sin embargo, puede realizar estas aserciones si lo desea. Estas aserciones se ejecutarán automáticamente al navegar a la página:

```php
/**
 * Assert that the browser is on the page.
 */
public function assert(Browser $browser): void
{
    $browser->assertPathIs($this->url());
}
```

<a name="navigating-to-pages"></a>
### Navegación a páginas

Una vez que se ha definido una página, puede navegar a ella utilizando el método `visit`:

```php
use Tests\Browser\Pages\Login;

$browser->visit(new Login);
```

En ocasiones puede que ya esté en una página determinada y necesite "cargar" los selectores y métodos de la página en el contexto de prueba actual. Esto es común al presionar un botón y ser redirigido a una página determinada sin navegar explícitamente a ella. En esta situación, puede utilizar el método `on` para cargar la página:

```php
use Tests\Browser\Pages\CreatePlaylist;

$browser->visit('/dashboard')
    ->clickLink('Create Playlist')
    ->on(new CreatePlaylist)
    ->assertSee('@create');
```

<a name="shorthand-selectors"></a>
### Selectores abreviados

El método `elements` dentro de las clases de página le permite definir atajos rápidos y fáciles de recordar para cualquier selector CSS de su página. Por ejemplo, definamos un atajo para el campo de entrada "email" de la página de inicio de sesión de la aplicación:

```php
/**
 * Get the element shortcuts for the page.
 *
 * @return array<string, string>
 */
public function elements(): array
{
    return [
        '@email' => 'input[name=email]',
    ];
}
```

Una vez definido el atajo, puede utilizar el selector abreviado en cualquier lugar donde normalmente usaría un selector CSS completo:

```php
$browser->type('@email', 'taylor@laravel.com');
```

<a name="global-shorthand-selectors"></a>
#### Selectores abreviados globales

Después de instalar Dusk, se colocará una clase base `Page` en su directorio `tests/Browser/Pages`. Esta clase contiene un método `siteElements` que puede utilizarse para definir selectores abreviados globales que deben estar disponibles en cada página de su aplicación:

```php
/**
 * Get the global element shortcuts for the site.
 *
 * @return array<string, string>
 */
public static function siteElements(): array
{
    return [
        '@element' => '#selector',
    ];
}
```

<a name="page-methods"></a>
### Métodos de página

Además de los métodos predeterminados definidos en las páginas, puede definir métodos adicionales que pueden utilizarse en todas sus pruebas. Por ejemplo, imagine que estamos creando una aplicación de gestión de música. Una acción común para una página de la aplicación podría ser crear una lista de reproducción. En lugar de reescribir la lógica para crear una lista de reproducción en cada prueba, puede definir un método `createPlaylist` en una clase de página:

```php
<?php

namespace Tests\Browser\Pages;

use Laravel\Dusk\Browser;
use Laravel\Dusk\Page;

class Dashboard extends Page
{
    // Other page methods...

    /**
     * Crear una nueva lista de reproducción
     */
    public function createPlaylist(Browser $browser, string $name): void
    {
        $browser->type('name', $name)
            ->check('share')
            ->press('Create Playlist');
    }
}
```

Una vez definido el método, puede utilizarlo dentro de cualquier prueba que utilice la página. La instancia del navegador se pasará automáticamente como primer argumento a los métodos de página personalizados:

```php
use Tests\Browser\Pages\Dashboard;

$browser->visit(new Dashboard)
    ->createPlaylist('My Playlist')
    ->assertSee('My Playlist');
```

<a name="components"></a>
## Componentes

Los componentes son similares a los "objetos de página" de Dusk, pero están pensados para piezas de interfaz de usuario y funcionalidad que se reutilizan en toda su aplicación, como una barra de navegación o una ventana de notificación. Como tales, los componentes no están vinculados a URL específicas:

<a name="generating-components"></a>
### Generación de componentes

Para generar un componente, ejecute el comando de Artisan `dusk:component`. Los componentes nuevos se colocan en el directorio `tests/Browser/Components`:

```shell
php artisan dusk:component DatePicker
```

Como se muestra arriba, un "selector de fecha" es un ejemplo de un componente que podría existir en toda su aplicación en diversas páginas. Puede resultar engorroso escribir manualmente la lógica de automatización de navegador para seleccionar una fecha en decenas de pruebas en todo su conjunto de pruebas. En su lugar, puede definir un componente de Dusk para representar el selector de fecha, lo que le permite encapsular esa lógica dentro del componente:

```php
<?php

namespace Tests\Browser\Components;

use Laravel\Dusk\Browser;
use Laravel\Dusk\Component as BaseComponent;

class DatePicker extends BaseComponent
{
    /**
     * Obtener el selector raíz del componente
     */
    public function selector(): string
    {
        return '.date-picker';
    }

    /**
     * Afirmar que la página del navegador contiene el componente
     */
    public function assert(Browser $browser): void
    {
        $browser->assertVisible($this->selector());
    }

    /**
     * Obtener los atajos de elementos para el componente
     *
     * @return array<string, string>
     */
    public function elements(): array
    {
        return [
            '@date-field' => 'input.datepicker-input',
            '@year-list' => 'div > div.datepicker-years',
            '@month-list' => 'div > div.datepicker-months',
            '@day-list' => 'div > div.datepicker-days',
        ];
    }

    /**
     * Seleccionar la fecha dada
     */
    public function selectDate(Browser $browser, int $year, int $month, int $day): void
    {
        $browser->click('@date-field')
            ->within('@year-list', function (Browser $browser) use ($year) {
                $browser->click($year);
            })
            ->within('@month-list', function (Browser $browser) use ($month) {
                $browser->click($month);
            })
            ->within('@day-list', function (Browser $browser) use ($day) {
                $browser->click($day);
            });
    }
}
```

<a name="using-components"></a>
### Uso de componentes

Una vez definido el componente, podemos seleccionar fácilmente una fecha dentro del selector de fecha desde cualquier prueba. Y, si cambia la lógica necesaria para seleccionar una fecha, solo necesitamos actualizar el componente:

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\DatabaseMigrations;
use Tests\Browser\Components\DatePicker;

pest()->use(DatabaseMigrations::class);

test('basic example', function () {
    $this->browse(function (Browser $browser) {
        $browser->visit('/')
            ->within(new DatePicker, function (Browser $browser) {
                $browser->selectDate(2019, 1, 30);
            })
            ->assertSee('January');
    });
});
```

```php tab=PHPUnit
<?php

namespace Tests\Browser;

use Illuminate\Foundation\Testing\DatabaseMigrations;
use Laravel\Dusk\Browser;
use Tests\Browser\Components\DatePicker;
use Tests\DuskTestCase;

class ExampleTest extends DuskTestCase
{
    /**
     * A basic component test example.
     */
    public function test_basic_example(): void
    {
        $this->browse(function (Browser $browser) {
            $browser->visit('/')
                ->within(new DatePicker, function (Browser $browser) {
                    $browser->selectDate(2019, 1, 30);
                })
                ->assertSee('January');
        });
    }
}
```

El método `component` puede utilizarse para recuperar una instancia del navegador delimitada al componente indicado:

```php
$datePicker = $browser->component(new DatePickerComponent);

$datePicker->selectDate(2019, 1, 30);

$datePicker->assertSee('January');
```

<a name="continuous-integration"></a>
## Integración continua

> [!WARNING]
> La mayoría de las configuraciones de integración continua de Dusk esperan que su aplicación Laravel se sirva utilizando el servidor de desarrollo integrado de PHP en el puerto 8000. Por lo tanto, antes de continuar, debe asegurarse de que su entorno de integración continua tenga un valor de variable de entorno `APP_URL` de `http://127.0.0.1:8000`:

<a name="running-tests-on-heroku-ci"></a>
### Heroku CI

Para ejecutar pruebas de Dusk en [Heroku CI](https://www.heroku.com/continuous-integration), agregue el siguiente buildpack de Google Chrome y scripts a su archivo `app.json` de Heroku:

```json
{
  "environments": {
    "test": {
      "buildpacks": [
        { "url": "heroku/php" },
        { "url": "https://github.com/heroku/heroku-buildpack-chrome-for-testing" }
      ],
      "scripts": {
        "test-setup": "cp .env.testing .env",
        "test": "nohup bash -c './vendor/laravel/dusk/bin/chromedriver-linux --port=9515 > /dev/null 2>&1 &' && nohup bash -c 'php artisan serve --no-reload > /dev/null 2>&1 &' && php artisan dusk"
      }
    }
  }
}
```

<a name="running-tests-on-travis-ci"></a>
### Travis CI

Para ejecutar sus pruebas de Dusk en [Travis CI](https://travis-ci.org), utilice la siguiente configuración de `.travis.yml`. Dado que Travis CI no es un entorno gráfico, necesitaremos realizar algunos pasos adicionales para iniciar un navegador Chrome. Además, utilizaremos `php artisan serve` para iniciar el servidor web integrado de PHP:

```yaml
language: php

php:
  - 8.2

addons:
  chrome: stable

install:
  - cp .env.testing .env
  - travis_retry composer install --no-interaction --prefer-dist
  - php artisan key:generate
  - php artisan dusk:chrome-driver

before_script:
  - google-chrome-stable --headless --disable-gpu --remote-debugging-port=9222 http://localhost &
  - php artisan serve --no-reload &

script:
  - php artisan dusk
```

<a name="running-tests-on-github-actions"></a>
### GitHub Actions

Si está utilizando [GitHub Actions](https://github.com/features/actions) para ejecutar sus pruebas de Dusk, puede utilizar el siguiente archivo de configuración como punto de partida. Al igual que TravisCI, utilizaremos el comando `php artisan serve` para iniciar el servidor web integrado de PHP:

```yaml
name: CI
on: [push]
jobs:

  dusk-php:
    runs-on: ubuntu-latest
    env:
      APP_URL: "http://127.0.0.1:8000"
      DB_USERNAME: root
      DB_PASSWORD: root
      MAIL_MAILER: log
    steps:
      - uses: actions/checkout@v5
      - name: Prepare The Environment
        run: cp .env.example .env
      - name: Create Database
        run: |
          sudo systemctl start mysql
          mysql --user="root" --password="root" -e "CREATE DATABASE \`my-database\` character set UTF8mb4 collate utf8mb4_bin;"
      - name: Install Composer Dependencies
        run: composer install --no-progress --prefer-dist --optimize-autoloader
      - name: Generate Application Key
        run: php artisan key:generate
      - name: Upgrade Chrome Driver
        run: php artisan dusk:chrome-driver --detect
      - name: Start Chrome Driver
        run: ./vendor/laravel/dusk/bin/chromedriver-linux --port=9515 &
      - name: Run Laravel Server
        run: php artisan serve --no-reload &
      - name: Run Dusk Tests
        run: php artisan dusk
      - name: Upload Screenshots
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: screenshots
          path: tests/Browser/screenshots
      - name: Upload Console Logs
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: console
          path: tests/Browser/console
```

<a name="running-tests-on-chipper-ci"></a>
### Chipper CI

Si está utilizando [Chipper CI](https://chipperci.com) para ejecutar sus pruebas de Dusk, puede utilizar el siguiente archivo de configuración como punto de partida. Utilizaremos el servidor integrado de PHP para ejecutar Laravel de modo que podamos escuchar solicitudes:

```yaml
# file .chipperci.yml
version: 1

environment:
  php: 8.2
  node: 16

# Incluir Chrome en el entorno de compilación
services:
  - dusk

# Build all commits
on:
   push:
      branches: .*

pipeline:
  - name: Setup
    cmd: |
      cp -v .env.example .env
      composer install --no-interaction --prefer-dist --optimize-autoloader
      php artisan key:generate

      # Crear un archivo env de Dusk, asegurando que APP_URL use BUILD_HOST
      cp -v .env .env.dusk.ci
      sed -i "s@APP_URL=.*@APP_URL=http://$BUILD_HOST:8000@g" .env.dusk.ci

  - name: Compile Assets
    cmd: |
      npm ci --no-audit
      npm run build

  - name: Browser Tests
    cmd: |
      php -S [::0]:8000 -t public 2>server.log &
      sleep 2
      php artisan dusk:chrome-driver $CHROME_DRIVER
      php artisan dusk --env=ci
```

Para obtener más información sobre cómo ejecutar pruebas de Dusk en Chipper CI, incluido cómo utilizar bases de datos, consulte la [documentación oficial de Chipper CI](https://chipperci.com/docs/testing/laravel-dusk-new/).
