# Eloquent: Mutadores y conversión de atributos

- [Introducción](#introduction)
- [Accesores y mutadores](#accessors-and-mutators)
    - [Definición de un accesor](#defining-an-accessor)
    - [Definición de un mutador](#defining-a-mutator)
- [Conversión de atributos](#attribute-casting)
    - [Conversión a array y JSON](#array-and-json-casting)
    - [Conversión a vector](#vector-casting)
    - [Conversión a binario](#binary-casting)
    - [Conversión de fechas](#date-casting)
    - [Conversión a Enum](#enum-casting)
    - [Conversión cifrada](#encrypted-casting)
    - [Conversión en tiempo de consulta](#query-time-casting)
- [Casts personalizados](#custom-casts)
    - [Conversión a objetos de valor](#value-object-casting)
    - [Serialización a array / JSON](#array-json-serialization)
    - [Conversión de entrada (inbound)](#inbound-casting)
    - [Parámetros de cast](#cast-parameters)
    - [Comparación de valores de cast](#comparing-cast-values)
    - [Castables](#castables)

<a name="introduction"></a>
## Introducción

Los accesores, los mutadores y la conversión de atributos te permiten transformar los valores de los atributos de Eloquent cuando los recuperas o los estableces en instancias de modelos. Por ejemplo, es posible que quieras usar el [encriptador de Laravel](/docs/{{version}}/encryption) para cifrar un valor mientras se almacena en la base de datos y luego descifrar automáticamente el atributo al acceder a él desde un modelo de Eloquent. O bien, es posible que quieras convertir una cadena JSON almacenada en la base de datos en un array al acceder a ella a través de tu modelo de Eloquent.

<a name="accessors-and-mutators"></a>
## Accesores y mutadores

<a name="defining-an-accessor"></a>
### Definición de un accesor

Un accesor transforma el valor de un atributo de Eloquent cuando se accede a él. Para definirlo, crea un método protegido en tu modelo que represente el atributo al que se accederá. Cuando corresponda, el nombre del método debe coincidir con la representación en «camel case» del atributo subyacente real del modelo o de la columna de la base de datos.

En este ejemplo, definiremos un accesor para el atributo `first_name`. Eloquent llamará automáticamente al accesor al intentar recuperar el valor del atributo `first_name`. Todos los métodos de accesor / mutador de atributos deben declarar un tipo de retorno de `Illuminate\Database\Eloquent\Casts\Attribute`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Get the user's first name.
     */
    protected function firstName(): Attribute
    {
        return Attribute::make(
            get: fn (string $value) => ucfirst($value),
        );
    }
}
```

Todos los métodos de accesor devuelven una instancia de `Attribute` que define cómo se accederá al atributo y, opcionalmente, cómo se mutará. En este ejemplo, solo estamos definiendo cómo se accederá al atributo. Para ello, proporcionamos el argumento `get` al constructor de la clase `Attribute`.

Como puedes ver, el valor original de la columna se pasa al accesor, lo que te permite manipular el valor y devolverlo. Para acceder al valor del accesor, simplemente puedes acceder al atributo `first_name` en una instancia del modelo:

```php
use App\Models\User;

$user = User::find(1);

$firstName = $user->first_name;
```

> [!NOTE]
> Si deseas que estos valores calculados se agreguen a las representaciones en array / JSON de tu modelo, [deberás agregarlos](/docs/{{version}}/eloquent-serialization#appending-values-to-json).

<a name="building-value-objects-from-multiple-attributes"></a>
#### Creación de objetos de valor a partir de múltiples atributos

A veces, tu accesor puede necesitar transformar múltiples atributos del modelo en un único "objeto de valor". Para ello, tu closure `get` puede aceptar un segundo argumento `$attributes`, que se suministrará automáticamente a la closure y contendrá un array con todos los atributos actuales del modelo:

```php
use App\Support\Address;
use Illuminate\Database\Eloquent\Casts\Attribute;

/**
 * Interactuar con la dirección del usuario
 */
protected function address(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) => new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two'],
        ),
    );
}
```

<a name="accessor-caching"></a>
#### Caché de accesores

Al devolver objetos de valor desde los accesores, cualquier cambio realizado en el objeto de valor se sincronizará automáticamente con el modelo antes de que este se guarde. Esto es posible porque Eloquent conserva las instancias devueltas por los accesores, de modo que puede devolver la misma instancia cada vez que se invoca el accesor:

```php
use App\Models\User;

$user = User::find(1);

$user->address->lineOne = 'Updated Address Line 1 Value';
$user->address->lineTwo = 'Updated Address Line 2 Value';

$user->save();
```

Sin embargo, a veces es posible que quieras habilitar la caché para valores primitivos como cadenas y booleanos, especialmente si requieren un cálculo intensivo. Para lograrlo, puedes invocar el método `shouldCache` al definir tu accesor:

```php
protected function hash(): Attribute
{
    return Attribute::make(
        get: fn (string $value) => bcrypt(gzuncompress($value)),
    )->shouldCache();
}
```

Si deseas deshabilitar el comportamiento de caché de objetos de los atributos, puedes invocar el método `withoutObjectCaching` al definir el atributo:

```php
/**
 * Interactuar con la dirección del usuario
 */
protected function address(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) => new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two'],
        ),
    )->withoutObjectCaching();
}
```

<a name="defining-a-mutator"></a>
### Definición de un mutador

Un mutador transforma el valor de un atributo de Eloquent cuando se establece. Para definir un mutador, puedes proporcionar el argumento `set` al definir tu atributo. Definamos un mutador para el atributo `first_name`. Este mutador se llamará automáticamente cuando intentemos establecer el valor del atributo `first_name` en el modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\Attribute;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Interact with the user's first name.
     */
    protected function firstName(): Attribute
    {
        return Attribute::make(
            get: fn (string $value) => ucfirst($value),
            set: fn (string $value) => strtolower($value),
        );
    }
}
```

La closure del mutador recibirá el valor que se está estableciendo en el atributo, lo que te permite manipular el valor y devolver el valor manipulado. Para usar tu mutador, solo necesitas establecer el atributo `first_name` en un modelo de Eloquent:

```php
use App\Models\User;

$user = User::find(1);

$user->first_name = 'Sally';
```

En este ejemplo, el callback `set` se llamará con el valor `Sally`. Luego, el mutador aplicará la función `strtolower` al nombre y establecerá su valor resultante en el array interno `$attributes` del modelo.

<a name="mutating-multiple-attributes"></a>
#### Mutación de múltiples atributos

A veces, tu mutador puede necesitar establecer múltiples atributos en el modelo subyacente. Para ello, puedes devolver un array desde la closure `set`. Cada clave del array debe corresponderse con un atributo subyacente / columna de la base de datos asociada al modelo:

```php
use App\Support\Address;
use Illuminate\Database\Eloquent\Casts\Attribute;

/**
 * Interactuar con la dirección del usuario
 */
protected function address(): Attribute
{
    return Attribute::make(
        get: fn (mixed $value, array $attributes) => new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two'],
        ),
        set: fn (Address $value) => [
            'address_line_one' => $value->lineOne,
            'address_line_two' => $value->lineTwo,
        ],
    );
}
```

<a name="attribute-casting"></a>
## Conversión de atributos

La conversión de atributos proporciona una funcionalidad similar a los accesores y mutadores sin requerir que definas ningún método adicional en tu modelo. En su lugar, el método `casts` de tu modelo ofrece una forma conveniente de convertir atributos a tipos de datos comunes.

El método `casts` debe devolver un arreglo en el que la clave es el nombre del atributo que se convierte y el valor es el tipo al que deseas convertir la columna. Los tipos de conversión compatibles son:

<div class="content-list" markdown="1">

- `array`
- `AsFluent::class`
- `AsStringable::class`
- `AsUri::class`
- `AsVector::class`
- `boolean`
- `collection`
- `date`
- `datetime`
- `immutable_date`
- `immutable_datetime`
- <code>decimal:&lt;precision&gt;</code>
- `double`
- `encrypted`
- `encrypted:array`
- `encrypted:collection`
- `encrypted:object`
- `float`
- `hashed`
- `integer`
- `object`
- `real`
- `string`
- `timestamp`

</div>

Para demostrar la conversión de atributos, convirtamos el atributo `is_admin`, que se almacena en nuestra base de datos como un entero (`0` o `1`), a un valor booleano:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Obtener los atributos que deben convertirse
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'is_admin' => 'boolean',
        ];
    }
}
```

Después de definir el cast, el atributo `is_admin` siempre se convertirá a un booleano cuando accedas a él, incluso si el valor subyacente se almacena en la base de datos como un entero:

```php
$user = App\Models\User::find(1);

if ($user->is_admin) {
    // ...
}
```

Si necesitas agregar un cast nuevo y temporal en tiempo de ejecución, puedes usar el método `mergeCasts`. Estas definiciones de cast se agregarán a los casts ya definidos en el modelo:

```php
$user->mergeCasts([
    'is_admin' => 'integer',
    'options' => 'object',
]);
```

> [!WARNING]
> Los atributos que son `null` no se convertirán. Además, nunca debes definir un cast (o un atributo) que tenga el mismo nombre que una relación ni asignar un cast a la clave primaria del modelo.

<a name="stringable-casting"></a>
#### Conversión a Stringable

Puedes usar la clase de cast `Illuminate\Database\Eloquent\Casts\AsStringable` para convertir un atributo del modelo a un [objeto fluent Illuminate\Support\Stringable](/docs/{{version}}/strings#fluent-strings-method-list):

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Casts\AsStringable;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Obtener los atributos que deben convertirse
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'directory' => AsStringable::class,
        ];
    }
}
```

<a name="array-and-json-casting"></a>
### Conversión a array y JSON

El cast `array` es especialmente útil al trabajar con columnas almacenadas como JSON serializado. Por ejemplo, si tu base de datos tiene un campo de tipo `JSON` o `TEXT` que contiene JSON serializado, agregar el cast `array` a ese atributo deserializará automáticamente el atributo a un array PHP cuando accedas a él desde tu modelo de Eloquent:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Obtener los atributos que deben convertirse
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'options' => 'array',
        ];
    }
}
```

Una vez definido el cast, puedes acceder al atributo `options` y este se deserializará automáticamente desde JSON a un array PHP. Cuando establezcas el valor del atributo `options`, el arreglo proporcionado se serializará automáticamente de nuevo a JSON para su almacenamiento:

```php
use App\Models\User;

$user = User::find(1);

$options = $user->options;

$options['key'] = 'value';

$user->options = $options;

$user->save();
```

Para actualizar un solo campo de un atributo JSON con una sintaxis más concisa, puedes [hacer que el atributo sea asignable en masa](/docs/{{version}}/eloquent#mass-assignment-json-columns) y usar el operador `->` al llamar al método `update`:

```php
$user = User::find(1);

$user->update(['options->key' => 'value']);
```

<a name="json-and-unicode"></a>
#### JSON y Unicode

Si deseas almacenar un atributo de array como JSON con caracteres Unicode sin escapar, puedes usar el cast `json:unicode`:

```php
/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => 'json:unicode',
    ];
}
```

<a name="array-object-and-collection-casting"></a>
#### Conversión a ArrayObject y Collection

Aunque el cast `array` estándar es suficiente para muchas aplicaciones, tiene algunas desventajas. Como el cast `array` devuelve un tipo primitivo, no es posible mutar directamente un desplazamiento (offset) del array. Por ejemplo, el siguiente código provocará un error de PHP:

```php
$user = User::find(1);

$user->options['key'] = $value;
```

Para solucionarlo, Laravel ofrece un cast `AsArrayObject` que convierte tu atributo JSON en una clase [ArrayObject](https://www.php.net/manual/en/class.arrayobject.php). Esta funcionalidad se implementa mediante el mecanismo de [cast personalizado](#custom-casts) de Laravel, que permite a Laravel almacenar en caché de forma inteligente y transformar el objeto mutado de modo que los desplazamientos individuales puedan modificarse sin provocar un error de PHP. Para usar el cast `AsArrayObject`, simplemente asígnalo a un atributo:

```php
use Illuminate\Database\Eloquent\Casts\AsArrayObject;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsArrayObject::class,
    ];
}
```

De manera similar, Laravel ofrece un cast `AsCollection` que convierte tu atributo JSON en una instancia de [Collection](/docs/{{version}}/collections) de Laravel:

```php
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::class,
    ];
}
```

Por defecto, asignar `null` a un atributo convertido con `AsArrayObject` o `AsCollection` almacenará el valor JSON `null` en la base de datos. Si deseas que los valores `null` se almacenen como valores SQL `NULL` nativos, puedes invocar el método `nullable` al definir el cast:

```php
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::nullable(),
    ];
}
```

El método `nullable` también puede combinarse con una clase de colección personalizada:

```php
'options' => AsCollection::nullable(OptionCollection::class),
```

El cast `AsArrayObject` también proporciona un método `nullable` con el mismo comportamiento.

Si deseas que el cast `AsCollection` instancie una clase de colección personalizada en lugar de la clase de colección base de Laravel, puedes proporcionar el nombre de la clase de colección como argumento del cast:

```php
use App\Collections\OptionCollection;
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Obtener los atributos que deben convertirse
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::using(OptionCollection::class),
    ];
}
```

El método `of` puede usarse para indicar que los elementos de la colección deben mapearse a una determinada clase mediante el [método mapInto](/docs/{{version}}/collections#method-mapinto) de la colección:

```php
use App\ValueObjects\Option;
use Illuminate\Database\Eloquent\Casts\AsCollection;

/**
 * Obtener los atributos que deben convertirse
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'options' => AsCollection::of(Option::class)
    ];
}
```

Al mapear colecciones a objetos, el objeto debe implementar las interfaces `Illuminate\Contracts\Support\Arrayable` y `JsonSerializable` para definir cómo se serializarán sus instancias en la base de datos como JSON:

```php
<?php

namespace App\ValueObjects;

use Illuminate\Contracts\Support\Arrayable;
use JsonSerializable;

class Option implements Arrayable, JsonSerializable
{
    public string $name;
    public mixed $value;
    public bool $isLocked;

    /**
     * Crear una nueva instancia de Option
     */
    public function __construct(array $data)
    {
        $this->name = $data['name'];
        $this->value = $data['value'];
        $this->isLocked = $data['is_locked'];
    }

    /**
     * Obtener la instancia como un array
     *
     * @return array{name: string, data: string, is_locked: bool}
     */
    public function toArray(): array
    {
        return [
            'name' => $this->name,
            'value' => $this->value,
            'is_locked' => $this->isLocked,
        ];
    }

    /**
     * Especificar los datos que deben serializarse a JSON
     *
     * @return array{name: string, data: string, is_locked: bool}
     */
    public function jsonSerialize(): array
    {
        return $this->toArray();
    }
}
```

<a name="vector-casting"></a>
### Conversión a vector

Puedes usar la clase de cast `Illuminate\Database\Eloquent\Casts\AsVector` para convertir una columna vectorial de la base de datos a un array PHP y viceversa:

```php
use Illuminate\Database\Eloquent\Casts\AsVector;

/**
 * Obtener los atributos que deben convertirse
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'embedding' => AsVector::class,
    ];
}
```

Al establecer el atributo, el cast acepta un array PHP o una instancia de `Arrayable`, como una colección de Laravel. Al recuperar el atributo, el cast devuelve un array de números de punto flotante.

<a name="binary-casting"></a>
### Conversión a binario

Si tu modelo de Eloquent tiene una columna `uuid` o `ulid` de [tipo binario](/docs/{{version}}/migrations#column-method-binary) además de la columna ID autoincremental de tu modelo, puedes usar el cast `AsBinary` para convertir automáticamente el valor a su representación binaria y viceversa:

```php
use Illuminate\Database\Eloquent\Casts\AsBinary;

/**
 * Obtener los atributos que deben convertirse
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'uuid' => AsBinary::uuid(),
        'ulid' => AsBinary::ulid(),
    ];
}
```

Una vez definido el cast en el modelo, puedes establecer el valor del atributo UUID / ULID en una instancia de objeto o en una cadena. Eloquent convertirá automáticamente el valor a su representación binaria. Al recuperar el valor del atributo, siempre recibirás una cadena de texto simple:

```php
use Illuminate\Support\Str;

$user->uuid = Str::uuid();

return $user->uuid;

// "6e8cdeed-2f32-40bd-b109-1e4405be2140"
```

<a name="date-casting"></a>
### Conversión de fechas

Por defecto, Eloquent convertirá las columnas `created_at` y `updated_at` en instancias de [Carbon](https://github.com/briannesbitt/Carbon), que extiende la clase `DateTime` de PHP y proporciona una variedad de métodos útiles. Puedes convertir atributos de fecha adicionales definiendo casts de fecha adicionales dentro del método `casts` de tu modelo. Por lo general, las fechas deben convertirse usando los tipos de cast `datetime` o `immutable_datetime`.

Al definir un cast `date` o `datetime`, también puedes especificar el formato de la fecha. Este formato se usará cuando el [modelo se serialice a un array o JSON](/docs/{{version}}/eloquent-serialization):

```php
/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'created_at' => 'datetime:Y-m-d',
    ];
}
```

Cuando se aplica un cast de fecha a una columna, puedes establecer el valor del atributo correspondiente del modelo como una marca de tiempo UNIX, una cadena de fecha (`Y-m-d`), una cadena de fecha y hora o una instancia de `DateTime` / `Carbon`. El valor se convertirá correctamente y se almacenará en tu base de datos.

Puedes personalizar el formato de serialización predeterminado para todas las fechas de tu modelo definiendo un método `serializeDate` en tu modelo. Este método no afecta cómo se formatean tus fechas para almacenarlas en la base de datos:

```php
/**
 * Preparar una fecha para la serialización a array / JSON
 */
protected function serializeDate(DateTimeInterface $date): string
{
    return $date->format('Y-m-d');
}
```

Para especificar el formato que debe usarse al almacenar realmente las fechas de un modelo en tu base de datos, debes usar el argumento `dateFormat` en el atributo `Table` de tu modelo:

```php
use Illuminate\Database\Eloquent\Attributes\Table;

#[Table(dateFormat: 'U')]
class Flight extends Model
{
    // ...
}
```

<a name="date-casting-and-timezones"></a>
#### Conversión de fechas, serialización y zonas horarias

Por defecto, los casts `date` y `datetime` serializarán las fechas a una cadena de fecha UTC ISO-8601 (`YYYY-MM-DDTHH:MM:SS.uuuuuuZ`), independientemente de la zona horaria especificada en la opción de configuración `timezone` de tu aplicación. Se recomienda encarecidamente usar siempre este formato de serialización, así como almacenar las fechas de tu aplicación en la zona horaria UTC, manteniendo la opción de configuración `timezone` de tu aplicación en su valor predeterminado `UTC`. Usar de forma consistente la zona horaria UTC en toda tu aplicación proporcionará el máximo nivel de interoperabilidad con otras bibliotecas de manipulación de fechas escritas en PHP y JavaScript.

Si se aplica un formato personalizado al cast `date` o `datetime`, como `datetime:Y-m-d H:i:s`, la zona horaria interna de la instancia de Carbon se usará durante la serialización de la fecha. Por lo general, esta será la zona horaria especificada en la opción de configuración `timezone` de tu aplicación. Sin embargo, ten en cuenta que las columnas `timestamp` como `created_at` y `updated_at` están exentas de este comportamiento y siempre se formatean en UTC, independientemente del ajuste de zona horaria de la aplicación.

<a name="enum-casting"></a>
### Conversión a Enum

Eloquent también te permite convertir los valores de tus atributos a [Enums](https://www.php.net/manual/en/language.enumerations.backed.php) de PHP. Para lograrlo, puedes especificar el atributo y la enumeración que deseas convertir en el método `casts` de tu modelo:

```php
use App\Enums\ServerStatus;

/**
 * Get the attributes that should be cast.
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'status' => ServerStatus::class,
    ];
}
```

Una vez que hayas definido el cast en tu modelo, el atributo especificado se convertirá automáticamente a una enumeración y viceversa cuando interactúes con el atributo:

```php
if ($server->status == ServerStatus::Provisioned) {
    $server->status = ServerStatus::Ready;

    $server->save();
}
```

<a name="casting-arrays-of-enums"></a>
#### Conversión de arreglos de enums

A veces, es posible que necesites que tu modelo almacene un array de valores de enumeración dentro de una sola columna. Para lograrlo, puedes utilizar los casts `AsEnumArrayObject` o `AsEnumCollection` proporcionados por Laravel:

```php
use App\Enums\ServerStatus;
use Illuminate\Database\Eloquent\Casts\AsEnumCollection;

/**
 * Obtener los atributos que deben convertirse
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'statuses' => AsEnumCollection::of(ServerStatus::class),
    ];
}
```

<a name="encrypted-casting"></a>
### Conversión cifrada

El cast `encrypted` cifrará el valor de un atributo del modelo usando las funciones de [cifrado](/docs/{{version}}/encryption) integradas de Laravel. Además, los casts `encrypted:array`, `encrypted:collection`, `encrypted:object`, `AsEncryptedArrayObject` y `AsEncryptedCollection` funcionan como sus equivalentes sin cifrar; sin embargo, como cabría esperar, el valor subyacente se cifra cuando se almacena en tu base de datos.

Como la longitud final del texto cifrado no es predecible y es mayor que su equivalente en texto plano, asegúrate de que la columna asociada de la base de datos sea de tipo `TEXT` o mayor. Además, como los valores están cifrados en la base de datos, no podrás consultar ni buscar valores de atributos cifrados.

<a name="key-rotation"></a>
#### Rotación de claves

Como probablemente sepas, Laravel cifra las cadenas usando el valor de configuración `key` especificado en el archivo de configuración `app` de tu aplicación. Por lo general, este valor corresponde al de la variable de entorno `APP_KEY`. Si necesitas rotar la clave de cifrado de tu aplicación, puedes [hacerlo sin interrupciones](/docs/{{version}}/encryption#gracefully-rotating-encryption-keys).

<a name="query-time-casting"></a>
### Conversión en tiempo de consulta

A veces, es posible que necesites aplicar casts mientras ejecutas una consulta, como cuando seleccionas un valor sin procesar de una tabla. Por ejemplo, considera la siguiente consulta:

```php
use App\Models\Post;
use App\Models\User;

$users = User::select([
    'users.*',
    'last_posted_at' => Post::selectRaw('MAX(created_at)')
        ->whereColumn('user_id', 'users.id')
])->get();
```

El atributo `last_posted_at` en los resultados de esta consulta será una simple cadena. Sería maravilloso si pudiéramos aplicar un cast `datetime` a este atributo al ejecutar la consulta. Afortunadamente, podemos lograrlo usando el método `withCasts`:

```php
$users = User::select([
    'users.*',
    'last_posted_at' => Post::selectRaw('MAX(created_at)')
        ->whereColumn('user_id', 'users.id')
])->withCasts([
    'last_posted_at' => 'datetime'
])->get();
```

<a name="custom-casts"></a>
## Casts personalizados

Laravel incluye una variedad de tipos de cast integrados y útiles; sin embargo, ocasionalmente puedes necesitar definir tus propios tipos de cast. Para crear un cast, ejecuta el comando Artisan `make:cast`. La nueva clase de cast se ubicará en tu directorio `app/Casts`:

```shell
php artisan make:cast AsJson
```

Todos los casts personalizados implementan la interfaz `CastsAttributes`. Las clases que implementan esta interfaz deben definir un método `get` y un método `set`. El método `get` es responsable de transformar un valor sin procesar de la base de datos en un valor de cast, mientras que el método `set` debe transformar un valor de cast en un valor sin procesar que pueda almacenarse en la base de datos. Como ejemplo, volveremos a implementar el tipo de cast `json` integrado como un tipo de cast personalizado:

```php
<?php

namespace App\Casts;

use Illuminate\Contracts\Database\Eloquent\CastsAttributes;
use Illuminate\Database\Eloquent\Model;

class AsJson implements CastsAttributes
{
    /**
     * Convertir el valor dado
     *
     * @param  array<string, mixed>  $attributes
     * @return array<string, mixed>
     */
    public function get(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): array {
        return json_decode($value, true);
    }

    /**
     * Preparar el valor dado para el almacenamiento
     *
     * @param  array<string, mixed>  $attributes
     */
    public function set(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): string {
        return json_encode($value);
    }
}
```

Una vez que hayas definido un tipo de cast personalizado, puedes adjuntarlo a un atributo del modelo usando su nombre de clase:

```php
<?php

namespace App\Models;

use App\Casts\AsJson;
use Illuminate\Database\Eloquent\Model;

class User extends Model
{
    /**
     * Obtener los atributos que deben convertirse
     *
     * @return array<string, string>
     */
    protected function casts(): array
    {
        return [
            'options' => AsJson::class,
        ];
    }
}
```

<a name="value-object-casting"></a>
### Conversión a objetos de valor

No estás limitado a convertir valores a tipos primitivos. También puedes convertir valores a objetos. Definir casts personalizados que convierten valores a objetos es muy similar a convertir a tipos primitivos; sin embargo, si tu objeto de valor abarca más de una columna de la base de datos, el método `set` debe devolver un array de pares clave/valor que se usarán para establecer valores sin procesar y almacenables en el modelo. Si tu objeto de valor solo afecta una sola columna, simplemente debes devolver el valor almacenable.

Como ejemplo, definiremos una clase de cast personalizada que convierte múltiples valores del modelo en un único objeto de valor `Address`. Supondremos que el objeto de valor `Address` tiene dos propiedades públicas: `lineOne` y `lineTwo`:

```php
<?php

namespace App\Casts;

use App\ValueObjects\Address;
use Illuminate\Contracts\Database\Eloquent\CastsAttributes;
use Illuminate\Database\Eloquent\Model;
use InvalidArgumentException;

class AsAddress implements CastsAttributes
{
    /**
     * Convertir el valor dado
     *
     * @param  array<string, mixed>  $attributes
     */
    public function get(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): Address {
        return new Address(
            $attributes['address_line_one'],
            $attributes['address_line_two']
        );
    }

    /**
     * Preparar el valor dado para el almacenamiento
     *
     * @param  array<string, mixed>  $attributes
     * @return array<string, string>
     */
    public function set(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): array {
        if (! $value instanceof Address) {
            throw new InvalidArgumentException('The given value is not an Address instance.');
        }

        return [
            'address_line_one' => $value->lineOne,
            'address_line_two' => $value->lineTwo,
        ];
    }
}
```

Cuando se convierten a objetos de valor, cualquier cambio realizado en el objeto de valor se sincronizará automáticamente con el modelo antes de que este se guarde:

```php
use App\Models\User;

$user = User::find(1);

$user->address->lineOne = 'Updated Address Value';

$user->save();
```

> [!NOTE]
> Si planeas serializar tus modelos de Eloquent que contienen objetos de valor a JSON o arrays, debes implementar las interfaces `Illuminate\Contracts\Support\Arrayable` y `JsonSerializable` en el objeto de valor.

<a name="value-object-caching"></a>
#### Caché de objetos de valor

Cuando se resuelven atributos convertidos a objetos de valor, Eloquent los almacena en caché. Por lo tanto, se devolverá la misma instancia de objeto si se vuelve a acceder al atributo.

Si deseas deshabilitar el comportamiento de caché de objetos de las clases de cast personalizadas, puedes declarar una propiedad pública `withoutObjectCaching` en tu clase de cast personalizada:

```php
class AsAddress implements CastsAttributes
{
    public bool $withoutObjectCaching = true;

    // ...
}
```

<a name="array-json-serialization"></a>
### Serialización a array / JSON

Cuando un modelo de Eloquent se convierte a un array o JSON usando los métodos `toArray` y `toJson`, tus objetos de valor de cast personalizado normalmente también se serializarán siempre que implementen las interfaces `Illuminate\Contracts\Support\Arrayable` y `JsonSerializable`. Sin embargo, cuando usas objetos de valor proporcionados por bibliotecas de terceros, es posible que no tengas la posibilidad de agregar estas interfaces al objeto.

Por lo tanto, puedes especificar que tu clase de cast personalizada será responsable de serializar el objeto de valor. Para ello, tu clase de cast personalizada debe implementar la interfaz `Illuminate\Contracts\Database\Eloquent\SerializesCastableAttributes`. Esta interfaz establece que tu clase debe contener un método `serialize` que debe devolver la forma serializada de tu objeto de valor:

```php
/**
 * Get the serialized representation of the value.
 *
 * @param  array<string, mixed>  $attributes
 */
public function serialize(
    Model $model,
    string $key,
    mixed $value,
    array $attributes,
): string {
    return (string) $value;
}
```

<a name="inbound-casting"></a>
### Conversión de entrada (inbound)

Ocasionalmente, es posible que necesites escribir una clase de cast personalizada que solo transforme los valores que se están estableciendo en el modelo y que no realice ninguna operación cuando los atributos se recuperan del modelo.

Los casts personalizados solo de entrada deben implementar la interfaz `CastsInboundAttributes`, que solo requiere definir un método `set`. El comando Artisan `make:cast` puede invocarse con la opción `--inbound` para generar una clase de cast solo de entrada:

```shell
php artisan make:cast AsHash --inbound
```

Un ejemplo clásico de cast solo de entrada es un cast de "hashing". Por ejemplo, podemos definir un cast que aplica hash a los valores de entrada mediante un algoritmo determinado:

```php
<?php

namespace App\Casts;

use Illuminate\Contracts\Database\Eloquent\CastsInboundAttributes;
use Illuminate\Database\Eloquent\Model;

class AsHash implements CastsInboundAttributes
{
    /**
     * Crear una nueva instancia de la clase de cast
     */
    public function __construct(
        protected string|null $algorithm = null,
    ) {}

    /**
     * Preparar el valor dado para el almacenamiento
     *
     * @param  array<string, mixed>  $attributes
     */
    public function set(
        Model $model,
        string $key,
        mixed $value,
        array $attributes,
    ): string {
        return is_null($this->algorithm)
            ? bcrypt($value)
            : hash($this->algorithm, $value);
    }
}
```

<a name="cast-parameters"></a>
### Parámetros de cast

Al adjuntar un cast personalizado a un modelo, los parámetros de cast pueden especificarse separándolos del nombre de la clase usando un carácter `:` y delimitando con comas los múltiples parámetros. Los parámetros se pasarán al constructor de la clase de cast:

```php
/**
 * Obtener los atributos que deben convertirse
 *
 * @return array<string, string>
 */
protected function casts(): array
{
    return [
        'secret' => AsHash::class.':sha256',
    ];
}
```

<a name="comparing-cast-values"></a>
### Comparación de valores de cast

Si deseas definir cómo deben compararse dos valores de cast dados para determinar si han cambiado, tu clase de cast personalizada puede implementar la interfaz `Illuminate\Contracts\Database\Eloquent\ComparesCastableAttributes`. Esto te permite tener un control detallado sobre qué valores considera Eloquent que han cambiado y, por lo tanto, qué guarda en la base de datos cuando se actualiza un modelo.

Esta interfaz establece que tu clase debe contener un método `compare` que debe devolver `true` si los valores dados se consideran iguales:

```php
/**
 * Determine if the given values are equal.
 *
 * @param  \Illuminate\Database\Eloquent\Model  $model
 * @param  string  $key
 * @param  mixed  $firstValue
 * @param  mixed  $secondValue
 * @return bool
 */
public function compare(
    Model $model,
    string $key,
    mixed $firstValue,
    mixed $secondValue
): bool {
    return $firstValue === $secondValue;
}
```

<a name="castables"></a>
### Castables

Es posible que quieras permitir que los objetos de valor de tu aplicación definan sus propias clases de cast personalizadas. En lugar de adjuntar la clase de cast personalizada a tu modelo, también puedes adjuntar una clase de objeto de valor que implemente la interfaz `Illuminate\Contracts\Database\Eloquent\Castable`:

```php
use App\ValueObjects\Address;

protected function casts(): array
{
    return [
        'address' => Address::class,
    ];
}
```

Los objetos que implementan la interfaz `Castable` deben definir un método `castUsing` que devuelva el nombre de la clase de cast personalizada responsable de convertir a la clase `Castable` y desde ella:

```php
<?php

namespace App\ValueObjects;

use Illuminate\Contracts\Database\Eloquent\Castable;
use App\Casts\AsAddress;

class Address implements Castable
{
    /**
     * Get the name of the caster class to use when casting from / to this cast target.
     *
     * @param  array<string, mixed>  $arguments
     */
    public static function castUsing(array $arguments): string
    {
        return AsAddress::class;
    }
}
```

Cuando uses clases `Castable`, también puedes proporcionar argumentos en la definición del método `casts`. Los argumentos se pasarán al método `castUsing`:

```php
use App\ValueObjects\Address;

protected function casts(): array
{
    return [
        'address' => Address::class.':argument',
    ];
}
```

<a name="anonymous-cast-classes"></a>
#### Castables y clases de cast anónimas

Al combinar los "castables" con las [clases anónimas](https://www.php.net/manual/en/language.oop5.anonymous.php) de PHP, puedes definir un objeto de valor y su lógica de conversión como un único objeto castable. Para lograrlo, devuelve una clase anónima desde el método `castUsing` de tu objeto de valor. La clase anónima debe implementar la interfaz `CastsAttributes`:

```php
<?php

namespace App\ValueObjects;

use Illuminate\Contracts\Database\Eloquent\Castable;
use Illuminate\Contracts\Database\Eloquent\CastsAttributes;

class Address implements Castable
{
    // ...

    /**
     * Get the caster class to use when casting from / to this cast target.
     *
     * @param  array<string, mixed>  $arguments
     */
    public static function castUsing(array $arguments): CastsAttributes
    {
        return new class implements CastsAttributes
        {
            public function get(
                Model $model,
                string $key,
                mixed $value,
                array $attributes,
            ): Address {
                return new Address(
                    $attributes['address_line_one'],
                    $attributes['address_line_two']
                );
            }

            public function set(
                Model $model,
                string $key,
                mixed $value,
                array $attributes,
            ): array {
                return [
                    'address_line_one' => $value->lineOne,
                    'address_line_two' => $value->lineTwo,
                ];
            }
        };
    }
}
```
