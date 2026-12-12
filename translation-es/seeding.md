# Base de datos: Seeders (siembra)

- [Introducción](#introduction)
- [Escritura de seeders](#writing-seeders)
    - [Uso de fábricas de modelos](#using-model-factories)
    - [Invocación de seeders adicionales](#calling-additional-seeders)
    - [Silenciar eventos de modelo](#muting-model-events)
- [Ejecución de seeders](#running-seeders)

<a name="introduction"></a>
## Introducción

Laravel incluye la capacidad de sembrar su base de datos con datos utilizando clases sembradoras (seeders). Todas las clases sembradoras se almacenan en el directorio `database/seeders`. De forma predeterminada, se define para usted una clase `DatabaseSeeder`. Desde esta clase, puede utilizar el método `call` para ejecutar otras clases sembradoras, lo que le permite controlar el orden de la siembra.

> [!NOTE]
> La [protección contra asignación masiva](/docs/{{version}}/eloquent#mass-assignment) se deshabilita automáticamente durante la siembra de la base de datos.

<a name="writing-seeders"></a>
## Escritura de seeders

Para generar un seeder, ejecute el [comando Artisan](/docs/{{version}}/artisan) `make:seeder`. Todos los seeders generados por el framework se colocarán en el directorio `database/seeders`:

```shell
php artisan make:seeder UserSeeder
```

Una clase seeder contiene por defecto un solo método: `run`. Este método se invoca cuando se ejecuta el [comando Artisan](/docs/{{version}}/artisan) `db:seed`. Dentro del método `run`, puede insertar datos en su base de datos como desee. Puede utilizar el [constructor de consultas](/docs/{{version}}/queries) para insertar datos manualmente o puede utilizar las [fábricas de modelos de Eloquent](/docs/{{version}}/eloquent-factories).

Como ejemplo, modifiquemos la clase `DatabaseSeeder` predeterminada y agreguemos una instrucción de inserción a la base de datos al método `run`:

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;

class DatabaseSeeder extends Seeder
{
    /**
     * Run the database seeders.
     */
    public function run(): void
    {
        DB::table('users')->insert([
            'name' => Str::random(10),
            'email' => Str::random(10).'@example.com',
            'password' => Hash::make('password'),
        ]);
    }
}
```

> [!NOTE]
> Puede indicar por tipo (type-hint) cualquier dependencia que necesite dentro de la firma del método `run`. Estas se resolverán automáticamente mediante el [contenedor de servicios](/docs/{{version}}/container) de Laravel.

<a name="using-model-factories"></a>
### Uso de fábricas de modelos

Por supuesto, especificar manualmente los atributos de cada semilla de modelo resulta engorroso. En su lugar, puede utilizar las [fábricas de modelos](/docs/{{version}}/eloquent-factories) para generar cómodamente grandes cantidades de registros en la base de datos. Primero, revise la [documentación de fábricas de modelos](/docs/{{version}}/eloquent-factories) para aprender cómo definir sus fábricas.

Por ejemplo, creemos 50 usuarios, cada uno con una publicación relacionada:

```php
use App\Models\User;

/**
 * Run the database seeders.
 */
public function run(): void
{
    User::factory()
        ->count(50)
        ->hasPosts(1)
        ->create();
}
```

<a name="calling-additional-seeders"></a>
### Invocación de seeders adicionales

Dentro de la clase `DatabaseSeeder`, puede utilizar el método `call` para ejecutar clases sembradoras adicionales. Utilizar el método `call` le permite dividir la siembra de su base de datos en múltiples archivos, de modo que ninguna clase seeder individual se haga demasiado grande. El método `call` acepta un arreglo de clases seeder que deben ejecutarse:

```php
/**
 * Run the database seeders.
 */
public function run(): void
{
    $this->call([
        UserSeeder::class,
        PostSeeder::class,
        CommentSeeder::class,
    ]);
}
```

<a name="muting-model-events"></a>
### Silenciar eventos de modelo

Mientras ejecuta las siembras, es posible que desee evitar que los modelos envíen eventos. Puede lograrlo utilizando el trait `WithoutModelEvents`. Cuando se utiliza, el trait `WithoutModelEvents` garantiza que no se envíe ningún evento de modelo, incluso si se ejecutan clases sembradoras adicionales mediante el método `call`:

```php
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use Illuminate\Database\Console\Seeds\WithoutModelEvents;

class DatabaseSeeder extends Seeder
{
    use WithoutModelEvents;

    /**
     * Run the database seeders.
     */
    public function run(): void
    {
        $this->call([
            UserSeeder::class,
        ]);
    }
}
```

<a name="running-seeders"></a>
## Ejecución de seeders

Puede ejecutar el comando Artisan `db:seed` para sembrar su base de datos. De forma predeterminada, el comando `db:seed` ejecuta la clase `Database\Seeders\DatabaseSeeder`, que a su vez puede invocar otras clases sembradoras. Sin embargo, puede utilizar la opción `--class` para especificar una clase seeder específica que se ejecutará de forma individual:

```shell
php artisan db:seed

php artisan db:seed --class=UserSeeder
```

También puede sembrar su base de datos utilizando el comando `migrate:fresh` en combinación con la opción `--seed`, que eliminará todas las tablas y volverá a ejecutar todas sus migraciones. Este comando es útil para reconstruir su base de datos por completo. La opción `--seeder` puede utilizarse para especificar un seeder específico que se ejecutará:

```shell
php artisan migrate:fresh --seed

php artisan migrate:fresh --seed --seeder=UserSeeder
```

<a name="forcing-seeding-production"></a>
#### Forzar la ejecución de seeders en producción

Algunas operaciones de siembra pueden provocar que altere o pierda datos. Para protegerlo de ejecutar comandos de siembra contra su base de datos de producción, se le solicitará confirmación antes de ejecutar los seeders en el entorno `production`. Para forzar la ejecución de los seeders sin que se le solicite confirmación, utilice la bandera `--force`:

```shell
php artisan db:seed --force
```
