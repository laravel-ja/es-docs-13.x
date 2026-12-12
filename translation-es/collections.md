# Colecciones

- [Introducción](#introduction)
    - [Creación de colecciones](#creating-collections)
    - [Ampliación de colecciones](#extending-collections)
- [Métodos disponibles](#available-methods)
- [Mensajes de orden superior](#higher-order-messages)
- [Colecciones perezosas](#lazy-collections)
    - [Introducción](#lazy-collection-introduction)
    - [Creación de colecciones perezosas](#creating-lazy-collections)
    - [El contrato Enumerable](#the-enumerable-contract)
    - [Métodos de colecciones perezosas](#lazy-collection-methods)

<a name="introduction"></a>
## Introducción

La clase `Illuminate\Support\Collection` proporciona un envoltorio fluido y práctico para trabajar con arreglos de datos. Por ejemplo, observa el siguiente código. Usaremos el helper `collect` para crear una nueva instancia de colección a partir del arreglo, ejecutar la función `strtoupper` en cada elemento y luego eliminar todos los elementos vacíos:

```php
$collection = collect(['Taylor', 'Abigail', null])->map(function (?string $name) {
    return strtoupper($name);
})->reject(function (string $name) {
    return empty($name);
});
```

Como puedes ver, la clase `Collection` te permite encadenar sus métodos para realizar la asignación y la reducción fluidas del arreglo subyacente. En general, las colecciones son inmutables, es decir, cada método de `Collection` devuelve una instancia de `Collection` completamente nueva.

<a name="creating-collections"></a>
### Creación de colecciones

Como se mencionó anteriormente, el helper `collect` devuelve una nueva instancia de `Illuminate\Support\Collection` para el arreglo dado. Por lo tanto, crear una colección es tan sencillo como:

```php
$collection = collect([1, 2, 3]);
```

También puedes crear una colección usando los métodos [make](#method-make) y [fromJson](#method-fromjson).

> [!NOTE]
> Los resultados de las consultas de [Eloquent](/docs/{{version}}/eloquent) siempre se devuelven como instancias de `Collection`.

<a name="extending-collections"></a>
### Ampliación de colecciones

Las colecciones son «macroable», lo que te permite agregar métodos adicionales a la clase `Collection` en tiempo de ejecución. El método `macro` de la clase `Illuminate\Support\Collection` acepta un closure que se ejecutará cuando se llame a tu macro. El closure de la macro puede acceder a los demás métodos de la colección a través de `$this`, como si fuera un método real de la clase de colección. Por ejemplo, el siguiente código agrega un método `toUpper` a la clase `Collection`:

```php
use Illuminate\Support\Collection;
use Illuminate\Support\Str;

Collection::macro('toUpper', function () {
    return $this->map(function (string $value) {
        return Str::upper($value);
    });
});

$collection = collect(['first', 'second']);

$upper = $collection->toUpper();

// ['FIRST', 'SECOND']
```

Por lo general, debes declarar las macros de colección en el método `boot` de un [service provider](/docs/{{version}}/providers).

<a name="macro-arguments"></a>
#### Argumentos de macro

Si es necesario, puedes definir macros que acepten argumentos adicionales:

```php
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\Lang;

Collection::macro('toLocale', function (string $locale) {
    return $this->map(function (string $value) use ($locale) {
        return Lang::get($value, [], $locale);
    });
});

$collection = collect(['first', 'second']);

$translated = $collection->toLocale('es');

// ['primero', 'segundo'];
```

<a name="available-methods"></a>
## Métodos disponibles

En la mayoría de la documentación restante sobre colecciones, discutiremos cada método disponible en la clase `Collection`. Recuerda que todos estos métodos se pueden encadenar para manipular fluidamente el arreglo subyacente. Además, casi todos los métodos devuelven una nueva instancia de `Collection`, lo que te permite conservar la copia original de la colección cuando sea necesario:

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

[after](#method-after)
[all](#method-all)
[average](#method-average)
[avg](#method-avg)
[before](#method-before)
[chunk](#method-chunk)
[chunkBy](#method-chunkby)
[chunkWhile](#method-chunkwhile)
[collapse](#method-collapse)
[collapseWithKeys](#method-collapsewithkeys)
[collect](#method-collect)
[combine](#method-combine)
[concat](#method-concat)
[contains](#method-contains)
[containsStrict](#method-containsstrict)
[count](#method-count)
[countBy](#method-countBy)
[crossJoin](#method-crossjoin)
[dd](#method-dd)
[diff](#method-diff)
[diffAssoc](#method-diffassoc)
[diffAssocUsing](#method-diffassocusing)
[diffKeys](#method-diffkeys)
[doesntContain](#method-doesntcontain)
[doesntContainStrict](#method-doesntcontainstrict)
[dot](#method-dot)
[dump](#method-dump)
[duplicates](#method-duplicates)
[duplicatesStrict](#method-duplicatesstrict)
[each](#method-each)
[eachSpread](#method-eachspread)
[ensure](#method-ensure)
[every](#method-every)
[except](#method-except)
[filter](#method-filter)
[first](#method-first)
[firstOrFail](#method-first-or-fail)
[firstWhere](#method-first-where)
[flatMap](#method-flatmap)
[flatten](#method-flatten)
[flip](#method-flip)
[forget](#method-forget)
[forPage](#method-forpage)
[fromJson](#method-fromjson)
[get](#method-get)
[groupBy](#method-groupby)
[has](#method-has)
[hasAny](#method-hasany)
[hasMany](#method-hasmany)
[hasSole](#method-hassole)
[implode](#method-implode)
[intersect](#method-intersect)
[intersectUsing](#method-intersectusing)
[intersectAssoc](#method-intersectAssoc)
[intersectAssocUsing](#method-intersectassocusing)
[intersectByKeys](#method-intersectbykeys)
[isEmpty](#method-isempty)
[isNotEmpty](#method-isnotempty)
[join](#method-join)
[keyBy](#method-keyby)
[keys](#method-keys)
[last](#method-last)
[lazy](#method-lazy)
[macro](#method-macro)
[make](#method-make)
[map](#method-map)
[mapInto](#method-mapinto)
[mapSpread](#method-mapspread)
[mapToGroups](#method-maptogroups)
[mapWithKeys](#method-mapwithkeys)
[max](#method-max)
[median](#method-median)
[merge](#method-merge)
[mergeRecursive](#method-mergerecursive)
[min](#method-min)
[mode](#method-mode)
[multiply](#method-multiply)
[nth](#method-nth)
[only](#method-only)
[pad](#method-pad)
[partition](#method-partition)
[percentage](#method-percentage)
[pipe](#method-pipe)
[pipeInto](#method-pipeinto)
[pipeThrough](#method-pipethrough)
[pluck](#method-pluck)
[pop](#method-pop)
[prepend](#method-prepend)
[pull](#method-pull)
[push](#method-push)
[put](#method-put)
[random](#method-random)
[range](#method-range)
[reduce](#method-reduce)
[reduceInto](#method-reduce-into)
[reduceSpread](#method-reduce-spread)
[reject](#method-reject)
[replace](#method-replace)
[replaceRecursive](#method-replacerecursive)
[reverse](#method-reverse)
[search](#method-search)
[select](#method-select)
[shift](#method-shift)
[shuffle](#method-shuffle)
[skip](#method-skip)
[skipUntil](#method-skipuntil)
[skipWhile](#method-skipwhile)
[slice](#method-slice)
[sliding](#method-sliding)
[sole](#method-sole)
[some](#method-some)
[sort](#method-sort)
[sortBy](#method-sortby)
[sortByDesc](#method-sortbydesc)
[sortDesc](#method-sortdesc)
[sortKeys](#method-sortkeys)
[sortKeysDesc](#method-sortkeysdesc)
[sortKeysUsing](#method-sortkeysusing)
[splice](#method-splice)
[split](#method-split)
[splitIn](#method-splitin)
[sum](#method-sum)
[take](#method-take)
[takeUntil](#method-takeuntil)
[takeWhile](#method-takewhile)
[tap](#method-tap)
[times](#method-times)
[toArray](#method-toarray)
[toJson](#method-tojson)
[toPrettyJson](#method-to-pretty-json)
[transform](#method-transform)
[undot](#method-undot)
[union](#method-union)
[unique](#method-unique)
[uniqueStrict](#method-uniquestrict)
[unless](#method-unless)
[unlessEmpty](#method-unlessempty)
[unlessNotEmpty](#method-unlessnotempty)
[unwrap](#method-unwrap)
[value](#method-value)
[values](#method-values)
[when](#method-when)
[whenEmpty](#method-whenempty)
[whenNotEmpty](#method-whennotempty)
[where](#method-where)
[whereStrict](#method-wherestrict)
[whereBetween](#method-wherebetween)
[whereIn](#method-wherein)
[whereInStrict](#method-whereinstrict)
[whereInstanceOf](#method-whereinstanceof)
[whereNotBetween](#method-wherenotbetween)
[whereNotIn](#method-wherenotin)
[whereNotInStrict](#method-wherenotinstrict)
[whereNotNull](#method-wherenotnull)
[whereNull](#method-wherenull)
[wrap](#method-wrap)
[zip](#method-zip)

</div>

<a name="method-listing"></a>
## Listado de métodos

<style>
    .collection-method code {
        font-size: 14px;
    }

    .collection-method:not(.first-collection-method) {
        margin-top: 50px;
    }
</style>

<a name="method-after"></a>
#### `after()` {.collection-method .first-collection-method}

El método `after` devuelve el elemento posterior al elemento dado. Se devuelve `null` si el elemento dado no se encuentra o es el último elemento:

```php
$collection = collect([1, 2, 3, 4, 5]);

$collection->after(3);

// 4

$collection->after(5);

// null
```

Este método busca el elemento dado usando una comparación «laxa», lo que significa que una cadena que contenga un valor entero se considerará igual a un entero del mismo valor. Para usar una comparación «estricta», puedes proporcionar el argumento `strict` al método:

```php
collect([2, 4, 6, 8])->after('4', strict: true);

// null
```

Alternativamente, puedes proporcionar tu propio closure para buscar el primer elemento que pase una prueba de veracidad determinada:

```php
collect([2, 4, 6, 8])->after(function (int $item, int $key) {
    return $item > 5;
});

// 8
```

<a name="method-all"></a>
#### `all()` {.collection-method}

El método `all` devuelve el arreglo subyacente representado por la colección:

```php
collect([1, 2, 3])->all();

// [1, 2, 3]
```

<a name="method-average"></a>
#### `average()` {.collection-method}

Alias del método [avg](#method-avg).

<a name="method-avg"></a>
#### `avg()` {.collection-method}

El método `avg` devuelve el [valor promedio](https://en.wikipedia.org/wiki/Average) de una clave dada:

```php
$average = collect([
    ['foo' => 10],
    ['foo' => 10],
    ['foo' => 20],
    ['foo' => 40]
])->avg('foo');

// 20

$average = collect([1, 1, 2, 4])->avg();

// 2
```

<a name="method-before"></a>
#### `before()` {.collection-method}

El método `before` es lo contrario del método [after](#method-after). Devuelve el elemento anterior al elemento dado. Se devuelve `null` si el elemento dado no se encuentra o es el primer elemento:

```php
$collection = collect([1, 2, 3, 4, 5]);

$collection->before(3);

// 2

$collection->before(1);

// null

collect([2, 4, 6, 8])->before('4', strict: true);

// null

collect([2, 4, 6, 8])->before(function (int $item, int $key) {
    return $item > 5;
});

// 4
```

<a name="method-chunk"></a>
#### `chunk()` {.collection-method}

El método `chunk` divide la colección en varias colecciones más pequeñas de un tamaño dado:

```php
$collection = collect([1, 2, 3, 4, 5, 6, 7]);

$chunks = $collection->chunk(4);

$chunks->all();

// [[1, 2, 3, 4], [5, 6, 7]]
```

Este método es especialmente útil en las [vistas](/docs/{{version}}/views) al trabajar con un sistema de rejilla como [Bootstrap](https://getbootstrap.com/docs/5.3/layout/grid/). Por ejemplo, imagina que tienes una colección de modelos de [Eloquent](/docs/{{version}}/eloquent) que deseas mostrar en una rejilla:

```blade
@foreach ($products->chunk(3) as $chunk)
    <div class="row">
        @foreach ($chunk as $product)
            <div class="col-xs-4">{{ $product->name }}</div>
        @endforeach
    </div>
@endforeach
```

<a name="method-chunkby"></a>
#### `chunkBy()` {.collection-method}

El método `chunkBy` divide la colección en varias colecciones más pequeñas agrupando elementos adyacentes que tengan el mismo valor para una clave o callback dados. Por ejemplo, puedes agrupar productos adyacentes que comparten el mismo padre:

```php
$chunks = $products->chunkBy('parent');
```

A diferencia del método `groupBy`, los elementos con el mismo valor que no son adyacentes se colocan en fragmentos separados:

```php
$collection = collect([1, 1, 2, 2, 1]);

$chunks = $collection->chunkBy(fn (int $value) => $value);

$chunks->all();

// [[1, 1], [2, 2], [1]]
```

<a name="method-chunkwhile"></a>
#### `chunkWhile()` {.collection-method}

El método `chunkWhile` divide la colección en varias colecciones más pequeñas según la evaluación del callback dado. La variable `$chunk` pasada al closure se puede usar para inspeccionar el elemento anterior:

```php
$collection = collect(str_split('AABBCCCD'));

$chunks = $collection->chunkWhile(function (string $value, int $key, Collection $chunk) {
    return $value === $chunk->last();
});

$chunks->all();

// [['A', 'A'], ['B', 'B'], ['C', 'C', 'C'], ['D']]
```

<a name="method-collapse"></a>
#### `collapse()` {.collection-method}

El método `collapse` colapsa una colección de arreglos o colecciones en una sola colección plana:

```php
$collection = collect([
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9],
]);

$collapsed = $collection->collapse();

$collapsed->all();

// [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

<a name="method-collapsewithkeys"></a>
#### `collapseWithKeys()` {.collection-method}

El método `collapseWithKeys` aplana una colección de arreglos o colecciones en una sola colección, manteniendo intactas las claves originales. Si la colección ya es plana, devolverá una colección vacía:

```php
$collection = collect([
    ['first'  => collect([1, 2, 3])],
    ['second' => [4, 5, 6]],
    ['third'  => collect([7, 8, 9])]
]);

$collapsed = $collection->collapseWithKeys();

$collapsed->all();

// [
//     'first'  => [1, 2, 3],
//     'second' => [4, 5, 6],
//     'third'  => [7, 8, 9],
// ]
```

<a name="method-collect"></a>
#### `collect()` {.collection-method}

El método `collect` devuelve una nueva instancia de `Collection` con los elementos que actualmente están en la colección:

```php
$collectionA = collect([1, 2, 3]);

$collectionB = $collectionA->collect();

$collectionB->all();

// [1, 2, 3]
```

El método `collect` es principalmente útil para convertir [colecciones perezosas](#lazy-collections) en instancias estándar de `Collection`:

```php
$lazyCollection = LazyCollection::make(function () {
    yield 1;
    yield 2;
    yield 3;
});

$collection = $lazyCollection->collect();

$collection::class;

// 'Illuminate\Support\Collection'

$collection->all();

// [1, 2, 3]
```

> [!NOTE]
> El método `collect` es especialmente útil cuando tienes una instancia de `Enumerable` y necesitas una instancia de colección no perezosa. Dado que `collect()` forma parte del contrato `Enumerable`, puedes usarlo de forma segura para obtener una instancia de `Collection`.

<a name="method-combine"></a>
#### `combine()` {.collection-method}

El método `combine` combina los valores de la colección, como claves, con los valores de otro arreglo o colección:

```php
$collection = collect(['name', 'age']);

$combined = $collection->combine(['George', 29]);

$combined->all();

// ['name' => 'George', 'age' => 29]
```

<a name="method-concat"></a>
#### `concat()` {.collection-method}

El método `concat` agrega los valores del arreglo o la colección dados al final de otra colección:

```php
$collection = collect(['John Doe']);

$concatenated = $collection->concat(['Jane Doe'])->concat(['name' => 'Johnny Doe']);

$concatenated->all();

// ['John Doe', 'Jane Doe', 'Johnny Doe']
```

El método `concat` reindexa numéricamente las claves de los elementos concatenados a la colección original. Para mantener las claves en colecciones asociativas, consulta el método [merge](#method-merge).

<a name="method-contains"></a>
#### `contains()` {.collection-method}

El método `contains` determina si la colección contiene un elemento dado. Puedes pasar un closure al método `contains` para determinar si existe un elemento en la colección que coincida con una prueba de veracidad dada:

```php
$collection = collect([1, 2, 3, 4, 5]);

$collection->contains(function (int $value, int $key) {
    return $value > 5;
});

// false
```

Alternativamente, puedes pasar una cadena al método `contains` para determinar si la colección contiene un valor de elemento dado:

```php
$collection = collect(['name' => 'Desk', 'price' => 100]);

$collection->contains('Desk');

// true

$collection->contains('New York');

// false
```

También puedes pasar un par clave / valor al método `contains`, que determinará si el par dado existe en la colección:

```php
$collection = collect([
    ['product' => 'Desk', 'price' => 200],
    ['product' => 'Chair', 'price' => 100],
]);

$collection->contains('product', 'Bookcase');

// false
```

El método `contains` usa comparaciones «laxas» al comprobar los valores de los elementos, lo que significa que una cadena con un valor entero se considerará igual a un entero del mismo valor. Usa el método [containsStrict](#method-containsstrict) para filtrar usando comparaciones «estrictas».

Para obtener lo inverso de `contains`, consulta el método [doesntContain](#method-doesntcontain).

<a name="method-containsstrict"></a>
#### `containsStrict()` {.collection-method}

Este método tiene la misma firma que el método [contains](#method-contains); sin embargo, todos los valores se comparan usando comparaciones «estrictas».

> [!NOTE]
> El comportamiento de este método se modifica al usar [colecciones de Eloquent](/docs/{{version}}/eloquent-collections#method-contains).

<a name="method-count"></a>
#### `count()` {.collection-method}

El método `count` devuelve el número total de elementos de la colección:

```php
$collection = collect([1, 2, 3, 4]);

$collection->count();

// 4
```

<a name="method-countBy"></a>
#### `countBy()` {.collection-method}

El método `countBy` cuenta las apariciones de los valores en la colección. De forma predeterminada, el método cuenta las apariciones de cada elemento, lo que te permite contar ciertos «tipos» de elementos de la colección:

```php
$collection = collect([1, 2, 2, 2, 3]);

$counted = $collection->countBy();

$counted->all();

// [1 => 1, 2 => 3, 3 => 1]
```

Puedes pasar un closure al método `countBy` para contar todos los elementos por un valor personalizado:

```php
$collection = collect(['alice@gmail.com', 'bob@yahoo.com', 'carlos@gmail.com']);

$counted = $collection->countBy(function (string $email) {
    return substr(strrchr($email, '@'), 1);
});

$counted->all();

// ['gmail.com' => 2, 'yahoo.com' => 1]
```

<a name="method-crossjoin"></a>
#### `crossJoin()` {.collection-method}

El método `crossJoin` realiza una unión cruzada de los valores de la colección entre los arreglos o colecciones dados, devolviendo un producto cartesiano con todas las combinaciones posibles:

```php
$collection = collect([1, 2]);

$matrix = $collection->crossJoin(['a', 'b']);

$matrix->all();

/*
    [
        [1, 'a'],
        [1, 'b'],
        [2, 'a'],
        [2, 'b'],
    ]
*/

$collection = collect([1, 2]);

$matrix = $collection->crossJoin(['a', 'b'], ['I', 'II']);

$matrix->all();

/*
    [
        [1, 'a', 'I'],
        [1, 'a', 'II'],
        [1, 'b', 'I'],
        [1, 'b', 'II'],
        [2, 'a', 'I'],
        [2, 'a', 'II'],
        [2, 'b', 'I'],
        [2, 'b', 'II'],
    ]
*/
```

<a name="method-dd"></a>
#### `dd()` {.collection-method}

El método `dd` vuelca los elementos de la colección y termina la ejecución del script:

```php
$collection = collect(['John Doe', 'Jane Doe']);

$collection->dd();

/*
    array:2 [
        0 => "John Doe"
        1 => "Jane Doe"
    ]
*/
```

Si no deseas detener la ejecución del script, usa en su lugar el método [dump](#method-dump).

<a name="method-diff"></a>
#### `diff()` {.collection-method}

El método `diff` compara la colección con otra colección o un `array` plano de PHP en función de sus valores. Este método devolverá los valores de la colección original que no estén presentes en la colección dada:

```php
$collection = collect([1, 2, 3, 4, 5]);

$diff = $collection->diff([2, 4, 6, 8]);

$diff->all();

// [1, 3, 5]
```

> [!NOTE]
> El comportamiento de este método se modifica al usar [colecciones de Eloquent](/docs/{{version}}/eloquent-collections#method-diff).

<a name="method-diffassoc"></a>
#### `diffAssoc()` {.collection-method}

El método `diffAssoc` compara la colección con otra colección o un `array` plano de PHP en función de sus claves y valores. Este método devolverá los pares clave / valor de la colección original que no estén presentes en la colección dada:

```php
$collection = collect([
    'color' => 'orange',
    'type' => 'fruit',
    'remain' => 6,
]);

$diff = $collection->diffAssoc([
    'color' => 'yellow',
    'type' => 'fruit',
    'remain' => 3,
    'used' => 6,
]);

$diff->all();

// ['color' => 'orange', 'remain' => 6]
```

<a name="method-diffassocusing"></a>
#### `diffAssocUsing()` {.collection-method}

A diferencia de `diffAssoc`, `diffAssocUsing` acepta una función callback proporcionada por el usuario para la comparación de índices:

```php
$collection = collect([
    'color' => 'orange',
    'type' => 'fruit',
    'remain' => 6,
]);

$diff = $collection->diffAssocUsing([
    'Color' => 'yellow',
    'Type' => 'fruit',
    'Remain' => 3,
], 'strnatcasecmp');

$diff->all();

// ['color' => 'orange', 'remain' => 6]
```

El callback debe ser una función de comparación que devuelva un entero menor que, igual a o mayor que cero. Para obtener más información, consulta la documentación de PHP sobre [array_diff_uassoc](https://www.php.net/array_diff_uassoc#refsect1-function.array-diff-uassoc-parameters), que es la función de PHP que el método `diffAssocUsing` utiliza internamente.

<a name="method-diffkeys"></a>
#### `diffKeys()` {.collection-method}

El método `diffKeys` compara la colección con otra colección o un `array` plano de PHP en función de sus claves. Este método devolverá los pares clave / valor de la colección original que no estén presentes en la colección dada:

```php
$collection = collect([
    'one' => 10,
    'two' => 20,
    'three' => 30,
    'four' => 40,
    'five' => 50,
]);

$diff = $collection->diffKeys([
    'two' => 2,
    'four' => 4,
    'six' => 6,
    'eight' => 8,
]);

$diff->all();

// ['one' => 10, 'three' => 30, 'five' => 50]
```

<a name="method-doesntcontain"></a>
#### `doesntContain()` {.collection-method}

El método `doesntContain` determina si la colección no contiene un elemento dado. Puedes pasar un closure al método `doesntContain` para determinar si no existe un elemento en la colección que coincida con una prueba de veracidad dada:

```php
$collection = collect([1, 2, 3, 4, 5]);

$collection->doesntContain(function (int $value, int $key) {
    return $value < 5;
});

// false
```

Alternativamente, puedes pasar una cadena al método `doesntContain` para determinar si la colección no contiene un valor de elemento dado:

```php
$collection = collect(['name' => 'Desk', 'price' => 100]);

$collection->doesntContain('Table');

// true

$collection->doesntContain('Desk');

// false
```

También puedes pasar un par clave / valor al método `doesntContain`, que determinará si el par dado no existe en la colección:

```php
$collection = collect([
    ['product' => 'Desk', 'price' => 200],
    ['product' => 'Chair', 'price' => 100],
]);

$collection->doesntContain('product', 'Bookcase');

// true
```

El método `doesntContain` usa comparaciones «laxas» al comprobar los valores de los elementos, lo que significa que una cadena con un valor entero se considerará igual a un entero del mismo valor.

<a name="method-doesntcontainstrict"></a>
#### `doesntContainStrict()` {.collection-method}

Este método tiene la misma firma que el método [doesntContain](#method-doesntcontain); sin embargo, todos los valores se comparan usando comparaciones «estrictas».

<a name="method-dot"></a>
#### `dot()` {.collection-method}

El método `dot` aplana una colección multidimensional en una colección de un solo nivel que usa la notación de «punto» para indicar la profundidad:

```php
$collection = collect(['products' => ['desk' => ['price' => 100]]]);

$flattened = $collection->dot();

$flattened->all();

// ['products.desk.price' => 100]
```

<a name="method-dump"></a>
#### `dump()` {.collection-method}

El método `dump` vuelca los elementos de la colección:

```php
$collection = collect(['John Doe', 'Jane Doe']);

$collection->dump();

/*
    array:2 [
        0 => "John Doe"
        1 => "Jane Doe"
    ]
*/
```

Si deseas detener la ejecución del script después de volcar la colección, usa en su lugar el método [dd](#method-dd).

<a name="method-duplicates"></a>
#### `duplicates()` {.collection-method}

El método `duplicates` recupera y devuelve los valores duplicados de la colección:

```php
$collection = collect(['a', 'b', 'a', 'c', 'b']);

$collection->duplicates();

// [2 => 'a', 4 => 'b']
```

Si la colección contiene arreglos u objetos, puedes pasar la clave de los atributos que deseas comprobar en busca de valores duplicados:

```php
$employees = collect([
    ['email' => 'abigail@example.com', 'position' => 'Developer'],
    ['email' => 'james@example.com', 'position' => 'Designer'],
    ['email' => 'victoria@example.com', 'position' => 'Developer'],
]);

$employees->duplicates('position');

// [2 => 'Developer']
```

<a name="method-duplicatesstrict"></a>
#### `duplicatesStrict()` {.collection-method}

Este método tiene la misma firma que el método [duplicates](#method-duplicates); sin embargo, todos los valores se comparan usando comparaciones «estrictas».

<a name="method-each"></a>
#### `each()` {.collection-method}

El método `each` itera sobre los elementos de la colección y pasa cada elemento a un closure:

```php
$collection = collect([1, 2, 3, 4]);

$collection->each(function (int $item, int $key) {
    // ...
});
```

Si deseas detener la iteración por los elementos, puedes devolver `false` desde tu closure:

```php
$collection->each(function (int $item, int $key) {
    if (/* condition */) {
        return false;
    }
});
```

<a name="method-eachspread"></a>
#### `eachSpread()` {.collection-method}

El método `eachSpread` itera sobre los elementos de la colección, pasando cada valor de elemento anidado al callback dado:

```php
$collection = collect([['John Doe', 35], ['Jane Doe', 33]]);

$collection->eachSpread(function (string $name, int $age) {
    // ...
});
```

Puedes detener la iteración por los elementos devolviendo `false` desde el callback:

```php
$collection->eachSpread(function (string $name, int $age) {
    return false;
});
```

<a name="method-ensure"></a>
#### `ensure()` {.collection-method}

El método `ensure` se puede usar para verificar que todos los elementos de una colección sean de un tipo dado o de una lista de tipos. En caso contrario, se lanzará una `UnexpectedValueException`:

```php
return $collection->ensure(User::class);

return $collection->ensure([User::class, Customer::class]);
```

También se pueden especificar tipos primitivos como `string`, `int`, `float`, `bool` y `array`:

```php
return $collection->ensure('int');
```

> [!WARNING]
> El método `ensure` no garantiza que no se agreguen elementos de tipos diferentes a la colección en un momento posterior.

<a name="method-every"></a>
#### `every()` {.collection-method}

El método `every` se puede usar para verificar que todos los elementos de una colección pasen una prueba de veracidad dada:

```php
collect([1, 2, 3, 4])->every(function (int $value, int $key) {
    return $value > 2;
});

// false
```

Si la colección está vacía, el método `every` devolverá true:

```php
$collection = collect([]);

$collection->every(function (int $value, int $key) {
    return $value > 2;
});

// true
```

<a name="method-except"></a>
#### `except()` {.collection-method}

El método `except` devuelve todos los elementos de la colección excepto aquellos con las claves especificadas:

```php
$collection = collect(['product_id' => 1, 'price' => 100, 'discount' => false]);

$filtered = $collection->except(['price', 'discount']);

$filtered->all();

// ['product_id' => 1]
```

Para obtener lo inverso de `except`, consulta el método [only](#method-only).

> [!NOTE]
> El comportamiento de este método se modifica al usar [colecciones de Eloquent](/docs/{{version}}/eloquent-collections#method-except).

<a name="method-filter"></a>
#### `filter()` {.collection-method}

El método `filter` filtra la colección usando el callback dado, manteniendo solo aquellos elementos que pasen una prueba de veracidad dada:

```php
$collection = collect([1, 2, 3, 4]);

$filtered = $collection->filter(function (int $value, int $key) {
    return $value > 2;
});

$filtered->all();

// [3, 4]
```

Si no se proporciona ningún callback, se eliminarán todas las entradas de la colección que sean equivalentes a `false`:

```php
$collection = collect([1, 2, 3, null, false, '', 0, []]);

$collection->filter()->all();

// [1, 2, 3]
```

Para obtener lo inverso de `filter`, consulta el método [reject](#method-reject).

<a name="method-first"></a>
#### `first()` {.collection-method}

El método `first` devuelve el primer elemento de la colección que pase una prueba de veracidad dada:

```php
collect([1, 2, 3, 4])->first(function (int $value, int $key) {
    return $value > 2;
});

// 3
```

También puedes llamar al método `first` sin argumentos para obtener el primer elemento de la colección. Si la colección está vacía, se devuelve `null`:

```php
collect([1, 2, 3, 4])->first();

// 1
```

<a name="method-first-or-fail"></a>
#### `firstOrFail()` {.collection-method}

El método `firstOrFail` es idéntico al método `first`; sin embargo, si no se encuentra ningún resultado, se lanzará una excepción `Illuminate\Support\ItemNotFoundException`:

```php
collect([1, 2, 3, 4])->firstOrFail(function (int $value, int $key) {
    return $value > 5;
});

// Throws ItemNotFoundException...
```

También puedes llamar al método `firstOrFail` sin argumentos para obtener el primer elemento de la colección. Si la colección está vacía, se lanzará una excepción `Illuminate\Support\ItemNotFoundException`:

```php
collect([])->firstOrFail();

// Throws ItemNotFoundException...
```

<a name="method-first-where"></a>
#### `firstWhere()` {.collection-method}

El método `firstWhere` devuelve el primer elemento de la colección con el par clave / valor dado:

```php
$collection = collect([
    ['name' => 'Regena', 'age' => null],
    ['name' => 'Linda', 'age' => 14],
    ['name' => 'Diego', 'age' => 23],
    ['name' => 'Linda', 'age' => 84],
]);

$collection->firstWhere('name', 'Linda');

// ['name' => 'Linda', 'age' => 14]
```

También puedes llamar al método `firstWhere` con un operador de comparación:

```php
$collection->firstWhere('age', '>=', 18);

// ['name' => 'Diego', 'age' => 23]
```

Al igual que el método [where](#method-where), puedes pasar un argumento al método `firstWhere`. En este escenario, el método `firstWhere` devolverá el primer elemento cuyo valor de clave sea «truthy»:

```php
$collection->firstWhere('age');

// ['name' => 'Linda', 'age' => 14]
```

<a name="method-flatmap"></a>
#### `flatMap()` {.collection-method}

El método `flatMap` itera por la colección y pasa cada valor al closure dado. El closure puede modificar el elemento y devolverlo, formando así una nueva colección de elementos modificados. Luego, el arreglo se aplana en un nivel:

```php
$collection = collect([
    ['name' => 'Sally'],
    ['school' => 'Arkansas'],
    ['age' => 28]
]);

$flattened = $collection->flatMap(function (array $values) {
    return array_map('strtoupper', $values);
});

$flattened->all();

// ['name' => 'SALLY', 'school' => 'ARKANSAS', 'age' => '28'];
```

<a name="method-flatten"></a>
#### `flatten()` {.collection-method}

El método `flatten` aplana una colección multidimensional en una sola dimensión:

```php
$collection = collect([
    'name' => 'Taylor',
    'languages' => [
        'PHP', 'JavaScript'
    ]
]);

$flattened = $collection->flatten();

$flattened->all();

// ['Taylor', 'PHP', 'JavaScript'];
```

Si es necesario, puedes pasar al método `flatten` un argumento de «profundidad»:

```php
$collection = collect([
    'Apple' => [
        [
            'name' => 'iPhone 6S',
            'brand' => 'Apple'
        ],
    ],
    'Samsung' => [
        [
            'name' => 'Galaxy S7',
            'brand' => 'Samsung'
        ],
    ],
]);

$products = $collection->flatten(1);

$products->values()->all();

/*
    [
        ['name' => 'iPhone 6S', 'brand' => 'Apple'],
        ['name' => 'Galaxy S7', 'brand' => 'Samsung'],
    ]
*/
```

En este ejemplo, llamar a `flatten` sin proporcionar la profundidad también habría aplanado los arreglos anidados, lo que habría dado como resultado `['iPhone 6S', 'Apple', 'Galaxy S7', 'Samsung']`. Proporcionar una profundidad te permite especificar el número de niveles en los que se aplanarán los arreglos anidados.

<a name="method-flip"></a>
#### `flip()` {.collection-method}

El método `flip` intercambia las claves de la colección con sus valores correspondientes:

```php
$collection = collect(['name' => 'Taylor', 'framework' => 'Laravel']);

$flipped = $collection->flip();

$flipped->all();

// ['Taylor' => 'name', 'Laravel' => 'framework']
```

<a name="method-forget"></a>
#### `forget()` {.collection-method}

El método `forget` elimina un elemento de la colección por su clave:

```php
$collection = collect(['name' => 'Taylor', 'framework' => 'Laravel']);

// Forget a single key...
$collection->forget('name');

// ['framework' => 'Laravel']

// Forget multiple keys...
$collection->forget(['name', 'framework']);

// []
```

> [!WARNING]
> A diferencia de la mayoría de los demás métodos de colección, `forget` no devuelve una nueva colección modificada; modifica y devuelve la colección en la que se invocó.

<a name="method-forpage"></a>
#### `forPage()` {.collection-method}

El método `forPage` devuelve una nueva colección que contiene los elementos que estarían presentes en un número de página dado. El método acepta el número de página como su primer argumento y el número de elementos a mostrar por página como su segundo argumento:

```php
$collection = collect([1, 2, 3, 4, 5, 6, 7, 8, 9]);

$chunk = $collection->forPage(2, 3);

$chunk->all();

// [4, 5, 6]
```

<a name="method-fromjson"></a>
#### `fromJson()` {.collection-method}

El método estático `fromJson` crea una nueva instancia de colección decodificando una cadena JSON dada mediante la función de PHP `json_decode`:

```php
use Illuminate\Support\Collection;

$json = json_encode([
    'name' => 'Taylor Otwell',
    'role' => 'Developer',
    'status' => 'Active',
]);

$collection = Collection::fromJson($json);
```

<a name="method-get"></a>
#### `get()` {.collection-method}

El método `get` devuelve el elemento en una clave dada. Si la clave no existe, se devuelve `null`:

```php
$collection = collect(['name' => 'Taylor', 'framework' => 'Laravel']);

$value = $collection->get('name');

// Taylor
```

Opcionalmente, puedes pasar un valor predeterminado como segundo argumento:

```php
$collection = collect(['name' => 'Taylor', 'framework' => 'Laravel']);

$value = $collection->get('age', 34);

// 34
```

Incluso puedes pasar un callback como valor predeterminado del método. El resultado del callback se devolverá si la clave especificada no existe:

```php
$collection->get('email', function () {
    return 'taylor@example.com';
});

// taylor@example.com
```

<a name="method-groupby"></a>
#### `groupBy()` {.collection-method}

El método `groupBy` agrupa los elementos de la colección por una clave dada:

```php
$collection = collect([
    ['account_id' => 'account-x10', 'product' => 'Chair'],
    ['account_id' => 'account-x10', 'product' => 'Bookcase'],
    ['account_id' => 'account-x11', 'product' => 'Desk'],
]);

$grouped = $collection->groupBy('account_id');

$grouped->all();

/*
    [
        'account-x10' => [
            ['account_id' => 'account-x10', 'product' => 'Chair'],
            ['account_id' => 'account-x10', 'product' => 'Bookcase'],
        ],
        'account-x11' => [
            ['account_id' => 'account-x11', 'product' => 'Desk'],
        ],
    ]
*/
```

En lugar de pasar una cadena `key`, puedes pasar un callback. El callback debe devolver el valor por el que deseas indexar el grupo:

```php
$grouped = $collection->groupBy(function (array $item, int $key) {
    return substr($item['account_id'], -3);
});

$grouped->all();

/*
    [
        'x10' => [
            ['account_id' => 'account-x10', 'product' => 'Chair'],
            ['account_id' => 'account-x10', 'product' => 'Bookcase'],
        ],
        'x11' => [
            ['account_id' => 'account-x11', 'product' => 'Desk'],
        ],
    ]
*/
```

Se pueden pasar múltiples criterios de agrupación como un arreglo. Cada elemento del arreglo se aplicará al nivel correspondiente dentro de un arreglo multidimensional:

```php
$data = new Collection([
    10 => ['user' => 1, 'skill' => 1, 'roles' => ['Role_1', 'Role_3']],
    20 => ['user' => 2, 'skill' => 1, 'roles' => ['Role_1', 'Role_2']],
    30 => ['user' => 3, 'skill' => 2, 'roles' => ['Role_1']],
    40 => ['user' => 4, 'skill' => 2, 'roles' => ['Role_2']],
]);

$result = $data->groupBy(['skill', function (array $item) {
    return $item['roles'];
}], preserveKeys: true);

/*
[
    1 => [
        'Role_1' => [
            10 => ['user' => 1, 'skill' => 1, 'roles' => ['Role_1', 'Role_3']],
            20 => ['user' => 2, 'skill' => 1, 'roles' => ['Role_1', 'Role_2']],
        ],
        'Role_3' => [
            10 => ['user' => 1, 'skill' => 1, 'roles' => ['Role_1', 'Role_3']],
        ],
        'Role_2' => [
            20 => ['user' => 2, 'skill' => 1, 'roles' => ['Role_1', 'Role_2']],
        ],
    ],
    2 => [
        'Role_1' => [
            30 => ['user' => 3, 'skill' => 2, 'roles' => ['Role_1']],
        ],
        'Role_2' => [
            40 => ['user' => 4, 'skill' => 2, 'roles' => ['Role_2']],
        ],
    ],
];
*/
```

<a name="method-has"></a>
#### `has()` {.collection-method}

El método `has` determina si una clave dada existe en la colección:

```php
$collection = collect(['account_id' => 1, 'product' => 'Desk', 'amount' => 5]);

$collection->has('product');

// true

$collection->has(['product', 'amount']);

// true

$collection->has(['amount', 'price']);

// false
```

<a name="method-hasany"></a>
#### `hasAny()` {.collection-method}

El método `hasAny` determina si alguna de las claves dadas existe en la colección:

```php
$collection = collect(['account_id' => 1, 'product' => 'Desk', 'amount' => 5]);

$collection->hasAny(['product', 'price']);

// true

$collection->hasAny(['name', 'price']);

// false
```

<a name="method-hasmany"></a>
#### `hasMany()` {.collection-method}

El método `hasMany` determina si la colección contiene múltiples elementos:

```php
collect([])->hasMany();

// false

collect(['1'])->hasMany();

// false

collect([1, 2, 3])->hasMany();

// true

collect([
    ['age' => 2],
    ['age' => 3],
])->hasMany(fn ($item) => $item['age'] === 2);

// false
```

<a name="method-hassole"></a>
#### `hasSole()` {.collection-method}

El método `hasSole` determina si la colección contiene un solo elemento, opcionalmente coincidente con los criterios dados:

```php
collect([])->hasSole();

// false

collect(['1'])->hasSole();

// true

collect([1, 2, 3])->hasSole(fn (int $item) => $item === 2);

// true
```

<a name="method-implode"></a>
#### `implode()` {.collection-method}

El método `implode` une los elementos de una colección. Sus argumentos dependen del tipo de elementos de la colección. Si la colección contiene arreglos u objetos, debes pasar la clave de los atributos que deseas unir y la cadena de «pegamento» que deseas colocar entre los valores:

```php
$collection = collect([
    ['account_id' => 1, 'product' => 'Desk'],
    ['account_id' => 2, 'product' => 'Chair'],
]);

$collection->implode('product', ', ');

// 'Desk, Chair'
```

Si la colección contiene cadenas simples o valores numéricos, debes pasar el «pegamento» como único argumento del método:

```php
collect([1, 2, 3, 4, 5])->implode('-');

// '1-2-3-4-5'
```

Puedes pasar un closure al método `implode` si deseas dar formato a los valores que se están uniendo:

```php
$collection->implode(function (array $item, int $key) {
    return strtoupper($item['product']);
}, ', ');

// 'DESK, CHAIR'
```

<a name="method-intersect"></a>
#### `intersect()` {.collection-method}

El método `intersect` elimina de la colección original cualquier valor que no esté presente en el arreglo o la colección dados. La colección resultante conservará las claves de la colección original:

```php
$collection = collect(['Desk', 'Sofa', 'Chair']);

$intersect = $collection->intersect(['Desk', 'Chair', 'Bookcase']);

$intersect->all();

// [0 => 'Desk', 2 => 'Chair']
```

> [!NOTE]
> El comportamiento de este método se modifica al usar [colecciones de Eloquent](/docs/{{version}}/eloquent-collections#method-intersect).

<a name="method-intersectusing"></a>
#### `intersectUsing()` {.collection-method}

El método `intersectUsing` elimina de la colección original cualquier valor que no esté presente en el arreglo o la colección dados, usando un callback personalizado para comparar los valores. La colección resultante conservará las claves de la colección original:

```php
$collection = collect(['Desk', 'Sofa', 'Chair']);

$intersect = $collection->intersectUsing(['desk', 'chair', 'bookcase'], function (string $a, string $b) {
    return strcasecmp($a, $b);
});

$intersect->all();

// [0 => 'Desk', 2 => 'Chair']
```

<a name="method-intersectAssoc"></a>
#### `intersectAssoc()` {.collection-method}

El método `intersectAssoc` compara la colección original con otra colección o arreglo, devolviendo los pares clave / valor que estén presentes en todas las colecciones dadas:

```php
$collection = collect([
    'color' => 'red',
    'size' => 'M',
    'material' => 'cotton'
]);

$intersect = $collection->intersectAssoc([
    'color' => 'blue',
    'size' => 'M',
    'material' => 'polyester'
]);

$intersect->all();

// ['size' => 'M']
```

<a name="method-intersectassocusing"></a>
#### `intersectAssocUsing()` {.collection-method}

El método `intersectAssocUsing` compara la colección original con otra colección o arreglo, devolviendo los pares clave / valor que estén presentes en ambas, usando un callback de comparación personalizado para comparar las claves:

```php
$collection = collect([
    'color' => 'red',
    'Size' => 'M',
    'material' => 'cotton',
]);

$intersect = $collection->intersectAssocUsing([
    'color' => 'blue',
    'size' => 'M',
    'material' => 'polyester',
], function (string $a, string $b) {
    return strcasecmp($a, $b);
});

$intersect->all();

// ['Size' => 'M']
```

<a name="method-intersectbykeys"></a>
#### `intersectByKeys()` {.collection-method}

El método `intersectByKeys` elimina de la colección original cualquier clave y sus valores correspondientes que no estén presentes en el arreglo o la colección dados:

```php
$collection = collect([
    'serial' => 'UX301', 'type' => 'screen', 'year' => 2009,
]);

$intersect = $collection->intersectByKeys([
    'reference' => 'UX404', 'type' => 'tab', 'year' => 2011,
]);

$intersect->all();

// ['type' => 'screen', 'year' => 2009]
```

<a name="method-isempty"></a>
#### `isEmpty()` {.collection-method}

El método `isEmpty` devuelve `true` si la colección está vacía; en caso contrario, se devuelve `false`:

```php
collect([])->isEmpty();

// true
```

<a name="method-isnotempty"></a>
#### `isNotEmpty()` {.collection-method}

El método `isNotEmpty` devuelve `true` si la colección no está vacía; en caso contrario, se devuelve `false`:

```php
collect([])->isNotEmpty();

// false
```

<a name="method-join"></a>
#### `join()` {.collection-method}

El método `join` une los valores de la colección con una cadena. Usando el segundo argumento de este método, también puedes especificar cómo debe agregarse el elemento final a la cadena:

```php
collect(['a', 'b', 'c'])->join(', '); // 'a, b, c'
collect(['a', 'b', 'c'])->join(', ', ', and '); // 'a, b, and c'
collect(['a', 'b'])->join(', ', ' and '); // 'a and b'
collect(['a'])->join(', ', ' and '); // 'a'
collect([])->join(', ', ' and '); // ''
```

<a name="method-keyby"></a>
#### `keyBy()` {.collection-method}

El método `keyBy` indexa la colección por la clave dada. Si múltiples elementos tienen la misma clave, solo el último aparecerá en la nueva colección:

```php
$collection = collect([
    ['product_id' => 'prod-100', 'name' => 'Desk'],
    ['product_id' => 'prod-200', 'name' => 'Chair'],
]);

$keyed = $collection->keyBy('product_id');

$keyed->all();

/*
    [
        'prod-100' => ['product_id' => 'prod-100', 'name' => 'Desk'],
        'prod-200' => ['product_id' => 'prod-200', 'name' => 'Chair'],
    ]
*/
```

También puedes pasar un callback al método. El callback debe devolver el valor por el que indexar la colección:

```php
$keyed = $collection->keyBy(function (array $item, int $key) {
    return strtoupper($item['product_id']);
});

$keyed->all();

/*
    [
        'PROD-100' => ['product_id' => 'prod-100', 'name' => 'Desk'],
        'PROD-200' => ['product_id' => 'prod-200', 'name' => 'Chair'],
    ]
*/
```

<a name="method-keys"></a>
#### `keys()` {.collection-method}

El método `keys` devuelve todas las claves de la colección:

```php
$collection = collect([
    'prod-100' => ['product_id' => 'prod-100', 'name' => 'Desk'],
    'prod-200' => ['product_id' => 'prod-200', 'name' => 'Chair'],
]);

$keys = $collection->keys();

$keys->all();

// ['prod-100', 'prod-200']
```

<a name="method-last"></a>
#### `last()` {.collection-method}

El método `last` devuelve el último elemento de la colección que pase una prueba de veracidad dada:

```php
collect([1, 2, 3, 4])->last(function (int $value, int $key) {
    return $value < 3;
});

// 2
```

También puedes llamar al método `last` sin argumentos para obtener el último elemento de la colección. Si la colección está vacía, se devuelve `null`:

```php
collect([1, 2, 3, 4])->last();

// 4
```

<a name="method-lazy"></a>
#### `lazy()` {.collection-method}

El método `lazy` devuelve una nueva instancia de [LazyCollection](#lazy-collections) a partir del arreglo subyacente de elementos:

```php
$lazyCollection = collect([1, 2, 3, 4])->lazy();

$lazyCollection::class;

// Illuminate\Support\LazyCollection

$lazyCollection->all();

// [1, 2, 3, 4]
```

Esto es especialmente útil cuando necesitas realizar transformaciones en una `Collection` enorme que contiene muchos elementos:

```php
$count = $hugeCollection
    ->lazy()
    ->where('country', 'FR')
    ->where('balance', '>', '100')
    ->count();
```

Al convertir la colección en una `LazyCollection`, evitamos tener que asignar una gran cantidad de memoria adicional. Aunque la colección original sigue manteniendo _sus_ valores en memoria, los filtros posteriores no lo harán. Por lo tanto, prácticamente no se asignará memoria adicional al filtrar los resultados de la colección.

<a name="method-macro"></a>
#### `macro()` {.collection-method}

El método estático `macro` te permite agregar métodos a la clase `Collection` en tiempo de ejecución. Consulta la documentación sobre la [ampliación de colecciones](#extending-collections) para obtener más información.

<a name="method-make"></a>
#### `make()` {.collection-method}

El método estático `make` crea una nueva instancia de colección. Consulta la sección [Creación de colecciones](#creating-collections).

```php
use Illuminate\Support\Collection;

$collection = Collection::make([1, 2, 3]);
```

<a name="method-map"></a>
#### `map()` {.collection-method}

El método `map` itera por la colección y pasa cada valor al callback dado. El callback puede modificar el elemento y devolverlo, formando así una nueva colección de elementos modificados:

```php
$collection = collect([1, 2, 3, 4, 5]);

$multiplied = $collection->map(function (int $item, int $key) {
    return $item * 2;
});

$multiplied->all();

// [2, 4, 6, 8, 10]
```

> [!NOTE]
> Al igual que la mayoría de los demás métodos de colección, `map` devuelve una nueva instancia de colección; no modifica la colección en la que se invocó. Si deseas transformar la colección original, usa el método [transform](#method-transform).

<a name="method-mapinto"></a>
#### `mapInto()` {.collection-method}

El método `mapInto()` itera sobre la colección, creando una nueva instancia de la clase dada pasando el valor al constructor:

```php
class Currency
{
    /**
     * Create a new currency instance.
     */
    function __construct(
        public string $code,
    ) {}
}

$collection = collect(['USD', 'EUR', 'GBP']);

$currencies = $collection->mapInto(Currency::class);

$currencies->all();

// [Currency('USD'), Currency('EUR'), Currency('GBP')]
```

<a name="method-mapspread"></a>
#### `mapSpread()` {.collection-method}

El método `mapSpread` itera sobre los elementos de la colección, pasando cada valor de elemento anidado al closure dado. El closure puede modificar el elemento y devolverlo, formando así una nueva colección de elementos modificados:

```php
$collection = collect([0, 1, 2, 3, 4, 5, 6, 7, 8, 9]);

$chunks = $collection->chunk(2);

$sequence = $chunks->mapSpread(function (int $even, int $odd) {
    return $even + $odd;
});

$sequence->all();

// [1, 5, 9, 13, 17]
```

<a name="method-maptogroups"></a>
#### `mapToGroups()` {.collection-method}

El método `mapToGroups` agrupa los elementos de la colección por el closure dado. El closure debe devolver un arreglo asociativo que contenga un solo par clave / valor, formando así una nueva colección de valores agrupados:

```php
$collection = collect([
    [
        'name' => 'John Doe',
        'department' => 'Sales',
    ],
    [
        'name' => 'Jane Doe',
        'department' => 'Sales',
    ],
    [
        'name' => 'Johnny Doe',
        'department' => 'Marketing',
    ]
]);

$grouped = $collection->mapToGroups(function (array $item, int $key) {
    return [$item['department'] => $item['name']];
});

$grouped->all();

/*
    [
        'Sales' => ['John Doe', 'Jane Doe'],
        'Marketing' => ['Johnny Doe'],
    ]
*/

$grouped->get('Sales')->all();

// ['John Doe', 'Jane Doe']
```

<a name="method-mapwithkeys"></a>
#### `mapWithKeys()` {.collection-method}

El método `mapWithKeys` itera por la colección y pasa cada valor al callback dado. El callback debe devolver un arreglo asociativo que contenga un solo par clave / valor:

```php
$collection = collect([
    [
        'name' => 'John',
        'department' => 'Sales',
        'email' => 'john@example.com',
    ],
    [
        'name' => 'Jane',
        'department' => 'Marketing',
        'email' => 'jane@example.com',
    ]
]);

$keyed = $collection->mapWithKeys(function (array $item, int $key) {
    return [$item['email'] => $item['name']];
});

$keyed->all();

/*
    [
        'john@example.com' => 'John',
        'jane@example.com' => 'Jane',
    ]
*/
```

<a name="method-max"></a>
#### `max()` {.collection-method}

El método `max` devuelve el valor máximo de una clave dada:

```php
$max = collect([
    ['foo' => 10],
    ['foo' => 20]
])->max('foo');

// 20

$max = collect([1, 2, 3, 4, 5])->max();

// 5
```

<a name="method-median"></a>
#### `median()` {.collection-method}

El método `median` devuelve el [valor mediano](https://en.wikipedia.org/wiki/Median) de una clave dada:

```php
$median = collect([
    ['foo' => 10],
    ['foo' => 10],
    ['foo' => 20],
    ['foo' => 40]
])->median('foo');

// 15

$median = collect([1, 1, 2, 4])->median();

// 1.5
```

<a name="method-merge"></a>
#### `merge()` {.collection-method}

El método `merge` fusiona el arreglo o la colección dados con la colección original. Si una clave de cadena en los elementos dados coincide con una clave de cadena en la colección original, el valor del elemento dado sobrescribirá el valor de la colección original:

```php
$collection = collect(['product_id' => 1, 'price' => 100]);

$merged = $collection->merge(['price' => 200, 'discount' => false]);

$merged->all();

// ['product_id' => 1, 'price' => 200, 'discount' => false]
```

Si las claves del elemento dado son numéricas, los valores se agregarán al final de la colección:

```php
$collection = collect(['Desk', 'Chair']);

$merged = $collection->merge(['Bookcase', 'Door']);

$merged->all();

// ['Desk', 'Chair', 'Bookcase', 'Door']
```

<a name="method-mergerecursive"></a>
#### `mergeRecursive()` {.collection-method}

El método `mergeRecursive` fusiona el arreglo o la colección dados recursivamente con la colección original. Si una clave de cadena en los elementos dados coincide con una clave de cadena en la colección original, entonces los valores de estas claves se fusionan en un arreglo, y esto se hace recursivamente:

```php
$collection = collect(['product_id' => 1, 'price' => 100]);

$merged = $collection->mergeRecursive([
    'product_id' => 2,
    'price' => 200,
    'discount' => false
]);

$merged->all();

// ['product_id' => [1, 2], 'price' => [100, 200], 'discount' => false]
```

<a name="method-min"></a>
#### `min()` {.collection-method}

El método `min` devuelve el valor mínimo de una clave dada:

```php
$min = collect([
    ['foo' => 10],
    ['foo' => 20]
])->min('foo');

// 10

$min = collect([1, 2, 3, 4, 5])->min();

// 1
```

<a name="method-mode"></a>
#### `mode()` {.collection-method}

El método `mode` devuelve el [valor modal](https://en.wikipedia.org/wiki/Mode_(statistics)) de una clave dada:

```php
$mode = collect([
    ['foo' => 10],
    ['foo' => 10],
    ['foo' => 20],
    ['foo' => 40]
])->mode('foo');

// [10]

$mode = collect([1, 1, 2, 4])->mode();

// [1]

$mode = collect([1, 1, 2, 2])->mode();

// [1, 2]
```

<a name="method-multiply"></a>
#### `multiply()` {.collection-method}

El método `multiply` crea el número especificado de copias de todos los elementos de la colección:

```php
$users = collect([
    ['name' => 'User #1', 'email' => 'user1@example.com'],
    ['name' => 'User #2', 'email' => 'user2@example.com'],
])->multiply(3);

/*
    [
        ['name' => 'User #1', 'email' => 'user1@example.com'],
        ['name' => 'User #2', 'email' => 'user2@example.com'],
        ['name' => 'User #1', 'email' => 'user1@example.com'],
        ['name' => 'User #2', 'email' => 'user2@example.com'],
        ['name' => 'User #1', 'email' => 'user1@example.com'],
        ['name' => 'User #2', 'email' => 'user2@example.com'],
    ]
*/
```

<a name="method-nth"></a>
#### `nth()` {.collection-method}

El método `nth` crea una nueva colección que consiste en cada enésimo elemento:

```php
$collection = collect(['a', 'b', 'c', 'd', 'e', 'f']);

$collection->nth(4);

// ['a', 'e']
```

Opcionalmente, puedes pasar un desplazamiento inicial como segundo argumento:

```php
$collection->nth(4, 1);

// ['b', 'f']
```

<a name="method-only"></a>
#### `only()` {.collection-method}

El método `only` devuelve los elementos de la colección con las claves especificadas:

```php
$collection = collect([
    'product_id' => 1,
    'name' => 'Desk',
    'price' => 100,
    'discount' => false
]);

$filtered = $collection->only(['product_id', 'name']);

$filtered->all();

// ['product_id' => 1, 'name' => 'Desk']
```

Para obtener lo inverso de `only`, consulta el método [except](#method-except).

> [!NOTE]
> El comportamiento de este método se modifica al usar [colecciones de Eloquent](/docs/{{version}}/eloquent-collections#method-only).

<a name="method-pad"></a>
#### `pad()` {.collection-method}

El método `pad` rellenará el arreglo con el valor dado hasta que el arreglo alcance el tamaño especificado. Este método se comporta como la función de PHP [array_pad](https://secure.php.net/manual/en/function.array-pad.php).

Para rellenar hacia la izquierda, debes especificar un tamaño negativo. No se producirá ningún relleno si el valor absoluto del tamaño dado es menor o igual que la longitud del arreglo:

```php
$collection = collect(['A', 'B', 'C']);

$filtered = $collection->pad(5, 0);

$filtered->all();

// ['A', 'B', 'C', 0, 0]

$filtered = $collection->pad(-5, 0);

$filtered->all();

// [0, 0, 'A', 'B', 'C']
```

<a name="method-partition"></a>
#### `partition()` {.collection-method}

El método `partition` se puede combinar con la desestructuración de arreglos de PHP para separar los elementos que pasan una prueba de veracidad dada de los que no la pasan:

```php
$collection = collect([1, 2, 3, 4, 5, 6]);

[$underThree, $equalOrAboveThree] = $collection->partition(function (int $i) {
    return $i < 3;
});

$underThree->all();

// [1, 2]

$equalOrAboveThree->all();

// [3, 4, 5, 6]
```

> [!NOTE]
> El comportamiento de este método se modifica al interactuar con [colecciones de Eloquent](/docs/{{version}}/eloquent-collections#method-partition).

<a name="method-percentage"></a>
#### `percentage()` {.collection-method}

El método `percentage` se puede usar para determinar rápidamente el porcentaje de elementos de la colección que pasan una prueba de veracidad dada:

```php
$collection = collect([1, 1, 2, 2, 2, 3]);

$percentage = $collection->percentage(fn (int $value) => $value === 1);

// 33.33
```

De forma predeterminada, el porcentaje se redondeará a dos decimales. Sin embargo, puedes personalizar este comportamiento proporcionando un segundo argumento al método:

```php
$percentage = $collection->percentage(fn (int $value) => $value === 1, precision: 3);

// 33.333
```

<a name="method-pipe"></a>
#### `pipe()` {.collection-method}

El método `pipe` pasa la colección al closure dado y devuelve el resultado del closure ejecutado:

```php
$collection = collect([1, 2, 3]);

$piped = $collection->pipe(function (Collection $collection) {
    return $collection->sum();
});

// 6
```

<a name="method-pipeinto"></a>
#### `pipeInto()` {.collection-method}

El método `pipeInto` crea una nueva instancia de la clase dada y pasa la colección al constructor:

```php
class ResourceCollection
{
    /**
     * Create a new ResourceCollection instance.
     */
    public function __construct(
        public Collection $collection,
    ) {}
}

$collection = collect([1, 2, 3]);

$resource = $collection->pipeInto(ResourceCollection::class);

$resource->collection->all();

// [1, 2, 3]
```

<a name="method-pipethrough"></a>
#### `pipeThrough()` {.collection-method}

El método `pipeThrough` pasa la colección al arreglo dado de closures y devuelve el resultado de los closures ejecutados:

```php
use Illuminate\Support\Collection;

$collection = collect([1, 2, 3]);

$result = $collection->pipeThrough([
    function (Collection $collection) {
        return $collection->merge([4, 5]);
    },
    function (Collection $collection) {
        return $collection->sum();
    },
]);

// 15
```

<a name="method-pluck"></a>
#### `pluck()` {.collection-method}

El método `pluck` recupera todos los valores de una clave dada:

```php
$collection = collect([
    ['product_id' => 'prod-100', 'name' => 'Desk'],
    ['product_id' => 'prod-200', 'name' => 'Chair'],
]);

$plucked = $collection->pluck('name');

$plucked->all();

// ['Desk', 'Chair']
```

También puedes especificar cómo deseas que se indexe la colección resultante:

```php
$plucked = $collection->pluck('name', 'product_id');

$plucked->all();

// ['prod-100' => 'Desk', 'prod-200' => 'Chair']
```

El método `pluck` también admite recuperar valores anidados usando la notación de «punto»:

```php
$collection = collect([
    [
        'name' => 'Laracon',
        'speakers' => [
            'first_day' => ['Rosa', 'Judith'],
        ],
    ],
    [
        'name' => 'VueConf',
        'speakers' => [
            'first_day' => ['Abigail', 'Joey'],
        ],
    ],
]);

$plucked = $collection->pluck('speakers.first_day');

$plucked->all();

// [['Rosa', 'Judith'], ['Abigail', 'Joey']]
```

Si existen claves duplicadas, el último elemento coincidente se insertará en la colección extraída:

```php
$collection = collect([
    ['brand' => 'Tesla',  'color' => 'red'],
    ['brand' => 'Pagani', 'color' => 'white'],
    ['brand' => 'Tesla',  'color' => 'black'],
    ['brand' => 'Pagani', 'color' => 'orange'],
]);

$plucked = $collection->pluck('color', 'brand');

$plucked->all();

// ['Tesla' => 'black', 'Pagani' => 'orange']
```

<a name="method-pop"></a>
#### `pop()` {.collection-method}

El método `pop` elimina y devuelve el último elemento de la colección. Si la colección está vacía, se devolverá `null`:

```php
$collection = collect([1, 2, 3, 4, 5]);

$collection->pop();

// 5

$collection->all();

// [1, 2, 3, 4]
```

Puedes pasar un entero al método `pop` para eliminar y devolver múltiples elementos del final de una colección:

```php
$collection = collect([1, 2, 3, 4, 5]);

$collection->pop(3);

// collect([5, 4, 3])

$collection->all();

// [1, 2]
```

<a name="method-prepend"></a>
#### `prepend()` {.collection-method}

El método `prepend` agrega un elemento al principio de la colección:

```php
$collection = collect([1, 2, 3, 4, 5]);

$collection->prepend(0);

$collection->all();

// [0, 1, 2, 3, 4, 5]
```

También puedes pasar un segundo argumento para especificar la clave del elemento agregado al principio:

```php
$collection = collect(['one' => 1, 'two' => 2]);

$collection->prepend(0, 'zero');

$collection->all();

// ['zero' => 0, 'one' => 1, 'two' => 2]
```

<a name="method-pull"></a>
#### `pull()` {.collection-method}

El método `pull` elimina y devuelve un elemento de la colección por su clave:

```php
$collection = collect(['product_id' => 'prod-100', 'name' => 'Desk']);

$collection->pull('name');

// 'Desk'

$collection->all();

// ['product_id' => 'prod-100']
```

<a name="method-push"></a>
#### `push()` {.collection-method}

El método `push` agrega un elemento al final de la colección:

```php
$collection = collect([1, 2, 3, 4]);

$collection->push(5);

$collection->all();

// [1, 2, 3, 4, 5]
```

También puedes proporcionar múltiples elementos para agregar al final de la colección:

```php
$collection = collect([1, 2, 3, 4]);

$collection->push(5, 6, 7);

$collection->all();

// [1, 2, 3, 4, 5, 6, 7]
```

<a name="method-put"></a>
#### `put()` {.collection-method}

El método `put` establece la clave y el valor dados en la colección:

```php
$collection = collect(['product_id' => 1, 'name' => 'Desk']);

$collection->put('price', 100);

$collection->all();

// ['product_id' => 1, 'name' => 'Desk', 'price' => 100]
```

<a name="method-random"></a>
#### `random()` {.collection-method}

El método `random` devuelve un elemento aleatorio de la colección:

```php
$collection = collect([1, 2, 3, 4, 5]);

$collection->random();

// 4 - (retrieved randomly)
```

Puedes pasar un entero a `random` para especificar cuántos elementos deseas recuperar aleatoriamente. Una colección de elementos siempre se devuelve cuando pasas explícitamente el número de elementos que deseas recibir:

```php
$random = $collection->random(3);

$random->all();

// [2, 4, 5] - (retrieved randomly)
```

Si la instancia de colección tiene menos elementos de los solicitados, el método `random` lanzará una `InvalidArgumentException`.

El método `random` también acepta un closure, que recibirá la instancia de colección actual:

```php
use Illuminate\Support\Collection;

$random = $collection->random(fn (Collection $items) => min(10, count($items)));

$random->all();

// [1, 2, 3, 4, 5] - (retrieved randomly)
```

<a name="method-range"></a>
#### `range()` {.collection-method}

El método `range` devuelve una colección que contiene enteros entre el rango especificado:

```php
$collection = collect()->range(3, 6);

$collection->all();

// [3, 4, 5, 6]
```

<a name="method-reduce"></a>
#### `reduce()` {.collection-method}

El método `reduce` reduce la colección a un solo valor, pasando el resultado de cada iteración a la iteración siguiente:

```php
$collection = collect([1, 2, 3]);

$total = $collection->reduce(function (?int $carry, int $item) {
    return $carry + $item;
});

// 6
```

El valor de `$carry` en la primera iteración es `null`; sin embargo, puedes especificar su valor inicial pasando un segundo argumento a `reduce`:

```php
$collection->reduce(function (int $carry, int $item) {
    return $carry + $item;
}, 4);

// 10
```

El método `reduce` también pasa las claves del arreglo al callback dado:

```php
$collection = collect([
    'usd' => 1400,
    'gbp' => 1200,
    'eur' => 1000,
]);

$ratio = [
    'usd' => 1,
    'gbp' => 1.37,
    'eur' => 1.22,
];

$collection->reduce(function (int $carry, int $value, string $key) use ($ratio) {
    return $carry + ($value * $ratio[$key]);
}, 0);

// 4264
```

<a name="method-reduce-into"></a>
#### `reduceInto()` {.collection-method}

El método `reduceInto` reduce la colección a un solo valor mutando el valor inicial dado. A diferencia del método `reduce`, el callback dado no necesita devolver el valor acumulado:

```php
class OrderStats
{
    public int $total = 0;

    public int $count = 0;
}

$orders = collect([
    ['amount' => 100],
    ['amount' => 250],
    ['amount' => 50],
]);

$stats = $orders->reduceInto(new OrderStats, function (OrderStats $stats, array $order) {
    $stats->total += $order['amount'];
    $stats->count++;
});

$stats->total;

// 400
```

Al reducir a un escalar o arreglo, debes aceptarlo por referencia en el callback para que tus mutaciones se apliquen al valor original:

```php
$collection = collect([1, 2, 3, 4, 5]);

$even = $collection->reduceInto([], function (array &$result, int $value) {
    if ($value % 2 === 0) {
        $result[] = $value;
    }
});

// [2, 4]
```

<a name="method-reduce-spread"></a>
#### `reduceSpread()` {.collection-method}

El método `reduceSpread` reduce la colección a un arreglo de valores, pasando los resultados de cada iteración a la iteración siguiente. Este método es similar al método `reduce`; sin embargo, puede aceptar múltiples valores iniciales:

```php
[$creditsRemaining, $batch] = Image::where('status', 'unprocessed')
    ->get()
    ->reduceSpread(function (int $creditsRemaining, Collection $batch, Image $image) {
        if ($creditsRemaining >= $image->creditsRequired()) {
            $batch->push($image);

            $creditsRemaining -= $image->creditsRequired();
        }

        return [$creditsRemaining, $batch];
    }, $creditsAvailable, collect());
```

<a name="method-reject"></a>
#### `reject()` {.collection-method}

El método `reject` filtra la colección usando el closure dado. El closure debe devolver `true` si el elemento debe eliminarse de la colección resultante:

```php
$collection = collect([1, 2, 3, 4]);

$filtered = $collection->reject(function (int $value, int $key) {
    return $value > 2;
});

$filtered->all();

// [1, 2]
```

Para obtener lo inverso del método `reject`, consulta el método [filter](#method-filter).

<a name="method-replace"></a>
#### `replace()` {.collection-method}

El método `replace` se comporta de manera similar a `merge`; sin embargo, además de sobrescribir elementos coincidentes que tengan claves de cadena, el método `replace` también sobrescribirá elementos de la colección que tengan claves numéricas coincidentes:

```php
$collection = collect(['Taylor', 'Abigail', 'James']);

$replaced = $collection->replace([1 => 'Victoria', 3 => 'Finn']);

$replaced->all();

// ['Taylor', 'Victoria', 'James', 'Finn']
```

<a name="method-replacerecursive"></a>
#### `replaceRecursive()` {.collection-method}

El método `replaceRecursive` se comporta de manera similar a `replace`, pero recurrirá en los arreglos y aplicará el mismo proceso de reemplazo a los valores internos:

```php
$collection = collect([
    'Taylor',
    'Abigail',
    [
        'James',
        'Victoria',
        'Finn'
    ]
]);

$replaced = $collection->replaceRecursive([
    'Charlie',
    2 => [1 => 'King']
]);

$replaced->all();

// ['Charlie', 'Abigail', ['James', 'King', 'Finn']]
```

<a name="method-reverse"></a>
#### `reverse()` {.collection-method}

El método `reverse` invierte el orden de los elementos de la colección, conservando las claves originales:

```php
$collection = collect(['a', 'b', 'c', 'd', 'e']);

$reversed = $collection->reverse();

$reversed->all();

/*
    [
        4 => 'e',
        3 => 'd',
        2 => 'c',
        1 => 'b',
        0 => 'a',
    ]
*/
```

<a name="method-search"></a>
#### `search()` {.collection-method}

El método `search` busca el valor dado en la colección y devuelve su clave si se encuentra. Si el elemento no se encuentra, se devuelve `false`:

```php
$collection = collect([2, 4, 6, 8]);

$collection->search(4);

// 1
```

La búsqueda se realiza usando una comparación «laxa», lo que significa que una cadena con un valor entero se considerará igual a un entero del mismo valor. Para usar una comparación «estricta», pasa `true` como segundo argumento del método:

```php
collect([2, 4, 6, 8])->search('4', strict: true);

// false
```

Alternativamente, puedes proporcionar tu propio closure para buscar el primer elemento que pase una prueba de veracidad dada:

```php
collect([2, 4, 6, 8])->search(function (int $item, int $key) {
    return $item > 5;
});

// 2
```

<a name="method-select"></a>
#### `select()` {.collection-method}

El método `select` selecciona las claves dadas de la colección, de manera similar a una sentencia SQL `SELECT`:

```php
$users = collect([
    ['name' => 'Taylor Otwell', 'role' => 'Developer', 'status' => 'active'],
    ['name' => 'Victoria Faith', 'role' => 'Researcher', 'status' => 'active'],
]);

$users->select(['name', 'role']);

/*
    [
        ['name' => 'Taylor Otwell', 'role' => 'Developer'],
        ['name' => 'Victoria Faith', 'role' => 'Researcher'],
    ],
*/
```

<a name="method-shift"></a>
#### `shift()` {.collection-method}

El método `shift` elimina y devuelve el primer elemento de la colección:

```php
$collection = collect([1, 2, 3, 4, 5]);

$collection->shift();

// 1

$collection->all();

// [2, 3, 4, 5]
```

Puedes pasar un entero al método `shift` para eliminar y devolver múltiples elementos del principio de una colección:

```php
$collection = collect([1, 2, 3, 4, 5]);

$collection->shift(3);

// collect([1, 2, 3])

$collection->all();

// [4, 5]
```

<a name="method-shuffle"></a>
#### `shuffle()` {.collection-method}

El método `shuffle` mezcla aleatoriamente los elementos de la colección:

```php
$collection = collect([1, 2, 3, 4, 5]);

$shuffled = $collection->shuffle();

$shuffled->all();

// [3, 2, 5, 1, 4] - (generated randomly)
```

<a name="method-skip"></a>
#### `skip()` {.collection-method}

El método `skip` devuelve una nueva colección, con el número dado de elementos eliminados del principio de la colección:

```php
$collection = collect([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);

$collection = $collection->skip(4);

$collection->all();

// [5, 6, 7, 8, 9, 10]
```

<a name="method-skipuntil"></a>
#### `skipUntil()` {.collection-method}

El método `skipUntil` omite elementos de la colección mientras el callback dado devuelva `false`. Una vez que el callback devuelva `true`, todos los elementos restantes de la colección se devolverán como una nueva colección:

```php
$collection = collect([1, 2, 3, 4]);

$subset = $collection->skipUntil(function (int $item) {
    return $item >= 3;
});

$subset->all();

// [3, 4]
```

También puedes pasar un valor simple al método `skipUntil` para omitir todos los elementos hasta que se encuentre el valor dado:

```php
$collection = collect([1, 2, 3, 4]);

$subset = $collection->skipUntil(3);

$subset->all();

// [3, 4]
```

> [!WARNING]
> Si el valor dado no se encuentra o el callback nunca devuelve `true`, el método `skipUntil` devolverá una colección vacía.

<a name="method-skipwhile"></a>
#### `skipWhile()` {.collection-method}

El método `skipWhile` omite elementos de la colección mientras el callback dado devuelva `true`. Una vez que el callback devuelva `false`, todos los elementos restantes de la colección se devolverán como una nueva colección:

```php
$collection = collect([1, 2, 3, 4]);

$subset = $collection->skipWhile(function (int $item) {
    return $item <= 3;
});

$subset->all();

// [4]
```

> [!WARNING]
> Si el callback nunca devuelve `false`, el método `skipWhile` devolverá una colección vacía.

<a name="method-slice"></a>
#### `slice()` {.collection-method}

El método `slice` devuelve una porción de la colección que comienza en el índice dado:

```php
$collection = collect([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);

$slice = $collection->slice(4);

$slice->all();

// [5, 6, 7, 8, 9, 10]
```

Si deseas limitar el tamaño de la porción devuelta, pasa el tamaño deseado como segundo argumento del método:

```php
$slice = $collection->slice(4, 2);

$slice->all();

// [5, 6]
```

La porción devuelta conservará las claves de forma predeterminada. Si no deseas conservar las claves originales, puedes usar el método [values](#method-values) para reindexarlas.

<a name="method-sliding"></a>
#### `sliding()` {.collection-method}

El método `sliding` devuelve una nueva colección de fragmentos que representan una vista de «ventana deslizante» de los elementos de la colección:

```php
$collection = collect([1, 2, 3, 4, 5]);

$chunks = $collection->sliding(2);

$chunks->toArray();

// [[1, 2], [2, 3], [3, 4], [4, 5]]
```

Esto es especialmente útil junto con el método [eachSpread](#method-eachspread):

```php
$transactions->sliding(2)->eachSpread(function ($previous, $current) {
    $current->total = $previous->total + $current->amount;
});
```

Opcionalmente, puedes pasar un segundo valor de «paso», que determina la distancia entre el primer elemento de cada fragmento:

```php
$collection = collect([1, 2, 3, 4, 5]);

$chunks = $collection->sliding(3, step: 2);

$chunks->toArray();

// [[1, 2, 3], [3, 4, 5]]
```

<a name="method-sole"></a>
#### `sole()` {.collection-method}

El método `sole` devuelve el primer elemento de la colección que pase una prueba de veracidad dada, pero solo si la prueba de veracidad coincide con un solo elemento:

```php
collect([1, 2, 3, 4])->sole(function (int $value, int $key) {
    return $value === 2;
});

// 2
```

También puedes pasar un par clave / valor al método `sole`, que devolverá el primer elemento de la colección que coincida con el par dado, pero solo si coincide exactamente un elemento:

```php
$collection = collect([
    ['product' => 'Desk', 'price' => 200],
    ['product' => 'Chair', 'price' => 100],
]);

$collection->sole('product', 'Chair');

// ['product' => 'Chair', 'price' => 100]
```

Alternativamente, también puedes llamar al método `sole` sin argumento para obtener el primer elemento de la colección si hay un solo elemento:

```php
$collection = collect([
    ['product' => 'Desk', 'price' => 200],
]);

$collection->sole();

// ['product' => 'Desk', 'price' => 200]
```

Si no hay elementos en la colección que el método `sole` deba devolver, se lanzará una excepción `\Illuminate\Support\ItemNotFoundException`. Si hay más de un elemento que deba devolverse, se lanzará una `\Illuminate\Support\MultipleItemsFoundException`.

<a name="method-some"></a>
#### `some()` {.collection-method}

Alias del método [contains](#method-contains).

<a name="method-sort"></a>
#### `sort()` {.collection-method}

El método `sort` ordena la colección. La colección ordenada conserva las claves originales del arreglo, por lo que en el siguiente ejemplo usaremos el método [values](#method-values) para restablecer las claves a índices numerados consecutivamente:

```php
$collection = collect([5, 3, 1, 2, 4]);

$sorted = $collection->sort();

$sorted->values()->all();

// [1, 2, 3, 4, 5]
```

Si tus necesidades de ordenación son más avanzadas, puedes pasar un callback a `sort` con tu propio algoritmo. Consulta la documentación de PHP sobre [uasort](https://secure.php.net/manual/en/function.uasort.php#refsect1-function.uasort-parameters), que es lo que utiliza internamente el método `sort` de la colección.

> [!NOTE]
> Si necesitas ordenar una colección de arreglos u objetos anidados, consulta los métodos [sortBy](#method-sortby) y [sortByDesc](#method-sortbydesc).

<a name="method-sortby"></a>
#### `sortBy()` {.collection-method}

El método `sortBy` ordena la colección por la clave dada. La colección ordenada conserva las claves originales del arreglo, por lo que en el siguiente ejemplo usaremos el método [values](#method-values) para restablecer las claves a índices numerados consecutivamente:

```php
$collection = collect([
    ['name' => 'Desk', 'price' => 200],
    ['name' => 'Chair', 'price' => 100],
    ['name' => 'Bookcase', 'price' => 150],
]);

$sorted = $collection->sortBy('price');

$sorted->values()->all();

/*
    [
        ['name' => 'Chair', 'price' => 100],
        ['name' => 'Bookcase', 'price' => 150],
        ['name' => 'Desk', 'price' => 200],
    ]
*/
```

El método `sortBy` acepta [marcas de ordenación](https://www.php.net/manual/en/function.sort.php) como su segundo argumento:

```php
$collection = collect([
    ['title' => 'Item 1'],
    ['title' => 'Item 12'],
    ['title' => 'Item 3'],
]);

$sorted = $collection->sortBy('title', SORT_NATURAL);

$sorted->values()->all();

/*
    [
        ['title' => 'Item 1'],
        ['title' => 'Item 3'],
        ['title' => 'Item 12'],
    ]
*/
```

Alternativamente, puedes pasar tu propio closure para determinar cómo ordenar los valores de la colección:

```php
$collection = collect([
    ['name' => 'Desk', 'colors' => ['Black', 'Mahogany']],
    ['name' => 'Chair', 'colors' => ['Black']],
    ['name' => 'Bookcase', 'colors' => ['Red', 'Beige', 'Brown']],
]);

$sorted = $collection->sortBy(function (array $product, int $key) {
    return count($product['colors']);
});

$sorted->values()->all();

/*
    [
        ['name' => 'Chair', 'colors' => ['Black']],
        ['name' => 'Desk', 'colors' => ['Black', 'Mahogany']],
        ['name' => 'Bookcase', 'colors' => ['Red', 'Beige', 'Brown']],
    ]
*/
```

Si deseas ordenar tu colección por múltiples atributos, puedes pasar un arreglo de operaciones de ordenación al método `sortBy`. Cada operación de ordenación debe ser un arreglo formado por el atributo por el que deseas ordenar y la dirección de la ordenación deseada:

```php
$collection = collect([
    ['name' => 'Taylor Otwell', 'age' => 34],
    ['name' => 'Abigail Otwell', 'age' => 30],
    ['name' => 'Taylor Otwell', 'age' => 36],
    ['name' => 'Abigail Otwell', 'age' => 32],
]);

$sorted = $collection->sortBy([
    ['name', 'asc'],
    ['age', 'desc'],
]);

$sorted->values()->all();

/*
    [
        ['name' => 'Abigail Otwell', 'age' => 32],
        ['name' => 'Abigail Otwell', 'age' => 30],
        ['name' => 'Taylor Otwell', 'age' => 36],
        ['name' => 'Taylor Otwell', 'age' => 34],
    ]
*/
```

Al ordenar una colección por múltiples atributos, también puedes proporcionar closures que definan cada operación de ordenación:

```php
$collection = collect([
    ['name' => 'Taylor Otwell', 'age' => 34],
    ['name' => 'Abigail Otwell', 'age' => 30],
    ['name' => 'Taylor Otwell', 'age' => 36],
    ['name' => 'Abigail Otwell', 'age' => 32],
]);

$sorted = $collection->sortBy([
    fn (array $a, array $b) => $a['name'] <=> $b['name'],
    fn (array $a, array $b) => $b['age'] <=> $a['age'],
]);

$sorted->values()->all();

/*
    [
        ['name' => 'Abigail Otwell', 'age' => 32],
        ['name' => 'Abigail Otwell', 'age' => 30],
        ['name' => 'Taylor Otwell', 'age' => 36],
        ['name' => 'Taylor Otwell', 'age' => 34],
    ]
*/
```

<a name="method-sortbydesc"></a>
#### `sortByDesc()` {.collection-method}

Este método tiene la misma firma que el método [sortBy](#method-sortby), pero ordenará la colección en el orden opuesto.

<a name="method-sortdesc"></a>
#### `sortDesc()` {.collection-method}

Este método ordenará la colección en el orden opuesto al método [sort](#method-sort):

```php
$collection = collect([5, 3, 1, 2, 4]);

$sorted = $collection->sortDesc();

$sorted->values()->all();

// [5, 4, 3, 2, 1]
```

A diferencia de `sort`, no puedes pasar un closure a `sortDesc`. En su lugar, debes usar el método [sort](#method-sort) e invertir tu comparación.

<a name="method-sortkeys"></a>
#### `sortKeys()` {.collection-method}

El método `sortKeys` ordena la colección por las claves del arreglo asociativo subyacente:

```php
$collection = collect([
    'id' => 22345,
    'first' => 'John',
    'last' => 'Doe',
]);

$sorted = $collection->sortKeys();

$sorted->all();

/*
    [
        'first' => 'John',
        'id' => 22345,
        'last' => 'Doe',
    ]
*/
```

<a name="method-sortkeysdesc"></a>
#### `sortKeysDesc()` {.collection-method}

Este método tiene la misma firma que el método [sortKeys](#method-sortkeys), pero ordenará la colección en el orden opuesto.

<a name="method-sortkeysusing"></a>
#### `sortKeysUsing()` {.collection-method}

El método `sortKeysUsing` ordena la colección por las claves del arreglo asociativo subyacente usando un callback:

```php
$collection = collect([
    'ID' => 22345,
    'first' => 'John',
    'last' => 'Doe',
]);

$sorted = $collection->sortKeysUsing('strnatcasecmp');

$sorted->all();

/*
    [
        'first' => 'John',
        'ID' => 22345,
        'last' => 'Doe',
    ]
*/
```

El callback debe ser una función de comparación que devuelva un entero menor que, igual a o mayor que cero. Para obtener más información, consulta la documentación de PHP sobre [uksort](https://www.php.net/manual/en/function.uksort.php#refsect1-function.uksort-parameters), que es la función de PHP que el método `sortKeysUsing` utiliza internamente.

<a name="method-splice"></a>
#### `splice()` {.collection-method}

El método `splice` elimina y devuelve una porción de elementos que comienza en el índice especificado:

```php
$collection = collect([1, 2, 3, 4, 5]);

$chunk = $collection->splice(2);

$chunk->all();

// [3, 4, 5]

$collection->all();

// [1, 2]
```

Puedes pasar un segundo argumento para limitar el tamaño de la colección resultante:

```php
$collection = collect([1, 2, 3, 4, 5]);

$chunk = $collection->splice(2, 1);

$chunk->all();

// [3]

$collection->all();

// [1, 2, 4, 5]
```

Además, puedes pasar un tercer argumento que contenga los nuevos elementos para reemplazar los elementos eliminados de la colección:

```php
$collection = collect([1, 2, 3, 4, 5]);

$chunk = $collection->splice(2, 1, [10, 11]);

$chunk->all();

// [3]

$collection->all();

// [1, 2, 10, 11, 4, 5]
```

<a name="method-split"></a>
#### `split()` {.collection-method}

El método `split` divide una colección en el número dado de grupos:

```php
$collection = collect([1, 2, 3, 4, 5]);

$groups = $collection->split(3);

$groups->all();

// [[1, 2], [3, 4], [5]]
```

<a name="method-splitin"></a>
#### `splitIn()` {.collection-method}

El método `splitIn` divide una colección en el número dado de grupos, llenando completamente los grupos no terminales antes de asignar el resto al grupo final:

```php
$collection = collect([1, 2, 3, 4, 5, 6, 7, 8, 9, 10]);

$groups = $collection->splitIn(3);

$groups->all();

// [[1, 2, 3, 4], [5, 6, 7, 8], [9, 10]]
```

<a name="method-sum"></a>
#### `sum()` {.collection-method}

El método `sum` devuelve la suma de todos los elementos de la colección:

```php
collect([1, 2, 3, 4, 5])->sum();

// 15
```

Si la colección contiene arreglos u objetos anidados, debes pasar una clave que se usará para determinar qué valores sumar:

```php
$collection = collect([
    ['name' => 'JavaScript: The Good Parts', 'pages' => 176],
    ['name' => 'JavaScript: The Definitive Guide', 'pages' => 1096],
]);

$collection->sum('pages');

// 1272
```

Además, puedes pasar tu propio closure para determinar qué valores de la colección sumar:

```php
$collection = collect([
    ['name' => 'Chair', 'colors' => ['Black']],
    ['name' => 'Desk', 'colors' => ['Black', 'Mahogany']],
    ['name' => 'Bookcase', 'colors' => ['Red', 'Beige', 'Brown']],
]);

$collection->sum(function (array $product) {
    return count($product['colors']);
});

// 6
```

<a name="method-take"></a>
#### `take()` {.collection-method}

El método `take` devuelve una nueva colección con el número especificado de elementos:

```php
$collection = collect([0, 1, 2, 3, 4, 5]);

$chunk = $collection->take(3);

$chunk->all();

// [0, 1, 2]
```

También puedes pasar un entero negativo para tomar el número especificado de elementos desde el final de la colección:

```php
$collection = collect([0, 1, 2, 3, 4, 5]);

$chunk = $collection->take(-2);

$chunk->all();

// [4, 5]
```

<a name="method-takeuntil"></a>
#### `takeUntil()` {.collection-method}

El método `takeUntil` devuelve elementos de la colección hasta que el callback dado devuelva `true`:

```php
$collection = collect([1, 2, 3, 4]);

$subset = $collection->takeUntil(function (int $item) {
    return $item >= 3;
});

$subset->all();

// [1, 2]
```

También puedes pasar un valor simple al método `takeUntil` para obtener los elementos hasta que se encuentre el valor dado:

```php
$collection = collect([1, 2, 3, 4]);

$subset = $collection->takeUntil(3);

$subset->all();

// [1, 2]
```

> [!WARNING]
> Si el valor dado no se encuentra o el callback nunca devuelve `true`, el método `takeUntil` devolverá todos los elementos de la colección.

<a name="method-takewhile"></a>
#### `takeWhile()` {.collection-method}

El método `takeWhile` devuelve elementos de la colección hasta que el callback dado devuelva `false`:

```php
$collection = collect([1, 2, 3, 4]);

$subset = $collection->takeWhile(function (int $item) {
    return $item < 3;
});

$subset->all();

// [1, 2]
```

> [!WARNING]
> Si el callback nunca devuelve `false`, el método `takeWhile` devolverá todos los elementos de la colección.

<a name="method-tap"></a>
#### `tap()` {.collection-method}

El método `tap` pasa la colección al callback dado, lo que te permite «tocar» la colección en un punto específico y hacer algo con los elementos sin afectar a la colección misma. Luego, el método `tap` devuelve la colección:

```php
collect([2, 4, 3, 1, 5])
    ->sort()
    ->tap(function (Collection $collection) {
        Log::debug('Values after sorting', $collection->values()->all());
    })
    ->shift();

// 1
```

<a name="method-times"></a>
#### `times()` {.collection-method}

El método estático `times` crea una nueva colección invocando el closure dado un número especificado de veces:

```php
$collection = Collection::times(10, function (int $number) {
    return $number * 9;
});

$collection->all();

// [9, 18, 27, 36, 45, 54, 63, 72, 81, 90]
```

<a name="method-toarray"></a>
#### `toArray()` {.collection-method}

El método `toArray` convierte la colección en un `array` plano de PHP. Si los valores de la colección son modelos de [Eloquent](/docs/{{version}}/eloquent), los modelos también se convertirán en arreglos:

```php
$collection = collect(['name' => 'Desk', 'price' => 200]);

$collection->toArray();

// ['name' => 'Desk', 'price' => 200]
```

> [!WARNING]
> `toArray` también convierte todos los objetos anidados de la colección que sean una instancia de `Arrayable` en un arreglo. Si deseas obtener el arreglo sin procesar subyacente a la colección, usa en su lugar el método [all](#method-all).

<a name="method-tojson"></a>
#### `toJson()` {.collection-method}

El método `toJson` convierte la colección en una cadena serializada en JSON:

```php
$collection = collect(['name' => 'Desk', 'price' => 200]);

$collection->toJson();

// '{"name":"Desk","price":200}'
```

<a name="method-to-pretty-json"></a>
#### `toPrettyJson()` {.collection-method}

El método `toPrettyJson` convierte la colección en una cadena JSON con formato usando la opción `JSON_PRETTY_PRINT`:

```php
$collection = collect(['name' => 'Desk', 'price' => 200]);

$collection->toPrettyJson();
```

<a name="method-transform"></a>
#### `transform()` {.collection-method}

El método `transform` itera sobre la colección y llama al callback dado con cada elemento de la colección. Los elementos de la colección serán reemplazados por los valores devueltos por el callback:

```php
$collection = collect([1, 2, 3, 4, 5]);

$collection->transform(function (int $item, int $key) {
    return $item * 2;
});

$collection->all();

// [2, 4, 6, 8, 10]
```

> [!WARNING]
> A diferencia de la mayoría de los demás métodos de colección, `transform` modifica la colección misma. Si deseas crear una nueva colección en su lugar, usa el método [map](#method-map).

<a name="method-undot"></a>
#### `undot()` {.collection-method}

El método `undot` expande una colección unidimensional que usa la notación de «punto» en una colección multidimensional:

```php
$person = collect([
    'name.first_name' => 'Marie',
    'name.last_name' => 'Valentine',
    'address.line_1' => '2992 Eagle Drive',
    'address.line_2' => '',
    'address.suburb' => 'Detroit',
    'address.state' => 'MI',
    'address.postcode' => '48219'
]);

$person = $person->undot();

$person->toArray();

/*
    [
        "name" => [
            "first_name" => "Marie",
            "last_name" => "Valentine",
        ],
        "address" => [
            "line_1" => "2992 Eagle Drive",
            "line_2" => "",
            "suburb" => "Detroit",
            "state" => "MI",
            "postcode" => "48219",
        ],
    ]
*/
```

<a name="method-union"></a>
#### `union()` {.collection-method}

El método `union` agrega el arreglo dado a la colección. Si el arreglo dado contiene claves que ya están en la colección original, se preferirán los valores de la colección original:

```php
$collection = collect([1 => ['a'], 2 => ['b']]);

$union = $collection->union([3 => ['c'], 1 => ['d']]);

$union->all();

// [1 => ['a'], 2 => ['b'], 3 => ['c']]
```

<a name="method-unique"></a>
#### `unique()` {.collection-method}

El método `unique` devuelve todos los elementos únicos de la colección. La colección devuelta conserva las claves originales del arreglo, por lo que en el siguiente ejemplo usaremos el método [values](#method-values) para restablecer las claves a índices numerados consecutivamente:

```php
$collection = collect([1, 1, 2, 2, 3, 4, 2]);

$unique = $collection->unique();

$unique->values()->all();

// [1, 2, 3, 4]
```

Al trabajar con arreglos u objetos anidados, puedes especificar la clave usada para determinar la unicidad:

```php
$collection = collect([
    ['name' => 'iPhone 6', 'brand' => 'Apple', 'type' => 'phone'],
    ['name' => 'iPhone 5', 'brand' => 'Apple', 'type' => 'phone'],
    ['name' => 'Apple Watch', 'brand' => 'Apple', 'type' => 'watch'],
    ['name' => 'Galaxy S6', 'brand' => 'Samsung', 'type' => 'phone'],
    ['name' => 'Galaxy Gear', 'brand' => 'Samsung', 'type' => 'watch'],
]);

$unique = $collection->unique('brand');

$unique->values()->all();

/*
    [
        ['name' => 'iPhone 6', 'brand' => 'Apple', 'type' => 'phone'],
        ['name' => 'Galaxy S6', 'brand' => 'Samsung', 'type' => 'phone'],
    ]
*/
```

Por último, también puedes pasar tu propio closure al método `unique` para especificar qué valor debe determinar la unicidad de un elemento:

```php
$unique = $collection->unique(function (array $item) {
    return $item['brand'].$item['type'];
});

$unique->values()->all();

/*
    [
        ['name' => 'iPhone 6', 'brand' => 'Apple', 'type' => 'phone'],
        ['name' => 'Apple Watch', 'brand' => 'Apple', 'type' => 'watch'],
        ['name' => 'Galaxy S6', 'brand' => 'Samsung', 'type' => 'phone'],
        ['name' => 'Galaxy Gear', 'brand' => 'Samsung', 'type' => 'watch'],
    ]
*/
```

El método `unique` usa comparaciones «laxas» al comprobar los valores de los elementos, lo que significa que una cadena con un valor entero se considerará igual a un entero del mismo valor. Usa el método [uniqueStrict](#method-uniquestrict) para filtrar usando comparaciones «estrictas».

> [!NOTE]
> El comportamiento de este método se modifica al usar [colecciones de Eloquent](/docs/{{version}}/eloquent-collections#method-unique).

<a name="method-uniquestrict"></a>
#### `uniqueStrict()` {.collection-method}

Este método tiene la misma firma que el método [unique](#method-unique); sin embargo, todos los valores se comparan usando comparaciones «estrictas».

<a name="method-unless"></a>
#### `unless()` {.collection-method}

El método `unless` ejecutará el callback dado a menos que el primer argumento dado al método se evalúe como `true`. La instancia de colección y el primer argumento dado al método `unless` se proporcionarán al closure:

```php
$collection = collect([1, 2, 3]);

$collection->unless(true, function (Collection $collection, bool $value) {
    return $collection->push(4);
});

$collection->unless(false, function (Collection $collection, bool $value) {
    return $collection->push(5);
});

$collection->all();

// [1, 2, 3, 5]
```

Se puede pasar un segundo callback al método `unless`. El segundo callback se ejecutará cuando el primer argumento dado al método `unless` se evalúe como `true`:

```php
$collection = collect([1, 2, 3]);

$collection->unless(true, function (Collection $collection, bool $value) {
    return $collection->push(4);
}, function (Collection $collection, bool $value) {
    return $collection->push(5);
});

$collection->all();

// [1, 2, 3, 5]
```

Para obtener lo inverso de `unless`, consulta el método [when](#method-when).

<a name="method-unlessempty"></a>
#### `unlessEmpty()` {.collection-method}

Alias del método [whenNotEmpty](#method-whennotempty).

<a name="method-unlessnotempty"></a>
#### `unlessNotEmpty()` {.collection-method}

Alias del método [whenEmpty](#method-whenempty).

<a name="method-unwrap"></a>
#### `unwrap()` {.collection-method}

El método estático `unwrap` devuelve los elementos subyacentes de la colección a partir del valor dado cuando corresponda:

```php
Collection::unwrap(collect('John Doe'));

// ['John Doe']

Collection::unwrap(['John Doe']);

// ['John Doe']

Collection::unwrap('John Doe');

// 'John Doe'
```

<a name="method-value"></a>
#### `value()` {.collection-method}

El método `value` recupera un valor dado del primer elemento de la colección:

```php
$collection = collect([
    ['product' => 'Desk', 'price' => 200],
    ['product' => 'Speaker', 'price' => 400],
]);

$value = $collection->value('price');

// 200
```

<a name="method-values"></a>
#### `values()` {.collection-method}

El método `values` devuelve una nueva colección con las claves restablecidas a enteros consecutivos:

```php
$collection = collect([
    10 => ['product' => 'Desk', 'price' => 200],
    11 => ['product' => 'Speaker', 'price' => 400],
]);

$values = $collection->values();

$values->all();

/*
    [
        0 => ['product' => 'Desk', 'price' => 200],
        1 => ['product' => 'Speaker', 'price' => 400],
    ]
*/
```

<a name="method-when"></a>
#### `when()` {.collection-method}

El método `when` ejecutará el callback dado cuando el primer argumento dado al método se evalúe como `true`. La instancia de colección y el primer argumento dado al método `when` se proporcionarán al closure:

```php
$collection = collect([1, 2, 3]);

$collection->when(true, function (Collection $collection, bool $value) {
    return $collection->push(4);
});

$collection->when(false, function (Collection $collection, bool $value) {
    return $collection->push(5);
});

$collection->all();

// [1, 2, 3, 4]
```

Se puede pasar un segundo callback al método `when`. El segundo callback se ejecutará cuando el primer argumento dado al método `when` se evalúe como `false`:

```php
$collection = collect([1, 2, 3]);

$collection->when(false, function (Collection $collection, bool $value) {
    return $collection->push(4);
}, function (Collection $collection, bool $value) {
    return $collection->push(5);
});

$collection->all();

// [1, 2, 3, 5]
```

Para obtener lo inverso de `when`, consulta el método [unless](#method-unless).

<a name="method-whenempty"></a>
#### `whenEmpty()` {.collection-method}

El método `whenEmpty` ejecutará el callback dado cuando la colección esté vacía:

```php
$collection = collect(['Michael', 'Tom']);

$collection->whenEmpty(function (Collection $collection) {
    return $collection->push('Adam');
});

$collection->all();

// ['Michael', 'Tom']

$collection = collect();

$collection->whenEmpty(function (Collection $collection) {
    return $collection->push('Adam');
});

$collection->all();

// ['Adam']
```

Se puede pasar un segundo closure al método `whenEmpty` que se ejecutará cuando la colección no esté vacía:

```php
$collection = collect(['Michael', 'Tom']);

$collection->whenEmpty(function (Collection $collection) {
    return $collection->push('Adam');
}, function (Collection $collection) {
    return $collection->push('Taylor');
});

$collection->all();

// ['Michael', 'Tom', 'Taylor']
```

Para obtener lo inverso de `whenEmpty`, consulta el método [whenNotEmpty](#method-whennotempty).

<a name="method-whennotempty"></a>
#### `whenNotEmpty()` {.collection-method}

El método `whenNotEmpty` ejecutará el callback dado cuando la colección no esté vacía:

```php
$collection = collect(['Michael', 'Tom']);

$collection->whenNotEmpty(function (Collection $collection) {
    return $collection->push('Adam');
});

$collection->all();

// ['Michael', 'Tom', 'Adam']

$collection = collect();

$collection->whenNotEmpty(function (Collection $collection) {
    return $collection->push('Adam');
});

$collection->all();

// []
```

Se puede pasar un segundo closure al método `whenNotEmpty` que se ejecutará cuando la colección esté vacía:

```php
$collection = collect();

$collection->whenNotEmpty(function (Collection $collection) {
    return $collection->push('Adam');
}, function (Collection $collection) {
    return $collection->push('Taylor');
});

$collection->all();

// ['Taylor']
```

Para obtener lo inverso de `whenNotEmpty`, consulta el método [whenEmpty](#method-whenempty).

<a name="method-where"></a>
#### `where()` {.collection-method}

El método `where` filtra la colección por un par clave / valor dado:

```php
$collection = collect([
    ['product' => 'Desk', 'price' => 200],
    ['product' => 'Chair', 'price' => 100],
    ['product' => 'Bookcase', 'price' => 150],
    ['product' => 'Door', 'price' => 100],
]);

$filtered = $collection->where('price', 100);

$filtered->all();

/*
    [
        ['product' => 'Chair', 'price' => 100],
        ['product' => 'Door', 'price' => 100],
    ]
*/
```

El método `where` usa comparaciones «laxas» al comprobar los valores de los elementos, lo que significa que una cadena con un valor entero se considerará igual a un entero del mismo valor. Usa el método [whereStrict](#method-wherestrict) para filtrar usando comparaciones «estrictas», o los métodos [whereNull](#method-wherenull) y [whereNotNull](#method-wherenotnull) para filtrar valores `null`.

Opcionalmente, puedes pasar un operador de comparación como segundo parámetro. Los operadores admitidos son: '===', '!==', '!=', '==', '=', '<>', '>', '<', '>=', y '<=':

```php
$collection = collect([
    ['name' => 'Jim', 'platform' => 'Mac'],
    ['name' => 'Sally', 'platform' => 'Mac'],
    ['name' => 'Sue', 'platform' => 'Linux'],
]);

$filtered = $collection->where('platform', '!=', 'Linux');

$filtered->all();

/*
    [
        ['name' => 'Jim', 'platform' => 'Mac'],
        ['name' => 'Sally', 'platform' => 'Mac'],
    ]
*/
```

<a name="method-wherestrict"></a>
#### `whereStrict()` {.collection-method}

Este método tiene la misma firma que el método [where](#method-where); sin embargo, todos los valores se comparan usando comparaciones «estrictas».

<a name="method-wherebetween"></a>
#### `whereBetween()` {.collection-method}

El método `whereBetween` filtra la colección determinando si un valor de elemento especificado está dentro de un rango dado:

```php
$collection = collect([
    ['product' => 'Desk', 'price' => 200],
    ['product' => 'Chair', 'price' => 80],
    ['product' => 'Bookcase', 'price' => 150],
    ['product' => 'Pencil', 'price' => 30],
    ['product' => 'Door', 'price' => 100],
]);

$filtered = $collection->whereBetween('price', [100, 200]);

$filtered->all();

/*
    [
        ['product' => 'Desk', 'price' => 200],
        ['product' => 'Bookcase', 'price' => 150],
        ['product' => 'Door', 'price' => 100],
    ]
*/
```

<a name="method-wherein"></a>
#### `whereIn()` {.collection-method}

El método `whereIn` elimina de la colección los elementos que no tengan un valor de elemento especificado contenido dentro del arreglo dado:

```php
$collection = collect([
    ['product' => 'Desk', 'price' => 200],
    ['product' => 'Chair', 'price' => 100],
    ['product' => 'Bookcase', 'price' => 150],
    ['product' => 'Door', 'price' => 100],
]);

$filtered = $collection->whereIn('price', [150, 200]);

$filtered->all();

/*
    [
        ['product' => 'Desk', 'price' => 200],
        ['product' => 'Bookcase', 'price' => 150],
    ]
*/
```

El método `whereIn` usa comparaciones «laxas» al comprobar los valores de los elementos, lo que significa que una cadena con un valor entero se considerará igual a un entero del mismo valor. Usa el método [whereInStrict](#method-whereinstrict) para filtrar usando comparaciones «estrictas».

<a name="method-whereinstrict"></a>
#### `whereInStrict()` {.collection-method}

Este método tiene la misma firma que el método [whereIn](#method-wherein); sin embargo, todos los valores se comparan usando comparaciones «estrictas».

<a name="method-whereinstanceof"></a>
#### `whereInstanceOf()` {.collection-method}

El método `whereInstanceOf` filtra la colección por un tipo de clase dado:

```php
use App\Models\User;
use App\Models\Post;

$collection = collect([
    new User,
    new User,
    new Post,
]);

$filtered = $collection->whereInstanceOf(User::class);

$filtered->all();

// [App\Models\User, App\Models\User]
```

<a name="method-wherenotbetween"></a>
#### `whereNotBetween()` {.collection-method}

El método `whereNotBetween` filtra la colección determinando si un valor de elemento especificado está fuera de un rango dado:

```php
$collection = collect([
    ['product' => 'Desk', 'price' => 200],
    ['product' => 'Chair', 'price' => 80],
    ['product' => 'Bookcase', 'price' => 150],
    ['product' => 'Pencil', 'price' => 30],
    ['product' => 'Door', 'price' => 100],
]);

$filtered = $collection->whereNotBetween('price', [100, 200]);

$filtered->all();

/*
    [
        ['product' => 'Chair', 'price' => 80],
        ['product' => 'Pencil', 'price' => 30],
    ]
*/
```

<a name="method-wherenotin"></a>
#### `whereNotIn()` {.collection-method}

El método `whereNotIn` elimina de la colección los elementos que tengan un valor de elemento especificado contenido dentro del arreglo dado:

```php
$collection = collect([
    ['product' => 'Desk', 'price' => 200],
    ['product' => 'Chair', 'price' => 100],
    ['product' => 'Bookcase', 'price' => 150],
    ['product' => 'Door', 'price' => 100],
]);

$filtered = $collection->whereNotIn('price', [150, 200]);

$filtered->all();

/*
    [
        ['product' => 'Chair', 'price' => 100],
        ['product' => 'Door', 'price' => 100],
    ]
*/
```

El método `whereNotIn` usa comparaciones «laxas» al comprobar los valores de los elementos, lo que significa que una cadena con un valor entero se considerará igual a un entero del mismo valor. Usa el método [whereNotInStrict](#method-wherenotinstrict) para filtrar usando comparaciones «estrictas».

<a name="method-wherenotinstrict"></a>
#### `whereNotInStrict()` {.collection-method}

Este método tiene la misma firma que el método [whereNotIn](#method-wherenotin); sin embargo, todos los valores se comparan usando comparaciones «estrictas».

<a name="method-wherenotnull"></a>
#### `whereNotNull()` {.collection-method}

El método `whereNotNull` devuelve elementos de la colección donde la clave dada no es `null`:

```php
$collection = collect([
    ['name' => 'Desk'],
    ['name' => null],
    ['name' => 'Bookcase'],
    ['name' => 0],
    ['name' => ''],
]);

$filtered = $collection->whereNotNull('name');

$filtered->all();

/*
    [
        ['name' => 'Desk'],
        ['name' => 'Bookcase'],
        ['name' => 0],
        ['name' => ''],
    ]
*/
```

<a name="method-wherenull"></a>
#### `whereNull()` {.collection-method}

El método `whereNull` devuelve elementos de la colección donde la clave dada es `null`:

```php
$collection = collect([
    ['name' => 'Desk'],
    ['name' => null],
    ['name' => 'Bookcase'],
    ['name' => 0],
    ['name' => ''],
]);

$filtered = $collection->whereNull('name');

$filtered->all();

/*
    [
        ['name' => null],
    ]
*/
```

<a name="method-wrap"></a>
#### `wrap()` {.collection-method}

El método estático `wrap` envuelve el valor dado en una colección cuando corresponda:

```php
use Illuminate\Support\Collection;

$collection = Collection::wrap('John Doe');

$collection->all();

// ['John Doe']

$collection = Collection::wrap(['John Doe']);

$collection->all();

// ['John Doe']

$collection = Collection::wrap(collect('John Doe'));

$collection->all();

// ['John Doe']
```

<a name="method-zip"></a>
#### `zip()` {.collection-method}

El método `zip` fusiona los valores del arreglo dado con los valores de la colección original en su índice correspondiente:

```php
$collection = collect(['Chair', 'Desk']);

$zipped = $collection->zip([100, 200]);

$zipped->all();

// [['Chair', 100], ['Desk', 200]]
```

<a name="higher-order-messages"></a>
## Mensajes de orden superior

Las colecciones también proporcionan compatibilidad con «mensajes de orden superior», que son atajos para realizar acciones comunes en las colecciones. Los métodos de colección que proporcionan mensajes de orden superior son: [average](#method-average), [avg](#method-avg), [contains](#method-contains), [each](#method-each), [every](#method-every), [filter](#method-filter), [first](#method-first), [flatMap](#method-flatmap), [groupBy](#method-groupby), [keyBy](#method-keyby), [map](#method-map), [max](#method-max), [min](#method-min), [partition](#method-partition), [reject](#method-reject), [skipUntil](#method-skipuntil), [skipWhile](#method-skipwhile), [some](#method-some), [sortBy](#method-sortby), [sortByDesc](#method-sortbydesc), [sum](#method-sum), [takeUntil](#method-takeuntil), [takeWhile](#method-takewhile), y [unique](#method-unique).

Cada mensaje de orden superior se puede acceder como una propiedad dinámica en una instancia de colección. Por ejemplo, usemos el mensaje de orden superior `each` para llamar a un método en cada objeto dentro de una colección:

```php
use App\Models\User;

$users = User::where('votes', '>', 500)->get();

$users->each->markAsVip();
```

Asimismo, podemos usar el mensaje de orden superior `sum` para reunir el número total de «votos» de una colección de usuarios:

```php
$users = User::where('group', 'Development')->get();

return $users->sum->votes;
```

<a name="lazy-collections"></a>
## Colecciones perezosas

<a name="lazy-collection-introduction"></a>
### Introducción

> [!NOTE]
> Antes de aprender más sobre las colecciones perezosas de Laravel, tómate un tiempo para familiarizarte con los [generadores de PHP](https://www.php.net/manual/en/language.generators.overview.php).

Para complementar la ya potente clase `Collection`, la clase `LazyCollection` aprovecha los [generadores](https://www.php.net/manual/en/language.generators.overview.php) de PHP para permitirte trabajar con conjuntos de datos muy grandes manteniendo un uso de memoria bajo.

Por ejemplo, imagina que tu aplicación necesita procesar un archivo de registro de varios gigabytes aprovechando los métodos de colección de Laravel para analizar los registros. En lugar de leer el archivo completo en memoria de una sola vez, las colecciones perezosas se pueden usar para mantener solo una pequeña parte del archivo en memoria en un momento dado:

```php
use App\Models\LogEntry;
use Illuminate\Support\LazyCollection;

LazyCollection::make(function () {
    $handle = fopen('log.txt', 'r');

    while (($line = fgets($handle)) !== false) {
        yield $line;
    }

    fclose($handle);
})->chunk(4)->map(function (LazyCollection $lines) {
    return LogEntry::fromLines($lines);
})->each(function (LogEntry $logEntry) {
    // Process the log entry...
});
```

O imagina que necesitas iterar por 10.000 modelos de Eloquent. Al usar las colecciones tradicionales de Laravel, los 10.000 modelos de Eloquent deben cargarse en memoria al mismo tiempo:

```php
use App\Models\User;

$users = User::all()->filter(function (User $user) {
    return $user->id > 500;
});
```

Sin embargo, el método `cursor` del constructor de consultas devuelve una instancia de `LazyCollection`. Esto te permite ejecutar una sola consulta contra la base de datos, pero también mantener cargado en memoria solo un modelo de Eloquent a la vez. En este ejemplo, el callback de `filter` no se ejecuta hasta que realmente iteramos por cada usuario individualmente, lo que permite una drástica reducción del uso de memoria:

```php
use App\Models\User;

$users = User::cursor()->filter(function (User $user) {
    return $user->id > 500;
});

foreach ($users as $user) {
    echo $user->id;
}
```

<a name="creating-lazy-collections"></a>
### Creación de colecciones perezosas

Para crear una instancia de colección perezosa, debes pasar una función generadora de PHP al método `make` de la colección:

```php
use Illuminate\Support\LazyCollection;

LazyCollection::make(function () {
    $handle = fopen('log.txt', 'r');

    while (($line = fgets($handle)) !== false) {
        yield $line;
    }

    fclose($handle);
});
```

<a name="the-enumerable-contract"></a>
### El contrato Enumerable

Casi todos los métodos disponibles en la clase `Collection` también están disponibles en la clase `LazyCollection`. Ambas clases implementan el contrato `Illuminate\Support\Enumerable`, que define los siguientes métodos:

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

[after](#method-after)
[all](#method-all)
[average](#method-average)
[avg](#method-avg)
[before](#method-before)
[chunk](#method-chunk)
[chunkBy](#method-chunkby)
[chunkWhile](#method-chunkwhile)
[collapse](#method-collapse)
[collect](#method-collect)
[combine](#method-combine)
[concat](#method-concat)
[contains](#method-contains)
[containsStrict](#method-containsstrict)
[count](#method-count)
[countBy](#method-countBy)
[crossJoin](#method-crossjoin)
[dd](#method-dd)
[diff](#method-diff)
[diffAssoc](#method-diffassoc)
[diffAssocUsing](#method-diffassocusing)
[diffKeys](#method-diffkeys)
[doesntContain](#method-doesntcontain)
[dump](#method-dump)
[duplicates](#method-duplicates)
[duplicatesStrict](#method-duplicatesstrict)
[each](#method-each)
[eachSpread](#method-eachspread)
[every](#method-every)
[except](#method-except)
[filter](#method-filter)
[first](#method-first)
[firstOrFail](#method-first-or-fail)
[firstWhere](#method-first-where)
[flatMap](#method-flatmap)
[flatten](#method-flatten)
[flip](#method-flip)
[forPage](#method-forpage)
[get](#method-get)
[groupBy](#method-groupby)
[has](#method-has)
[hasAny](#method-hasany)
[hasMany](#method-hasmany)
[hasSole](#method-hassole)
[implode](#method-implode)
[intersect](#method-intersect)
[intersectUsing](#method-intersectusing)
[intersectAssoc](#method-intersectAssoc)
[intersectAssocUsing](#method-intersectassocusing)
[intersectByKeys](#method-intersectbykeys)
[isEmpty](#method-isempty)
[isNotEmpty](#method-isnotempty)
[join](#method-join)
[keyBy](#method-keyby)
[keys](#method-keys)
[last](#method-last)
[macro](#method-macro)
[make](#method-make)
[map](#method-map)
[mapInto](#method-mapinto)
[mapSpread](#method-mapspread)
[mapToGroups](#method-maptogroups)
[mapWithKeys](#method-mapwithkeys)
[max](#method-max)
[median](#method-median)
[merge](#method-merge)
[mergeRecursive](#method-mergerecursive)
[min](#method-min)
[mode](#method-mode)
[nth](#method-nth)
[only](#method-only)
[pad](#method-pad)
[partition](#method-partition)
[pipe](#method-pipe)
[pipeInto](#method-pipeinto)
[pipeThrough](#method-pipethrough)
[pluck](#method-pluck)
[random](#method-random)
[range](#method-range)
[reduce](#method-reduce)
[reduceInto](#method-reduce-into)
[reduceSpread](#method-reduce-spread)
[reject](#method-reject)
[replace](#method-replace)
[replaceRecursive](#method-replacerecursive)
[reverse](#method-reverse)
[search](#method-search)
[shuffle](#method-shuffle)
[skip](#method-skip)
[skipUntil](#method-skipuntil)
[skipWhile](#method-skipwhile)
[slice](#method-slice)
[sliding](#method-sliding)
[sole](#method-sole)
[some](#method-some)
[sort](#method-sort)
[sortBy](#method-sortby)
[sortByDesc](#method-sortbydesc)
[sortDesc](#method-sortdesc)
[sortKeys](#method-sortkeys)
[sortKeysDesc](#method-sortkeysdesc)
[sortKeysUsing](#method-sortkeysusing)
[split](#method-split)
[splitIn](#method-splitin)
[sum](#method-sum)
[take](#method-take)
[takeUntil](#method-takeuntil)
[takeWhile](#method-takewhile)
[tap](#method-tap)
[times](#method-times)
[toArray](#method-toarray)
[toJson](#method-tojson)
[toPrettyJson](#method-to-pretty-json)
[undot](#method-undot)
[union](#method-union)
[unique](#method-unique)
[uniqueStrict](#method-uniquestrict)
[unless](#method-unless)
[unlessEmpty](#method-unlessempty)
[unlessNotEmpty](#method-unlessnotempty)
[unwrap](#method-unwrap)
[values](#method-values)
[when](#method-when)
[whenEmpty](#method-whenempty)
[whenNotEmpty](#method-whennotempty)
[where](#method-where)
[whereStrict](#method-wherestrict)
[whereBetween](#method-wherebetween)
[whereIn](#method-wherein)
[whereInStrict](#method-whereinstrict)
[whereInstanceOf](#method-whereinstanceof)
[whereNotBetween](#method-wherenotbetween)
[whereNotIn](#method-wherenotin)
[whereNotInStrict](#method-wherenotinstrict)
[whereNotNull](#method-wherenotnull)
[whereNull](#method-wherenull)
[wrap](#method-wrap)
[zip](#method-zip)

</div>

> [!WARNING]
> Los métodos que mutan la colección (como `shift`, `pop`, `prepend`, etc.) **no** están disponibles en la clase `LazyCollection`.

<a name="lazy-collection-methods"></a>
### Métodos de colecciones perezosas

Además de los métodos definidos en el contrato `Enumerable`, la clase `LazyCollection` contiene los siguientes métodos:

<a name="method-takeUntilTimeout"></a>
#### `takeUntilTimeout()` {.collection-method}

El método `takeUntilTimeout` devuelve una nueva colección perezosa que enumerará valores hasta el tiempo especificado. Después de ese tiempo, la colección dejará de enumerar:

```php
$lazyCollection = LazyCollection::times(INF)
    ->takeUntilTimeout(now()->plus(minutes: 1));

$lazyCollection->each(function (int $number) {
    dump($number);

    sleep(1);
});

// 1
// 2
// ...
// 58
// 59
```

Para ilustrar el uso de este método, imagina una aplicación que envía facturas desde la base de datos usando un cursor. Podrías definir una [tarea programada](/docs/{{version}}/scheduling) que se ejecute cada 15 minutos y solo procese facturas durante un máximo de 14 minutos:

```php
use App\Models\Invoice;
use Illuminate\Support\Carbon;

Invoice::pending()->cursor()
    ->takeUntilTimeout(
        Carbon::createFromTimestamp(LARAVEL_START)->add(14, 'minutes')
    )
    ->each(fn (Invoice $invoice) => $invoice->submit());
```

<a name="method-tapEach"></a>
#### `tapEach()` {.collection-method}

Mientras que el método `each` llama al callback dado para cada elemento de la colección de inmediato, el método `tapEach` solo llama al callback dado a medida que los elementos se van extrayendo de la lista uno por uno:

```php
// Nothing has been dumped so far...
$lazyCollection = LazyCollection::times(INF)->tapEach(function (int $value) {
    dump($value);
});

// Three items are dumped...
$array = $lazyCollection->take(3)->all();

// 1
// 2
// 3
```

<a name="method-throttle"></a>
#### `throttle()` {.collection-method}

El método `throttle` limitará la colección perezosa de modo que cada valor se devuelva después del número especificado de segundos. Este método es especialmente útil en situaciones en las que puedes estar interactuando con API externas que limitan la frecuencia de las solicitudes entrantes:

```php
use App\Models\User;

User::where('vip', true)
    ->cursor()
    ->throttle(seconds: 1)
    ->each(function (User $user) {
        // Call external API...
    });
```

<a name="method-remember"></a>
#### `remember()` {.collection-method}

El método `remember` devuelve una nueva colección perezosa que recordará cualquier valor que ya se haya enumerado y no lo recuperará de nuevo en enumeraciones posteriores de la colección:

```php
// No query has been executed yet...
$users = User::cursor()->remember();

// The query is executed...
// The first 5 users are hydrated from the database...
$users->take(5)->all();

// First 5 users come from the collection's cache...
// The rest are hydrated from the database...
$users->take(20)->all();
```

<a name="method-with-heartbeat"></a>
#### `withHeartbeat()` {.collection-method}

El método `withHeartbeat` te permite ejecutar un callback a intervalos regulares mientras se enumera una colección perezosa. Esto es particularmente útil para operaciones de larga duración que requieren tareas periódicas de mantenimiento, como extender bloqueos o enviar actualizaciones de progreso:

```php
use Carbon\CarbonInterval;
use Illuminate\Support\Facades\Cache;

$lock = Cache::lock('generate-reports', seconds: 60 * 5);

if ($lock->get()) {
    try {
        Report::where('status', 'pending')
            ->lazy()
            ->withHeartbeat(
                CarbonInterval::minutes(4),
                fn () => $lock->refresh()
            )
            ->each(fn ($report) => $report->process());
    } finally {
        $lock->release();
    }
}
```
