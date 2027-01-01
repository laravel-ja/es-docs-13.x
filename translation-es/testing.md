# Pruebas: Primeros pasos

- [Introducción](#introduction)
- [Entorno](#environment)
- [Creación de pruebas](#creating-tests)
- [Ejecución de pruebas](#running-tests)
    - [Ejecución de pruebas en paralelo](#running-tests-in-parallel)
    - [Generación de informes de cobertura de pruebas](#reporting-test-coverage)
    - [Elaboración de perfiles de las pruebas](#profiling-tests)
- [Caché de configuración](#configuration-caching)
- [Caché del descubrimiento de eventos](#event-discovery-caching)

<a name="introduction"></a>
## Introducción

Laravel está diseñado teniendo en cuenta las pruebas. De hecho, el soporte para realizar pruebas con [Pest](https://pestphp.com) y [PHPUnit](https://phpunit.de) está incluido de forma predeterminada y ya se ha configurado un archivo `phpunit.xml` para tu aplicación. El framework también incluye métodos de ayuda prácticos que te permiten realizar pruebas de tus aplicaciones de forma expresiva.

De forma predeterminada, el directorio `tests` de tu aplicación contiene dos directorios: `Feature` y `Unit`. Las pruebas unitarias son pruebas que se centran en una parte muy pequeña y aislada de tu código. De hecho, la mayoría de las pruebas unitarias probablemente se centran en un único método. Las pruebas dentro de tu directorio de pruebas "Unit" no arrancan tu aplicación de Laravel y, por lo tanto, no pueden acceder a la base de datos de tu aplicación ni a otros servicios del framework.

Las pruebas de funcionalidad pueden probar una parte más amplia de tu código, incluyendo cómo interactúan varios objetos entre sí o incluso una solicitud HTTP completa a un endpoint JSON. **En general, la mayoría de tus pruebas deberían ser pruebas de funcionalidad. Este tipo de pruebas proporcionan la mayor confianza de que tu sistema, en su conjunto, funciona como se espera.**

Se proporciona un archivo `ExampleTest.php` en los directorios de pruebas `Feature` y `Unit`. Después de instalar una nueva aplicación de Laravel, ejecuta los comandos `vendor/bin/pest`, `vendor/bin/phpunit` o `php artisan test` para ejecutar tus pruebas.

<a name="environment"></a>
## Entorno

Al ejecutar pruebas, Laravel configurará automáticamente el [entorno de configuración](/docs/{{version}}/configuration#environment-configuration) como `testing` debido a las variables de entorno definidas en el archivo `phpunit.xml`. Laravel también configura automáticamente la sesión y la caché con el controlador `array` para que no se persistan datos de sesión ni de caché durante las pruebas.

Puedes definir otros valores de configuración del entorno de pruebas según sea necesario. Las variables de entorno `testing` pueden configurarse en el archivo `phpunit.xml` de tu aplicación, pero asegúrate de borrar la caché de configuración con el comando de Artisan `config:clear` antes de ejecutar tus pruebas!

<a name="the-env-testing-environment-file"></a>
#### El archivo de entorno `.env.testing`

Además, puedes crear un archivo `.env.testing` en la raíz de tu proyecto. Este archivo se usará en lugar del archivo `.env` al ejecutar pruebas con Pest y PHPUnit o al ejecutar comandos de Artisan con la opción `--env=testing`.

<a name="creating-tests"></a>
## Creación de pruebas

Para crear un nuevo caso de prueba, usa el comando de Artisan `make:test`. De forma predeterminada, las pruebas se ubicarán en el directorio `tests/Feature`:

```shell
php artisan make:test UserTest
```

Si deseas crear una prueba dentro del directorio `tests/Unit`, puedes usar la opción `--unit` al ejecutar el comando `make:test`:

```shell
php artisan make:test UserTest --unit
```

Si tienes una clase de prueba que depende en gran medida de las funciones de pruebas de Laravel, pero un método de prueba específico no necesita que el framework esté arrancado, puedes aplicar el atributo `#[UnitTest]` a ese método para omitir el arranque de la aplicación solo para esa prueba.

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\Attributes\UnitTest;
use Tests\TestCase;

class LocationServiceTest extends TestCase
{
    public function test_get_coordinates_resolves_address(): void
    {
        // This test uses Laravel's testing features...
    }

    #[UnitTest]
    public function test_get_state_returns_state_from_abbreviation(): void
    {
        // Esta prueba se ejecuta sin iniciar la aplicación
    }
}
```

> [!NOTE]
> Los stubs de prueba pueden personalizarse mediante la [publicación de stubs](/docs/{{version}}/artisan#stub-customization).

Una vez generado el caso de prueba, puedes definir la prueba como lo harías normalmente usando Pest o PHPUnit. Para ejecutar tus pruebas, ejecuta el comando `vendor/bin/pest`, `vendor/bin/phpunit` o `php artisan test` desde tu terminal:

```php tab=Pest
<?php

test('basic', function () {
    expect(true)->toBeTrue();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Unit;

use PHPUnit\Framework\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_basic_test(): void
    {
        $this->assertTrue(true);
    }
}
```

> [!WARNING]
> Si defines tus propios métodos `setUp` / `tearDown` dentro de una clase de prueba, asegúrate de llamar a los métodos respectivos `parent::setUp()` / `parent::tearDown()` en la clase padre. Normalmente, debes invocar `parent::setUp()` al comienzo de tu propio método `setUp`, e invocar `parent::tearDown()` al final de tu método `tearDown`.

<a name="running-tests"></a>
## Ejecución de pruebas

Como se mencionó anteriormente, una vez que hayas escrito tus pruebas, puedes ejecutarlas usando `pest` o `phpunit`:

```shell tab=Pest
./vendor/bin/pest
```

```shell tab=PHPUnit
./vendor/bin/phpunit
```

Además de los comandos `pest` o `phpunit`, puedes usar el comando `test` de Artisan para ejecutar tus pruebas. El ejecutor de pruebas de Artisan proporciona informes detallados de las pruebas para facilitar el desarrollo y la depuración:

```shell
php artisan test
```

Cualquier argumento que pueda pasarse a los comandos `pest` o `phpunit` también puede pasarse al comando `test` de Artisan:

```shell
php artisan test --testsuite=Feature --stop-on-failure
```

<a name="running-tests-in-parallel"></a>
### Ejecución de pruebas en paralelo

De forma predeterminada, Laravel y Pest / PHPUnit ejecutan tus pruebas de forma secuencial dentro de un único proceso. Sin embargo, puedes reducir en gran medida el tiempo necesario para ejecutar tus pruebas ejecutándolas simultáneamente en varios procesos. Para comenzar, debes instalar el paquete de Composer `brianium/paratest` como dependencia "dev". A continuación, incluye la opción `--parallel` al ejecutar el comando `test` de Artisan:

```shell
composer require brianium/paratest --dev

php artisan test --parallel
```

De forma predeterminada, Laravel creará tantos procesos como núcleos de CPU disponibles haya en tu máquina. Sin embargo, puedes ajustar la cantidad de procesos usando la opción `--processes`:

```shell
php artisan test --parallel --processes=4
```

> [!WARNING]
> Al ejecutar pruebas en paralelo, algunas opciones de Pest / PHPUnit (como `--do-not-cache-result`) pueden no estar disponibles.

<a name="parallel-testing-and-databases"></a>
#### Pruebas en paralelo y bases de datos

Siempre que hayas configurado una conexión de base de datos principal, Laravel se encarga automáticamente de crear y migrar una base de datos de prueba para cada proceso paralelo que esté ejecutando tus pruebas. A las bases de datos de prueba se les agregará un token de proceso como sufijo, que es único por proceso. Por ejemplo, si tienes dos procesos de prueba en paralelo, Laravel creará y usará las bases de datos de prueba `your_db_test_1` y `your_db_test_2`.

De forma predeterminada, las bases de datos de prueba persisten entre llamadas al comando `test` de Artisan para poder reutilizarse en invocaciones posteriores de `test`. Sin embargo, puedes volver a crearlas usando la opción `--recreate-databases`:

```shell
php artisan test --parallel --recreate-databases
```

<a name="parallel-testing-hooks"></a>
#### Hooks para pruebas en paralelo

Ocasionalmente, es posible que necesites preparar ciertos recursos utilizados por las pruebas de tu aplicación para que varios procesos de prueba puedan usarlos de forma segura.

Usando la fachada `ParallelTesting`, puedes especificar el código que se ejecutará en el `setUp` y el `tearDown` de un proceso o caso de prueba. Las closures proporcionadas reciben las variables `$token` y `$testCase`, que contienen el token del proceso y el caso de prueba actual, respectivamente:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\ParallelTesting;
use Illuminate\Support\ServiceProvider;
use PHPUnit\Framework\TestCase;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        ParallelTesting::setUpProcess(function (int $token) {
            // ...
        });

        ParallelTesting::setUpTestCase(function (int $token, TestCase $testCase) {
            // ...
        });

        // Se ejecuta cuando se crea una base de datos de prueba
        ParallelTesting::setUpTestDatabase(function (string $database, int $token) {
            Artisan::call('db:seed');
        });

        ParallelTesting::tearDownTestCase(function (int $token, TestCase $testCase) {
            // ...
        });

        ParallelTesting::tearDownProcess(function (int $token) {
            // ...
        });
    }
}
```

<a name="accessing-the-parallel-testing-token"></a>
#### Acceso al token de las pruebas en paralelo

Si deseas acceder al "token" del proceso paralelo actual desde cualquier otra ubicación en el código de prueba de tu aplicación, puedes usar el método `token`. Este token es un identificador de cadena único para un proceso de prueba individual y puede usarse para segmentar recursos entre procesos de prueba en paralelo. Por ejemplo, Laravel agrega automáticamente este token al final de las bases de datos de prueba creadas por cada proceso de pruebas en paralelo:

    $token = ParallelTesting::token();

<a name="reporting-test-coverage"></a>
### Generación de informes de cobertura de pruebas

> [!WARNING]
> Esta función requiere [Xdebug](https://xdebug.org) o [PCOV](https://pecl.php.net/package/pcov).

Al ejecutar las pruebas de tu aplicación, es posible que desees determinar si tus casos de prueba cubren realmente el código de la aplicación y cuánto código de la aplicación se usa al ejecutar tus pruebas. Para lograrlo, puedes proporcionar la opción `--coverage` al invocar el comando `test`:

```shell
php artisan test --coverage
```

<a name="enforcing-a-minimum-coverage-threshold"></a>
#### Aplicación de un umbral mínimo de cobertura

Puedes usar la opción `--min` para definir un umbral mínimo de cobertura de pruebas para tu aplicación. El conjunto de pruebas fallará si no se alcanza este umbral:

```shell
php artisan test --coverage --min=80.3
```

<a name="profiling-tests"></a>
### Elaboración de perfiles de las pruebas

El ejecutor de pruebas de Artisan también incluye un mecanismo práctico para enumerar las pruebas más lentas de tu aplicación. Invoca el comando `test` con la opción `--profile` para ver una lista de tus diez pruebas más lentas, lo que te permitirá investigar fácilmente qué pruebas pueden mejorarse para acelerar tu conjunto de pruebas:

```shell
php artisan test --profile
```

<a name="configuration-caching"></a>
## Caché de configuración

Al ejecutar pruebas, Laravel arranca la aplicación para cada método de prueba individual. Sin un archivo de configuración en caché, cada archivo de configuración de tu aplicación debe cargarse al comienzo de una prueba. Para compilar la configuración una sola vez y reutilizarla en todas las pruebas de una sola ejecución, puedes usar el trait `Illuminate\Foundation\Testing\WithCachedConfig`:

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\WithCachedConfig;

pest()->use(WithCachedConfig::class);

// ...
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\WithCachedConfig;
use Tests\TestCase;

class ConfigTest extends TestCase
{
    use WithCachedConfig;

    // ...
}
```

<a name="event-discovery-caching"></a>
## Caché del descubrimiento de eventos

Para evitar escanear las rutas de [descubrimiento de eventos](/docs/{{version}}/events#event-discovery) de tu aplicación cada vez que Laravel inicia la aplicación para ejecutar una prueba, puedes usar el trait `Illuminate\Foundation\Testing\WithCachedEvents`. Las pruebas que usan este trait reutilizan los listeners descubiertos en memoria dentro del mismo proceso de prueba:

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\WithCachedEvents;

pest()->use(WithCachedEvents::class);

// ...
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\WithCachedEvents;
use Tests\TestCase;

class EventTest extends TestCase
{
    use WithCachedEvents;

    // ...
}
```

Si tus pruebas dependen de diferentes [listeners descubiertos dinámicamente](/docs/{{version}}/events#dynamic-event-discovery), no uses el trait en esas pruebas para que Laravel descubra sus listeners cada vez.
