# Indicadores interactivos

- [Introducción](#introduction)
- [Instalación](#installation)
- [Indicadores interactivos disponibles](#available-prompts)
    - [Texto](#text)
    - [Área de texto](#textarea)
    - [Número](#number)
    - [Contraseña](#password)
    - [Confirmación](#confirm)
    - [Selección](#select)
    - [Selección múltiple](#multiselect)
    - [Sugerencias](#suggest)
    - [Búsqueda](#search)
    - [Búsqueda múltiple](#multisearch)
    - [Pausa](#pause)
    - [Autocompletado](#autocomplete)
- [Transformar la entrada antes de la validación](#transforming-input-before-validation)
- [Formularios](#forms)
- [Mensajes informativos](#informational-messages)
- [Recuadros de aviso](#callouts)
- [Tablas](#tables)
- [Indicador giratorio](#spin)
- [Barra de progreso](#progress)
- [Tarea](#task)
- [Transmisión](#stream)
- [Título de la terminal](#terminal-title)
- [Limpieza de la terminal](#clear)
- [Consideraciones sobre la terminal](#terminal-considerations)
- [Entornos no compatibles y alternativas de reserva](#fallbacks)
- [Pruebas](#testing)

<a name="introduction"></a>
## Introducción

[Laravel Prompts](https://github.com/laravel/prompts) es un paquete de PHP para agregar formularios atractivos y fáciles de usar a las aplicaciones de línea de comandos, con funciones similares a las del navegador, como texto de marcador de posición y validación.

<img src="https://laravel.com/img/docs/prompts-example.png">

Laravel Prompts es ideal para aceptar la entrada del usuario en los [comandos de consola de Artisan](/docs/{{version}}/artisan#writing-commands), pero también puede utilizarse en cualquier proyecto de PHP de línea de comandos.

> [!NOTE]
> Laravel Prompts es compatible con macOS, Linux y Windows con WSL. Para obtener más información, consulte nuestra documentación sobre [entornos no compatibles y alternativas de reserva](#fallbacks).

<a name="installation"></a>
## Instalación

Laravel Prompts ya está incluido en la versión más reciente de Laravel.

Laravel Prompts también puede instalarse en otros proyectos de PHP mediante el administrador de paquetes Composer:

```shell
composer require laravel/prompts
```

<a name="available-prompts"></a>
## Indicadores interactivos disponibles

<a name="text"></a>
### Texto

La función `text` solicitará al usuario la pregunta indicada, aceptará su entrada y luego la devolverá:

```php
use function Laravel\Prompts\text;

$name = text('What is your name?');
```

También puede incluir texto de marcador de posición, un valor predeterminado y una sugerencia informativa:

```php
$name = text(
    label: 'What is your name?',
    placeholder: 'E.g. Taylor Otwell',
    default: $user?->name,
    hint: 'This will be displayed on your profile.'
);
```

<a name="text-required"></a>
#### Valores obligatorios

Si es necesario ingresar un valor, puede pasar el argumento `required`:

```php
$name = text(
    label: 'What is your name?',
    required: true
);
```

Si desea personalizar el mensaje de validación, también puede pasar una cadena:

```php
$name = text(
    label: 'What is your name?',
    required: 'Your name is required.'
);
```

<a name="text-validation"></a>
#### Validación adicional

Por último, si desea realizar una lógica de validación adicional, puede pasar una clausura al argumento `validate`:

```php
$name = text(
    label: 'What is your name?',
    validate: fn (string $value) => match (true) {
        strlen($value) < 3 => 'The name must be at least 3 characters.',
        strlen($value) > 255 => 'The name must not exceed 255 characters.',
        default => null
    }
);
```

La clausura recibirá el valor ingresado y puede devolver un mensaje de error, o `null` si la validación se supera correctamente.

Como alternativa, puede aprovechar la potencia del [validador](/docs/{{version}}/validation) de Laravel. Para hacerlo, proporcione al argumento `validate` un arreglo que contenga el nombre del atributo y las reglas de validación deseadas:

```php
$name = text(
    label: 'What is your name?',
    validate: ['name' => 'required|max:255|unique:users']
);
```

<a name="textarea"></a>
### Área de texto

La función `textarea` solicitará al usuario la pregunta indicada, aceptará su entrada mediante un área de texto de varias líneas y luego la devolverá:

```php
use function Laravel\Prompts\textarea;

$story = textarea('Tell me a story.');
```

También puede incluir texto de marcador de posición, un valor predeterminado y una sugerencia informativa:

```php
$story = textarea(
    label: 'Tell me a story.',
    placeholder: 'This is a story about...',
    hint: 'This will be displayed on your profile.'
);
```

<a name="textarea-required"></a>
#### Valores obligatorios

Si es necesario ingresar un valor, puede pasar el argumento `required`:

```php
$story = textarea(
    label: 'Tell me a story.',
    required: true
);
```

Si desea personalizar el mensaje de validación, también puede pasar una cadena:

```php
$story = textarea(
    label: 'Tell me a story.',
    required: 'A story is required.'
);
```

<a name="textarea-validation"></a>
#### Validación adicional

Por último, si desea realizar una lógica de validación adicional, puede pasar una clausura al argumento `validate`:

```php
$story = textarea(
    label: 'Tell me a story.',
    validate: fn (string $value) => match (true) {
        strlen($value) < 250 => 'The story must be at least 250 characters.',
        strlen($value) > 10000 => 'The story must not exceed 10,000 characters.',
        default => null
    }
);
```

La clausura recibirá el valor ingresado y puede devolver un mensaje de error, o `null` si la validación se supera correctamente.

Como alternativa, puede aprovechar la potencia del [validador](/docs/{{version}}/validation) de Laravel. Para hacerlo, proporcione al argumento `validate` un arreglo que contenga el nombre del atributo y las reglas de validación deseadas:

```php
$story = textarea(
    label: 'Tell me a story.',
    validate: ['story' => 'required|max:10000']
);
```

<a name="number"></a>
### Número

La función `number` solicitará al usuario la pregunta indicada, aceptará su entrada numérica y luego la devolverá. La función `number` permite al usuario utilizar las teclas de flecha hacia arriba y hacia abajo para modificar el número:

```php
use function Laravel\Prompts\number;

$number = number('How many copies would you like?');
```

También puede incluir texto de marcador de posición, un valor predeterminado y una sugerencia informativa:

```php
$name = number(
    label: 'How many copies would you like?',
    placeholder: '5',
    default: 1,
    hint: 'This will be determine how many copies to create.'
);
```

<a name="number-required"></a>
#### Valores obligatorios

Si es necesario ingresar un valor, puede pasar el argumento `required`:

```php
$copies = number(
    label: 'How many copies would you like?',
    required: true
);
```

Si desea personalizar el mensaje de validación, también puede pasar una cadena:

```php
$copies = number(
    label: 'How many copies would you like?',
    required: 'A number of copies is required.'
);
```

<a name="number-validation"></a>
#### Validación adicional

Por último, si desea realizar una lógica de validación adicional, puede pasar una clausura al argumento `validate`:

```php
$copies = number(
    label: 'How many copies would you like?',
    validate: fn (?int $value) => match (true) {
        $value < 1 => 'At least one copy is required.',
        $value > 100 => 'You may not create more than 100 copies.',
        default => null
    }
);
```

La clausura recibirá el valor ingresado y puede devolver un mensaje de error, o `null` si la validación se supera correctamente.

Como alternativa, puede aprovechar la potencia del [validador](/docs/{{version}}/validation) de Laravel. Para hacerlo, proporcione al argumento `validate` un arreglo que contenga el nombre del atributo y las reglas de validación deseadas:

```php
$copies = number(
    label: 'How many copies would you like?',
    validate: ['copies' => 'required|integer|min:1|max:100']
);
```

<a name="password"></a>
### Contraseña

La función `password` es similar a la función `text`, pero la entrada del usuario se ocultará mientras escribe en la consola. Esto es útil al solicitar información confidencial, como las contraseñas:

```php
use function Laravel\Prompts\password;

$password = password('What is your password?');
```

También puede incluir texto de marcador de posición y una sugerencia informativa:

```php
$password = password(
    label: 'What is your password?',
    placeholder: 'password',
    hint: 'Minimum 8 characters.'
);
```

<a name="password-required"></a>
#### Valores obligatorios

Si es necesario ingresar un valor, puede pasar el argumento `required`:

```php
$password = password(
    label: 'What is your password?',
    required: true
);
```

Si desea personalizar el mensaje de validación, también puede pasar una cadena:

```php
$password = password(
    label: 'What is your password?',
    required: 'The password is required.'
);
```

<a name="password-validation"></a>
#### Validación adicional

Por último, si desea realizar una lógica de validación adicional, puede pasar una clausura al argumento `validate`:

```php
$password = password(
    label: 'What is your password?',
    validate: fn (string $value) => match (true) {
        strlen($value) < 8 => 'The password must be at least 8 characters.',
        default => null
    }
);
```

La clausura recibirá el valor ingresado y puede devolver un mensaje de error, o `null` si la validación se supera correctamente.

Como alternativa, puede aprovechar la potencia del [validador](/docs/{{version}}/validation) de Laravel. Para hacerlo, proporcione al argumento `validate` un arreglo que contenga el nombre del atributo y las reglas de validación deseadas:

```php
$password = password(
    label: 'What is your password?',
    validate: ['password' => 'min:8']
);
```

<a name="confirm"></a>
### Confirmación

Si necesita solicitar al usuario una confirmación de «sí o no», puede utilizar la función `confirm`. Los usuarios pueden usar las teclas de flecha o pulsar `y` o `n` para seleccionar su respuesta. Esta función devolverá `true` o `false`.

```php
use function Laravel\Prompts\confirm;

$confirmed = confirm('Do you accept the terms?');
```

También puede incluir un valor predeterminado, una redacción personalizada para las etiquetas «Sí» y «No», y una sugerencia informativa:

```php
$confirmed = confirm(
    label: 'Do you accept the terms?',
    default: false,
    yes: 'I accept',
    no: 'I decline',
    hint: 'The terms must be accepted to continue.'
);
```

<a name="confirm-required"></a>
#### Exigir «Sí»

Si es necesario, puede obligar a los usuarios a seleccionar «Sí» pasando el argumento `required`:

```php
$confirmed = confirm(
    label: 'Do you accept the terms?',
    required: true
);
```

Si desea personalizar el mensaje de validación, también puede pasar una cadena:

```php
$confirmed = confirm(
    label: 'Do you accept the terms?',
    required: 'You must accept the terms to continue.'
);
```

<a name="select"></a>
### Selección

Si necesita que el usuario seleccione entre un conjunto de opciones predefinido, puede utilizar la función `select`:

```php
use function Laravel\Prompts\select;

$role = select(
    label: 'What role should the user have?',
    options: ['Member', 'Contributor', 'Owner']
);
```

También puede especificar la opción predeterminada y una sugerencia informativa:

```php
$role = select(
    label: 'What role should the user have?',
    options: ['Member', 'Contributor', 'Owner'],
    default: 'Owner',
    hint: 'The role may be changed at any time.'
);
```

También puede pasar un arreglo asociativo al argumento `options` para que se devuelva la clave seleccionada en lugar de su valor:

```php
$role = select(
    label: 'What role should the user have?',
    options: [
        'member' => 'Member',
        'contributor' => 'Contributor',
        'owner' => 'Owner',
    ],
    default: 'owner'
);
```

Se mostrarán hasta cinco opciones antes de que la lista comience a desplazarse. Puede personalizar este comportamiento pasando el argumento `scroll`:

```php
$role = select(
    label: 'Which category would you like to assign?',
    options: Category::pluck('name', 'id'),
    scroll: 10
);
```

<a name="select-info"></a>
#### Información secundaria

El argumento `info` puede utilizarse para mostrar información adicional sobre la opción resaltada actualmente. Cuando se proporciona una clausura, esta recibirá el valor de la opción resaltada actualmente y debe devolver una cadena o `null`:

```php
$role = select(
    label: 'What role should the user have?',
    options: [
        'member' => 'Member',
        'contributor' => 'Contributor',
        'owner' => 'Owner',
    ],
    info: fn (string $value) => match ($value) {
        'member' => 'Can view and comment.',
        'contributor' => 'Can view, comment, and edit.',
        'owner' => 'Full access to all resources.',
        default => null,
    }
);
```

También puede pasar una cadena estática al argumento `info` si la información no depende de la opción resaltada:

```php
$role = select(
    label: 'What role should the user have?',
    options: ['Member', 'Contributor', 'Owner'],
    info: 'The role may be changed at any time.'
);
```

<a name="select-validation"></a>
#### Validación adicional

A diferencia de otras funciones de indicadores interactivos, la función `select` no acepta el argumento `required` porque no es posible no seleccionar nada. Sin embargo, puede pasar una clausura al argumento `validate` si necesita presentar una opción pero impedir que se seleccione:

```php
$role = select(
    label: 'What role should the user have?',
    options: [
        'member' => 'Member',
        'contributor' => 'Contributor',
        'owner' => 'Owner',
    ],
    validate: fn (string $value) =>
        $value === 'owner' && User::where('role', 'owner')->exists()
            ? 'An owner already exists.'
            : null
);
```

Si el argumento `options` es un arreglo asociativo, la clausura recibirá la clave seleccionada; en caso contrario, recibirá el valor seleccionado. La clausura puede devolver un mensaje de error, o `null` si la validación se supera correctamente.

<a name="multiselect"></a>
### Selección múltiple

Si necesita que el usuario pueda seleccionar varias opciones, puede utilizar la función `multiselect`:

```php
use function Laravel\Prompts\multiselect;

$permissions = multiselect(
    label: 'What permissions should be assigned?',
    options: ['Read', 'Create', 'Update', 'Delete']
);
```

También puede especificar opciones predeterminadas y una sugerencia informativa:

```php
use function Laravel\Prompts\multiselect;

$permissions = multiselect(
    label: 'What permissions should be assigned?',
    options: ['Read', 'Create', 'Update', 'Delete'],
    default: ['Read', 'Create'],
    hint: 'Permissions may be updated at any time.'
);
```

También puede pasar un arreglo asociativo al argumento `options` para devolver las claves de las opciones seleccionadas en lugar de sus valores:

```php
$permissions = multiselect(
    label: 'What permissions should be assigned?',
    options: [
        'read' => 'Read',
        'create' => 'Create',
        'update' => 'Update',
        'delete' => 'Delete',
    ],
    default: ['read', 'create']
);
```

Se mostrarán hasta cinco opciones antes de que la lista comience a desplazarse. Puede personalizar este comportamiento pasando el argumento `scroll`:

```php
$categories = multiselect(
    label: 'What categories should be assigned?',
    options: Category::pluck('name', 'id'),
    scroll: 10
);
```

<a name="multiselect-info"></a>
#### Información secundaria

El argumento `info` puede utilizarse para mostrar información adicional sobre la opción resaltada actualmente. Cuando se proporciona una clausura, esta recibirá el valor de la opción resaltada actualmente y debe devolver una cadena o `null`:

```php
$permissions = multiselect(
    label: 'What permissions should be assigned?',
    options: [
        'read' => 'Read',
        'create' => 'Create',
        'update' => 'Update',
        'delete' => 'Delete',
    ],
    info: fn (string $value) => match ($value) {
        'read' => 'View resources and their properties.',
        'create' => 'Create new resources.',
        'update' => 'Modify existing resources.',
        'delete' => 'Permanently remove resources.',
        default => null,
    }
);
```

<a name="multiselect-required"></a>
#### Exigir un valor

De forma predeterminada, el usuario puede seleccionar cero o más opciones. Puede pasar el argumento `required` para exigir en su lugar una o más opciones:

```php
$categories = multiselect(
    label: 'What categories should be assigned?',
    options: Category::pluck('name', 'id'),
    required: true
);
```

Si desea personalizar el mensaje de validación, puede proporcionar una cadena al argumento `required`:

```php
$categories = multiselect(
    label: 'What categories should be assigned?',
    options: Category::pluck('name', 'id'),
    required: 'You must select at least one category'
);
```

<a name="multiselect-validation"></a>
#### Validación adicional

Puede pasar una clausura al argumento `validate` si necesita presentar una opción pero impedir que se seleccione:

```php
$permissions = multiselect(
    label: 'What permissions should the user have?',
    options: [
        'read' => 'Read',
        'create' => 'Create',
        'update' => 'Update',
        'delete' => 'Delete',
    ],
    validate: fn (array $values) => ! in_array('read', $values)
        ? 'All users require the read permission.'
        : null
);
```

Si el argumento `options` es un arreglo asociativo, la clausura recibirá las claves seleccionadas; en caso contrario, recibirá los valores seleccionados. La clausura puede devolver un mensaje de error, o `null` si la validación se supera correctamente.

<a name="suggest"></a>
### Sugerencias

La función `suggest` puede utilizarse para proporcionar autocompletado de posibles opciones. El usuario aún puede proporcionar cualquier respuesta, independientemente de las sugerencias de autocompletado:

```php
use function Laravel\Prompts\suggest;

$name = suggest('What is your name?', ['Taylor', 'Dayle']);
```

Como alternativa, puede pasar una clausura como segundo argumento a la función `suggest`. La clausura se llamará cada vez que el usuario escriba un carácter de entrada. La clausura debe aceptar un parámetro de cadena que contenga la entrada del usuario hasta ese momento y devolver un arreglo de opciones para el autocompletado:

```php
$name = suggest(
    label: 'What is your name?',
    options: fn ($value) => collect(['Taylor', 'Dayle'])
        ->filter(fn ($name) => Str::contains($name, $value, ignoreCase: true))
);
```

También puede incluir texto de marcador de posición, un valor predeterminado y una sugerencia informativa:

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    placeholder: 'E.g. Taylor',
    default: $user?->name,
    hint: 'This will be displayed on your profile.'
);
```

<a name="suggest-info"></a>
#### Información secundaria

El argumento `info` puede utilizarse para mostrar información adicional sobre la opción resaltada actualmente. Cuando se proporciona una clausura, esta recibirá el valor de la opción resaltada actualmente y debe devolver una cadena o `null`:

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    info: fn (string $value) => match ($value) {
        'Taylor' => 'Administrator',
        'Dayle' => 'Contributor',
        default => null,
    }
);
```

<a name="suggest-required"></a>
#### Valores obligatorios

Si es necesario ingresar un valor, puede pasar el argumento `required`:

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    required: true
);
```

Si desea personalizar el mensaje de validación, también puede pasar una cadena:

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    required: 'Your name is required.'
);
```

<a name="suggest-validation"></a>
#### Validación adicional

Por último, si desea realizar una lógica de validación adicional, puede pasar una clausura al argumento `validate`:

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    validate: fn (string $value) => match (true) {
        strlen($value) < 3 => 'The name must be at least 3 characters.',
        strlen($value) > 255 => 'The name must not exceed 255 characters.',
        default => null
    }
);
```

La clausura recibirá el valor ingresado y puede devolver un mensaje de error, o `null` si la validación se supera correctamente.

Como alternativa, puede aprovechar la potencia del [validador](/docs/{{version}}/validation) de Laravel. Para hacerlo, proporcione al argumento `validate` un arreglo que contenga el nombre del atributo y las reglas de validación deseadas:

```php
$name = suggest(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle'],
    validate: ['name' => 'required|min:3|max:255']
);
```

<a name="search"></a>
### Búsqueda

Si tiene muchas opciones para que el usuario seleccione, la función `search` permite al usuario escribir una consulta de búsqueda para filtrar los resultados antes de utilizar las teclas de flecha para seleccionar una opción:

```php
use function Laravel\Prompts\search;

$id = search(
    label: 'Search for the user that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : []
);
```

La clausura recibirá el texto que el usuario ha escrito hasta ese momento y debe devolver un arreglo de opciones. Si devuelve un arreglo asociativo, se devolverá la clave de la opción seleccionada; en caso contrario, se devolverá su valor.

Al filtrar un arreglo del que se pretende devolver el valor, debe utilizar la función `array_values` o el método `values` de Collection para asegurarse de que el arreglo no se vuelva asociativo:

```php
$names = collect(['Taylor', 'Abigail']);

$selected = search(
    label: 'Search for the user that should receive the mail',
    options: fn (string $value) => $names
        ->filter(fn ($name) => Str::contains($name, $value, ignoreCase: true))
        ->values()
        ->all(),
);
```

También puede incluir texto de marcador de posición y una sugerencia informativa:

```php
$id = search(
    label: 'Search for the user that should receive the mail',
    placeholder: 'E.g. Taylor Otwell',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    hint: 'The user will receive an email immediately.'
);
```

Se mostrarán hasta cinco opciones antes de que la lista comience a desplazarse. Puede personalizar este comportamiento pasando el argumento `scroll`:

```php
$id = search(
    label: 'Search for the user that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    scroll: 10
);
```

<a name="search-info"></a>
#### Información secundaria

El argumento `info` puede utilizarse para mostrar información adicional sobre la opción resaltada actualmente. Cuando se proporciona una clausura, esta recibirá el valor de la opción resaltada actualmente y debe devolver una cadena o `null`:

```php
$id = search(
    label: 'Search for the user that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    info: fn (int $userId) => User::find($userId)?->email
);
```

<a name="search-validation"></a>
#### Validación adicional

Si desea realizar una lógica de validación adicional, puede pasar una clausura al argumento `validate`:

```php
$id = search(
    label: 'Search for the user that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    validate: function (int|string $value) {
        $user = User::findOrFail($value);

        if ($user->opted_out) {
            return 'This user has opted-out of receiving mail.';
        }
    }
);
```

Si la clausura de `options` devuelve un arreglo asociativo, la clausura recibirá la clave seleccionada; en caso contrario, recibirá el valor seleccionado. La clausura puede devolver un mensaje de error, o `null` si la validación se supera correctamente.

<a name="multisearch"></a>
### Búsqueda múltiple

Si tiene muchas opciones que pueden buscarse y necesita que el usuario pueda seleccionar varios elementos, la función `multisearch` permite al usuario escribir una consulta de búsqueda para filtrar los resultados antes de utilizar las teclas de flecha y la barra espaciadora para seleccionar opciones:

```php
use function Laravel\Prompts\multisearch;

$ids = multisearch(
    'Search for users who should receive the mail',
    fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : []
);
```

La clausura recibirá el texto que el usuario ha escrito hasta ese momento y debe devolver un arreglo de opciones. Si devuelve un arreglo asociativo, se devolverán las claves de las opciones seleccionadas; en caso contrario, se devolverán sus valores en su lugar.

Al filtrar un arreglo del que se pretende devolver el valor, debe utilizar la función `array_values` o el método `values` de Collection para asegurarse de que el arreglo no se vuelva asociativo:

```php
$names = collect(['Taylor', 'Abigail']);

$selected = multisearch(
    label: 'Search for users who should receive the mail',
    options: fn (string $value) => $names
        ->filter(fn ($name) => Str::contains($name, $value, ignoreCase: true))
        ->values()
        ->all(),
);
```

También puede incluir texto de marcador de posición y una sugerencia informativa:

```php
$ids = multisearch(
    label: 'Search for users who should receive the mail',
    placeholder: 'E.g. Taylor Otwell',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    hint: 'The user will receive an email immediately.'
);
```

Se mostrarán hasta cinco opciones antes de que la lista comience a desplazarse. Puede personalizar este comportamiento proporcionando el argumento `scroll`:

```php
$ids = multisearch(
    label: 'Search for the users that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    scroll: 10
);
```

<a name="multisearch-info"></a>
#### Información secundaria

El argumento `info` puede utilizarse para mostrar información adicional sobre la opción resaltada actualmente. Cuando se proporciona una clausura, esta recibirá el valor de la opción resaltada actualmente y debe devolver una cadena o `null`:

```php
$ids = multisearch(
    label: 'Search for the users that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    info: fn (int $userId) => User::find($userId)?->email
);
```

<a name="multisearch-required"></a>
#### Exigir un valor

De forma predeterminada, el usuario puede seleccionar cero o más opciones. Puede pasar el argumento `required` para exigir en su lugar una o más opciones:

```php
$ids = multisearch(
    label: 'Search for the users that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    required: true
);
```

Si desea personalizar el mensaje de validación, también puede proporcionar una cadena al argumento `required`:

```php
$ids = multisearch(
    label: 'Search for the users that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    required: 'You must select at least one user.'
);
```

<a name="multisearch-validation"></a>
#### Validación adicional

Si desea realizar una lógica de validación adicional, puede pasar una clausura al argumento `validate`:

```php
$ids = multisearch(
    label: 'Search for the users that should receive the mail',
    options: fn (string $value) => strlen($value) > 0
        ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
        : [],
    validate: function (array $values) {
        $optedOut = User::whereLike('name', '%a%')->findMany($values);

        if ($optedOut->isNotEmpty()) {
            return $optedOut->pluck('name')->join(', ', ', and ').' have opted out.';
        }
    }
);
```

Si la clausura de `options` devuelve un arreglo asociativo, la clausura recibirá las claves seleccionadas; en caso contrario, recibirá los valores seleccionados. La clausura puede devolver un mensaje de error, o `null` si la validación se supera correctamente.

<a name="pause"></a>
### Pausa

La función `pause` puede utilizarse para mostrar texto informativo al usuario y esperar a que confirme su deseo de continuar pulsando la tecla Intro / Retorno:

```php
use function Laravel\Prompts\pause;

pause('Press ENTER to continue.');
```

<a name="autocomplete"></a>
### Autocompletado

La función `autocomplete` puede utilizarse para proporcionar autocompletado en línea de posibles opciones. A medida que el usuario escribe, las sugerencias que coincidan con su entrada aparecerán como texto fantasma que puede aceptarse pulsando `Tab` o la tecla de flecha hacia la derecha:

```php
use function Laravel\Prompts\autocomplete;

$name = autocomplete(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle', 'Jess', 'Nuno', 'Tim']
);
```

También puede incluir texto de marcador de posición, un valor predeterminado y una sugerencia informativa:

```php
$name = autocomplete(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle', 'Jess', 'Nuno', 'Tim'],
    placeholder: 'E.g. Taylor',
    default: $user?->name,
    hint: 'Use tab to accept, up/down to cycle.'
);
```

<a name="autocomplete-closure"></a>
#### Opciones dinámicas

También puede pasar una clausura para generar opciones dinámicamente según la entrada del usuario. La clausura se llamará cada vez que el usuario escriba un carácter y debe devolver un arreglo de opciones para el autocompletado:

```php
$file = autocomplete(
    label: 'Which file?',
    options: fn (string $value) => collect($files)
        ->filter(fn ($file) => str_starts_with(strtolower($file), strtolower($value)))
        ->values()
        ->all(),
);
```

<a name="autocomplete-required"></a>
#### Valores obligatorios

Si es necesario ingresar un valor, puede pasar el argumento `required`:

```php
$name = autocomplete(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle', 'Jess', 'Nuno', 'Tim'],
    required: true
);
```

Si desea personalizar el mensaje de validación, también puede pasar una cadena:

```php
$name = autocomplete(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle', 'Jess', 'Nuno', 'Tim'],
    required: 'Your name is required.'
);
```

<a name="autocomplete-validation"></a>
#### Validación adicional

Por último, si desea realizar una lógica de validación adicional, puede pasar una clausura al argumento `validate`:

```php
$name = autocomplete(
    label: 'What is your name?',
    options: ['Taylor', 'Dayle', 'Jess', 'Nuno', 'Tim'],
    validate: fn (string $value) => match (true) {
        strlen($value) < 3 => 'The name must be at least 3 characters.',
        strlen($value) > 255 => 'The name must not exceed 255 characters.',
        default => null
    }
);
```

La clausura recibirá el valor ingresado y puede devolver un mensaje de error, o `null` si la validación se supera correctamente.

<a name="transforming-input-before-validation"></a>
## Transformar la entrada antes de la validación

A veces puede que desee transformar la entrada del indicador interactivo antes de que se realice la validación. Por ejemplo, puede que desee eliminar los espacios en blanco de cualquier cadena proporcionada. Para lograrlo, muchas de las funciones de indicadores interactivos proporcionan un argumento `transform`, que acepta una clausura:

```php
$name = text(
    label: 'What is your name?',
    transform: fn (string $value) => trim($value),
    validate: fn (string $value) => match (true) {
        strlen($value) < 3 => 'The name must be at least 3 characters.',
        strlen($value) > 255 => 'The name must not exceed 255 characters.',
        default => null
    }
);
```

<a name="forms"></a>
## Formularios

A menudo tendrá varios indicadores interactivos que se mostrarán en secuencia para recopilar información antes de realizar acciones adicionales. Puede utilizar la función `form` para crear un conjunto agrupado de indicadores interactivos que el usuario deba completar:

```php
use function Laravel\Prompts\form;

$responses = form()
    ->text('What is your name?', required: true)
    ->password('What is your password?', validate: ['password' => 'min:8'])
    ->confirm('Do you accept the terms?')
    ->submit();
```

El método `submit` devolverá un arreglo indexado numéricamente que contiene todas las respuestas de los indicadores interactivos del formulario. Sin embargo, puede proporcionar un nombre para cada indicador interactivo mediante el argumento `name`. Cuando se proporciona un nombre, podrá accederse a la respuesta del indicador interactivo con ese nombre mediante dicho nombre:

```php
use App\Models\User;
use function Laravel\Prompts\form;

$responses = form()
    ->text('What is your name?', required: true, name: 'name')
    ->password(
        label: 'What is your password?',
        validate: ['password' => 'min:8'],
        name: 'password'
    )
    ->confirm('Do you accept the terms?')
    ->submit();

User::create([
    'name' => $responses['name'],
    'password' => $responses['password'],
]);
```

El principal beneficio de utilizar la función `form` es la posibilidad de que el usuario vuelva a indicadores interactivos anteriores del formulario utilizando `CTRL + U`. Esto permite al usuario corregir errores o modificar selecciones sin necesidad de cancelar y reiniciar todo el formulario.

Si necesita un control más detallado sobre un indicador interactivo en un formulario, puede invocar el método `add` en lugar de llamar directamente a una de las funciones de indicadores interactivos. El método `add` recibe todas las respuestas anteriores proporcionadas por el usuario:

```php
use function Laravel\Prompts\form;
use function Laravel\Prompts\outro;
use function Laravel\Prompts\text;

$responses = form()
    ->text('What is your name?', required: true, name: 'name')
    ->add(function ($responses) {
        return text("How old are you, {$responses['name']}?");
    }, name: 'age')
    ->submit();

outro("Your name is {$responses['name']} and you are {$responses['age']} years old.");
```

<a name="informational-messages"></a>
## Mensajes informativos

Las funciones `note`, `info`, `warning`, `error` y `alert` pueden utilizarse para mostrar mensajes informativos:

```php
use function Laravel\Prompts\info;

info('Package installed successfully.');
```

<a name="callouts"></a>
## Recuadros de aviso

La función `callout` muestra un mensaje en un cuadro con una etiqueta y un contenido. Los recuadros de aviso son útiles para mostrar información importante que debe destacar, como resúmenes de despliegue, detalles de errores o actualizaciones de estado:

```php
use function Laravel\Prompts\callout;

callout(
    label: 'Environment Configured',
    content: 'Your application is running in production mode with 4 workers.',
);
```

Puede pasar `warning` o `error` como argumento `type` para cambiar el estilo visual del recuadro de aviso:

```php
callout(
    label: 'Deprecation Notice',
    content: 'The `--prefer-stable` flag will be removed in v4.0. Use `--stability=stable` instead.',
    type: 'warning',
);

callout(
    label: 'Database Connection Failed',
    content: 'Could not connect to MySQL on 127.0.0.1:3306.',
    type: 'error',
);
```

El argumento `info` agrega una línea de pie al recuadro de aviso, lo cual es útil para mostrar metadatos como identificadores o marcas de tiempo:

```php
callout(
    label: 'Deployment Summary',
    content: 'Your application was deployed to production.',
    info: 'deploy-id: d4f8a2c',
);
```

<a name="callout-rich-content"></a>
#### Contenido enriquecido

En lugar de pasar una cadena, puede pasar un arreglo de cadenas y elementos para construir recuadros de aviso enriquecidos y estructurados. La clase `Element` proporciona métodos de creación para encabezados, listas con viñetas, listas numeradas, listas de clave-valor y enlaces:

```php
use Laravel\Prompts\Elements\Element;

use function Laravel\Prompts\callout;

callout('Deployment Summary', [
    'Your application was deployed to production at 2024-03-15 14:32 UTC.',
    Element::heading('What Changed'),
    Element::bulletedList([
        'Migrated 3 pending database migrations',
        'Cleared and rebuilt route cache',
        'Restarted 4 queue workers',
    ]),
    Element::heading('Next Steps'),
    Element::numberedList([
        'Verify the health check endpoint at /up',
        'Monitor error rates for the next 15 minutes',
        'Confirm background jobs are processing',
    ]),
]);
```

También puede utilizar `Element::keyValueList` para mostrar datos etiquetados:

```php
callout('Database Connection Failed', [
    'Could not connect to the database server.',
    Element::keyValueList([
        'Host' => '127.0.0.1',
        'Port' => '3306',
        'Database' => 'forge',
        'Status' => 'Connection refused',
    ]),
], type: 'error');
```

El método `Element::link` crea un hipervínculo en el que se puede hacer clic en las terminales que admiten [OSC 8](https://gist.github.com/egmontkob/eb114294efbcd5adb1944c9f3cb5feda). Puede proporcionar solo una URL, o una URL con una etiqueta personalizada:

```php
callout('Server Health Check', [
    'Multiple services are reporting degraded performance.',
    Element::heading('Affected Services'),
    'Look here: '.Element::link('https://example.com/health', 'Health Dashboard'),
    Element::link('https://example.com/health'),
]);
```

Si no se proporciona una etiqueta, la propia URL se mostrará como texto del enlace.

<a name="tables"></a>
## Tablas

La función `table` facilita mostrar varias filas y columnas de datos. Solo necesita proporcionar los nombres de las columnas y los datos de la tabla:

```php
use function Laravel\Prompts\table;

table(
    headers: ['Name', 'Email'],
    rows: User::all(['name', 'email'])->toArray()
);
```

<a name="spin"></a>
## Indicador giratorio

La función `spin` muestra un indicador giratorio junto con un mensaje opcional mientras ejecuta una clausura especificada. Sirve para indicar procesos en curso y devuelve los resultados de la clausura al finalizar:

```php
use function Laravel\Prompts\spin;

$response = spin(
    callback: fn () => Http::get('http://example.com'),
    message: 'Fetching response...'
);
```

> [!WARNING]
> La función `spin` requiere la extensión de PHP [PCNTL](https://www.php.net/manual/en/book.pcntl.php) para animar el indicador giratorio. Cuando esta extensión no está disponible, aparecerá en su lugar una versión estática del indicador giratorio.

<a name="progress"></a>
## Barras de progreso

Para tareas de larga duración, puede ser útil mostrar una barra de progreso que informe a los usuarios sobre cuánto se ha completado la tarea. Utilizando la función `progress`, Laravel mostrará una barra de progreso y avanzará su progreso por cada iteración sobre un valor iterable determinado:

```php
use function Laravel\Prompts\progress;

$users = progress(
    label: 'Updating users',
    steps: User::all(),
    callback: fn ($user) => $this->performTask($user)
);
```

La función `progress` actúa como una función de asignación y devolverá un arreglo que contiene el valor devuelto de cada iteración de su clausura.

La clausura también puede aceptar la instancia de `Laravel\Prompts\Progress`, lo que permite modificar la etiqueta y la sugerencia en cada iteración:

```php
$users = progress(
    label: 'Updating users',
    steps: User::all(),
    callback: function ($user, $progress) {
        $progress
            ->label("Updating {$user->name}")
            ->hint("Created on {$user->created_at}");

        return $this->performTask($user);
    },
    hint: 'This may take some time.'
);
```

A veces puede que necesite un control más manual sobre cómo se hace avanzar una barra de progreso. Primero, defina el número total de pasos por los que iterará el proceso. Luego, haga avanzar la barra de progreso mediante el método `advance` después de procesar cada elemento:

```php
$progress = progress(label: 'Updating users', steps: 10);

$users = User::all();

$progress->start();

foreach ($users as $user) {
    $this->performTask($user);

    $progress->advance();
}

$progress->finish();
```

<a name="task"></a>
## Tarea

La función `task` muestra una tarea etiquetada con un indicador giratorio y un área de salida en directo con desplazamiento mientras se ejecuta una clausura determinada. Es ideal para envolver procesos de larga duración, como la instalación de dependencias o los scripts de despliegue, y proporciona visibilidad en tiempo real de lo que está ocurriendo:

```php
use function Laravel\Prompts\task;

task(
    label: 'Installing dependencies',
    callback: function ($logger) {
        // Long-running process...
    }
);
```

La clausura recibe una instancia de `Logger` que puede utilizarse para mostrar líneas de registro, mensajes de estado y texto en transmisión en el área de salida de la tarea.

> [!WARNING]
> La función `task` requiere la extensión de PHP [PCNTL](https://www.php.net/manual/en/book.pcntl.php) para animar el indicador giratorio. Cuando esta extensión no está disponible, aparecerá en su lugar una versión estática de la tarea.

<a name="task-logging"></a>
#### Líneas de registro

El método `line` escribe una única línea de registro en el área de salida con desplazamiento de la tarea:

```php
task(
    label: 'Installing dependencies',
    callback: function ($logger) {
        $logger->line('Resolving packages...');
        // ...
        $logger->line('Downloading laravel/framework');
        // ...
    }
);
```

<a name="task-status-messages"></a>
#### Mensajes de estado

Puede utilizar los métodos `success`, `warning` y `error` para mostrar mensajes de estado. Estos aparecen como mensajes estables y resaltados sobre el área de registro con desplazamiento:

```php
task(
    label: 'Deploying application',
    callback: function ($logger) {
        $logger->line('Pulling latest changes...');
        // ...
        $logger->success('Changes pulled!');

        $logger->line('Running migrations...');
        // ...
        $logger->warning('No new migrations to run.');

        $logger->line('Clearing cache...');
        // ...
        $logger->success('Cache cleared!');
    }
);
```

<a name="task-label"></a>
#### Actualizar la etiqueta

El método `label` permite actualizar la etiqueta de la tarea mientras se está ejecutando:

```php
task(
    label: 'Starting deployment...',
    callback: function ($logger) {
        $logger->label('Pulling latest changes...');
        // ...
        $logger->label('Running migrations...');
        // ...
        $logger->label('Clearing cache...');
        // ...
    }
);
```

<a name="task-sub-label"></a>
#### Mostrar una subetiqueta

El método `subLabel` muestra una línea atenuada debajo de la etiqueta principal de la tarea, lo cual es útil para comunicar un estado efímero, como el paso actual en progreso. Pase una cadena vacía para borrar la subetiqueta:

```php
task(
    label: 'Deploying',
    callback: function ($logger) {
        $logger->subLabel('Building assets...');
        // ...
        $logger->subLabel('Running migrations...');
        // ...
        $logger->subLabel('');
    }
);
```

También puede proporcionar una subetiqueta inicial mediante el argumento `subLabel`:

```php
task(
    label: 'Deploying',
    callback: function ($logger) {
        // ...
    },
    subLabel: 'Preparing...'
);
```

<a name="task-streaming"></a>
#### Transmitir texto

Para procesos que producen salida de forma incremental, como las respuestas generadas por IA, el método `partial` permite transmitir texto palabra por palabra o fragmento por fragmento. Cuando la transmisión haya finalizado, llame a `commitPartial` para finalizar la salida:

```php
task(
    label: 'Generating response...',
    callback: function ($logger) {
        foreach ($words as $word) {
            $logger->partial($word . ' ');
        }

        $logger->commitPartial();
    }
);
```

<a name="task-limit"></a>
#### Personalizar el límite de salida

De forma predeterminada, la tarea muestra hasta 10 líneas de salida con desplazamiento. Puede personalizar este límite mediante el argumento `limit`:

```php
task(
    label: 'Installing dependencies',
    callback: function ($logger) {
        // ...
    },
    limit: 20
);
```

<a name="task-keep-summary"></a>
#### Conservar el resumen

De forma predeterminada, la salida de la tarea se borra cuando la clausura finaliza. Si desea conservar los mensajes de estado en pantalla después de que la tarea haya finalizado, puede pasar el argumento `keepSummary`:

```php
task(
    label: 'Deploying',
    callback: function ($logger) {
        $logger->success('Assets built');
        // ...
        $logger->success('Migrations complete');
    },
    keepSummary: true,
);
```

<a name="stream"></a>
## Transmisión

La función `stream` muestra texto que se transmite a la terminal, ideal para mostrar contenido generado por IA o cualquier texto que llegue de forma incremental:

```php
use function Laravel\Prompts\stream;

$stream = stream();

foreach ($words as $word) {
    $stream->append($word . ' ');
    usleep(25_000); // Simulate delay between chunks...
}

$stream->close();
```

El método `append` agrega texto a la transmisión y lo muestra con un efecto gradual de aparición. Cuando todo el contenido se haya transmitido, llame al método `close` para finalizar la salida y restaurar el cursor.

<a name="terminal-title"></a>
## Título de la terminal

La función `title` actualiza el título de la ventana o pestaña de la terminal del usuario:

```php
use function Laravel\Prompts\title;

title('Installing Dependencies');
```

Para restablecer el título de la terminal a su valor predeterminado, pase una cadena vacía:

```php
title('');
```

<a name="clear"></a>
## Limpieza de la terminal

La función `clear` puede utilizarse para limpiar la terminal del usuario:

```php
use function Laravel\Prompts\clear;

clear();
```

<a name="terminal-considerations"></a>
## Consideraciones sobre la terminal

<a name="terminal-width"></a>
#### Ancho de la terminal

Si la longitud de cualquier etiqueta, opción o mensaje de validación supera el número de «columnas» de la terminal del usuario, se truncará automáticamente para que quepa. Considere reducir al mínimo la longitud de estas cadenas si los usuarios pueden estar utilizando terminales más estrechas. Una longitud máxima normalmente segura es de 74 caracteres para admitir una terminal de 80 caracteres.

<a name="terminal-height"></a>
#### Altura de la terminal

Para cualquier indicador interactivo que acepte el argumento `scroll`, el valor configurado se reducirá automáticamente para ajustarse a la altura de la terminal del usuario, incluido el espacio para un mensaje de validación.

<a name="fallbacks"></a>
## Entornos no compatibles y alternativas de reserva

Laravel Prompts es compatible con macOS, Linux, y Windows con WSL. Debido a las limitaciones de la versión de PHP para Windows, actualmente no es posible utilizar Laravel Prompts en Windows fuera de WSL.

Por este motivo, Laravel Prompts admite recurrir a una implementación alternativa, como el [Symfony Console Question Helper](https://symfony.com/doc/current/components/console/helpers/questionhelper.html).

> [!NOTE]
> Cuando se utiliza Laravel Prompts con el framework de Laravel, las alternativas de reserva para cada indicador interactivo se han configurado por usted y se habilitarán automáticamente en entornos no compatibles.

<a name="fallback-conditions"></a>
#### Condiciones de la alternativa de reserva

Si no utiliza Laravel o necesita personalizar cuándo se utiliza el comportamiento de alternativa de reserva, puede pasar un valor booleano al método estático `fallbackWhen` de la clase `Prompt`:

```php
use Laravel\Prompts\Prompt;

Prompt::fallbackWhen(
    ! $input->isInteractive() || windows_os() || app()->runningUnitTests()
);
```

<a name="fallback-behavior"></a>
#### Comportamiento de alternativa de reserva

Si no utiliza Laravel o necesita personalizar el comportamiento de alternativa de reserva, puede pasar una clausura al método estático `fallbackUsing` de cada clase de indicador interactivo:

```php
use Laravel\Prompts\TextPrompt;
use Symfony\Component\Console\Question\Question;
use Symfony\Component\Console\Style\SymfonyStyle;

TextPrompt::fallbackUsing(function (TextPrompt $prompt) use ($input, $output) {
    $question = (new Question($prompt->label, $prompt->default ?: null))
        ->setValidator(function ($answer) use ($prompt) {
            if ($prompt->required && $answer === null) {
                throw new \RuntimeException(
                    is_string($prompt->required) ? $prompt->required : 'Required.'
                );
            }

            if ($prompt->validate) {
                $error = ($prompt->validate)($answer ?? '');

                if ($error) {
                    throw new \RuntimeException($error);
                }
            }

            return $answer;
        });

    return (new SymfonyStyle($input, $output))
        ->askQuestion($question);
});
```

Las alternativas de reserva deben configurarse individualmente para cada clase de indicador interactivo. La clausura recibirá una instancia de la clase del indicador interactivo y debe devolver un tipo adecuado para el indicador interactivo.

<a name="testing"></a>
## Pruebas

Laravel proporciona una variedad de métodos para comprobar que el comando muestra los mensajes de indicador interactivo esperados:

```php tab=Pest
test('report generation', function () {
    $this->artisan('report:generate')
        ->expectsPromptsInfo('Welcome to the application!')
        ->expectsPromptsWarning('This action cannot be undone')
        ->expectsPromptsError('Something went wrong')
        ->expectsPromptsAlert('Important notice!')
        ->expectsPromptsIntro('Starting process...')
        ->expectsPromptsOutro('Process completed!')
        ->expectsPromptsTable(
            headers: ['Name', 'Email'],
            rows: [
                ['Taylor Otwell', 'taylor@example.com'],
                ['Jason Beggs', 'jason@example.com'],
            ]
        )
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
public function test_report_generation(): void
{
    $this->artisan('report:generate')
        ->expectsPromptsInfo('Welcome to the application!')
        ->expectsPromptsWarning('This action cannot be undone')
        ->expectsPromptsError('Something went wrong')
        ->expectsPromptsAlert('Important notice!')
        ->expectsPromptsIntro('Starting process...')
        ->expectsPromptsOutro('Process completed!')
        ->expectsPromptsTable(
            headers: ['Name', 'Email'],
            rows: [
                ['Taylor Otwell', 'taylor@example.com'],
                ['Jason Beggs', 'jason@example.com'],
            ]
        )
        ->assertExitCode(0);
}
```
