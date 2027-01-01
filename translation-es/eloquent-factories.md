# Eloquent: Fábricas de modelos

- [Introducción](#introduction)
- [Definición de fábricas de modelos](#defining-model-factories)
    - [Generación de fábricas](#generating-factories)
    - [Estados de fábrica](#factory-states)
    - [Callbacks de fábrica](#factory-callbacks)
- [Creación de modelos utilizando fábricas](#creating-models-using-factories)
    - [Instanciación de modelos](#instantiating-models)
    - [Persistencia de modelos](#persisting-models)
    - [Secuencias](#sequences)
- [Relaciones de fábrica](#factory-relationships)
    - [Relaciones Has Many](#has-many-relationships)
    - [Relaciones Belongs To](#belongs-to-relationships)
    - [Relaciones Many to Many](#many-to-many-relationships)
    - [Relaciones polimórficas](#polymorphic-relationships)
    - [Definición de relaciones dentro de fábricas](#defining-relationships-within-factories)
    - [Reciclaje de un modelo existente para relaciones](#recycling-an-existing-model-for-relationships)

<a name="introduction"></a>
## Introducción

Al probar su aplicación o al sembrar su base de datos, es posible que necesite insertar algunos registros en la base de datos. En lugar de especificar manualmente el valor de cada columna, Laravel le permite definir un conjunto de atributos predeterminados para cada uno de sus [modelos de Eloquent](/docs/{{version}}/eloquent) utilizando fábricas de modelos.

Para ver un ejemplo de cómo escribir una fábrica, consulte el archivo `database/factories/UserFactory.php` de su aplicación. Esta fábrica se incluye en todas las aplicaciones nuevas de Laravel y contiene la siguiente definición de fábrica:

```php
namespace Database\Factories;

use Illuminate\Database\Eloquent\Factories\Factory;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;

/**
 * @extends \Illuminate\Database\Eloquent\Factories\Factory<\App\Models\User>
 */
class UserFactory extends Factory
{
    /**
     * La contraseña actual que está usando la factory
     */
    protected static ?string $password;

    /**
     * Definir el estado predeterminado del modelo
     *
     * @return array<string, mixed>
     */
    public function definition(): array
    {
        return [
            'name' => fake()->name(),
            'email' => fake()->unique()->safeEmail(),
            'email_verified_at' => now(),
            'password' => static::$password ??= Hash::make('password'),
            'remember_token' => Str::random(10),
        ];
    }

    /**
     * Indicar que la dirección de correo electrónico del modelo debe estar sin verificar
     */
    public function unverified(): static
    {
        return $this->state(fn (array $attributes) => [
            'email_verified_at' => null,
        ]);
    }
}
```

Como puede ver, en su forma más básica, las fábricas son clases que extienden la clase base de fábrica de Laravel y definen un método `definition`. El método `definition` devuelve el conjunto predeterminado de valores de atributos que deben aplicarse al crear un modelo utilizando la fábrica.

A través de la función auxiliar `fake`, las fábricas tienen acceso a la biblioteca de PHP [Faker](https://github.com/FakerPHP/Faker), que le permite generar convenientemente diversos tipos de datos aleatorios para pruebas y para la siembra de datos.

> [!NOTE]
> Puede cambiar la configuración regional de Faker de su aplicación actualizando la opción `faker_locale` en su archivo de configuración `config/app.php`.

<a name="defining-model-factories"></a>
## Definición de fábricas de modelos

<a name="generating-factories"></a>
### Generación de fábricas

Para crear una fábrica, ejecute el [comando de Artisan](/docs/{{version}}/artisan) `make:factory`:

```shell
php artisan make:factory PostFactory
```

La nueva clase de fábrica se ubicará en su directorio `database/factories`.

<a name="factory-and-model-discovery-conventions"></a>
#### Convenciones de descubrimiento de modelos y fábricas

Una vez que haya definido sus fábricas, puede utilizar el método estático `factory` que el trait `Illuminate\Database\Eloquent\Factories\HasFactory` proporciona a sus modelos para crear una instancia de fábrica para ese modelo.

El método `factory` del trait `HasFactory` utilizará convenciones para determinar la fábrica adecuada para el modelo al que se asigna el trait. Específicamente, el método buscará una fábrica en el espacio de nombres `Database\Factories` que tenga un nombre de clase coincidente con el nombre del modelo y tenga el sufijo `Factory`. Si estas convenciones no se aplican a su aplicación o fábrica en particular, puede agregar el atributo `UseFactory` al modelo para especificar manualmente la fábrica del modelo:

```php
use Illuminate\Database\Eloquent\Attributes\UseFactory;
use Database\Factories\Administration\FlightFactory;

#[UseFactory(FlightFactory::class)]
class Flight extends Model
{
    // ...
}
```

Como alternativa, puede sobrescribir el método `newFactory` en su modelo para devolver directamente una instancia de la fábrica correspondiente del modelo:

```php
use Database\Factories\Administration\FlightFactory;

/**
 * Create a new factory instance for the model.
 */
protected static function newFactory()
{
    return FlightFactory::new();
}
```

A continuación, utilice el atributo `UseModel` en la fábrica correspondiente para especificar el modelo:

```php
use App\Administration\Flight;
use Illuminate\Database\Eloquent\Factories\Attributes\UseModel;
use Illuminate\Database\Eloquent\Factories\Factory;

#[UseModel(Flight::class)]
class FlightFactory extends Factory
{
    // ...
}
```

<a name="factory-states"></a>
### Estados de fábrica

Los métodos de manipulación de estados le permiten definir modificaciones independientes que pueden aplicarse a sus fábricas de modelos en cualquier combinación. Por ejemplo, su fábrica `Database\Factories\UserFactory` podría contener un método de estado `suspended` que modifica uno de sus valores de atributo predeterminados.

Los métodos de transformación de estado normalmente llaman al método `state` proporcionado por la clase base de fábrica de Laravel. El método `state` acepta un closure que recibirá el arreglo de atributos sin procesar definidos para la fábrica y debe devolver un arreglo de atributos que se modificarán:

```php
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * Indicate that the user is suspended.
 */
public function suspended(): Factory
{
    return $this->state(function (array $attributes) {
        return [
            'account_status' => 'suspended',
        ];
    });
}
```

<a name="trashed-state"></a>
#### Estado "Trashed"

Si su modelo de Eloquent puede [eliminarse de forma lógica](/docs/{{version}}/eloquent#soft-deleting), puede invocar el método de estado incorporado `trashed` para indicar que el modelo creado ya debe estar eliminado de forma lógica. No necesita definir manualmente el estado `trashed`, ya que está disponible automáticamente para todas las fábricas:

```php
use App\Models\User;

$user = User::factory()->trashed()->create();
```

<a name="factory-callbacks"></a>
### Callbacks de fábrica

Los callbacks de fábrica se registran utilizando los métodos `afterMaking` y `afterCreating` y le permiten realizar tareas adicionales después de instanciar un modelo o de crearlo. Debe registrar estos callbacks definiendo un método `configure` en su clase de fábrica. Laravel llamará a este método automáticamente cuando se instancie la fábrica:

```php
namespace Database\Factories;

use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

class UserFactory extends Factory
{
    /**
     * Configure the model factory.
     */
    public function configure(): static
    {
        return $this->afterMaking(function (User $user) {
            // ...
        })->afterCreating(function (User $user) {
            // ...
        });
    }

    // ...
}
```

También puede registrar callbacks de fábrica dentro de los métodos de estado para realizar tareas adicionales específicas de un estado determinado:

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Factory;

/**
 * Indicar que el usuario está suspendido
 */
public function suspended(): Factory
{
    return $this->state(function (array $attributes) {
        return [
            'account_status' => 'suspended',
        ];
    })->afterMaking(function (User $user) {
        // ...
    })->afterCreating(function (User $user) {
        // ...
    });
}
```

<a name="creating-models-using-factories"></a>
## Creación de modelos utilizando fábricas

<a name="instantiating-models"></a>
### Instanciación de modelos

Una vez que haya definido sus fábricas, puede utilizar el método estático `factory` que el trait `Illuminate\Database\Eloquent\Factories\HasFactory` proporciona a sus modelos para crear una instancia de la fábrica correspondiente a ese modelo. Echemos un vistazo a algunos ejemplos de creación de modelos. Primero, utilizaremos el método `make` para crear modelos sin persistirlos en la base de datos:

```php
use App\Models\User;

$user = User::factory()->make();
```

Puede crear una colección de muchos modelos utilizando el método `count`:

```php
$users = User::factory()->count(3)->make();
```

<a name="applying-states"></a>
#### Aplicación de estados

También puede aplicar cualquiera de sus [estados](#factory-states) a los modelos. Si desea aplicar múltiples transformaciones de estado a los modelos, simplemente puede llamar directamente a los métodos de transformación de estado:

```php
$users = User::factory()->count(5)->suspended()->make();
```

<a name="overriding-attributes"></a>
#### Sobrescritura de atributos

Si desea sobrescribir algunos de los valores predeterminados de sus modelos, puede pasar un arreglo de valores al método `make`. Solo se reemplazarán los atributos especificados, mientras que el resto de los atributos permanecerán con sus valores predeterminados según lo definido por la fábrica:

```php
$user = User::factory()->make([
    'name' => 'Abigail Otwell',
]);
```

Como alternativa, el método `state` puede llamarse directamente en la instancia de fábrica para transformar el estado en línea:

```php
$user = User::factory()->state([
    'name' => 'Abigail Otwell',
])->make();
```

> [!NOTE]
> La [protección contra asignación masiva](/docs/{{version}}/eloquent#mass-assignment) se deshabilita automáticamente al crear modelos utilizando fábricas.

<a name="persisting-models"></a>
### Persistencia de modelos

El método `create` crea instancias de modelo y las persiste en la base de datos utilizando el método `save` de Eloquent:

```php
use App\Models\User;

// Create a single App\Models\User instance...
$user = User::factory()->create();

// Create three App\Models\User instances...
$users = User::factory()->count(3)->create();
```

Puede sobrescribir los atributos predeterminados del modelo de la fábrica pasando un arreglo de atributos al método `create`:

```php
$user = User::factory()->create([
    'name' => 'Abigail',
]);
```

<a name="sequences"></a>
### Secuencias

A veces puede desear alternar el valor de un atributo dado del modelo para cada modelo creado. Puede lograrlo definiendo una transformación de estado como una secuencia. Por ejemplo, puede desear alternar el valor de una columna `admin` entre `Y` y `N` para cada usuario creado:

```php
use App\Models\User;
use Illuminate\Database\Eloquent\Factories\Sequence;

$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        ['admin' => 'Y'],
        ['admin' => 'N'],
    ))
    ->create();
```

En este ejemplo, se crearán cinco usuarios con un valor `admin` de `Y` y cinco usuarios con un valor `admin` de `N`.

Si es necesario, puede incluir un closure como valor de secuencia. El closure se invocará cada vez que la secuencia necesite un nuevo valor:

```php
use Illuminate\Database\Eloquent\Factories\Sequence;

$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        fn (Sequence $sequence) => ['role' => UserRoles::all()->random()],
    ))
    ->create();
```

Dentro de un closure de secuencia, puede acceder a la propiedad `$index` de la instancia de secuencia que se inyecta en el closure. La propiedad `$index` contiene el número de iteraciones de la secuencia que se han producido hasta el momento:

```php
$users = User::factory()
    ->count(10)
    ->state(new Sequence(
        fn (Sequence $sequence) => ['name' => 'Name '.$sequence->index],
    ))
    ->create();
```

Por comodidad, las secuencias también pueden aplicarse utilizando el método `sequence`, que simplemente invoca internamente el método `state`. El método `sequence` acepta un closure o arreglos de atributos secuenciados:

```php
$users = User::factory()
    ->count(2)
    ->sequence(
        ['name' => 'First User'],
        ['name' => 'Second User'],
    )
    ->create();
```

<a name="factory-relationships"></a>
## Relaciones de fábrica

<a name="has-many-relationships"></a>
### Relaciones Has Many

A continuación, exploremos la construcción de relaciones de modelos de Eloquent utilizando los métodos fluidos de fábrica de Laravel. Primero, supongamos que nuestra aplicación tiene un modelo `App\Models\User` y un modelo `App\Models\Post`. También supongamos que el modelo `User` define una relación `hasMany` con `Post`. Podemos crear un usuario que tenga tres publicaciones utilizando el método `has` proporcionado por las fábricas de Laravel. El método `has` acepta una instancia de fábrica:

```php
use App\Models\Post;
use App\Models\User;

$user = User::factory()
    ->has(Post::factory()->count(3))
    ->create();
```

Por convención, al pasar un modelo `Post` al método `has`, Laravel supondrá que el modelo `User` debe tener un método `posts` que define la relación. Si es necesario, puede especificar explícitamente el nombre de la relación que desea manipular:

```php
$user = User::factory()
    ->has(Post::factory()->count(3), 'posts')
    ->create();
```

Por supuesto, puede realizar manipulaciones de estado en los modelos relacionados. Además, puede pasar una transformación de estado basada en un closure si su cambio de estado requiere acceso al modelo padre:

```php
$user = User::factory()
    ->has(
        Post::factory()
            ->count(3)
            ->state(function (array $attributes, User $user) {
                return ['user_type' => $user->type];
            })
    )
    ->create();
```

<a name="has-many-relationships-using-magic-methods"></a>
#### Uso de métodos mágicos

Por comodidad, puede utilizar los métodos mágicos de relación de fábrica de Laravel para construir relaciones. Por ejemplo, el siguiente ejemplo utilizará la convención para determinar que los modelos relacionados deben crearse a través de un método de relación `posts` en el modelo `User`:

```php
$user = User::factory()
    ->hasPosts(3)
    ->create();
```

Al utilizar métodos mágicos para crear relaciones de fábrica, puede pasar un arreglo de atributos para sobrescribir los valores de los modelos relacionados:

```php
$user = User::factory()
    ->hasPosts(3, [
        'published' => false,
    ])
    ->create();
```

También puede pasar múltiples arreglos de atributos para crear modelos relacionados con un estado por modelo. Laravel aplicará cada arreglo en secuencia:

```php
$user = User::factory()
    ->hasPosts(
        ['title' => 'First Post'],
        ['title' => 'Second Post'],
        ['title' => 'Third Post'],
    )
    ->create();
```

Puede proporcionar una transformación de estado basada en un closure si su cambio de estado requiere acceso al modelo padre:

```php
$user = User::factory()
    ->hasPosts(3, function (array $attributes, User $user) {
        return ['user_type' => $user->type];
    })
    ->create();
```

<a name="belongs-to-relationships"></a>
### Relaciones Belongs To

Ahora que hemos explorado cómo construir relaciones "has many" utilizando fábricas, exploremos la relación inversa. El método `for` puede utilizarse para definir el modelo padre al que pertenecen los modelos creados por la fábrica. Por ejemplo, podemos crear tres instancias del modelo `App\Models\Post` que pertenecen a un solo usuario:

```php
use App\Models\Post;
use App\Models\User;

$posts = Post::factory()
    ->count(3)
    ->for(User::factory()->state([
        'name' => 'Jessica Archer',
    ]))
    ->create();
```

Si ya tiene una instancia de un modelo padre que debe asociarse con los modelos que está creando, puede pasar la instancia del modelo al método `for`:

```php
$user = User::factory()->create();

$posts = Post::factory()
    ->count(3)
    ->for($user)
    ->create();
```

<a name="belongs-to-relationships-using-magic-methods"></a>
#### Uso de métodos mágicos

Por comodidad, puede utilizar los métodos mágicos de relación de fábrica de Laravel para definir relaciones "belongs to". Por ejemplo, el siguiente ejemplo utilizará la convención para determinar que las tres publicaciones deben pertenecer a la relación `user` del modelo `Post`:

```php
$posts = Post::factory()
    ->count(3)
    ->forUser([
        'name' => 'Jessica Archer',
    ])
    ->create();
```

<a name="many-to-many-relationships"></a>
### Relaciones Many to Many

Al igual que en las [relaciones has many](#has-many-relationships), las relaciones "many to many" pueden crearse utilizando el método `has`:

```php
use App\Models\Role;
use App\Models\User;

$user = User::factory()
    ->has(Role::factory()->count(3))
    ->create();
```

<a name="pivot-table-attributes"></a>
#### Atributos de la tabla pivote

Si necesita definir atributos que deben establecerse en la tabla pivote o intermedia que vincula los modelos, puede utilizar el método `hasAttached`. Este método acepta un arreglo con los nombres y valores de los atributos de la tabla pivote como segundo argumento:

```php
use App\Models\Role;
use App\Models\User;

$user = User::factory()
    ->hasAttached(
        Role::factory()->count(3),
        ['active' => true]
    )
    ->create();
```

Puede proporcionar una transformación de estado basada en un closure si su cambio de estado requiere acceso al modelo relacionado:

```php
$user = User::factory()
    ->hasAttached(
        Role::factory()
            ->count(3)
            ->state(function (array $attributes, User $user) {
                return ['name' => $user->name.' Role'];
            }),
        ['active' => true]
    )
    ->create();
```

También puede pasar un arreglo de arreglos de atributos de la tabla pivote para proporcionar datos distintos a cada modelo relacionado:

```php
$user = User::factory()
    ->hasAttached(
        Role::factory(),
        [
            ['active' => true],
            ['active' => false],
        ]
    )
    ->create();
```

Si ya tiene instancias de modelos que desea asociar a los modelos que está creando, puede pasar las instancias de los modelos al método `hasAttached`. En este ejemplo, los mismos tres roles se asociarán a los tres usuarios:

```php
$roles = Role::factory()->count(3)->create();

$users = User::factory()
    ->count(3)
    ->hasAttached($roles, ['active' => true])
    ->create();
```

<a name="many-to-many-relationships-using-magic-methods"></a>
#### Uso de métodos mágicos

Por comodidad, puede utilizar los métodos mágicos de relación de fábrica de Laravel para definir relaciones many to many. Por ejemplo, el siguiente ejemplo utilizará la convención para determinar que los modelos relacionados deben crearse a través de un método de relación `roles` en el modelo `User`:

```php
$user = User::factory()
    ->hasRoles(1, [
        'name' => 'Editor'
    ])
    ->create();
```

<a name="polymorphic-relationships"></a>
### Relaciones polimórficas

Las [relaciones polimórficas](/docs/{{version}}/eloquent-relationships#polymorphic-relationships) también pueden crearse utilizando fábricas. Las relaciones polimórficas "morph many" se crean de la misma manera que las relaciones típicas "has many". Por ejemplo, si un modelo `App\Models\Post` tiene una relación `morphMany` con un modelo `App\Models\Comment`:

```php
use App\Models\Post;

$post = Post::factory()->hasComments(3)->create();
```

<a name="morph-to-relationships"></a>
#### Relaciones Morph To

Los métodos mágicos no pueden utilizarse para crear relaciones `morphTo`. En su lugar, debe utilizarse directamente el método `for` y debe proporcionarse explícitamente el nombre de la relación. Por ejemplo, imagine que el modelo `Comment` tiene un método `commentable` que define una relación `morphTo`. En esta situación, podemos crear tres comentarios que pertenecen a una sola publicación utilizando directamente el método `for`:

```php
$comments = Comment::factory()->count(3)->for(
    Post::factory(), 'commentable'
)->create();
```

<a name="polymorphic-many-to-many-relationships"></a>
#### Relaciones polimórficas Many to Many

Las relaciones polimórficas "many to many" (`morphToMany` / `morphedByMany`) pueden crearse igual que las relaciones "many to many" no polimórficas:

```php
use App\Models\Tag;
use App\Models\Video;

$video = Video::factory()
    ->hasAttached(
        Tag::factory()->count(3),
        ['public' => true]
    )
    ->create();
```

Por supuesto, el método mágico `has` también puede utilizarse para crear relaciones polimórficas "many to many":

```php
$video = Video::factory()
    ->hasTags(3, ['public' => true])
    ->create();
```

<a name="defining-relationships-within-factories"></a>
### Definición de relaciones dentro de fábricas

Para definir una relación dentro de su fábrica de modelos, normalmente asignará una nueva instancia de fábrica a la clave foránea de la relación. Esto se hace normalmente para las relaciones "inversas", como las relaciones `belongsTo` y `morphTo`. Por ejemplo, si desea crear un nuevo usuario al crear una publicación, puede hacer lo siguiente:

```php
use App\Models\User;

/**
 * Define the model's default state.
 *
 * @return array<string, mixed>
 */
public function definition(): array
{
    return [
        'user_id' => User::factory(),
        'title' => fake()->title(),
        'content' => fake()->paragraph(),
    ];
}
```

Si las columnas de la relación dependen de la fábrica que la define, puede asignar un closure a un atributo. El closure recibirá el arreglo de atributos evaluados de la fábrica:

```php
/**
 * Definir el estado predeterminado del modelo
 *
 * @return array<string, mixed>
 */
public function definition(): array
{
    return [
        'user_id' => User::factory(),
        'user_type' => function (array $attributes) {
            return User::find($attributes['user_id'])->type;
        },
        'title' => fake()->title(),
        'content' => fake()->paragraph(),
    ];
}
```

<a name="recycling-an-existing-model-for-relationships"></a>
### Reciclaje de un modelo existente para relaciones

Si tiene modelos que comparten una relación común con otro modelo, puede utilizar el método `recycle` para asegurarse de que una sola instancia del modelo relacionado se recicle para todas las relaciones creadas por la fábrica.

Por ejemplo, imagine que tiene modelos `Airline`, `Flight` y `Ticket`, donde el ticket pertenece a una aerolínea y a un vuelo, y el vuelo también pertenece a una aerolínea. Al crear tickets, probablemente desee la misma aerolínea tanto para el ticket como para el vuelo, por lo que puede pasar una instancia de una aerolínea al método `recycle`:

```php
Ticket::factory()
    ->recycle(Airline::factory()->create())
    ->create();
```

Puede encontrar el método `recycle` especialmente útil si tiene modelos que pertenecen a un usuario o equipo común.

El método `recycle` también acepta una colección de modelos existentes. Cuando se proporciona una colección al método `recycle`, se elegirá un modelo aleatorio de la colección cuando la fábrica necesite un modelo de ese tipo:

```php
Ticket::factory()
    ->recycle($airlines)
    ->create();
```
