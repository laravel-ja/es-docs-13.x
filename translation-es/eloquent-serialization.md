# Eloquent: Serialización

- [Introducción](#introduction)
- [Serialización de modelos y colecciones](#serializing-models-and-collections)
    - [Serialización a arreglos](#serializing-to-arrays)
    - [Serialización a JSON](#serializing-to-json)
- [Ocultar atributos del JSON](#hiding-attributes-from-json)
- [Agregar valores al JSON](#appending-values-to-json)
- [Serialización de fechas](#date-serialization)

<a name="introduction"></a>
## Introducción

Al crear API con Laravel, a menudo necesitará convertir sus modelos y relaciones a arreglos o JSON. Eloquent incluye métodos convenientes para hacer estas conversiones, así como para controlar qué atributos se incluyen en la representación serializada de sus modelos.

> [!NOTE]
> Para una forma aún más robusta de manejar la serialización JSON de modelos y colecciones de Eloquent, consulte la documentación sobre [recursos de API de Eloquent](/docs/{{version}}/eloquent-resources).

<a name="serializing-models-and-collections"></a>
## Serialización de modelos y colecciones

<a name="serializing-to-arrays"></a>
### Serialización a arreglos

Para convertir un modelo y sus [relaciones](/docs/{{version}}/eloquent-relationships) cargadas a un arreglo, debe utilizar el método `toArray`. Este método es recursivo, por lo que todos los atributos y todas las relaciones (incluidas las relaciones de las relaciones) se convertirán a arreglos:

```php
use App\Models\User;

$user = User::with('roles')->first();

return $user->toArray();
```

El método `attributesToArray` se puede utilizar para convertir los atributos de un modelo a un arreglo, pero no sus relaciones:

```php
$user = User::first();

return $user->attributesToArray();
```

También puede convertir colecciones completas de modelos a arreglos llamando al método `toArray` en la instancia de la colección:

```php
$users = User::all();

return $users->toArray();
```

<a name="serializing-to-json"></a>
### Serialización a JSON

Para convertir un modelo a JSON, debe utilizar el método `toJson`. Al igual que `toArray`, el método `toJson` es recursivo, por lo que todos los atributos y relaciones se convertirán a JSON. También puede especificar cualquier opción de codificación JSON que sea [compatible con PHP](https://secure.php.net/manual/en/function.json-encode.php):

```php
use App\Models\User;

$user = User::find(1);

return $user->toJson();

return $user->toJson(JSON_PRETTY_PRINT);
```

Alternativamente, puede convertir un modelo o una colección a una cadena de texto, lo que llamará automáticamente al método `toJson` en el modelo o la colección:

```php
return (string) User::find(1);
```

Dado que los modelos y las colecciones se convierten a JSON cuando se convierten a una cadena de texto, puede devolver objetos de Eloquent directamente desde las rutas o los controladores de su aplicación. Laravel serializará automáticamente sus modelos y colecciones de Eloquent a JSON cuando se devuelvan desde rutas o controladores:

```php
Route::get('/users', function () {
    return User::all();
});
```

<a name="relationships"></a>
#### Relaciones

Cuando un modelo de Eloquent se convierte a JSON, sus relaciones cargadas se incluirán automáticamente como atributos en el objeto JSON. Además, aunque los métodos de relación de Eloquent se definen con nombres de método en "camel case", el atributo JSON de una relación estará en "snake case".

<a name="hiding-attributes-from-json"></a>
## Ocultar atributos del JSON

A veces puede que desee limitar los atributos, como las contraseñas, que se incluyen en la representación en arreglo o JSON de su modelo. Para ello, puede utilizar el atributo `Hidden` en su modelo. Los atributos enumerados en el atributo `Hidden` no se incluirán en la representación serializada de su modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Hidden;
use Illuminate\Database\Eloquent\Model;

#[Hidden(['password'])]
class User extends Model
{
    // ...
}
```


> [!NOTE]
> Para ocultar relaciones, agregue el nombre del método de la relación al atributo `Hidden` del modelo de Eloquent.

Alternativamente, puede utilizar el atributo `Visible` para definir una "lista de permitidos" de atributos que deben incluirse en la representación en arreglo y JSON de su modelo. Todos los atributos que no estén presentes en el atributo `Visible` se ocultarán cuando el modelo se convierta a un arreglo o a JSON:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Visible;
use Illuminate\Database\Eloquent\Model;

#[Visible(['first_name', 'last_name'])]
class User extends Model
{
    // ...
}
```

<a name="temporarily-modifying-attribute-visibility"></a>
#### Modificación temporal de la visibilidad de atributos

Si desea hacer visibles en una instancia de modelo dada algunos atributos que normalmente están ocultos, puede utilizar los métodos `makeVisible` o `mergeVisible`. El método `makeVisible` devuelve la instancia del modelo:

```php
return $user->makeVisible('attribute')->toArray();

return $user->mergeVisible(['name', 'email'])->toArray();
```

Asimismo, si desea ocultar algunos atributos que normalmente son visibles, puede utilizar los métodos `makeHidden` o `mergeHidden`:

```php
return $user->makeHidden('attribute')->toArray();

return $user->mergeHidden(['name', 'email'])->toArray();
```

Si desea reemplazar temporalmente todos los atributos visibles u ocultos, puede utilizar los métodos `setVisible` y `setHidden`, respectivamente:

```php
return $user->setVisible(['id', 'name'])->toArray();

return $user->setHidden(['email', 'password', 'remember_token'])->toArray();
```

<a name="appending-values-to-json"></a>
## Agregar valores al JSON

En ocasiones, al convertir modelos a arreglos o JSON, puede que desee agregar atributos que no tengan una columna correspondiente en su base de datos. Para ello, primero defina un [accesor](/docs/{{version}}/eloquent-mutators) para el valor:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Determine if the user is an administrator.
     */
    protected function isAdmin(): Attribute
    {
        return new Attribute(
            get: fn () => 'yes',
        );
    }
}
```

Si desea que el accesor se agregue siempre a las representaciones en arreglo y JSON de su modelo, puede utilizar el atributo `Appends` en su modelo. Tenga en cuenta que los nombres de atributos normalmente se referencian mediante su representación serializada en "snake case", aunque el método PHP del accesor se define en "camel case":

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Attributes\Appends;
use Illuminate\Database\Eloquent\Model;

#[Appends(['is_admin'])]
class User extends Model
{
    // ...
}
```

Una vez que el atributo se haya agregado a la lista `appends`, se incluirá tanto en las representaciones en arreglo como en JSON del modelo. Los atributos en el arreglo `appends` también respetarán los ajustes `visible` y `hidden` configurados en el modelo.

<a name="appending-at-run-time"></a>
#### Agregar en tiempo de ejecución

En tiempo de ejecución, puede indicar a una instancia de modelo que agregue atributos adicionales utilizando los métodos `append` o `mergeAppends`. O bien, puede utilizar el método `setAppends` para reemplazar todo el arreglo de propiedades agregadas de una instancia de modelo dada:

```php
return $user->append('is_admin')->toArray();

return $user->mergeAppends(['is_admin', 'status'])->toArray();

return $user->setAppends(['is_admin'])->toArray();
```

Asimismo, si desea eliminar todas las propiedades agregadas de un modelo, puede utilizar el método `withoutAppends`:

```php
return $user->withoutAppends()->toArray();
```

<a name="date-serialization"></a>
## Serialización de fechas

<a name="customizing-the-default-date-format"></a>
#### Personalización del formato de fecha predeterminado

Puede personalizar el formato de serialización predeterminado reemplazando el método `serializeDate`. Este método no afecta el modo en que se formatean las fechas para almacenarlas en la base de datos:

```php
/**
 * Prepare a date for array / JSON serialization.
 */
protected function serializeDate(DateTimeInterface $date): string
{
    return $date->format('Y-m-d');
}
```

<a name="customizing-the-date-format-per-attribute"></a>
#### Personalizar el formato de fecha por atributo

Puede personalizar el formato de serialización de los atributos de fecha individuales de Eloquent especificando el formato de fecha en las [declaraciones de conversión de tipos](/docs/{{version}}/eloquent-mutators#attribute-casting) del modelo:

```php
protected function casts(): array
{
    return [
        'birthday' => 'date:Y-m-d',
        'joined_at' => 'datetime:Y-m-d H:00',
    ];
}
```
