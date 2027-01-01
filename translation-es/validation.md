# Validación

- [Introducción](#introduction)
- [Guía rápida de validación](#validation-quickstart)
    - [Definición de las rutas](#quick-defining-the-routes)
    - [Creación del controlador](#quick-creating-the-controller)
    - [Escritura de la lógica de validación](#quick-writing-the-validation-logic)
    - [Visualización de los errores de validación](#quick-displaying-the-validation-errors)
    - [Volver a completar los formularios](#repopulating-forms)
    - [Nota sobre los campos opcionales](#a-note-on-optional-fields)
    - [Formato de la respuesta de error de validación](#validation-error-response-format)
- [Validación mediante solicitudes de formulario](#form-request-validation)
    - [Creación de solicitudes de formulario](#creating-form-requests)
    - [Autorización de solicitudes de formulario](#authorizing-form-requests)
    - [Personalización de los mensajes de error](#customizing-the-error-messages)
    - [Preparación de la entrada para la validación](#preparing-input-for-validation)
- [Creación manual de validadores](#manually-creating-validators)
    - [Redirección automática](#automatic-redirection)
    - [Bolsas de errores con nombre](#named-error-bags)
    - [Personalización de los mensajes de error](#manual-customizing-the-error-messages)
    - [Realización de una validación adicional](#performing-additional-validation)
- [Trabajar con la entrada validada](#working-with-validated-input)
- [Trabajar con los mensajes de error](#working-with-error-messages)
    - [Especificación de mensajes personalizados en archivos de idioma](#specifying-custom-messages-in-language-files)
    - [Especificación de atributos en archivos de idioma](#specifying-attribute-in-language-files)
    - [Especificación de valores en archivos de idioma](#specifying-values-in-language-files)
- [Reglas de validación disponibles](#available-validation-rules)
    - [Constructores de reglas](#rule-builders)
- [Adición condicional de reglas](#conditionally-adding-rules)
- [Validación de arreglos](#validating-arrays)
    - [Validación de la entrada de arreglos anidados](#validating-nested-array-input)
    - [Índices y posiciones de los mensajes de error](#error-message-indexes-and-positions)
- [Validación de archivos](#validating-files)
- [Validación de contraseñas](#validating-passwords)
- [Derivación de reglas a partir de esquemas JSON](#deriving-rules-from-json-schemas)
- [Reglas de validación personalizadas](#custom-validation-rules)
    - [Uso de objetos de regla](#using-rule-objects)
    - [Uso de closures](#using-closures)
    - [Reglas implícitas](#implicit-rules)

<a name="introduction"></a>
## Introducción

Laravel ofrece varios enfoques diferentes para validar los datos entrantes de su aplicación. Lo más común es utilizar el método `validate` disponible en todas las solicitudes HTTP entrantes. Sin embargo, también analizaremos otros enfoques de validación.

Laravel incluye una amplia variedad de reglas de validación útiles que puede aplicar a los datos, e incluso ofrece la posibilidad de validar si los valores son únicos en una tabla determinada de la base de datos. Trataremos cada una de estas reglas de validación en detalle para que conozca todas las características de validación de Laravel.

<a name="validation-quickstart"></a>
## Guía rápida de validación

Para conocer las potentes características de validación de Laravel, veamos un ejemplo completo de cómo validar un formulario y mostrar los mensajes de error al usuario. Al leer esta descripción general de alto nivel, podrá hacerse una buena idea general de cómo validar los datos de las solicitudes entrantes con Laravel:

<a name="quick-defining-the-routes"></a>
### Definición de las rutas

En primer lugar, supongamos que tenemos definidas las siguientes rutas en nuestro archivo `routes/web.php`:

```php
use App\Http\Controllers\PostController;

Route::get('/post/create', [PostController::class, 'create']);
Route::post('/post', [PostController::class, 'store']);
```

La ruta `GET` mostrará un formulario para que el usuario cree una nueva entrada de blog, mientras que la ruta `POST` almacenará la nueva entrada de blog en la base de datos.

<a name="quick-creating-the-controller"></a>
### Creación del controlador

A continuación, veamos un controlador sencillo que gestiona las solicitudes entrantes a estas rutas. Por ahora dejaremos vacío el método `store`:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\View\View;

class PostController extends Controller
{
    /**
     * Mostrar el formulario para crear una nueva publicación de blog
     */
    public function create(): View
    {
        return view('post.create');
    }

    /**
     * Almacenar una nueva publicación de blog
     */
    public function store(Request $request): RedirectResponse
    {
        // Validate and store the blog post...

        $post = /** ... */

        return to_route('post.show', ['post' => $post->id]);
    }
}
```

<a name="quick-writing-the-validation-logic"></a>
### Escritura de la lógica de validación

Ahora estamos listos para completar nuestro método `store` con la lógica para validar la nueva entrada de blog. Para ello, usaremos el método `validate` proporcionado por el objeto `Illuminate\Http\Request`. Si las reglas de validación se cumplen, su código seguirá ejecutándose con normalidad; sin embargo, si la validación falla, se lanzará una excepción `Illuminate\Validation\ValidationException` y la respuesta de error adecuada se enviará automáticamente al usuario.

Si la validación falla durante una solicitud HTTP tradicional, se generará una respuesta de redirección a la URL anterior. Si la solicitud entrante es una solicitud XHR, se devolverá una [respuesta JSON que contiene los mensajes de error de validación](#validation-error-response-format).

Para comprender mejor el método `validate`, volvamos al método `store`:

```php
/**
 * Store a new blog post.
 */
public function store(Request $request): RedirectResponse
{
    $validated = $request->validate([
        'title' => ['required', 'unique:posts', 'max:255'],
        'body' => ['required'],
    ]);

    // The blog post is valid...

    return redirect('/posts');
}
```

Como puede ver, las reglas de validación se pasan al método `validate`. No se preocupe: todas las reglas de validación disponibles están [documentadas](#available-validation-rules). De nuevo, si la validación falla, la respuesta adecuada se generará automáticamente. Si la validación tiene éxito, nuestro controlador seguirá ejecutándose con normalidad.

Además, puede utilizar el método `validateWithBag` para validar una solicitud y almacenar los mensajes de error en una [bolsa de errores con nombre](#named-error-bags):

```php
$validated = $request->validateWithBag('post', [
    'title' => ['required', 'unique:posts', 'max:255'],
    'body' => ['required'],
]);
```

<a name="stopping-on-first-validation-failure"></a>
#### Detener la validación tras el primer fallo

A veces puede desear detener la ejecución de las reglas de validación en un atributo tras el primer fallo de validación. Para ello, asigne la regla `bail` al atributo:

```php
$request->validate([
    'title' => ['bail', 'required', 'unique:posts', 'max:255'],
    'body' => ['required'],
]);
```

En este ejemplo, si falla la regla `unique` del atributo `title`, la regla `max` no se comprobará. Las reglas se validarán en el orden en que se asignen.

<a name="a-note-on-nested-attributes"></a>
#### Nota sobre los atributos anidados

Si la solicitud HTTP entrante contiene datos de campo "anidados", puede especificar estos campos en sus reglas de validación utilizando la sintaxis de "puntos":

```php
$request->validate([
    'title' => ['required', 'unique:posts', 'max:255'],
    'author.name' => ['required'],
    'author.description' => ['required'],
]);
```

Por otro lado, si el nombre de su campo contiene un punto literal, puede evitar explícitamente que se interprete como sintaxis de "puntos" escapando el punto con una barra invertida:

```php
$request->validate([
    'title' => ['required', 'unique:posts', 'max:255'],
    'v1\.0' => ['required'],
]);
```

<a name="quick-displaying-the-validation-errors"></a>
### Visualización de los errores de validación

¿Qué ocurre entonces si los campos de la solicitud entrante no superan las reglas de validación indicadas? Como se mencionó anteriormente, Laravel redirigirá automáticamente al usuario a su ubicación anterior. Además, todos los errores de validación y la [entrada de la solicitud](/docs/{{version}}/requests#retrieving-old-input) se [almacenarán temporalmente en la sesión](/docs/{{version}}/session#flash-data).

El middleware `Illuminate\View\Middleware\ShareErrorsFromSession`, proporcionado por el grupo de middleware `web`, comparte una variable `$errors` con todas las vistas de su aplicación. Cuando se aplica este middleware, una variable `$errors` estará siempre disponible en sus vistas, lo que le permite suponer cómodamente que la variable `$errors` está siempre definida y puede utilizarse de forma segura. La variable `$errors` será una instancia de `Illuminate\Support\MessageBag`. Para obtener más información sobre el trabajo con este objeto, [consulte su documentación](#working-with-error-messages).

Así, en nuestro ejemplo, el usuario será redirigido al método `create` de nuestro controlador cuando falle la validación, lo que nos permitirá mostrar los mensajes de error en la vista:

```blade
<!-- /resources/views/post/create.blade.php -->

<h1>Create Post</h1>

@if ($errors->any())
    <div class="alert alert-danger">
        <ul>
            @foreach ($errors->all() as $error)
                <li>{{ $error }}</li>
            @endforeach
        </ul>
    </div>
@endif

<!-- Create Post Form -->
```

<a name="quick-customizing-the-error-messages"></a>
#### Personalización de los mensajes de error

Cada regla de validación integrada de Laravel tiene un mensaje de error ubicado en el archivo `lang/en/validation.php` de su aplicación. Si su aplicación no tiene un directorio `lang`, puede indicar a Laravel que lo cree utilizando el comando de Artisan `lang:publish`.

Dentro del archivo `lang/en/validation.php`, encontrará una entrada de traducción para cada regla de validación. Puede cambiar o modificar estos mensajes según las necesidades de su aplicación.

Además, puede copiar este archivo a otro directorio de idioma para traducir los mensajes al idioma de su aplicación. Para obtener más información sobre la localización de Laravel, consulte la [documentación completa de localización](/docs/{{version}}/localization).

> [!NOTE]
> De forma predeterminada, el esqueleto de la aplicación Laravel no incluye el directorio `lang`. Si desea personalizar los archivos de idioma de Laravel, puede publicarlos mediante el comando de Artisan `lang:publish`.

<a name="quick-xhr-requests-and-validation"></a>
#### Solicitudes XHR y validación

En este ejemplo, utilizamos un formulario tradicional para enviar datos a la aplicación. Sin embargo, muchas aplicaciones reciben solicitudes XHR desde un frontend basado en JavaScript. Al utilizar el método `validate` durante una solicitud XHR, Laravel no generará una respuesta de redirección. En su lugar, Laravel genera una [respuesta JSON que contiene todos los errores de validación](#validation-error-response-format). Esta respuesta JSON se enviará con un código de estado HTTP 422.

<a name="the-at-error-directive"></a>
#### La directiva `@error`

Puede utilizar la directiva `@error` de [Blade](/docs/{{version}}/blade) para determinar rápidamente si existen mensajes de error de validación para un atributo determinado. Dentro de una directiva `@error`, puede mostrar la variable `$message` para visualizar el mensaje de error:

```blade
<!-- /resources/views/post/create.blade.php -->

<label for="title">Post Title</label>

<input
    id="title"
    type="text"
    name="title"
    class="@error('title') is-invalid @enderror"
/>

@error('title')
    <div class="alert alert-danger">{{ $message }}</div>
@enderror
```

Si utiliza [bolsas de errores con nombre](#named-error-bags), puede pasar el nombre de la bolsa de errores como segundo argumento a la directiva `@error`:

```blade
<input ... class="@error('title', 'post') is-invalid @enderror">
```

<a name="repopulating-forms"></a>
### Volver a completar los formularios

Cuando Laravel genera una respuesta de redirección debido a un error de validación, el framework almacenará automáticamente [toda la entrada de la solicitud en la sesión](/docs/{{version}}/session#flash-data). Esto se hace para que pueda acceder cómodamente a la entrada durante la siguiente solicitud y volver a completar el formulario que el usuario intentó enviar.

Para recuperar la entrada almacenada temporalmente de la solicitud anterior, invoque el método `old` en una instancia de `Illuminate\Http\Request`. El método `old` extraerá de la [sesión](/docs/{{version}}/session) los datos de entrada que se guardaron temporalmente:

```php
$title = $request->old('title');
```

Laravel también proporciona una función auxiliar global `old`. Si está mostrando la entrada anterior dentro de una [plantilla Blade](/docs/{{version}}/blade), resulta más cómodo utilizar la función auxiliar `old` para volver a completar el formulario. Si no existe entrada anterior para el campo indicado, se devolverá `null`:

```blade
<input type="text" name="title" value="{{ old('title') }}">
```

<a name="a-note-on-optional-fields"></a>
### Nota sobre los campos opcionales

De forma predeterminada, Laravel incluye los middleware `TrimStrings` y `ConvertEmptyStringsToNull` en la pila global de middleware de su aplicación. Debido a esto, a menudo deberá marcar sus campos de solicitud "opcionales" como `nullable` si no desea que el validador considere los valores `null` como no válidos. Por ejemplo:

```php
$request->validate([
    'title' => ['required', 'unique:posts', 'max:255'],
    'body' => ['required'],
    'publish_at' => ['nullable', 'date'],
]);
```

En este ejemplo, estamos especificando que el campo `publish_at` puede ser `null` o una representación de fecha válida. Si no se añade el modificador `nullable` a la definición de la regla, el validador consideraría `null` como una fecha no válida.

<a name="validation-error-response-format"></a>
### Formato de la respuesta de error de validación

Cuando su aplicación lanza una excepción `Illuminate\Validation\ValidationException` y la solicitud HTTP entrante espera una respuesta JSON, Laravel formateará automáticamente los mensajes de error por usted y devolverá una respuesta HTTP `422 Unprocessable Entity`.

A continuación, puede revisar un ejemplo del formato de la respuesta JSON para los errores de validación. Observe que las claves de error anidadas se aplanan al formato de notación de "puntos":

```json
{
    "message": "The team name field must be a string. (and 4 more errors)",
    "errors": {
        "team_name": [
            "The team name field must be a string.",
            "The team name field must be at least 1 characters."
        ],
        "authorization.role": [
            "The selected authorization.role is invalid."
        ],
        "users.0.email": [
            "The users.0.email field is required."
        ],
        "users.2.email": [
            "The users.2.email field must be a valid email address."
        ]
    }
}
```

<a name="form-request-validation"></a>
## Validación mediante solicitudes de formulario

<a name="creating-form-requests"></a>
### Creación de solicitudes de formulario

Para escenarios de validación más complejos, puede que desee crear una "solicitud de formulario". Las solicitudes de formulario son clases de solicitud personalizadas que encapsulan su propia lógica de validación y autorización. Para crear una clase de solicitud de formulario, puede utilizar el comando Artisan `make:request`:

```shell
php artisan make:request StorePostRequest
```

La clase de solicitud de formulario generada se colocará en el directorio `app/Http/Requests`. Si este directorio no existe, se creará cuando ejecute el comando `make:request`. Cada solicitud de formulario generada por Laravel tiene dos métodos: `authorize` y `rules`.

Como probablemente habrá adivinado, el método `authorize` es responsable de determinar si el usuario autenticado actualmente puede realizar la acción representada por la solicitud, mientras que el método `rules` devuelve las reglas de validación que deben aplicarse a los datos de la solicitud:

```php
/**
 * Get the validation rules that apply to the request.
 *
 * @return array<string, \Illuminate\Contracts\Validation\ValidationRule|array<mixed>|string>
 */
public function rules(): array
{
    return [
        'title' => ['required', 'unique:posts', 'max:255'],
        'body' => ['required'],
    ];
}
```

> [!NOTE]
> Puede indicar el tipo de cualquier dependencia que necesite dentro de la firma del método `rules`. Estas se resolverán automáticamente a través del [contenedor de servicios](/docs/{{version}}/container) de Laravel.

Entonces, ¿cómo se evalúan las reglas de validación? Solo tiene que indicar el tipo de la solicitud en el método de su controlador. La solicitud de formulario entrante se valida antes de llamar al método del controlador, lo que significa que no necesita sobrecargar su controlador con ninguna lógica de validación:

```php
/**
 * Almacenar una nueva publicación de blog
 */
public function store(StorePostRequest $request): RedirectResponse
{
    // La solicitud entrante es válida

    // Recuperar los datos de entrada validados
    $validated = $request->validated();

    // Retrieve a portion of the validated input data...
    $validated = $request->safe()->only(['name', 'email']);
    $validated = $request->safe()->except(['name', 'email']);

    // Almacenar la publicación de blog

    return redirect('/posts');
}
```

Si la validación falla, se generará una respuesta de redirección para enviar al usuario de vuelta a su ubicación anterior. Los errores también se almacenarán en la sesión para que estén disponibles para su visualización. Si la solicitud fue una solicitud XHR, se devolverá al usuario una respuesta HTTP con un código de estado 422 que incluirá una [representación JSON de los errores de validación](#validation-error-response-format).

> [!NOTE]
> ¿Necesita añadir validación de solicitudes de formulario en tiempo real a su frontend de Laravel con tecnología Inertia? Consulte [Laravel Precognition](/docs/{{version}}/precognition).

<a name="performing-additional-validation-on-form-requests"></a>
#### Realización de una validación adicional

A veces necesita validar datos adicionales después de completar la validación inicial. Puede lograrlo utilizando el método `after` de la solicitud de formulario.

El método `after` debe devolver un arreglo de invocables o closures que se invocarán después de completar la validación. Los invocables indicados recibirán una instancia de `Illuminate\Validation\Validator`, lo que le permite generar mensajes de error adicionales si es necesario:

```php
use Illuminate\Validation\Validator;

/**
 * Get the "after" validation callables for the request.
 */
public function after(): array
{
    return [
        function (Validator $validator) {
            if ($this->somethingElseIsInvalid()) {
                $validator->errors()->add(
                    'field',
                    'Something is wrong with this field!'
                );
            }
        }
    ];
}
```

Como se indicó, el arreglo devuelto por el método `after` también puede contener clases invocables. El método `__invoke` de estas clases recibirá una instancia de `Illuminate\Validation\Validator`:

```php
use App\Validation\ValidateShippingTime;
use App\Validation\ValidateUserStatus;
use Illuminate\Validation\Validator;

/**
 * Obtener los invocables de validación "after" para la solicitud
 */
public function after(): array
{
    return [
        new ValidateUserStatus,
        new ValidateShippingTime,
        function (Validator $validator) {
            //
        }
    ];
}
```

<a name="request-stopping-on-first-validation-rule-failure"></a>
#### Detener la validación tras el primer fallo

Al añadir el atributo `StopOnFirstFailure` a su clase de solicitud, puede indicar al validador que debe detener la validación de todos los atributos una vez que se produzca un único fallo de validación:

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\Attributes\StopOnFirstFailure;
use Illuminate\Foundation\Http\FormRequest;

#[StopOnFirstFailure]
class StorePostRequest extends FormRequest
{
    // ...
}
```

<a name="request-failing-on-unknown-fields"></a>
#### Rechazo de campos desconocidos

Al añadir el atributo `FailOnUnknownFields` a su clase de solicitud, puede indicar a Laravel que rechace cualquier campo entrante que no esté definido por las reglas de validación de su solicitud:

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\Attributes\FailOnUnknownFields;
use Illuminate\Foundation\Http\FormRequest;

#[FailOnUnknownFields]
class StorePostRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'title' => ['required', 'string'],
            'body' => ['required', 'string'],
        ];
    }
}
```

También puede activar este comportamiento globalmente para todas las solicitudes de formulario desde su `AppServiceProvider`:

```php
use Illuminate\Foundation\Http\FormRequest;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    FormRequest::failOnUnknownFields();
}
```

Si es necesario, puede desactivar este comportamiento para una solicitud específica pasando `false` al atributo:

```php
#[FailOnUnknownFields(false)]
class PublicWebhookRequest extends FormRequest
{
    // ...
}
```

Rechazar los campos desconocidos puede ofrecer protección adicional contra problemas similares a los de la asignación masiva al evitar que claves de entrada inesperadas penetren más profundamente en su aplicación. Sin embargo, aún debe configurar las propiedades `$fillable` / `$guarded` de su modelo y persistir solo la entrada validada y confiable.

<a name="customizing-the-redirect-location"></a>
#### Personalización de la ubicación de redirección

Cuando falla la validación de una solicitud de formulario, se generará una respuesta de redirección para enviar al usuario de vuelta a su ubicación anterior. Sin embargo, puede personalizar este comportamiento. Para ello, puede utilizar el atributo `RedirectTo` en su solicitud de formulario:

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\Attributes\RedirectTo;
use Illuminate\Foundation\Http\FormRequest;

#[RedirectTo('/dashboard')]
class StorePostRequest extends FormRequest
{
    // ...
}
```

O bien, si desea redirigir a los usuarios a una ruta con nombre, puede utilizar en su lugar el atributo `RedirectToRoute`:

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\Attributes\RedirectToRoute;
use Illuminate\Foundation\Http\FormRequest;

#[RedirectToRoute('dashboard')]
class StorePostRequest extends FormRequest
{
    // ...
}
```

<a name="customizing-the-error-bag"></a>
#### Personalización de la bolsa de errores

Cuando falla la validación de una solicitud de formulario, los errores se almacenan en la bolsa de errores `default`. Si necesita almacenar los errores en una [bolsa de errores con nombre](#named-error-bags) diferente, puede utilizar el atributo `ErrorBag` en su solicitud de formulario:

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\Attributes\ErrorBag;
use Illuminate\Foundation\Http\FormRequest;

#[ErrorBag('login')]
class LoginRequest extends FormRequest
{
    // ...
}
```

<a name="authorizing-form-requests"></a>
### Autorización de solicitudes de formulario

La clase de solicitud de formulario también contiene un método `authorize`. Dentro de este método, puede determinar si el usuario autenticado tiene realmente la autoridad para actualizar un recurso determinado. Por ejemplo, puede determinar si un usuario es realmente el propietario de un comentario de blog que intenta actualizar. Lo más probable es que interactúe con sus [gates y políticas de autorización](/docs/{{version}}/authorization) dentro de este método:

```php
use App\Models\Comment;

/**
 * Determine if the user is authorized to make this request.
 */
public function authorize(): bool
{
    $comment = Comment::find($this->route('comment'));

    return $comment && $this->user()->can('update', $comment);
}
```

Puesto que todas las solicitudes de formulario extienden la clase base de solicitud de Laravel, podemos utilizar el método `user` para acceder al usuario autenticado actualmente. Asimismo, observe la llamada al método `route` en el ejemplo anterior. Este método le da acceso a los parámetros de URI definidos en la ruta llamada, como el parámetro `{comment}` en el ejemplo siguiente:

```php
Route::post('/comment/{comment}');
```

Por lo tanto, si su aplicación aprovecha el [enlace de modelos por ruta](/docs/{{version}}/routing#route-model-binding), su código puede hacerse aún más conciso accediendo al modelo resuelto como una propiedad de la solicitud:

```php
return $this->user()->can('update', $this->comment);
```

Si el método `authorize` devuelve `false`, se devolverá automáticamente una respuesta HTTP con un código de estado 403 y su método de controlador no se ejecutará.

Si planea gestionar la lógica de autorización de la solicitud en otra parte de su aplicación, puede eliminar por completo el método `authorize`, o simplemente devolver `true`:

```php
/**
 * Determine if the user is authorized to make this request.
 */
public function authorize(): bool
{
    return true;
}
```

> [!NOTE]
> Puede indicar el tipo de cualquier dependencia que necesite dentro de la firma del método `authorize`. Estas se resolverán automáticamente a través del [contenedor de servicios](/docs/{{version}}/container) de Laravel.

<a name="customizing-the-error-messages"></a>
### Personalización de los mensajes de error

Puede personalizar los mensajes de error que utiliza la solicitud de formulario sobrescribiendo el método `messages`. Este método debe devolver un arreglo de pares atributo/regla y sus mensajes de error correspondientes:

```php
/**
 * Get the error messages for the defined validation rules.
 *
 * @return array<string, string>
 */
public function messages(): array
{
    return [
        'title.required' => 'A title is required',
        'body.required' => 'A message is required',
    ];
}
```

<a name="customizing-the-validation-attributes"></a>
#### Personalización de los atributos de validación

Muchos mensajes de error de las reglas de validación integradas de Laravel contienen un marcador de posición `:attribute`. Si desea que el marcador de posición `:attribute` de su mensaje de validación se reemplace por un nombre de atributo personalizado, puede especificar los nombres personalizados sobrescribiendo el método `attributes`. Este método debe devolver un arreglo de pares atributo / nombre:

```php
/**
 * Get custom attributes for validator errors.
 *
 * @return array<string, string>
 */
public function attributes(): array
{
    return [
        'email' => 'email address',
    ];
}
```

<a name="preparing-input-for-validation"></a>
### Preparación de la entrada para la validación

Si necesita preparar o sanear cualquier dato de la solicitud antes de aplicar sus reglas de validación, puede utilizar el método `prepareForValidation`:

```php
use Illuminate\Support\Str;

/**
 * Prepare the data for validation.
 */
protected function prepareForValidation(): void
{
    $this->merge([
        'slug' => Str::slug($this->slug),
    ]);
}
```

Asimismo, si necesita normalizar cualquier dato de la solicitud después de completar la validación, puede utilizar el método `passedValidation`:

```php
/**
 * Handle a passed validation attempt.
 */
protected function passedValidation(): void
{
    $this->replace(['name' => 'Taylor']);
}
```

<a name="manually-creating-validators"></a>
## Creación manual de validadores

Si no desea utilizar el método `validate` de la solicitud, puede crear manualmente una instancia de validador utilizando la [fachada](/docs/{{version}}/facades) `Validator`. El método `make` de la fachada genera una nueva instancia de validador:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Validator;

class PostController extends Controller
{
    /**
     * Almacenar una nueva publicación de blog
     */
    public function store(Request $request): RedirectResponse
    {
        $validator = Validator::make($request->all(), [
            'title' => ['required', 'unique:posts', 'max:255'],
            'body' => ['required'],
        ]);

        if ($validator->fails()) {
            return redirect('/post/create')
                ->withErrors($validator)
                ->withInput();
        }

        // Retrieve the validated input...
        $validated = $validator->validated();

        // Retrieve a portion of the validated input...
        $validated = $validator->safe()->only(['name', 'email']);
        $validated = $validator->safe()->except(['name', 'email']);

        // Almacenar la publicación de blog

        return redirect('/posts');
    }
}
```

El primer argumento que se pasa al método `make` corresponde a los datos que se están validando. El segundo argumento es un arreglo de las reglas de validación que deben aplicarse a los datos.

Después de determinar si falló la validación de la solicitud, puede utilizar el método `withErrors` para almacenar los mensajes de error en la sesión. Al utilizar este método, la variable `$errors` se compartirá automáticamente con sus vistas tras la redirección, lo que le permite mostrarlos fácilmente al usuario. El método `withErrors` acepta un validador, un `MessageBag` o un `arreglo` de PHP.

#### Detener la validación tras el primer fallo

El método `stopOnFirstFailure` informará al validador de que debe detener la validación de todos los atributos una vez que se produzca un único fallo de validación:

```php
if ($validator->stopOnFirstFailure()->fails()) {
    // ...
}
```

<a name="automatic-redirection"></a>
### Redirección automática

Si desea crear manualmente una instancia de validador pero aun así aprovechar la redirección automática que ofrece el método `validate` de la solicitud HTTP, puede llamar al método `validate` en una instancia de validador existente. Si la validación falla, el usuario será redirigido automáticamente o, en el caso de una solicitud XHR, se [devolverá una respuesta JSON](#validation-error-response-format):

```php
Validator::make($request->all(), [
    'title' => ['required', 'unique:posts', 'max:255'],
    'body' => ['required'],
])->validate();
```

Puede utilizar el método `validateWithBag` para almacenar los mensajes de error en una [bolsa de errores con nombre](#named-error-bags) si falla la validación:

```php
Validator::make($request->all(), [
    'title' => ['required', 'unique:posts', 'max:255'],
    'body' => ['required'],
])->validateWithBag('post');
```

<a name="named-error-bags"></a>
### Bolsas de errores con nombre

Si tiene varios formularios en una sola página, puede que desee nombrar el `MessageBag` que contiene los errores de validación, lo que le permite recuperar los mensajes de error de un formulario específico. Para lograrlo, pase un nombre como segundo argumento a `withErrors`:

```php
return redirect('/register')->withErrors($validator, 'login');
```

A continuación, puede acceder a la instancia `MessageBag` con nombre desde la variable `$errors`:

```blade
{{ $errors->login->first('email') }}
```

<a name="manual-customizing-the-error-messages"></a>
### Personalización de los mensajes de error

Si es necesario, puede proporcionar mensajes de error personalizados que una instancia de validador deba utilizar en lugar de los mensajes de error predeterminados proporcionados por Laravel. Hay varias formas de especificar mensajes personalizados. En primer lugar, puede pasar los mensajes personalizados como tercer argumento al método `Validator::make`:

```php
$validator = Validator::make($input, $rules, $messages = [
    'required' => 'The :attribute field is required.',
]);
```

En este ejemplo, el marcador de posición `:attribute` será reemplazado por el nombre real del campo que se está validando. También puede utilizar otros marcadores de posición en los mensajes de validación. Por ejemplo:

```php
$messages = [
    'same' => 'The :attribute and :other must match.',
    'size' => 'The :attribute must be exactly :size.',
    'between' => 'The :attribute value :input is not between :min - :max.',
    'in' => 'The :attribute must be one of the following types: :values',
];
```

<a name="specifying-a-custom-message-for-a-given-attribute"></a>
#### Especificación de un mensaje personalizado para un atributo determinado

A veces puede que desee especificar un mensaje de error personalizado solo para un atributo específico. Puede hacerlo utilizando la notación de "puntos". Especifique primero el nombre del atributo, seguido de la regla:

```php
$messages = [
    'email.required' => 'We need to know your email address!',
];
```

<a name="specifying-custom-attribute-values"></a>
#### Especificación de valores de atributos personalizados

Muchos mensajes de error integrados de Laravel incluyen un marcador de posición `:attribute` que se reemplaza por el nombre del campo o atributo que se está validando. Para personalizar los valores utilizados para reemplazar estos marcadores de posición en campos específicos, puede pasar un arreglo de atributos personalizados como cuarto argumento al método `Validator::make`:

```php
$validator = Validator::make($input, $rules, $messages, [
    'email' => 'email address',
]);
```

<a name="performing-additional-validation"></a>
### Realización de una validación adicional

A veces necesita validar datos adicionales después de completar la validación inicial. Puede lograrlo utilizando el método `after` del validador. El método `after` acepta una closure o un arreglo de invocables que se invocarán después de completar la validación. Los invocables indicados recibirán una instancia de `Illuminate\Validation\Validator`, lo que le permite generar mensajes de error adicionales si es necesario:

```php
use Illuminate\Support\Facades\Validator;

$validator = Validator::make(/* ... */);

$validator->after(function ($validator) {
    if ($this->somethingElseIsInvalid()) {
        $validator->errors()->add(
            'field', 'Something is wrong with this field!'
        );
    }
});

if ($validator->fails()) {
    // ...
}
```

Como se indicó, el método `after` también acepta un arreglo de invocables, lo que resulta especialmente cómodo si su lógica "posterior a la validación" está encapsulada en clases invocables, que recibirán una instancia de `Illuminate\Validation\Validator` a través de su método `__invoke`:

```php
use App\Validation\ValidateShippingTime;
use App\Validation\ValidateUserStatus;

$validator->after([
    new ValidateUserStatus,
    new ValidateShippingTime,
    function ($validator) {
        // ...
    },
]);
```

<a name="working-with-validated-input"></a>
## Trabajar con la entrada validada

Después de validar los datos de la solicitud entrante utilizando una solicitud de formulario o una instancia de validador creada manualmente, puede que desee recuperar los datos de la solicitud entrante que realmente se sometieron a validación. Esto puede lograrse de varias maneras. En primer lugar, puede llamar al método `validated` en una solicitud de formulario o instancia de validador. Este método devuelve un arreglo de los datos que fueron validados:

```php
$validated = $request->validated();

$validated = $validator->validated();
```

Como alternativa, puede llamar al método `safe` en una solicitud de formulario o instancia de validador. Este método devuelve una instancia de `Illuminate\Support\ValidatedInput`. Este objeto expone los métodos `only`, `except` y `all` para recuperar un subconjunto de los datos validados o el arreglo completo de datos validados:

```php
$validated = $request->safe()->only(['name', 'email']);

$validated = $request->safe()->except(['name', 'email']);

$validated = $request->safe()->all();
```

Además, la instancia de `Illuminate\Support\ValidatedInput` se puede recorrer y se puede acceder a ella como a un arreglo:

```php
// Validated data may be iterated...
foreach ($request->safe() as $key => $value) {
    // ...
}

// Validated data may be accessed as an array...
$validated = $request->safe();

$email = $validated['email'];
```

Si desea añadir campos adicionales a los datos validados, puede llamar al método `merge`:

```php
$validated = $request->safe()->merge(['name' => 'Taylor Otwell']);
```

Si desea recuperar los datos validados como una instancia de [colección](/docs/{{version}}/collections), puede llamar al método `collect`:

```php
$collection = $request->safe()->collect();
```

<a name="working-with-error-messages"></a>
## Trabajar con los mensajes de error

Después de llamar al método `errors` en una instancia de `Validator`, recibirá una instancia de `Illuminate\Support\MessageBag`, que tiene una variedad de métodos útiles para trabajar con mensajes de error. La variable `$errors` que se pone automáticamente a disposición de todas las vistas también es una instancia de la clase `MessageBag`.

<a name="retrieving-the-first-error-message-for-a-field"></a>
#### Recuperación del primer mensaje de error de un campo

Para recuperar el primer mensaje de error de un campo determinado, utilice el método `first`:

```php
$errors = $validator->errors();

echo $errors->first('email');
```

<a name="retrieving-all-error-messages-for-a-field"></a>
#### Recuperación de todos los mensajes de error de un campo

Si necesita recuperar un arreglo con todos los mensajes de un campo determinado, utilice el método `get`:

```php
foreach ($errors->get('email') as $message) {
    // ...
}
```

Si está validando un campo de formulario de tipo arreglo, puede recuperar todos los mensajes de cada uno de los elementos del arreglo utilizando el carácter `*`:

```php
foreach ($errors->get('attachments.*') as $message) {
    // ...
}
```

<a name="retrieving-all-error-messages-for-all-fields"></a>
#### Recuperación de todos los mensajes de error de todos los campos

Para recuperar un arreglo con todos los mensajes de todos los campos, utilice el método `all`:

```php
foreach ($errors->all() as $message) {
    // ...
}
```

<a name="determining-if-messages-exist-for-a-field"></a>
#### Determinación de si existen mensajes para un campo

El método `has` puede utilizarse para determinar si existen mensajes de error para un campo determinado:

```php
if ($errors->has('email')) {
    // ...
}
```

<a name="specifying-custom-messages-in-language-files"></a>
### Especificación de mensajes personalizados en archivos de idioma

Cada regla de validación integrada de Laravel tiene un mensaje de error ubicado en el archivo `lang/en/validation.php` de su aplicación. Si su aplicación no tiene un directorio `lang`, puede indicar a Laravel que lo cree utilizando el comando de Artisan `lang:publish`.

Dentro del archivo `lang/en/validation.php`, encontrará una entrada de traducción para cada regla de validación. Puede cambiar o modificar estos mensajes según las necesidades de su aplicación.

Además, puede copiar este archivo a otro directorio de idioma para traducir los mensajes al idioma de su aplicación. Para obtener más información sobre la localización de Laravel, consulte la [documentación completa de localización](/docs/{{version}}/localization).

> [!NOTE]
> De forma predeterminada, el esqueleto de la aplicación Laravel no incluye el directorio `lang`. Si desea personalizar los archivos de idioma de Laravel, puede publicarlos mediante el comando de Artisan `lang:publish`.

<a name="custom-messages-for-specific-attributes"></a>
#### Mensajes personalizados para atributos específicos

Puede personalizar los mensajes de error utilizados para combinaciones especificadas de atributo y regla dentro de los archivos de idioma de validación de su aplicación. Para ello, añada sus personalizaciones de mensajes al arreglo `custom` del archivo de idioma `lang/xx/validation.php` de su aplicación:

```php
'custom' => [
    'email' => [
        'required' => 'We need to know your email address!',
        'max' => 'Your email address is too long!'
    ],
],
```

<a name="specifying-attribute-in-language-files"></a>
### Especificación de atributos en archivos de idioma

Muchos mensajes de error integrados de Laravel incluyen un marcador de posición `:attribute` que se reemplaza por el nombre del campo o atributo que se está validando. Si desea que la parte `:attribute` de su mensaje de validación se reemplace por un valor personalizado, puede especificar el nombre de atributo personalizado en el arreglo `attributes` de su archivo de idioma `lang/xx/validation.php`:

```php
'attributes' => [
    'email' => 'email address',
],
```

> [!NOTE]
> De forma predeterminada, el esqueleto de la aplicación Laravel no incluye el directorio `lang`. Si desea personalizar los archivos de idioma de Laravel, puede publicarlos mediante el comando de Artisan `lang:publish`.

<a name="specifying-values-in-language-files"></a>
### Especificación de valores en archivos de idioma

Algunos mensajes de error de las reglas de validación integradas de Laravel contienen un marcador de posición `:value` que se reemplaza por el valor actual del atributo de la solicitud. Sin embargo, ocasionalmente puede necesitar que la parte `:value` de su mensaje de validación se reemplace por una representación personalizada del valor. Por ejemplo, considere la siguiente regla que especifica que se requiere un número de tarjeta de crédito si `payment_type` tiene un valor de `cc`:

```php
Validator::make($request->all(), [
    'credit_card_number' => ['required_if:payment_type,cc']
]);
```

Si esta regla de validación falla, producirá el siguiente mensaje de error:

```text
The credit card number field is required when payment type is cc.
```

En lugar de mostrar `cc` como valor del tipo de pago, puede especificar una representación de valor más amigable para el usuario en su archivo de idioma `lang/xx/validation.php` definiendo un arreglo `values`:

```php
'values' => [
    'payment_type' => [
        'cc' => 'credit card'
    ],
],
```

> [!NOTE]
> De forma predeterminada, el esqueleto de la aplicación Laravel no incluye el directorio `lang`. Si desea personalizar los archivos de idioma de Laravel, puede publicarlos mediante el comando de Artisan `lang:publish`.

Después de definir este valor, la regla de validación producirá el siguiente mensaje de error:

```text
The credit card number field is required when payment type is credit card.
```

<a name="available-validation-rules"></a>
## Reglas de validación disponibles

A continuación se muestra una lista de todas las reglas de validación disponibles y su función:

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

#### Booleanos

<div class="collection-method-list" markdown="1">

[Aceptado](#rule-accepted)
[Aceptado si](#rule-accepted-if)
[Booleano](#rule-boolean)
[Rechazado](#rule-declined)
[Rechazado si](#rule-declined-if)

</div>

#### Cadenas

<div class="collection-method-list" markdown="1">

[URL activa](#rule-active-url)
[Alfa](#rule-alpha)
[Alfa con guion](#rule-alpha-dash)
[Alfanumérico](#rule-alpha-num)
[Ascii](#rule-ascii)
[Confirmado](#rule-confirmed)
[Contraseña actual](#rule-current-password)
[Diferente](#rule-different)
[No empieza con](#rule-doesnt-start-with)
[No termina con](#rule-doesnt-end-with)
[Correo electrónico](#rule-email)
[Termina con](#rule-ends-with)
[Enum](#rule-enum)
[Color hexadecimal](#rule-hex-color)
[En](#rule-in)
[Dirección IP](#rule-ip)
[JSON](#rule-json)
[Minúsculas](#rule-lowercase)
[Dirección MAC](#rule-mac)
[Max](#rule-max)
[Min](#rule-min)
[No en](#rule-not-in)
[Expresión regular](#rule-regex)
[No coincide con la expresión regular](#rule-not-regex)
[Igual](#rule-same)
[Tamaño](#rule-size)
[Empieza con](#rule-starts-with)
[Cadena](#rule-string)
[Mayúsculas](#rule-uppercase)
[URL](#rule-url)
[ULID](#rule-ulid)
[UUID](#rule-uuid)

</div>

#### Números

<div class="collection-method-list" markdown="1">

[Entre](#rule-between)
[Decimal](#rule-decimal)
[Diferente](#rule-different)
[Dígitos](#rule-digits)
[Dígitos entre](#rule-digits-between)
[Mayor que](#rule-gt)
[Mayor o igual que](#rule-gte)
[Entero](#rule-integer)
[Menor que](#rule-lt)
[Menor o igual que](#rule-lte)
[Max](#rule-max)
[Dígitos máximos](#rule-max-digits)
[Min](#rule-min)
[Dígitos mínimos](#rule-min-digits)
[Múltiplo de](#rule-multiple-of)
[Numérico](#rule-numeric)
[Igual](#rule-same)
[Tamaño](#rule-size)

</div>

#### Arreglos

<div class="collection-method-list" markdown="1">

[Arreglo](#rule-array)
[Claves de arreglo](#rule-array-keys)
[Entre](#rule-between)
[Contiene](#rule-contains)
[No contiene](#rule-doesnt-contain)
[Distinto](#rule-distinct)
[En arreglo](#rule-in-array)
[En claves de arreglo](#rule-in-array-keys)
[Lista](#rule-list)
[Max](#rule-max)
[Min](#rule-min)
[Tamaño](#rule-size)

</div>

#### Fechas

<div class="collection-method-list" markdown="1">

[Después de](#rule-after)
[Después de o igual a](#rule-after-or-equal)
[Antes de](#rule-before)
[Antes de o igual a](#rule-before-or-equal)
[Fecha](#rule-date)
[Fecha igual a](#rule-date-equals)
[Formato de fecha](#rule-date-format)
[Diferente](#rule-different)
[Zona horaria](#rule-timezone)

</div>

#### Archivos

<div class="collection-method-list" markdown="1">

[Entre](#rule-between)
[Dimensiones](#rule-dimensions)
[Codificación](#rule-encoding)
[Extensiones](#rule-extensions)
[Archivo](#rule-file)
[Imagen](#rule-image)
[Max](#rule-max)
[Min](#rule-min)
[Tipos MIME](#rule-mimetypes)
[Tipo MIME por extensión de archivo](#rule-mimes)
[Tamaño](#rule-size)

</div>

#### Base de datos

<div class="collection-method-list" markdown="1">

[Existe](#rule-exists)
[Único](#rule-unique)

</div>

#### Utilidades

<div class="collection-method-list" markdown="1">

[Alguno de](#rule-anyof)
[Bail](#rule-bail)
[Excluir](#rule-exclude)
[Excluir si](#rule-exclude-if)
[Excluir a menos que](#rule-exclude-unless)
[Excluir con](#rule-exclude-with)
[Excluir sin](#rule-exclude-without)
[Completo](#rule-filled)
[Ausencia](#rule-missing)
[Ausencia si](#rule-missing-if)
[Ausencia a menos que](#rule-missing-unless)
[Ausencia con](#rule-missing-with)
[Ausencia con todos](#rule-missing-with-all)
[Nulo permitido](#rule-nullable)
[Presente](#rule-present)
[Presente si](#rule-present-if)
[Presente a menos que](#rule-present-unless)
[Presente con](#rule-present-with)
[Presente con todos](#rule-present-with-all)
[Prohibido](#rule-prohibited)
[Prohibido si](#rule-prohibited-if)
[Prohibido si aceptado](#rule-prohibited-if-accepted)
[Prohibido si rechazado](#rule-prohibited-if-declined)
[Prohibido a menos que](#rule-prohibited-unless)
[Prohíbe](#rule-prohibits)
[Obligatorio](#rule-required)
[Obligatorio si](#rule-required-if)
[Obligatorio si aceptado](#rule-required-if-accepted)
[Obligatorio si rechazado](#rule-required-if-declined)
[Obligatorio a menos que](#rule-required-unless)
[Obligatorio con](#rule-required-with)
[Obligatorio con todos](#rule-required-with-all)
[Obligatorio sin](#rule-required-without)
[Obligatorio sin todos](#rule-required-without-all)
[Claves de arreglo obligatorias](#rule-required-array-keys)
[A veces](#validating-when-present)

</div>

<a name="rule-builders"></a>
### Constructores de reglas

Además de las cadenas, muchas reglas de validación pueden definirse utilizando métodos de la clase `Illuminate\Validation\Rule`. Estos métodos ofrecen autocompletado en el IDE y pueden combinarse con reglas de cadena:

```php
use Illuminate\Validation\Rule;

'name' => [Rule::required(), Rule::string()->max(255)],
'terms' => [Rule::accepted()],
'enabled' => [Rule::boolean()],
'website' => [Rule::nullable(), Rule::activeUrl()],
```

Los nombres de método usan camel case, como `Rule::hexColor()`, `Rule::macAddress()` y `Rule::requiredArrayKeys(['name', 'email'])`. Las reglas que dependen de otros campos aceptan los nombres de campo o los valores de comparación como argumentos:

```php
'terms' => [Rule::acceptedIf('account_type', ['personal', 'business'])],
'nickname' => [Rule::excludeWith('name')],
'email' => [Rule::requiredWithout(['phone', 'mobile'])],
'settings' => [Rule::presentIf('account_type', 'business')],
```

Los métodos `acceptedIf`, `declinedIf`, `missingIf`, `missingUnless`, `presentIf` y `presentUnless` aceptan un valor de comparación o un arreglo de valores de comparación. Métodos como `requiredWith`, `requiredWithAll`, `requiredWithout`, `requiredWithoutAll`, `missingWith`, `missingWithAll`, `presentWith`, `presentWithAll` y `prohibits` aceptan un arreglo de nombres de campo o varios argumentos de nombre de campo.

Las expresiones regulares también pueden definirse utilizando los métodos `regex` y `notRegex`:

```php
'username' => [Rule::required(), Rule::regex('/^[a-z]+$/i')],
'code' => [Rule::notRegex('/^test-/i')],
```

<a name="rule-accepted"></a>
#### accepted

El campo que se está validando debe ser `"yes"`, `"on"`, `1`, `"1"`, `true` o `"true"`. Esto resulta útil para validar la aceptación de los "Términos de servicio" o campos similares.

<a name="rule-accepted-if"></a>
#### accepted_if:anotherfield,value,...

El campo que se está validando debe ser `"yes"`, `"on"`, `1`, `"1"`, `true` o `"true"` si otro campo que se está validando es igual a un valor especificado. Esto resulta útil para validar la aceptación de los "Términos de servicio" o campos similares.

<a name="rule-active-url"></a>
#### active_url

El campo que se está validando debe tener un registro A o AAAA válido según la función de PHP `dns_get_record`. El nombre de host de la URL proporcionada se extrae utilizando la función de PHP `parse_url` antes de pasarlo a `dns_get_record`.

Al probar reglas de validación que realizan búsquedas DNS, como `active_url` y `email:dns`, puede utilizar el método `Validator::fakeDnsLookups`. Este método simula las búsquedas DNS y conserva el resto del comportamiento de validación de las reglas:

```php
use Illuminate\Support\Facades\Validator;

Validator::fakeDnsLookups();
```

<a name="rule-after"></a>
#### after:_date_

El campo que se está validando debe ser un valor posterior a una fecha determinada. Las fechas se pasarán a la función de PHP `strtotime` para convertirlas en una instancia válida de `DateTime`:

```php
'start_date' => ['required', 'date', 'after:tomorrow']
```

En lugar de pasar una cadena de fecha que `strtotime` evaluará, puede especificar otro campo con el que comparar la fecha:

```php
'finish_date' => ['required', 'date', 'after:start_date']
```

Para mayor comodidad, las reglas basadas en fechas pueden construirse utilizando el constructor fluido de la regla `date`:

```php
use Illuminate\Validation\Rule;

'start_date' => [
    'required',
    Rule::date()->after(today()->addDays(7)),
],
```

Los métodos `afterToday` y `todayOrAfter` permiten expresar de forma concisa que la fecha debe ser posterior al día de hoy o igual o posterior a este, respectivamente:

```php
'start_date' => [
    'required',
    Rule::date()->afterToday(),
],
```

<a name="rule-after-or-equal"></a>
#### after\_or\_equal:_date_

El campo que se está validando debe ser un valor posterior o igual a la fecha indicada. Para obtener más información, consulte la regla [after](#rule-after).

Para mayor comodidad, las reglas basadas en fechas pueden construirse utilizando el constructor fluido de la regla `date`:

```php
use Illuminate\Validation\Rule;

'start_date' => [
    'required',
    Rule::date()->afterOrEqual(today()->addDays(7)),
],
```

<a name="rule-anyof"></a>
#### anyOf

La regla de validación `Rule::anyOf` le permite especificar que el campo que se está validando debe satisfacer cualquiera de los conjuntos de reglas de validación indicados. Por ejemplo, la siguiente regla validará que el campo `username` sea una dirección de correo electrónico o una cadena alfanumérica (incluidos guiones) de al menos 6 caracteres:

```php
use Illuminate\Validation\Rule;

'username' => [
    'required',
    Rule::anyOf([
        ['string', 'email'],
        ['string', 'alpha_dash', 'min:6'],
    ]),
],
```

<a name="rule-alpha"></a>
#### alpha

El campo que se está validando debe consistir enteramente en caracteres alfabéticos Unicode contenidos en [\p{L}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AL%3A%5D&g=&i=) y [\p{M}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AM%3A%5D&g=&i=).

Para restringir esta regla de validación a caracteres del rango ASCII (`a-z` y `A-Z`), puede proporcionar la opción `ascii` a la regla de validación:

```php
'username' => ['alpha:ascii'],
```

<a name="rule-alpha-dash"></a>
#### alpha_dash

El campo que se está validando debe consistir enteramente en caracteres alfanuméricos Unicode contenidos en [\p{L}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AL%3A%5D&g=&i=), [\p{M}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AM%3A%5D&g=&i=), [\p{N}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AN%3A%5D&g=&i=), así como guiones ASCII (`-`) y guiones bajos ASCII (`_`).

Para restringir esta regla de validación a caracteres del rango ASCII (`a-z`, `A-Z` y `0-9`), puede proporcionar la opción `ascii` a la regla de validación:

```php
'username' => ['alpha_dash:ascii'],
```

<a name="rule-alpha-num"></a>
#### alpha_num

El campo que se está validando debe consistir enteramente en caracteres alfanuméricos Unicode contenidos en [\p{L}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AL%3A%5D&g=&i=), [\p{M}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AM%3A%5D&g=&i=) y [\p{N}](https://util.unicode.org/UnicodeJsps/list-unicodeset.jsp?a=%5B%3AN%3A%5D&g=&i=).

Para restringir esta regla de validación a caracteres del rango ASCII (`a-z`, `A-Z` y `0-9`), puede proporcionar la opción `ascii` a la regla de validación:

```php
'username' => ['alpha_num:ascii'],
```

<a name="rule-array"></a>
#### array

El campo que se está validando debe ser un `array` de PHP.

Cuando se proporcionan valores adicionales a la regla `array`, cada clave del arreglo de entrada debe estar presente dentro de la lista de valores proporcionada a la regla. En el siguiente ejemplo, la clave `admin` del arreglo de entrada no es válida porque no está contenida en la lista de valores proporcionada a la regla `array`:

```php
use Illuminate\Support\Facades\Validator;

$input = [
    'user' => [
        'name' => 'Taylor Otwell',
        'username' => 'taylorotwell',
        'admin' => true,
    ],
];

Validator::make($input, [
    'user' => ['array:name,username'],
]);
```

En general, siempre debe especificar qué claves están permitidas en el arreglo.

<a name="rule-array-keys"></a>
#### array_keys:_foo_,_bar_,...

El campo que se está validando debe ser un `array` de PHP cuyas claves estén todas incluidas en la lista indicada. Debe proporcionarse al menos una clave:

```php
'user' => ['array_keys:name,username'],
```

Para mayor comodidad, puede utilizar el método `Rule::arrayKeys`:

```php
'user' => [Rule::arrayKeys('name', 'username')],
```

<a name="rule-ascii"></a>
#### ascii

El campo que se está validando debe consistir enteramente en caracteres ASCII de 7 bits.

<a name="rule-bail"></a>
#### bail

Detener la ejecución de las reglas de validación para el campo tras el primer fallo de validación.

Si bien la regla `bail` solo detendrá la validación de un campo específico cuando encuentre un fallo de validación, el método `stopOnFirstFailure` informará al validador de que debe detener la validación de todos los atributos una vez que se produzca un único fallo de validación:

```php
if ($validator->stopOnFirstFailure()->fails()) {
    // ...
}
```

<a name="rule-before"></a>
#### before:_date_

El campo que se está validando debe ser un valor anterior a la fecha indicada. Las fechas se pasarán a la función de PHP `strtotime` para convertirlas en una instancia válida de `DateTime`. Además, como en la regla [after](#rule-after), el nombre de otro campo que se está validando puede proporcionarse como valor de `date`.

Para mayor comodidad, las reglas basadas en fechas también pueden construirse utilizando el constructor fluido de la regla `date`:

```php
use Illuminate\Validation\Rule;

'start_date' => [
    'required',
    Rule::date()->before(today()->subDays(7)),
],
```

Los métodos `beforeToday` y `todayOrBefore` permiten expresar de forma concisa que la fecha debe ser anterior al día de hoy o igual o anterior a este, respectivamente:

```php
'start_date' => [
    'required',
    Rule::date()->beforeToday(),
],
```

<a name="rule-before-or-equal"></a>
#### before\_or\_equal:_date_

El campo que se está validando debe ser un valor anterior o igual a la fecha indicada. Las fechas se pasarán a la función de PHP `strtotime` para convertirlas en una instancia válida de `DateTime`. Además, como en la regla [after](#rule-after), el nombre de otro campo que se está validando puede proporcionarse como valor de `date`.

Para mayor comodidad, las reglas basadas en fechas también pueden construirse utilizando el constructor fluido de la regla `date`:

```php
use Illuminate\Validation\Rule;

'start_date' => [
    'required',
    Rule::date()->beforeOrEqual(today()->subDays(7)),
],
```

<a name="rule-between"></a>
#### between:_min_,_max_

El campo que se está validando debe tener un tamaño entre el _min_ y el _max_ indicados (incluidos). Las cadenas, los valores numéricos, los arreglos y los archivos se evalúan del mismo modo que en la regla [size](#rule-size).

<a name="rule-boolean"></a>
#### boolean

El campo que se está validando debe poder convertirse a un booleano. Los valores de entrada aceptados son `true`, `false`, `1`, `0`, `"1"` y `"0"`.

Puede utilizar el parámetro `strict` para considerar el campo válido solo si su valor es `true` o `false`:

```php
'foo' => ['boolean:strict']
```

Como alternativa, puede utilizar el método `Rule::boolean`, pasando `true` para activar la validación estricta:

```php
'foo' => [Rule::boolean(true)],
```

<a name="rule-confirmed"></a>
#### confirmed

El campo que se está validando debe tener un campo coincidente `{field}_confirmation`. Por ejemplo, si el campo que se está validando es `password`, debe estar presente en la entrada un campo coincidente `password_confirmation`.

También puede pasar un nombre de campo de confirmación personalizado. Por ejemplo, `confirmed:repeat_username` esperará que el campo `repeat_username` coincida con el campo que se está validando.

También puede utilizar el método `Rule::confirmed`, especificando un campo de confirmación personalizado mediante el método `customField`:

```php
'username' => [Rule::confirmed()->customField('repeat_username')],
```

<a name="rule-contains"></a>
#### contains:_foo_,_bar_,...

El campo que se está validando debe ser un arreglo que contenga todos los valores de parámetro indicados. Puesto que esta regla a menudo requiere convertir un arreglo en una cadena con `implode`, puede utilizar el método `Rule::contains` para construir la regla de forma fluida:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'roles' => [
        'required',
        'array',
        Rule::contains(['admin', 'editor']),
    ],
]);
```

<a name="rule-doesnt-contain"></a>
#### doesnt_contain:_foo_,_bar_,...

El campo que se está validando debe ser un arreglo que no contenga ninguno de los valores de parámetro indicados. Como esta regla suele requerir aplicar `implode` a un arreglo, puede utilizar el método `Rule::doesntContain` para construir la regla de forma fluida:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'roles' => [
        'required',
        'array',
        Rule::doesntContain(['admin', 'editor']),
    ],
]);
```

<a name="rule-current-password"></a>
#### current_password

El campo que se está validando debe coincidir con la contraseña del usuario autenticado. Puede especificar un [guard de autenticación](/docs/{{version}}/authentication) utilizando el primer parámetro de la regla:

```php
'password' => ['current_password:api']
```

Como alternativa, puede utilizar el método `Rule::currentPassword` y especificar el guard de autenticación mediante el método `guard`:

```php
'password' => [Rule::currentPassword()->guard('api')],
```

<a name="rule-date"></a>
#### date

El campo que se está validando debe ser una fecha válida y no relativa según la función de PHP `strtotime`.

<a name="rule-date-equals"></a>
#### date_equals:_date_

El campo que se está validando debe ser igual a la fecha indicada. Las fechas se pasarán a la función de PHP `strtotime` para convertirlas en una instancia válida de `DateTime`.

Para mayor comodidad, las reglas basadas en fechas pueden construirse utilizando el constructor fluido de la regla `date`:

```php
use Illuminate\Validation\Rule;

'start_date' => [Rule::date()->equals('2026-01-01')],
```

El método `equals` acepta una cadena de fecha, una instancia de `DateTimeInterface` o el nombre de otro campo con el que comparar.

<a name="rule-date-format"></a>
#### date_format:_format_,...

El campo que se está validando debe coincidir con uno de los _formatos_ indicados. Debe utilizar **ya sea** `date` o `date_format` al validar un campo, no ambos. Esta regla de validación admite todos los formatos admitidos por la clase [DateTime](https://www.php.net/manual/en/class.datetime.php) de PHP.

Para mayor comodidad, las reglas basadas en fechas pueden construirse utilizando el constructor fluido de la regla `date`:

```php
use Illuminate\Validation\Rule;

'start_date' => [
    'required',
    Rule::date()->format('Y-m-d'),
],
```

<a name="rule-decimal"></a>
#### decimal:_min_,_max_

El campo que se está validando debe ser numérico y debe contener el número de decimales especificado:

```php
// Must have exactly two decimal places (9.99)...
'price' => ['decimal:2']

// Must have between 2 and 4 decimal places...
'price' => ['decimal:2,4']
```

<a name="rule-declined"></a>
#### declined

El campo que se está validando debe ser `"no"`, `"off"`, `0`, `"0"`, `false` o `"false"`.

<a name="rule-declined-if"></a>
#### declined_if:anotherfield,value,...

El campo que se está validando debe ser `"no"`, `"off"`, `0`, `"0"`, `false` o `"false"` si otro campo que se está validando es igual a un valor especificado.

<a name="rule-different"></a>
#### different:_field_

El campo que se está validando debe tener un valor diferente de _field_.

<a name="rule-digits"></a>
#### digits:_value_

El entero que se está validando debe tener una longitud exacta de _value_.

<a name="rule-digits-between"></a>
#### digits_between:_min_,_max_

El entero que se está validando debe tener una longitud entre el _min_ y el _max_ indicados.

<a name="rule-dimensions"></a>
#### dimensions

El archivo que se está validando debe ser una imagen que cumpla las restricciones de dimensiones especificadas por los parámetros de la regla:

```php
'avatar' => ['dimensions:min_width=100,min_height=200']
```

Las restricciones disponibles son: _min\_width_, _max\_width_, _min\_height_, _max\_height_, _width_, _height_, _ratio_, _min\_ratio_, _max\_ratio_.

Una restricción _ratio_ debe representarse como el ancho dividido por el alto. Esto puede especificarse mediante una fracción como `3/2` o un número de coma flotante como `1.5`:

```php
'avatar' => ['dimensions:ratio=3/2']
```

Las restricciones _min\_ratio_ y _max\_ratio_ pueden utilizarse para definir un rango de proporciones de aspecto aceptables:

```php
'avatar' => ['dimensions:min_ratio=1/2,max_ratio=3/2']
```

Puesto que esta regla requiere varios argumentos, a menudo resulta más cómodo utilizar el método `Rule::dimensions` para construir la regla de forma fluida:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'avatar' => [
        'required',
        Rule::dimensions()
            ->maxWidth(1000)
            ->maxHeight(500)
            ->ratio(3 / 2),
    ],
]);
```

También puede utilizar los métodos `minRatio`, `maxRatio` y `ratioBetween` para definir restricciones de proporción de forma fluida:

```php
Rule::dimensions()->ratioBetween(min: 1 / 2, max: 3 / 2);
```

<a name="rule-distinct"></a>
#### distinct

Al validar arreglos, el campo que se está validando no debe tener ningún valor duplicado:

```php
'foo.*.id' => ['distinct']
```

Distinct utiliza comparaciones laxas de variables de forma predeterminada. Para utilizar comparaciones estrictas, puede añadir el parámetro `strict` a la definición de su regla de validación:

```php
'foo.*.id' => ['distinct:strict']
```

Puede añadir `ignore_case` a los argumentos de la regla de validación para que la regla ignore las diferencias de mayúsculas y minúsculas:

```php
'foo.*.id' => ['distinct:ignore_case']
```

Como alternativa, puede utilizar el método `Rule::distinct`, encadenando los métodos `strict` e `ignoreCase` según sea necesario:

```php
'foo.*.id' => [Rule::distinct()->strict()->ignoreCase()],
```

<a name="rule-doesnt-start-with"></a>
#### doesnt_start_with:_foo_,_bar_,...

El campo que se está validando no debe empezar con ninguno de los valores indicados.

<a name="rule-doesnt-end-with"></a>
#### doesnt_end_with:_foo_,_bar_,...

El campo que se está validando no debe terminar con ninguno de los valores indicados.

<a name="rule-email"></a>
#### email

El campo que se está validando debe tener el formato de una dirección de correo electrónico. Esta regla de validación utiliza el paquete [egulias/email-validator](https://github.com/egulias/EmailValidator) para validar la dirección de correo electrónico. De forma predeterminada se aplica el validador `RFCValidation`, pero también puede aplicar otros estilos de validación:

```php
'email' => ['email:rfc,dns']
```

El ejemplo anterior aplicará las validaciones `RFCValidation` y `DNSCheckValidation`. He aquí una lista completa de estilos de validación que puede aplicar:

<div class="content-list" markdown="1">

- `rfc`: `RFCValidation` - Validar la dirección de correo electrónico según las [RFC compatibles](https://github.com/egulias/EmailValidator?tab=readme-ov-file#supported-rfcs).
- `strict`: `NoRFCWarningsValidation` - Validar el correo electrónico según las [RFC compatibles](https://github.com/egulias/EmailValidator?tab=readme-ov-file#supported-rfcs), fallando cuando se encuentran advertencias (p. ej., puntos finales y múltiples puntos consecutivos).
- `dns`: `DNSCheckValidation` - Asegurar que el dominio de la dirección de correo electrónico tenga un registro MX válido.
- `spoof`: `SpoofCheckValidation` - Asegurar que la dirección de correo electrónico no contenga caracteres Unicode homógrafos o engañosos.
- `filter`: `FilterEmailValidation` - Asegurar que la dirección de correo electrónico sea válida según la función `filter_var` de PHP.
- `filter_unicode`: `FilterEmailValidation::unicode()` - Asegurar que la dirección de correo electrónico sea válida según la función `filter_var` de PHP, que permite algunos caracteres Unicode.

</div>

Para mayor comodidad, las reglas de validación de correo electrónico pueden construirse utilizando el constructor fluido de reglas:

```php
use Illuminate\Validation\Rule;

$request->validate([
    'email' => [
        'required',
        Rule::email()
            ->rfcCompliant(strict: false)
            ->validateMxRecord()
            ->preventSpoofing()
    ],
]);
```

El validador `dns` realiza una búsqueda DNS real para confirmar que el dominio de la dirección tenga un registro MX válido. No determina si existe un buzón individual.

Puesto que sus pruebas no deberían depender de búsquedas DNS en vivo, puede utilizar el método `Validator::fakeDnsLookups` para [falsificar las búsquedas DNS](#rule-active-url) mientras las demás validaciones solicitadas, como `rfc`, siguen ejecutándose:

```php
use Illuminate\Support\Facades\Validator;

Validator::fakeDnsLookups();
```

Esto permite que su aplicación siga utilizando sus reglas de validación existentes mientras realiza las pruebas:

```php
'email' => ['required', 'email:rfc,dns'],
```

> [!WARNING]
> Los validadores `dns` y `spoof` requieren la extensión `intl` de PHP.

<a name="rule-encoding"></a>
#### encoding:*encoding_type*

El campo que se está validando debe coincidir con la codificación de caracteres especificada. Esta regla utiliza la función `mb_check_encoding` de PHP para verificar la codificación del archivo o valor de cadena indicado. Para mayor comodidad, la regla `encoding` puede construirse utilizando el constructor fluido de reglas de archivos de Laravel:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rules\File;

Validator::validate($input, [
    'attachment' => [
        'required',
        File::types(['csv'])
            ->encoding('utf-8'),
    ],
]);
```

<a name="rule-ends-with"></a>
#### ends_with:_foo_,_bar_,...

El campo que se está validando debe terminar con uno de los valores indicados.

<a name="rule-enum"></a>
#### enum

La regla `Enum` es una regla basada en clases que valida si el campo que se está validando contiene un valor de enumeración válido. La regla `Enum` acepta el nombre de la enumeración como su único argumento de constructor. Al validar valores primitivos, debe proporcionarse un Enum respaldado a la regla `Enum`:

```php
use App\Enums\ServerStatus;
use Illuminate\Validation\Rule;

$request->validate([
    'status' => [Rule::enum(ServerStatus::class)],
]);
```

La regla `Enum` tiene métodos `only` y `except` que pueden utilizarse para limitar qué casos de la enumeración deben considerarse válidos:

```php
Rule::enum(ServerStatus::class)
    ->only([ServerStatus::Pending, ServerStatus::Active]);

Rule::enum(ServerStatus::class)
    ->except([ServerStatus::Pending, ServerStatus::Active]);
```

El método `when` puede utilizarse para modificar condicionalmente la regla `Enum`:

```php
use Illuminate\Support\Facades\Auth;
use Illuminate\Validation\Rule;

Rule::enum(ServerStatus::class)
    ->when(
        Auth::user()->isAdmin(),
        fn ($rule) => $rule->only(...),
        fn ($rule) => $rule->only(...),
    );
```

<a name="rule-exclude"></a>
#### exclude

El campo que se está validando se excluirá de los datos de la solicitud devueltos por los métodos `validate` y `validated`.

<a name="rule-exclude-if"></a>
#### exclude_if:_anotherfield_,_value_

El campo que se está validando se excluirá de los datos de la solicitud devueltos por los métodos `validate` y `validated` si el campo _anotherfield_ es igual a _value_.

Si se requiere una lógica de exclusión condicional compleja, puede utilizar el método `Rule::excludeIf`. Este método acepta un booleano o una closure. Cuando se le proporciona una closure, esta debe devolver `true` o `false` para indicar si el campo que se está validando debe excluirse:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::excludeIf($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::excludeIf(fn () => $request->user()->is_admin)],
]);
```

<a name="rule-exclude-unless"></a>
#### exclude_unless:_anotherfield_,_value_

El campo que se está validando se excluirá de los datos de la solicitud devueltos por los métodos `validate` y `validated` a menos que el campo de _anotherfield_ sea igual a _value_. Si _value_ es `null` (`exclude_unless:name,null`), el campo que se está validando se excluirá a menos que el campo de comparación sea `null` o el campo de comparación no esté presente en los datos de la solicitud.

Si se requiere una lógica de exclusión condicional compleja, puede utilizar el método `Rule::excludeUnless`. Este método acepta un booleano o una closure. Cuando se le proporciona una closure, esta debe devolver `true` o `false` para indicar si el campo que se está validando no debe excluirse:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::excludeUnless($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::excludeUnless(fn () => $request->user()->is_admin)],
]);
```

<a name="rule-exclude-with"></a>
#### exclude_with:_anotherfield_

El campo que se está validando se excluirá de los datos de la solicitud devueltos por los métodos `validate` y `validated` si el campo _anotherfield_ está presente.

<a name="rule-exclude-without"></a>
#### exclude_without:_anotherfield_

El campo que se está validando se excluirá de los datos de la solicitud devueltos por los métodos `validate` y `validated` si el campo _anotherfield_ no está presente.

<a name="rule-exists"></a>
#### exists:_table_,_column_

El campo que se está validando debe existir en una tabla determinada de la base de datos.

<a name="basic-usage-of-exists-rule"></a>
#### Uso básico de la regla exists

```php
'state' => ['exists:states']
```

Si no se especifica la opción `column`, se utilizará el nombre del campo. Así, en este caso, la regla validará que la tabla `states` de la base de datos contenga un registro con un valor de la columna `state` que coincida con el valor del atributo `state` de la solicitud.

<a name="specifying-a-custom-column-name"></a>
#### Especificación de un nombre de columna personalizado

Puede especificar explícitamente el nombre de la columna de la base de datos que debe utilizar la regla de validación colocándolo después del nombre de la tabla de la base de datos:

```php
'state' => ['exists:states,abbreviation']
```

En ocasiones, puede necesitar especificar una conexión de base de datos específica que deba utilizarse para la consulta `exists`. Puede lograrlo anteponiendo el nombre de la conexión al nombre de la tabla:

```php
'email' => ['exists:connection.staff,email']
```

En lugar de especificar directamente el nombre de la tabla, puede especificar el modelo Eloquent que debe utilizarse para determinar el nombre de la tabla:

```php
'user_id' => ['exists:App\Models\User,id']
```

Si desea personalizar la consulta ejecutada por la regla de validación, puede utilizar la clase `Rule` para definir la regla de forma fluida.

```php
use Illuminate\Database\Query\Builder;
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'email' => [
        'required',
        Rule::exists('staff')->where(function (Builder $query) {
            $query->where('account_id', 1);
        }),
    ],
]);
```

Puede especificar explícitamente el nombre de la columna de la base de datos que debe utilizar la regla `exists` generada por el método `Rule::exists` proporcionando el nombre de la columna como segundo argumento al método `exists`:

```php
'state' => [Rule::exists('states', 'abbreviation')],
```

A veces, puede desear validar si un arreglo de valores existe en la base de datos. Puede hacerlo añadiendo las reglas `exists` y [array](#rule-array) al campo que se está validando:

```php
'states' => ['array', Rule::exists('states', 'abbreviation')],
```

Cuando ambas reglas se asignan a un campo, Laravel construirá automáticamente una sola consulta para determinar si todos los valores indicados existen en la tabla especificada.

<a name="rule-extensions"></a>
#### extensions:_foo_,_bar_,...

El archivo que se está validando debe tener una extensión asignada por el usuario que corresponda a una de las extensiones enumeradas:

```php
'photo' => ['required', 'extensions:jpg,png'],
```

> [!WARNING]
> Nunca debe confiar únicamente en validar un archivo según su extensión asignada por el usuario. Esta regla debe utilizarse, por lo general, siempre en combinación con las reglas [mimes](#rule-mimes) o [mimetypes](#rule-mimetypes).

<a name="rule-file"></a>
#### file

El campo que se está validando debe ser un archivo subido correctamente.

<a name="rule-filled"></a>
#### filled

El campo que se está validando no debe estar vacío cuando está presente.

<a name="rule-gt"></a>
#### gt:_field_

El campo que se está validando debe ser mayor que el _field_ o _value_ indicado. Ambos campos deben ser del mismo tipo. Las cadenas, los valores numéricos, los arreglos y los archivos se evalúan del mismo modo que en la regla [size](#rule-size).

<a name="rule-gte"></a>
#### gte:_field_

El campo que se está validando debe ser mayor o igual que el _field_ o _value_ indicado. Ambos campos deben ser del mismo tipo. Las cadenas, los valores numéricos, los arreglos y los archivos se evalúan utilizando las mismas convenciones que en la regla [size](#rule-size).

<a name="rule-hex-color"></a>
#### hex_color

El campo que se está validando debe contener un valor de color válido en formato [hexadecimal](https://developer.mozilla.org/en-US/docs/Web/CSS/hex-color).

<a name="rule-image"></a>
#### image

El archivo que se está validando debe ser una imagen (jpg, jpeg, png, bmp, gif, webp, avif, heic o heif).

> [!WARNING]
> De forma predeterminada, la regla image no permite archivos SVG debido a la posibilidad de vulnerabilidades XSS. Si necesita permitir archivos SVG, puede proporcionar la directiva `allow_svg` a la regla `image` (`image:allow_svg`).

<a name="rule-in"></a>
#### in:_foo_,_bar_,...

El campo que se está validando debe estar incluido en la lista de valores indicada. Puesto que esta regla a menudo requiere que usted `implode` un arreglo, puede utilizar el método `Rule::in` para construir la regla de forma fluida:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'zones' => [
        'required',
        Rule::in(['first-zone', 'second-zone']),
    ],
]);
```

Cuando la regla `in` se combina con la regla `array`, cada valor del arreglo de entrada debe estar en la lista de valores proporcionada a la regla `in`. En el siguiente ejemplo, el código de aeropuerto `LAS` del arreglo de entrada no es válido porque no está contenido en la lista de aeropuertos proporcionada a la regla `in`:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

$input = [
    'airports' => ['NYC', 'LAS'],
];

Validator::make($input, [
    'airports' => [
        'required',
        'array',
    ],
    'airports.*' => Rule::in(['NYC', 'LIT']),
]);
```

<a name="rule-in-array"></a>
#### in_array:_anotherfield_.*

El campo que se está validando debe existir entre los valores de _anotherfield_.

<a name="rule-in-array-keys"></a>
#### in_array_keys:_value_.*

El campo que se está validando debe ser un arreglo que tenga al menos uno de los _valores_ indicados como clave dentro del arreglo:

```php
'config' => ['array', 'in_array_keys:timezone']
```

<a name="rule-integer"></a>
#### integer

El campo que se está validando debe ser un entero.

Puede utilizar el parámetro `strict` para considerar el campo válido solo si su tipo es `integer`. Las cadenas con valores enteros se considerarán no válidas:

```php
'age' => ['integer:strict']
```

> [!WARNING]
> Esta regla de validación no verifica que la entrada sea del tipo de variable "integer", solo que la entrada es de un tipo aceptado por la regla `FILTER_VALIDATE_INT` de PHP. Si necesita validar que la entrada es un número, utilice esta regla en combinación con [la regla de validación `numeric`](#rule-numeric).

<a name="rule-ip"></a>
#### ip

El campo que se está validando debe ser una dirección IP.

También puede utilizar el método `Rule::ip`, restringiendo opcionalmente la versión de IP a `4` o `6`:

```php
'ip_address' => [Rule::ip()],
'ipv4_address' => [Rule::ip()->version(4)],
'ipv6_address' => [Rule::ip()->version(6)],
```

<a name="ipv4"></a>
#### ipv4

El campo que se está validando debe ser una dirección IPv4.

<a name="ipv6"></a>
#### ipv6

El campo que se está validando debe ser una dirección IPv6.

<a name="rule-json"></a>
#### json

El campo que se está validando debe ser una cadena JSON válida.

<a name="rule-lt"></a>
#### lt:_field_

El campo que se está validando debe ser menor que el _field_ indicado. Ambos campos deben ser del mismo tipo. Las cadenas, los valores numéricos, los arreglos y los archivos se evalúan utilizando las mismas convenciones que en la regla [size](#rule-size).

<a name="rule-lte"></a>
#### lte:_field_

El campo que se está validando debe ser menor o igual que el _field_ indicado. Ambos campos deben ser del mismo tipo. Las cadenas, los valores numéricos, los arreglos y los archivos se evalúan utilizando las mismas convenciones que en la regla [size](#rule-size).

<a name="rule-lowercase"></a>
#### lowercase

El campo que se está validando debe estar en minúsculas.

<a name="rule-list"></a>
#### list

El campo que se está validando debe ser un arreglo que sea una lista. Un arreglo se considera una lista si sus claves consisten en números consecutivos desde 0 hasta `count($array) - 1`.

<a name="rule-mac"></a>
#### mac_address

El campo que se está validando debe ser una dirección MAC.

<a name="rule-max"></a>
#### max:_value_

El campo que se está validando debe ser menor o igual que un _valor_ máximo. Las cadenas, los valores numéricos, los arreglos y los archivos se evalúan del mismo modo que en la regla [size](#rule-size).

<a name="rule-max-digits"></a>
#### max_digits:_value_

El entero que se está validando debe tener una longitud máxima de _value_.

<a name="rule-mimetypes"></a>
#### mimetypes:_text/plain_,...

El archivo que se está validando debe coincidir con uno de los tipos MIME indicados:

```php
'video' => ['mimetypes:video/avi,video/mpeg,video/quicktime'],

'media' => ['mimetypes:image/*,video/*'],
```

Para determinar el tipo MIME del archivo subido, se leerá el contenido del archivo y el framework intentará adivinar el tipo MIME, que puede diferir del tipo MIME proporcionado por el cliente.

<a name="rule-mimes"></a>
#### mimes:_foo_,_bar_,...

El archivo que se está validando debe tener un tipo MIME que corresponda a una de las extensiones enumeradas:

```php
'photo' => ['mimes:jpg,bmp,png']
```

Aunque solo necesita especificar las extensiones, esta regla en realidad valida el tipo MIME del archivo leyendo el contenido del archivo y adivinando su tipo MIME. En la siguiente ubicación puede encontrarse una lista completa de tipos MIME y sus extensiones correspondientes:

[https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types](https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types)

<a name="mime-types-and-extensions"></a>
#### Tipos MIME y extensiones

Esta regla de validación no verifica la correspondencia entre el tipo MIME y la extensión asignada por el usuario al archivo. Por ejemplo, la regla de validación `mimes:png` consideraría que un archivo que contiene contenido PNG válido es una imagen PNG válida, aunque el archivo se llame `photo.txt`. Si desea validar la extensión asignada por el usuario al archivo, puede utilizar la regla [extensions](#rule-extensions).

> [!WARNING]
> Pasar la validación de imagen no impide que un archivo se ejecute como PHP si se almacena con una extensión `.php`. Un archivo que comienza con bytes mágicos GIF o JPEG puede pasar la validación `mimes:gif` o `mimes:jpg` y contener además código PHP malicioso. Utilice siempre un nombre de archivo generado por el sistema (p. ej., `hashName()`) al almacenar archivos subidos y configure su servidor web para denegar la ejecución de PHP dentro de los directorios de almacenamiento.

<a name="rule-min"></a>
#### min:_value_

El campo que se está validando debe tener un _valor_ mínimo. Las cadenas, los valores numéricos, los arreglos y los archivos se evalúan del mismo modo que en la regla [size](#rule-size).

<a name="rule-min-digits"></a>
#### min_digits:_value_

El entero que se está validando debe tener una longitud mínima de _value_.

<a name="rule-multiple-of"></a>
#### multiple_of:_value_

El campo que se está validando debe ser un múltiplo de _value_.

<a name="rule-missing"></a>
#### missing

El campo que se está validando no debe estar presente en los datos de entrada.

<a name="rule-missing-if"></a>
#### missing_if:_anotherfield_,_value_,...

El campo que se está validando no debe estar presente si el campo _anotherfield_ es igual a cualquier _value_.

<a name="rule-missing-unless"></a>
#### missing_unless:_anotherfield_,_value_

El campo que se está validando no debe estar presente a menos que el campo _anotherfield_ sea igual a cualquier _value_.

<a name="rule-missing-with"></a>
#### missing_with:_foo_,_bar_,...

El campo que se está validando no debe estar presente _solo si_ alguno de los demás campos especificados está presente.

<a name="rule-missing-with-all"></a>
#### missing_with_all:_foo_,_bar_,...

El campo que se está validando no debe estar presente _solo si_ todos los demás campos especificados están presentes.

<a name="rule-not-in"></a>
#### not_in:_foo_,_bar_,...

El campo que se está validando no debe estar incluido en la lista de valores indicada. El método `Rule::notIn` puede utilizarse para construir la regla de forma fluida:

```php
use Illuminate\Validation\Rule;

Validator::make($data, [
    'toppings' => [
        'required',
        Rule::notIn(['sprinkles', 'cherries']),
    ],
]);
```

<a name="rule-not-regex"></a>
#### not_regex:_pattern_

El campo que se está validando no debe coincidir con la expresión regular indicada.

Internamente, esta regla utiliza la función `preg_match` de PHP. El patrón especificado debe obedecer el mismo formato requerido por `preg_match` y, por tanto, incluir también delimitadores válidos. Por ejemplo: `'email' => ['not_regex:/^.+$/i']`.

<a name="rule-nullable"></a>
#### nullable

El campo que se está validando puede ser `null`.

<a name="rule-numeric"></a>
#### numeric

El campo que se está validando debe ser [numérico](https://www.php.net/manual/en/function.is-numeric.php).

Puede utilizar el parámetro `strict` para considerar el campo válido solo si su valor es de tipo entero o de coma flotante. Las cadenas numéricas se considerarán no válidas:

```php
'amount' => ['numeric:strict']
```

<a name="rule-present"></a>
#### present

El campo que se está validando debe existir en los datos de entrada.

<a name="rule-present-if"></a>
#### present_if:_anotherfield_,_value_,...

El campo que se está validando debe estar presente si el campo _anotherfield_ es igual a cualquier _value_.

<a name="rule-present-unless"></a>
#### present_unless:_anotherfield_,_value_

El campo que se está validando debe estar presente a menos que el campo _anotherfield_ sea igual a cualquier _value_.

<a name="rule-present-with"></a>
#### present_with:_foo_,_bar_,...

El campo que se está validando debe estar presente _solo si_ alguno de los demás campos especificados está presente.

<a name="rule-present-with-all"></a>
#### present_with_all:_foo_,_bar_,...

El campo que se está validando debe estar presente _solo si_ todos los demás campos especificados están presentes.

<a name="rule-prohibited"></a>
#### prohibited

El campo que se está validando debe estar ausente o vacío. Un campo está "vacío" si cumple uno de los siguientes criterios:

<div class="content-list" markdown="1">

- El valor es `null`.
- El valor es una cadena vacía.
- El valor es un arreglo vacío o un objeto `Countable` vacío.
- El valor es un archivo subido con una ruta vacía.

</div>

<a name="rule-prohibited-if"></a>
#### prohibited_if:_anotherfield_,_value_,...

El campo que se está validando debe estar ausente o vacío si el campo _anotherfield_ es igual a cualquier _value_. Un campo está "vacío" si cumple uno de los siguientes criterios:

<div class="content-list" markdown="1">

- El valor es `null`.
- El valor es una cadena vacía.
- El valor es un arreglo vacío o un objeto `Countable` vacío.
- El valor es un archivo subido con una ruta vacía.

</div>

Si se requiere una lógica de prohibición condicional compleja, puede utilizar el método `Rule::prohibitedIf`. Este método acepta un booleano o una closure. Cuando se le proporciona una closure, esta debe devolver `true` o `false` para indicar si el campo que se está validando debe prohibirse:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::prohibitedIf($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::prohibitedIf(fn () => $request->user()->is_admin)],
]);
```
<a name="rule-prohibited-if-accepted"></a>
#### prohibited_if_accepted:_anotherfield_,...

El campo que se está validando debe estar ausente o vacío si el campo _anotherfield_ es igual a `"yes"`, `"on"`, `1`, `"1"`, `true` o `"true"`.

<a name="rule-prohibited-if-declined"></a>
#### prohibited_if_declined:_anotherfield_,...

El campo que se está validando debe estar ausente o vacío si el campo _anotherfield_ es igual a `"no"`, `"off"`, `0`, `"0"`, `false` o `"false"`.

<a name="rule-prohibited-unless"></a>
#### prohibited_unless:_anotherfield_,_value_,...

El campo que se está validando debe estar ausente o vacío a menos que el campo _anotherfield_ sea igual a cualquier _value_. Un campo está "vacío" si cumple uno de los siguientes criterios:

<div class="content-list" markdown="1">

- El valor es `null`.
- El valor es una cadena vacía.
- El valor es un arreglo vacío o un objeto `Countable` vacío.
- El valor es un archivo subido con una ruta vacía.

</div>

Si se requiere una lógica de prohibición condicional compleja, puede utilizar el método `Rule::prohibitedUnless`. Este método acepta un booleano o una closure. Cuando se le proporciona una closure, esta debe devolver `true` o `false` para indicar si el campo que se está validando no debe prohibirse:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::prohibitedUnless($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::prohibitedUnless(fn () => $request->user()->is_admin)],
]);
```

<a name="rule-prohibits"></a>
#### prohibits:_anotherfield_,...

Si el campo que se está validando no está ausente ni vacío, todos los campos de _anotherfield_ deben estar ausentes o vacíos. Un campo está "vacío" si cumple uno de los siguientes criterios:

<div class="content-list" markdown="1">

- El valor es `null`.
- El valor es una cadena vacía.
- El valor es un arreglo vacío o un objeto `Countable` vacío.
- El valor es un archivo subido con una ruta vacía.

</div>

<a name="rule-regex"></a>
#### regex:_pattern_

El campo que se está validando debe coincidir con la expresión regular indicada.

Internamente, esta regla utiliza la función `preg_match` de PHP. El patrón especificado debe obedecer el mismo formato requerido por `preg_match` y, por tanto, incluir también delimitadores válidos. Por ejemplo: `'email' => ['regex:/^.+@.+$/i']`.

<a name="rule-required"></a>
#### required

El campo que se está validando debe estar presente en los datos de entrada y no estar vacío. Un campo está "vacío" si cumple uno de los siguientes criterios:

<div class="content-list" markdown="1">

- El valor es `null`.
- El valor es una cadena vacía.
- El valor es un arreglo vacío o un objeto `Countable` vacío.
- El valor es un archivo subido sin ruta.

</div>

<a name="rule-required-if"></a>
#### required_if:_anotherfield_,_value_,...

El campo que se está validando debe estar presente y no vacío si el campo _anotherfield_ es igual a cualquier _value_.

Si desea construir una condición más compleja para la regla `required_if`, puede utilizar el método `Rule::requiredIf`. Este método acepta un booleano o una closure. Cuando se le pasa una closure, esta debe devolver `true` o `false` para indicar si el campo que se está validando es obligatorio:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::requiredIf($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::requiredIf(fn () => $request->user()->is_admin)],
]);
```

<a name="rule-required-if-accepted"></a>
#### required_if_accepted:_anotherfield_,...

El campo que se está validando debe estar presente y no vacío si el campo _anotherfield_ es igual a `"yes"`, `"on"`, `1`, `"1"`, `true` o `"true"`.

<a name="rule-required-if-declined"></a>
#### required_if_declined:_anotherfield_,...

El campo que se está validando debe estar presente y no vacío si el campo _anotherfield_ es igual a `"no"`, `"off"`, `0`, `"0"`, `false` o `"false"`.

<a name="rule-required-unless"></a>
#### required_unless:_anotherfield_,_value_,...

El campo que se está validando debe estar presente y no vacío a menos que el campo _anotherfield_ sea igual a cualquier _value_. Esto también significa que _anotherfield_ debe estar presente en los datos de la solicitud a menos que _value_ sea `null`. Si _value_ es `null` (`required_unless:name,null`), el campo que se está validando será obligatorio a menos que el campo de comparación sea `null` o el campo de comparación no esté presente en los datos de la solicitud.

Si desea construir una condición más compleja para la regla `required_unless`, puede utilizar el método `Rule::requiredUnless`. Este método acepta un booleano o una closure. Cuando se le pasa una closure, esta debe devolver `true` o `false` para indicar si el campo que se está validando no es obligatorio:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($request->all(), [
    'role_id' => [Rule::requiredUnless($request->user()->is_admin)],
]);

Validator::make($request->all(), [
    'role_id' => [Rule::requiredUnless(fn () => $request->user()->is_admin)],
]);
```

<a name="rule-required-with"></a>
#### required_with:_foo_,_bar_,...

El campo que se está validando debe estar presente y no vacío _solo si_ alguno de los demás campos especificados está presente y no vacío.

<a name="rule-required-with-all"></a>
#### required_with_all:_foo_,_bar_,...

El campo que se está validando debe estar presente y no vacío _solo si_ todos los demás campos especificados están presentes y no vacíos.

<a name="rule-required-without"></a>
#### required_without:_foo_,_bar_,...

El campo que se está validando debe estar presente y no vacío _solo cuando_ alguno de los demás campos especificados está vacío o no está presente.

<a name="rule-required-without-all"></a>
#### required_without_all:_foo_,_bar_,...

El campo que se está validando debe estar presente y no vacío _solo cuando_ todos los demás campos especificados están vacíos o no están presentes.

<a name="rule-required-array-keys"></a>
#### required_array_keys:_foo_,_bar_,...

El campo que se está validando debe ser un arreglo y debe contener al menos las claves especificadas.

<a name="rule-same"></a>
#### same:_field_

El _field_ indicado debe coincidir con el campo que se está validando.

<a name="rule-size"></a>
#### size:_value_

El campo que se está validando debe tener un tamaño que coincida con el _valor_ indicado. Para datos de cadena, _value_ corresponde al número de caracteres. Para datos numéricos, _value_ corresponde a un valor entero indicado (el atributo también debe tener la regla `numeric` o `integer`). Para un arreglo, _size_ corresponde al `count` del arreglo. Para archivos, _size_ corresponde al tamaño del archivo en kilobytes. Veamos algunos ejemplos:

```php
// Validate that a string is exactly 12 characters long...
'title' => ['size:12'];

// Validate that a provided integer equals 10...
'seats' => ['integer', 'size:10'];

// Validate that an array has exactly 5 elements...
'tags' => ['array', 'size:5'];

// Validar que un archivo subido tenga exactamente 512 kilobytes
'image' => ['file', 'size:512'];
```

<a name="rule-starts-with"></a>
#### starts_with:_foo_,_bar_,...

El campo que se está validando debe empezar con uno de los valores indicados.

<a name="rule-string"></a>
#### string

El campo que se está validando debe ser una cadena. Si desea permitir que el campo también sea `null`, debe asignar la regla `nullable` al campo.

Para mayor comodidad, las reglas de validación de cadenas también pueden construirse utilizando el constructor fluido de reglas `Rule::string()`:

```php
use Illuminate\Validation\Rule;

'title' => [
    'required',
    Rule::string()
        ->min(3)
        ->max(255)
        ->alphaDash(ascii: true),
],
```

El constructor fluido de la regla de cadena proporciona métodos para restricciones comunes de cadena, como `alpha`, `alphaDash`, `alphaNumeric`, `ascii`, `between`, `doesntEndWith`, `doesntStartWith`, `endsWith`, `exactly`, `lowercase`, `max`, `min`, `startsWith` y `uppercase`. Puesto que el constructor de reglas es condicionable, también puede utilizar los métodos `when` y `unless` para aplicar restricciones condicionalmente.

<a name="rule-timezone"></a>
#### timezone

El campo que se está validando debe ser un identificador de zona horaria válido según el método `DateTimeZone::listIdentifiers`.

Los argumentos [aceptados por el método `DateTimeZone::listIdentifiers`](https://www.php.net/manual/en/datetimezone.listidentifiers.php) también pueden proporcionarse a esta regla de validación:

```php
'timezone' => ['required', 'timezone:all'];

'timezone' => ['required', 'timezone:Africa'];

'timezone' => ['required', 'timezone:per_country,US'];
```

Como alternativa, puede utilizar el método `Rule::timezone`, pasando cualquier argumento de `listIdentifiers` como un arreglo:

```php
'timezone' => [Rule::timezone(['per_country', 'US'])],
```

<a name="rule-unique"></a>
#### unique:_table_,_column_

El campo que se está validando no debe existir dentro de la tabla de la base de datos indicada.

**Especificación de un nombre de tabla/columna personalizado:**

En lugar de especificar directamente el nombre de la tabla, puede especificar el modelo Eloquent que debe utilizarse para determinar el nombre de la tabla:

```php
'email' => ['unique:App\Models\User,email_address']
```

La opción `column` puede utilizarse para especificar la columna de la base de datos correspondiente al campo. Si no se especifica la opción `column`, se utilizará el nombre del campo que se está validando.

```php
'email' => ['unique:users,email_address']
```

**Especificación de una conexión de base de datos personalizada**

En ocasiones, puede necesitar establecer una conexión personalizada para las consultas a la base de datos realizadas por el Validator. Para lograrlo, puede anteponer el nombre de la conexión al nombre de la tabla:

```php
'email' => ['unique:connection.users,email_address']
```

**Forzar que la regla unique ignore un ID determinado:**

A veces, puede desear ignorar un ID determinado durante la validación de unicidad. Por ejemplo, considere una pantalla de "actualizar perfil" que incluye el nombre, la dirección de correo electrónico y la ubicación del usuario. Probablemente querrá verificar que la dirección de correo electrónico sea única. Sin embargo, si el usuario solo cambia el campo de nombre y no el campo de correo electrónico, no querrá que se lance un error de validación porque el usuario ya es el propietario de la dirección de correo electrónico en cuestión.

Para indicar al validador que ignore el ID del usuario, utilizaremos la clase `Rule` para definir la regla de forma fluida.

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

Validator::make($data, [
    'email' => [
        'required',
        Rule::unique('users')->ignore($user->id),
    ],
]);
```

> [!WARNING]
> Nunca debe pasar ninguna entrada de solicitud controlada por el usuario al método `ignore`. En su lugar, solo debe pasar un ID único generado por el sistema, como un ID autoincremental o un UUID, procedente de una instancia de modelo Eloquent. De lo contrario, su aplicación será vulnerable a un ataque de inyección SQL.

En lugar de pasar el valor de la clave del modelo al método `ignore`, también puede pasar la instancia completa del modelo. Laravel extraerá automáticamente la clave del modelo:

```php
Rule::unique('users')->ignore($user);
```

Si su tabla utiliza un nombre de columna de clave primaria distinto de `id`, puede especificar el nombre de la columna al llamar al método `ignore`:

```php
Rule::unique('users')->ignore($user->id, 'user_id');
```

De forma predeterminada, la regla `unique` comprobará la unicidad de la columna que coincide con el nombre del atributo que se está validando. Sin embargo, puede pasar un nombre de columna diferente como segundo argumento al método `unique`:

```php
Rule::unique('users', 'email_address')->ignore($user->id);
```

**Adición de cláusulas Where adicionales:**

Puede especificar condiciones de consulta adicionales personalizando la consulta utilizando el método `where`. Por ejemplo, añadamos una condición de consulta que acote la consulta para buscar solo registros que tengan un valor de la columna `account_id` de `1`:

```php
'email' => Rule::unique('users')->where(fn (Builder $query) => $query->where('account_id', 1))
```

**Ignoración de registros eliminados suavemente (soft-deleted) en las comprobaciones de unicidad:**

De forma predeterminada, la regla de unicidad incluye los registros eliminados suavemente al determinar la unicidad. Para excluir los registros eliminados suavemente de la comprobación de unicidad, puede invocar el método `withoutTrashed`:

```php
Rule::unique('users')->withoutTrashed();
```

Si su modelo utiliza un nombre de columna distinto de `deleted_at` para los registros eliminados suavemente, puede proporcionar el nombre de la columna al invocar el método `withoutTrashed`:

```php
Rule::unique('users')->withoutTrashed('was_deleted_at');
```

<a name="rule-uppercase"></a>
#### uppercase

El campo que se está validando debe estar en mayúsculas.

<a name="rule-url"></a>
#### url

El campo que se está validando debe ser una URL válida.

Si desea especificar los protocolos de URL que deben considerarse válidos, puede pasar los protocolos como parámetros de la regla de validación:

```php
'url' => ['url:http,https'],

'game' => ['url:minecraft,steam'],
```

Como alternativa, puede utilizar el método `Rule::url`, especificando los protocolos permitidos mediante el método `protocols`:

```php
'url' => [Rule::url()->protocols(['http', 'https'])],
```

<a name="rule-ulid"></a>
#### ulid

El campo que se está validando debe ser un [Universally Unique Lexicographically Sortable Identifier](https://github.com/ulid/spec) (ULID) válido.

<a name="rule-uuid"></a>
#### uuid

El campo que se está validando debe ser un identificador universalmente único (UUID) RFC 9562 válido (versión 1, 3, 4, 5, 6, 7 u 8).

También puede validar que el UUID indicado coincida con una especificación de UUID por versión:

```php
'uuid' => ['uuid:4']
```

Como alternativa, puede utilizar el método `Rule::uuid` y especificar la versión del UUID mediante el método `version`:

```php
'uuid' => [Rule::uuid()->version(4)],
```

<a name="conditionally-adding-rules"></a>
## Adición condicional de reglas

<a name="skipping-validation-when-fields-have-certain-values"></a>
#### Omisión de la validación cuando los campos tienen ciertos valores

En ocasiones puede desear no validar un campo determinado si otro campo tiene un valor determinado. Puede lograrlo utilizando la regla de validación `exclude_if`. En este ejemplo, los campos `appointment_date` y `doctor_name` no se validarán si el campo `has_appointment` tiene un valor de `false`:

```php
use Illuminate\Support\Facades\Validator;

$validator = Validator::make($data, [
    'has_appointment' => ['required', 'boolean'],
    'appointment_date' => ['exclude_if:has_appointment,false', 'required', 'date'],
    'doctor_name' => ['exclude_if:has_appointment,false', 'required', 'string'],
]);
```

Como alternativa, puede utilizar la regla `exclude_unless` para no validar un campo determinado a menos que otro campo tenga un valor determinado:

```php
$validator = Validator::make($data, [
    'has_appointment' => ['required', 'boolean'],
    'appointment_date' => ['exclude_unless:has_appointment,true', 'required', 'date'],
    'doctor_name' => ['exclude_unless:has_appointment,true', 'required', 'string'],
]);
```

<a name="validating-when-present"></a>
#### Validación cuando está presente

En algunas situaciones, puede desear ejecutar comprobaciones de validación en un campo **solo** si ese campo está presente en los datos que se están validando. Para lograrlo rápidamente, añada la regla `sometimes` a su lista de reglas:

```php
$validator = Validator::make($data, [
    'email' => ['sometimes', 'required', 'email'],
]);
```

En el ejemplo anterior, el campo `email` solo se validará si está presente en el arreglo `$data`.

> [!NOTE]
> Si intenta validar un campo que debe estar siempre presente pero puede estar vacío, consulte [esta nota sobre los campos opcionales](#a-note-on-optional-fields).

<a name="complex-conditional-validation"></a>
#### Validación condicional compleja

A veces puede desear añadir reglas de validación basadas en una lógica condicional más compleja. Por ejemplo, puede desear exigir un campo determinado solo si otro campo tiene un valor mayor que 100. O puede necesitar que dos campos tengan un valor determinado solo cuando otro campo está presente. Añadir estas reglas de validación no tiene por qué ser un engorro. En primer lugar, cree una instancia de `Validator` con sus _reglas estáticas_ que nunca cambian:

```php
use Illuminate\Support\Facades\Validator;

$validator = Validator::make($request->all(), [
    'email' => ['required', 'email'],
    'games' => ['required', 'integer', 'min:0'],
]);
```

Supongamos que nuestra aplicación web es para coleccionistas de juegos. Si un coleccionista de juegos se registra en nuestra aplicación y posee más de 100 juegos, queremos que explique por qué posee tantos juegos. Por ejemplo, quizás tenga una tienda de reventa de juegos, o simplemente le guste coleccionarlos. Para añadir condicionalmente este requisito, podemos utilizar el método `sometimes` de la instancia de `Validator`.

```php
use Illuminate\Support\Fluent;

$validator->sometimes('reason', ['required', 'max:500'], function (Fluent $input) {
    return $input->games >= 100;
});
```

El primer argumento que se pasa al método `sometimes` es el nombre del campo que estamos validando condicionalmente. El segundo argumento es una lista de las reglas que queremos añadir. Si la closure pasada como tercer argumento devuelve `true`, las reglas se añadirán. Este método hace que construir validaciones condicionales complejas sea muy fácil. Incluso puede añadir validaciones condicionales para varios campos a la vez:

```php
$validator->sometimes(['reason', 'cost'], 'required', function (Fluent $input) {
    return $input->games >= 100;
});
```

> [!NOTE]
> El parámetro `$input` que se pasa a su closure será una instancia de `Illuminate\Support\Fluent` y podrá utilizarse para acceder a su entrada y a los archivos que se están validando.

<a name="complex-conditional-array-validation"></a>
#### Validación condicional compleja de arreglos

A veces puede desear validar un campo basándose en otro campo del mismo arreglo anidado cuyo índice desconoce. En estas situaciones, puede permitir que su closure reciba un segundo argumento, que será el elemento individual actual del arreglo que se está validando:

```php
$input = [
    'channels' => [
        [
            'type' => 'email',
            'address' => 'abigail@example.com',
        ],
        [
            'type' => 'url',
            'address' => 'https://example.com',
        ],
    ],
];

$validator->sometimes('channels.*.address', 'email', function (Fluent $input, Fluent $item) {
    return $item->type === 'email';
});

$validator->sometimes('channels.*.address', 'url', function (Fluent $input, Fluent $item) {
    return $item->type !== 'email';
});
```

Al igual que el parámetro `$input` pasado a la closure, el parámetro `$item` es una instancia de `Illuminate\Support\Fluent` cuando los datos del atributo son un arreglo; en caso contrario, es una cadena.

<a name="validating-arrays"></a>
## Validación de arreglos

Como se analizó en la [documentación de la regla de validación array](#rule-array), la regla `array` acepta una lista de claves de arreglo permitidas. Si hay claves adicionales presentes dentro del arreglo, la validación fallará:

```php
use Illuminate\Support\Facades\Validator;

$input = [
    'user' => [
        'name' => 'Taylor Otwell',
        'username' => 'taylorotwell',
        'admin' => true,
    ],
];

Validator::make($input, [
    'user' => ['array:name,username'],
]);
```

En general, siempre debe especificar las claves de arreglo que tienen permitido estar presentes dentro de su arreglo. De lo contrario, los métodos `validate` y `validated` del validador devolverán todos los datos validados, incluido el arreglo y todas sus claves, incluso si esas claves no fueron validadas por otras reglas de validación de arreglos anidados.

<a name="validating-nested-array-input"></a>
### Validación de la entrada de arreglos anidados

Validar campos de entrada de formulario basados en arreglos anidados no tiene por qué ser un engorro. Puede utilizar la "notación de puntos" para validar atributos dentro de un arreglo. Por ejemplo, si la solicitud HTTP entrante contiene un campo `photos[profile]`, puede validarlo de la siguiente manera:

```php
use Illuminate\Support\Facades\Validator;

$validator = Validator::make($request->all(), [
    'photos.profile' => ['required', 'image'],
]);
```

También puede validar cada elemento de un arreglo. Por ejemplo, para validar que cada correo electrónico de un campo de entrada de arreglo determinado sea único, puede hacer lo siguiente:

```php
$validator = Validator::make($request->all(), [
    'users.*.email' => ['email', 'unique:users'],
    'users.*.first_name' => ['required_with:users.*.last_name'],
]);
```

Asimismo, puede utilizar el carácter `*` al especificar [mensajes de validación personalizados en sus archivos de idioma](#custom-messages-for-specific-attributes), lo que hace que sea muy fácil utilizar un solo mensaje de validación para campos basados en arreglos:

```php
'custom' => [
    'users.*.email' => [
        'unique' => 'Each user must have a unique email address',
    ]
],
```

<a name="accessing-nested-array-data"></a>
#### Acceso a los datos de arreglos anidados

A veces puede necesitar acceder al valor de un elemento determinado de un arreglo anidado al asignar reglas de validación al atributo. Puede lograrlo utilizando el método `Rule::forEach`. El método `forEach` acepta una closure que se invocará en cada iteración del atributo de arreglo que se está validando y recibirá el valor del atributo y el nombre de atributo explícito y completamente expandido. La closure debe devolver un arreglo de reglas que asignar al elemento del arreglo:

```php
use App\Rules\HasPermission;
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;

$validator = Validator::make($request->all(), [
    'companies.*.id' => Rule::forEach(function (string|null $value, string $attribute) {
        return [
            Rule::exists(Company::class, 'id'),
            new HasPermission('manage-company', $value),
        ];
    }),
]);
```

<a name="error-message-indexes-and-positions"></a>
### Índices y posiciones de los mensajes de error

Al validar arreglos, puede desear referenciar el índice o la posición de un elemento determinado que falló la validación dentro del mensaje de error mostrado por su aplicación. Para lograrlo, puede incluir los marcadores de posición `:index` (desde `0`), `:position` (desde `1`) o `:ordinal-position` (desde `1st`) dentro de su [mensaje de validación personalizado](#manual-customizing-the-error-messages):

```php
use Illuminate\Support\Facades\Validator;

$input = [
    'photos' => [
        [
            'name' => 'BeachVacation.jpg',
            'description' => 'A photo of my beach vacation!',
        ],
        [
            'name' => 'GrandCanyon.jpg',
            'description' => '',
        ],
    ],
];

Validator::validate($input, [
    'photos.*.description' => ['required'],
], [
    'photos.*.description.required' => 'Please describe photo #:position.',
]);
```

Dado el ejemplo anterior, la validación fallará y al usuario se le presentará el siguiente error: _"Please describe photo #2."_

Si es necesario, puede referenciar índices y posiciones más profundamente anidados mediante `second-index`, `second-position`, `third-index`, `third-position`, etc.

```php
'photos.*.attributes.*.string' => 'Invalid attribute for photo #:second-position.',
```

<a name="validating-files"></a>
## Validación de archivos

Laravel proporciona una variedad de reglas de validación que pueden utilizarse para validar archivos subidos, como `mimes`, `image`, `min` y `max`. Aunque puede especificar estas reglas individualmente al validar archivos, Laravel también ofrece un constructor fluido de reglas de validación de archivos que puede resultarle conveniente:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rules\File;

Validator::validate($input, [
    'attachment' => [
        'required',
        File::types(['mp3', 'wav'])
            ->min(1024)
            ->max(12 * 1024),
    ],
]);
```

<a name="validating-files-file-types"></a>
#### Validación de tipos de archivo

Aunque solo necesita especificar las extensiones al invocar el método `types`, este método en realidad valida el tipo MIME del archivo leyendo el contenido del archivo y adivinando su tipo MIME. En la siguiente ubicación puede encontrarse una lista completa de tipos MIME y sus extensiones correspondientes:

[https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types](https://svn.apache.org/repos/asf/httpd/httpd/trunk/docs/conf/mime.types)

<a name="validating-files-file-sizes"></a>
#### Validación de tamaños de archivo

Para mayor comodidad, los tamaños mínimo y máximo de archivo pueden especificarse como una cadena con un sufijo que indica las unidades de tamaño del archivo. Se admiten los sufijos `kb`, `mb`, `gb` y `tb`:

```php
File::types(['mp3', 'wav'])
    ->min('1kb')
    ->max('10mb');
```

<a name="validating-files-image-files"></a>
#### Validación de archivos de imagen

Si su aplicación acepta imágenes subidas por sus usuarios, puede utilizar el método constructor de la regla `File`, `image`, para asegurar que el archivo que se está validando es una imagen (jpg, jpeg, png, bmp, gif, webp, avif, heic o heif).

Además, la regla `dimensions` puede utilizarse para limitar las dimensiones de la imagen:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rule;
use Illuminate\Validation\Rules\File;

Validator::validate($input, [
    'photo' => [
        'required',
        File::image()
            ->min(1024)
            ->max(12 * 1024)
            ->dimensions(Rule::dimensions()->maxWidth(1000)->maxHeight(500)),
    ],
]);
```

> [!NOTE]
> Puede encontrarse más información sobre la validación de dimensiones de imagen en la [documentación de la regla dimensions](#rule-dimensions).

> [!WARNING]
> De forma predeterminada, la regla `image` no permite archivos SVG debido a la posibilidad de vulnerabilidades XSS. Si necesita permitir archivos SVG, puede pasar `allowSvg: true` a la regla `image`: `File::image(allowSvg: true)`.

<a name="validating-files-image-dimensions"></a>
#### Validación de dimensiones de imagen

También puede validar las dimensiones de una imagen. Por ejemplo, para validar que una imagen subida tenga al menos 1000 píxeles de ancho y 500 píxeles de alto, puede utilizar la regla `dimensions`:

```php
use Illuminate\Validation\Rule;
use Illuminate\Validation\Rules\File;

File::image()->dimensions(
    Rule::dimensions()
        ->maxWidth(1000)
        ->maxHeight(500)
);
```

> [!NOTE]
> Puede encontrarse más información sobre la validación de dimensiones de imagen en la [documentación de la regla dimensions](#rule-dimensions).

<a name="validating-passwords"></a>
## Validación de contraseñas

Para asegurar que las contraseñas tengan un nivel adecuado de complejidad, puede utilizar el objeto de regla `Password` de Laravel:

```php
use Illuminate\Support\Facades\Validator;
use Illuminate\Validation\Rules\Password;

$validator = Validator::make($request->all(), [
    'password' => ['required', 'confirmed', Password::min(8)],
]);
```

El objeto de regla `Password` le permite personalizar fácilmente los requisitos de complejidad de las contraseñas de su aplicación, como especificar que las contraseñas requieran al menos una letra, un número, un símbolo o caracteres con mayúsculas y minúsculas mezcladas:

```php
// Require at least 8 characters...
Password::min(8);

// Require at most 256 characters...
Password::min(16)->max(256);

// Require at least one letter...
Password::min(8)->letters();

// Require at least one uppercase and one lowercase letter...
Password::min(8)->mixedCase();

// Require at least one number...
Password::min(8)->numbers();

// Require at least one symbol...
Password::min(8)->symbols();
```

Además, puede asegurar que una contraseña no haya sido comprometida en una filtración pública de datos de contraseñas utilizando el método `uncompromised`:

```php
Password::min(8)->uncompromised();
```

Internamente, el objeto de regla `Password` utiliza el modelo de [k-Anonymity](https://en.wikipedia.org/wiki/K-anonymity) para determinar si una contraseña se ha filtrado a través del servicio [haveibeenpwned.com](https://haveibeenpwned.com) sin sacrificar la privacidad ni la seguridad del usuario.

De forma predeterminada, si una contraseña aparece al menos una vez en una filtración de datos, se considerará comprometida. Puede personalizar este umbral utilizando el primer argumento del método `uncompromised`:

```php
// Ensure the password appears no more than 3 times in the same data leak...
Password::min(8)->uncompromised(3);
```

Por supuesto, puede encadenar todos los métodos de los ejemplos anteriores:

```php
Password::min(8)
    ->max(256)
    ->letters()
    ->mixedCase()
    ->numbers()
    ->symbols()
    ->uncompromised();
```

Puede convertir un objeto de regla `Password` en una cadena adecuada para el atributo HTML `passwordrules` utilizando el método `toPasswordRulesString`:

```blade
<input
    type="password"
    name="password"
    autocomplete="new-password"
    passwordrules="{{ Password::defaults()->toPasswordRulesString() }}"
/>
```

<a name="defining-default-password-rules"></a>
#### Definición de reglas predeterminadas para contraseñas

Puede resultarle conveniente especificar las reglas de validación predeterminadas para las contraseñas en una única ubicación de su aplicación. Puede lograrlo fácilmente utilizando el método `Password::defaults`, que acepta una closure. La closure dada al método `defaults` debe devolver la configuración predeterminada de la regla Password. Normalmente, la regla `defaults` debe llamarse dentro del método `boot` de uno de los proveedores de servicios de su aplicación:

```php
use Illuminate\Validation\Rules\Password;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Password::defaults(function () {
        $rule = Password::min(8);

        return $this->app->isProduction()
            ? $rule->mixedCase()->uncompromised()
            : $rule;
    });
}
```

A continuación, cuando desee aplicar las reglas predeterminadas a una contraseña determinada que se está validando, puede invocar el método `defaults` sin argumentos:

```php
'password' => ['required', Password::defaults()],
```

En ocasiones, puede desear adjuntar reglas de validación adicionales a sus reglas predeterminadas de validación de contraseñas. Puede utilizar el método `rules` para lograrlo:

```php
use App\Rules\ZxcvbnRule;

Password::defaults(function () {
    $rule = Password::min(8)->rules([new ZxcvbnRule]);

    // ...
});
```

<a name="deriving-rules-from-json-schemas"></a>
## Derivación de reglas a partir de esquemas JSON

Si su aplicación describe esquemas de datos utilizando el constructor [JSON Schema](/docs/{{version}}/ai-sdk#tools) de Laravel o definiciones JSON Schema sin procesar (como las entradas de herramientas en [Laravel MCP](/docs/{{version}}/mcp#tool-input-schemas)), puede utilizar el método `JsonSchema::rules` para derivar automáticamente reglas de validación de Laravel a partir de un esquema de objeto:

```php
use Illuminate\JsonSchema\JsonSchema;
use Illuminate\Support\Facades\Validator;

$schema = JsonSchema::object(fn ($s) => [
    'name' => $s->string()->max(50)->required(),
    'age' => $s->integer()->min(18),
    'role' => $s->string()->enum(['admin', 'user'])->required(),
]);

$validator = Validator::make($request->all(), JsonSchema::rules($schema));
```

El método `JsonSchema::rules` también acepta un arreglo JSON Schema sin procesar:

```php
use Illuminate\JsonSchema\JsonSchema;

$rules = JsonSchema::rules([
    'type' => 'object',
    'properties' => [
        'email' => ['type' => 'string', 'format' => 'email'],
    ],
    'required' => ['email'],
]);

// ['email' => ['required', 'string', 'email']]
```

Puede utilizar las reglas derivadas en cualquier lugar donde Laravel acepte reglas de validación, incluido dentro del método `rules` de su [solicitud de formulario](#creating-form-requests):

```php
use Illuminate\Foundation\Http\FormRequest;
use Illuminate\JsonSchema\JsonSchema;

class StoreUserRequest extends FormRequest
{
    /**
     * Obtener las reglas de validación que se aplican a la solicitud
     *
     * @return array<string, \Illuminate\Contracts\Validation\ValidationRule|array<mixed>|string>
     */
    public function rules(): array
    {
        return JsonSchema::rules(JsonSchema::object(fn ($s) => [
            'name' => $s->string()->max(50)->required(),
            'email' => $s->string()->email()->required(),
        ]));
    }
}
```

<a name="custom-validation-rules"></a>
## Reglas de validación personalizadas

<a name="using-rule-objects"></a>
### Uso de objetos de regla

Laravel proporciona una variedad de reglas de validación útiles; sin embargo, puede que desee especificar algunas propias. Un método para registrar reglas de validación personalizadas es utilizar objetos de regla. Para generar un nuevo objeto de regla, puede utilizar el comando de Artisan `make:rule`. Utilicemos este comando para generar una regla que verifica que una cadena está en mayúsculas. Laravel colocará la nueva regla en el directorio `app/Rules`. Si este directorio no existe, Laravel lo creará cuando ejecute el comando de Artisan para crear su regla:

```shell
php artisan make:rule Uppercase
```

Una vez creada la regla, estamos listos para definir su comportamiento. Un objeto de regla contiene un único método: `validate`. Este método recibe el nombre del atributo, su valor y un callback que debe invocarse en caso de fallo con el mensaje de error de validación:

```php
<?php

namespace App\Rules;

use Closure;
use Illuminate\Contracts\Validation\ValidationRule;

class Uppercase implements ValidationRule
{
    /**
     * Run the validation rule.
     */
    public function validate(string $attribute, mixed $value, Closure $fail): void
    {
        if (strtoupper($value) !== $value) {
            $fail('The :attribute must be uppercase.');
        }
    }
}
```

Una vez definida la regla, puede adjuntarla a un validador pasando una instancia del objeto de regla junto con sus demás reglas de validación:

```php
use App\Rules\Uppercase;

$request->validate([
    'name' => ['required', 'string', new Uppercase],
]);
```

#### Traducción de mensajes de validación

En lugar de proporcionar un mensaje de error literal a la closure `$fail`, también puede proporcionar una [clave de cadena de traducción](/docs/{{version}}/localization) e indicar a Laravel que traduzca el mensaje de error:

```php
if (strtoupper($value) !== $value) {
    $fail('validation.uppercase')->translate();
}
```

Si es necesario, puede proporcionar reemplazos de marcadores de posición y el idioma preferido como primer y segundo argumento al método `translate`:

```php
$fail('validation.location')->translate([
    'value' => $this->value,
], 'fr');
```

#### Acceso a datos adicionales

Si su clase de regla de validación personalizada necesita acceder a todos los demás datos que se están validando, su clase de regla puede implementar la interfaz `Illuminate\Contracts\Validation\DataAwareRule`. Esta interfaz requiere que su clase defina un método `setData`. Laravel invocará automáticamente este método (antes de que proceda la validación) con todos los datos que se están validando:

```php
<?php

namespace App\Rules;

use Illuminate\Contracts\Validation\DataAwareRule;
use Illuminate\Contracts\Validation\ValidationRule;

class Uppercase implements DataAwareRule, ValidationRule
{
    /**
     * All of the data under validation.
     *
     * @var array<string, mixed>
     */
    protected $data = [];

    // ...

    /**
     * Establecer los datos que se están validando
     *
     * @param  array<string, mixed>  $data
     */
    public function setData(array $data): static
    {
        $this->data = $data;

        return $this;
    }
}
```

O, si su regla de validación requiere acceso a la instancia de validador que realiza la validación, puede implementar la interfaz `ValidatorAwareRule`:

```php
<?php

namespace App\Rules;

use Illuminate\Contracts\Validation\ValidationRule;
use Illuminate\Contracts\Validation\ValidatorAwareRule;
use Illuminate\Validation\Validator;

class Uppercase implements ValidationRule, ValidatorAwareRule
{
    /**
     * The validator instance.
     *
     * @var \Illuminate\Validation\Validator
     */
    protected $validator;

    // ...

    /**
     * Establecer el validador actual
     */
    public function setValidator(Validator $validator): static
    {
        $this->validator = $validator;

        return $this;
    }
}
```

<a name="using-closures"></a>
### Uso de closures

Si solo necesita la funcionalidad de una regla personalizada una vez en toda su aplicación, puede utilizar una closure en lugar de un objeto de regla. La closure recibe el nombre del atributo, el valor del atributo y un callback `$fail` que debe llamarse si falla la validación:

```php
use Illuminate\Support\Facades\Validator;
use Closure;

$validator = Validator::make($request->all(), [
    'title' => [
        'required',
        'max:255',
        function (string $attribute, mixed $value, Closure $fail) {
            if ($value === 'foo') {
                $fail("The {$attribute} is invalid.");
            }
        },
    ],
]);
```

<a name="implicit-rules"></a>
### Reglas implícitas

De forma predeterminada, cuando un atributo que se está validando no está presente o contiene una cadena vacía, las reglas de validación normales, incluidas las reglas personalizadas, no se ejecutan. Por ejemplo, la regla [unique](#rule-unique) no se ejecutará contra una cadena vacía:

```php
use Illuminate\Support\Facades\Validator;

$rules = ['name' => ['unique:users,name']];

$input = ['name' => ''];

Validator::make($input, $rules)->passes(); // true
```

Para que una regla personalizada se ejecute incluso cuando un atributo está vacío, la regla debe implicar que el atributo es obligatorio. Para generar rápidamente un nuevo objeto de regla implícita, puede utilizar el comando de Artisan `make:rule` con la opción `--implicit`:

```shell
php artisan make:rule Uppercase --implicit
```

> [!WARNING]
> Una regla "implícita" solo _implica_ que el atributo es obligatorio. Si realmente invalida un atributo ausente o vacío depende de usted.
