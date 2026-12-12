# Eloquent: Colecciones

- [Introducción](#introduction)
- [Métodos disponibles](#available-methods)
- [Colecciones personalizadas](#custom-collections)

<a name="introduction"></a>
## Introducción

Todos los métodos de Eloquent que devuelven más de un resultado de modelo devolverán instancias de la clase `Illuminate\Database\Eloquent\Collection`, incluidos los resultados recuperados mediante el método `get` o a los que se accede mediante una relación. El objeto de colección de Eloquent extiende la [colección base](/docs/{{version}}/collections) de Laravel, por lo que hereda naturalmente docenas de métodos utilizados para trabajar de forma fluida con el arreglo subyacente de modelos de Eloquent. ¡Asegúrate de revisar la documentación de colecciones de Laravel para aprender todo sobre estos útiles métodos!

Todas las colecciones también sirven como iteradores, lo que permite iterar sobre ellas como si fueran arreglos simples de PHP:

```php
use App\Models\User;

$users = User::where('active', 1)->get();

foreach ($users as $user) {
    echo $user->name;
}
```

Sin embargo, como se mencionó anteriormente, las colecciones son mucho más potentes que los arreglos y exponen una variedad de operaciones de asignación y reducción que pueden encadenarse mediante una interfaz intuitiva. Por ejemplo, podemos eliminar todos los modelos inactivos y luego reunir el nombre de cada usuario restante:

```php
$names = User::all()->reject(function (User $user) {
    return $user->active === false;
})->map(function (User $user) {
    return $user->name;
});
```

<a name="eloquent-collection-conversion"></a>
#### Conversión de la colección de Eloquent

Aunque la mayoría de los métodos de colección de Eloquent devuelven una nueva instancia de una colección de Eloquent, los métodos `collapse`, `flatten`, `flip`, `keys`, `pluck` y `zip` devuelven una instancia de [colección base](/docs/{{version}}/collections). Del mismo modo, si una operación `map` devuelve una colección que no contiene ningún modelo de Eloquent, se convertirá en una instancia de colección base.

<a name="available-methods"></a>
## Métodos disponibles

Todas las colecciones de Eloquent extienden el objeto [colección de Laravel](/docs/{{version}}/collections#available-methods) base; por tanto, heredan todos los potentes métodos proporcionados por la clase de colección base.

Además, la clase `Illuminate\Database\Eloquent\Collection` proporciona un conjunto ampliado de métodos para ayudar a gestionar tus colecciones de modelos. La mayoría de los métodos devuelven instancias de `Illuminate\Database\Eloquent\Collection`; sin embargo, algunos métodos, como `pluck`, devuelven una instancia de `Illuminate\Support\Collection`.

<style>
    .collection-method-list > p {
        columns: 14.4em 1; -moz-columns: 14.4em 1; -webkit-columns: 14.4em 1;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }

    .collection-method code {
        font-size: 14px;
    }

    .collection-method:not(.first-collection-method) {
        margin-top: 50px;
    }
</style>

<div class="collection-method-list" markdown="1">

[append](#method-append)
[contains](#method-contains)
[diff](#method-diff)
[except](#method-except)
[find](#method-find)
[findOrFail](#method-find-or-fail)
[fresh](#method-fresh)
[intersect](#method-intersect)
[load](#method-load)
[loadMissing](#method-loadMissing)
[modelKeys](#method-modelKeys)
[makeVisible](#method-makeVisible)
[makeHidden](#method-makeHidden)
[mergeVisible](#method-mergeVisible)
[mergeHidden](#method-mergeHidden)
[only](#method-only)
[partition](#method-partition)
[setAppends](#method-setAppends)
[setVisible](#method-setVisible)
[setHidden](#method-setHidden)
[toQuery](#method-toquery)
[unique](#method-unique)
[withoutAppends](#method-withoutAppends)

</div>

<a name="method-append"></a>
#### `append($attributes)` {.collection-method .first-collection-method}

El método `append` puede utilizarse para indicar que un atributo debe [añadirse](/docs/{{version}}/eloquent-serialization#appending-values-to-json) para cada modelo de la colección. Este método acepta un arreglo de atributos o un solo atributo:

```php
$users->append('team');

$users->append(['team', 'is_admin']);
```

<a name="method-contains"></a>
#### `contains($key, $operator = null, $value = null)` {.collection-method}

El método `contains` puede utilizarse para determinar si una instancia de modelo dada está contenida en la colección. Este método acepta una clave primaria o una instancia de modelo:

```php
$users->contains(1);

$users->contains(User::find(1));
```

<a name="method-diff"></a>
#### `diff($items)` {.collection-method}

El método `diff` devuelve todos los modelos que no están presentes en la colección dada:

```php
use App\Models\User;

$users = $users->diff(User::whereIn('id', [1, 2, 3])->get());
```

<a name="method-except"></a>
#### `except($keys)` {.collection-method}

El método `except` devuelve todos los modelos que no tienen las claves primarias dadas:

```php
$users = $users->except([1, 2, 3]);
```

<a name="method-find"></a>
#### `find($key)` {.collection-method}

El método `find` devuelve el modelo que tiene una clave primaria coincidente con la clave dada. Si `$key` es una instancia de modelo, `find` intentará devolver un modelo coincidente con la clave primaria. Si `$key` es un arreglo de claves, `find` devolverá todos los modelos que tengan una clave primaria presente en el arreglo dado:

```php
$users = User::all();

$user = $users->find(1);
```

<a name="method-find-or-fail"></a>
#### `findOrFail($key)` {.collection-method}

El método `findOrFail` devuelve el modelo que tiene una clave primaria coincidente con la clave dada o lanza una excepción `Illuminate\Database\Eloquent\ModelNotFoundException` si no se puede encontrar ningún modelo coincidente en la colección:

```php
$users = User::all();

$user = $users->findOrFail(1);
```

<a name="method-fresh"></a>
#### `fresh($with = [])` {.collection-method}

El método `fresh` recupera una instancia nueva de cada modelo de la colección desde la base de datos. Además, cualquier relación especificada se cargará de forma anticipada:

```php
$users = $users->fresh();

$users = $users->fresh('comments');
```

<a name="method-intersect"></a>
#### `intersect($items)` {.collection-method}

El método `intersect` devuelve todos los modelos que también están presentes en la colección dada:

```php
use App\Models\User;

$users = $users->intersect(User::whereIn('id', [1, 2, 3])->get());
```

<a name="method-load"></a>
#### `load($relations)` {.collection-method}

El método `load` carga de forma anticipada las relaciones dadas para todos los modelos de la colección:

```php
$users->load(['comments', 'posts']);

$users->load('comments.author');

$users->load(['comments', 'posts' => fn ($query) => $query->where('active', 1)]);
```

<a name="method-loadMissing"></a>
#### `loadMissing($relations)` {.collection-method}

El método `loadMissing` carga de forma anticipada las relaciones dadas para todos los modelos de la colección si las relaciones no están ya cargadas:

```php
$users->loadMissing(['comments', 'posts']);

$users->loadMissing('comments.author');

$users->loadMissing(['comments', 'posts' => fn ($query) => $query->where('active', 1)]);
```

<a name="method-modelKeys"></a>
#### `modelKeys()` {.collection-method}

El método `modelKeys` devuelve las claves primarias de todos los modelos de la colección:

```php
$users->modelKeys();

// [1, 2, 3, 4, 5]
```

<a name="method-makeVisible"></a>
#### `makeVisible($attributes)` {.collection-method}

El método `makeVisible` [hace visibles los atributos](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json) que normalmente están «ocultos» en cada modelo de la colección:

```php
$users = $users->makeVisible(['address', 'phone_number']);
```

<a name="method-makeHidden"></a>
#### `makeHidden($attributes)` {.collection-method}

El método `makeHidden` [oculta los atributos](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json) que normalmente están «visibles» en cada modelo de la colección:

```php
$users = $users->makeHidden(['address', 'phone_number']);
```

<a name="method-mergeVisible"></a>
#### `mergeVisible($attributes)` {.collection-method}

El método `mergeVisible` [hace visibles atributos adicionales](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json) conservando los atributos visibles existentes:

```php
$users = $users->mergeVisible(['middle_name']);
```

<a name="method-mergeHidden"></a>
#### `mergeHidden($attributes)` {.collection-method}

El método `mergeHidden` [oculta atributos adicionales](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json) conservando los atributos ocultos existentes:

```php
$users = $users->mergeHidden(['last_login_at']);
```

<a name="method-only"></a>
#### `only($keys)` {.collection-method}

El método `only` devuelve todos los modelos que tienen las claves primarias dadas:

```php
$users = $users->only([1, 2, 3]);
```

<a name="method-partition"></a>
#### `partition` {.collection-method}

El método `partition` devuelve una instancia de `Illuminate\Support\Collection` que contiene instancias de colección `Illuminate\Database\Eloquent\Collection`:

```php
$partition = $users->partition(fn ($user) => $user->age > 18);

dump($partition::class);    // Illuminate\Support\Collection
dump($partition[0]::class); // Illuminate\Database\Eloquent\Collection
dump($partition[1]::class); // Illuminate\Database\Eloquent\Collection
```

<a name="method-setAppends"></a>
#### `setAppends($attributes)` {.collection-method}

El método `setAppends` reemplaza temporalmente todos los [atributos añadidos](/docs/{{version}}/eloquent-serialization#appending-values-to-json) de cada modelo de la colección:

```php
$users = $users->setAppends(['is_admin']);
```

<a name="method-setVisible"></a>
#### `setVisible($attributes)` {.collection-method}

El método `setVisible` [reemplaza temporalmente](/docs/{{version}}/eloquent-serialization#temporarily-modifying-attribute-visibility) todos los atributos visibles de cada modelo de la colección:

```php
$users = $users->setVisible(['id', 'name']);
```

<a name="method-setHidden"></a>
#### `setHidden($attributes)` {.collection-method}

El método `setHidden` [reemplaza temporalmente](/docs/{{version}}/eloquent-serialization#temporarily-modifying-attribute-visibility) todos los atributos ocultos de cada modelo de la colección:

```php
$users = $users->setHidden(['email', 'password', 'remember_token']);
```

<a name="method-toquery"></a>
#### `toQuery()` {.collection-method}

El método `toQuery` devuelve una instancia del constructor de consultas de Eloquent que contiene una restricción `whereIn` sobre las claves primarias del modelo de la colección:

```php
use App\Models\User;

$users = User::where('status', 'VIP')->get();

$users->toQuery()->update([
    'status' => 'Administrator',
]);
```

<a name="method-unique"></a>
#### `unique($key = null, $strict = false)` {.collection-method}

El método `unique` devuelve todos los modelos únicos de la colección. Se eliminan todos los modelos que tengan la misma clave primaria que otro modelo de la colección:

```php
$users = $users->unique();
```

<a name="method-withoutAppends"></a>
#### `withoutAppends()` {.collection-method}

El método `withoutAppends` elimina temporalmente todos los [atributos añadidos](/docs/{{version}}/eloquent-serialization#appending-values-to-json) de cada modelo de la colección:

```php
$users = $users->withoutAppends();
```

<a name="custom-collections"></a>
## Colecciones personalizadas

Si deseas utilizar un objeto `Collection` personalizado al interactuar con un modelo dado, puedes agregar el atributo `CollectedBy` a tu modelo:

```php
<?php

namespace App\Models;

use App\Support\UserCollection;
use Illuminate\Database\Eloquent\Attributes\CollectedBy;
use Illuminate\Database\Eloquent\Model;

#[CollectedBy(UserCollection::class)]
class User extends Model
{
    // ...
}
```

Alternativamente, puedes definir un método `newCollection` en tu modelo:

```php
<?php

namespace App\Models;

use App\Support\UserCollection;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Create a new Eloquent Collection instance.
     *
     * @param  array<int, \Illuminate\Database\Eloquent\Model>  $models
     * @return \Illuminate\Database\Eloquent\Collection<int, \Illuminate\Database\Eloquent\Model>
     */
    public function newCollection(array $models = []): Collection
    {
        $collection = new UserCollection($models);

        if (Model::isAutomaticallyEagerLoadingRelationships()) {
            $collection->withRelationshipAutoloading();
        }

        return $collection;
    }
}
```

Una vez que hayas definido un método `newCollection` o agregado el atributo `CollectedBy` a tu modelo, recibirás una instancia de tu colección personalizada cada vez que Eloquent normalmente devolvería una instancia de `Illuminate\Database\Eloquent\Collection`.

Si deseas utilizar una colección personalizada para cada modelo de tu aplicación, debes definir el método `newCollection` en una clase de modelo base que sea extendida por todos los modelos de tu aplicación.
