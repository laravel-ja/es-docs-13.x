# Plantillas Blade

- [Introducción](#introduction)
    - [Potenciar Blade con Livewire](#supercharging-blade-with-livewire)
- [Mostrar datos](#displaying-data)
    - [Codificación de entidades HTML](#html-entity-encoding)
    - [Blade y frameworks de JavaScript](#blade-and-javascript-frameworks)
- [Directivas de Blade](#blade-directives)
    - [Sentencias condicionales](#if-statements)
    - [Sentencias switch](#switch-statements)
    - [Bucles](#loops)
    - [La variable del bucle](#the-loop-variable)
    - [Clases condicionales](#conditional-classes)
    - [Atributos adicionales](#additional-attributes)
    - [Inclusión de subvistas](#including-subviews)
    - [La directiva `@once`](#the-once-directive)
    - [PHP sin procesar](#raw-php)
    - [Fuentes](#fonts)
    - [Comentarios](#comments)
- [Componentes](#components)
    - [Renderización de componentes](#rendering-components)
    - [Componentes índice](#index-components)
    - [Pasar datos a componentes](#passing-data-to-components)
    - [Atributos de componentes](#component-attributes)
    - [Palabras clave reservadas](#reserved-keywords)
    - [Slots](#slots)
    - [Vistas de componentes en línea](#inline-component-views)
    - [Componentes dinámicos](#dynamic-components)
    - [Registro manual de componentes](#manually-registering-components)
- [Componentes anónimos](#anonymous-components)
    - [Componentes índice anónimos](#anonymous-index-components)
    - [Propiedades de datos / Atributos](#data-properties-attributes)
    - [Acceso a los datos del padre](#accessing-parent-data)
    - [Rutas de componentes anónimos](#anonymous-component-paths)
- [Creación de layouts](#building-layouts)
    - [Layouts con componentes](#layouts-using-components)
    - [Layouts con herencia de plantilla](#layouts-using-template-inheritance)
- [Formularios](#forms)
    - [Campo CSRF](#csrf-field)
    - [Campo del método](#method-field)
    - [Errores de validación](#validation-errors)
- [Pilas](#stacks)
- [Inyección de servicios](#service-injection)
- [Renderización de plantillas Blade en línea](#rendering-inline-blade-templates)
- [Renderización de fragmentos Blade](#rendering-blade-fragments)
- [Extensión de Blade](#extending-blade)
    - [Manejadores personalizados de echo](#custom-echo-handlers)
    - [Sentencias condicionales personalizadas](#custom-if-statements)

<a name="introduction"></a>
## Introducción

Blade es el motor de plantillas sencillo pero potente que se incluye con Laravel. A diferencia de algunos motores de plantillas de PHP, Blade no le impide usar código PHP sencillo en sus plantillas. De hecho, todas las plantillas Blade se compilan a código PHP sencillo y se almacenan en caché hasta que se modifican, lo que significa que Blade añade esencialmente cero sobrecarga a su aplicación. Los archivos de plantilla Blade usan la extensión de archivo `.blade.php` y suelen almacenarse en el directorio `resources/views`.

Las vistas Blade pueden devolverse desde rutas o controladores mediante la función auxiliar global `view`. Por supuesto, como se menciona en la documentación sobre [vistas](/docs/{{version}}/views), puede pasar datos a la vista Blade mediante el segundo argumento de la función auxiliar `view`:

```php
Route::get('/', function () {
    return view('greeting', ['name' => 'Finn']);
});
```

<a name="supercharging-blade-with-livewire"></a>
### Potenciar Blade con Livewire

¿Desea llevar sus plantillas Blade al siguiente nivel y crear interfaces dinámicas con facilidad? Eche un vistazo a [Laravel Livewire](https://livewire.laravel.com). Livewire le permite escribir componentes Blade mejorados con funcionalidad dinámica que, por lo general, solo sería posible mediante frameworks de frontend como React, Svelte o Vue, y ofrece un excelente enfoque para crear frontends modernos y reactivos sin las complejidades, la renderización del lado del cliente ni los pasos de compilación de muchos frameworks de JavaScript.

<a name="displaying-data"></a>
## Mostrar datos

Puede mostrar los datos que se pasan a sus vistas Blade encerrando la variable entre llaves. Por ejemplo, dada la siguiente ruta:

```php
Route::get('/', function () {
    return view('welcome', ['name' => 'Samantha']);
});
```

Puede mostrar el contenido de la variable `name` de la siguiente manera:

```blade
Hello, {{ $name }}.
```

> [!NOTE]
> Las sentencias de eco `{{ }}` de Blade se envían automáticamente a través de la función `htmlspecialchars` de PHP para prevenir ataques XSS.

No está limitado a mostrar el contenido de las variables pasadas a la vista. También puede mostrar el resultado de cualquier función de PHP. De hecho, puede colocar cualquier código PHP que desee dentro de una sentencia de eco de Blade:

```blade
The current UNIX timestamp is {{ time() }}.
```

<a name="html-entity-encoding"></a>
### Codificación de entidades HTML

De forma predeterminada, Blade (y la función `e` de Laravel) codificará dos veces las entidades HTML. Si desea desactivar la doble codificación, llame al método `Blade::withoutDoubleEncoding` desde el método `boot` de su `AppServiceProvider`:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Blade;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        Blade::withoutDoubleEncoding();
    }
}
```

<a name="displaying-unescaped-data"></a>
#### Mostrar datos sin escapar

De forma predeterminada, las sentencias `{{ }}` de Blade se envían automáticamente a través de la función `htmlspecialchars` de PHP para prevenir ataques XSS. Si no desea que sus datos se escapen, puede usar la siguiente sintaxis:

```blade
Hello, {!! $name !!}.
```

Como alternativa, puede encerrar una cadena en una instancia de `Illuminate\Support\HtmlString`. Blade no escapará estas instancias, incluso cuando se muestren mediante la sentencia `{{ }}`:

```php
use Illuminate\Support\HtmlString;

$name = new HtmlString('<strong>Taylor</strong>');
```

```blade
Hello, {{ $name }}.
```

> [!WARNING]
> Sea muy cuidadoso al mostrar contenido suministrado por los usuarios de su aplicación. Normalmente debería usar la sintaxis escapada con llaves dobles para prevenir ataques XSS al mostrar datos suministrados por el usuario.

<a name="blade-and-javascript-frameworks"></a>
### Blade y frameworks de JavaScript

Como muchos frameworks de JavaScript también usan llaves «curvas» para indicar que una expresión determinada debe mostrarse en el navegador, puede usar el símbolo `@` para indicar al motor de renderización de Blade que una expresión debe permanecer intacta. Por ejemplo:

```blade
<h1>Laravel</h1>

Hello, @{{ name }}.
```

En este ejemplo, Blade eliminará el símbolo `@`; sin embargo, la expresión `{{ name }}` permanecerá intacta para el motor de Blade, lo que permitirá que su framework de JavaScript la renderice.

El símbolo `@` también puede usarse para escapar directivas de Blade:

```blade
{{-- Blade template --}}
@@if()

<!-- Salida HTML-->
@if()
```

<a name="rendering-json"></a>
#### Renderizar JSON

A veces puede pasar un arreglo a su vista con la intención de renderizarlo como JSON para inicializar una variable de JavaScript. Por ejemplo:

```blade
<script>
    var app = <?php echo json_encode($array); ?>;
</script>
```

Sin embargo, en lugar de llamar manualmente a `json_encode`, puede usar el método `Illuminate\Support\Js::from`. El método `from` acepta los mismos argumentos que la función `json_encode` de PHP; sin embargo, garantizará que el JSON resultante se haya escapado correctamente para incluirlo dentro de comillas HTML. El método `from` devolverá una cadena con una sentencia de JavaScript `JSON.parse` que convertirá el objeto o arreglo dado en un objeto de JavaScript válido:

```blade
<script>
    var app = {{ Illuminate\Support\Js::from($array) }};
</script>
```

Las versiones más recientes del esqueleto de aplicación de Laravel incluyen una fachada `Js`, que proporciona acceso cómodo a esta funcionalidad dentro de sus plantillas Blade:

```blade
<script>
    var app = {{ Js::from($array) }};
</script>
```

> [!WARNING]
> Solo debe usar el método `Js::from` para renderizar variables existentes como JSON. La creación de plantillas Blade se basa en expresiones regulares y los intentos de pasar una expresión compleja a la directiva pueden provocar fallos inesperados.

<a name="the-at-verbatim-directive"></a>
#### La directiva `@verbatim`

Si está mostrando variables de JavaScript en una parte grande de su plantilla, puede encerrar el HTML en la directiva `@verbatim` para no tener que anteponer el símbolo `@` a cada sentencia de eco de Blade:

```blade
@verbatim
    <div class="container">
        Hello, {{ name }}.
    </div>
@endverbatim
```

<a name="blade-directives"></a>
## Directivas de Blade

Además de la herencia de plantilla y la visualización de datos, Blade también proporciona atajos cómodos para estructuras de control comunes de PHP, como las sentencias condicionales y los bucles. Estos atajos ofrecen una forma muy limpia y concisa de trabajar con estructuras de control de PHP, manteniendo al mismo tiempo una apariencia familiar respecto a sus equivalentes en PHP.

<a name="if-statements"></a>
### Sentencias condicionales

Puede construir sentencias `if` mediante las directivas `@if`, `@elseif`, `@else` y `@endif`. Estas directivas funcionan de forma idéntica a sus equivalentes en PHP:

```blade
@if (count($records) === 1)
    I have one record!
@elseif (count($records) > 1)
    I have multiple records!
@else
    I don't have any records!
@endif
```

Por conveniencia, Blade también proporciona una directiva `@unless`:

```blade
@unless (Auth::check())
    You are not signed in.
@endunless
```

Además de las directivas condicionales ya tratadas, las directivas `@isset` y `@empty` pueden usarse como atajos cómodos para sus respectivas funciones de PHP:

```blade
@isset($records)
    // $records está definido y no es null
@endisset

@empty($records)
    // $records is "empty"...
@endempty
```

<a name="authentication-directives"></a>
#### Directivas de autenticación

Las directivas `@auth` y `@guest` pueden usarse para determinar rápidamente si el usuario actual está [autenticado](/docs/{{version}}/authentication) o es un invitado:

```blade
@auth
    // The user is authenticated...
@endauth

@guest
    // The user is not authenticated...
@endguest
```

Si es necesario, puede especificar el guard de autenticación que debe comprobarse al usar las directivas `@auth` y `@guest`:

```blade
@auth('admin')
    // The user is authenticated...
@endauth

@guest('admin')
    // The user is not authenticated...
@endguest
```

<a name="environment-directives"></a>
#### Directivas de entorno

Puede comprobar si la aplicación se ejecuta en el entorno de producción mediante la directiva `@production`:

```blade
@production
    // Contenido específico de producción
@endproduction
```

O bien, puede determinar si la aplicación se ejecuta en un entorno específico mediante la directiva `@env`:

```blade
@env('staging')
    // The application is running in "staging"...
@endenv

@env(['staging', 'production'])
    // The application is running in "staging" or "production"...
@endenv
```

<a name="section-directives"></a>
#### Directivas de sección

Puede determinar si una sección de herencia de plantilla tiene contenido mediante la directiva `@hasSection`:

```blade
@hasSection('navigation')
    <div class="pull-right">
        @yield('navigation')
    </div>

    <div class="clearfix"></div>
@endif
```

Puede usar la directiva `sectionMissing` para determinar si una sección no tiene contenido:

```blade
@sectionMissing('navigation')
    <div class="pull-right">
        @include('default-navigation')
    </div>
@endif
```

<a name="session-directives"></a>
#### Directivas de sesión

La directiva `@session` puede usarse para determinar si existe un valor de [sesión](/docs/{{version}}/session). Si el valor de sesión existe, se evaluará el contenido de la plantilla dentro de las directivas `@session` y `@endsession`. Dentro del contenido de la directiva `@session`, puede mostrar la variable `$value` para mostrar el valor de sesión:

```blade
@session('status')
    <div class="p-4 bg-green-100">
        {{ $value }}
    </div>
@endsession
```

<a name="context-directives"></a>
#### Directivas de contexto

La directiva `@context` puede usarse para determinar si existe un valor de [contexto](/docs/{{version}}/context). Si el valor de contexto existe, se evaluará el contenido de la plantilla dentro de las directivas `@context` y `@endcontext`. Dentro del contenido de la directiva `@context`, puede mostrar la variable `$value` para mostrar el valor de contexto:

```blade
@context('canonical')
    <link href="{{ $value }}" rel="canonical">
@endcontext
```

<a name="switch-statements"></a>
### Sentencias switch

Las sentencias switch pueden construirse mediante las directivas `@switch`, `@case`, `@break`, `@default` y `@endswitch`:

```blade
@switch($i)
    @case(1)
        First case...
        @break

    @case(2)
        Second case...
        @break

    @default
        Default case...
@endswitch
```

<a name="loops"></a>
### Bucles

Además de las sentencias condicionales, Blade proporciona directivas sencillas para trabajar con las estructuras de bucle de PHP. Nuevamente, cada una de estas directivas funciona de forma idéntica a sus equivalentes en PHP:

```blade
@for ($i = 0; $i < 10; $i++)
    The current value is {{ $i }}
@endfor

@foreach ($users as $user)
    <p>This is user {{ $user->id }}</p>
@endforeach

@forelse ($users as $user)
    <li>{{ $user->name }}</li>
@empty
    <p>No users</p>
@endforelse

@while (true)
    <p>I'm looping forever.</p>
@endwhile
```

> [!NOTE]
> Al iterar por un bucle `foreach`, puede usar la [variable del bucle](#the-loop-variable) para obtener información valiosa sobre el bucle, por ejemplo, si está en la primera o en la última iteración.

Al usar bucles, también puede omitir la iteración actual o finalizar el bucle mediante las directivas `@continue` y `@break`:

```blade
@foreach ($users as $user)
    @if ($user->type == 1)
        @continue
    @endif

    <li>{{ $user->name }}</li>

    @if ($user->number == 5)
        @break
    @endif
@endforeach
```

También puede incluir la condición de continuación o de finalización dentro de la declaración de la directiva:

```blade
@foreach ($users as $user)
    @continue($user->type == 1)

    <li>{{ $user->name }}</li>

    @break($user->number == 5)
@endforeach
```

<a name="the-loop-variable"></a>
### La variable del bucle

Al iterar por un bucle `foreach`, una variable `$loop` estará disponible dentro de su bucle. Esta variable proporciona acceso a información útil, como el índice actual del bucle y si se trata de la primera o la última iteración del bucle:

```blade
@foreach ($users as $user)
    @if ($loop->first)
        This is the first iteration.
    @endif

    @if ($loop->last)
        This is the last iteration.
    @endif

    <p>This is user {{ $user->id }}</p>
@endforeach
```

Si se encuentra en un bucle anidado, puede acceder a la variable `$loop` del bucle padre mediante la propiedad `parent`:

```blade
@foreach ($users as $user)
    @foreach ($user->posts as $post)
        @if ($loop->parent->first)
            This is the first iteration of the parent loop.
        @endif
    @endforeach
@endforeach
```

La variable `$loop` también contiene diversas propiedades útiles:

<div class="overflow-auto">

| Propiedad          | Descripción                                            |
| ------------------ | ------------------------------------------------------ |
| `$loop->index`     | El índice de la iteración actual del bucle (comienza en 0). |
| `$loop->iteration` | La iteración actual del bucle (comienza en 1).              |
| `$loop->remaining` | Las iteraciones restantes en el bucle.                  |
| `$loop->count`     | El número total de elementos del arreglo que se itera. |
| `$loop->first`     | Si se trata de la primera iteración del bucle.  |
| `$loop->last`      | Si se trata de la última iteración del bucle.   |
| `$loop->even`      | Si se trata de una iteración par del bucle.    |
| `$loop->odd`       | Si se trata de una iteración impar del bucle.     |
| `$loop->depth`     | El nivel de anidamiento del bucle actual.                 |
| `$loop->parent`    | Cuando se está en un bucle anidado, la variable del bucle padre.     |

</div>

<a name="conditional-classes"></a>
### Clases y estilos condicionales

La directiva `@class` compila condicionalmente una cadena de clases CSS. La directiva acepta un arreglo de clases en el que la clave del arreglo contiene la clase o clases que desea agregar, mientras que el valor es una expresión booleana. Si el elemento del arreglo tiene una clave numérica, siempre se incluirá en la lista de clases renderizada:

```blade
@php
    $isActive = false;
    $hasError = true;
@endphp

<span @class([
    'p-4',
    'font-bold' => $isActive,
    'text-gray-500' => ! $isActive,
    'bg-red' => $hasError,
])></span>

<span class="p-4 text-gray-500 bg-red"></span>
```

De forma similar, la directiva `@style` puede usarse para agregar condicionalmente estilos CSS en línea a un elemento HTML:

```blade
@php
    $isActive = true;
@endphp

<span @style([
    'background-color: red',
    'font-weight: bold' => $isActive,
])></span>

<span style="background-color: red; font-weight: bold;"></span>
```

<a name="additional-attributes"></a>
### Atributos adicionales

Por conveniencia, puede usar la directiva `@checked` para indicar fácilmente si un campo de casilla de verificación HTML está «checked». Esta directiva mostrará `checked` si la condición proporcionada se evalúa como `true`:

```blade
<input
    type="checkbox"
    name="active"
    value="active"
    @checked(old('active', $user->active))
/>
```

De forma similar, la directiva `@selected` puede usarse para indicar si una opción de selección determinada debe estar "selected":

```blade
<select name="version">
    @foreach ($product->versions as $version)
        <option value="{{ $version }}" @selected(old('version') == $version)>
            {{ $version }}
        </option>
    @endforeach
</select>
```

Además, la directiva `@disabled` puede usarse para indicar si un elemento determinado debe estar "disabled":

```blade
<button type="submit" @disabled($errors->isNotEmpty())>Submit</button>
```

Además, la directiva `@readonly` puede usarse para indicar si un elemento determinado debe estar "readonly":

```blade
<input
    type="email"
    name="email"
    value="email@laravel.com"
    @readonly($user->isNotAdmin())
/>
```

Además, la directiva `@required` puede usarse para indicar si un elemento determinado debe estar "required":

```blade
<input
    type="text"
    name="title"
    value="title"
    @required($user->isAdmin())
/>
```

<a name="including-subviews"></a>
### Inclusión de subvistas

> [!NOTE]
> Aunque puede usar libremente la directiva `@include`, los [componentes](#components) de Blade proporcionan una funcionalidad similar y ofrecen varias ventajas sobre la directiva `@include`, como la vinculación de datos y atributos.

La directiva `@include` de Blade le permite incluir una vista Blade dentro de otra vista. Todas las variables disponibles para la vista padre estarán disponibles para la vista incluida:

```blade
<div>
    @include('shared.errors')

    <form>
        <!-- Form Contents -->
    </form>
</div>
```

Aunque la vista incluida heredará todos los datos disponibles en la vista padre, también puede pasar un arreglo de datos adicionales que deberían estar disponibles para la vista incluida:

```blade
@include('view.name', ['status' => 'complete'])
```

Si intenta usar `@include` en una vista que no existe, Laravel lanzará un error. Si desea incluir una vista que puede estar presente o no, debería usar la directiva `@includeIf`:

```blade
@includeIf('view.name', ['status' => 'complete'])
```

Si desea usar `@include` en una vista cuando una expresión booleana determinada se evalúa como `true` o `false`, puede usar las directivas `@includeWhen` y `@includeUnless`:

```blade
@includeWhen($boolean, 'view.name', ['status' => 'complete'])

@includeUnless($boolean, 'view.name', ['status' => 'complete'])
```

Para incluir la primera vista que exista de un arreglo de vistas determinado, puede usar la directiva `includeFirst`:

```blade
@includeFirst(['custom.admin', 'admin'], ['status' => 'complete'])
```

Si desea incluir una vista sin heredar ninguna variable de la vista padre, puede usar la directiva `@includeIsolated`. La vista incluida solo tendrá acceso a las variables que usted pase explícitamente:

```blade
@includeIsolated('view.name', ['user' => $user])
```

> [!WARNING]
> Debería evitar usar las constantes `__DIR__` y `__FILE__` en sus vistas Blade, ya que harán referencia a la ubicación de la vista compilada en caché.

<a name="rendering-views-for-collections"></a>
#### Renderizar vistas para colecciones

Puede combinar bucles e inclusiones en una sola línea con la directiva `@each` de Blade:

```blade
@each('view.name', $jobs, 'job')
```

El primer argumento de la directiva `@each` es la vista que se renderizará para cada elemento del arreglo o colección. El segundo argumento es el arreglo o colección por el que desea iterar, mientras que el tercer argumento es el nombre de la variable que se asignará a la iteración actual dentro de la vista. Por lo tanto, por ejemplo, si está iterando por un arreglo de `jobs`, normalmente querrá acceder a cada job como una variable `job` dentro de la vista. La clave del arreglo para la iteración actual estará disponible como variable `key` dentro de la vista.

También puede pasar un cuarto argumento a la directiva `@each`. Este argumento determina la vista que se renderizará si el arreglo dado está vacío.

```blade
@each('view.name', $jobs, 'job', 'view.empty')
```

> [!WARNING]
> Las vistas renderizadas mediante `@each` no heredan las variables de la vista padre. Si la vista hija requiere esas variables, debería usar en su lugar las directivas `@foreach` y `@include`.

<a name="the-once-directive"></a>
### La directiva `@once`

La directiva `@once` le permite definir una parte de la plantilla que solo se evaluará una vez por ciclo de renderización. Esto puede ser útil para insertar un fragmento determinado de JavaScript en el encabezado de la página mediante [pilas](#stacks). Por ejemplo, si está renderizando un [componente](#components) determinado dentro de un bucle, puede desear insertar el JavaScript en el encabezado solo la primera vez que se renderiza el componente:

```blade
@once
    @push('scripts')
        <script>
            // Your custom JavaScript...
        </script>
    @endpush
@endonce
```

Como la directiva `@once` se usa a menudo junto con las directivas `@push` o `@prepend`, las directivas `@pushOnce` y `@prependOnce` están disponibles por su conveniencia:

```blade
@pushOnce('scripts')
    <script>
        // Your custom JavaScript...
    </script>
@endPushOnce
```

Si está insertando contenido duplicado desde dos plantillas Blade distintas, debería proporcionar un identificador único como segundo argumento de la directiva `@pushOnce` para garantizar que el contenido solo se renderice una vez:

```blade
<!-- pie-chart.blade.php -->
@pushOnce('scripts', 'chart.js')
    <script src="/chart.js"></script>
@endPushOnce

<!-- line-chart.blade.php -->
@pushOnce('scripts', 'chart.js')
    <script src="/chart.js"></script>
@endPushOnce
```

<a name="raw-php"></a>
### PHP sin procesar

En algunas situaciones, es útil incrustar código PHP en sus vistas. Puede usar la directiva `@php` de Blade para ejecutar un bloque de PHP sencillo dentro de su plantilla:

```blade
@php
    $counter = 1;
@endphp
```

O bien, si solo necesita usar PHP para importar una clase, puede usar la directiva `@use`:

```blade
@use('App\Models\Flight')
```

Puede proporcionarse un segundo argumento a la directiva `@use` para asignar un alias a la clase importada:

```blade
@use('App\Models\Flight', 'FlightModel')
```

Si tiene varias clases dentro del mismo espacio de nombres, puede agrupar las importaciones de esas clases:

```blade
@use('App\Models\{Flight, Airport}')
```

La directiva `@use` también admite importar funciones y constantes de PHP anteponiendo los modificadores `function` o `const` a la ruta de importación:

```blade
@use(function App\Helpers\format_currency)
@use(const App\Constants\MAX_ATTEMPTS)
```

Al igual que con las importaciones de clases, los alias también se admiten para funciones y constantes:

```blade
@use(function App\Helpers\format_currency, 'formatMoney')
@use(const App\Constants\MAX_ATTEMPTS, 'MAX_TRIES')
```

Las importaciones agrupadas también se admiten con los modificadores function y const, lo que le permite importar varios símbolos del mismo espacio de nombres en una sola directiva:

```blade
@use(function App\Helpers\{format_currency, format_date})
@use(const App\Constants\{MAX_ATTEMPTS, DEFAULT_TIMEOUT})
```

<a name="fonts"></a>
### Fuentes

Al usar la [optimización de fuentes de Vite de Laravel](/docs/{{version}}/vite#working-with-fonts), puede usar la directiva `@fonts` para renderizar los enlaces de precarga de fuentes configurados y el CSS de fuentes en línea en el layout de su aplicación:

```blade
<!doctype html>
<head>
    {{-- ... --}}

    @fonts
    @vite('resources/js/app.js')
</head>
```

La directiva `@fonts` renderiza todas las familias de fuentes configuradas en su archivo `vite.config.js`. Normalmente, la directiva debe colocarse en el `<head>` del layout raíz de su aplicación antes de cualquier contenido que use esas fuentes.

Si una página solo necesita algunas de sus fuentes configuradas, puede pasar uno o más alias de fuente a la directiva:

```blade
{{-- Load a single font alias... --}}
@fonts('sans')

{{-- Load multiple font aliases... --}}
@fonts(['sans', 'mono'])
```

Los alias de fuente se configuran mediante la opción `alias` al definir fuentes en su configuración de Vite. La directiva `@fonts` llama al método `fonts` proporcionado por la fachada `Vite`, que también puede invocarse directamente:

```blade
{{ Vite::fonts(['sans', 'mono']) }}
```

<a name="comments"></a>
### Comentarios

Blade también le permite definir comentarios en sus vistas. Sin embargo, a diferencia de los comentarios HTML, los comentarios de Blade no se incluyen en el HTML devuelto por su aplicación:

```blade
{{-- This comment will not be present in the rendered HTML --}}
```

<a name="components"></a>
## Componentes

Los componentes y los slots proporcionan beneficios similares a las secciones, los layouts y las inclusiones; sin embargo, algunas personas pueden encontrar más fácil de entender el modelo mental de componentes y slots. Existen dos enfoques para escribir componentes: componentes basados en clases y componentes anónimos.

Para crear un componente basado en clases, puede usar el comando de Artisan `make:component`. Para ilustrar cómo se usan los componentes, se creará un componente `Alert` sencillo. El comando `make:component` colocará el componente en el directorio `app/View/Components`:

```shell
php artisan make:component Alert
```

El comando `make:component` también creará una plantilla de vista para el componente. La vista se colocará en el directorio `resources/views/components`. Al escribir componentes para su propia aplicación, los componentes se descubren automáticamente dentro del directorio `app/View/Components` y el directorio `resources/views/components`, por lo que normalmente no se requiere ningún registro adicional de componentes.

También puede crear componentes dentro de subdirectorios:

```shell
php artisan make:component Forms/Input
```

El comando anterior creará un componente `Input` en el directorio `app/View/Components/Forms` y la vista se colocará en el directorio `resources/views/components/forms`.

<a name="manually-registering-package-components"></a>
#### Registro manual de componentes de paquetes

Al escribir componentes para su propia aplicación, los componentes se descubren automáticamente dentro del directorio `app/View/Components` y el directorio `resources/views/components`.

Sin embargo, si está creando un paquete que utiliza componentes Blade, deberá registrar manualmente su clase de componente y su alias de etiqueta HTML. Normalmente debería registrar sus componentes en el método `boot` del proveedor de servicios de su paquete:

```php
use Illuminate\Support\Facades\Blade;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::component('package-alert', Alert::class);
}
```

Una vez registrado su componente, puede renderizarlo mediante su alias de etiqueta:

```blade
<x-package-alert/>
```

Como alternativa, puede usar el método `componentNamespace` para cargar automáticamente clases de componentes por convención. Por ejemplo, un paquete `Nightshade` podría tener componentes `Calendar` y `ColorPicker` que residen dentro del espacio de nombres `Nightshade\Views\Components`:

```php
use Illuminate\Support\Facades\Blade;

/**
 * Inicializar los servicios de tu paquete
 */
public function boot(): void
{
    Blade::componentNamespace('Nightshade\\Views\\Components', 'nightshade');
}
```

Esto permitirá usar los componentes del paquete por su espacio de nombres de vendor mediante la sintaxis `package-name::`:

```blade
<x-nightshade::calendar />
<x-nightshade::color-picker />
```

Blade detectará automáticamente la clase vinculada a este componente convirtiendo el nombre del componente en PascalCase. Los subdirectorios también se admiten mediante la notación de «punto».

<a name="rendering-components"></a>
### Renderizar componentes

Para mostrar un componente, puede usar una etiqueta de componente Blade dentro de una de sus plantillas Blade. Las etiquetas de componentes Blade comienzan con la cadena `x-` seguida del nombre en kebab-case de la clase del componente:

```blade
<x-alert/>

<x-user-profile/>
```

Si la clase del componente está anidada más profundamente dentro del directorio `app/View/Components`, puede usar el carácter `.` para indicar el anidamiento de directorios. Por ejemplo, si suponemos que un componente se encuentra en `app/View/Components/Inputs/Button.php`, puede renderizarlo de la siguiente manera:

```blade
<x-inputs.button/>
```

Si desea renderizar su componente condicionalmente, puede definir un método `shouldRender` en su clase de componente. Si el método `shouldRender` devuelve `false`, el componente no se renderizará:

```php
use Illuminate\Support\Str;

/**
 * Whether the component should be rendered
 */
public function shouldRender(): bool
{
    return Str::length($this->message) > 0;
}
```

<a name="index-components"></a>
### Componentes índice

A veces, los componentes forman parte de un grupo de componentes y puede desear agrupar los componentes relacionados dentro de un solo directorio. Por ejemplo, imagine un componente "card" con la siguiente estructura de clases:

```text
App\View\Components\Card\Card
App\View\Components\Card\Header
App\View\Components\Card\Body
```

Como el componente raíz `Card` está anidado dentro de un directorio `Card`, podría esperar que tuviera que renderizar el componente mediante `<x-card.card>`. Sin embargo, cuando el nombre de archivo de un componente coincide con el nombre del directorio del componente, Laravel supone automáticamente que ese componente es el componente "raíz" y le permite renderizar el componente sin repetir el nombre del directorio:

```blade
<x-card>
    <x-card.header>...</x-card.header>
    <x-card.body>...</x-card.body>
</x-card>
```

<a name="passing-data-to-components"></a>
### Pasar datos a componentes

Puede pasar datos a los componentes Blade mediante atributos HTML. Los valores primitivos codificados directamente pueden pasarse al componente mediante cadenas sencillas de atributos HTML. Las expresiones y variables de PHP deben pasarse al componente mediante atributos que usen el carácter `:` como prefijo:

```blade
<x-alert type="error" :message="$message"/>
```

Debería definir todos los atributos de datos del componente en el constructor de su clase. Todas las propiedades públicas de un componente estarán disponibles automáticamente para la vista del componente. No es necesario pasar los datos a la vista desde el método `render` del componente:

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;
use Illuminate\View\View;

class Alert extends Component
{
    /**
     * Crear la instancia del componente
     */
    public function __construct(
        public string $type,
        public string $message,
    ) {}

    /**
     * Obtener la vista / el contenido que representa el componente
     */
    public function render(): View
    {
        return view('components.alert');
    }
}
```

Cuando se renderiza su componente, puede mostrar el contenido de las variables públicas de su componente mostrando las variables por su nombre:

```blade
<div class="alert alert-{{ $type }}">
    {{ $message }}
</div>
```

<a name="casing"></a>
#### Uso de mayúsculas y minúsculas

Los argumentos del constructor del componente deben especificarse usando `camelCase`, mientras que `kebab-case` debe usarse al hacer referencia a los nombres de los argumentos en sus atributos HTML. Por ejemplo, dado el siguiente constructor de componente:

```php
/**
 * Crear la instancia del componente
 */
public function __construct(
    public string $alertType,
) {}
```

El argumento `$alertType` puede proporcionarse al componente de la siguiente manera:

```blade
<x-alert alert-type="danger" />
```

<a name="short-attribute-syntax"></a>
#### Sintaxis abreviada de atributos

Al pasar atributos a componentes, también puede usar una sintaxis de "atributo abreviado". Esto suele ser conveniente, ya que los nombres de los atributos frecuentemente coinciden con los nombres de las variables a las que corresponden:

```blade
{{-- Short attribute syntax... --}}
<x-profile :$userId :$name />

{{-- Es equivalente a--}}
<x-profile :user-id="$userId" :name="$name" />
```

<a name="escaping-attribute-rendering"></a>
#### Escape de la renderización de atributos

Dado que algunos frameworks de JavaScript, como Alpine.js, también usan atributos con prefijo de dos puntos, puede usar un prefijo de doble dos puntos (`::`) para informar a Blade de que el atributo no es una expresión de PHP. Por ejemplo, dado el siguiente componente:

```blade
<x-button ::class="{ danger: isDeleting }">
    Submit
</x-button>
```

Blade renderizará el siguiente HTML:

```blade
<button :class="{ danger: isDeleting }">
    Submit
</button>
```

<a name="component-methods"></a>
#### Métodos de componentes

Además de las variables públicas disponibles en la plantilla del componente, se puede invocar cualquier método público del componente. Por ejemplo, imagine un componente que tiene un método `isSelected`:

```php
/**
 * Determinar si la opción dada es la opción seleccionada actualmente
 */
public function isSelected(string $option): bool
{
    return $option === $this->selected;
}
```

Puede ejecutar este método desde la plantilla de su componente invocando la variable cuyo nombre coincide con el del método:

```blade
<option {{ $isSelected($value) ? 'selected' : '' }} value="{{ $value }}">
    {{ $label }}
</option>
```

<a name="additional-dependencies"></a>
#### Dependencias adicionales

Si su componente requiere dependencias del [contenedor de servicios](/docs/{{version}}/container) de Laravel, puede enumerarlas antes de cualquiera de los atributos de datos del componente y el contenedor las inyectará automáticamente:

```php
use App\Services\AlertCreator;

/**
 * Crear la instancia del componente
 */
public function __construct(
    public AlertCreator $creator,
    public string $type,
    public string $message,
) {}
```

<a name="hiding-attributes-and-methods"></a>
#### Ocultar atributos / métodos

Si desea evitar que algunos métodos o propiedades públicos se expongan como variables a la plantilla de su componente, puede agregarlos a una propiedad de arreglo `$except` en su componente:

```php
<?php

namespace App\View\Components;

use Illuminate\View\Component;

class Alert extends Component
{
    /**
     * Las propiedades / métodos que no deben exponerse a la plantilla del componente
     *
     * @var array
     */
    protected $except = ['type'];

    /**
     * Crear la instancia del componente
     */
    public function __construct(
        public string $type,
    ) {}
}
```

<a name="component-attributes"></a>
### Atributos de componentes

Ya se ha examinado cómo pasar atributos de datos a un componente; sin embargo, a veces puede necesitar especificar atributos HTML adicionales, como `class`, que no forman parte de los datos necesarios para que un componente funcione. Normalmente, desea pasar estos atributos adicionales al elemento raíz de la plantilla del componente. Por ejemplo, imagine que desea renderizar un componente `alert` de la siguiente manera:

```blade
<x-alert type="error" :message="$message" class="mt-4"/>
```

Todos los atributos que no forman parte del constructor del componente se agregarán automáticamente a la "bolsa de atributos" del componente. Esta bolsa de atributos se pone automáticamente a disposición del componente mediante la variable `$attributes`. Todos los atributos pueden renderizarse dentro del componente mostrando esta variable:

```blade
<div {{ $attributes }}>
    <!-- Component content -->
</div>
```

> [!WARNING]
> El uso de directivas como `@env` dentro de etiquetas de componentes no se admite en este momento. Por ejemplo, `<x-alert :live="@env('production')"/>` no se compilará.

<a name="default-merged-attributes"></a>
#### Atributos predeterminados / combinados

A veces puede necesitar especificar valores predeterminados para los atributos o combinar valores adicionales en algunos de los atributos del componente. Para lograrlo, puede usar el método `merge` de la bolsa de atributos. Este método es especialmente útil para definir un conjunto de clases CSS predeterminadas que siempre deben aplicarse a un componente:

```blade
<div {{ $attributes->merge(['class' => 'alert alert-'.$type]) }}>
    {{ $message }}
</div>
```

Si suponemos que este componente se utiliza de la siguiente manera:

```blade
<x-alert type="error" :message="$message" class="mb-4"/>
```

El HTML final y renderizado del componente aparecerá de la siguiente manera:

```blade
<div class="alert alert-error mb-4">
    <!-- Contents of the $message variable -->
</div>
```

<a name="conditionally-merge-classes"></a>
#### Combinar clases condicionalmente

A veces puede desear combinar clases si una condición determinada es `true`. Puede lograrlo mediante el método `class`, que acepta un arreglo de clases en el que la clave del arreglo contiene la clase o clases que desea agregar, mientras que el valor es una expresión booleana. Si el elemento del arreglo tiene una clave numérica, siempre se incluirá en la lista de clases renderizada:

```blade
<div {{ $attributes->class(['p-4', 'bg-red' => $hasError]) }}>
    {{ $message }}
</div>
```

Si necesita combinar otros atributos en su componente, puede encadenar el método `merge` al método `class`:

```blade
<button {{ $attributes->class(['p-4'])->merge(['type' => 'button']) }}>
    {{ $slot }}
</button>
```

> [!NOTE]
> Si necesita compilar clases condicionalmente en otros elementos HTML que no deberían recibir atributos combinados, puede usar la [directiva @class](#conditional-classes).

<a name="non-class-attribute-merging"></a>
#### Combinación de atributos que no son de clase

Al combinar atributos que no son atributos `class`, los valores proporcionados al método `merge` se considerarán los valores "predeterminados" del atributo. Sin embargo, a diferencia del atributo `class`, estos atributos no se combinarán con los valores de atributo inyectados. En cambio, se sobrescribirán. Por ejemplo, la implementación de un componente `button` puede verse de la siguiente manera:

```blade
<button {{ $attributes->merge(['type' => 'button']) }}>
    {{ $slot }}
</button>
```

Para renderizar el componente de botón con un `type` personalizado, puede especificarlo al consumir el componente. Si no se especifica ningún tipo, se usará el tipo `button`:

```blade
<x-button type="submit">
    Submit
</x-button>
```

El HTML renderizado del componente `button` en este ejemplo sería:

```blade
<button type="submit">
    Submit
</button>
```

Si desea que un atributo distinto de `class` tenga su valor predeterminado y los valores inyectados unidos, puede usar el método `prepends`. En este ejemplo, el atributo `data-controller` siempre comenzará con `profile-controller` y cualquier valor adicional inyectado de `data-controller` se colocará después de este valor predeterminado:

```blade
<div {{ $attributes->merge(['data-controller' => $attributes->prepends('profile-controller')]) }}>
    {{ $slot }}
</div>
```

<a name="filtering-attributes"></a>
#### Recuperar y filtrar atributos

Puede filtrar atributos mediante el método `filter`. Este método acepta un closure que debería devolver `true` si desea conservar el atributo en la bolsa de atributos:

```blade
{{ $attributes->filter(fn (string $value, string $key) => $key == 'foo') }}
```

Por conveniencia, puede usar el método `whereStartsWith` para recuperar todos los atributos cuyas claves comienzan con una cadena determinada:

```blade
{{ $attributes->whereStartsWith('wire:model') }}
```

Por el contrario, el método `whereDoesntStartWith` puede usarse para excluir todos los atributos cuyas claves comienzan con una cadena determinada:

```blade
{{ $attributes->whereDoesntStartWith('wire:model') }}
```

Mediante el método `first`, puede renderizar el primer atributo de una bolsa de atributos determinada:

```blade
{{ $attributes->whereStartsWith('wire:model')->first() }}
```

Si desea comprobar si un atributo está presente en el componente, puede usar el método `has`. Este método acepta el nombre del atributo como único argumento y devuelve un booleano que indica si el atributo está presente o no:

```blade
@if ($attributes->has('class'))
    <div>Class attribute is present</div>
@endif
```

Si se pasa un arreglo al método `has`, el método determinará si todos los atributos dados están presentes en el componente:

```blade
@if ($attributes->has(['name', 'class']))
    <div>All of the attributes are present</div>
@endif
```

El método `hasAny` puede usarse para determinar si alguno de los atributos dados está presente en el componente:

```blade
@if ($attributes->hasAny(['href', ':href', 'v-bind:href']))
    <div>One of the attributes is present</div>
@endif
```

Puede recuperar el valor de un atributo específico mediante el método `get`:

```blade
{{ $attributes->get('class') }}
```

El método `only` puede usarse para recuperar solo los atributos con las claves dadas:

```blade
{{ $attributes->only(['class']) }}
```

El método `except` puede usarse para recuperar todos los atributos excepto los que tienen las claves dadas:

```blade
{{ $attributes->except(['class']) }}
```

<a name="reserved-keywords"></a>
### Palabras clave reservadas

De forma predeterminada, algunas palabras clave están reservadas para uso interno de Blade con el fin de renderizar componentes. Las siguientes palabras clave no pueden definirse como propiedades públicas o nombres de métodos dentro de sus componentes:

<div class="content-list" markdown="1">

- `data`
- `render`
- `resolve`
- `resolveView`
- `shouldRender`
- `view`
- `withAttributes`
- `withName`

</div>

<a name="slots"></a>
### Slots

A menudo necesitará pasar contenido adicional a su componente mediante «slots». Los slots de componentes se renderizan mostrando la variable `$slot`. Para explorar este concepto, imagine que un componente `alert` tiene el siguiente marcado:

```blade
<!-- /resources/views/components/alert.blade.php -->

<div class="alert alert-danger">
    {{ $slot }}
</div>
```

Puede pasar contenido al `slot` inyectando contenido en el componente:

```blade
<x-alert>
    <strong>Whoops!</strong> Something went wrong!
</x-alert>
```

A veces, un componente puede necesitar renderizar múltiples slots diferentes en distintas ubicaciones dentro del componente. Modifiquemos nuestro componente de alerta para permitir la inyección de un slot "title":

```blade
<!-- /resources/views/components/alert.blade.php -->

<span class="alert-title">{{ $title }}</span>

<div class="alert alert-danger">
    {{ $slot }}
</div>
```

Puede definir el contenido del slot con nombre mediante la etiqueta `x-slot`. Cualquier contenido que no esté dentro de una etiqueta `x-slot` explícita se pasará al componente en la variable `$slot`:

```xml
<x-alert>
    <x-slot:title>
        Server Error
    </x-slot>

    <strong>Whoops!</strong> Something went wrong!
</x-alert>
```

Puede invocar el método `isEmpty` de un slot para determinar si el slot contiene contenido:

```blade
<span class="alert-title">{{ $title }}</span>

<div class="alert alert-danger">
    @if ($slot->isEmpty())
        This is default content if the slot is empty.
    @else
        {{ $slot }}
    @endif
</div>
```

Además, el método `hasActualContent` puede usarse para determinar si el slot contiene algún contenido «real» que no sea un comentario HTML:

```blade
@if ($slot->hasActualContent())
    The scope has non-comment content.
@endif
```

<a name="scoped-slots"></a>
#### Slots con ámbito

Si ha usado un framework de JavaScript como Vue, es posible que esté familiarizado con los "slots con ámbito", que le permiten acceder a datos o métodos del componente dentro de su slot. Puede lograr un comportamiento similar en Laravel definiendo métodos o propiedades públicos en su componente y accediendo al componente dentro de su slot mediante la variable `$component`. En este ejemplo, supondremos que el componente `x-alert` tiene un método público `formatAlert` definido en su clase de componente:

```blade
<x-alert>
    <x-slot:title>
        {{ $component->formatAlert('Server Error') }}
    </x-slot>

    <strong>Whoops!</strong> Something went wrong!
</x-alert>
```

<a name="slot-attributes"></a>
#### Atributos de slots

Al igual que con los componentes Blade, puede asignar [atributos](#component-attributes) adicionales a los slots, como nombres de clases CSS:

```xml
<x-card class="shadow-sm">
    <x-slot:heading class="font-bold">
        Heading
    </x-slot>

    Content

    <x-slot:footer class="text-sm">
        Footer
    </x-slot>
</x-card>
```

Para interactuar con los atributos de los slots, puede acceder a la propiedad `attributes` de la variable del slot. Para obtener más información sobre cómo interactuar con los atributos, consulte la documentación sobre [atributos de componentes](#component-attributes):

```blade
@props([
    'heading',
    'footer',
])

<div {{ $attributes->class(['border']) }}>
    <h1 {{ $heading->attributes->class(['text-lg']) }}>
        {{ $heading }}
    </h1>

    {{ $slot }}

    <footer {{ $footer->attributes->class(['text-gray-700']) }}>
        {{ $footer }}
    </footer>
</div>
```

<a name="inline-component-views"></a>
### Vistas de componentes en línea

Para componentes muy pequeños, puede resultar engorroso gestionar tanto la clase del componente como la plantilla de vista del componente. Por esta razón, puede devolver el marcado del componente directamente desde el método `render` encerrándolo en una instancia de `Illuminate\View\RawTemplate`:

```php
use Illuminate\View\RawTemplate;

/**
 * Get the view / contents that represent the component.
 */
public function render(): RawTemplate
{
    return new RawTemplate(<<<'blade'
        <div class="alert alert-danger">
            {{ $slot }}
        </div>
    blade);
}
```

> [!WARNING]
> Un `RawTemplate` se compila y se ejecuta como Blade, por lo que el contenido inyectado podría permitir la ejecución remota de código. Nunca construya la plantilla a partir de datos no confiables. En cambio, pase los datos al componente y muéstrelos mediante la sintaxis escapada `{{ }}` de Blade.

<a name="generating-inline-view-components"></a>
#### Generar componentes de vista en línea

Para crear un componente que renderiza una vista en línea, puede usar la opción `inline` al ejecutar el comando `make:component`:

```shell
php artisan make:component Alert --inline
```

<a name="using-attributes-slots-within-component-class"></a>
#### Acceder a atributos y slots en vistas en línea

Si necesita el nombre del componente, los atributos o el slot dentro del método `render` de la clase, puede devolver un closure en su lugar. El closure recibe un arreglo `$data` como único argumento:

```php
use Closure;
use Illuminate\View\RawTemplate;

/**
 * Get the view / contents that represent the component.
 */
public function render(): Closure
{
    return function (array $data) {
        // $data['componentName'];
        // $data['attributes'];
        // $data['slot'];

        if ($data['slot']->isEmpty()) {
            return new RawTemplate('<div {{ $attributes }}>No content provided.</div>');
        }

        return new RawTemplate('<div {{ $attributes }}>{{ $slot }}</div>');
    };
}
```

El `componentName` es igual al nombre usado en la etiqueta HTML después del prefijo `x-`. Por lo tanto, el `componentName` de `<x-alert />` será `alert`. El elemento `attributes` contendrá todos los atributos que estaban presentes en la etiqueta HTML. El elemento `slot` es una instancia de `Illuminate\View\ComponentSlot` con el contenido del slot del componente.

El closure debería devolver el nombre de una vista o una instancia de `RawTemplate`.

> [!WARNING]
> Los elementos del arreglo `$data` deben tratarse como no confiables, ya que contienen los atributos y el contenido del slot pasados al componente. Nunca los incruste en la plantilla devuelta por su closure, ya que hacerlo podría permitir la ejecución remota de código.

<a name="dynamic-components"></a>
### Componentes dinámicos

A veces puede necesitar renderizar un componente pero no saber qué componente debe renderizarse hasta el momento de la ejecución. En esta situación, puede usar el componente integrado `dynamic-component` de Laravel para renderizar el componente según un valor o variable en tiempo de ejecución:

```blade
// $componentName = "secondary-button";

<x-dynamic-component :component="$componentName" class="mt-4" />
```

<a name="manually-registering-components"></a>
### Registro manual de componentes

> [!NOTE]
> La siguiente documentación sobre el registro manual de componentes se aplica principalmente a quienes estén escribiendo paquetes de Laravel que incluyan componentes de vista. Si no está escribiendo un paquete, esta parte de la documentación de componentes puede no ser relevante para usted.

Al escribir componentes para su propia aplicación, los componentes se descubren automáticamente dentro del directorio `app/View/Components` y el directorio `resources/views/components`.

Sin embargo, si está creando un paquete que utiliza componentes Blade o colocando componentes en directorios no convencionales, deberá registrar manualmente su clase de componente y su alias de etiqueta HTML para que Laravel sepa dónde encontrar el componente. Normalmente debería registrar sus componentes en el método `boot` del proveedor de servicios de su paquete:

```php
use Illuminate\Support\Facades\Blade;
use VendorPackage\View\Components\AlertComponent;

/**
 * Bootstrap your package's services.
 */
public function boot(): void
{
    Blade::component('package-alert', AlertComponent::class);
}
```

Una vez registrado su componente, puede renderizarlo mediante su alias de etiqueta:

```blade
<x-package-alert/>
```

#### Carga automática de componentes de paquetes

Como alternativa, puede usar el método `componentNamespace` para cargar automáticamente clases de componentes por convención. Por ejemplo, un paquete `Nightshade` podría tener componentes `Calendar` y `ColorPicker` que residen dentro del espacio de nombres `Nightshade\Views\Components`:

```php
use Illuminate\Support\Facades\Blade;

/**
 * Inicializar los servicios de tu paquete
 */
public function boot(): void
{
    Blade::componentNamespace('Nightshade\\Views\\Components', 'nightshade');
}
```

Esto permitirá usar los componentes del paquete por su espacio de nombres de vendor mediante la sintaxis `package-name::`:

```blade
<x-nightshade::calendar />
<x-nightshade::color-picker />
```

Blade detectará automáticamente la clase vinculada a este componente convirtiendo el nombre del componente a PascalCase. Los subdirectorios también se admiten mediante la notación de "punto".

<a name="anonymous-components"></a>
## Componentes anónimos

Al igual que los componentes en línea, los componentes anónimos proporcionan un mecanismo para gestionar un componente mediante un solo archivo. Sin embargo, los componentes anónimos utilizan un solo archivo de vista y no tienen ninguna clase asociada. Para definir un componente anónimo, solo necesita colocar una plantilla Blade dentro de su directorio `resources/views/components`. Por ejemplo, suponiendo que ha definido un componente en `resources/views/components/alert.blade.php`, puede simplemente renderizarlo de la siguiente manera:

```blade
<x-alert/>
```

Puede usar el carácter `.` para indicar si un componente está anidado más profundamente dentro del directorio `components`. Por ejemplo, suponiendo que el componente está definido en `resources/views/components/inputs/button.blade.php`, puede renderizarlo de la siguiente manera:

```blade
<x-inputs.button/>
```

Para crear un componente anónimo mediante Artisan, puede usar la bandera `--view` al invocar el comando `make:component`:

```shell
php artisan make:component forms.input --view
```

El comando anterior creará un archivo Blade en `resources/views/components/forms/input.blade.php` que puede renderizarse como un componente mediante `<x-forms.input />`.

<a name="anonymous-index-components"></a>
### Componentes índice anónimos

A veces, cuando un componente está compuesto por muchas plantillas Blade, puede desear agrupar las plantillas del componente dado dentro de un solo directorio. Por ejemplo, imagine un componente "accordion" con la siguiente estructura de directorios:

```text
/resources/views/components/accordion.blade.php
/resources/views/components/accordion/item.blade.php
```

Esta estructura de directorios le permite renderizar el componente de acordeón y su elemento de la siguiente manera:

```blade
<x-accordion>
    <x-accordion.item>
        ...
    </x-accordion.item>
</x-accordion>
```

Sin embargo, para poder renderizar el componente de acordeón mediante `x-accordion`, fue necesario colocar la plantilla del componente de acordeón "índice" en el directorio `resources/views/components` en lugar de anidarla dentro del directorio `accordion` con las demás plantillas relacionadas con el acordeón.

Afortunadamente, Blade le permite colocar un archivo cuyo nombre coincida con el directorio del componente dentro del propio directorio del componente. Cuando existe esta plantilla, puede renderizarse como el elemento "raíz" del componente aunque esté anidada dentro de un directorio. Por lo tanto, podemos seguir usando la misma sintaxis Blade del ejemplo anterior; sin embargo, ajustaremos nuestra estructura de directorios de la siguiente manera:

```text
/resources/views/components/accordion/accordion.blade.php
/resources/views/components/accordion/item.blade.php
```

<a name="data-properties-attributes"></a>
### Propiedades de datos/Atributos

Como los componentes anónimos no tienen ninguna clase asociada, puede preguntarse cómo diferenciar qué datos deben pasarse al componente como variables y qué atributos deben colocarse en la [bolsa de atributos](#component-attributes) del componente.

Puede especificar qué atributos deben considerarse variables de datos mediante la directiva `@props` en la parte superior de la plantilla Blade de su componente. Todos los demás atributos del componente estarán disponibles mediante la bolsa de atributos del componente. Si desea dar un valor predeterminado a una variable de datos, puede especificar el nombre de la variable como clave del arreglo y el valor predeterminado como valor del arreglo:

```blade
<!-- /resources/views/components/alert.blade.php -->

@props(['type' => 'info', 'message'])

<div {{ $attributes->merge(['class' => 'alert alert-'.$type]) }}>
    {{ $message }}
</div>
```

Dada la definición del componente anterior, podemos renderizar el componente de la siguiente manera:

```blade
<x-alert type="error" :message="$message" class="mb-4"/>
```

<a name="accessing-parent-data"></a>
### Acceder a los datos del padre

A veces puede desear acceder a datos de un componente padre dentro de un componente hijo. En estos casos, puede usar la directiva `@aware`. Por ejemplo, imagine que estamos creando un componente de menú complejo formado por un padre `<x-menu>` y un hijo `<x-menu.item>`:

```blade
<x-menu color="purple">
    <x-menu.item>...</x-menu.item>
    <x-menu.item>...</x-menu.item>
</x-menu>
```

El componente `<x-menu>` puede tener una implementación como la siguiente:

```blade
<!-- /resources/views/components/menu/index.blade.php -->

@props(['color' => 'gray'])

<ul {{ $attributes->merge(['class' => 'bg-'.$color.'-200']) }}>
    {{ $slot }}
</ul>
```

Como la prop `color` solo se pasó al padre (`<x-menu>`), no estará disponible dentro de `<x-menu.item>`. Sin embargo, si usamos la directiva `@aware`, también podemos hacerla disponible dentro de `<x-menu.item>`:

```blade
<!-- /resources/views/components/menu/item.blade.php -->

@aware(['color' => 'gray'])

<li {{ $attributes->merge(['class' => 'text-'.$color.'-800']) }}>
    {{ $slot }}
</li>
```

> [!WARNING]
> La directiva `@aware` no puede acceder a datos del padre que no se hayan pasado explícitamente al componente padre mediante atributos HTML. Los valores predeterminados de `@props` que no se hayan pasado explícitamente al componente padre no pueden ser accedidos por la directiva `@aware`.

<a name="anonymous-component-paths"></a>
### Rutas de componentes anónimos

Como se trató anteriormente, los componentes anónimos suelen definirse colocando una plantilla Blade dentro de su directorio `resources/views/components`. Sin embargo, ocasionalmente puede desear registrar otras rutas de componentes anónimos en Laravel además de la ruta predeterminada.

El método `anonymousComponentPath` acepta la "ruta" a la ubicación del componente anónimo como primer argumento y un "espacio de nombres" opcional bajo el cual deben colocarse los componentes como segundo argumento. Normalmente, este método debe llamarse desde el método `boot` de uno de los [proveedores de servicios](/docs/{{version}}/providers) de su aplicación:

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Blade::anonymousComponentPath(__DIR__.'/../components');
}
```

Cuando las rutas de componentes se registran sin un prefijo especificado, como en el ejemplo anterior, también pueden renderizarse en sus componentes Blade sin un prefijo correspondiente. Por ejemplo, si existe un componente `panel.blade.php` en la ruta registrada anteriormente, puede renderizarse de la siguiente manera:

```blade
<x-panel />
```

Los "espacios de nombres" con prefijo pueden proporcionarse como segundo argumento del método `anonymousComponentPath`:

```php
Blade::anonymousComponentPath(__DIR__.'/../components', 'dashboard');
```

Cuando se proporciona un prefijo, los componentes dentro de ese "espacio de nombres" pueden renderizarse anteponiendo el espacio de nombres del componente al nombre del componente cuando este se renderiza:

```blade
<x-dashboard::panel />
```

<a name="building-layouts"></a>
## Creación de layouts

<a name="layouts-using-components"></a>
### Layouts con componentes

La mayoría de las aplicaciones web mantienen el mismo layout general en diversas páginas. Sería increíblemente engorroso y difícil de mantener nuestra aplicación si tuviéramos que repetir todo el HTML del layout en cada vista que creamos. Afortunadamente, es conveniente definir este layout como un solo [componente Blade](#components) y luego usarlo en toda nuestra aplicación.

<a name="defining-the-layout-component"></a>
#### Definir el componente de layout

Por ejemplo, imagine que estamos creando una aplicación de lista de «tareas». Podríamos definir un componente `layout` que se vería como el siguiente:

```blade
<!-- resources/views/components/layout.blade.php -->

<html>
    <head>
        <title>{{ $title ?? 'Todo Manager' }}</title>
    </head>
    <body>
        <h1>Todos</h1>
        <hr/>
        {{ $slot }}
    </body>
</html>
```

<a name="applying-the-layout-component"></a>
#### Aplicar el componente de layout

Una vez definido el componente `layout`, podemos crear una vista Blade que lo utilice. En este ejemplo, definiremos una vista sencilla que muestra nuestra lista de tareas:

```blade
<!-- resources/views/tasks.blade.php -->

<x-layout>
    @foreach ($tasks as $task)
        <div>{{ $task }}</div>
    @endforeach
</x-layout>
```

Recuerde: el contenido que se inyecta en un componente se suministrará a la variable `$slot` predeterminada dentro de nuestro componente `layout`. Como habrá notado, nuestro `layout` también respeta un slot `$title` si se proporciona uno; de lo contrario, se muestra un título predeterminado. Podemos inyectar un título personalizado desde nuestra vista de lista de tareas mediante la sintaxis estándar de slots tratada en la [documentación de componentes](#components):

```blade
<!-- resources/views/tasks.blade.php -->

<x-layout>
    <x-slot:title>
        Custom Title
    </x-slot>

    @foreach ($tasks as $task)
        <div>{{ $task }}</div>
    @endforeach
</x-layout>
```

Ahora que hemos definido nuestras vistas de layout y de lista de tareas, solo necesitamos devolver la vista `task` desde una ruta:

```php
use App\Models\Task;

Route::get('/tasks', function () {
    return view('tasks', ['tasks' => Task::all()]);
});
```

<a name="layouts-using-template-inheritance"></a>
### Layouts con herencia de plantilla

<a name="defining-a-layout"></a>
#### Definir un layout

Los layouts también pueden crearse mediante la "herencia de plantilla". Esta fue la forma principal de crear aplicaciones antes de la introducción de los [componentes](#components).

Para empezar, veamos un ejemplo sencillo. Primero, examinaremos un layout de página. Como la mayoría de las aplicaciones web mantienen el mismo layout general en diversas páginas, es conveniente definir este layout como una sola vista Blade:

```blade
<!-- resources/views/layouts/app.blade.php -->

<html>
    <head>
        <title>App Name - @yield('title')</title>
    </head>
    <body>
        @section('sidebar')
            This is the master sidebar.
        @show

        <div class="container">
            @yield('content')
        </div>
    </body>
</html>
```

Como puede ver, este archivo contiene el marcado HTML típico. Sin embargo, preste atención a las directivas `@section` y `@yield`. La directiva `@section`, como su nombre indica, define una sección de contenido, mientras que la directiva `@yield` se usa para mostrar el contenido de una sección determinada.

Ahora que hemos definido un layout para nuestra aplicación, definamos una página hija que herede el layout.

<a name="extending-a-layout"></a>
#### Extender un layout

Al definir una vista hija, use la directiva `@extends` de Blade para especificar qué layout debe «heredar» la vista hija. Las vistas que extienden un layout Blade pueden inyectar contenido en las secciones del layout mediante directivas `@section`. Recuerde que, como se vio en el ejemplo anterior, el contenido de estas secciones se mostrará en el layout mediante `@yield`:

```blade
<!-- resources/views/child.blade.php -->

@extends('layouts.app')

@section('title', 'Page Title')

@section('sidebar')
    @@parent

    <p>This is appended to the master sidebar.</p>
@endsection

@section('content')
    <p>This is my body content.</p>
@endsection
```

En este ejemplo, la sección `sidebar` utiliza la directiva `@@parent` para agregar (en lugar de sobrescribir) contenido a la barra lateral del layout. El contenido del layout reemplazará la directiva `@@parent` cuando se renderice la vista.

> [!NOTE]
> Al contrario que en el ejemplo anterior, esta sección `sidebar` termina con `@endsection` en lugar de `@show`. La directiva `@endsection` solo definirá una sección, mientras que `@show` definirá la sección y la **mostrará inmediatamente**.

La directiva `@yield` también acepta un valor predeterminado como segundo parámetro. Este valor se renderizará si la sección que se muestra no está definida:

```blade
@yield('content', 'Default content')
```

<a name="forms"></a>
## Formularios

<a name="csrf-field"></a>
### Campo CSRF

Cada vez que defina un formulario HTML en su aplicación, debería incluir un campo oculto con el token CSRF en el formulario para que el middleware de [la protección CSRF](/docs/{{version}}/csrf) pueda validar la solicitud. Puede usar la directiva `@csrf` de Blade para generar el campo del token:

```blade
<form method="POST" action="/profile">
    @csrf

    ...
</form>
```

<a name="method-field"></a>
### Campo del método

Como los formularios HTML no pueden realizar solicitudes `PUT`, `PATCH` o `DELETE`, deberá agregar un campo oculto `_method` para falsificar estos verbos HTTP. La directiva `@method` de Blade puede crear este campo por usted:

```blade
<form action="/foo/bar" method="POST">
    @method('PUT')

    ...
</form>
```

<a name="validation-errors"></a>
### Errores de validación

La directiva `@error` puede usarse para comprobar rápidamente si existen [mensajes de error de validación](/docs/{{version}}/validation#quick-displaying-the-validation-errors) para un atributo determinado. Dentro de una directiva `@error`, puede mostrar la variable `$message` para mostrar el mensaje de error:

```blade
<!-- /resources/views/post/create.blade.php -->

<label for="title">Post Title</label>

<input
    id="title"
    type="text"
    class="@error('title') is-invalid @enderror"
/>

@error('title')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror
```

Como la directiva `@error` se compila a una sentencia "if", puede usar la directiva `@else` para renderizar contenido cuando no haya un error para un atributo:

```blade
<!-- /resources/views/auth.blade.php -->

<label for="email">Email address</label>

<input
    id="email"
    type="email"
    class="@error('email') is-invalid @else is-valid @enderror"
/>
```

Puede pasar [el nombre de una bolsa de errores específica](/docs/{{version}}/validation#named-error-bags) como segundo parámetro a la directiva `@error` para recuperar mensajes de error de validación en páginas que contengan varios formularios:

```blade
<!-- /resources/views/auth.blade.php -->

<label for="email">Email address</label>

<input
    id="email"
    type="email"
    class="@error('email', 'login') is-invalid @enderror"
/>

@error('email', 'login')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror
```

<a name="stacks"></a>
## Pilas

Blade le permite insertar en pilas con nombre que pueden renderizarse en otro lugar, en otra vista o layout. Esto puede ser especialmente útil para especificar cualquier biblioteca de JavaScript requerida por sus vistas hijas:

```blade
@push('scripts')
    <script src="/example.js"></script>
@endpush
```

Si desea usar `@push` para insertar contenido si una expresión booleana determinada se evalúa como `true`, puede usar la directiva `@pushIf`:

```blade
@pushIf($shouldPush, 'scripts')
    <script src="/example.js"></script>
@endPushIf
```

Puede insertar en una pila cuantas veces sea necesario. Para renderizar el contenido completo de la pila, pase el nombre de la pila a la directiva `@stack`:

```blade
<head>
    <!-- Head Contents -->

    @stack('scripts')
</head>
```

La directiva `@stack` renderiza el contenido que se ha insertado en el momento en que se alcanza. El contenido insertado después, por ejemplo desde un componente renderizado debajo de la directiva `@stack` en el mismo componente de layout, no se incluirá. Si necesita insertar desde tales componentes, coloque la directiva `@stack` después de ellos, por ejemplo al final de la etiqueta `<body>`.

Si desea anteponer contenido al comienzo de una pila, debería usar la directiva `@prepend`:

```blade
@push('scripts')
    This will be second...
@endpush

// Later...

@prepend('scripts')
    This will be first...
@endprepend
```

La directiva `@hasstack` puede usarse para determinar si una pila está vacía:

```blade
@hasstack('list')
    <ul>
        @stack('list')
    </ul>
@endif
```

<a name="service-injection"></a>
## Inyección de servicios

La directiva `@inject` puede usarse para recuperar un servicio del [contenedor de servicios](/docs/{{version}}/container) de Laravel. El primer argumento pasado a `@inject` es el nombre de la variable en la que se colocará el servicio, mientras que el segundo argumento es el nombre de la clase o interfaz del servicio que desea resolver:

```blade
@inject('metrics', 'App\Services\MetricsService')

<div>
    Monthly Revenue: {{ $metrics->monthlyRevenue() }}.
</div>
```

<a name="rendering-inline-blade-templates"></a>
## Renderizar plantillas Blade en línea

A veces puede necesitar transformar una cadena de plantilla Blade sin procesar en HTML válido. Puede lograrlo mediante el método `render` proporcionado por la fachada `Blade`. El método `render` acepta la cadena de plantilla Blade y un arreglo opcional de datos que se proporcionarán a la plantilla:

```php
use Illuminate\Support\Facades\Blade;

return Blade::render('Hello, {{ $name }}', ['name' => 'Julian Bashir']);
```

Laravel renderiza las plantillas Blade en línea escribiéndolas en el directorio `storage/framework/views`. Si desea que Laravel elimine estos archivos temporales después de renderizar la plantilla Blade, puede proporcionar el argumento `deleteCachedView` al método:

```php
return Blade::render(
    'Hello, {{ $name }}',
    ['name' => 'Julian Bashir'],
    deleteCachedView: true
);
```

> [!WARNING]
> La cadena de plantilla pasada al método `render` se compila y se ejecuta como Blade, por lo que el contenido inyectado podría permitir la ejecución remota de código. Nunca construya la plantilla a partir de datos no confiables. En cambio, pase los datos mediante el segundo argumento del método y muéstrelos mediante la sintaxis escapada `{{ }}` de Blade.

<a name="rendering-blade-fragments"></a>
## Renderizar fragmentos Blade

Al usar frameworks de frontend como [Turbo](https://turbo.hotwired.dev/) y [htmx](https://htmx.org/), ocasionalmente puede necesitar devolver solo una parte de una plantilla Blade dentro de su respuesta HTTP. Los «fragmentos» de Blade le permiten hacer justamente eso. Para empezar, coloque una parte de su plantilla Blade dentro de las directivas `@fragment` y `@endfragment`:

```blade
@fragment('user-list')
    <ul>
        @foreach ($users as $user)
            <li>{{ $user->name }}</li>
        @endforeach
    </ul>
@endfragment
```

Luego, al renderizar la vista que utiliza esta plantilla, puede invocar el método `fragment` para especificar que solo el fragmento especificado debe incluirse en la respuesta HTTP saliente:

```php
return view('dashboard', ['users' => $users])->fragment('user-list');
```

El método `fragmentIf` le permite devolver condicionalmente un fragmento de una vista según una condición determinada. De lo contrario, se devolverá la vista completa:

```php
return view('dashboard', ['users' => $users])
    ->fragmentIf($request->hasHeader('HX-Request'), 'user-list');
```

Los métodos `fragments` y `fragmentsIf` le permiten devolver múltiples fragmentos de vista en la respuesta. Los fragmentos se concatenarán entre sí:

```php
view('dashboard', ['users' => $users])
    ->fragments(['user-list', 'comment-list']);

view('dashboard', ['users' => $users])
    ->fragmentsIf(
        $request->hasHeader('HX-Request'),
        ['user-list', 'comment-list']
    );
```

<a name="extending-blade"></a>
## Extender Blade

Blade le permite definir sus propias directivas personalizadas mediante el método `directive`. Cuando el compilador de Blade encuentra la directiva personalizada, llamará a la devolución de llamada proporcionada con la expresión que contiene la directiva.

El siguiente ejemplo crea una directiva `@datetime($var)` que formatea una `$var` determinada, que debería ser una instancia de `DateTime`:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Blade;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Registrar los servicios de la aplicación
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        Blade::directive('datetime', function (string $expression) {
            return "<?php echo ($expression)->format('m/d/Y H:i'); ?>";
        });
    }
}
```

Como puede ver, encadenaremos el método `format` a cualquier expresión que se pase a la directiva. Por lo tanto, en este ejemplo, el PHP final generado por esta directiva será:

```php
<?php echo ($var)->format('m/d/Y H:i'); ?>
```

> [!WARNING]
> Después de actualizar la lógica de una directiva Blade, deberá eliminar todas las vistas Blade en caché. Las vistas Blade en caché pueden eliminarse mediante el comando de Artisan `view:clear`.

<a name="custom-echo-handlers"></a>
### Manejadores personalizados de echo

Si intenta «mostrar» un objeto mediante Blade, se invocará el método `__toString` del objeto. El método [__toString](https://www.php.net/manual/en/language.oop5.magic.php#object.tostring) es uno de los "métodos mágicos" integrados de PHP. Sin embargo, a veces es posible que no tenga control sobre el método `__toString` de una clase determinada, como cuando la clase con la que está interactuando pertenece a una biblioteca de terceros.

En estos casos, Blade le permite registrar un manejador de echo personalizado para ese tipo particular de objeto. Para lograrlo, debería invocar el método `stringable` de Blade. El método `stringable` acepta un closure. Este closure debería indicar el tipo de objeto del que es responsable de renderizar mediante una declaración de tipo. Normalmente, el método `stringable` debería invocarse dentro del método `boot` de la clase `AppServiceProvider` de su aplicación:

```php
use Illuminate\Support\Facades\Blade;
use Money\Money;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Blade::stringable(function (Money $money) {
        return $money->formatTo('en_GB');
    });
}
```

Una vez definido su manejador de echo personalizado, puede simplemente mostrar el objeto en su plantilla Blade:

```blade
Cost: {{ $money }}
```

<a name="custom-if-statements"></a>
### Sentencias condicionales personalizadas

Programar una directiva personalizada a veces es más complejo de lo necesario al definir sentencias condicionales personalizadas sencillas. Por esa razón, Blade proporciona un método `Blade::if` que le permite definir rápidamente directivas condicionales personalizadas mediante closures. Por ejemplo, defina una condicional personalizada que compruebe el "disco" predeterminado configurado para la aplicación. Puede hacerlo en el método `boot` de su `AppServiceProvider`:

```php
use Illuminate\Support\Facades\Blade;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Blade::if('disk', function (string $value) {
        return config('filesystems.default') === $value;
    });
}
```

Una vez definida la condicional personalizada, puede usarla dentro de sus plantillas:

```blade
@disk('local')
    <!-- The application is using the local disk... -->
@elsedisk('s3')
    <!-- The application is using the s3 disk... -->
@else
    <!-- The application is using some other disk... -->
@enddisk

@unlessdisk('local')
    <!-- The application is not using the local disk... -->
@enddisk
```
