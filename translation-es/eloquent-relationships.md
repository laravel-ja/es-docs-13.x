# Eloquent: Relaciones

- [Introducción](#introduction)
- [Definición de relaciones](#defining-relationships)
    - [Uno a uno / Has One](#one-to-one)
    - [Uno a muchos / Has Many](#one-to-many)
    - [Uno a muchos (inversa) / Belongs To](#one-to-many-inverse)
    - [Has One of Many](#has-one-of-many)
    - [Has One Through](#has-one-through)
    - [Has Many Through](#has-many-through)
- [Relaciones acotadas](#scoped-relationships)
- [Relaciones de muchos a muchos](#many-to-many)
    - [Recuperación de columnas de la tabla intermedia](#retrieving-intermediate-table-columns)
    - [Filtrado de consultas mediante columnas de la tabla intermedia](#filtering-queries-via-intermediate-table-columns)
    - [Ordenación de consultas mediante columnas de la tabla intermedia](#ordering-queries-via-intermediate-table-columns)
    - [Definición de modelos personalizados de la tabla intermedia](#defining-custom-intermediate-table-models)
        - [Hidratación automática de relaciones pivot](#automatically-hydrating-pivot-relationships)
- [Relaciones polimórficas](#polymorphic-relationships)
    - [Uno a uno](#one-to-one-polymorphic-relations)
    - [Uno a muchos](#one-to-many-polymorphic-relations)
    - [Uno de muchos](#one-of-many-polymorphic-relations)
    - [Muchos a muchos](#many-to-many-polymorphic-relations)
    - [Tipos polimórficos personalizados](#custom-polymorphic-types)
- [Relaciones dinámicas](#dynamic-relationships)
- [Consulta de relaciones](#querying-relations)
    - [Métodos de relación frente a propiedades dinámicas](#relationship-methods-vs-dynamic-properties)
    - [Consulta de existencia de relaciones](#querying-relationship-existence)
    - [Consulta de ausencia de relaciones](#querying-relationship-absence)
    - [Consulta de relaciones morph to](#querying-morph-to-relationships)
- [Agregación de modelos relacionados](#aggregating-related-models)
    - [Conteo de modelos relacionados](#counting-related-models)
    - [Otras funciones de agregación](#other-aggregate-functions)
    - [Conteo de modelos relacionados en relaciones morph to](#counting-related-models-on-morph-to-relationships)
- [Carga anticipada](#eager-loading)
    - [Restricción de cargas anticipadas](#constraining-eager-loads)
    - [Carga anticipada diferida](#lazy-eager-loading)
    - [Carga anticipada automática](#automatic-eager-loading)
    - [Prevención de la carga diferida](#preventing-lazy-loading)
- [Inserción y actualización de modelos relacionados](#inserting-and-updating-related-models)
    - [El método `save`](#the-save-method)
    - [El método `create`](#the-create-method)
    - [Relaciones Belongs To](#updating-belongs-to-relationships)
    - [Relaciones de muchos a muchos](#updating-many-to-many-relationships)
- [Actualización de las marcas de tiempo del modelo padre](#touching-parent-timestamps)

<a name="introduction"></a>
## Introducción

Las tablas de la base de datos suelen estar relacionadas entre sí. Por ejemplo, una publicación de blog puede tener muchos comentarios o un pedido puede estar relacionado con el usuario que lo realizó. Eloquent facilita la gestión y el trabajo con estas relaciones, y admite una variedad de relaciones comunes:

<div class="content-list" markdown="1">

- [Uno a uno](#one-to-one)
- [Uno a muchos](#one-to-many)
- [Muchos a muchos](#many-to-many)
- [Has One Through](#has-one-through)
- [Has Many Through](#has-many-through)
- [Uno a uno (polimórfica)](#one-to-one-polymorphic-relations)
- [Uno a muchos (polimórfica)](#one-to-many-polymorphic-relations)
- [Muchos a muchos (polimórfica)](#many-to-many-polymorphic-relations)

</div>

<a name="defining-relationships"></a>
## Definición de relaciones

Las relaciones de Eloquent se definen como métodos en las clases de modelos de Eloquent. Como las relaciones también sirven como potentes [constructores de consultas](/docs/{{version}}/queries), definir las relaciones como métodos proporciona potentes capacidades de encadenamiento de métodos y de consulta. Por ejemplo, se pueden encadenar restricciones de consulta adicionales en esta relación `posts`:

```php
$user->posts()->where('active', 1)->get();
```

Pero, antes de profundizar demasiado en el uso de las relaciones, conviene aprender cómo definir cada tipo de relación admitido por Eloquent.

<a name="one-to-one"></a>
### Uno a uno/Has One

Una relación uno a uno es un tipo muy básico de relación de base de datos. Por ejemplo, un modelo `User` puede estar asociado a un modelo `Phone`. Para definir esta relación, se colocará un método `phone` en el modelo `User`. El método `phone` debe llamar al método `hasOne` y devolver su resultado. El método `hasOne` está disponible para el modelo a través de la clase base `Illuminate\Database\Eloquent\Model` del modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasOne;

class User extends Model
{
    /**
     * Get the phone associated with the user.
     */
    public function phone(): HasOne
    {
        return $this->hasOne(Phone::class);
    }
}
```

El primer argumento pasado al método `hasOne` es el nombre de la clase del modelo relacionado. Una vez definida la relación, se puede recuperar el registro relacionado mediante las propiedades dinámicas de Eloquent. Las propiedades dinámicas permiten acceder a los métodos de relación como si fueran propiedades definidas en el modelo:

```php
$phone = User::find(1)->phone;
```

Eloquent determina la clave externa de la relación según el nombre del modelo padre. En este caso, se supone automáticamente que el modelo `Phone` tiene una clave externa `user_id`. Si se desea anular esta convención, se puede pasar un segundo argumento al método `hasOne`:

```php
return $this->hasOne(Phone::class, 'foreign_key');
```

Además, Eloquent supone que la clave externa debe tener un valor que coincida con la columna de clave primaria del padre. En otras palabras, Eloquent buscará el valor de la columna `id` del usuario en la columna `user_id` del registro `Phone`. Si se desea que la relación use un valor de clave primaria distinto de `id` o de la clave primaria del modelo, se puede pasar un tercer argumento al método `hasOne`:

```php
return $this->hasOne(Phone::class, 'foreign_key', 'local_key');
```

<a name="one-to-one-defining-the-inverse-of-the-relationship"></a>
#### Definición de la inversa de la relación

Así, se puede acceder al modelo `Phone` desde el modelo `User`. A continuación, se definirá una relación en el modelo `Phone` que permitirá acceder al usuario propietario del teléfono. La inversa de una relación `hasOne` se puede definir mediante el método `belongsTo`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Phone extends Model
{
    /**
     * Get the user that owns the phone.
     */
    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

Al invocar el método `user`, Eloquent intentará encontrar un modelo `User` que tenga un `id` coincidente con la columna `user_id` del modelo `Phone`.

Eloquent determina el nombre de la clave externa examinando el nombre del método de relación y añadiendo el sufijo `_id` al nombre del método. En este caso, Eloquent supone que el modelo `Phone` tiene una columna `user_id`. Sin embargo, si la clave externa del modelo `Phone` no es `user_id`, se puede pasar un nombre de clave personalizado como segundo argumento al método `belongsTo`:

```php
/**
 * Get the user that owns the phone.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class, 'foreign_key');
}
```

Si el modelo padre no utiliza `id` como clave primaria, o si se desea encontrar el modelo asociado mediante una columna diferente, se puede pasar un tercer argumento al método `belongsTo` en el que se especifique la clave personalizada de la tabla padre:

```php
/**
 * Obtener el usuario que posee el teléfono
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class, 'foreign_key', 'owner_key');
}
```

<a name="one-to-many"></a>
### Uno a muchos / Has Many

Una relación uno a muchos se utiliza para definir relaciones en las que un único modelo es el padre de uno o más modelos hijo. Por ejemplo, una publicación de blog puede tener un número infinito de comentarios. Como todas las demás relaciones de Eloquent, las relaciones uno a muchos se definen mediante un método en el modelo de Eloquent:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Post extends Model
{
    /**
     * Obtener los comentarios de la publicación del blog
     */
    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class);
    }
}
```

Recuerde que Eloquent determinará automáticamente la columna de clave externa adecuada para el modelo `Comment`. Por convención, Eloquent tomará el nombre "snake case" del modelo padre y le añadirá el sufijo `_id`. En este ejemplo, Eloquent supondrá que la columna de clave externa del modelo `Comment` es `post_id`.

Una vez definido el método de relación, se puede acceder a la [colección](/docs/{{version}}/eloquent-collections) de comentarios relacionados accediendo a la propiedad `comments`. Recuerde que, como Eloquent proporciona "propiedades dinámicas de relación", se pueden acceder a los métodos de relación como si estuvieran definidos como propiedades en el modelo:

```php
use App\Models\Post;

$comments = Post::find(1)->comments;

foreach ($comments as $comment) {
    // ...
}
```

Como todas las relaciones también sirven como constructores de consultas, se pueden añadir más restricciones a la consulta de relación llamando al método `comments` y continuando con el encadenamiento de condiciones en la consulta:

```php
$comment = Post::find(1)->comments()
    ->where('title', 'foo')
    ->first();
```

Al igual que el método `hasOne`, también se pueden anular las claves externa y local pasando argumentos adicionales al método `hasMany`:

```php
return $this->hasMany(Comment::class, 'foreign_key');

return $this->hasMany(Comment::class, 'foreign_key', 'local_key');
```

<a name="automatically-hydrating-parent-models-on-children"></a>
#### Hidratación automática de modelos padre en modelos hijo

Incluso al utilizar la carga anticipada de Eloquent, pueden surgir problemas de consulta "N + 1" si se intenta acceder al modelo padre desde un modelo hijo mientras se recorren los modelos hijo en un bucle:

```php
$posts = Post::with('comments')->get();

foreach ($posts as $post) {
    foreach ($post->comments as $comment) {
        echo $comment->post->title;
    }
}
```

En el ejemplo anterior, se ha introducido un problema de consulta "N + 1" porque, aunque los comentarios se cargaron de forma anticipada para cada modelo `Post`, Eloquent no hidrata automáticamente el `Post` padre en cada modelo hijo `Comment`.

Si se desea que Eloquent hidrate automáticamente los modelos padre en sus hijos, se puede invocar el método `chaperone` al definir una relación `hasMany`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class Post extends Model
{
    /**
     * Obtener los comentarios de la publicación del blog
     */
    public function comments(): HasMany
    {
        return $this->hasMany(Comment::class)->chaperone();
    }
}
```

O bien, si se desea optar por la hidratación automática del modelo padre en tiempo de ejecución, se puede invocar el método `chaperone` al cargar la relación de forma anticipada:

```php
use App\Models\Post;

$posts = Post::with([
    'comments' => fn ($comments) => $comments->chaperone(),
])->get();
```

<a name="one-to-many-inverse"></a>
### Uno a muchos (inversa) / Belongs To

Ahora que se puede acceder a todos los comentarios de una publicación, se definirá una relación que permita que un comentario acceda a su publicación padre. Para definir la inversa de una relación `hasMany`, defina un método de relación en el modelo hijo que llame al método `belongsTo`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Comment extends Model
{
    /**
     * Obtener la publicación que posee el comentario
     */
    public function post(): BelongsTo
    {
        return $this->belongsTo(Post::class);
    }
}
```

Una vez definida la relación, se puede recuperar la publicación padre de un comentario accediendo a la "propiedad dinámica de relación" `post`:

```php
use App\Models\Comment;

$comment = Comment::find(1);

return $comment->post->title;
```

En el ejemplo anterior, Eloquent intentará encontrar un modelo `Post` que tenga un `id` coincidente con la columna `post_id` del modelo `Comment`.

Eloquent determina el nombre predeterminado de la clave externa examinando el nombre del método de relación y añadiendo al nombre del método un `_` seguido del nombre de la columna de clave primaria del modelo padre. En este ejemplo, Eloquent supondrá que la clave externa del modelo `Post` en la tabla `comments` es `post_id`.

Sin embargo, si la clave externa de la relación no sigue estas convenciones, se puede pasar un nombre de clave externa personalizado como segundo argumento al método `belongsTo`:

```php
/**
 * Get the post that owns the comment.
 */
public function post(): BelongsTo
{
    return $this->belongsTo(Post::class, 'foreign_key');
}
```

Si el modelo padre no utiliza `id` como clave primaria, o si se desea encontrar el modelo asociado mediante una columna diferente, se puede pasar un tercer argumento al método `belongsTo` en el que se especifique la clave personalizada de la tabla padre:

```php
/**
 * Obtener la publicación que posee el comentario
 */
public function post(): BelongsTo
{
    return $this->belongsTo(Post::class, 'foreign_key', 'owner_key');
}
```

<a name="default-models"></a>
#### Modelos predeterminados

Las relaciones `belongsTo`, `hasOne`, `hasOneThrough` y `morphOne` permiten definir un modelo predeterminado que se devolverá si la relación indicada es `null`. Este patrón suele denominarse patrón [Null Object](https://en.wikipedia.org/wiki/Null_Object_pattern) y puede ayudar a eliminar comprobaciones condicionales en el código. En el siguiente ejemplo, la relación `user` devolverá un modelo `App\Models\User` vacío si no hay ningún usuario asociado al modelo `Post`:

```php
/**
 * Obtener el autor de la publicación
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault();
}
```

Para rellenar el modelo predeterminado con atributos, se puede pasar un arreglo o un closure al método `withDefault`:

```php
/**
 * Obtener el autor de la publicación
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault([
        'name' => 'Guest Author',
    ]);
}

/**
 * Get the author of the post.
 */
public function user(): BelongsTo
{
    return $this->belongsTo(User::class)->withDefault(function (User $user, Post $post) {
        $user->name = 'Guest Author';
    });
}
```

<a name="querying-belongs-to-relationships"></a>
#### Consulta de relaciones Belongs To

Al consultar los hijos de una relación "belongs to", se puede construir manualmente la cláusula `where` para recuperar los modelos de Eloquent correspondientes:

```php
use App\Models\Post;

$posts = Post::where('user_id', $user->id)->get();
```

Sin embargo, puede resultar más cómodo utilizar el método `whereBelongsTo`, que determinará automáticamente la relación y la clave externa adecuadas para el modelo indicado:

```php
$posts = Post::whereBelongsTo($user)->get();
```

También se puede proporcionar una instancia de [colección](/docs/{{version}}/eloquent-collections) al método `whereBelongsTo`. Al hacerlo, Laravel recuperará los modelos que pertenezcan a cualquiera de los modelos padre de la colección:

```php
$users = User::where('vip', true)->get();

$posts = Post::whereBelongsTo($users)->get();
```

De forma predeterminada, Laravel determinará la relación asociada al modelo indicado según el nombre de la clase del modelo; sin embargo, se puede especificar manualmente el nombre de la relación proporcionándolo como segundo argumento al método `whereBelongsTo`:

```php
$posts = Post::whereBelongsTo($user, 'author')->get();
```

<a name="has-one-of-many"></a>
### Has One of Many

A veces un modelo puede tener muchos modelos relacionados, pero se desea recuperar fácilmente el modelo relacionado "más reciente" o "más antiguo" de la relación. Por ejemplo, un modelo `User` puede estar relacionado con muchos modelos `Order`, pero se desea definir una forma cómoda de interactuar con el pedido más reciente realizado por el usuario. Esto puede lograrse utilizando el tipo de relación `hasOne` combinado con los métodos `ofMany`:

```php
/**
 * Get the user's most recent order.
 */
public function latestOrder(): HasOne
{
    return $this->hasOne(Order::class)->latestOfMany();
}
```

Del mismo modo, se puede definir un método para recuperar el modelo relacionado "más antiguo", o primero, de una relación:

```php
/**
 * Get the user's oldest order.
 */
public function oldestOrder(): HasOne
{
    return $this->hasOne(Order::class)->oldestOfMany();
}
```

De forma predeterminada, los métodos `latestOfMany` y `oldestOfMany` recuperarán el modelo relacionado más reciente o más antiguo según la clave primaria del modelo, que debe ser ordenable. Sin embargo, a veces puede desearse recuperar un único modelo de una relación mayor utilizando un criterio de ordenación diferente.

Por ejemplo, utilizando el método `ofMany`, se puede recuperar el pedido más caro del usuario. El método `ofMany` acepta la columna ordenable como primer argumento y qué función de agregación (`min` o `max`) aplicar al consultar el modelo relacionado:

```php
/**
 * Get the user's largest order.
 */
public function largestOrder(): HasOne
{
    return $this->hasOne(Order::class)->ofMany('price', 'max');
}
```

> [!WARNING]
> Como PostgreSQL no admite ejecutar la función `MAX` en columnas UUID, actualmente no es posible utilizar las relaciones uno de muchos en combinación con columnas UUID de PostgreSQL.

<a name="converting-many-relationships-to-has-one-relationships"></a>
#### Conversión de relaciones "de muchos" en relaciones Has One

Con frecuencia, al recuperar un único modelo mediante los métodos `latestOfMany`, `oldestOfMany` o `ofMany`, ya se tiene definida una relación "has many" para el mismo modelo. Para mayor comodidad, Laravel permite convertir fácilmente esta relación en una relación "has one" invocando el método `one` en la relación:

```php
/**
 * Obtener los pedidos del usuario
 */
public function orders(): HasMany
{
    return $this->hasMany(Order::class);
}

/**
 * Obtener el pedido más grande del usuario
 */
public function largestOrder(): HasOne
{
    return $this->orders()->one()->ofMany('price', 'max');
}
```

También se puede utilizar el método `one` para convertir las relaciones `HasManyThrough` en relaciones `HasOneThrough`:

```php
public function latestDeployment(): HasOneThrough
{
    return $this->deployments()->one()->latestOfMany();
}
```

<a name="advanced-has-one-of-many-relationships"></a>
#### Relaciones avanzadas Has One of Many

Es posible construir relaciones "has one of many" más avanzadas. Por ejemplo, un modelo `Product` puede tener muchos modelos `Price` asociados que se conservan en el sistema incluso después de publicarse un nuevo precio. Además, los nuevos datos de precios del producto pueden publicarse con antelación para que entren en vigor en una fecha futura mediante una columna `published_at`.

En resumen, es necesario recuperar el precio publicado más reciente cuya fecha de publicación no esté en el futuro. Además, si dos precios tienen la misma fecha de publicación, se preferirá el precio con el ID mayor. Para lograrlo, se debe pasar un array al método `ofMany` que contenga las columnas ordenables que determinan el precio más reciente. Además, se proporcionará una clausura como segundo argumento al método `ofMany`. Esta clausura se encargará de añadir restricciones adicionales sobre la fecha de publicación a la consulta de relación:

```php
/**
 * Get the current pricing for the product.
 */
public function currentPricing(): HasOne
{
    return $this->hasOne(Price::class)->ofMany([
        'published_at' => 'max',
        'id' => 'max',
    ], function (Builder $query) {
        $query->where('published_at', '<', now());
    });
}
```

<a name="has-one-through"></a>
### Has One Through

La relación "has-one-through" define una relación uno a uno con otro modelo. Sin embargo, esta relación indica que el modelo declarante puede coincidir con una instancia de otro modelo al pasar _a través de_ un tercer modelo.

Por ejemplo, en una aplicación de taller de reparación de vehículos, cada modelo `Mechanic` puede estar asociado a un modelo `Car`, y cada modelo `Car` puede estar asociado a un modelo `Owner`. Aunque el mecánico y el propietario no tienen ninguna relación directa en la base de datos, el mecánico puede acceder al propietario _a través_ del modelo `Car`. Veamos las tablas necesarias para definir esta relación:

```text
mechanics
    id - integer
    name - string

cars
    id - integer
    model - string
    mechanic_id - integer

owners
    id - integer
    name - string
    car_id - integer
```

Ahora que se ha examinado la estructura de la tabla de la relación, se definirá la relación en el modelo `Mechanic`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasOneThrough;

class Mechanic extends Model
{
    /**
     * Obtener el propietario del automóvil
     */
    public function carOwner(): HasOneThrough
    {
        return $this->hasOneThrough(Owner::class, Car::class);
    }
}
```

El primer argumento pasado al método `hasOneThrough` es el nombre del modelo final al que se desea acceder, mientras que el segundo argumento es el nombre del modelo intermedio.

O bien, si las relaciones correspondientes ya se han definido en todos los modelos implicados en la relación, se puede definir fluidamente una relación "has-one-through" invocando el método `through` y proporcionando los nombres de esas relaciones. Por ejemplo, si el modelo `Mechanic` tiene una relación `cars` y el modelo `Car` tiene una relación `owner`, se puede definir una relación "has-one-through" que conecte al mecánico y al propietario de la siguiente manera:

```php
// Sintaxis basada en cadenas
return $this->through('cars')->has('owner');

// Dynamic syntax...
return $this->throughCars()->hasOwner();
```

<a name="has-one-through-key-conventions"></a>
#### Convenciones de claves

Se utilizarán las convenciones típicas de claves externas de Eloquent al realizar las consultas de la relación. Si se desea personalizar las claves de la relación, se pueden pasar como tercer y cuarto argumentos al método `hasOneThrough`. El tercer argumento es el nombre de la clave externa en el modelo intermedio. El cuarto argumento es el nombre de la clave externa en el modelo final. El quinto argumento es la clave local, mientras que el sexto argumento es la clave local del modelo intermedio:

```php
class Mechanic extends Model
{
    /**
     * Obtener el propietario del automóvil
     */
    public function carOwner(): HasOneThrough
    {
        return $this->hasOneThrough(
            Owner::class,
            Car::class,
            'mechanic_id', // Clave externa en la tabla cars
            'car_id', // Foreign key on the owners table...
            'id', // Local key on the mechanics table...
            'id' // Local key on the cars table...
        );
    }
}
```

O bien, como se ha comentado anteriormente, si las relaciones correspondientes ya se han definido en todos los modelos implicados en la relación, se puede definir fluidamente una relación "has-one-through" invocando el método `through` y proporcionando los nombres de esas relaciones. Este enfoque ofrece la ventaja de reutilizar las convenciones de claves ya definidas en las relaciones existentes:

```php
// Sintaxis basada en cadenas
return $this->through('cars')->has('owner');

// Dynamic syntax...
return $this->throughCars()->hasOwner();
```

<a name="has-many-through"></a>
### Has Many Through

La relación "has-many-through" proporciona una forma cómoda de acceder a relaciones distantes a través de una relación intermedia. Por ejemplo, supongamos que se está construyendo una plataforma de despliegue como [Laravel Cloud](https://cloud.laravel.com). Un modelo `Application` puede acceder a muchos modelos `Deployment` a través de un modelo intermedio `Environment`. Utilizando este ejemplo, se pueden reunir fácilmente todos los despliegues de una aplicación determinada. Veamos las tablas necesarias para definir esta relación:

```text
applications
    id - integer
    name - string

environments
    id - integer
    application_id - integer
    name - string

deployments
    id - integer
    environment_id - integer
    commit_hash - string
```

Ahora que se ha examinado la estructura de la tabla de la relación, se definirá la relación en el modelo `Application`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasManyThrough;

class Application extends Model
{
    /**
     * Obtener todos los despliegues de la aplicación
     */
    public function deployments(): HasManyThrough
    {
        return $this->hasManyThrough(Deployment::class, Environment::class);
    }
}
```

El primer argumento pasado al método `hasManyThrough` es el nombre del modelo final al que se desea acceder, mientras que el segundo argumento es el nombre del modelo intermedio.

O bien, si las relaciones correspondientes ya se han definido en todos los modelos implicados en la relación, se puede definir fluidamente una relación "has-many-through" invocando el método `through` y proporcionando los nombres de esas relaciones. Por ejemplo, si el modelo `Application` tiene una relación `environments` y el modelo `Environment` tiene una relación `deployments`, se puede definir una relación "has-many-through" que conecte la aplicación y los despliegues de la siguiente manera:

```php
// Sintaxis basada en cadenas
return $this->through('environments')->has('deployments');

// Dynamic syntax...
return $this->throughEnvironments()->hasDeployments();
```

Aunque la tabla del modelo `Deployment` no contiene una columna `application_id`, la relación `hasManyThrough` proporciona acceso a los despliegues de una aplicación mediante `$application->deployments`. Para recuperar estos modelos, Eloquent inspecciona la columna `application_id` en la tabla del modelo intermedio `Environment`. Tras encontrar los ID de entorno pertinentes, se utilizan para consultar la tabla del modelo `Deployment`.

<a name="has-many-through-key-conventions"></a>
#### Convenciones de claves

Se utilizarán las convenciones típicas de claves externas de Eloquent al realizar las consultas de la relación. Si se desea personalizar las claves de la relación, se pueden pasar como tercer y cuarto argumentos al método `hasManyThrough`. El tercer argumento es el nombre de la clave externa en el modelo intermedio. El cuarto argumento es el nombre de la clave externa en el modelo final. El quinto argumento es la clave local, mientras que el sexto argumento es la clave local del modelo intermedio:

```php
class Application extends Model
{
    public function deployments(): HasManyThrough
    {
        return $this->hasManyThrough(
            Deployment::class,
            Environment::class,
            'application_id', // Clave externa en la tabla environments
            'environment_id', // Foreign key on the deployments table...
            'id', // Local key on the applications table...
            'id' // Local key on the environments table...
        );
    }
}
```

O bien, como se ha comentado anteriormente, si las relaciones correspondientes ya se han definido en todos los modelos implicados en la relación, se puede definir fluidamente una relación "has-many-through" invocando el método `through` y proporcionando los nombres de esas relaciones. Este enfoque ofrece la ventaja de reutilizar las convenciones de claves ya definidas en las relaciones existentes:

```php
// Sintaxis basada en cadenas
return $this->through('environments')->has('deployments');

// Dynamic syntax...
return $this->throughEnvironments()->hasDeployments();
```

<a name="scoped-relationships"></a>
### Relaciones acotadas

Es habitual añadir métodos adicionales a los modelos que restringen las relaciones. Por ejemplo, se puede añadir un método `featuredPosts` a un modelo `User` que restrinja la relación más amplia `posts` con una restricción `where` adicional:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class User extends Model
{
    /**
     * Obtener las publicaciones del usuario
     */
    public function posts(): HasMany
    {
        return $this->hasMany(Post::class)->latest();
    }

    /**
     * Obtener las publicaciones destacadas del usuario
     */
    public function featuredPosts(): HasMany
    {
        return $this->posts()->where('featured', true);
    }
}
```

Sin embargo, si se intenta crear un modelo mediante el método `featuredPosts`, su atributo `featured` no se establecería en `true`. Si se desea crear modelos mediante métodos de relación y especificar también atributos que deben añadirse a todos los modelos creados mediante esa relación, se puede utilizar el método `withAttributes` al construir la consulta de relación:

```php
/**
 * Get the user's featured posts.
 */
public function featuredPosts(): HasMany
{
    return $this->posts()->withAttributes(['featured' => true]);
}
```

El método `withAttributes` añadirá condiciones `where` a la consulta utilizando los atributos indicados, y también añadirá los atributos indicados a cualquier modelo creado mediante el método de relación:

```php
$post = $user->featuredPosts()->create(['title' => 'Featured Post']);

$post->featured; // true
```

Para indicar al método `withAttributes` que no añada condiciones `where` a la consulta, se puede establecer el argumento `asConditions` en `false`:

```php
return $this->posts()->withAttributes(['featured' => true], asConditions: false);
```

<a name="many-to-many"></a>
## Relaciones de muchos a muchos

Las relaciones muchos a muchos son ligeramente más complicadas que las relaciones `hasOne` y `hasMany`. Un ejemplo de relación muchos a muchos es un usuario que tiene muchos roles y esos roles también son compartidos por otros usuarios de la aplicación. Por ejemplo, a un usuario se le puede asignar el rol de "Author" y "Editor"; sin embargo, esos roles también pueden asignarse a otros usuarios. Así, un usuario tiene muchos roles y un rol tiene muchos usuarios.

<a name="many-to-many-table-structure"></a>
#### Estructura de la tabla

Para definir esta relación, se necesitan tres tablas de la base de datos: `users`, `roles` y `role_user`. La tabla `role_user` se deriva del orden alfabético de los nombres de los modelos relacionados y contiene las columnas `user_id` y `role_id`. Esta tabla se utiliza como tabla intermedia que vincula a los usuarios y los roles.

Recuerde que, como un rol puede pertenecer a muchos usuarios, no se puede simplemente colocar una columna `user_id` en la tabla `roles`. Esto significaría que un rol solo podría pertenecer a un único usuario. Para admitir la asignación de roles a varios usuarios, se necesita la tabla `role_user`. La estructura de tabla de la relación puede resumirse de la siguiente manera:

```text
users
    id - integer
    name - string

roles
    id - integer
    name - string

role_user
    user_id - integer
    role_id - integer
```

<a name="many-to-many-model-structure"></a>
#### Estructura del modelo

Las relaciones muchos a muchos se definen escribiendo un método que devuelve el resultado del método `belongsToMany`. El método `belongsToMany` lo proporciona la clase base `Illuminate\Database\Eloquent\Model` utilizada por todos los modelos de Eloquent de la aplicación. Por ejemplo, se definirá un método `roles` en el modelo `User`. El primer argumento pasado a este método es el nombre de la clase del modelo relacionado:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class User extends Model
{
    /**
     * The roles that belong to the user.
     */
    public function roles(): BelongsToMany
    {
        return $this->belongsToMany(Role::class);
    }
}
```

Una vez definida la relación, se puede acceder a los roles del usuario mediante la propiedad dinámica de relación `roles`:

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->roles as $role) {
    // ...
}
```

Como todas las relaciones también sirven como constructores de consultas, se pueden añadir más restricciones a la consulta de relación llamando al método `roles` y continuando con el encadenamiento de condiciones en la consulta:

```php
$roles = User::find(1)->roles()->orderBy('name')->get();
```

Para determinar el nombre de la tabla intermedia de la relación, Eloquent unirá los dos nombres de los modelos relacionados en orden alfabético. Sin embargo, se puede anular esta convención libremente. Para ello, se puede pasar un segundo argumento al método `belongsToMany`:

```php
return $this->belongsToMany(Role::class, 'role_user');
```

Además de personalizar el nombre de la tabla intermedia, también se pueden personalizar los nombres de las columnas de las claves en la tabla pasando argumentos adicionales al método `belongsToMany`. El tercer argumento es el nombre de la clave externa del modelo en el que se está definiendo la relación, mientras que el cuarto argumento es el nombre de la clave externa del modelo al que se está uniendo:

```php
return $this->belongsToMany(Role::class, 'role_user', 'user_id', 'role_id');
```

<a name="many-to-many-defining-the-inverse-of-the-relationship"></a>
#### Definición de la inversa de la relación

Para definir la "inversa" de una relación muchos a muchos, debe definirse un método en el modelo relacionado que también devuelva el resultado del método `belongsToMany`. Para completar el ejemplo de usuario y rol, se definirá el método `users` en el modelo `Role`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Role extends Model
{
    /**
     * The users that belong to the role.
     */
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class);
    }
}
```

Como puede verse, la relación se define exactamente igual que su equivalente en el modelo `User`, con la excepción de que hace referencia al modelo `App\Models\User`. Como se está reutilizando el método `belongsToMany`, todas las opciones habituales de personalización de tablas y claves están disponibles al definir la "inversa" de las relaciones muchos a muchos.

<a name="retrieving-intermediate-table-columns"></a>
### Recuperación de columnas de la tabla intermedia

Como ya se ha aprendido, trabajar con relaciones muchos a muchos requiere la presencia de una tabla intermedia. Eloquent proporciona algunas formas muy útiles de interactuar con esta tabla. Por ejemplo, supongamos que nuestro modelo `User` tiene muchos modelos `Role` con los que está relacionado. Tras acceder a esta relación, se puede acceder a la tabla intermedia mediante el atributo `pivot` en los modelos:

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->roles as $role) {
    echo $role->pivot->created_at;
}
```

Observe que a cada modelo `Role` recuperado se le asigna automáticamente un atributo `pivot`. Este atributo contiene un modelo que representa la tabla intermedia.

De forma predeterminada, solo las claves del modelo estarán presentes en el modelo `pivot`. Si la tabla intermedia contiene atributos adicionales, deben especificarse al definir la relación:

```php
return $this->belongsToMany(Role::class)->withPivot('active', 'created_by');
```

Si se desea que la tabla intermedia tenga marcas de tiempo `created_at` y `updated_at` mantenidas automáticamente por Eloquent, llame al método `withTimestamps` al definir la relación:

```php
return $this->belongsToMany(Role::class)->withTimestamps();
```

> [!WARNING]
> Las tablas intermedias que utilizan las marcas de tiempo mantenidas automáticamente por Eloquent deben tener ambas columnas de marca de tiempo `created_at` y `updated_at`.

<a name="customizing-the-pivot-attribute-name"></a>
#### Personalización del nombre del atributo `pivot`

Como se ha señalado anteriormente, los atributos de la tabla intermedia pueden accederse en los modelos mediante el atributo `pivot`. Sin embargo, se puede personalizar libremente el nombre de este atributo para reflejar mejor su finalidad dentro de la aplicación.

Por ejemplo, si la aplicación contiene usuarios que pueden suscribirse a podcasts, probablemente exista una relación muchos a muchos entre usuarios y podcasts. En ese caso, puede desearse renombrar el atributo de la tabla intermedia a `subscription` en lugar de `pivot`. Esto puede hacerse utilizando el método `as` al definir la relación:

```php
return $this->belongsToMany(Podcast::class)
    ->as('subscription')
    ->withTimestamps();
```

Una vez especificado el atributo personalizado de la tabla intermedia, se puede acceder a los datos de la tabla intermedia utilizando el nombre personalizado:

```php
$users = User::with('podcasts')->get();

foreach ($users->flatMap->podcasts as $podcast) {
    echo $podcast->subscription->created_at;
}
```

<a name="filtering-queries-via-intermediate-table-columns"></a>
### Filtrado de consultas mediante columnas de la tabla intermedia

También se pueden filtrar los resultados devueltos por las consultas de relaciones `belongsToMany` utilizando los métodos `wherePivot`, `wherePivotIn`, `wherePivotNotIn`, `wherePivotBetween`, `wherePivotNotBetween`, `wherePivotNull` y `wherePivotNotNull` al definir la relación:

```php
return $this->belongsToMany(Role::class)
    ->wherePivot('approved', 1);

return $this->belongsToMany(Role::class)
    ->wherePivotIn('priority', [1, 2]);

return $this->belongsToMany(Role::class)
    ->wherePivotNotIn('priority', [1, 2]);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotBetween('created_at', ['2020-01-01 00:00:00', '2020-12-31 00:00:00']);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNotBetween('created_at', ['2020-01-01 00:00:00', '2020-12-31 00:00:00']);

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNull('expired_at');

return $this->belongsToMany(Podcast::class)
    ->as('subscriptions')
    ->wherePivotNotNull('expired_at');
```

> [!NOTE]
> Al filtrar por un valor pivot procedente de la entrada del usuario, siempre debe especificar el operador explícitamente: `->wherePivot('invite_code', '=', $code)`.

El método `wherePivot` añade una restricción de cláusula where a la consulta, pero no añade el valor especificado al crear nuevos modelos mediante la relación definida. Si es necesario consultar y crear relaciones con un valor pivot concreto, se puede utilizar el método `withPivotValue`:

```php
return $this->belongsToMany(Role::class)
    ->withPivotValue('approved', 1);
```

<a name="ordering-queries-via-intermediate-table-columns"></a>
### Ordenación de consultas mediante columnas de la tabla intermedia

Se pueden ordenar los resultados devueltos por las consultas de relaciones `belongsToMany` utilizando los métodos `orderByPivot` y `orderByPivotDesc`. En el siguiente ejemplo, se recuperarán todas las insignias más recientes del usuario:

```php
return $this->belongsToMany(Badge::class)
    ->where('rank', 'gold')
    ->orderByPivotDesc('created_at');
```

<a name="defining-custom-intermediate-table-models"></a>
### Definición de modelos personalizados de la tabla intermedia

Si se desea definir un modelo personalizado para representar la tabla intermedia de la relación muchos a muchos, se puede llamar al método `using` al definir la relación. Los modelos pivot personalizados ofrecen la oportunidad de definir un comportamiento adicional en el modelo pivot, como métodos y casts.

Los modelos pivot personalizados muchos a muchos deben extender la clase `Illuminate\Database\Eloquent\Relations\Pivot`, mientras que los modelos pivot personalizados polimórficos muchos a muchos deben extender la clase `Illuminate\Database\Eloquent\Relations\MorphPivot`. Por ejemplo, se puede definir un modelo `Role` que utilice un modelo pivot personalizado `RoleUser`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;

class Role extends Model
{
    /**
     * The users that belong to the role.
     */
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class)->using(RoleUser::class);
    }
}
```

Al definir el modelo `RoleUser`, debe extenderse la clase `Illuminate\Database\Eloquent\Relations\Pivot`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Relations\Pivot;

class RoleUser extends Pivot
{
    // ...
}
```

> [!WARNING]
> Los modelos pivot no pueden utilizar el trait `SoftDeletes`. Si es necesario eliminar de forma lógica registros pivot, considere convertir el modelo pivot en un modelo de Eloquent real.

<a name="custom-pivot-models-and-incrementing-ids"></a>
#### Modelos pivot personalizados e ID incrementales

Si se ha definido una relación muchos a muchos que utiliza un modelo pivot personalizado, y ese modelo pivot tiene una clave primaria autoincremental, debe asegurarse de que la clase del modelo pivot personalizado utilice el atributo `Table` con `incrementing` establecido en `true`:

```php
use Illuminate\Database\Eloquent\Attributes\Table;
use Illuminate\Database\Eloquent\Relations\Pivot;

#[Table(incrementing: true)]
class RoleUser extends Pivot
{
    // ...
}
```

<a name="automatically-hydrating-pivot-relationships"></a>
#### Hidratación automática de relaciones pivot

Cuando un modelo pivot personalizado define relaciones `belongsTo` con el modelo que declara la relación y con el modelo relacionado, se puede invocar `chaperone` para hidratar automáticamente esas relaciones en cada modelo pivot. Esto evita consultas adicionales al acceder a los modelos a través del pivot:

```php
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\BelongsToMany;
use Illuminate\Database\Eloquent\Relations\Pivot;

class RoleUser extends Pivot
{
    public function role(): BelongsTo
    {
        return $this->belongsTo(Role::class);
    }

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}

class Role extends Model
{
    public function users(): BelongsToMany
    {
        return $this->belongsToMany(User::class)
            ->using(RoleUser::class)
            ->chaperone();
    }
}
```

Eloquent intentará inferir los nombres de las relaciones pivot. Si el modelo pivot utiliza nombres no estándar, pase a `chaperone` los nombres de las relaciones del modelo que declara la relación y del modelo relacionado:

```php
return $this->belongsToMany(User::class)
    ->using(RoleUser::class)
    ->chaperone(declaring: 'role', related: 'user');
```

<a name="polymorphic-relationships"></a>
## Relaciones polimórficas

Una relación polimórfica permite que el modelo hijo pertenezca a más de un tipo de modelo utilizando una única asociación. Por ejemplo, imagine que se está construyendo una aplicación que permite a los usuarios compartir publicaciones de blog y videos. En tal aplicación, un modelo `Comment` podría pertenecer tanto a los modelos `Post` como a `Video`.

<a name="one-to-one-polymorphic-relations"></a>
### Uno a uno (polimórfica)

<a name="one-to-one-polymorphic-table-structure"></a>
#### Estructura de la tabla

Una relación polimórfica uno a uno es similar a una relación uno a uno típica; sin embargo, el modelo hijo puede pertenecer a más de un tipo de modelo utilizando una única asociación. Por ejemplo, una publicación de blog `Post` y un `User` pueden compartir una relación polimórfica con un modelo `Image`. Utilizar una relación polimórfica uno a uno permite tener una única tabla de imágenes que pueden asociarse con publicaciones y usuarios. Primero, examinemos la estructura de la tabla:

```text
posts
    id - integer
    name - string

users
    id - integer
    name - string

images
    id - integer
    url - string
    imageable_type - string
    imageable_id - integer
```

Observe las columnas `imageable_id` e `imageable_type` en la tabla `images`. La columna `imageable_id` contendrá el valor de ID de la publicación o del usuario, mientras que la columna `imageable_type` contendrá el nombre de la clase del modelo padre. La columna `imageable_type` es utilizada por Eloquent para determinar qué "tipo" de modelo padre devolver al acceder a la relación `imageable`. En este caso, la columna contendría `App\Models\Post` o `App\Models\User`.

<a name="one-to-one-polymorphic-model-structure"></a>
#### Estructura del modelo

A continuación, examinemos las definiciones de modelos necesarias para construir esta relación:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class Image extends Model
{
    /**
     * Get the parent imageable model (user or post).
     */
    public function imageable(): MorphTo
    {
        return $this->morphTo();
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphOne;

class Post extends Model
{
    /**
     * Obtener la imagen de la publicación
     */
    public function image(): MorphOne
    {
        return $this->morphOne(Image::class, 'imageable');
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphOne;

class User extends Model
{
    /**
     * Obtener la imagen del usuario
     */
    public function image(): MorphOne
    {
        return $this->morphOne(Image::class, 'imageable');
    }
}
```

<a name="one-to-one-polymorphic-retrieving-the-relationship"></a>
#### Recuperación de la relación

Una vez definidos la tabla de la base de datos y los modelos, se puede acceder a las relaciones mediante los modelos. Por ejemplo, para recuperar la imagen de una publicación, se puede acceder a la propiedad dinámica de relación `image`:

```php
use App\Models\Post;

$post = Post::find(1);

$image = $post->image;
```

Se puede recuperar el padre del modelo polimórfico accediendo al nombre del método que realiza la llamada a `morphTo`. En este caso, es el método `imageable` en el modelo `Image`. Por lo tanto, se accederá a ese método como propiedad dinámica de relación:

```php
use App\Models\Image;

$image = Image::find(1);

$imageable = $image->imageable;
```

La relación `imageable` en el modelo `Image` devolverá una instancia de `Post` o de `User`, dependiendo de qué tipo de modelo sea propietario de la imagen.

<a name="morph-one-to-one-key-conventions"></a>
#### Convenciones de claves

Si es necesario, se puede especificar el nombre de las columnas "id" y "type" utilizadas por el modelo hijo polimórfico. Si se hace así, asegúrese de pasar siempre el nombre de la relación como primer argumento al método `morphTo`. Normalmente, este valor debe coincidir con el nombre del método, por lo que se puede utilizar la constante `__FUNCTION__` de PHP:

```php
/**
 * Get the model that the image belongs to.
 */
public function imageable(): MorphTo
{
    return $this->morphTo(__FUNCTION__, 'imageable_type', 'imageable_id');
}
```

<a name="one-to-many-polymorphic-relations"></a>
### Uno a muchos (polimórfica)

<a name="one-to-many-polymorphic-table-structure"></a>
#### Estructura de la tabla

Una relación polimórfica uno a muchos es similar a una relación uno a muchos típica; sin embargo, el modelo hijo puede pertenecer a más de un tipo de modelo utilizando una única asociación. Por ejemplo, imagine que los usuarios de la aplicación pueden "comentar" publicaciones y videos. Utilizando relaciones polimórficas, se puede utilizar una única tabla `comments` para contener comentarios tanto de publicaciones como de videos. Primero, examinemos la estructura de la tabla necesaria para construir esta relación:

```text
posts
    id - integer
    title - string
    body - text

videos
    id - integer
    title - string
    url - string

comments
    id - integer
    body - text
    commentable_type - string
    commentable_id - integer
```

<a name="one-to-many-polymorphic-model-structure"></a>
#### Estructura del modelo

A continuación, examinemos las definiciones de modelos necesarias para construir esta relación:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class Comment extends Model
{
    /**
     * Obtener el modelo comentable padre (publicación o video)
     */
    public function commentable(): MorphTo
    {
        return $this->morphTo();
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphMany;

class Post extends Model
{
    /**
     * Obtener todos los comentarios de la publicación
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphMany;

class Video extends Model
{
    /**
     * Obtener todos los comentarios del video
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable');
    }
}
```

<a name="one-to-many-polymorphic-retrieving-the-relationship"></a>
#### Recuperación de la relación

Una vez definidos la tabla de la base de datos y los modelos, se puede acceder a las relaciones mediante las propiedades dinámicas de relación del modelo. Por ejemplo, para acceder a todos los comentarios de una publicación, se puede utilizar la propiedad dinámica `comments`:

```php
use App\Models\Post;

$post = Post::find(1);

foreach ($post->comments as $comment) {
    // ...
}
```

También se puede recuperar el padre de un modelo hijo polimórfico accediendo al nombre del método que realiza la llamada a `morphTo`. En este caso, es el método `commentable` en el modelo `Comment`. Por lo tanto, se accederá a ese método como propiedad dinámica de relación para acceder al modelo padre del comentario:

```php
use App\Models\Comment;

$comment = Comment::find(1);

$commentable = $comment->commentable;
```

La relación `commentable` en el modelo `Comment` devolverá una instancia de `Post` o de `Video`, dependiendo de qué tipo de modelo sea el padre del comentario.

<a name="polymorphic-automatically-hydrating-parent-models-on-children"></a>
#### Hidratación automática de modelos padre en modelos hijo

Incluso al utilizar la carga anticipada de Eloquent, pueden surgir problemas de consulta "N + 1" si se intenta acceder al modelo padre desde un modelo hijo mientras se recorren los modelos hijo en un bucle:

```php
$posts = Post::with('comments')->get();

foreach ($posts as $post) {
    foreach ($post->comments as $comment) {
        echo $comment->commentable->title;
    }
}
```

En el ejemplo anterior, se ha introducido un problema de consulta "N + 1" porque, aunque los comentarios se cargaron de forma anticipada para cada modelo `Post`, Eloquent no hidrata automáticamente el `Post` padre en cada modelo hijo `Comment`.

Si se desea que Eloquent hidrate automáticamente los modelos padre en sus hijos, se puede invocar el método `chaperone` al definir una relación `morphMany`:

```php
class Post extends Model
{
    /**
     * Get all of the post's comments.
     */
    public function comments(): MorphMany
    {
        return $this->morphMany(Comment::class, 'commentable')->chaperone();
    }
}
```

O bien, si se desea optar por la hidratación automática del modelo padre en tiempo de ejecución, se puede invocar el método `chaperone` al cargar la relación de forma anticipada:

```php
use App\Models\Post;

$posts = Post::with([
    'comments' => fn ($comments) => $comments->chaperone(),
])->get();
```

<a name="one-of-many-polymorphic-relations"></a>
### Uno de muchos (polimórfica)

A veces un modelo puede tener muchos modelos relacionados, pero se desea recuperar fácilmente el modelo relacionado "más reciente" o "más antiguo" de la relación. Por ejemplo, un modelo `User` puede estar relacionado con muchos modelos `Image`, pero se desea definir una forma cómoda de interactuar con la imagen más reciente subida por el usuario. Esto puede lograrse utilizando el tipo de relación `morphOne` combinado con los métodos `ofMany`:

```php
/**
 * Get the user's most recent image.
 */
public function latestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->latestOfMany();
}
```

Del mismo modo, se puede definir un método para recuperar el modelo relacionado "más antiguo", o primero, de una relación:

```php
/**
 * Get the user's oldest image.
 */
public function oldestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->oldestOfMany();
}
```

De forma predeterminada, los métodos `latestOfMany` y `oldestOfMany` recuperarán el modelo relacionado más reciente o más antiguo según la clave primaria del modelo, que debe ser ordenable. Sin embargo, a veces puede desearse recuperar un único modelo de una relación mayor utilizando un criterio de ordenación diferente.

Por ejemplo, utilizando el método `ofMany`, se puede recuperar la imagen con más "me gusta" del usuario. El método `ofMany` acepta la columna ordenable como primer argumento y qué función de agregación (`min` o `max`) aplicar al consultar el modelo relacionado:

```php
/**
 * Get the user's most popular image.
 */
public function bestImage(): MorphOne
{
    return $this->morphOne(Image::class, 'imageable')->ofMany('likes', 'max');
}
```

> [!NOTE]
> Es posible construir relaciones "uno de muchos" más avanzadas. Para obtener más información, consulte la [documentación de has one of many](#advanced-has-one-of-many-relationships).

<a name="many-to-many-polymorphic-relations"></a>
### Muchos a muchos (polimórfica)

<a name="many-to-many-polymorphic-table-structure"></a>
#### Estructura de la tabla

Las relaciones polimórficas muchos a muchos son ligeramente más complicadas que las relaciones "morph one" y "morph many". Por ejemplo, un modelo `Post` y un modelo `Video` podrían compartir una relación polimórfica con un modelo `Tag`. Utilizar una relación polimórfica muchos a muchos en esta situación permitiría almacenar en una sola tabla las etiquetas que pueden asociarse con publicaciones o videos. Primero, examinemos la estructura de la tabla necesaria para construir esta relación:

```text
posts
    id - integer
    name - string

videos
    id - integer
    name - string

tags
    id - integer
    name - string

taggables
    tag_id - integer
    taggable_type - string
    taggable_id - integer
```

> [!NOTE]
> Antes de profundizar en las relaciones polimórficas muchos a muchos, puede resultar beneficioso leer la documentación sobre las [relaciones típicas de muchos a muchos](#many-to-many).

<a name="many-to-many-polymorphic-model-structure"></a>
#### Estructura del modelo

A continuación, ya se puede definir las relaciones en los modelos. Los modelos `Post` y `Video` contendrán ambos un método `tags` que llama al método `morphToMany` proporcionado por la clase base del modelo de Eloquent.

El método `morphToMany` acepta el nombre del modelo relacionado, así como el "nombre de la relación". Según el nombre asignado a la tabla intermedia y las claves que contiene, se hará referencia a la relación como "taggable":

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphToMany;

class Post extends Model
{
    /**
     * Obtener todas las etiquetas de la publicación
     */
    public function tags(): MorphToMany
    {
        return $this->morphToMany(Tag::class, 'taggable');
    }
}
```

<a name="many-to-many-polymorphic-defining-the-inverse-of-the-relationship"></a>
#### Definición de la inversa de la relación

A continuación, en el modelo `Tag`, debe definirse un método para cada uno de sus posibles modelos padre. En este ejemplo, se definirán un método `posts` y un método `videos`. Ambos métodos deben devolver el resultado del método `morphedByMany`.

El método `morphedByMany` acepta el nombre del modelo relacionado, así como el "nombre de la relación". Según el nombre que asignamos a nuestra tabla intermedia y las claves que contiene, nos referiremos a la relación como "taggable":

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphToMany;

class Tag extends Model
{
    /**
     * Obtener todas las publicaciones asignadas a esta etiqueta
     */
    public function posts(): MorphToMany
    {
        return $this->morphedByMany(Post::class, 'taggable');
    }

    /**
     * Obtener todos los videos asignados a esta etiqueta
     */
    public function videos(): MorphToMany
    {
        return $this->morphedByMany(Video::class, 'taggable');
    }
}
```

<a name="many-to-many-polymorphic-retrieving-the-relationship"></a>
#### Recuperación de la relación

Una vez definidos la tabla de la base de datos y los modelos, se puede acceder a las relaciones mediante los modelos. Por ejemplo, para acceder a todas las etiquetas de una publicación, se puede utilizar la propiedad dinámica de relación `tags`:

```php
use App\Models\Post;

$post = Post::find(1);

foreach ($post->tags as $tag) {
    // ...
}
```

Se puede recuperar el padre de una relación polimórfica desde el modelo hijo polimórfico accediendo al nombre del método que realiza la llamada a `morphedByMany`. En este caso, son los métodos `posts` o `videos` en el modelo `Tag`:

```php
use App\Models\Tag;

$tag = Tag::find(1);

foreach ($tag->posts as $post) {
    // ...
}

foreach ($tag->videos as $video) {
    // ...
}
```

<a name="custom-polymorphic-types"></a>
### Tipos polimórficos personalizados

De forma predeterminada, Laravel utilizará el nombre de clase completamente cualificado para almacenar el "tipo" del modelo relacionado. Por ejemplo, dada la relación uno a muchos anterior en la que un modelo `Comment` puede pertenecer a un modelo `Post` o a un modelo `Video`, el `commentable_type` predeterminado sería `App\Models\Post` o `App\Models\Video`, respectivamente. Sin embargo, puede desearse desacoplar estos valores de la estructura interna de la aplicación.

Por ejemplo, en lugar de utilizar los nombres de los modelos como "tipo", se pueden utilizar cadenas sencillas como `post` y `video`. Al hacerlo, los valores de la columna "tipo" polimórfica en la base de datos seguirán siendo válidos incluso si se renombran los modelos:

```php
use Illuminate\Database\Eloquent\Relations\Relation;

Relation::enforceMorphMap([
    'post' => 'App\Models\Post',
    'video' => 'App\Models\Video',
]);
```

Se puede llamar al método `enforceMorphMap` en el método `boot` de la clase `App\Providers\AppServiceProvider` o crear un proveedor de servicios independiente si se desea.

Se puede determinar el alias morph de un modelo indicado en tiempo de ejecución utilizando el método `getMorphClass` del modelo. Por el contrario, se puede determinar el nombre de clase completamente cualificado asociado a un alias morph utilizando el método `Relation::getMorphedModel`:

```php
use Illuminate\Database\Eloquent\Relations\Relation;

$alias = $post->getMorphClass();

$class = Relation::getMorphedModel($alias);
```

> [!WARNING]
> Al añadir un "morph map" a la aplicación existente, cada valor de columna `*_type` morfable de la base de datos que siga conteniendo una clase completamente cualificada deberá convertirse en su nombre del "map".

<a name="dynamic-relationships"></a>
### Relaciones dinámicas

Se puede utilizar el método `resolveRelationUsing` para definir relaciones entre modelos de Eloquent en tiempo de ejecución. Aunque normalmente no se recomienda para el desarrollo habitual de aplicaciones, esto puede resultar útil ocasionalmente al desarrollar paquetes de Laravel.

El método `resolveRelationUsing` acepta el nombre de relación deseado como primer argumento. El segundo argumento pasado al método debe ser una clausura que acepte la instancia del modelo y devuelva una definición válida de relación de Eloquent. Normalmente, las relaciones dinámicas deben configurarse dentro del método boot de un [proveedor de servicios](/docs/{{version}}/providers):

```php
use App\Models\Order;
use App\Models\Customer;

Order::resolveRelationUsing('customer', function (Order $orderModel) {
    return $orderModel->belongsTo(Customer::class, 'customer_id');
});
```

> [!WARNING]
> Al definir relaciones dinámicas, proporcione siempre argumentos explícitos con los nombres de las claves a los métodos de relación de Eloquent.

<a name="querying-relations"></a>
## Consulta de relaciones

Como todas las relaciones de Eloquent se definen mediante métodos, se pueden llamar a esos métodos para obtener una instancia de la relación sin ejecutar realmente una consulta para cargar los modelos relacionados. Además, todos los tipos de relaciones de Eloquent también sirven como [constructores de consultas](/docs/{{version}}/queries), lo que permite continuar encadenando restricciones en la consulta de relación antes de ejecutar finalmente la consulta SQL en la base de datos.

Por ejemplo, imagine una aplicación de blog en la que un modelo `User` tiene muchos modelos `Post` asociados:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\HasMany;

class User extends Model
{
    /**
     * Obtener todas las publicaciones del usuario
     */
    public function posts(): HasMany
    {
        return $this->hasMany(Post::class);
    }
}
```

Se puede consultar la relación `posts` y añadir restricciones adicionales a la relación de la siguiente manera:

```php
use App\Models\User;

$user = User::find(1);

$user->posts()->where('active', 1)->get();
```

Se puede utilizar cualquiera de los métodos del [constructor de consultas](/docs/{{version}}/queries) de Laravel en la relación, así que asegúrese de explorar la documentación del constructor de consultas para conocer todos los métodos disponibles.

<a name="chaining-orwhere-clauses-after-relationships"></a>
#### Encadenamiento de cláusulas `orWhere` después de las relaciones

Como se ha demostrado en el ejemplo anterior, se pueden añadir restricciones adicionales a las relaciones al consultarlas. Sin embargo, tenga cuidado al encadenar cláusulas `orWhere` en una relación, ya que las cláusulas `orWhere` se agruparán lógicamente al mismo nivel que la restricción de la relación:

```php
$user->posts()
    ->where('active', 1)
    ->orWhere('votes', '>=', 100)
    ->get();
```

El ejemplo anterior generará el siguiente SQL. Como puede verse, la cláusula `or` indica a la consulta que devuelva _cualquier_ publicación con más de 100 votos. La consulta ya no está restringida a un usuario concreto:

```sql
select *
from posts
where user_id = ? and active = 1 or votes >= 100
```

En la mayoría de las situaciones, deben utilizarse [grupos lógicos](/docs/{{version}}/queries#logical-grouping) para agrupar las comprobaciones condicionales entre paréntesis:

```php
use Illuminate\Database\Eloquent\Builder;

$user->posts()
    ->where(function (Builder $query) {
        return $query->where('active', 1)
            ->orWhere('votes', '>=', 100);
    })
    ->get();
```

El ejemplo anterior producirá el siguiente SQL. Observe que la agrupación lógica ha agrupado correctamente las restricciones y la consulta permanece restringida a un usuario concreto:

```sql
select *
from posts
where user_id = ? and (active = 1 or votes >= 100)
```

<a name="relationship-methods-vs-dynamic-properties"></a>
### Métodos de relación frente a propiedades dinámicas

Si no es necesario añadir restricciones adicionales a una consulta de relación de Eloquent, se puede acceder a la relación como si fuera una propiedad. Por ejemplo, siguiendo con nuestros modelos de ejemplo `User` y `Post`, se puede acceder a todas las publicaciones de un usuario de la siguiente manera:

```php
use App\Models\User;

$user = User::find(1);

foreach ($user->posts as $post) {
    // ...
}
```

Las propiedades dinámicas de relación realizan una "carga diferida", lo que significa que solo cargarán sus datos de relación cuando realmente se acceda a ellas. Debido a esto, los desarrolladores suelen utilizar la [carga anticipada](#eager-loading) para precargar las relaciones que saben que se accederán después de cargar el modelo. La carga anticipada proporciona una reducción significativa de las consultas SQL que deben ejecutarse para cargar las relaciones de un modelo.

<a name="querying-relationship-existence"></a>
### Consulta de existencia de relaciones

Al recuperar registros de modelos, puede desearse limitar los resultados según la existencia de una relación. Por ejemplo, imagine que se desea recuperar todas las publicaciones de blog que tengan al menos un comentario. Para ello, se puede pasar el nombre de la relación a los métodos `has` y `orHas`:

```php
use App\Models\Post;

// Retrieve all posts that have at least one comment...
$posts = Post::has('comments')->get();
```

También se puede especificar un operador y un valor de conteo para personalizar aún más la consulta:

```php
// Retrieve all posts that have three or more comments...
$posts = Post::has('comments', '>=', 3)->get();
```

Pueden construirse sentencias `has` anidadas utilizando la notación de puntos. Por ejemplo, se pueden recuperar todas las publicaciones que tengan al menos un comentario que tenga al menos una imagen:

```php
// Retrieve posts that have at least one comment with images...
$posts = Post::has('comments.images')->get();
```

Si se necesita aún más potencia, se pueden utilizar los métodos `whereHas` y `orWhereHas` para definir restricciones de consulta adicionales en las consultas `has`, como inspeccionar el contenido de un comentario:

```php
use Illuminate\Database\Eloquent\Builder;

// Retrieve posts with at least one comment containing words like code%...
$posts = Post::whereHas('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
})->get();

// Retrieve posts with at least ten comments containing words like code%...
$posts = Post::whereHas('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
}, '>=', 10)->get();
```

> [!WARNING]
> Eloquent actualmente no admite consultar la existencia de relaciones entre bases de datos. Las relaciones deben existir dentro de la misma base de datos.

<a name="many-to-many-relationship-existence-queries"></a>
#### Consultas de existencia de relaciones muchos a muchos

El método `whereAttachedTo` puede utilizarse para consultar modelos que tengan una vinculación muchos a muchos con un modelo o una colección de modelos:

```php
$users = User::whereAttachedTo($role)->get();
```

También se puede proporcionar una instancia de [colección](/docs/{{version}}/eloquent-collections) al método `whereAttachedTo`. Al hacerlo, Laravel recuperará los modelos vinculados a cualquiera de los modelos de la colección:

```php
$tags = Tag::whereLike('name', '%laravel%')->get();

$posts = Post::whereAttachedTo($tags)->get();
```

<a name="inline-relationship-existence-queries"></a>
#### Consultas inline de existencia de relaciones

Si se desea consultar la existencia de una relación con una única y sencilla condición where adjunta a la consulta de relación, puede resultar más cómodo utilizar los métodos `whereRelation`, `orWhereRelation`, `whereMorphRelation` y `orWhereMorphRelation`. Por ejemplo, se pueden consultar todas las publicaciones que tengan comentarios no aprobados:

```php
use App\Models\Post;

$posts = Post::whereRelation('comments', 'is_approved', false)->get();
```

También puede especificar un operador:

```php
$posts = Post::whereRelation(
    'comments', 'created_at', '>=', now()->minus(hours: 1)
)->get();
```

A diferencia del método `where` del constructor de consultas, cuando se omite el operador, los métodos `whereRelation`, `orWhereRelation`, `whereDoesntHaveRelation`, `orWhereDoesntHaveRelation`, `whereMorphRelation`, `orWhereMorphRelation`, `whereMorphDoesntHaveRelation` y `orWhereMorphDoesntHaveRelation` pueden interpretar un valor como `<>` como el operador. Cuando el valor procede de la entrada del usuario, siempre debe especificar el operador explícitamente:

```php
$posts = Post::whereRelation('comments', 'author_id', '=', $request->input('author'))->get();
```

<a name="querying-relationship-absence"></a>
### Consulta de ausencia de relaciones

Al recuperar registros de modelos, puede desearse limitar los resultados según la ausencia de una relación. Por ejemplo, imagine que se desea recuperar todas las publicaciones de blog que **no** tengan ningún comentario. Para ello, se puede pasar el nombre de la relación a los métodos `doesntHave` y `orDoesntHave`:

```php
use App\Models\Post;

$posts = Post::doesntHave('comments')->get();
```

Si se necesita aún más potencia, se pueden utilizar los métodos `whereDoesntHave` y `orWhereDoesntHave` para añadir restricciones de consulta adicionales a las consultas `doesntHave`, como inspeccionar el contenido de un comentario:

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::whereDoesntHave('comments', function (Builder $query) {
    $query->where('content', 'like', 'code%');
})->get();
```

Se puede utilizar la notación de puntos para ejecutar una consulta sobre una relación anidada. Por ejemplo, la siguiente consulta recuperará todas las publicaciones sin comentarios, así como las publicaciones cuyos comentarios no provengan de usuarios bloqueados:

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::whereDoesntHave('comments.author', function (Builder $query) {
    $query->where('banned', 1);
})->get();
```

<a name="querying-morph-to-relationships"></a>
### Consulta de relaciones morph to

Para consultar la existencia de relaciones "morph to", se pueden utilizar los métodos `whereHasMorph` y `whereDoesntHaveMorph`. Estos métodos aceptan el nombre de la relación como primer argumento. A continuación, los métodos aceptan los nombres de los modelos relacionados que se desea incluir en la consulta. Por último, se puede proporcionar una clausura que personalice la consulta de relación:

```php
use App\Models\Comment;
use App\Models\Post;
use App\Models\Video;
use Illuminate\Database\Eloquent\Builder;

// Recuperar comentarios asociados a publicaciones o videos con un título como code%
$comments = Comment::whereHasMorph(
    'commentable',
    [Post::class, Video::class],
    function (Builder $query) {
        $query->where('title', 'like', 'code%');
    }
)->get();

// Retrieve comments associated to posts with a title not like code%...
$comments = Comment::whereDoesntHaveMorph(
    'commentable',
    Post::class,
    function (Builder $query) {
        $query->where('title', 'like', 'code%');
    }
)->get();
```

En ocasiones puede ser necesario añadir restricciones de consulta basadas en el "tipo" del modelo polimórfico relacionado. La clausura pasada al método `whereHasMorph` puede recibir un valor `$type` como segundo argumento. Este argumento permite inspeccionar el "tipo" de la consulta que se está construyendo:

```php
use Illuminate\Database\Eloquent\Builder;

$comments = Comment::whereHasMorph(
    'commentable',
    [Post::class, Video::class],
    function (Builder $query, string $type) {
        $column = $type === Post::class ? 'content' : 'title';

        $query->where($column, 'like', 'code%');
    }
)->get();
```

A veces se puede desear consultar los hijos del padre de una relación "morph to". Esto puede lograrse utilizando los métodos `whereMorphedTo` y `whereNotMorphedTo`, que determinarán automáticamente la asignación de tipo morph adecuada para el modelo indicado. Estos métodos aceptan el nombre de la relación `morphTo` como primer argumento y el modelo padre relacionado como segundo argumento:

```php
$comments = Comment::whereMorphedTo('commentable', $post)
    ->orWhereMorphedTo('commentable', $video)
    ->get();
```

<a name="querying-all-morph-to-related-models"></a>
#### Consulta de todos los modelos relacionados

En lugar de pasar un array de posibles modelos polimórficos, se puede proporcionar `*` como valor comodín. Esto indicará a Laravel que recupere todos los tipos polimórficos posibles de la base de datos. Laravel ejecutará una consulta adicional para realizar esta operación:

```php
use Illuminate\Database\Eloquent\Builder;

$comments = Comment::whereHasMorph('commentable', '*', function (Builder $query) {
    $query->where('title', 'like', 'foo%');
})->get();
```

<a name="aggregating-related-models"></a>
## Agregación de modelos relacionados

<a name="counting-related-models"></a>
### Conteo de modelos relacionados

A veces puede desearse contar el número de modelos relacionados de una relación determinada sin cargar realmente los modelos. Para lograrlo, se puede utilizar el método `withCount`. El método `withCount` colocará un atributo `{relation}_count` en los modelos resultantes:

```php
use App\Models\Post;

$posts = Post::withCount('comments')->get();

foreach ($posts as $post) {
    echo $post->comments_count;
}
```

Si se pasa un array al método `withCount`, se pueden añadir los "conteos" de múltiples relaciones, así como añadir restricciones adicionales a las consultas:

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::withCount(['votes', 'comments' => function (Builder $query) {
    $query->where('content', 'like', 'code%');
}])->get();

echo $posts[0]->votes_count;
echo $posts[0]->comments_count;
```

También se puede crear un alias para el resultado del conteo de la relación, lo que permite múltiples conteos en la misma relación:

```php
use Illuminate\Database\Eloquent\Builder;

$posts = Post::withCount([
    'comments',
    'comments as pending_comments_count' => function (Builder $query) {
        $query->where('approved', false);
    },
])->get();

echo $posts[0]->comments_count;
echo $posts[0]->pending_comments_count;
```

<a name="deferred-count-loading"></a>
#### Carga diferida de conteos

Utilizando el método `loadCount`, se puede cargar el conteo de una relación después de que el modelo padre ya se haya recuperado:

```php
$book = Book::first();

$book->loadCount('genres');
```

Si es necesario establecer restricciones de consulta adicionales en la consulta de conteo, se puede pasar un array indexado por las relaciones que se desean contar. Los valores del array deben ser clausuras que reciban la instancia del constructor de consultas:

```php
$book->loadCount(['reviews' => function (Builder $query) {
    $query->where('rating', 5);
}]);
```

<a name="relationship-counting-and-custom-select-statements"></a>
#### Conteo de relaciones y sentencias select personalizadas

Si se combina `withCount` con una sentencia `select`, asegúrese de llamar a `withCount` después del método `select`:

```php
$posts = Post::select(['title', 'body'])
    ->withCount('comments')
    ->get();
```

<a name="other-aggregate-functions"></a>
### Otras funciones de agregación

Además del método `withCount`, Eloquent proporciona los métodos `withMin`, `withMax`, `withAvg`, `withSum` y `withExists`. Estos métodos colocarán un atributo `{relation}_{function}_{column}` en los modelos resultantes:

```php
use App\Models\Post;

$posts = Post::withSum('comments', 'votes')->get();

foreach ($posts as $post) {
    echo $post->comments_sum_votes;
}
```

Si se desea acceder al resultado de la función de agregación utilizando otro nombre, se puede especificar un alias propio:

```php
$posts = Post::withSum('comments as total_comments', 'votes')->get();

foreach ($posts as $post) {
    echo $post->total_comments;
}
```

Al igual que el método `loadCount`, también están disponibles versiones diferidas de estos métodos. Estas operaciones de agregación adicionales pueden realizarse en modelos de Eloquent que ya se han recuperado:

```php
$post = Post::first();

$post->loadSum('comments', 'votes');
```

Si se combinan estos métodos de agregación con una sentencia `select`, asegúrese de llamar a los métodos de agregación después del método `select`:

```php
$posts = Post::select(['title', 'body'])
    ->withExists('comments')
    ->get();
```

<a name="counting-related-models-on-morph-to-relationships"></a>
### Conteo de modelos relacionados en relaciones morph to

Si se desea cargar de forma anticipada una relación "morph to", así como los conteos de modelos relacionados de las distintas entidades que esa relación puede devolver, se puede utilizar el método `with` en combinación con el método `morphWithCount` de la relación `morphTo`.

En este ejemplo, supongamos que los modelos `Photo` y `Post` pueden crear modelos `ActivityFeed`. Supondremos que el modelo `ActivityFeed` define una relación "morph to" denominada `parentable` que permite recuperar el modelo padre `Photo` o `Post` para una instancia determinada de `ActivityFeed`. Además, supongamos que los modelos `Photo` "tienen muchos" modelos `Tag` y los modelos `Post` "tienen muchos" modelos `Comment`.

Ahora, imaginemos que se desea recuperar instancias de `ActivityFeed` y cargar de forma anticipada los modelos padre `parentable` de cada instancia de `ActivityFeed`. Además, se desea recuperar el número de etiquetas asociadas a cada foto padre y el número de comentarios asociados a cada publicación padre:

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$activities = ActivityFeed::with([
    'parentable' => function (MorphTo $morphTo) {
        $morphTo->morphWithCount([
            Photo::class => ['tags'],
            Post::class => ['comments'],
        ]);
    }])->get();
```

<a name="morph-to-deferred-count-loading"></a>
#### Carga diferida del conteo

Supongamos que ya se han recuperado un conjunto de modelos `ActivityFeed` y ahora se desea cargar los conteos de relaciones anidadas de los distintos modelos `parentable` asociados a los feeds de actividad. Se puede utilizar el método `loadMorphCount` para lograrlo:

```php
$activities = ActivityFeed::with('parentable')->get();

$activities->loadMorphCount('parentable', [
    Photo::class => ['tags'],
    Post::class => ['comments'],
]);
```

<a name="eager-loading"></a>
## Carga anticipada

Al acceder a las relaciones de Eloquent como propiedades, los modelos relacionados se "cargan de forma diferida". Esto significa que los datos de la relación no se cargan realmente hasta que se accede por primera vez a la propiedad. Sin embargo, Eloquent puede "cargar de forma anticipada" las relaciones en el momento en que se consulta el modelo padre. La carga anticipada alivia el problema de consulta "N + 1". Para ilustrar el problema de consulta N + 1, considere un modelo `Book` que "pertenece a" un modelo `Author`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Book extends Model
{
    /**
     * Obtener el autor que escribió el libro
     */
    public function author(): BelongsTo
    {
        return $this->belongsTo(Author::class);
    }
}
```

Ahora, recuperemos todos los libros y sus autores:

```php
use App\Models\Book;

$books = Book::all();

foreach ($books as $book) {
    echo $book->author->name;
}
```

Este bucle ejecutará una consulta para recuperar todos los libros de la tabla de la base de datos, y luego otra consulta por cada libro para recuperar el autor del libro. Así, si hay 25 libros, el código anterior ejecutaría 26 consultas: una para el libro original y 25 consultas adicionales para recuperar el autor de cada libro.

Afortunadamente, se puede utilizar la carga anticipada para reducir esta operación a solo dos consultas. Al construir una consulta, se puede especificar qué relaciones deben cargarse de forma anticipada utilizando el método `with`:

```php
$books = Book::with('author')->get();

foreach ($books as $book) {
    echo $book->author->name;
}
```

Para esta operación, se ejecutarán solo dos consultas: una consulta para recuperar todos los libros y una consulta para recuperar todos los autores de todos los libros:

```sql
select * from books

select * from authors where id in (1, 2, 3, 4, 5, ...)
```

<a name="eager-loading-multiple-relationships"></a>
#### Carga anticipada de múltiples relaciones

A veces puede ser necesario cargar de forma anticipada varias relaciones diferentes. Para ello, basta con pasar un array de relaciones al método `with`:

```php
$books = Book::with(['author', 'publisher'])->get();
```

<a name="nested-eager-loading"></a>
#### Carga anticipada anidada

Para cargar de forma anticipada las relaciones de una relación, se puede utilizar la sintaxis de "punto". Por ejemplo, carguemos de forma anticipada todos los autores del libro y todos los contactos personales del autor:

```php
$books = Book::with('author.contacts')->get();
```

Alternativamente, se pueden especificar relaciones cargadas de forma anticipada anidadas proporcionando un array anidado al método `with`, lo que puede resultar cómodo al cargar de forma anticipada múltiples relaciones anidadas:

```php
$books = Book::with([
    'author' => [
        'contacts',
        'publisher',
    ],
])->get();
```

<a name="nested-eager-loading-morphto-relationships"></a>
#### Carga anticipada anidada de relaciones `morphTo`

Si se desea cargar de forma anticipada una relación `morphTo`, así como las relaciones anidadas en las distintas entidades que esa relación puede devolver, se puede utilizar el método `with` en combinación con el método `morphWith` de la relación `morphTo`. Para ayudar a ilustrar este método, considere el siguiente modelo:

```php
<?php

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class ActivityFeed extends Model
{
    /**
     * Obtener el padre del registro del feed de actividad
     */
    public function parentable(): MorphTo
    {
        return $this->morphTo();
    }
}
```

En este ejemplo, supongamos que los modelos `Event`, `Photo` y `Post` pueden crear modelos `ActivityFeed`. Además, supongamos que los modelos `Event` pertenecen a un modelo `Calendar`, los modelos `Photo` están asociados con modelos `Tag` y los modelos `Post` pertenecen a un modelo `Author`.

Utilizando estas definiciones de modelos y relaciones, se pueden recuperar instancias del modelo `ActivityFeed` y cargar de forma anticipada todos los modelos `parentable` y sus respectivas relaciones anidadas:

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$activities = ActivityFeed::query()
    ->with(['parentable' => function (MorphTo $morphTo) {
        $morphTo->morphWith([
            Event::class => ['calendar'],
            Photo::class => ['tags'],
            Post::class => ['author'],
        ]);
    }])->get();
```

<a name="eager-loading-specific-columns"></a>
#### Carga anticipada de columnas concretas

No siempre es necesario obtener todas las columnas de las relaciones que se recuperan. Por este motivo, Eloquent permite especificar qué columnas de la relación se desea recuperar:

```php
$books = Book::with('author:id,name,book_id')->get();
```

> [!WARNING]
> Al utilizar esta característica, siempre debe incluirse la columna `id` y cualquier columna de clave externa relevante en la lista de columnas que se desea recuperar.

<a name="eager-loading-by-default"></a>
#### Carga anticipada predeterminada

A veces puede desearse cargar siempre algunas relaciones al recuperar un modelo. Para lograrlo, se puede definir una propiedad `$with` en el modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Book extends Model
{
    /**
     * Las relaciones que siempre deben cargarse
     *
     * @var array
     */
    protected $with = ['author'];

    /**
     * Obtener el autor que escribió el libro
     */
    public function author(): BelongsTo
    {
        return $this->belongsTo(Author::class);
    }

    /**
     * Obtener el género del libro
     */
    public function genre(): BelongsTo
    {
        return $this->belongsTo(Genre::class);
    }
}
```

Si se desea eliminar un elemento de la propiedad `$with` para una sola consulta, se puede utilizar el método `without`:

```php
$books = Book::without('author')->get();
```

Si se desea anular todos los elementos dentro de la propiedad `$with` para una sola consulta, se puede utilizar el método `withOnly`:

```php
$books = Book::withOnly('genre')->get();
```

<a name="constraining-eager-loads"></a>
### Restricción de cargas anticipadas

A veces puede desearse cargar una relación de forma anticipada, pero especificar también condiciones de consulta adicionales para la consulta de carga anticipada. Esto puede lograrse pasando un array de relaciones al método `with` donde la clave del array es un nombre de relación y el valor del array es una clausura que añade restricciones adicionales a la consulta de carga anticipada:

```php
use App\Models\User;

$users = User::with(['posts' => function ($query) {
    $query->where('title', 'like', '%code%');
}])->get();
```

En este ejemplo, Eloquent solo cargará de forma anticipada las publicaciones cuya columna `title` contenga la palabra `code`. Se pueden llamar a otros métodos del [constructor de consultas](/docs/{{version}}/queries) para personalizar aún más la operación de carga anticipada:

```php
$users = User::with(['posts' => function ($query) {
    $query->orderBy('created_at', 'desc');
}])->get();
```

<a name="constraining-eager-loading-of-morph-to-relationships"></a>
#### Restricción de la carga anticipada de relaciones `morphTo`

Si se está cargando de forma anticipada una relación `morphTo`, Eloquent ejecutará múltiples consultas para obtener cada tipo de modelo relacionado. Se pueden añadir restricciones adicionales a cada una de estas consultas utilizando el método `constrain` de la relación `MorphTo`:

```php
use Illuminate\Database\Eloquent\Relations\MorphTo;

$comments = Comment::with(['commentable' => function (MorphTo $morphTo) {
    $morphTo->constrain([
        Post::class => function ($query) {
            $query->whereNull('hidden_at');
        },
        Video::class => function ($query) {
            $query->where('type', 'educational');
        },
    ]);
}])->get();
```

En este ejemplo, Eloquent solo cargará de forma anticipada las publicaciones que no hayan sido ocultadas y los videos que tengan un valor `type` de "educational".

<a name="constraining-eager-loads-with-relationship-existence"></a>
#### Restricción de cargas anticipadas con existencia de relaciones

A veces puede ser necesario comprobar la existencia de una relación mientras se carga simultáneamente la relación con las mismas condiciones. Por ejemplo, puede desearse recuperar solo modelos `User` que tengan modelos `Post` hijo coincidentes con una condición de consulta determinada, al tiempo que se cargan de forma anticipada las publicaciones coincidentes. Esto puede lograrse utilizando el método `withWhereHas`:

```php
use App\Models\User;

$users = User::withWhereHas('posts', function ($query) {
    $query->where('featured', true);
})->get();
```

<a name="lazy-eager-loading"></a>
### Carga anticipada diferida

A veces puede ser necesario cargar una relación de forma anticipada después de que el modelo padre ya se haya recuperado. Por ejemplo, esto puede resultar útil si es necesario decidir dinámicamente si se cargan los modelos relacionados:

```php
use App\Models\Book;

$books = Book::all();

if ($condition) {
    $books->load('author', 'publisher');
}
```

Si es necesario establecer restricciones de consulta adicionales en la consulta de carga anticipada, se puede pasar un array indexado por las relaciones que se desea cargar. Los valores del array deben ser closures que reciban la instancia de la consulta:

```php
$author->load(['books' => function ($query) {
    $query->orderBy('published_date', 'asc');
}]);
```

Para cargar una relación solo cuando aún no se haya cargado, utilice el método `loadMissing`:

```php
$book->loadMissing('author');
```

<a name="nested-lazy-eager-loading-morphto"></a>
#### Carga anticipada diferida anidada y `morphTo`

Si se desea cargar de forma anticipada una relación `morphTo`, así como las relaciones anidadas en las distintas entidades que esa relación puede devolver, se puede utilizar el método `loadMorph`.

Este método acepta el nombre de la relación `morphTo` como primer argumento, y un array de pares modelo/relación como segundo argumento. Para ayudar a ilustrar este método, considere el siguiente modelo:

```php
<?php

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\MorphTo;

class ActivityFeed extends Model
{
    /**
     * Obtener el padre del registro del feed de actividad
     */
    public function parentable(): MorphTo
    {
        return $this->morphTo();
    }
}
```

En este ejemplo, supongamos que los modelos `Event`, `Photo` y `Post` pueden crear modelos `ActivityFeed`. Además, supongamos que los modelos `Event` pertenecen a un modelo `Calendar`, los modelos `Photo` están asociados con modelos `Tag` y los modelos `Post` pertenecen a un modelo `Author`.

Utilizando estas definiciones de modelos y relaciones, se pueden recuperar instancias del modelo `ActivityFeed` y cargar de forma anticipada todos los modelos `parentable` y sus respectivas relaciones anidadas:

```php
$activities = ActivityFeed::with('parentable')
    ->get()
    ->loadMorph('parentable', [
        Event::class => ['calendar'],
        Photo::class => ['tags'],
        Post::class => ['author'],
    ]);
```

<a name="automatic-eager-loading"></a>
### Carga anticipada automática

En muchos casos, Laravel puede cargar automáticamente de forma anticipada las relaciones a las que se accede. Para habilitar la carga anticipada automática, debe invocarse el método `Model::automaticallyEagerLoadRelationships` dentro del método `boot` del `AppServiceProvider` de la aplicación:

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Model::automaticallyEagerLoadRelationships();
}
```

Cuando esta característica está habilitada, Laravel intentará cargar automáticamente cualquier relación a la que se acceda y que no se haya cargado anteriormente. Por ejemplo, considere el siguiente escenario:

```php
use App\Models\User;

$users = User::all();

foreach ($users as $user) {
    foreach ($user->posts as $post) {
        foreach ($post->comments as $comment) {
            echo $comment->content;
        }
    }
}
```

Normalmente, el código anterior ejecutaría una consulta por cada usuario para recuperar sus publicaciones, así como una consulta por cada publicación para recuperar sus comentarios. Sin embargo, cuando se ha habilitado la característica `automaticallyEagerLoadRelationships`, Laravel [cargará de forma anticipada diferida](#lazy-eager-loading) automáticamente las publicaciones de todos los usuarios de la colección de usuarios cuando se intente acceder a las publicaciones en cualquiera de los usuarios recuperados. Del mismo modo, cuando se intente acceder a los comentarios de cualquier publicación recuperada, todos los comentarios se cargarán de forma anticipada diferida para todas las publicaciones que se recuperaron originalmente.

Si no se desea habilitar globalmente la carga anticipada automática, aún se puede habilitar esta característica para una sola instancia de colección de Eloquent invocando el método `withRelationshipAutoloading` en la colección:

```php
$users = User::where('vip', true)->get();

return $users->withRelationshipAutoloading();
```

<a name="preventing-lazy-loading"></a>
### Prevención de la carga diferida

Como se ha comentado anteriormente, la carga anticipada de relaciones puede proporcionar con frecuencia beneficios significativos de rendimiento a la aplicación. Por lo tanto, si se desea, se puede indicar a Laravel que siempre prevenga la carga diferida de relaciones. Para lograrlo, se puede invocar el método `preventLazyLoading` ofrecido por la clase base del modelo de Eloquent. Normalmente, este método debe llamarse dentro del método `boot` de la clase `AppServiceProvider` de la aplicación.

El método `preventLazyLoading` acepta un argumento booleano opcional que indica si debe prevenirse la carga diferida. Por ejemplo, puede desearse deshabilitar la carga diferida solo en entornos que no sean de producción, para que el entorno de producción continúe funcionando normalmente incluso si una relación cargada de forma diferida aparece accidentalmente en el código de producción:

```php
use Illuminate\Database\Eloquent\Model;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Model::preventLazyLoading(! $this->app->isProduction());
}
```

Después de prevenir la carga diferida, Eloquent lanzará una excepción `Illuminate\Database\LazyLoadingViolationException` cuando la aplicación intente cargar de forma diferida cualquier relación de Eloquent.

Se puede personalizar el comportamiento de las violaciones de carga diferida utilizando el método `handleLazyLoadingViolationUsing`. Por ejemplo, utilizando este método, se puede indicar que las violaciones de carga diferida solo se registren en lugar de interrumpir la ejecución de la aplicación con excepciones:

```php
Model::handleLazyLoadingViolationUsing(function (Model $model, string $relation) {
    $class = $model::class;

    info("Attempted to lazy load [{$relation}] on model [{$class}].");
});
```

<a name="inserting-and-updating-related-models"></a>
## Inserción y actualización de modelos relacionados

<a name="the-save-method"></a>
### El método `save`

Eloquent proporciona métodos cómodos para añadir nuevos modelos a las relaciones. Por ejemplo, tal vez sea necesario añadir un nuevo comentario a una publicación. En lugar de establecer manualmente el atributo `post_id` en el modelo `Comment`, se puede insertar el comentario utilizando el método `save` de la relación:

```php
use App\Models\Comment;
use App\Models\Post;

$comment = new Comment(['message' => 'A new comment.']);

$post = Post::find(1);

$post->comments()->save($comment);
```

Observe que no se accedió a la relación `comments` como propiedad dinámica. En su lugar, se llamó al método `comments` para obtener una instancia de la relación. El método `save` añadirá automáticamente el valor `post_id` adecuado al nuevo modelo `Comment`.

Si es necesario guardar múltiples modelos relacionados, se puede utilizar el método `saveMany`:

```php
$post = Post::find(1);

$post->comments()->saveMany([
    new Comment(['message' => 'A new comment.']),
    new Comment(['message' => 'Another new comment.']),
]);
```

Los métodos `save` y `saveMany` persistirán las instancias de modelo indicadas, pero no añadirán los modelos recién persistidos a ninguna relación en memoria que ya esté cargada en el modelo padre. Si se planea acceder a la relación después de utilizar los métodos `save` o `saveMany`, puede desearse utilizar el método `refresh` para recargar el modelo y sus relaciones:

```php
$post->comments()->save($comment);

$post->refresh();

// All comments, including the newly saved comment...
$post->comments;
```

<a name="the-push-method"></a>
#### Guardado recursivo de modelos y relaciones

Si se desea guardar el modelo y todas sus relaciones asociadas con `save`, se puede utilizar el método `push`. En este ejemplo, el modelo `Post` se guardará, así como sus comentarios y los autores de los comentarios:

```php
$post = Post::find(1);

$post->comments[0]->message = 'Message';
$post->comments[0]->author->name = 'Author Name';

$post->push();
```

El método `pushQuietly` puede utilizarse para guardar un modelo y sus relaciones asociadas sin generar ningún evento:

```php
$post->pushQuietly();
```

<a name="the-create-method"></a>
### El método `create`

Además de los métodos `save` y `saveMany`, también se puede utilizar el método `create`, que acepta un array de atributos, crea un modelo y lo inserta en la base de datos. La diferencia entre `save` y `create` es que `save` acepta una instancia completa de modelo de Eloquent, mientras que `create` acepta un `array` de PHP simple. El modelo recién creado será devuelto por el método `create`:

```php
use App\Models\Post;

$post = Post::find(1);

$comment = $post->comments()->create([
    'message' => 'A new comment.',
]);
```

Se puede utilizar el método `createMany` para crear múltiples modelos relacionados:

```php
$post = Post::find(1);

$post->comments()->createMany([
    ['message' => 'A new comment.'],
    ['message' => 'Another new comment.'],
]);
```

Los métodos `createQuietly` y `createManyQuietly` pueden utilizarse para crear un modelo (o modelos) sin despachar ningún evento:

```php
$user = User::find(1);

$user->posts()->createQuietly([
    'title' => 'Post title.',
]);

$user->posts()->createManyQuietly([
    ['title' => 'First post.'],
    ['title' => 'Second post.'],
]);
```

También se pueden utilizar los métodos `findOrNew`, `firstOrNew`, `firstOrCreate` y `updateOrCreate` para [crear y actualizar modelos en relaciones](/docs/{{version}}/eloquent#upserts).

> [!NOTE]
> Antes de utilizar el método `create`, asegúrese de revisar la documentación sobre [asignación masiva](/docs/{{version}}/eloquent#mass-assignment).

<a name="updating-belongs-to-relationships"></a>
### Relaciones Belongs To

Si se desea asignar un modelo hijo a un nuevo modelo padre, se puede utilizar el método `associate`. En este ejemplo, el modelo `User` define una relación `belongsTo` con el modelo `Account`. Este método `associate` establecerá la clave externa en el modelo hijo:

```php
use App\Models\Account;

$account = Account::find(10);

$user->account()->associate($account);

$user->save();
```

Para eliminar un modelo padre de un modelo hijo, se puede utilizar el método `dissociate`. Este método establecerá la clave externa de la relación en `null`:

```php
$user->account()->dissociate();

$user->save();
```

<a name="updating-many-to-many-relationships"></a>
### Relaciones de muchos a muchos

<a name="attaching-detaching"></a>
#### Vincular/desvincular

Eloquent también proporciona métodos para trabajar con relaciones muchos a muchos de forma más cómoda. Por ejemplo, imaginemos que un usuario puede tener muchos roles y un rol puede tener muchos usuarios. Se puede utilizar el método `attach` para vincular un rol a un usuario insertando un registro en la tabla intermedia de la relación:

```php
use App\Models\User;

$user = User::find(1);

$user->roles()->attach($roleId);
```

Al vincular una relación a un modelo, también se puede pasar un array de datos adicionales para insertarlos en la tabla intermedia:

```php
$user->roles()->attach($roleId, ['expires' => $expires]);
```

A veces puede ser necesario eliminar un rol de un usuario. Para eliminar un registro de relación muchos a muchos, utilice el método `detach`. El método `detach` eliminará el registro adecuado de la tabla intermedia; sin embargo, ambos modelos permanecerán en la base de datos:

```php
// Detach a single role from the user...
$user->roles()->detach($roleId);

// Detach all roles from the user...
$user->roles()->detach();
```

Por conveniencia, `attach` y `detach` también aceptan arrays de ID como entrada:

```php
$user = User::find(1);

$user->roles()->detach([1, 2, 3]);

$user->roles()->attach([
    1 => ['expires' => $expires],
    2 => ['expires' => $expires],
]);
```

<a name="syncing-associations"></a>
#### Sincronización de asociaciones

También se puede utilizar el método `sync` para construir asociaciones muchos a muchos. El método `sync` acepta un array de ID que se colocarán en la tabla intermedia. Cualquier ID que no esté en el array indicado se eliminará de la tabla intermedia. Así, tras completar esta operación, solo existirán en la tabla intermedia los ID del array indicado:

```php
$user->roles()->sync([1, 2, 3]);
```

También se pueden pasar valores adicionales de la tabla intermedia junto con los ID:

```php
$user->roles()->sync([1 => ['expires' => true], 2, 3]);
```

Si se desea insertar los mismos valores de la tabla intermedia con cada uno de los ID de modelo sincronizados, se puede utilizar el método `syncWithPivotValues`:

```php
$user->roles()->syncWithPivotValues([1, 2, 3], ['active' => true]);
```

Si no se desea desvincular los ID existentes que falten en el array indicado, se puede utilizar el método `syncWithoutDetaching`:

```php
$user->roles()->syncWithoutDetaching([1, 2, 3]);
```

<a name="toggling-associations"></a>
#### Alternancia de asociaciones

La relación muchos a muchos también proporciona un método `toggle` que "alterna" el estado de vinculación de los ID de modelos relacionados indicados. Si el ID indicado está actualmente vinculado, se desvinculará. Del mismo modo, si está actualmente desvinculado, se vinculará:

```php
$user->roles()->toggle([1, 2, 3]);
```

También se pueden pasar valores adicionales de la tabla intermedia junto con los ID:

```php
$user->roles()->toggle([
    1 => ['expires' => true],
    2 => ['expires' => true],
]);
```

<a name="transactional-pivot-operations"></a>
#### Operaciones pivot transaccionales

Cada una de las operaciones pivot comentadas anteriormente también tiene una variante `OrFail` (`attachOrFail`, `detachOrFail`, `syncOrFail`, `syncWithoutDetachingOrFail` y `toggleOrFail`) que envuelve la operación en una transacción de base de datos, de modo que todos los cambios se reviertan automáticamente si se lanza una excepción:

```php
$user->roles()->attachOrFail([1, 2, 3]);

$user->roles()->syncOrFail([1, 2, 3]);
```

<a name="updating-a-record-on-the-intermediate-table"></a>
#### Actualización de un registro en la tabla intermedia

Si es necesario actualizar una fila existente en la tabla intermedia de la relación, se puede utilizar el método `updateExistingPivot`. Este método acepta la clave externa del registro intermedio y un array de atributos para actualizar:

```php
$user = User::find(1);

$user->roles()->updateExistingPivot($roleId, [
    'active' => false,
]);
```

<a name="touching-parent-timestamps"></a>
## Actualización de las marcas de tiempo del modelo padre

Cuando un modelo define una relación `belongsTo` o `belongsToMany` con otro modelo, como un `Comment` que pertenece a un `Post`, a veces resulta útil actualizar la marca de tiempo del padre cuando se actualiza el modelo hijo.

Por ejemplo, cuando se actualiza un modelo `Comment`, puede desearse actualizar automáticamente ("touch") la marca de tiempo `updated_at` del `Post` propietario para que se establezca en la fecha y hora actuales. Para lograrlo, se puede utilizar el atributo `Touches` en el modelo hijo con los nombres de las relaciones cuyas marcas de tiempo `updated_at` deben actualizarse cuando se actualiza el modelo hijo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Touches;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

#[Touches(['post'])]
class Comment extends Model
{
    /**
     * Get the post that the comment belongs to.
     */
    public function post(): BelongsTo
    {
        return $this->belongsTo(Post::class);
    }
}
```

> [!WARNING]
> Las marcas de tiempo del modelo padre solo se actualizarán si el modelo hijo se actualiza utilizando el método `save` de Eloquent.
