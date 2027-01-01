# Pruebas de base de datos

- [Introducción](#introduction)
    - [Restablecimiento de la base de datos después de cada prueba](#resetting-the-database-after-each-test)
- [Fábricas de modelos](#model-factories)
- [Ejecución de seeders](#running-seeders)
- [Aserciones disponibles](#available-assertions)

<a name="introduction"></a>
## Introducción

Laravel proporciona una variedad de herramientas y aserciones útiles para facilitar la prueba de sus aplicaciones con base de datos. Además, las fábricas de modelos y los seeders de Laravel facilitan la creación de registros de prueba en la base de datos utilizando los modelos y las relaciones de Eloquent de su aplicación. En la siguiente documentación se analizarán todas estas potentes características documentadas.

<a name="resetting-the-database-after-each-test"></a>
### Restablecimiento de la base de datos después de cada prueba

Antes de seguir adelante, conversemos sobre cómo restablecer su base de datos después de cada una de sus pruebas para que los datos de una prueba anterior no interfieran con las pruebas siguientes. El trait `Illuminate\Foundation\Testing\RefreshDatabase` incluido en Laravel se encargará de esto por usted. Simplemente use el trait en su clase de prueba:

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);

test('basic example', function () {
    $response = $this->get('/');

    // ...
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    use RefreshDatabase;

    /**
     * A basic functional test example.
     */
    public function test_basic_example(): void
    {
        $response = $this->get('/');

        // ...
    }
}
```

El trait `Illuminate\Foundation\Testing\RefreshDatabase` no migra su base de datos si su esquema está al día. En su lugar, solo ejecutará la prueba dentro de una transacción de base de datos. Por lo tanto, es posible que cualquier registro agregado a la base de datos por los casos de prueba que no utilizan este trait siga existiendo en la base de datos.

Si desea restablecer totalmente la base de datos, puede usar en su lugar los traits `Illuminate\Foundation\Testing\DatabaseMigrations` o `Illuminate\Foundation\Testing\DatabaseTruncation`. Sin embargo, ambas opciones son significativamente más lentas que el trait `RefreshDatabase`.

<a name="model-factories"></a>
## Fábricas de modelos

Al probar, es posible que necesite insertar algunos registros en su base de datos antes de ejecutar su prueba. En lugar de especificar manualmente el valor de cada columna al crear estos datos de prueba, Laravel le permite definir un conjunto de atributos predeterminados para cada uno de sus [modelos de Eloquent](/docs/{{version}}/eloquent) utilizando [fábricas de modelos](/docs/{{version}}/eloquent-factories).

Para obtener más información sobre la creación y utilización de fábricas de modelos para crear modelos, consulte la [documentación completa de fábricas de modelos](/docs/{{version}}/eloquent-factories). Una vez que haya definido una fábrica de modelos, puede utilizar la fábrica dentro de su prueba para crear modelos:

```php tab=Pest
use App\Models\User;

test('models can be instantiated', function () {
    $user = User::factory()->create();

    // ...
});
```

```php tab=PHPUnit
use App\Models\User;

public function test_models_can_be_instantiated(): void
{
    $user = User::factory()->create();

    // ...
}
```

<a name="running-seeders"></a>
## Ejecución de seeders

Si desea utilizar [seeders de base de datos](/docs/{{version}}/seeding) para poblar su base de datos durante una prueba de funcionalidad, puede invocar el método `seed`. De forma predeterminada, el método `seed` ejecutará el `DatabaseSeeder`, que deberá ejecutar todos sus demás seeders. Como alternativa, puede pasar un nombre de clase de seeder específico al método `seed`:

```php tab=Pest
<?php

use Database\Seeders\OrderStatusSeeder;
use Database\Seeders\TransactionStatusSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;

pest()->use(RefreshDatabase::class);

test('orders can be created', function () {
    // Run the DatabaseSeeder...
    $this->seed();

    // Run a specific seeder...
    $this->seed(OrderStatusSeeder::class);

    // ...

    // Run an array of specific seeders...
    $this->seed([
        OrderStatusSeeder::class,
        TransactionStatusSeeder::class,
        // ...
    ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Database\Seeders\OrderStatusSeeder;
use Database\Seeders\TransactionStatusSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    use RefreshDatabase;

    /**
     * Probar la creación de un nuevo pedido
     */
    public function test_orders_can_be_created(): void
    {
        // Ejecutar el DatabaseSeeder
        $this->seed();

        // Run a specific seeder...
        $this->seed(OrderStatusSeeder::class);

        // ...

        // Run an array of specific seeders...
        $this->seed([
            OrderStatusSeeder::class,
            TransactionStatusSeeder::class,
            // ...
        ]);
    }
}
```

Como alternativa, puede configurar Laravel para que ejecute automáticamente los seeders en la base de datos antes de cada prueba que utilice el trait `RefreshDatabase`. Para ello, agregue el atributo `Seed` a la clase base de pruebas:

```php
<?php

namespace Tests;

use Illuminate\Foundation\Testing\Attributes\Seed;
use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

#[Seed]
abstract class TestCase extends BaseTestCase
{
}
```

Cuando el atributo `Seed` esté presente, la prueba ejecutará la clase `Database\Seeders\DatabaseSeeder` antes de cada prueba que utilice el trait `RefreshDatabase`. Sin embargo, puede especificar un seeder específico que deberá ejecutarse utilizando el atributo `Seeder` en su clase de prueba:

```php
<?php

namespace Tests\Feature;

use Database\Seeders\OrderStatusSeeder;
use Illuminate\Foundation\Testing\Attributes\Seeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

#[Seeder(OrderStatusSeeder::class)]
class OrderTest extends TestCase
{
    use RefreshDatabase;

    // ...
}
```

<a name="available-assertions"></a>
## Aserciones disponibles

Laravel proporciona varias aserciones de base de datos para sus pruebas de funcionalidad de [Pest](https://pestphp.com) o [PHPUnit](https://phpunit.de). A continuación se analizará cada una de estas aserciones.

<a name="assert-database-count"></a>
#### assertDatabaseCount

Afirma que una tabla de la base de datos contiene el número de registros indicado:

```php
$this->assertDatabaseCount('users', 5);
```

También puede pasar un arreglo de tablas y sus recuentos de registros esperados para afirmar los recuentos de varias tablas a la vez. Los nombres de clases de modelos pueden utilizarse en lugar de los nombres de tablas:

```php
$this->assertDatabaseCount([
    'users' => 5,
    Post::class => 10,
]);
```

<a name="assert-database-empty"></a>
#### assertDatabaseEmpty

Afirma que una tabla de la base de datos no contiene registros:

```php
$this->assertDatabaseEmpty('users');
```

<a name="assert-database-has"></a>
#### assertDatabaseHas

Afirma que una tabla de la base de datos contiene registros que coinciden con las restricciones de consulta de clave/valor indicadas:

```php
$this->assertDatabaseHas('users', [
    'email' => 'sally@example.com',
]);
```

<a name="assert-database-missing"></a>
#### assertDatabaseMissing

Afirma que una tabla de la base de datos no contiene registros que cumplen las condiciones de consulta especificadas para los pares clave-valor:

```php
$this->assertDatabaseMissing('users', [
    'email' => 'sally@example.com',
]);
```

<a name="assert-deleted"></a>
#### assertSoftDeleted

El método `assertSoftDeleted` puede utilizarse para afirmar que un modelo de Eloquent dado ha sido "eliminado lógicamente":

```php
$this->assertSoftDeleted($user);
```

<a name="assert-not-deleted"></a>
#### assertNotSoftDeleted

El método `assertNotSoftDeleted` puede utilizarse para afirmar que un modelo de Eloquent dado no ha sido "eliminado lógicamente":

```php
$this->assertNotSoftDeleted($user);
```

<a name="assert-model-exists"></a>
#### assertModelExists

Afirma que un modelo dado o una colección de modelos existe en la base de datos:

```php
use App\Models\User;

$user = User::factory()->create();

$this->assertModelExists($user);
```

<a name="assert-model-missing"></a>
#### assertModelMissing

Afirma que un modelo dado o una colección de modelos no existe en la base de datos:

```php
use App\Models\User;

$user = User::factory()->create();

$user->delete();

$this->assertModelMissing($user);
```

<a name="expects-database-query-count"></a>
#### expectsDatabaseQueryCount

El método `expectsDatabaseQueryCount` puede invocarse al principio de su prueba para especificar el número total de consultas a la base de datos que espera que se ejecuten durante ella. Si el número real de consultas ejecutadas no coincide exactamente con esta expectativa, la prueba fallará:

```php
$this->expectsDatabaseQueryCount(5);

// Test...
```
