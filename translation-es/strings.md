# Cadenas

- [Introducción](#introduction)
- [Métodos disponibles](#available-methods)

<a name="introduction"></a>
## Introducción

Laravel incluye diversas funciones para manipular valores de cadena. Muchas de estas funciones las utiliza el propio framework; sin embargo, puede usarlas libremente en sus propias aplicaciones si le resultan convenientes.

<a name="available-methods"></a>
## Métodos disponibles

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

<a name="strings-method-list"></a>
### Cadenas

<div class="collection-method-list" markdown="1">

[\__](#method-__)
[class_basename](#method-class-basename)
[e](#method-e)
[preg_replace_array](#method-preg-replace-array)
[Str::after](#method-str-after)
[Str::afterLast](#method-str-after-last)
[Str::apa](#method-str-apa)
[Str::ascii](#method-str-ascii)
[Str::before](#method-str-before)
[Str::beforeLast](#method-str-before-last)
[Str::between](#method-str-between)
[Str::betweenFirst](#method-str-between-first)
[Str::camel](#method-camel-case)
[Str::charAt](#method-char-at)
[Str::chopStart](#method-str-chop-start)
[Str::chopEnd](#method-str-chop-end)
[Str::contains](#method-str-contains)
[Str::containsAll](#method-str-contains-all)
[Str::counted](#method-str-counted)
[Str::doesntContain](#method-str-doesnt-contain)
[Str::doesntEndWith](#method-str-doesnt-end-with)
[Str::doesntStartWith](#method-str-doesnt-start-with)
[Str::deduplicate](#method-deduplicate)
[Str::endsWith](#method-ends-with)
[Str::excerpt](#method-excerpt)
[Str::finish](#method-str-finish)
[Str::fromBase64](#method-str-from-base64)
[Str::headline](#method-str-headline)
[Str::initials](#method-str-initials)
[Str::inlineMarkdown](#method-str-inline-markdown)
[Str::is](#method-str-is)
[Str::isAscii](#method-str-is-ascii)
[Str::isJson](#method-str-is-json)
[Str::isUlid](#method-str-is-ulid)
[Str::isUrl](#method-str-is-url)
[Str::isUuid](#method-str-is-uuid)
[Str::kebab](#method-kebab-case)
[Str::lcfirst](#method-str-lcfirst)
[Str::length](#method-str-length)
[Str::limit](#method-str-limit)
[Str::lower](#method-str-lower)
[Str::markdown](#method-str-markdown)
[Str::mask](#method-str-mask)
[Str::match](#method-str-match)
[Str::matchAll](#method-str-match-all)
[Str::isMatch](#method-str-is-match)
[Str::orderedUuid](#method-str-ordered-uuid)
[Str::padBoth](#method-str-padboth)
[Str::padLeft](#method-str-padleft)
[Str::padRight](#method-str-padright)
[Str::password](#method-str-password)
[Str::plural](#method-str-plural)
[Str::pluralStudly](#method-str-plural-studly)
[Str::position](#method-str-position)
[Str::random](#method-str-random)
[Str::remove](#method-str-remove)
[Str::repeat](#method-str-repeat)
[Str::replace](#method-str-replace)
[Str::replaceArray](#method-str-replace-array)
[Str::replaceFirst](#method-str-replace-first)
[Str::replaceLast](#method-str-replace-last)
[Str::replaceMatches](#method-str-replace-matches)
[Str::replaceStart](#method-str-replace-start)
[Str::replaceEnd](#method-str-replace-end)
[Str::reverse](#method-str-reverse)
[Str::singular](#method-str-singular)
[Str::slug](#method-str-slug)
[Str::snake](#method-snake-case)
[Str::squish](#method-str-squish)
[Str::start](#method-str-start)
[Str::startsWith](#method-starts-with)
[Str::studly](#method-studly-case)
[Str::substr](#method-str-substr)
[Str::substrCount](#method-str-substrcount)
[Str::substrReplace](#method-str-substrreplace)
[Str::swap](#method-str-swap)
[Str::take](#method-take)
[Str::title](#method-title-case)
[Str::toBase64](#method-str-to-base64)
[Str::transliterate](#method-str-transliterate)
[Str::trim](#method-str-trim)
[Str::ltrim](#method-str-ltrim)
[Str::rtrim](#method-str-rtrim)
[Str::ucfirst](#method-str-ucfirst)
[Str::ucsplit](#method-str-ucsplit)
[Str::ucwords](#method-str-ucwords)
[Str::upper](#method-str-upper)
[Str::ulid](#method-str-ulid)
[Str::unwrap](#method-str-unwrap)
[Str::uuid](#method-str-uuid)
[Str::uuid7](#method-str-uuid7)
[Str::wordCount](#method-str-word-count)
[Str::wordWrap](#method-str-word-wrap)
[Str::words](#method-str-words)
[Str::wrap](#method-str-wrap)
[str](#method-str)
[trans](#method-trans)
[trans_choice](#method-trans-choice)

</div>

<a name="fluent-strings-method-list"></a>
### Cadenas fluidas

<div class="collection-method-list" markdown="1">

[after](#method-fluent-str-after)
[afterLast](#method-fluent-str-after-last)
[apa](#method-fluent-str-apa)
[append](#method-fluent-str-append)
[ascii](#method-fluent-str-ascii)
[basename](#method-fluent-str-basename)
[before](#method-fluent-str-before)
[beforeLast](#method-fluent-str-before-last)
[between](#method-fluent-str-between)
[betweenFirst](#method-fluent-str-between-first)
[camel](#method-fluent-str-camel)
[charAt](#method-fluent-str-char-at)
[classBasename](#method-fluent-str-class-basename)
[chopStart](#method-fluent-str-chop-start)
[chopEnd](#method-fluent-str-chop-end)
[contains](#method-fluent-str-contains)
[containsAll](#method-fluent-str-contains-all)
[counted](#method-fluent-str-counted)
[decrypt](#method-fluent-str-decrypt)
[deduplicate](#method-fluent-str-deduplicate)
[dirname](#method-fluent-str-dirname)
[doesntContain](#method-fluent-str-doesnt-contain)
[doesntEndWith](#method-fluent-str-doesnt-end-with)
[doesntStartWith](#method-fluent-str-doesnt-start-with)
[encrypt](#method-fluent-str-encrypt)
[endsWith](#method-fluent-str-ends-with)
[exactly](#method-fluent-str-exactly)
[excerpt](#method-fluent-str-excerpt)
[explode](#method-fluent-str-explode)
[finish](#method-fluent-str-finish)
[fromBase64](#method-fluent-str-from-base64)
[hash](#method-fluent-str-hash)
[headline](#method-fluent-str-headline)
[initials](#method-fluent-str-initials)
[inlineMarkdown](#method-fluent-str-inline-markdown)
[is](#method-fluent-str-is)
[isAscii](#method-fluent-str-is-ascii)
[isBlank](#method-fluent-str-is-blank)
[isNotBlank](#method-fluent-str-is-not-blank)
[isEmpty](#method-fluent-str-is-empty)
[isNotEmpty](#method-fluent-str-is-not-empty)
[isJson](#method-fluent-str-is-json)
[isUlid](#method-fluent-str-is-ulid)
[isUrl](#method-fluent-str-is-url)
[isUuid](#method-fluent-str-is-uuid)
[kebab](#method-fluent-str-kebab)
[lcfirst](#method-fluent-str-lcfirst)
[length](#method-fluent-str-length)
[limit](#method-fluent-str-limit)
[lower](#method-fluent-str-lower)
[markdown](#method-fluent-str-markdown)
[mask](#method-fluent-str-mask)
[match](#method-fluent-str-match)
[matchAll](#method-fluent-str-match-all)
[isMatch](#method-fluent-str-is-match)
[newLine](#method-fluent-str-new-line)
[padBoth](#method-fluent-str-padboth)
[padLeft](#method-fluent-str-padleft)
[padRight](#method-fluent-str-padright)
[pipe](#method-fluent-str-pipe)
[plural](#method-fluent-str-plural)
[position](#method-fluent-str-position)
[prepend](#method-fluent-str-prepend)
[remove](#method-fluent-str-remove)
[repeat](#method-fluent-str-repeat)
[replace](#method-fluent-str-replace)
[replaceArray](#method-fluent-str-replace-array)
[replaceFirst](#method-fluent-str-replace-first)
[replaceLast](#method-fluent-str-replace-last)
[replaceMatches](#method-fluent-str-replace-matches)
[replaceStart](#method-fluent-str-replace-start)
[replaceEnd](#method-fluent-str-replace-end)
[scan](#method-fluent-str-scan)
[singular](#method-fluent-str-singular)
[slug](#method-fluent-str-slug)
[snake](#method-fluent-str-snake)
[split](#method-fluent-str-split)
[squish](#method-fluent-str-squish)
[start](#method-fluent-str-start)
[startsWith](#method-fluent-str-starts-with)
[stripTags](#method-fluent-str-strip-tags)
[studly](#method-fluent-str-studly)
[substr](#method-fluent-str-substr)
[substrReplace](#method-fluent-str-substrreplace)
[swap](#method-fluent-str-swap)
[take](#method-fluent-str-take)
[tap](#method-fluent-str-tap)
[test](#method-fluent-str-test)
[title](#method-fluent-str-title)
[toBase64](#method-fluent-str-to-base64)
[toHtmlString](#method-fluent-str-to-html-string)
[toUri](#method-fluent-str-to-uri)
[transliterate](#method-fluent-str-transliterate)
[trim](#method-fluent-str-trim)
[ltrim](#method-fluent-str-ltrim)
[rtrim](#method-fluent-str-rtrim)
[ucfirst](#method-fluent-str-ucfirst)
[ucsplit](#method-fluent-str-ucsplit)
[ucwords](#method-fluent-str-ucwords)
[unwrap](#method-fluent-str-unwrap)
[upper](#method-fluent-str-upper)
[when](#method-fluent-str-when)
[whenContains](#method-fluent-str-when-contains)
[whenContainsAll](#method-fluent-str-when-contains-all)
[whenDoesntEndWith](#method-fluent-str-when-doesnt-end-with)
[whenDoesntStartWith](#method-fluent-str-when-doesnt-start-with)
[whenEmpty](#method-fluent-str-when-empty)
[whenNotEmpty](#method-fluent-str-when-not-empty)
[whenStartsWith](#method-fluent-str-when-starts-with)
[whenEndsWith](#method-fluent-str-when-ends-with)
[whenExactly](#method-fluent-str-when-exactly)
[whenNotExactly](#method-fluent-str-when-not-exactly)
[whenIs](#method-fluent-str-when-is)
[whenIsAscii](#method-fluent-str-when-is-ascii)
[whenIsUlid](#method-fluent-str-when-is-ulid)
[whenIsUuid](#method-fluent-str-when-is-uuid)
[whenTest](#method-fluent-str-when-test)
[wordCount](#method-fluent-str-word-count)
[words](#method-fluent-str-words)
[wrap](#method-fluent-str-wrap)

</div>

<a name="strings"></a>
## Cadenas

<a name="method-__"></a>
#### `__()` {.collection-method}

La función `__` traduce la cadena de traducción o la clave de traducción indicada usando sus [archivos de idioma](/docs/{{version}}/localization):

```php
echo __('Welcome to our application');

echo __('messages.welcome');
```

Si la cadena de traducción o la clave indicada no existe, la función `__` devolverá el valor indicado. Por lo tanto, usando el ejemplo anterior, la función `__` devolvería `messages.welcome` si esa clave de traducción no existe.

<a name="method-class-basename"></a>
#### `class_basename()` {.collection-method}

La función `class_basename` devuelve el nombre de la clase de la clase indicada sin el espacio de nombres de la clase:

```php
$class = class_basename('Foo\Bar\Baz');

// Baz
```

<a name="method-e"></a>
#### `e()` {.collection-method}

La función `e` ejecuta la función `htmlspecialchars` de PHP con la opción `double_encode` establecida en `true` de forma predeterminada:

```php
echo e('<html>foo</html>');

// &lt;html&gt;foo&lt;/html&gt;
```

<a name="method-preg-replace-array"></a>
#### `preg_replace_array()` {.collection-method}

La función `preg_replace_array` reemplaza un patrón indicado en la cadena de forma secuencial usando un arreglo:

```php
$string = 'The event will take place between :start and :end';

$replaced = preg_replace_array('/:[a-z_]+/', ['8:30', '9:00'], $string);

// The event will take place between 8:30 and 9:00
```

<a name="method-str-after"></a>
#### `Str::after()` {.collection-method}

El método `Str::after` devuelve todo lo que sigue al valor indicado en una cadena. Se devolverá la cadena completa si el valor no existe dentro de la cadena:

```php
use Illuminate\Support\Str;

$slice = Str::after('This is my name', 'This is');

// ' my name'
```

<a name="method-str-after-last"></a>
#### `Str::afterLast()` {.collection-method}

El método `Str::afterLast` devuelve todo lo que sigue a la última aparición del valor indicado en una cadena. Se devolverá la cadena completa si el valor no existe dentro de la cadena:

```php
use Illuminate\Support\Str;

$slice = Str::afterLast('App\Http\Controllers\Controller', '\\');

// 'Controller'
```

<a name="method-str-apa"></a>
#### `Str::apa()` {.collection-method}

El método `Str::apa` convierte la cadena indicada a formato de título siguiendo las [directrices de APA](https://apastyle.apa.org/style-grammar-guidelines/capitalization/title-case):

```php
use Illuminate\Support\Str;

$title = Str::apa('Creating A Project');

// 'Creating a Project'
```

<a name="method-str-ascii"></a>
#### `Str::ascii()` {.collection-method}

El método `Str::ascii` intentará transliterar la cadena a un valor ASCII:

```php
use Illuminate\Support\Str;

$slice = Str::ascii('û');

// 'u'
```

<a name="method-str-before"></a>
#### `Str::before()` {.collection-method}

El método `Str::before` devuelve todo lo que precede al valor indicado en una cadena:

```php
use Illuminate\Support\Str;

$slice = Str::before('This is my name', 'my name');

// 'This is '
```

<a name="method-str-before-last"></a>
#### `Str::beforeLast()` {.collection-method}

El método `Str::beforeLast` devuelve todo lo que precede a la última aparición del valor indicado en una cadena:

```php
use Illuminate\Support\Str;

$slice = Str::beforeLast('This is my name', 'is');

// 'This '
```

<a name="method-str-between"></a>
#### `Str::between()` {.collection-method}

El método `Str::between` devuelve la parte de una cadena que está entre dos valores:

```php
use Illuminate\Support\Str;

$slice = Str::between('This is my name', 'This', 'name');

// ' is my '
```

<a name="method-str-between-first"></a>
#### `Str::betweenFirst()` {.collection-method}

El método `Str::betweenFirst` devuelve la parte más pequeña posible de una cadena que está entre dos valores:

```php
use Illuminate\Support\Str;

$slice = Str::betweenFirst('[a] bc [d]', '[', ']');

// 'a'
```

<a name="method-camel-case"></a>
#### `Str::camel()` {.collection-method}

El método `Str::camel` convierte la cadena indicada a `camelCase`:

```php
use Illuminate\Support\Str;

$converted = Str::camel('foo_bar');

// 'fooBar'
```

<a name="method-char-at"></a>
#### `Str::charAt()` {.collection-method}

El método `Str::charAt` devuelve el carácter en el índice especificado. Si el índice está fuera de límites, se devuelve `false`:

```php
use Illuminate\Support\Str;

$character = Str::charAt('This is my name.', 6);

// 's'
```

<a name="method-str-chop-start"></a>
#### `Str::chopStart()` {.collection-method}

El método `Str::chopStart` elimina la primera aparición del valor indicado solo si el valor aparece al principio de la cadena:

```php
use Illuminate\Support\Str;

$url = Str::chopStart('https://laravel.com', 'https://');

// 'laravel.com'
```

También puede pasar un arreglo como segundo argumento. Si la cadena comienza con cualquiera de los valores del arreglo, ese valor se eliminará de la cadena:

```php
use Illuminate\Support\Str;

$url = Str::chopStart('http://laravel.com', ['https://', 'http://']);

// 'laravel.com'
```

<a name="method-str-chop-end"></a>
#### `Str::chopEnd()` {.collection-method}

El método `Str::chopEnd` elimina la última aparición del valor indicado solo si el valor aparece al final de la cadena:

```php
use Illuminate\Support\Str;

$url = Str::chopEnd('app/Models/Photograph.php', '.php');

// 'app/Models/Photograph'
```

También puede pasar un arreglo como segundo argumento. Si la cadena termina con cualquiera de los valores del arreglo, ese valor se eliminará de la cadena:

```php
use Illuminate\Support\Str;

$url = Str::chopEnd('laravel.com/index.php', ['/index.html', '/index.php']);

// 'laravel.com'
```

<a name="method-str-contains"></a>
#### `Str::contains()` {.collection-method}

El método `Str::contains` determina si la cadena indicada contiene el valor indicado. De forma predeterminada, este método distingue entre mayúsculas y minúsculas:

```php
use Illuminate\Support\Str;

$contains = Str::contains('This is my name', 'my');

// true
```

También puede pasar un arreglo de valores para determinar si la cadena indicada contiene alguno de los valores del arreglo:

```php
use Illuminate\Support\Str;

$contains = Str::contains('This is my name', ['my', 'foo']);

// true
```

Puede desactivar la distinción entre mayúsculas y minúsculas estableciendo el argumento `ignoreCase` en `true`:

```php
use Illuminate\Support\Str;

$contains = Str::contains('This is my name', 'MY', ignoreCase: true);

// true
```

<a name="method-str-contains-all"></a>
#### `Str::containsAll()` {.collection-method}

El método `Str::containsAll` determina si la cadena indicada contiene todos los valores de un arreglo indicado:

```php
use Illuminate\Support\Str;

$containsAll = Str::containsAll('This is my name', ['my', 'name']);

// true
```

Puede desactivar la distinción entre mayúsculas y minúsculas estableciendo el argumento `ignoreCase` en `true`:

```php
use Illuminate\Support\Str;

$containsAll = Str::containsAll('This is my name', ['MY', 'NAME'], ignoreCase: true);

// true
```

<a name="method-str-doesnt-contain"></a>
#### `Str::doesntContain()` {.collection-method}

El método `Str::doesntContain` determina si la cadena indicada no contiene el valor indicado. De forma predeterminada, este método distingue entre mayúsculas y minúsculas:

```php
use Illuminate\Support\Str;

$doesntContain = Str::doesntContain('This is name', 'my');

// true
```

También puede pasar un arreglo de valores para determinar si la cadena indicada no contiene ninguno de los valores del arreglo:

```php
use Illuminate\Support\Str;

$doesntContain = Str::doesntContain('This is name', ['my', 'framework']);

// true
```

Puede desactivar la distinción entre mayúsculas y minúsculas estableciendo el argumento `ignoreCase` en `true`:

```php
use Illuminate\Support\Str;

$doesntContain = Str::doesntContain('This is name', 'MY', ignoreCase: true);

// true
```

<a name="method-deduplicate"></a>
#### `Str::deduplicate()` {.collection-method}

El método `Str::deduplicate` reemplaza las apariciones consecutivas de un carácter por una sola aparición de ese carácter en la cadena indicada. De forma predeterminada, el método reduce los espacios repetidos a un solo espacio:

```php
use Illuminate\Support\Str;

$result = Str::deduplicate('The   Laravel   Framework');

// The Laravel Framework
```

Puede especificar un carácter diferente para reducir repeticiones pasándolo como segundo argumento del método:

```php
use Illuminate\Support\Str;

$result = Str::deduplicate('The---Laravel---Framework', '-');

// The-Laravel-Framework
```

<a name="method-str-doesnt-end-with"></a>
#### `Str::doesntEndWith()` {.collection-method}

El método `Str::doesntEndWith` determina si la cadena indicada no termina con el valor indicado:

```php
use Illuminate\Support\Str;

$result = Str::doesntEndWith('This is my name', 'dog');

// true
```

También puede pasar un arreglo de valores para determinar si la cadena indicada no termina con ninguno de los valores del arreglo:

```php
use Illuminate\Support\Str;

$result = Str::doesntEndWith('This is my name', ['this', 'foo']);

// true

$result = Str::doesntEndWith('This is my name', ['name', 'foo']);

// false
```

<a name="method-str-doesnt-start-with"></a>
#### `Str::doesntStartWith()` {.collection-method}

El método `Str::doesntStartWith` determina si la cadena indicada no comienza con el valor indicado:

```php
use Illuminate\Support\Str;

$result = Str::doesntStartWith('This is my name', 'That');

// true
```

Si se pasa un arreglo de posibles valores, el método `doesntStartWith` devolverá `true` si la cadena no comienza con ninguno de los valores indicados:

```php
$result = Str::doesntStartWith('This is my name', ['What', 'That', 'There']);

// true
```

<a name="method-ends-with"></a>
#### `Str::endsWith()` {.collection-method}

El método `Str::endsWith` determina si la cadena indicada termina con el valor indicado:

```php
use Illuminate\Support\Str;

$result = Str::endsWith('This is my name', 'name');

// true
```

También puede pasar un arreglo de valores para determinar si la cadena indicada termina con alguno de los valores del arreglo:

```php
use Illuminate\Support\Str;

$result = Str::endsWith('This is my name', ['name', 'foo']);

// true

$result = Str::endsWith('This is my name', ['this', 'foo']);

// false
```

<a name="method-excerpt"></a>
#### `Str::excerpt()` {.collection-method}

El método `Str::excerpt` extrae un fragmento de una cadena indicada que coincide con la primera aparición de una frase dentro de esa cadena:

```php
use Illuminate\Support\Str;

$excerpt = Str::excerpt('This is my name', 'my', [
    'radius' => 3
]);

// '...is my na...'
```

La opción `radius`, que tiene un valor predeterminado de `100`, le permite definir el número de caracteres que deben aparecer a cada lado de la cadena truncada.

Además, puede usar la opción `omission` para definir la cadena que se antepondrá y se agregará al final de la cadena truncada:

```php
use Illuminate\Support\Str;

$excerpt = Str::excerpt('This is my name', 'name', [
    'radius' => 3,
    'omission' => '(...) '
]);

// '(...) my name'
```

<a name="method-str-finish"></a>
#### `Str::finish()` {.collection-method}

El método `Str::finish` agrega una sola aparición del valor indicado a una cadena si no termina ya con ese valor:

```php
use Illuminate\Support\Str;

$adjusted = Str::finish('this/string', '/');

// this/string/

$adjusted = Str::finish('this/string/', '/');

// this/string/
```

<a name="method-str-from-base64"></a>
#### `Str::fromBase64()` {.collection-method}

El método `Str::fromBase64` decodifica la cadena Base64 indicada:

```php
use Illuminate\Support\Str;

$decoded = Str::fromBase64('TGFyYXZlbA==');

// Laravel
```

<a name="method-str-headline"></a>
#### `Str::headline()` {.collection-method}

El método `Str::headline` convertirá las cadenas delimitadas por mayúsculas y minúsculas, guiones o guiones bajos en una cadena delimitada por espacios con la primera letra de cada palabra en mayúscula:

```php
use Illuminate\Support\Str;

$headline = Str::headline('steve_jobs');

// Steve Jobs

$headline = Str::headline('EmailNotificationSent');

// Email Notification Sent
```

<a name="method-str-initials"></a>
#### `Str::initials()` {.collection-method}

El método `Str::initials` devolverá las iniciales de una cadena indicada, capitalizándolas opcionalmente:

```php
use Illuminate\Support\Str;

$initials = Str::initials('taylor otwell');

// to

$initials = Str::initials('taylor otwell', capitalize: true);

// TO
```

<a name="method-str-inline-markdown"></a>
#### `Str::inlineMarkdown()` {.collection-method}

El método `Str::inlineMarkdown` convierte el Markdown de tipo GitHub en HTML en línea usando [CommonMark](https://commonmark.thephpleague.com/). Sin embargo, a diferencia del método `markdown`, no envuelve todo el HTML generado en un elemento de nivel de bloque:

```php
use Illuminate\Support\Str;

$html = Str::inlineMarkdown('**Laravel**');

// <strong>Laravel</strong>
```

#### Seguridad de Markdown

De forma predeterminada, Markdown admite HTML sin procesar, lo que expondrá vulnerabilidades de Cross-Site Scripting (XSS) cuando se usa con entrada del usuario sin procesar. Según la [documentación de seguridad de CommonMark](https://commonmark.thephpleague.com/security/), puede usar la opción `html_input` para escapar o eliminar el HTML sin procesar, y la opción `allow_unsafe_links` para especificar si se permiten enlaces inseguros. Si necesita permitir algo de HTML sin procesar, debe pasar el Markdown compilado a través de un purificador de HTML:

```php
use Illuminate\Support\Str;

Str::inlineMarkdown('Inject: <script>alert("Hello XSS!");</script>', [
    'html_input' => 'strip',
    'allow_unsafe_links' => false,
]);

// Inject: alert(&quot;Hello XSS!&quot;);
```

<a name="method-str-is"></a>
#### `Str::is()` {.collection-method}

El método `Str::is` determina si una cadena indicada coincide con un patrón indicado. Los asteriscos pueden usarse como comodines:

```php
use Illuminate\Support\Str;

$matches = Str::is('foo*', 'foobar');

// true

$matches = Str::is('baz*', 'foobar');

// false
```

Puede desactivar la distinción entre mayúsculas y minúsculas estableciendo el argumento `ignoreCase` en `true`:

```php
use Illuminate\Support\Str;

$matches = Str::is('*.jpg', 'photo.JPG', ignoreCase: true);

// true
```

<a name="method-str-is-ascii"></a>
#### `Str::isAscii()` {.collection-method}

El método `Str::isAscii` determina si una cadena indicada es ASCII de 7 bits:

```php
use Illuminate\Support\Str;

$isAscii = Str::isAscii('Taylor');

// true

$isAscii = Str::isAscii('ü');

// false
```

<a name="method-str-is-json"></a>
#### `Str::isJson()` {.collection-method}

El método `Str::isJson` determina si la cadena indicada es JSON válido:

```php
use Illuminate\Support\Str;

$result = Str::isJson('[1,2,3]');

// true

$result = Str::isJson('{"first": "John", "last": "Doe"}');

// true

$result = Str::isJson('{first: "John", last: "Doe"}');

// false
```

<a name="method-str-is-url"></a>
#### `Str::isUrl()` {.collection-method}

El método `Str::isUrl` determina si la cadena indicada es una URL válida:

```php
use Illuminate\Support\Str;

$isUrl = Str::isUrl('http://example.com');

// true

$isUrl = Str::isUrl('laravel');

// false
```

El método `isUrl` considera válidos una amplia variedad de protocolos. Sin embargo, puede especificar los protocolos que deben considerarse válidos proporcionándolos al método `isUrl`:

```php
$isUrl = Str::isUrl('http://example.com', ['http', 'https']);
```

<a name="method-str-is-ulid"></a>
#### `Str::isUlid()` {.collection-method}

El método `Str::isUlid` determina si la cadena indicada es un ULID válido:

```php
use Illuminate\Support\Str;

$isUlid = Str::isUlid('01gd6r360bp37zj17nxb55yv40');

// true

$isUlid = Str::isUlid('laravel');

// false
```

<a name="method-str-is-uuid"></a>
#### `Str::isUuid()` {.collection-method}

El método `Str::isUuid` determina si la cadena indicada es un UUID válido:

```php
use Illuminate\Support\Str;

$isUuid = Str::isUuid('a0a2a2d2-0b87-4a18-83f2-2529882be2de');

// true

$isUuid = Str::isUuid('laravel');

// false
```

También puede validar que el UUID indicado coincide con una especificación de UUID por versión (1, 3, 4, 5, 6, 7 u 8):

```php
use Illuminate\Support\Str;

$isUuid = Str::isUuid('a0a2a2d2-0b87-4a18-83f2-2529882be2de', version: 4);

// true

$isUuid = Str::isUuid('a0a2a2d2-0b87-4a18-83f2-2529882be2de', version: 1);

// false
```

<a name="method-kebab-case"></a>
#### `Str::kebab()` {.collection-method}

El método `Str::kebab` convierte la cadena indicada a `kebab-case`:

```php
use Illuminate\Support\Str;

$converted = Str::kebab('fooBar');

// foo-bar
```

<a name="method-str-lcfirst"></a>
#### `Str::lcfirst()` {.collection-method}

El método `Str::lcfirst` devuelve la cadena indicada con el primer carácter en minúscula:

```php
use Illuminate\Support\Str;

$string = Str::lcfirst('Foo Bar');

// foo Bar
```

<a name="method-str-length"></a>
#### `Str::length()` {.collection-method}

El método `Str::length` devuelve la longitud de la cadena indicada:

```php
use Illuminate\Support\Str;

$length = Str::length('Laravel');

// 7
```

<a name="method-str-limit"></a>
#### `Str::limit()` {.collection-method}

El método `Str::limit` trunca la cadena indicada a la longitud especificada:

```php
use Illuminate\Support\Str;

$truncated = Str::limit('The quick brown fox jumps over the lazy dog', 20);

// The quick brown fox...
```

Puede pasar un tercer argumento al método para cambiar la cadena que se agregará al final de la cadena truncada:

```php
$truncated = Str::limit('The quick brown fox jumps over the lazy dog', 20, ' (...)');

// The quick brown fox (...)
```

Si desea conservar palabras completas al truncar la cadena, puede utilizar el argumento `preserveWords`. Cuando este argumento es `true`, la cadena se truncará hasta el límite de palabra completa más cercano:

```php
$truncated = Str::limit('The quick brown fox', 12, preserveWords: true);

// The quick...
```

<a name="method-str-lower"></a>
#### `Str::lower()` {.collection-method}

El método `Str::lower` convierte la cadena indicada a minúsculas:

```php
use Illuminate\Support\Str;

$converted = Str::lower('LARAVEL');

// laravel
```

<a name="method-str-markdown"></a>
#### `Str::markdown()` {.collection-method}

El método `Str::markdown` convierte el Markdown de tipo GitHub en HTML usando [CommonMark](https://commonmark.thephpleague.com/):

```php
use Illuminate\Support\Str;

$html = Str::markdown('# Laravel');

// <h1>Laravel</h1>

$html = Str::markdown('# Taylor <b>Otwell</b>', [
    'html_input' => 'strip',
]);

// <h1>Taylor Otwell</h1>
```

#### Seguridad de Markdown

De forma predeterminada, Markdown admite HTML sin procesar, lo que expondrá vulnerabilidades de Cross-Site Scripting (XSS) cuando se usa con entrada del usuario sin procesar. Según la [documentación de seguridad de CommonMark](https://commonmark.thephpleague.com/security/), puede usar la opción `html_input` para escapar o eliminar el HTML sin procesar, y la opción `allow_unsafe_links` para especificar si se permiten enlaces inseguros. Si necesita permitir algo de HTML sin procesar, debe pasar el Markdown compilado a través de un purificador de HTML:

```php
use Illuminate\Support\Str;

Str::markdown('Inject: <script>alert("Hello XSS!");</script>', [
    'html_input' => 'strip',
    'allow_unsafe_links' => false,
]);

// <p>Inject: alert(&quot;Hello XSS!&quot;);</p>
```

<a name="method-str-mask"></a>
#### `Str::mask()` {.collection-method}

El método `Str::mask` enmascara una parte de una cadena con un carácter repetido y puede usarse para ofuscar segmentos de cadenas como direcciones de correo electrónico y números de teléfono:

```php
use Illuminate\Support\Str;

$string = Str::mask('taylor@example.com', '*', 3);

// tay***************
```

Si es necesario, puede proporcionar un número negativo como tercer argumento del método `mask`, lo que instruirá al método para que comience a enmascarar a la distancia indicada desde el final de la cadena:

```php
$string = Str::mask('taylor@example.com', '*', -15, 3);

// tay***@example.com
```

<a name="method-str-match"></a>
#### `Str::match()` {.collection-method}

El método `Str::match` devolverá la parte de una cadena que coincide con un patrón de expresión regular indicado:

```php
use Illuminate\Support\Str;

$result = Str::match('/bar/', 'foo bar');

// 'bar'

$result = Str::match('/foo (.*)/', 'foo bar');

// 'bar'
```

<a name="method-str-match-all"></a>
#### `Str::matchAll()` {.collection-method}

El método `Str::matchAll` devolverá una colección que contiene las partes de una cadena que coinciden con un patrón de expresión regular indicado:

```php
use Illuminate\Support\Str;

$result = Str::matchAll('/bar/', 'bar foo bar');

// collect(['bar', 'bar'])
```

Si especifica un grupo coincidente dentro de la expresión, Laravel devolverá una colección de las coincidencias del primer grupo coincidente:

```php
use Illuminate\Support\Str;

$result = Str::matchAll('/f(\w*)/', 'bar fun bar fly');

// collect(['un', 'ly']);
```

Si no se encuentran coincidencias, se devolverá una colección vacía.

<a name="method-str-is-match"></a>
#### `Str::isMatch()` {.collection-method}

El método `Str::isMatch` devolverá `true` si la cadena coincide con una expresión regular indicada:

```php
use Illuminate\Support\Str;

$result = Str::isMatch('/foo (.*)/', 'foo bar');

// true

$result = Str::isMatch('/foo (.*)/', 'laravel');

// false
```

<a name="method-str-ordered-uuid"></a>
#### `Str::orderedUuid()` {.collection-method}

El método `Str::orderedUuid` genera un UUID con la "marca de tiempo primero" que puede almacenarse de forma eficiente en una columna de base de datos indexada. Cada UUID generado con este método se ordenará después de los UUID generados anteriormente con el método:

```php
use Illuminate\Support\Str;

return (string) Str::orderedUuid();
```

<a name="method-str-padboth"></a>
#### `Str::padBoth()` {.collection-method}

El método `Str::padBoth` envuelve la función `str_pad` de PHP y rellena ambos lados de una cadena con otra cadena hasta que la cadena final alcance una longitud deseada:

```php
use Illuminate\Support\Str;

$padded = Str::padBoth('James', 10, '_');

// '__James___'

$padded = Str::padBoth('James', 10);

// '  James   '
```

<a name="method-str-padleft"></a>
#### `Str::padLeft()` {.collection-method}

El método `Str::padLeft` envuelve la función `str_pad` de PHP y rellena el lado izquierdo de una cadena con otra cadena hasta que la cadena final alcance una longitud deseada:

```php
use Illuminate\Support\Str;

$padded = Str::padLeft('James', 10, '-=');

// '-=-=-James'

$padded = Str::padLeft('James', 10);

// '     James'
```

<a name="method-str-padright"></a>
#### `Str::padRight()` {.collection-method}

El método `Str::padRight` envuelve la función `str_pad` de PHP y rellena el lado derecho de una cadena con otra cadena hasta que la cadena final alcance una longitud deseada:

```php
use Illuminate\Support\Str;

$padded = Str::padRight('James', 10, '-');

// 'James-----'

$padded = Str::padRight('James', 10);

// 'James     '
```

<a name="method-str-password"></a>
#### `Str::password()` {.collection-method}

El método `Str::password` puede usarse para generar una contraseña aleatoria y segura de una longitud indicada. La contraseña constará de una combinación de letras, números y símbolos. De forma predeterminada, las contraseñas tienen 32 caracteres:

```php
use Illuminate\Support\Str;

$password = Str::password();

// 'EbJo2vE-AS:U,$%_gkrV4n,q~1xy/-_4'

$password = Str::password(12);

// 'qwuar>#V|i]N'
```

<a name="method-str-counted"></a>
#### `Str::counted()` {.collection-method}

El método `Str::counted` convierte una cadena de palabra en singular a su forma en singular o plural según la cantidad indicada y antepone la cantidad formateada al resultado:

```php
use Illuminate\Support\Str;

$label = Str::counted('order', 1);

// 1 order

$label = Str::counted('order', 1000);

// 1,000 orders
```

<a name="method-str-plural"></a>
#### `Str::plural()` {.collection-method}

El método `Str::plural` convierte una cadena de palabra en singular a su forma en plural. Esta función admite [cualquiera de los idiomas admitidos por el pluralizador de Laravel](/docs/{{version}}/localization#pluralization-language):

```php
use Illuminate\Support\Str;

$plural = Str::plural('car');

// cars

$plural = Str::plural('child');

// children
```

Puede proporcionar un entero como segundo argumento de la función para obtener la forma en singular o plural de la cadena:

```php
use Illuminate\Support\Str;

$plural = Str::plural('child', 2);

// children

$singular = Str::plural('child', 1);

// child
```

El argumento `prependCount` puede proporcionarse para anteponer la cantidad formateada de `$count` a la cadena en plural:

```php
use Illuminate\Support\Str;

$label = Str::plural('car', 1000, prependCount: true);

// 1,000 cars
```

<a name="method-str-plural-studly"></a>
#### `Str::pluralStudly()` {.collection-method}

El método `Str::pluralStudly` convierte una cadena de palabra en singular formateada en tipo studly caps a su forma en plural. Esta función admite [cualquiera de los idiomas admitidos por el pluralizador de Laravel](/docs/{{version}}/localization#pluralization-language):

```php
use Illuminate\Support\Str;

$plural = Str::pluralStudly('VerifiedHuman');

// VerifiedHumans

$plural = Str::pluralStudly('UserFeedback');

// UserFeedback
```

Puede proporcionar un entero como segundo argumento de la función para obtener la forma en singular o plural de la cadena:

```php
use Illuminate\Support\Str;

$plural = Str::pluralStudly('VerifiedHuman', 2);

// VerifiedHumans

$singular = Str::pluralStudly('VerifiedHuman', 1);

// VerifiedHuman
```

<a name="method-str-position"></a>
#### `Str::position()` {.collection-method}

El método `Str::position` devuelve la posición de la primera aparición de una subcadena en una cadena. Si la subcadena no existe en la cadena indicada, se devuelve `false`:

```php
use Illuminate\Support\Str;

$position = Str::position('Hello, World!', 'Hello');

// 0

$position = Str::position('Hello, World!', 'W');

// 7
```

<a name="method-str-random"></a>
#### `Str::random()` {.collection-method}

El método `Str::random` genera una cadena aleatoria de la longitud especificada. Esta función usa la función `random_bytes` de PHP:

```php
use Illuminate\Support\Str;

$random = Str::random(40);
```

Durante las pruebas, puede ser útil "simular" el valor que devuelve el método `Str::random`. Para lograrlo, puede usar el método `createRandomStringsUsing`:

```php
Str::createRandomStringsUsing(function () {
    return 'fake-random-string';
});
```

Para indicar al método `random` que vuelva a generar cadenas aleatorias normalmente, puede invocar el método `createRandomStringsNormally`:

```php
Str::createRandomStringsNormally();
```

<a name="method-str-remove"></a>
#### `Str::remove()` {.collection-method}

El método `Str::remove` elimina el valor indicado o el arreglo de valores indicado de la cadena:

```php
use Illuminate\Support\Str;

$string = 'Peter Piper picked a peck of pickled peppers.';

$removed = Str::remove('e', $string);

// Ptr Pipr pickd a pck of pickld ppprs.
```

También puede pasar `false` como tercer argumento del método `remove` para ignorar las mayúsculas y minúsculas al eliminar cadenas.

<a name="method-str-repeat"></a>
#### `Str::repeat()` {.collection-method}

El método `Str::repeat` repite la cadena indicada:

```php
use Illuminate\Support\Str;

$string = 'a';

$repeat = Str::repeat($string, 5);

// aaaaa
```

<a name="method-str-replace"></a>
#### `Str::replace()` {.collection-method}

El método `Str::replace` reemplaza una cadena indicada dentro de la cadena:

```php
use Illuminate\Support\Str;

$string = 'Laravel 11.x';

$replaced = Str::replace('11.x', '12.x', $string);

// Laravel 12.x
```

El método `replace` también acepta un argumento `caseSensitive`. De forma predeterminada, el método `replace` distingue entre mayúsculas y minúsculas:

```php
$replaced = Str::replace(
    'php',
    'Laravel',
    'PHP Framework for Web Artisans',
    caseSensitive: false
);

// Laravel Framework for Web Artisans
```

<a name="method-str-replace-array"></a>
#### `Str::replaceArray()` {.collection-method}

El método `Str::replaceArray` reemplaza un valor indicado en la cadena de forma secuencial usando un arreglo:

```php
use Illuminate\Support\Str;

$string = 'The event will take place between ? and ?';

$replaced = Str::replaceArray('?', ['8:30', '9:00'], $string);

// The event will take place between 8:30 and 9:00
```

<a name="method-str-replace-first"></a>
#### `Str::replaceFirst()` {.collection-method}

El método `Str::replaceFirst` reemplaza la primera aparición de un valor indicado en una cadena:

```php
use Illuminate\Support\Str;

$replaced = Str::replaceFirst('the', 'a', 'the quick brown fox jumps over the lazy dog');

// a quick brown fox jumps over the lazy dog
```

<a name="method-str-replace-last"></a>
#### `Str::replaceLast()` {.collection-method}

El método `Str::replaceLast` reemplaza la última aparición de un valor indicado en una cadena:

```php
use Illuminate\Support\Str;

$replaced = Str::replaceLast('the', 'a', 'the quick brown fox jumps over the lazy dog');

// the quick brown fox jumps over a lazy dog
```

<a name="method-str-replace-matches"></a>
#### `Str::replaceMatches()` {.collection-method}

El método `Str::replaceMatches` reemplaza todas las partes de una cadena que coinciden con un patrón por la cadena de reemplazo indicada:

```php
use Illuminate\Support\Str;

$replaced = Str::replaceMatches(
    pattern: '/[^A-Za-z0-9]++/',
    replace: '',
    subject: '(+1) 501-555-1000'
);

// '15015551000'
```

El método `replaceMatches` también acepta un closure que se invocará con cada parte de la cadena que coincida con el patrón indicado, lo que le permite realizar la lógica de reemplazo dentro del closure y devolver el valor reemplazado:

```php
use Illuminate\Support\Str;

$replaced = Str::replaceMatches('/\d/', function (array $matches) {
    return '['.$matches[0].']';
}, '123');

// '[1][2][3]'
```

<a name="method-str-replace-start"></a>
#### `Str::replaceStart()` {.collection-method}

El método `Str::replaceStart` reemplaza la primera aparición del valor indicado solo si el valor aparece al principio de la cadena:

```php
use Illuminate\Support\Str;

$replaced = Str::replaceStart('Hello', 'Laravel', 'Hello World');

// Laravel World

$replaced = Str::replaceStart('World', 'Laravel', 'Hello World');

// Hello World
```

<a name="method-str-replace-end"></a>
#### `Str::replaceEnd()` {.collection-method}

El método `Str::replaceEnd` reemplaza la última aparición del valor indicado solo si el valor aparece al final de la cadena:

```php
use Illuminate\Support\Str;

$replaced = Str::replaceEnd('World', 'Laravel', 'Hello World');

// Hello Laravel

$replaced = Str::replaceEnd('Hello', 'Laravel', 'Hello World');

// Hello World
```

<a name="method-str-reverse"></a>
#### `Str::reverse()` {.collection-method}

El método `Str::reverse` invierte la cadena indicada:

```php
use Illuminate\Support\Str;

$reversed = Str::reverse('Hello World');

// dlroW olleH
```

<a name="method-str-singular"></a>
#### `Str::singular()` {.collection-method}

El método `Str::singular` convierte una cadena a su forma en singular. Esta función admite [cualquiera de los idiomas admitidos por el pluralizador de Laravel](/docs/{{version}}/localization#pluralization-language):

```php
use Illuminate\Support\Str;

$singular = Str::singular('cars');

// car

$singular = Str::singular('children');

// child
```

<a name="method-str-slug"></a>
#### `Str::slug()` {.collection-method}

El método `Str::slug` genera un "slug" adecuado para URL a partir de la cadena indicada:

```php
use Illuminate\Support\Str;

$slug = Str::slug('Laravel 5 Framework', '-');

// laravel-5-framework
```

<a name="method-snake-case"></a>
#### `Str::snake()` {.collection-method}

El método `Str::snake` convierte la cadena indicada a `snake_case`:

```php
use Illuminate\Support\Str;

$converted = Str::snake('fooBar');

// foo_bar

$converted = Str::snake('fooBar', '-');

// foo-bar
```

<a name="method-str-squish"></a>
#### `Str::squish()` {.collection-method}

El método `Str::squish` elimina todos los espacios en blanco innecesarios de una cadena, incluidos los espacios en blanco innecesarios entre palabras:

```php
use Illuminate\Support\Str;

$string = Str::squish('    laravel    framework    ');

// laravel framework
```

<a name="method-str-start"></a>
#### `Str::start()` {.collection-method}

El método `Str::start` agrega una sola aparición del valor indicado a una cadena si no comienza ya con ese valor:

```php
use Illuminate\Support\Str;

$adjusted = Str::start('this/string', '/');

// /this/string

$adjusted = Str::start('/this/string', '/');

// /this/string
```

<a name="method-starts-with"></a>
#### `Str::startsWith()` {.collection-method}

El método `Str::startsWith` determina si la cadena indicada comienza con el valor indicado:

```php
use Illuminate\Support\Str;

$result = Str::startsWith('This is my name', 'This');

// true
```

Si se pasa un arreglo de posibles valores, el método `startsWith` devolverá `true` si la cadena comienza con cualquiera de los valores indicados:

```php
$result = Str::startsWith('This is my name', ['This', 'That', 'There']);

// true
```

<a name="method-studly-case"></a>
#### `Str::studly()` {.collection-method}

El método `Str::studly` convierte la cadena indicada a `StudlyCase`:

```php
use Illuminate\Support\Str;

$converted = Str::studly('foo_bar');

// FooBar
```

<a name="method-str-substr"></a>
#### `Str::substr()` {.collection-method}

El método `Str::substr` devuelve la parte de la cadena especificada por los parámetros de inicio y longitud:

```php
use Illuminate\Support\Str;

$converted = Str::substr('The Laravel Framework', 4, 7);

// Laravel
```

<a name="method-str-substrcount"></a>
#### `Str::substrCount()` {.collection-method}

El método `Str::substrCount` devuelve el número de apariciones de un valor indicado en la cadena indicada:

```php
use Illuminate\Support\Str;

$count = Str::substrCount('If you like ice cream, you will like snow cones.', 'like');

// 2
```

<a name="method-str-substrreplace"></a>
#### `Str::substrReplace()` {.collection-method}

El método `Str::substrReplace` reemplaza texto dentro de una parte de una cadena, comenzando en la posición especificada por el tercer argumento y reemplazando el número de caracteres especificado por el cuarto argumento. Pasar `0` como cuarto argumento del método insertará la cadena en la posición especificada sin reemplazar ninguno de los caracteres existentes de la cadena:

```php
use Illuminate\Support\Str;

$result = Str::substrReplace('1300', ':', 2);
// 13:

$result = Str::substrReplace('1300', ':', 2, 0);
// 13:00
```

<a name="method-str-swap"></a>
#### `Str::swap()` {.collection-method}

El método `Str::swap` reemplaza varios valores en la cadena indicada usando la función `strtr` de PHP:

```php
use Illuminate\Support\Str;

$string = Str::swap([
    'Tacos' => 'Burritos',
    'great' => 'fantastic',
], 'Tacos are great!');

// Burritos are fantastic!
```

<a name="method-take"></a>
#### `Str::take()` {.collection-method}

El método `Str::take` devuelve un número especificado de caracteres desde el principio de una cadena:

```php
use Illuminate\Support\Str;

$taken = Str::take('Build something amazing!', 5);

// Build
```

<a name="method-title-case"></a>
#### `Str::title()` {.collection-method}

El método `Str::title` convierte la cadena indicada a `Title Case`:

```php
use Illuminate\Support\Str;

$converted = Str::title('a nice title uses the correct case');

// A Nice Title Uses The Correct Case
```

<a name="method-str-to-base64"></a>
#### `Str::toBase64()` {.collection-method}

El método `Str::toBase64` convierte la cadena indicada a Base64:

```php
use Illuminate\Support\Str;

$base64 = Str::toBase64('Laravel');

// TGFyYXZlbA==
```

<a name="method-str-transliterate"></a>
#### `Str::transliterate()` {.collection-method}

El método `Str::transliterate` intentará convertir una cadena indicada a su representación ASCII más cercana:

```php
use Illuminate\Support\Str;

$email = Str::transliterate('ⓣⓔⓢⓣ@ⓛⓐⓡⓐⓥⓔⓛ.ⓒⓞⓜ');

// 'test@laravel.com'
```

<a name="method-str-trim"></a>
#### `Str::trim()` {.collection-method}

El método `Str::trim` elimina espacios en blanco (u otros caracteres) del principio y del final de la cadena indicada. A diferencia de la función nativa `trim` de PHP, el método `Str::trim` también elimina los caracteres de espacio en blanco unicode:

```php
use Illuminate\Support\Str;

$string = Str::trim(' foo bar ');

// 'foo bar'
```

<a name="method-str-ltrim"></a>
#### `Str::ltrim()` {.collection-method}

El método `Str::ltrim` elimina espacios en blanco (u otros caracteres) del principio de la cadena indicada. A diferencia de la función nativa `ltrim` de PHP, el método `Str::ltrim` también elimina los caracteres de espacio en blanco unicode:

```php
use Illuminate\Support\Str;

$string = Str::ltrim('  foo bar  ');

// 'foo bar  '
```

<a name="method-str-rtrim"></a>
#### `Str::rtrim()` {.collection-method}

El método `Str::rtrim` elimina espacios en blanco (u otros caracteres) del final de la cadena indicada. A diferencia de la función nativa `rtrim` de PHP, el método `Str::rtrim` también elimina los caracteres de espacio en blanco unicode:

```php
use Illuminate\Support\Str;

$string = Str::rtrim('  foo bar  ');

// '  foo bar'
```

<a name="method-str-ucfirst"></a>
#### `Str::ucfirst()` {.collection-method}

El método `Str::ucfirst` devuelve la cadena indicada con el primer carácter en mayúscula:

```php
use Illuminate\Support\Str;

$string = Str::ucfirst('foo bar');

// Foo bar
```

<a name="method-str-ucsplit"></a>
#### `Str::ucsplit()` {.collection-method}

El método `Str::ucsplit` divide la cadena indicada en un arreglo por caracteres en mayúscula:

```php
use Illuminate\Support\Str;

$segments = Str::ucsplit('FooBar');

// [0 => 'Foo', 1 => 'Bar']
```

<a name="method-str-ucwords"></a>
#### `Str::ucwords()` {.collection-method}

El método `Str::ucwords` convierte el primer carácter de cada palabra de la cadena indicada a mayúscula:

```php
use Illuminate\Support\Str;

$string = Str::ucwords('laravel framework');

// Laravel Framework
```

<a name="method-str-upper"></a>
#### `Str::upper()` {.collection-method}

El método `Str::upper` convierte la cadena indicada a mayúsculas:

```php
use Illuminate\Support\Str;

$string = Str::upper('laravel');

// LARAVEL
```

<a name="method-str-ulid"></a>
#### `Str::ulid()` {.collection-method}

El método `Str::ulid` genera un ULID, que es un identificador único compacto ordenado por tiempo:

```php
use Illuminate\Support\Str;

return (string) Str::ulid();

// 01gd6r360bp37zj17nxb55yv40
```

Si desea obtener una instancia de fecha `Illuminate\Support\Carbon` que represente la fecha y hora en que se creó un ULID indicado, puede usar el método `createFromId` proporcionado por la integración de Carbon de Laravel:

```php
use Illuminate\Support\Carbon;
use Illuminate\Support\Str;

$date = Carbon::createFromId((string) Str::ulid());
```

Durante las pruebas, puede ser útil "simular" el valor que devuelve el método `Str::ulid`. Para lograrlo, puede usar el método `createUlidsUsing`:

```php
use Symfony\Component\Uid\Ulid;

Str::createUlidsUsing(function () {
    return new Ulid('01HRDBNHHCKNW2AK4Z29SN82T9');
});
```

Para indicar al método `ulid` que vuelva a generar ULID normalmente, puede invocar el método `createUlidsNormally`:

```php
Str::createUlidsNormally();
```

<a name="method-str-unwrap"></a>
#### `Str::unwrap()` {.collection-method}

El método `Str::unwrap` elimina las cadenas especificadas del principio y del final de una cadena indicada:

```php
use Illuminate\Support\Str;

Str::unwrap('-Laravel-', '-');

// Laravel

Str::unwrap('{framework: "Laravel"}', '{', '}');

// framework: "Laravel"
```

<a name="method-str-uuid"></a>
#### `Str::uuid()` {.collection-method}

El método `Str::uuid` genera un UUID (versión 4):

```php
use Illuminate\Support\Str;

return (string) Str::uuid();
```

Durante las pruebas, puede ser útil "simular" el valor que devuelve el método `Str::uuid`. Para lograrlo, puede usar el método `createUuidsUsing`:

```php
use Ramsey\Uuid\Uuid;

Str::createUuidsUsing(function () {
    return Uuid::fromString('eadbfeac-5258-45c2-bab7-ccb9b5ef74f9');
});
```

Para indicar al método `uuid` que vuelva a generar UUID normalmente, puede invocar el método `createUuidsNormally`:

```php
Str::createUuidsNormally();
```

<a name="method-str-uuid7"></a>
#### `Str::uuid7()` {.collection-method}

El método `Str::uuid7` genera un UUID (versión 7):

```php
use Illuminate\Support\Str;

return (string) Str::uuid7();
```

Puede pasarse un `DateTimeInterface` como parámetro opcional, que se usará para generar el UUID ordenado:

```php
return (string) Str::uuid7(time: now());
```

<a name="method-str-word-count"></a>
#### `Str::wordCount()` {.collection-method}

El método `Str::wordCount` devuelve el número de palabras que contiene una cadena:

```php
use Illuminate\Support\Str;

Str::wordCount('Hello, world!'); // 2
```

<a name="method-str-word-wrap"></a>
#### `Str::wordWrap()` {.collection-method}

El método `Str::wordWrap` ajusta el ancho de una cadena a un número indicado de caracteres:

```php
use Illuminate\Support\Str;

$text = "The quick brown fox jumped over the lazy dog.";

Str::wordWrap($text, characters: 20, break: "<br />\n");

/*
The quick brown fox<br />
jumped over the lazy<br />
dog.
*/
```

<a name="method-str-words"></a>
#### `Str::words()` {.collection-method}

El método `Str::words` limita el número de palabras de una cadena. Se puede pasar una cadena adicional a este método mediante su tercer argumento para especificar qué cadena debe agregarse al final de la cadena truncada:

```php
use Illuminate\Support\Str;

return Str::words('Perfectly balanced, as all things should be.', 3, ' >>>');

// Perfectly balanced, as >>>
```

<a name="method-str-wrap"></a>
#### `Str::wrap()` {.collection-method}

El método `Str::wrap` envuelve la cadena indicada con una cadena adicional o un par de cadenas:

```php
use Illuminate\Support\Str;

Str::wrap('Laravel', '"');

// "Laravel"

Str::wrap('is', before: 'This ', after: ' Laravel!');

// This is Laravel!
```

<a name="method-str"></a>
#### `str()` {.collection-method}

La función `str` devuelve una nueva instancia de `Illuminate\Support\Stringable` de la cadena indicada. Esta función es equivalente al método `Str::of`:

```php
$string = str('Taylor')->append(' Otwell');

// 'Taylor Otwell'
```

Si no se proporciona ningún argumento a la función `str`, la función devuelve un objeto que redirige las llamadas a métodos a `Illuminate\Support\Str`:

```php
$snake = str()->snake('FooBar');

// 'foo_bar'
```

<a name="method-trans"></a>
#### `trans()` {.collection-method}

La función `trans` traduce la clave de traducción indicada usando sus [archivos de idioma](/docs/{{version}}/localization):

```php
echo trans('messages.welcome');
```

Si la clave de traducción indicada no existe, la función `trans` devolverá la clave indicada. Por lo tanto, usando el ejemplo anterior, la función `trans` devolvería `messages.welcome` si la clave de traducción no existe.

<a name="method-trans-choice"></a>
#### `trans_choice()` {.collection-method}

La función `trans_choice` traduce la clave de traducción indicada con flexión:

```php
echo trans_choice('messages.notifications', $unreadCount);
```

Si la clave de traducción indicada no existe, la función `trans_choice` devolverá la clave indicada. Por lo tanto, usando el ejemplo anterior, la función `trans_choice` devolvería `messages.notifications` si la clave de traducción no existe.

<a name="fluent-strings"></a>
## Cadenas fluidas

Las cadenas fluidas proporcionan una interfaz más fluida y orientada a objetos para trabajar con valores de cadena, lo que le permite encadenar varias operaciones de cadena usando una sintaxis más legible en comparación con las operaciones de cadena tradicionales.

<a name="method-fluent-str-after"></a>
#### `after` {.collection-method}

El método `after` devuelve todo lo que sigue al valor indicado en una cadena. Se devolverá la cadena completa si el valor no existe dentro de la cadena:

```php
use Illuminate\Support\Str;

$slice = Str::of('This is my name')->after('This is');

// ' my name'
```

<a name="method-fluent-str-after-last"></a>
#### `afterLast` {.collection-method}

El método `afterLast` devuelve todo lo que sigue a la última aparición del valor indicado en una cadena. Se devolverá la cadena completa si el valor no existe dentro de la cadena:

```php
use Illuminate\Support\Str;

$slice = Str::of('App\Http\Controllers\Controller')->afterLast('\\');

// 'Controller'
```

<a name="method-fluent-str-apa"></a>
#### `apa` {.collection-method}

El método `apa` convierte la cadena indicada a formato de título siguiendo las [directrices de APA](https://apastyle.apa.org/style-grammar-guidelines/capitalization/title-case):

```php
use Illuminate\Support\Str;

$converted = Str::of('a nice title uses the correct case')->apa();

// A Nice Title Uses the Correct Case
```

<a name="method-fluent-str-append"></a>
#### `append` {.collection-method}

El método `append` agrega los valores indicados a la cadena:

```php
use Illuminate\Support\Str;

$string = Str::of('Taylor')->append(' Otwell');

// 'Taylor Otwell'
```

<a name="method-fluent-str-ascii"></a>
#### `ascii` {.collection-method}

El método `ascii` intentará transliterar la cadena a un valor ASCII:

```php
use Illuminate\Support\Str;

$string = Str::of('ü')->ascii();

// 'u'
```

<a name="method-fluent-str-basename"></a>
#### `basename` {.collection-method}

El método `basename` devolverá el componente de nombre final de la cadena indicada:

```php
use Illuminate\Support\Str;

$string = Str::of('/foo/bar/baz')->basename();

// 'baz'
```

Si es necesario, puede proporcionar una "extensión" que se eliminará del componente final:

```php
use Illuminate\Support\Str;

$string = Str::of('/foo/bar/baz.jpg')->basename('.jpg');

// 'baz'
```

<a name="method-fluent-str-before"></a>
#### `before` {.collection-method}

El método `before` devuelve todo lo que precede al valor indicado en una cadena:

```php
use Illuminate\Support\Str;

$slice = Str::of('This is my name')->before('my name');

// 'This is '
```

<a name="method-fluent-str-before-last"></a>
#### `beforeLast` {.collection-method}

El método `beforeLast` devuelve todo lo que precede a la última aparición del valor indicado en una cadena:

```php
use Illuminate\Support\Str;

$slice = Str::of('This is my name')->beforeLast('is');

// 'This '
```

<a name="method-fluent-str-between"></a>
#### `between` {.collection-method}

El método `between` devuelve la parte de una cadena que está entre dos valores:

```php
use Illuminate\Support\Str;

$converted = Str::of('This is my name')->between('This', 'name');

// ' is my '
```

<a name="method-fluent-str-between-first"></a>
#### `betweenFirst` {.collection-method}

El método `betweenFirst` devuelve la parte más pequeña posible de una cadena que está entre dos valores:

```php
use Illuminate\Support\Str;

$converted = Str::of('[a] bc [d]')->betweenFirst('[', ']');

// 'a'
```

<a name="method-fluent-str-camel"></a>
#### `camel` {.collection-method}

El método `camel` convierte la cadena indicada a `camelCase`:

```php
use Illuminate\Support\Str;

$converted = Str::of('foo_bar')->camel();

// 'fooBar'
```

<a name="method-fluent-str-char-at"></a>
#### `charAt` {.collection-method}

El método `charAt` devuelve el carácter en el índice especificado. Si el índice está fuera de límites, se devuelve `false`:

```php
use Illuminate\Support\Str;

$character = Str::of('This is my name.')->charAt(6);

// 's'
```

<a name="method-fluent-str-class-basename"></a>
#### `classBasename` {.collection-method}

El método `classBasename` devuelve el nombre de la clase de la clase indicada sin el espacio de nombres de la clase:

```php
use Illuminate\Support\Str;

$class = Str::of('Foo\Bar\Baz')->classBasename();

// 'Baz'
```

<a name="method-fluent-str-chop-start"></a>
#### `chopStart` {.collection-method}

El método `chopStart` elimina la primera aparición del valor indicado solo si el valor aparece al principio de la cadena:

```php
use Illuminate\Support\Str;

$url = Str::of('https://laravel.com')->chopStart('https://');

// 'laravel.com'
```

También puede pasar un arreglo. Si la cadena comienza con cualquiera de los valores del arreglo, ese valor se eliminará de la cadena:

```php
use Illuminate\Support\Str;

$url = Str::of('http://laravel.com')->chopStart(['https://', 'http://']);

// 'laravel.com'
```

<a name="method-fluent-str-chop-end"></a>
#### `chopEnd` {.collection-method}

El método `chopEnd` elimina la última aparición del valor indicado solo si el valor aparece al final de la cadena:

```php
use Illuminate\Support\Str;

$url = Str::of('https://laravel.com')->chopEnd('.com');

// 'https://laravel'
```

También puede pasar un arreglo. Si la cadena termina con cualquiera de los valores del arreglo, ese valor se eliminará de la cadena:

```php
use Illuminate\Support\Str;

$url = Str::of('http://laravel.com')->chopEnd(['.com', '.io']);

// 'http://laravel'
```

<a name="method-fluent-str-contains"></a>
#### `contains` {.collection-method}

El método `contains` determina si la cadena indicada contiene el valor indicado. De forma predeterminada, este método distingue entre mayúsculas y minúsculas:

```php
use Illuminate\Support\Str;

$contains = Str::of('This is my name')->contains('my');

// true
```

También puede pasar un arreglo de valores para determinar si la cadena indicada contiene alguno de los valores del arreglo:

```php
use Illuminate\Support\Str;

$contains = Str::of('This is my name')->contains(['my', 'foo']);

// true
```

Puede desactivar la distinción entre mayúsculas y minúsculas estableciendo el argumento `ignoreCase` en `true`:

```php
use Illuminate\Support\Str;

$contains = Str::of('This is my name')->contains('MY', ignoreCase: true);

// true
```

<a name="method-fluent-str-contains-all"></a>
#### `containsAll` {.collection-method}

El método `containsAll` determina si la cadena indicada contiene todos los valores del arreglo indicado:

```php
use Illuminate\Support\Str;

$containsAll = Str::of('This is my name')->containsAll(['my', 'name']);

// true
```

Puede desactivar la distinción entre mayúsculas y minúsculas estableciendo el argumento `ignoreCase` en `true`:

```php
use Illuminate\Support\Str;

$containsAll = Str::of('This is my name')->containsAll(['MY', 'NAME'], ignoreCase: true);

// true
```

<a name="method-fluent-str-decrypt"></a>
#### `decrypt` {.collection-method}

El método `decrypt` [descifra](/docs/{{version}}/encryption) la cadena cifrada:

```php
use Illuminate\Support\Str;

$decrypted = $encrypted->decrypt();

// 'secret'
```

Para la operación inversa de `decrypt`, consulte el método [encrypt](#method-fluent-str-encrypt).

<a name="method-fluent-str-deduplicate"></a>
#### `deduplicate` {.collection-method}

El método `deduplicate` reemplaza las apariciones consecutivas de un carácter por una sola aparición de ese carácter en la cadena indicada. De forma predeterminada, el método reduce los espacios repetidos a un solo espacio:

```php
use Illuminate\Support\Str;

$result = Str::of('The   Laravel   Framework')->deduplicate();

// The Laravel Framework
```

Puede especificar un carácter diferente para reducir repeticiones pasándolo como primer argumento del método:

```php
use Illuminate\Support\Str;

$result = Str::of('The---Laravel---Framework')->deduplicate('-');

// The-Laravel-Framework
```

<a name="method-fluent-str-dirname"></a>
#### `dirname` {.collection-method}

El método `dirname` devuelve la parte del directorio principal de la cadena indicada:

```php
use Illuminate\Support\Str;

$string = Str::of('/foo/bar/baz')->dirname();

// '/foo/bar'
```

Si es necesario, puede especificar cuántos niveles de directorio desea recortar de la cadena:

```php
use Illuminate\Support\Str;

$string = Str::of('/foo/bar/baz')->dirname(2);

// '/foo'
```

<a name="method-fluent-str-doesnt-contain"></a>
#### `doesntContain()` {.collection-method}

El método `doesntContain` determina si la cadena indicada no contiene el valor indicado. Este método es la operación inversa del método [contains](#method-fluent-str-contains). De forma predeterminada, este método distingue entre mayúsculas y minúsculas:

```php
use Illuminate\Support\Str;

$doesntContain = Str::of('This is name')->doesntContain('my');

// true
```

También puede pasar un arreglo de valores para determinar si la cadena indicada no contiene ninguno de los valores del arreglo:

```php
use Illuminate\Support\Str;

$doesntContain = Str::of('This is name')->doesntContain(['my', 'framework']);

// true
```

Puede desactivar la distinción entre mayúsculas y minúsculas estableciendo el argumento `ignoreCase` en `true`:

```php
use Illuminate\Support\Str;

$doesntContain = Str::of('This is my name')->doesntContain('MY', ignoreCase: true);

// false
```

<a name="method-fluent-str-doesnt-end-with"></a>
#### `doesntEndWith` {.collection-method}

El método `doesntEndWith` determina si la cadena indicada no termina con el valor indicado:

```php
use Illuminate\Support\Str;

$result = Str::of('This is my name')->doesntEndWith('dog');

// true
```

También puede pasar un arreglo de valores para determinar si la cadena indicada no termina con ninguno de los valores del arreglo:

```php
use Illuminate\Support\Str;

$result = Str::of('This is my name')->doesntEndWith(['this', 'foo']);

// true

$result = Str::of('This is my name')->doesntEndWith(['name', 'foo']);

// false
```

<a name="method-fluent-str-doesnt-start-with"></a>
#### `doesntStartWith` {.collection-method}

El método `doesntStartWith` determina si la cadena indicada no comienza con el valor indicado:

```php
use Illuminate\Support\Str;

$result = Str::of('This is my name')->doesntStartWith('That');

// true
```

También puede pasar un arreglo de valores para determinar si la cadena indicada no comienza con ninguno de los valores del arreglo:

```php
use Illuminate\Support\Str;

$result = Str::of('This is my name')->doesntStartWith(['What', 'That', 'There']);

// true
```

<a name="method-fluent-str-encrypt"></a>
#### `encrypt` {.collection-method}

El método `encrypt` [cifra](/docs/{{version}}/encryption) la cadena:

```php
use Illuminate\Support\Str;

$encrypted = Str::of('secret')->encrypt();
```

Para la operación inversa de `encrypt`, consulte el método [decrypt](#method-fluent-str-decrypt).

<a name="method-fluent-str-ends-with"></a>
#### `endsWith` {.collection-method}

El método `endsWith` determina si la cadena indicada termina con el valor indicado:

```php
use Illuminate\Support\Str;

$result = Str::of('This is my name')->endsWith('name');

// true
```

También puede pasar un arreglo de valores para determinar si la cadena indicada termina con alguno de los valores del arreglo:

```php
use Illuminate\Support\Str;

$result = Str::of('This is my name')->endsWith(['name', 'foo']);

// true

$result = Str::of('This is my name')->endsWith(['this', 'foo']);

// false
```

<a name="method-fluent-str-exactly"></a>
#### `exactly` {.collection-method}

El método `exactly` determina si la cadena indicada coincide exactamente con otra cadena:

```php
use Illuminate\Support\Str;

$result = Str::of('Laravel')->exactly('Laravel');

// true
```

<a name="method-fluent-str-excerpt"></a>
#### `excerpt` {.collection-method}

El método `excerpt` extrae un fragmento de la cadena que coincide con la primera aparición de una frase dentro de esa cadena:

```php
use Illuminate\Support\Str;

$excerpt = Str::of('This is my name')->excerpt('my', [
    'radius' => 3
]);

// '...is my na...'
```

La opción `radius`, que tiene un valor predeterminado de `100`, le permite definir el número de caracteres que deben aparecer a cada lado de la cadena truncada.

Además, puede usar la opción `omission` para cambiar la cadena que se antepondrá y se agregará al final de la cadena truncada:

```php
use Illuminate\Support\Str;

$excerpt = Str::of('This is my name')->excerpt('name', [
    'radius' => 3,
    'omission' => '(...) '
]);

// '(...) my name'
```

<a name="method-fluent-str-explode"></a>
#### `explode` {.collection-method}

El método `explode` divide la cadena por el delimitador indicado y devuelve una colección que contiene cada sección de la cadena dividida:

```php
use Illuminate\Support\Str;

$collection = Str::of('foo bar baz')->explode(' ');

// collect(['foo', 'bar', 'baz'])
```

<a name="method-fluent-str-finish"></a>
#### `finish` {.collection-method}

El método `finish` agrega una sola aparición del valor indicado a una cadena si no termina ya con ese valor:

```php
use Illuminate\Support\Str;

$adjusted = Str::of('this/string')->finish('/');

// this/string/

$adjusted = Str::of('this/string/')->finish('/');

// this/string/
```

<a name="method-fluent-str-from-base64"></a>
#### `fromBase64` {.collection-method}

El método `fromBase64` decodifica la cadena Base64 indicada:

```php
use Illuminate\Support\Str;

$decoded = Str::of('TGFyYXZlbA==')->fromBase64();

// Laravel
```

<a name="method-fluent-str-hash"></a>
#### `hash` {.collection-method}

El método `hash` calcula el hash de la cadena usando el [algoritmo](https://www.php.net/manual/en/function.hash-algos.php) indicado:

```php
use Illuminate\Support\Str;

$hashed = Str::of('secret')->hash(algorithm: 'sha256');

// '2bb80d537b1da3e38bd30361aa855686bde0eacd7162fef6a25fe97bf527a25b'
```

<a name="method-fluent-str-headline"></a>
#### `headline` {.collection-method}

El método `headline` convertirá las cadenas delimitadas por mayúsculas y minúsculas, guiones o guiones bajos en una cadena delimitada por espacios con la primera letra de cada palabra en mayúscula:

```php
use Illuminate\Support\Str;

$headline = Str::of('taylor_otwell')->headline();

// Taylor Otwell

$headline = Str::of('EmailNotificationSent')->headline();

// Email Notification Sent
```

<a name="method-fluent-str-initials"></a>
#### `initials` {.collection-method}

El método `initials` convertirá la cadena a sus iniciales:

```php
use Illuminate\Support\Str;

$initials = Str::of('Taylor Otwell')->initials()->upper();

// TO
```

<a name="method-fluent-str-inline-markdown"></a>
#### `inlineMarkdown` {.collection-method}

El método `inlineMarkdown` convierte el Markdown de tipo GitHub en HTML en línea usando [CommonMark](https://commonmark.thephpleague.com/). Sin embargo, a diferencia del método `markdown`, no envuelve todo el HTML generado en un elemento de nivel de bloque:

```php
use Illuminate\Support\Str;

$html = Str::of('**Laravel**')->inlineMarkdown();

// <strong>Laravel</strong>
```

#### Seguridad de Markdown

De forma predeterminada, Markdown admite HTML sin procesar, lo que expondrá vulnerabilidades de Cross-Site Scripting (XSS) cuando se usa con entrada del usuario sin procesar. Según la [documentación de seguridad de CommonMark](https://commonmark.thephpleague.com/security/), puede usar la opción `html_input` para escapar o eliminar el HTML sin procesar, y la opción `allow_unsafe_links` para especificar si se permiten enlaces inseguros. Si necesita permitir algo de HTML sin procesar, debe pasar el Markdown compilado a través de un purificador de HTML:

```php
use Illuminate\Support\Str;

Str::of('Inject: <script>alert("Hello XSS!");</script>')->inlineMarkdown([
    'html_input' => 'strip',
    'allow_unsafe_links' => false,
]);

// Inject: alert(&quot;Hello XSS!&quot;);
```

<a name="method-fluent-str-is"></a>
#### `is` {.collection-method}

El método `is` determina si una cadena indicada coincide con un patrón indicado. Los asteriscos pueden usarse como comodines

```php
use Illuminate\Support\Str;

$matches = Str::of('foobar')->is('foo*');

// true

$matches = Str::of('foobar')->is('baz*');

// false
```

<a name="method-fluent-str-is-ascii"></a>
#### `isAscii` {.collection-method}

El método `isAscii` determina si una cadena indicada es una cadena ASCII:

```php
use Illuminate\Support\Str;

$result = Str::of('Taylor')->isAscii();

// true

$result = Str::of('ü')->isAscii();

// false
```

<a name="method-fluent-str-is-blank"></a>
#### `isBlank` {.collection-method}

El método `isBlank` determina si la cadena indicada está en blanco. Una cadena se considera en blanco si está vacía o solo contiene espacios en blanco:

```php
use Illuminate\Support\Str;

$result = Str::of('   ')->isBlank();

// true

$result = Str::of('<p> </p>')->stripTags()->isBlank();

// true

$result = Str::of('0')->isBlank();

// false
```

<a name="method-fluent-str-is-not-blank"></a>
#### `isNotBlank` {.collection-method}

El método `isNotBlank` determina si la cadena indicada no está en blanco:

```php
use Illuminate\Support\Str;

$result = Str::of('   ')->isNotBlank();

// false

$result = Str::of('Laravel')->isNotBlank();

// true
```

<a name="method-fluent-str-is-empty"></a>
#### `isEmpty` {.collection-method}

El método `isEmpty` determina si la cadena indicada está vacía:

```php
use Illuminate\Support\Str;

$result = Str::of('  ')->trim()->isEmpty();

// true

$result = Str::of('Laravel')->trim()->isEmpty();

// false
```

<a name="method-fluent-str-is-not-empty"></a>
#### `isNotEmpty` {.collection-method}

El método `isNotEmpty` determina si la cadena indicada no está vacía:

```php
use Illuminate\Support\Str;

$result = Str::of('  ')->trim()->isNotEmpty();

// false

$result = Str::of('Laravel')->trim()->isNotEmpty();

// true
```

<a name="method-fluent-str-is-json"></a>
#### `isJson` {.collection-method}

El método `isJson` determina si una cadena indicada es JSON válido:

```php
use Illuminate\Support\Str;

$result = Str::of('[1,2,3]')->isJson();

// true

$result = Str::of('{"first": "John", "last": "Doe"}')->isJson();

// true

$result = Str::of('{first: "John", last: "Doe"}')->isJson();

// false
```

<a name="method-fluent-str-is-ulid"></a>
#### `isUlid` {.collection-method}

El método `isUlid` determina si una cadena indicada es un ULID:

```php
use Illuminate\Support\Str;

$result = Str::of('01gd6r360bp37zj17nxb55yv40')->isUlid();

// true

$result = Str::of('Taylor')->isUlid();

// false
```

<a name="method-fluent-str-is-url"></a>
#### `isUrl` {.collection-method}

El método `isUrl` determina si una cadena indicada es una URL:

```php
use Illuminate\Support\Str;

$result = Str::of('http://example.com')->isUrl();

// true

$result = Str::of('Taylor')->isUrl();

// false
```

El método `isUrl` considera válidos una amplia variedad de protocolos. Sin embargo, puede especificar los protocolos que deben considerarse válidos proporcionándolos al método `isUrl`:

```php
$result = Str::of('http://example.com')->isUrl(['http', 'https']);
```

<a name="method-fluent-str-is-uuid"></a>
#### `isUuid` {.collection-method}

El método `isUuid` determina si una cadena indicada es un UUID:

```php
use Illuminate\Support\Str;

$result = Str::of('5ace9ab9-e9cf-4ec6-a19d-5881212a452c')->isUuid();

// true

$result = Str::of('Taylor')->isUuid();

// false
```

También puede validar que el UUID indicado coincide con una especificación de UUID por versión (1, 3, 4, 5, 6, 7 u 8):

```php
use Illuminate\Support\Str;

$isUuid = Str::of('a0a2a2d2-0b87-4a18-83f2-2529882be2de')->isUuid(version: 4);

// true

$isUuid = Str::of('a0a2a2d2-0b87-4a18-83f2-2529882be2de')->isUuid(version: 1);

// false
```

<a name="method-fluent-str-kebab"></a>
#### `kebab` {.collection-method}

El método `kebab` convierte la cadena indicada a `kebab-case`:

```php
use Illuminate\Support\Str;

$converted = Str::of('fooBar')->kebab();

// foo-bar
```

<a name="method-fluent-str-lcfirst"></a>
#### `lcfirst` {.collection-method}

El método `lcfirst` devuelve la cadena indicada con el primer carácter en minúscula:

```php
use Illuminate\Support\Str;

$string = Str::of('Foo Bar')->lcfirst();

// foo Bar
```

<a name="method-fluent-str-length"></a>
#### `length` {.collection-method}

El método `length` devuelve la longitud de la cadena indicada:

```php
use Illuminate\Support\Str;

$length = Str::of('Laravel')->length();

// 7
```

<a name="method-fluent-str-limit"></a>
#### `limit` {.collection-method}

El método `limit` trunca la cadena indicada a la longitud especificada:

```php
use Illuminate\Support\Str;

$truncated = Str::of('The quick brown fox jumps over the lazy dog')->limit(20);

// The quick brown fox...
```

También puede pasar un segundo argumento para cambiar la cadena que se agregará al final de la cadena truncada:

```php
$truncated = Str::of('The quick brown fox jumps over the lazy dog')->limit(20, ' (...)');

// The quick brown fox (...)
```

Si desea conservar palabras completas al truncar la cadena, puede utilizar el argumento `preserveWords`. Cuando este argumento es `true`, la cadena se truncará hasta el límite de palabra completa más cercano:

```php
$truncated = Str::of('The quick brown fox')->limit(12, preserveWords: true);

// The quick...
```

<a name="method-fluent-str-lower"></a>
#### `lower` {.collection-method}

El método `lower` convierte la cadena indicada a minúsculas:

```php
use Illuminate\Support\Str;

$result = Str::of('LARAVEL')->lower();

// 'laravel'
```

<a name="method-fluent-str-markdown"></a>
#### `markdown` {.collection-method}

El método `markdown` convierte el Markdown de tipo GitHub en HTML:

```php
use Illuminate\Support\Str;

$html = Str::of('# Laravel')->markdown();

// <h1>Laravel</h1>

$html = Str::of('# Taylor <b>Otwell</b>')->markdown([
    'html_input' => 'strip',
]);

// <h1>Taylor Otwell</h1>
```

#### Seguridad de Markdown

De forma predeterminada, Markdown admite HTML sin procesar, lo que expondrá vulnerabilidades de Cross-Site Scripting (XSS) cuando se usa con entrada del usuario sin procesar. Según la [documentación de seguridad de CommonMark](https://commonmark.thephpleague.com/security/), puede usar la opción `html_input` para escapar o eliminar el HTML sin procesar, y la opción `allow_unsafe_links` para especificar si se permiten enlaces inseguros. Si necesita permitir algo de HTML sin procesar, debe pasar el Markdown compilado a través de un purificador de HTML:

```php
use Illuminate\Support\Str;

Str::of('Inject: <script>alert("Hello XSS!");</script>')->markdown([
    'html_input' => 'strip',
    'allow_unsafe_links' => false,
]);

// <p>Inject: alert(&quot;Hello XSS!&quot;);</p>
```

<a name="method-fluent-str-mask"></a>
#### `mask` {.collection-method}

El método `mask` enmascara una parte de una cadena con un carácter repetido y puede usarse para ofuscar segmentos de cadenas como direcciones de correo electrónico y números de teléfono:

```php
use Illuminate\Support\Str;

$string = Str::of('taylor@example.com')->mask('*', 3);

// tay***************
```

Si es necesario, puede proporcionar números negativos como segundo o tercer argumento del método `mask`, lo que instruirá al método para que comience a enmascarar a la distancia indicada desde el final de la cadena:

```php
$string = Str::of('taylor@example.com')->mask('*', -15, 3);

// tay***@example.com

$string = Str::of('taylor@example.com')->mask('*', 4, -4);

// tayl**********.com
```

<a name="method-fluent-str-match"></a>
#### `match` {.collection-method}

El método `match` devolverá la parte de una cadena que coincide con un patrón de expresión regular indicado:

```php
use Illuminate\Support\Str;

$result = Str::of('foo bar')->match('/bar/');

// 'bar'

$result = Str::of('foo bar')->match('/foo (.*)/');

// 'bar'
```

<a name="method-fluent-str-match-all"></a>
#### `matchAll` {.collection-method}

El método `matchAll` devolverá una colección que contiene las partes de una cadena que coinciden con un patrón de expresión regular indicado:

```php
use Illuminate\Support\Str;

$result = Str::of('bar foo bar')->matchAll('/bar/');

// collect(['bar', 'bar'])
```

Si especifica un grupo coincidente dentro de la expresión, Laravel devolverá una colección de las coincidencias del primer grupo coincidente:

```php
use Illuminate\Support\Str;

$result = Str::of('bar fun bar fly')->matchAll('/f(\w*)/');

// collect(['un', 'ly']);
```

Si no se encuentran coincidencias, se devolverá una colección vacía.

<a name="method-fluent-str-is-match"></a>
#### `isMatch` {.collection-method}

El método `isMatch` devolverá `true` si la cadena coincide con una expresión regular indicada:

```php
use Illuminate\Support\Str;

$result = Str::of('foo bar')->isMatch('/foo (.*)/');

// true

$result = Str::of('laravel')->isMatch('/foo (.*)/');

// false
```

<a name="method-fluent-str-new-line"></a>
#### `newLine` {.collection-method}

El método `newLine` agrega un carácter de "fin de línea" a una cadena:

```php
use Illuminate\Support\Str;

$padded = Str::of('Laravel')->newLine()->append('Framework');

// 'Laravel
//  Framework'
```

<a name="method-fluent-str-padboth"></a>
#### `padBoth` {.collection-method}

El método `padBoth` envuelve la función `str_pad` de PHP y rellena ambos lados de una cadena con otra cadena hasta que la cadena final alcance la longitud deseada:

```php
use Illuminate\Support\Str;

$padded = Str::of('James')->padBoth(10, '_');

// '__James___'

$padded = Str::of('James')->padBoth(10);

// '  James   '
```

<a name="method-fluent-str-padleft"></a>
#### `padLeft` {.collection-method}

El método `padLeft` envuelve la función `str_pad` de PHP y rellena el lado izquierdo de una cadena con otra cadena hasta que la cadena final alcance la longitud deseada:

```php
use Illuminate\Support\Str;

$padded = Str::of('James')->padLeft(10, '-=');

// '-=-=-James'

$padded = Str::of('James')->padLeft(10);

// '     James'
```

<a name="method-fluent-str-padright"></a>
#### `padRight` {.collection-method}

El método `padRight` envuelve la función `str_pad` de PHP y rellena el lado derecho de una cadena con otra cadena hasta que la cadena final alcance la longitud deseada:

```php
use Illuminate\Support\Str;

$padded = Str::of('James')->padRight(10, '-');

// 'James-----'

$padded = Str::of('James')->padRight(10);

// 'James     '
```

<a name="method-fluent-str-pipe"></a>
#### `pipe` {.collection-method}

El método `pipe` le permite transformar la cadena pasando su valor actual al callable indicado:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$hash = Str::of('Laravel')->pipe('md5')->prepend('Checksum: ');

// 'Checksum: a5c95b86291ea299fcbe64458ed12702'

$closure = Str::of('foo')->pipe(function (Stringable $str) {
    return 'bar';
});

// 'bar'
```

<a name="method-fluent-str-counted"></a>
#### `counted` {.collection-method}

El método `counted` convierte una cadena de palabra en singular a su forma en singular o plural según la cantidad indicada y antepone la cantidad formateada al resultado:

```php
use Illuminate\Support\Str;

$label = Str::of('order')->counted(1);

// 1 order

$label = Str::of('order')->counted(1000);

// 1,000 orders
```

<a name="method-fluent-str-plural"></a>
#### `plural` {.collection-method}

El método `plural` convierte una cadena de palabra en singular a su forma en plural. Esta función admite [cualquiera de los idiomas admitidos por el pluralizador de Laravel](/docs/{{version}}/localization#pluralization-language):

```php
use Illuminate\Support\Str;

$plural = Str::of('car')->plural();

// cars

$plural = Str::of('child')->plural();

// children
```

Puede proporcionar un argumento entero a la función para obtener la forma en singular o plural de la cadena:

```php
use Illuminate\Support\Str;

$plural = Str::of('child')->plural(2);

// children

$plural = Str::of('child')->plural(1);

// child
```

Puede proporcionar el argumento `prependCount` para anteponer la cantidad formateada de `$count` a la cadena en plural:

```php
use Illuminate\Support\Str;

$label = Str::of('car')->plural(1000, prependCount: true);

// 1,000 cars
```

<a name="method-fluent-str-position"></a>
#### `position` {.collection-method}

El método `position` devuelve la posición de la primera aparición de una subcadena en una cadena. Si la subcadena no existe dentro de la cadena, se devuelve `false`:

```php
use Illuminate\Support\Str;

$position = Str::of('Hello, World!')->position('Hello');

// 0

$position = Str::of('Hello, World!')->position('W');

// 7
```

<a name="method-fluent-str-prepend"></a>
#### `prepend` {.collection-method}

El método `prepend` antepone los valores indicados a la cadena:

```php
use Illuminate\Support\Str;

$string = Str::of('Framework')->prepend('Laravel ');

// Laravel Framework
```

<a name="method-fluent-str-remove"></a>
#### `remove` {.collection-method}

El método `remove` elimina el valor indicado o el arreglo de valores indicado de la cadena:

```php
use Illuminate\Support\Str;

$string = Str::of('Arkansas is quite beautiful!')->remove('quite ');

// Arkansas is beautiful!
```

También puede pasar `false` como segundo parámetro para ignorar las mayúsculas y minúsculas al eliminar cadenas.

<a name="method-fluent-str-repeat"></a>
#### `repeat` {.collection-method}

El método `repeat` repite la cadena indicada:

```php
use Illuminate\Support\Str;

$repeated = Str::of('a')->repeat(5);

// aaaaa
```

<a name="method-fluent-str-replace"></a>
#### `replace` {.collection-method}

El método `replace` reemplaza una cadena indicada dentro de la cadena:

```php
use Illuminate\Support\Str;

$replaced = Str::of('Laravel 6.x')->replace('6.x', '7.x');

// Laravel 7.x
```

El método `replace` también acepta un argumento `caseSensitive`. De forma predeterminada, el método `replace` distingue entre mayúsculas y minúsculas:

```php
$replaced = Str::of('macOS 13.x')->replace(
    'macOS', 'iOS', caseSensitive: false
);
```

<a name="method-fluent-str-replace-array"></a>
#### `replaceArray` {.collection-method}

El método `replaceArray` reemplaza un valor indicado en la cadena de forma secuencial usando un arreglo:

```php
use Illuminate\Support\Str;

$string = 'The event will take place between ? and ?';

$replaced = Str::of($string)->replaceArray('?', ['8:30', '9:00']);

// The event will take place between 8:30 and 9:00
```

<a name="method-fluent-str-replace-first"></a>
#### `replaceFirst` {.collection-method}

El método `replaceFirst` reemplaza la primera aparición de un valor indicado en una cadena:

```php
use Illuminate\Support\Str;

$replaced = Str::of('the quick brown fox jumps over the lazy dog')->replaceFirst('the', 'a');

// a quick brown fox jumps over the lazy dog
```

<a name="method-fluent-str-replace-last"></a>
#### `replaceLast` {.collection-method}

El método `replaceLast` reemplaza la última aparición de un valor indicado en una cadena:

```php
use Illuminate\Support\Str;

$replaced = Str::of('the quick brown fox jumps over the lazy dog')->replaceLast('the', 'a');

// the quick brown fox jumps over a lazy dog
```

<a name="method-fluent-str-replace-matches"></a>
#### `replaceMatches` {.collection-method}

El método `replaceMatches` reemplaza todas las partes de una cadena que coinciden con un patrón por la cadena de reemplazo indicada:

```php
use Illuminate\Support\Str;

$replaced = Str::of('(+1) 501-555-1000')->replaceMatches('/[^A-Za-z0-9]++/', '');

// '15015551000'
```

El método `replaceMatches` también acepta un closure que se invocará con cada parte de la cadena que coincida con el patrón indicado, lo que le permite realizar la lógica de reemplazo dentro del closure y devolver el valor reemplazado:

```php
use Illuminate\Support\Str;

$replaced = Str::of('123')->replaceMatches('/\d/', function (array $matches) {
    return '['.$matches[0].']';
});

// '[1][2][3]'
```

<a name="method-fluent-str-replace-start"></a>
#### `replaceStart` {.collection-method}

El método `replaceStart` reemplaza la primera aparición del valor indicado solo si el valor aparece al principio de la cadena:

```php
use Illuminate\Support\Str;

$replaced = Str::of('Hello World')->replaceStart('Hello', 'Laravel');

// Laravel World

$replaced = Str::of('Hello World')->replaceStart('World', 'Laravel');

// Hello World
```

<a name="method-fluent-str-replace-end"></a>
#### `replaceEnd` {.collection-method}

El método `replaceEnd` reemplaza la última aparición del valor indicado solo si el valor aparece al final de la cadena:

```php
use Illuminate\Support\Str;

$replaced = Str::of('Hello World')->replaceEnd('World', 'Laravel');

// Hello Laravel

$replaced = Str::of('Hello World')->replaceEnd('Hello', 'Laravel');

// Hello World
```

<a name="method-fluent-str-scan"></a>
#### `scan` {.collection-method}

El método `scan` analiza la entrada de una cadena en una colección según un formato admitido por la [función `sscanf` de PHP](https://www.php.net/manual/en/function.sscanf.php):

```php
use Illuminate\Support\Str;

$collection = Str::of('filename.jpg')->scan('%[^.].%s');

// collect(['filename', 'jpg'])
```

<a name="method-fluent-str-singular"></a>
#### `singular` {.collection-method}

El método `singular` convierte una cadena a su forma en singular. Esta función admite [cualquiera de los idiomas admitidos por el pluralizador de Laravel](/docs/{{version}}/localization#pluralization-language):

```php
use Illuminate\Support\Str;

$singular = Str::of('cars')->singular();

// car

$singular = Str::of('children')->singular();

// child
```

<a name="method-fluent-str-slug"></a>
#### `slug` {.collection-method}

El método `slug` genera un "slug" adecuado para URL a partir de la cadena indicada:

```php
use Illuminate\Support\Str;

$slug = Str::of('Laravel Framework')->slug('-');

// laravel-framework
```

<a name="method-fluent-str-snake"></a>
#### `snake` {.collection-method}

El método `snake` convierte la cadena indicada a `snake_case`:

```php
use Illuminate\Support\Str;

$converted = Str::of('fooBar')->snake();

// foo_bar
```

<a name="method-fluent-str-split"></a>
#### `split` {.collection-method}

El método `split` divide una cadena en una colección usando una expresión regular:

```php
use Illuminate\Support\Str;

$segments = Str::of('one, two, three')->split('/[\s,]+/');

// collect(["one", "two", "three"])
```

<a name="method-fluent-str-squish"></a>
#### `squish` {.collection-method}

El método `squish` elimina todos los espacios en blanco innecesarios de una cadena, incluidos los espacios en blanco innecesarios entre palabras:

```php
use Illuminate\Support\Str;

$string = Str::of('    laravel    framework    ')->squish();

// laravel framework
```

<a name="method-fluent-str-start"></a>
#### `start` {.collection-method}

El método `start` agrega una sola aparición del valor indicado a una cadena si no comienza ya con ese valor:

```php
use Illuminate\Support\Str;

$adjusted = Str::of('this/string')->start('/');

// /this/string

$adjusted = Str::of('/this/string')->start('/');

// /this/string
```

<a name="method-fluent-str-starts-with"></a>
#### `startsWith` {.collection-method}

El método `startsWith` determina si la cadena indicada comienza con el valor indicado:

```php
use Illuminate\Support\Str;

$result = Str::of('This is my name')->startsWith('This');

// true
```

También puede pasar un arreglo de valores para determinar si la cadena indicada comienza con cualquiera de los valores del arreglo:

```php
use Illuminate\Support\Str;

$result = Str::of('This is my name')->startsWith(['This', 'That']);

// true
```

<a name="method-fluent-str-strip-tags"></a>
#### `stripTags` {.collection-method}

El método `stripTags` elimina todas las etiquetas HTML y PHP de una cadena:

```php
use Illuminate\Support\Str;

$result = Str::of('<a href="https://laravel.com">Taylor <b>Otwell</b></a>')->stripTags();

// Taylor Otwell

$result = Str::of('<a href="https://laravel.com">Taylor <b>Otwell</b></a>')->stripTags('<b>');

// Taylor <b>Otwell</b>
```

<a name="method-fluent-str-studly"></a>
#### `studly` {.collection-method}

El método `studly` convierte la cadena indicada a `StudlyCase`:

```php
use Illuminate\Support\Str;

$converted = Str::of('foo_bar')->studly();

// FooBar
```

<a name="method-fluent-str-substr"></a>
#### `substr` {.collection-method}

El método `substr` devuelve la parte de la cadena especificada por los parámetros de inicio y longitud indicados:

```php
use Illuminate\Support\Str;

$string = Str::of('Laravel Framework')->substr(8);

// Framework

$string = Str::of('Laravel Framework')->substr(8, 5);

// Frame
```

<a name="method-fluent-str-substrreplace"></a>
#### `substrReplace` {.collection-method}

El método `substrReplace` reemplaza texto dentro de una parte de una cadena, comenzando en la posición especificada por el segundo argumento y reemplazando el número de caracteres especificado por el tercer argumento. Pasar `0` como tercer argumento del método insertará la cadena en la posición especificada sin reemplazar ninguno de los caracteres existentes de la cadena:

```php
use Illuminate\Support\Str;

$string = Str::of('1300')->substrReplace(':', 2);

// 13:

$string = Str::of('The Framework')->substrReplace(' Laravel', 3, 0);

// The Laravel Framework
```

<a name="method-fluent-str-swap"></a>
#### `swap` {.collection-method}

El método `swap` reemplaza varios valores en la cadena usando la función `strtr` de PHP:

```php
use Illuminate\Support\Str;

$string = Str::of('Tacos are great!')
    ->swap([
        'Tacos' => 'Burritos',
        'great' => 'fantastic',
    ]);

// Burritos are fantastic!
```

<a name="method-fluent-str-take"></a>
#### `take` {.collection-method}

El método `take` devuelve un número especificado de caracteres desde el principio de la cadena:

```php
use Illuminate\Support\Str;

$taken = Str::of('Build something amazing!')->take(5);

// Build
```

<a name="method-fluent-str-tap"></a>
#### `tap` {.collection-method}

El método `tap` pasa la cadena al closure indicado, lo que le permite examinar la cadena e interactuar con ella sin afectar a la cadena misma. El método `tap` devuelve la cadena original independientemente de lo que devuelva el closure:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('Laravel')
    ->append(' Framework')
    ->tap(function (Stringable $string) {
        dump('String after append: '.$string);
    })
    ->upper();

// LARAVEL FRAMEWORK
```

<a name="method-fluent-str-test"></a>
#### `test` {.collection-method}

El método `test` determina si una cadena coincide con el patrón de expresión regular indicado:

```php
use Illuminate\Support\Str;

$result = Str::of('Laravel Framework')->test('/Laravel/');

// true
```

<a name="method-fluent-str-title"></a>
#### `title` {.collection-method}

El método `title` convierte la cadena indicada a `Title Case`:

```php
use Illuminate\Support\Str;

$converted = Str::of('a nice title uses the correct case')->title();

// A Nice Title Uses The Correct Case
```

<a name="method-fluent-str-to-base64"></a>
#### `toBase64` {.collection-method}

El método `toBase64` convierte la cadena indicada a Base64:

```php
use Illuminate\Support\Str;

$base64 = Str::of('Laravel')->toBase64();

// TGFyYXZlbA==
```

<a name="method-fluent-str-to-html-string"></a>
#### `toHtmlString` {.collection-method}

El método `toHtmlString` convierte la cadena indicada en una instancia de `Illuminate\Support\HtmlString`, que no se escapará al renderizarse en plantillas Blade:

```php
use Illuminate\Support\Str;

$htmlString = Str::of('Nuno Maduro')->toHtmlString();
```

<a name="method-fluent-str-to-uri"></a>
#### `toUri` {.collection-method}

El método `toUri` convierte la cadena indicada en una instancia de [Illuminate\Support\Uri](/docs/{{version}}/helpers#uri):

```php
use Illuminate\Support\Str;

$uri = Str::of('https://example.com')->toUri();
```

<a name="method-fluent-str-transliterate"></a>
#### `transliterate` {.collection-method}

El método `transliterate` intentará convertir una cadena indicada a su representación ASCII más cercana:

```php
use Illuminate\Support\Str;

$email = Str::of('ⓣⓔⓢⓣ@ⓛⓐⓡⓐⓥⓔⓛ.ⓒⓞⓜ')->transliterate();

// 'test@laravel.com'
```

<a name="method-fluent-str-trim"></a>
#### `trim` {.collection-method}

El método `trim` recorta la cadena indicada. A diferencia de la función nativa `trim` de PHP, el método `trim` de Laravel también elimina los caracteres de espacio en blanco unicode:

```php
use Illuminate\Support\Str;

$string = Str::of('  Laravel  ')->trim();

// 'Laravel'

$string = Str::of('/Laravel/')->trim('/');

// 'Laravel'
```

<a name="method-fluent-str-ltrim"></a>
#### `ltrim` {.collection-method}

El método `ltrim` recorta el lado izquierdo de la cadena. A diferencia de la función nativa `ltrim` de PHP, el método `ltrim` de Laravel también elimina los caracteres de espacio en blanco unicode:

```php
use Illuminate\Support\Str;

$string = Str::of('  Laravel  ')->ltrim();

// 'Laravel  '

$string = Str::of('/Laravel/')->ltrim('/');

// 'Laravel/'
```

<a name="method-fluent-str-rtrim"></a>
#### `rtrim` {.collection-method}

El método `rtrim` recorta el lado derecho de la cadena indicada. A diferencia de la función nativa `rtrim` de PHP, el método `rtrim` de Laravel también elimina los caracteres de espacio en blanco unicode:

```php
use Illuminate\Support\Str;

$string = Str::of('  Laravel  ')->rtrim();

// '  Laravel'

$string = Str::of('/Laravel/')->rtrim('/');

// '/Laravel'
```

<a name="method-fluent-str-ucfirst"></a>
#### `ucfirst` {.collection-method}

El método `ucfirst` devuelve la cadena indicada con el primer carácter en mayúscula:

```php
use Illuminate\Support\Str;

$string = Str::of('foo bar')->ucfirst();

// Foo bar
```

<a name="method-fluent-str-ucsplit"></a>
#### `ucsplit` {.collection-method}

El método `ucsplit` divide la cadena indicada en una colección por caracteres en mayúscula:

```php
use Illuminate\Support\Str;

$string = Str::of('Foo Bar')->ucsplit();

// collect(['Foo ', 'Bar'])
```

<a name="method-fluent-str-ucwords"></a>
#### `ucwords` {.collection-method}

El método `ucwords` convierte el primer carácter de cada palabra de la cadena indicada a mayúscula:

```php
use Illuminate\Support\Str;

$string = Str::of('laravel framework')->ucwords();

// Laravel Framework
```

<a name="method-fluent-str-unwrap"></a>
#### `unwrap` {.collection-method}

El método `unwrap` elimina las cadenas especificadas del principio y del final de una cadena indicada:

```php
use Illuminate\Support\Str;

Str::of('-Laravel-')->unwrap('-');

// Laravel

Str::of('{framework: "Laravel"}')->unwrap('{', '}');

// framework: "Laravel"
```

<a name="method-fluent-str-upper"></a>
#### `upper` {.collection-method}

El método `upper` convierte la cadena indicada a mayúsculas:

```php
use Illuminate\Support\Str;

$adjusted = Str::of('laravel')->upper();

// LARAVEL
```

<a name="method-fluent-str-when"></a>
#### `when` {.collection-method}

El método `when` invoca el closure indicado si una condición indicada es `true`. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('Taylor')
    ->when(true, function (Stringable $string) {
        return $string->append(' Otwell');
    });

// 'Taylor Otwell'
```

Si es necesario, puede pasar otro closure como tercer parámetro al método `when`. Este closure se ejecutará si el parámetro de condición se evalúa como `false`.

<a name="method-fluent-str-when-contains"></a>
#### `whenContains` {.collection-method}

El método `whenContains` invoca el closure indicado si la cadena contiene el valor indicado. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('tony stark')
    ->whenContains('tony', function (Stringable $string) {
        return $string->title();
    });

// 'Tony Stark'
```

Si es necesario, puede pasar otro closure como tercer parámetro. El closure se invocará si la cadena no contiene el valor indicado.

También puede pasar un arreglo de valores para determinar si la cadena indicada contiene alguno de los valores del arreglo:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('tony stark')
    ->whenContains(['tony', 'hulk'], function (Stringable $string) {
        return $string->title();
    });

// Tony Stark
```

<a name="method-fluent-str-when-contains-all"></a>
#### `whenContainsAll` {.collection-method}

El método `whenContainsAll` invoca el closure indicado si la cadena contiene todas las subcadenas indicadas. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('tony stark')
    ->whenContainsAll(['tony', 'stark'], function (Stringable $string) {
        return $string->title();
    });

// 'Tony Stark'
```

Si es necesario, puede pasar otro closure como tercer parámetro. El closure se invocará si el parámetro de condición se evalúa como `false`.

<a name="method-fluent-str-when-doesnt-end-with"></a>
#### `whenDoesntEndWith` {.collection-method}

El método `whenDoesntEndWith` invoca el closure indicado si la cadena no termina con la subcadena indicada. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('disney world')->whenDoesntEndWith('land', function (Stringable $string) {
    return $string->title();
});

// 'Disney World'
```

<a name="method-fluent-str-when-doesnt-start-with"></a>
#### `whenDoesntStartWith` {.collection-method}

El método `whenDoesntStartWith` invoca el closure indicado si la cadena no comienza con la subcadena indicada. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('disney world')->whenDoesntStartWith('sea', function (Stringable $string) {
    return $string->title();
});

// 'Disney World'
```

<a name="method-fluent-str-when-empty"></a>
#### `whenEmpty` {.collection-method}

El método `whenEmpty` invoca el closure indicado si la cadena está vacía. Si el closure devuelve un valor, ese valor también lo devolverá el método `whenEmpty`. Si el closure no devuelve un valor, se devolverá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('  ')->trim()->whenEmpty(function (Stringable $string) {
    return $string->prepend('Laravel');
});

// 'Laravel'
```

<a name="method-fluent-str-when-not-empty"></a>
#### `whenNotEmpty` {.collection-method}

El método `whenNotEmpty` invoca el closure indicado si la cadena no está vacía. Si el closure devuelve un valor, ese valor también lo devolverá el método `whenNotEmpty`. Si el closure no devuelve un valor, se devolverá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('Framework')->whenNotEmpty(function (Stringable $string) {
    return $string->prepend('Laravel ');
});

// 'Laravel Framework'
```

<a name="method-fluent-str-when-starts-with"></a>
#### `whenStartsWith` {.collection-method}

El método `whenStartsWith` invoca el closure indicado si la cadena comienza con la subcadena indicada. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('disney world')->whenStartsWith('disney', function (Stringable $string) {
    return $string->title();
});

// 'Disney World'
```

<a name="method-fluent-str-when-ends-with"></a>
#### `whenEndsWith` {.collection-method}

El método `whenEndsWith` invoca el closure indicado si la cadena termina con la subcadena indicada. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('disney world')->whenEndsWith('world', function (Stringable $string) {
    return $string->title();
});

// 'Disney World'
```

<a name="method-fluent-str-when-exactly"></a>
#### `whenExactly` {.collection-method}

El método `whenExactly` invoca el closure indicado si la cadena coincide exactamente con la cadena indicada. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('laravel')->whenExactly('laravel', function (Stringable $string) {
    return $string->title();
});

// 'Laravel'
```

<a name="method-fluent-str-when-not-exactly"></a>
#### `whenNotExactly` {.collection-method}

El método `whenNotExactly` invoca el closure indicado si la cadena no coincide exactamente con la cadena indicada. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('framework')->whenNotExactly('laravel', function (Stringable $string) {
    return $string->title();
});

// 'Framework'
```

<a name="method-fluent-str-when-is"></a>
#### `whenIs` {.collection-method}

El método `whenIs` invoca el closure indicado si la cadena coincide con un patrón indicado. Los asteriscos pueden usarse como comodines. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('foo/bar')->whenIs('foo/*', function (Stringable $string) {
    return $string->append('/baz');
});

// 'foo/bar/baz'
```

<a name="method-fluent-str-when-is-ascii"></a>
#### `whenIsAscii` {.collection-method}

El método `whenIsAscii` invoca el closure indicado si la cadena es ASCII de 7 bits. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('laravel')->whenIsAscii(function (Stringable $string) {
    return $string->title();
});

// 'Laravel'
```

<a name="method-fluent-str-when-is-ulid"></a>
#### `whenIsUlid` {.collection-method}

El método `whenIsUlid` invoca el closure indicado si la cadena es un ULID válido. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;

$string = Str::of('01gd6r360bp37zj17nxb55yv40')->whenIsUlid(function (Stringable $string) {
    return $string->substr(0, 8);
});

// '01gd6r36'
```

<a name="method-fluent-str-when-is-uuid"></a>
#### `whenIsUuid` {.collection-method}

El método `whenIsUuid` invoca el closure indicado si la cadena es un UUID válido. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('a0a2a2d2-0b87-4a18-83f2-2529882be2de')->whenIsUuid(function (Stringable $string) {
    return $string->substr(0, 8);
});

// 'a0a2a2d2'
```

<a name="method-fluent-str-when-test"></a>
#### `whenTest` {.collection-method}

El método `whenTest` invoca el closure indicado si la cadena coincide con la expresión regular indicada. El closure recibirá la instancia de cadena fluida:

```php
use Illuminate\Support\Str;
use Illuminate\Support\Stringable;

$string = Str::of('laravel framework')->whenTest('/laravel/', function (Stringable $string) {
    return $string->title();
});

// 'Laravel Framework'
```

<a name="method-fluent-str-word-count"></a>
#### `wordCount` {.collection-method}

El método `wordCount` devuelve el número de palabras que contiene una cadena:

```php
use Illuminate\Support\Str;

Str::of('Hello, world!')->wordCount(); // 2
```

<a name="method-fluent-str-words"></a>
#### `words` {.collection-method}

El método `words` limita el número de palabras de una cadena. Si es necesario, puede especificar una cadena adicional que se agregará al final de la cadena truncada:

```php
use Illuminate\Support\Str;

$string = Str::of('Perfectly balanced, as all things should be.')->words(3, ' >>>');

// Perfectly balanced, as >>>
```

<a name="method-fluent-str-wrap"></a>
#### `wrap` {.collection-method}

El método `wrap` envuelve la cadena indicada con una cadena adicional o un par de cadenas:

```php
use Illuminate\Support\Str;

Str::of('Laravel')->wrap('"');

// "Laravel"

Str::of('is')->wrap(before: 'This ', after: ' Laravel!');

// This is Laravel!
```
