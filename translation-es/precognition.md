# Precognition

- [Introducción](#introduction)
- [Validación en vivo](#live-validation)
    - [Uso de Vue](#using-vue)
    - [Uso de React](#using-react)
    - [Uso de Alpine y Blade](#using-alpine)
    - [Configuración de Axios](#configuring-axios)
- [Validación de arreglos](#validating-arrays)
- [Personalización de reglas de validación](#customizing-validation-rules)
- [Manejo de la subida de archivos](#handling-file-uploads)
- [Gestión de efectos secundarios](#managing-side-effects)
- [Pruebas](#testing)

<a name="introduction"></a>
## Introducción

Laravel Precognition te permite anticipar el resultado de una solicitud HTTP futura. Uno de los casos de uso principales de Precognition es la capacidad de proporcionar validación "en vivo" para tu aplicación JavaScript de frontend sin tener que duplicar las reglas de validación del backend de tu aplicación.

Cuando Laravel recibe una "solicitud precognitiva", ejecutará todo el middleware de la ruta y resolverá las dependencias del controlador de la ruta, incluida la validación de las [solicitudes de formulario](/docs/{{version}}/validation#form-request-validation), pero no ejecutará realmente el método del controlador de la ruta.

> [!NOTE]
> A partir de Inertia 2.3, el soporte de Precognition está integrado. Consulta la [documentación de Inertia Forms](https://inertiajs.com/forms) para obtener más información. Las versiones anteriores de Inertia requieren Precognition 0.x.

<a name="live-validation"></a>
## Validación en vivo

<a name="using-vue"></a>
### Uso de Vue

Usando Laravel Precognition, puedes ofrecer experiencias de validación en vivo a tus usuarios sin tener que duplicar tus reglas de validación en tu aplicación Vue de frontend. Para ilustrar cómo funciona, creemos un formulario para crear nuevos usuarios en nuestra aplicación.

Primero, para habilitar Precognition en una ruta, el middleware `HandlePrecognitiveRequests` debe agregarse a la definición de la ruta. También debes crear una [solicitud de formulario](/docs/{{version}}/validation#form-request-validation) para contener las reglas de validación de la ruta:

```php
use App\Http\Requests\StoreUserRequest;
use Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests;

Route::post('/users', function (StoreUserRequest $request) {
    // ...
})->middleware([HandlePrecognitiveRequests::class]);
```

A continuación, debes instalar las funciones auxiliares de frontend de Laravel Precognition para Vue mediante NPM:

```shell
npm install laravel-precognition-vue
```

Con el paquete de Laravel Precognition instalado, ahora puedes crear un objeto de formulario usando la función `useForm` de Precognition, proporcionando el método HTTP (`post`), la URL de destino (`/users`) y los datos iniciales del formulario.

Luego, para habilitar la validación en vivo, invoca el método `validate` del formulario en el evento `change` de cada entrada, proporcionando el nombre de la entrada:

```vue
<script setup>
import { useForm } from 'laravel-precognition-vue';

const form = useForm('post', '/users', {
    name: '',
    email: '',
});

const submit = () => form.submit();
</script>

<template>
    <form @submit.prevent="submit">
        <label for="name">Name</label>
        <input
            id="name"
            v-model="form.name"
            @change="form.validate('name')"
        />
        <div v-if="form.invalid('name')">
            {{ form.errors.name }}
        </div>

        <label for="email">Email</label>
        <input
            id="email"
            type="email"
            v-model="form.email"
            @change="form.validate('email')"
        />
        <div v-if="form.invalid('email')">
            {{ form.errors.email }}
        </div>

        <button :disabled="form.processing">
            Create User
        </button>
    </form>
</template>
```

Ahora, a medida que el usuario completa el formulario, Precognition proporcionará resultados de validación en vivo basados en las reglas de validación de la solicitud de formulario de la ruta. Cuando se cambian las entradas del formulario, se enviará una solicitud de validación "precognitiva" con debounce a tu aplicación Laravel. Puedes configurar el tiempo de espera del debounce llamando a la función `setValidationTimeout` del formulario:

```js
form.setValidationTimeout(3000);
```

Cuando una solicitud de validación está en curso, la propiedad `validating` del formulario será `true`:

```html
<div v-if="form.validating">
    Validating...
</div>
```

Cualquier error de validación devuelto durante una solicitud de validación o el envío de un formulario completará automáticamente el objeto `errors` del formulario:

```html
<div v-if="form.invalid('email')">
    {{ form.errors.email }}
</div>
```

Puedes determinar si el formulario tiene errores usando la propiedad `hasErrors` del formulario:

```html
<div v-if="form.hasErrors">
    <!-- ... -->
</div>
```

También puedes determinar si una entrada ha superado o no la validación pasando el nombre de la entrada a las funciones `valid` e `invalid` del formulario, respectivamente:

```html
<span v-if="form.valid('email')">
    ✅
</span>

<span v-else-if="form.invalid('email')">
    ❌
</span>
```

> [!WARNING]
> Una entrada de formulario solo aparecerá como válida o inválida una vez que haya cambiado y se haya recibido una respuesta de validación.

Si estás validando un subconjunto de las entradas de un formulario con Precognition, puede ser útil borrar los errores manualmente. Puedes usar la función `forgetError` del formulario para lograrlo:

```html
<input
    id="avatar"
    type="file"
    @change="(e) => {
        form.avatar = e.target.files[0]

        form.forgetError('avatar')
    }"
>
```

Como hemos visto, puedes engancharte al evento `change` de una entrada y validar entradas individuales a medida que el usuario interactúa con ellas; sin embargo, es posible que necesites validar entradas con las que el usuario aún no ha interactuado. Esto es común al crear un "wizard", donde quieres validar todas las entradas visibles, haya interactuado el usuario con ellas o no, antes de pasar al siguiente paso.

Para hacer esto con Precognition, debes llamar al método `validate` pasando los nombres de los campos que deseas validar a la clave de configuración `only`. Puedes manejar el resultado de la validación con las devoluciones de llamada `onSuccess` o `onValidationError`:

```html
<button
    type="button"
    @click="form.validate({
        only: ['name', 'email', 'phone'],
        onSuccess: (response) => nextStep(),
        onValidationError: (response) => /* ... */,
    })"
>Next Step</button>
```

Por supuesto, también puedes ejecutar código en respuesta a la respuesta del envío del formulario. La función `submit` del formulario devuelve una promesa de solicitud de Axios. Esto proporciona una forma conveniente de acceder a la carga útil de la respuesta, restablecer las entradas del formulario tras un envío correcto o manejar una solicitud fallida:

```js
const submit = () => form.submit()
    .then(response => {
        form.reset();

        alert('User created.');
    })
    .catch(error => {
        alert('An error occurred.');
    });
```

Puedes determinar si una solicitud de envío de formulario está en curso inspeccionando la propiedad `processing` del formulario:

```html
<button :disabled="form.processing">
    Submit
</button>
```

<a name="using-react"></a>
### Uso de React

Usando Laravel Precognition, puedes ofrecer experiencias de validación en vivo a tus usuarios sin tener que duplicar tus reglas de validación en tu aplicación React de frontend. Para ilustrar cómo funciona, creemos un formulario para crear nuevos usuarios en nuestra aplicación.

Primero, para habilitar Precognition en una ruta, el middleware `HandlePrecognitiveRequests` debe agregarse a la definición de la ruta. También debes crear una [solicitud de formulario](/docs/{{version}}/validation#form-request-validation) para contener las reglas de validación de la ruta:

```php
use App\Http\Requests\StoreUserRequest;
use Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests;

Route::post('/users', function (StoreUserRequest $request) {
    // ...
})->middleware([HandlePrecognitiveRequests::class]);
```

A continuación, debes instalar los helpers de frontend de Laravel Precognition para React mediante NPM:

```shell
npm install laravel-precognition-react
```

Con el paquete de Laravel Precognition instalado, ahora puedes crear un objeto de formulario usando la función `useForm` de Precognition, proporcionando el método HTTP (`post`), la URL de destino (`/users`) y los datos iniciales del formulario.

Para habilitar la validación en vivo, debes escuchar los eventos `change` y `blur` de cada entrada. En el controlador del evento `change`, debes establecer los datos del formulario con la función `setData`, pasando el nombre de la entrada y su nuevo valor. Luego, en el controlador del evento `blur`, invoca el método `validate` del formulario, proporcionando el nombre de la entrada:

```jsx
import { useForm } from 'laravel-precognition-react';

export default function Form() {
    const form = useForm('post', '/users', {
        name: '',
        email: '',
    });

    const submit = (e) => {
        e.preventDefault();

        form.submit();
    };

    return (
        <form onSubmit={submit}>
            <label htmlFor="name">Name</label>
            <input
                id="name"
                value={form.data.name}
                onChange={(e) => form.setData('name', e.target.value)}
                onBlur={() => form.validate('name')}
            />
            {form.invalid('name') && <div>{form.errors.name}</div>}

            <label htmlFor="email">Email</label>
            <input
                id="email"
                value={form.data.email}
                onChange={(e) => form.setData('email', e.target.value)}
                onBlur={() => form.validate('email')}
            />
            {form.invalid('email') && <div>{form.errors.email}</div>}

            <button disabled={form.processing}>
                Create User
            </button>
        </form>
    );
};
```

Ahora, a medida que el usuario completa el formulario, Precognition proporcionará resultados de validación en vivo basados en las reglas de validación de la solicitud de formulario de la ruta. Cuando se cambian las entradas del formulario, se enviará una solicitud de validación "precognitiva" con debounce a tu aplicación Laravel. Puedes configurar el tiempo de espera del debounce llamando a la función `setValidationTimeout` del formulario:

```js
form.setValidationTimeout(3000);
```

Cuando una solicitud de validación está en curso, la propiedad `validating` del formulario será `true`:

```jsx
{form.validating && <div>Validating...</div>}
```

Cualquier error de validación devuelto durante una solicitud de validación o el envío de un formulario completará automáticamente el objeto `errors` del formulario:

```jsx
{form.invalid('email') && <div>{form.errors.email}</div>}
```

Puedes determinar si el formulario tiene errores usando la propiedad `hasErrors` del formulario:

```jsx
{form.hasErrors && <div><!-- ... --></div>}
```

También puedes determinar si una entrada ha superado o no la validación pasando el nombre de la entrada a las funciones `valid` e `invalid` del formulario, respectivamente:

```jsx
{form.valid('email') && <span>✅</span>}

{form.invalid('email') && <span>❌</span>}
```

> [!WARNING]
> Una entrada de formulario solo aparecerá como válida o inválida una vez que haya cambiado y se haya recibido una respuesta de validación.

Si estás validando un subconjunto de las entradas de un formulario con Precognition, puede ser útil borrar los errores manualmente. Puedes usar la función `forgetError` del formulario para lograrlo:

```jsx
<input
    id="avatar"
    type="file"
    onChange={(e) => {
        form.setData('avatar', e.target.files[0]);

        form.forgetError('avatar');
    }}
>
```

Como hemos visto, puedes engancharte al evento `blur` de una entrada y validar entradas individuales a medida que el usuario interactúa con ellas; sin embargo, es posible que necesites validar entradas con las que el usuario aún no ha interactuado. Esto es común al crear un "wizard", donde quieres validar todas las entradas visibles, haya interactuado el usuario con ellas o no, antes de pasar al siguiente paso.

Para hacer esto con Precognition, debes llamar al método `validate` pasando los nombres de los campos que deseas validar a la clave de configuración `only`. Puedes manejar el resultado de la validación con las devoluciones de llamada `onSuccess` o `onValidationError`:

```jsx
<button
    type="button"
    onClick={() => form.validate({
        only: ['name', 'email', 'phone'],
        onSuccess: (response) => nextStep(),
        onValidationError: (response) => /* ... */,
    })}
>Next Step</button>
```

Por supuesto, también puedes ejecutar código en respuesta a la respuesta del envío del formulario. La función `submit` del formulario devuelve una promesa de solicitud de Axios. Esto proporciona una forma conveniente de acceder a la carga útil de la respuesta, restablecer las entradas del formulario tras un envío correcto o manejar una solicitud fallida:

```js
const submit = (e) => {
    e.preventDefault();

    form.submit()
        .then(response => {
            form.reset();

            alert('User created.');
        })
        .catch(error => {
            alert('An error occurred.');
        });
};
```

Puedes determinar si una solicitud de envío de formulario está en curso inspeccionando la propiedad `processing` del formulario:

```html
<button disabled={form.processing}>
    Submit
</button>
```

<a name="using-alpine"></a>
### Uso de Alpine y Blade

Usando Laravel Precognition, puedes ofrecer experiencias de validación en vivo a tus usuarios sin tener que duplicar tus reglas de validación en tu aplicación Alpine de frontend. Para ilustrar cómo funciona, creemos un formulario para crear nuevos usuarios en nuestra aplicación.

Primero, para habilitar Precognition en una ruta, el middleware `HandlePrecognitiveRequests` debe agregarse a la definición de la ruta. También debes crear una [solicitud de formulario](/docs/{{version}}/validation#form-request-validation) para contener las reglas de validación de la ruta:

```php
use App\Http\Requests\CreateUserRequest;
use Illuminate\Foundation\Http\Middleware\HandlePrecognitiveRequests;

Route::post('/users', function (CreateUserRequest $request) {
    // ...
})->middleware([HandlePrecognitiveRequests::class]);
```

A continuación, debes instalar los helpers de frontend de Laravel Precognition para Alpine mediante NPM:

```shell
npm install laravel-precognition-alpine
```

Luego, registra el complemento de Precognition con Alpine en el archivo `resources/js/app.js`:

```js
import Alpine from 'alpinejs';
import Precognition from 'laravel-precognition-alpine';

window.Alpine = Alpine;

Alpine.plugin(Precognition);
Alpine.start();
```

Con el paquete de Laravel Precognition instalado y registrado, ahora puedes crear un objeto de formulario usando la "magia" `$form` de Precognition, proporcionando el método HTTP (`post`), la URL de destino (`/users`) y los datos iniciales del formulario.

Para habilitar la validación en vivo, debes vincular los datos del formulario a su entrada correspondiente y luego escuchar el evento `change` de cada entrada. En el controlador del evento `change`, debes invocar el método `validate` del formulario, proporcionando el nombre de la entrada:

```html
<form x-data="{
    form: $form('post', '/register', {
        name: '',
        email: '',
    }),
}">
    @csrf
    <label for="name">Name</label>
    <input
        id="name"
        name="name"
        x-model="form.name"
        @change="form.validate('name')"
    />
    <template x-if="form.invalid('name')">
        <div x-text="form.errors.name"></div>
    </template>

    <label for="email">Email</label>
    <input
        id="email"
        name="email"
        x-model="form.email"
        @change="form.validate('email')"
    />
    <template x-if="form.invalid('email')">
        <div x-text="form.errors.email"></div>
    </template>

    <button :disabled="form.processing">
        Create User
    </button>
</form>
```

Ahora, a medida que el usuario completa el formulario, Precognition proporcionará resultados de validación en vivo basados en las reglas de validación de la solicitud de formulario de la ruta. Cuando se cambian las entradas del formulario, se enviará una solicitud de validación "precognitiva" con debounce a tu aplicación Laravel. Puedes configurar el tiempo de espera del debounce llamando a la función `setValidationTimeout` del formulario:

```js
form.setValidationTimeout(3000);
```

Cuando una solicitud de validación está en curso, la propiedad `validating` del formulario será `true`:

```html
<template x-if="form.validating">
    <div>Validating...</div>
</template>
```

Cualquier error de validación devuelto durante una solicitud de validación o el envío de un formulario completará automáticamente el objeto `errors` del formulario:

```html
<template x-if="form.invalid('email')">
    <div x-text="form.errors.email"></div>
</template>
```

Puedes determinar si el formulario tiene errores usando la propiedad `hasErrors` del formulario:

```html
<template x-if="form.hasErrors">
    <div><!-- ... --></div>
</template>
```

También puedes determinar si una entrada ha superado o no la validación pasando el nombre de la entrada a las funciones `valid` e `invalid` del formulario, respectivamente:

```html
<template x-if="form.valid('email')">
    <span>✅</span>
</template>

<template x-if="form.invalid('email')">
    <span>❌</span>
</template>
```

> [!WARNING]
> Una entrada de formulario solo aparecerá como válida o inválida una vez que haya cambiado y se haya recibido una respuesta de validación.

Como hemos visto, puedes engancharte al evento `change` de una entrada y validar entradas individuales a medida que el usuario interactúa con ellas; sin embargo, es posible que necesites validar entradas con las que el usuario aún no ha interactuado. Esto es común al crear un "wizard", donde quieres validar todas las entradas visibles, haya interactuado el usuario con ellas o no, antes de pasar al siguiente paso.

Para hacer esto con Precognition, debes llamar al método `validate` pasando los nombres de los campos que deseas validar a la clave de configuración `only`. Puedes manejar el resultado de la validación con las devoluciones de llamada `onSuccess` o `onValidationError`:

```html
<button
    type="button"
    @click="form.validate({
        only: ['name', 'email', 'phone'],
        onSuccess: (response) => nextStep(),
        onValidationError: (response) => /* ... */,
    })"
>Next Step</button>
```

Puedes determinar si una solicitud de envío de formulario está en curso inspeccionando la propiedad `processing` del formulario:

```html
<button :disabled="form.processing">
    Submit
</button>
```

<a name="repopulating-old-form-data"></a>
#### Repoblación de datos anteriores del formulario

En el ejemplo de creación de usuarios analizado anteriormente, estamos usando Precognition para realizar la validación en vivo; sin embargo, estamos realizando un envío tradicional del formulario en el servidor. Por lo tanto, el formulario debe completarse con cualquier entrada "old" y los errores de validación devueltos desde el envío del formulario en el servidor:

```html
<form x-data="{
    form: $form('post', '/register', {
        name: '{{ old('name') }}',
        email: '{{ old('email') }}',
    }).setErrors({{ Js::from($errors->messages()) }}),
}">
```

Como alternativa, si deseas enviar el formulario mediante XHR, puedes usar la función `submit` del formulario, que devuelve una promesa de solicitud de Axios:

```html
<form
    x-data="{
        form: $form('post', '/register', {
            name: '',
            email: '',
        }),
        submit() {
            this.form.submit()
                .then(response => {
                    this.form.reset();

                    alert('User created.')
                })
                .catch(error => {
                    alert('An error occurred.');
                });
        },
    }"
    @submit.prevent="submit"
>
```

<a name="configuring-axios"></a>
### Configuración de Axios

Las bibliotecas de validación de Precognition usan el cliente HTTP [Axios](https://github.com/axios/axios) para enviar solicitudes al backend de tu aplicación. Por comodidad, la instancia de Axios puede personalizarse si tu aplicación lo requiere. Por ejemplo, al usar la biblioteca `laravel-precognition-vue`, puedes agregar encabezados de solicitud adicionales a cada solicitud saliente en el archivo `resources/js/app.js` de tu aplicación:

```js
import { client } from 'laravel-precognition-vue';

client.axios().defaults.headers.common['Authorization'] = authToken;
```

O, si ya tienes una instancia de Axios configurada para tu aplicación, puedes indicarle a Precognition que use esa instancia en su lugar:

```js
import Axios from 'axios';
import { client } from 'laravel-precognition-vue';

window.axios = Axios.create()
window.axios.defaults.headers.common['Authorization'] = authToken;

client.use(window.axios)
```

<a name="validating-arrays"></a>
## Validación de arreglos

Puedes usar comodines para validar campos dentro de arreglos u objetos anidados. Cada `*` coincide con un único segmento de ruta:

```js
// Validate email for all users in an array...
form.validate('users.*.email');

// Validate all fields in a profile object...
form.validate('profile.*');

// Validate all fields for all users...
form.validate('users.*.*');
```

<a name="customizing-validation-rules"></a>
## Personalización de reglas de validación

Es posible personalizar las reglas de validación ejecutadas durante una solicitud precognitiva usando el método `isPrecognitive` de la solicitud.

Por ejemplo, en un formulario de creación de usuarios, es posible que queramos validar que una contraseña no está "comprometida" solo en el envío final del formulario. Para las solicitudes de validación precognitivas, simplemente validaremos que la contraseña sea obligatoria y tenga un mínimo de 8 caracteres. Usando el método `isPrecognitive`, podemos personalizar las reglas definidas por nuestra solicitud de formulario:

```php
<?php

namespace App\Http\Requests;

use Illuminate\Foundation\Http\FormRequest;
use Illuminate\Validation\Rules\Password;

class StoreUserRequest extends FormRequest
{
    /**
     * Get the validation rules that apply to the request.
     *
     * @return array
     */
    public function rules()
    {
        return [
            'password' => [
                'required',
                $this->isPrecognitive()
                    ? Password::min(8)
                    : Password::min(8)->uncompromised(),
            ],
            // ...
        ];
    }
}
```

<a name="handling-file-uploads"></a>
## Manejo de la subida de archivos

Por defecto, Laravel Precognition no sube ni valida archivos durante una solicitud de validación precognitiva. Esto garantiza que los archivos grandes no se suban innecesariamente varias veces.

Debido a este comportamiento, debes asegurarte de que tu aplicación [personalice las reglas de validación correspondientes de la solicitud de formulario](#customizing-validation-rules) para especificar que el campo solo es obligatorio en los envíos completos del formulario:

```php
/**
 * Get the validation rules that apply to the request.
 *
 * @return array
 */
public function rules()
{
    return [
        'avatar' => [
            ...$this->isPrecognitive() ? [] : ['required'],
            'image',
            'mimes:jpg,png',
            'dimensions:ratio=3/2',
        ],
        // ...
    ];
}
```

Si deseas incluir archivos en cada solicitud de validación, puedes invocar la función `validateFiles` en la instancia del formulario del lado del cliente:

```js
form.validateFiles();
```

<a name="managing-side-effects"></a>
## Gestión de efectos secundarios

Al agregar el middleware `HandlePrecognitiveRequests` a una ruta, debes considerar si hay efectos secundarios en _otros_ middleware que deban omitirse durante una solicitud precognitiva.

Por ejemplo, es posible que tengas un middleware que incremente el número total de "interacciones" que cada usuario tiene con tu aplicación, pero es posible que no quieras que las solicitudes precognitivas se cuenten como una interacción. Para lograrlo, puedes comprobar el método `isPrecognitive` de la solicitud antes de incrementar el contador de interacciones:

```php
<?php

namespace App\Http\Middleware;

use App\Facades\Interaction;
use Closure;
use Illuminate\Http\Request;

class InteractionMiddleware
{
    /**
     * Handle an incoming request.
     */
    public function handle(Request $request, Closure $next): mixed
    {
        if (! $request->isPrecognitive()) {
            Interaction::incrementFor($request->user());
        }

        return $next($request);
    }
}
```

<a name="testing"></a>
## Pruebas

Si deseas realizar solicitudes precognitivas en tus pruebas, `TestCase` de Laravel incluye una función auxiliar `withPrecognition` que agregará el encabezado de solicitud `Precognition`.

Además, si deseas afirmar que una solicitud precognitiva fue correcta, por ejemplo, que no devolvió ningún error de validación, puedes usar el método `assertSuccessfulPrecognition` en la respuesta:

```php tab=Pest
it('validates registration form with precognition', function () {
    $response = $this->withPrecognition()
        ->post('/register', [
            'name' => 'Taylor Otwell',
        ]);

    $response->assertSuccessfulPrecognition();

    expect(User::count())->toBe(0);
});
```

```php tab=PHPUnit
public function test_it_validates_registration_form_with_precognition()
{
    $response = $this->withPrecognition()
        ->post('/register', [
            'name' => 'Taylor Otwell',
        ]);

    $response->assertSuccessfulPrecognition();
    $this->assertSame(0, User::count());
}
```
