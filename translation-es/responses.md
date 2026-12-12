# Respuestas HTTP

- [Creación de respuestas](#creating-responses)
    - [Incorporación de encabezados a las respuestas](#attaching-headers-to-responses)
    - [Incorporación de cookies a las respuestas](#attaching-cookies-to-responses)
    - [Cookies y cifrado](#cookies-and-encryption)
- [Redirecciones](#redirects)
    - [Redirección a rutas con nombre](#redirecting-named-routes)
    - [Redirección a acciones de controladores](#redirecting-controller-actions)
    - [Redirección a dominios externos](#redirecting-external-domains)
    - [Redirección con datos flash de la sesión](#redirecting-with-flashed-session-data)
- [Otros tipos de respuesta](#other-response-types)
    - [Respuestas de vista](#view-responses)
    - [Respuestas JSON](#json-responses)
    - [Respuestas Markdown](#markdown-responses)
    - [Descargas de archivos](#file-downloads)
    - [Respuestas de archivos](#file-responses)
- [Respuestas transmitidas](#streamed-responses)
    - [Consumo de respuestas transmitidas](#consuming-streamed-responses)
    - [Respuestas JSON transmitidas](#streamed-json-responses)
    - [Flujos de eventos (SSE)](#event-streams)
    - [Descargas transmitidas](#streamed-downloads)
- [Macros de respuesta](#response-macros)

<a name="creating-responses"></a>
## Creación de respuestas

<a name="strings-arrays"></a>
#### Cadenas y arreglos

Todas las rutas y los controladores deben devolver una respuesta que se enviará de vuelta al navegador del usuario. Laravel ofrece varias formas distintas de devolver respuestas. La respuesta más básica consiste en devolver una cadena desde una ruta o un controlador. El framework convertirá automáticamente la cadena en una respuesta HTTP completa:

```php
Route::get('/', function () {
    return 'Hello World';
});
```

Además de devolver cadenas desde las rutas y los controladores, también puedes devolver arreglos. El framework convertirá automáticamente el arreglo en una respuesta JSON:

```php
Route::get('/', function () {
    return [1, 2, 3];
});
```

> [!NOTE]
> ¿Sabías que también puedes devolver [colecciones de Eloquent](/docs/{{version}}/eloquent-collections) desde tus rutas o controladores? Se convertirán automáticamente a JSON. ¡Inténtalo!

<a name="response-objects"></a>
#### Objetos de respuesta

Por lo general, no devolverás solo cadenas o arreglos simples desde las acciones de tus rutas. En cambio, devolverás instancias completas de `Illuminate\Http\Response` o [vistas](/docs/{{version}}/views).

Devolver una instancia completa de `Response` te permite personalizar el código de estado HTTP y los encabezados de la respuesta. Una instancia de `Response` hereda de la clase `Symfony\Component\HttpFoundation\Response`, que proporciona varios métodos para crear respuestas HTTP:

```php
Route::get('/home', function () {
    return response('Hello World', 200)
        ->header('Content-Type', 'text/plain');
});
```

<a name="eloquent-models-and-collections"></a>
#### Modelos y colecciones de Eloquent

También puedes devolver modelos y colecciones de [Eloquent ORM](/docs/{{version}}/eloquent) directamente desde tus rutas y controladores. Cuando lo haces, Laravel convertirá automáticamente los modelos y las colecciones en respuestas JSON respetando los [atributos ocultos](/docs/{{version}}/eloquent-serialization#hiding-attributes-from-json) del modelo:

```php
use App\Models\User;

Route::get('/user/{user}', function (User $user) {
    return $user;
});
```

<a name="attaching-headers-to-responses"></a>
### Incorporación de encabezados a las respuestas

Ten en cuenta que la mayoría de los métodos de respuesta permiten encadenamiento, lo que permite construir instancias de respuesta de forma fluida. Por ejemplo, puedes usar el método `header` para agregar una serie de encabezados a la respuesta antes de enviarla de vuelta al usuario:

```php
return response($content)
    ->header('Content-Type', $type)
    ->header('X-Header-One', 'Header Value')
    ->header('X-Header-Two', 'Header Value');
```

O puedes usar el método `withHeaders` para especificar un arreglo de encabezados que se agregarán a la respuesta:

```php
return response($content)
    ->withHeaders([
        'Content-Type' => $type,
        'X-Header-One' => 'Header Value',
        'X-Header-Two' => 'Header Value',
    ]);
```

Puedes eliminar encabezados específicos de una respuesta saliente usando el método `withoutHeader`:

```php
return response($content)->withoutHeader('X-Debug');

return response($content)->withoutHeader(['X-Debug', 'X-Powered-By']);
```

<a name="cache-control-middleware"></a>
#### Middleware de control de caché

Laravel incluye un middleware `cache.headers`, que puede usarse para establecer rápidamente el encabezado `Cache-Control` para un grupo de rutas. Las directivas deben proporcionarse usando el equivalente en "snake_case" de la directiva correspondiente de control de caché y deben separarse con un punto y coma. Si se especifica `etag` en la lista de directivas, se establecerá automáticamente un hash xxh128 del contenido de la respuesta como identificador ETag:

```php
Route::middleware('cache.headers:public;max_age=30;s_maxage=300;stale_while_revalidate=600;etag')->group(function () {
    Route::get('/privacy', function () {
        // ...
    });

    Route::get('/terms', function () {
        // ...
    });
});
```

<a name="attaching-cookies-to-responses"></a>
### Incorporación de cookies a las respuestas

Puedes adjuntar una cookie a una instancia saliente de `Illuminate\Http\Response` usando el método `cookie`. Debes pasar a este método el nombre, el valor y la cantidad de minutos durante los cuales la cookie se considerará válida:

```php
return response('Hello World')->cookie(
    'name', 'value', $minutes
);
```

El método `cookie` también acepta algunos argumentos más que se usan con menos frecuencia. En general, estos argumentos tienen el mismo propósito y significado que los argumentos que se pasarían al método nativo de PHP [setcookie](https://secure.php.net/manual/en/function.setcookie.php):

```php
return response('Hello World')->cookie(
    'name', 'value', $minutes, $path, $domain, $secure, $httpOnly
);
```

Si deseas asegurarte de que una cookie se envíe con la respuesta saliente pero aún no tienes una instancia de esa respuesta, puedes usar la fachada `Cookie` para "poner en cola" las cookies para adjuntarlas a la respuesta cuando se envíe. El método `queue` acepta los argumentos necesarios para crear una instancia de cookie. Estas cookies se adjuntarán a la respuesta saliente antes de enviarse al navegador:

```php
use Illuminate\Support\Facades\Cookie;

Cookie::queue('name', 'value', $minutes);
```

<a name="generating-cookie-instances"></a>
#### Generación de instancias de cookie

Si deseas generar una instancia de `Symfony\Component\HttpFoundation\Cookie` que pueda adjuntarse a una instancia de respuesta más adelante, puedes usar el helper global `cookie`. Esta cookie no se enviará de vuelta al cliente a menos que se adjunte a una instancia de respuesta:

```php
$cookie = cookie('name', 'value', $minutes);

return response('Hello World')->cookie($cookie);
```

<a name="expiring-cookies-early"></a>
#### Expiración anticipada de cookies

Puedes eliminar una cookie haciéndola expirar mediante el método `withoutCookie` o `withoutCookies` de una respuesta saliente:

```php
return response('Hello World')->withoutCookie('name');

return response('Hello World')->withoutCookies([
    'name',
    'email',
    'preferences',
]);
```

Si aún no tienes una instancia de la respuesta saliente, puedes usar el método `expire` de la fachada `Cookie` para hacer expirar una cookie:

```php
Cookie::expire('name');
```

<a name="cookies-and-encryption"></a>
### Cookies y cifrado

De forma predeterminada, gracias al middleware `Illuminate\Cookie\Middleware\EncryptCookies`, todas las cookies generadas por Laravel están cifradas y firmadas para que el cliente no pueda modificarlas ni leerlas. Si deseas deshabilitar el cifrado para un subconjunto de las cookies generadas por tu aplicación, puedes usar el método `encryptCookies` en el archivo `bootstrap/app.php` de tu aplicación:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->encryptCookies(except: [
        'cookie_name',
    ]);
})
```

> [!NOTE]
> En general, el cifrado de cookies nunca debe deshabilitarse, ya que esto expone tus cookies a una posible exposición de datos y manipulación del lado del cliente.

<a name="redirects"></a>
## Redirecciones

Las respuestas de redirección son instancias de la clase `Illuminate\Http\RedirectResponse` y contienen los encabezados adecuados necesarios para redirigir al usuario a otra URL. Existen varias formas de generar una instancia de `RedirectResponse`. El método más sencillo es usar el helper global `redirect`:

```php
Route::get('/dashboard', function () {
    return redirect('/home/dashboard');
});
```

A veces puede que desees redirigir al usuario a su ubicación anterior, por ejemplo, cuando un formulario enviado no es válido. Puedes hacerlo usando la función helper global `back`. Como esta funcionalidad utiliza la [sesión](/docs/{{version}}/session), asegúrate de que la ruta que llama a la función `back` esté usando el grupo de middleware `web`:

```php
Route::post('/user/profile', function () {
    // Validate the request...

    return back()->withInput();
});
```

<a name="redirecting-named-routes"></a>
### Redirección a rutas con nombre

Cuando llamas al helper `redirect` sin parámetros, se devuelve una instancia de `Illuminate\Routing\Redirector`, lo que te permite llamar a cualquier método en la instancia de `Redirector`. Por ejemplo, para generar una `RedirectResponse` a una ruta con nombre, puedes usar el método `route`:

```php
return redirect()->route('login');
```

Si tu ruta tiene parámetros, puedes pasarlos como segundo argumento al método `route`:

```php
// For a route with the following URI: /profile/{id}

return redirect()->route('profile', ['id' => 1]);
```

<a name="populating-parameters-via-eloquent-models"></a>
#### Relleno de parámetros mediante modelos de Eloquent

Si estás redirigiendo a una ruta con un parámetro "ID" que se está rellenando desde un modelo de Eloquent, puedes pasar el modelo en sí. El ID se extraerá automáticamente:

```php
// For a route with the following URI: /profile/{id}

return redirect()->route('profile', [$user]);
```

Si deseas personalizar el valor que se coloca en el parámetro de la ruta, puedes especificar la columna en la definición del parámetro de la ruta (`/profile/{id:slug}`) o puedes sobrescribir el método `getRouteKey` en tu modelo de Eloquent:

```php
/**
 * Get the value of the model's route key.
 */
public function getRouteKey(): mixed
{
    return $this->slug;
}
```

<a name="redirecting-controller-actions"></a>
### Redirección a acciones de controladores

También puedes generar redirecciones a [acciones de controladores](/docs/{{version}}/controllers). Para hacerlo, pasa el controlador y el nombre de la acción al método `action`:

```php
use App\Http\Controllers\UserController;

return redirect()->action([UserController::class, 'index']);
```

Si la ruta de tu controlador requiere parámetros, puedes pasarlos como segundo argumento al método `action`:

```php
return redirect()->action(
    [UserController::class, 'profile'], ['id' => 1]
);
```

<a name="redirecting-external-domains"></a>
### Redirección a dominios externos

A veces puede que necesites redirigir a un dominio fuera de tu aplicación. Puedes hacerlo llamando al método `away`, que crea un `RedirectResponse` sin ninguna codificación, validación ni verificación adicional de la URL:

```php
return redirect()->away('https://www.google.com');
```

<a name="redirecting-with-flashed-session-data"></a>
### Redirección con datos flash de la sesión

Redirigir a una nueva URL y [enviar datos flash a la sesión](/docs/{{version}}/session#flash-data) suelen hacerse al mismo tiempo. Normalmente, esto se hace después de realizar correctamente una acción, cuando guardas un mensaje de éxito en la sesión mediante flash. Por comodidad, puedes crear una instancia de `RedirectResponse` y guardar datos flash en la sesión en una única cadena fluida de métodos:

```php
Route::post('/user/profile', function () {
    // ...

    return redirect('/dashboard')->with('status', 'Profile updated!');
});
```

Después de redirigir al usuario, puedes mostrar el mensaje flash desde la [sesión](/docs/{{version}}/session). Por ejemplo, usando la [sintaxis de Blade](/docs/{{version}}/blade):

```blade
@if (session('status'))
    <div class="alert alert-success">
        {{ session('status') }}
    </div>
@endif
```

<a name="redirecting-with-input"></a>
#### Redirección con entrada

Puedes usar el método `withInput` proporcionado por la instancia de `RedirectResponse` para guardar los datos de entrada de la solicitud actual en la sesión mediante flash antes de redirigir al usuario a una nueva ubicación. Esto suele hacerse si el usuario ha encontrado un error de validación. Una vez que la entrada se ha guardado en la sesión mediante flash, puedes [recuperarla](/docs/{{version}}/requests#retrieving-old-input) fácilmente durante la siguiente solicitud para volver a rellenar el formulario:

```php
return back()->withInput();
```

<a name="other-response-types"></a>
## Otros tipos de respuesta

El helper `response` puede usarse para generar otros tipos de instancias de respuesta. Cuando el helper `response` se llama sin argumentos, se devuelve una implementación del [contrato](/docs/{{version}}/contracts) `Illuminate\Contracts\Routing\ResponseFactory`. Este contrato proporciona varios métodos útiles para generar respuestas.

<a name="view-responses"></a>
### Respuestas de vista

Si necesitas controlar el estado y los encabezados de la respuesta pero también necesitas devolver una [vista](/docs/{{version}}/views) como contenido de la respuesta, debes usar el método `view`:

```php
return response()
    ->view('hello', $data, 200)
    ->header('Content-Type', $type);
```

Por supuesto, si no necesitas pasar un código de estado HTTP personalizado ni encabezados personalizados, puedes usar la función helper global `view`.

<a name="json-responses"></a>
### Respuestas JSON

El método `json` establecerá automáticamente el encabezado `Content-Type` en `application/json`, además de convertir el arreglo indicado a JSON usando la función de PHP `json_encode`:

```php
return response()->json([
    'name' => 'Abigail',
    'state' => 'CA',
]);
```

Si deseas crear una respuesta JSONP, puedes usar el método `json` en combinación con el método `withCallback`:

```php
return response()
    ->json(['name' => 'Abigail', 'state' => 'CA'])
    ->withCallback($request->input('callback'));
```

<a name="markdown-responses"></a>
### Respuestas Markdown

El método `markdown` puede usarse para devolver contenido Markdown con el encabezado `Content-Type` establecido en `text/markdown`:

```php
return response()->markdown("# Hello\n\nWorld");
```

Puedes pasar un código de estado HTTP personalizado y un arreglo de encabezados adicionales como segundo y tercer argumentos:

```php
return response()->markdown('# Not Found', 404, ['X-Custom-Header' => 'Value']);
```

<a name="file-downloads"></a>
### Descargas de archivos

El método `download` puede usarse para generar una respuesta que obliga al navegador del usuario a descargar el archivo en la ruta indicada. El método `download` acepta un nombre de archivo como segundo argumento del método, que determinará el nombre de archivo que verá el usuario que descarga el archivo. Por último, puedes pasar un arreglo de encabezados HTTP como tercer argumento del método:

```php
return response()->download($pathToFile);

return response()->download($pathToFile, $name, $headers);
```

> [!WARNING]
> Symfony HttpFoundation, que gestiona las descargas de archivos, requiere que el archivo que se descarga tenga un nombre de archivo ASCII.

<a name="file-responses"></a>
### Respuestas de archivos

El método `file` puede usarse para mostrar un archivo, como una imagen o un PDF, directamente en el navegador del usuario en lugar de iniciar una descarga. Este método acepta la ruta absoluta al archivo como primer argumento y un arreglo de encabezados como segundo argumento:

```php
return response()->file($pathToFile);

return response()->file($pathToFile, $headers);
```

<a name="streamed-responses"></a>
## Respuestas transmitidas

Al transmitir datos al cliente a medida que se generan, puedes reducir significativamente el uso de memoria y mejorar el rendimiento, especialmente en respuestas muy grandes. Las respuestas transmitidas permiten que el cliente comience a procesar los datos antes de que el servidor haya terminado de enviarlos:

```php
Route::get('/stream', function () {
    return response()->stream(function (): void {
        foreach (['developer', 'admin'] as $string) {
            echo $string;
            ob_flush();
            flush();
            sleep(2); // Simulate delay between chunks...
        }
    }, 200, ['X-Accel-Buffering' => 'no']);
});
```

Por comodidad, si la clausura que proporcionas al método `stream` devuelve un [Generator](https://www.php.net/manual/en/language.generators.overview.php), Laravel vaciará automáticamente el búfer de salida entre las cadenas devueltas por el generador, además de deshabilitar el búfer de salida de Nginx:

```php
Route::post('/chat', function () {
    return response()->stream(function (): Generator {
        $stream = OpenAI::client()->chat()->createStreamed(...);

        foreach ($stream as $response) {
            yield $response->choices[0];
        }
    });
});
```

<a name="consuming-streamed-responses"></a>
### Consumo de respuestas transmitidas

Las respuestas transmitidas pueden consumirse usando el paquete npm `stream` de Laravel, que proporciona una API práctica para interactuar con las respuestas y los flujos de eventos de Laravel. Para empezar, instala el paquete `@laravel/stream-react`, `@laravel/stream-vue` o `@laravel/stream-svelte`:

```shell tab=React
npm install @laravel/stream-react
```

```shell tab=Vue
npm install @laravel/stream-vue
```

```shell tab=Svelte
npm install @laravel/stream-svelte
```

Luego, `useStream` puede usarse para consumir el flujo de eventos. Después de proporcionar la URL de tu flujo, el hook actualizará automáticamente los `data` con la respuesta concatenada a medida que el contenido se devuelva desde tu aplicación de Laravel:

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data, isFetching, isStreaming, send } = useStream("chat");

    const sendMessage = () => {
        send({
            message: `Current timestamp: ${Date.now()}`,
        });
    };

    return (
        <div>
            <div>{data}</div>
            {isFetching && <div>Connecting...</div>}
            {isStreaming && <div>Generating...</div>}
            <button onClick={sendMessage}>Send Message</button>
        </div>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data, isFetching, isStreaming, send } = useStream("chat");

const sendMessage = () => {
    send({
        message: `Current timestamp: ${Date.now()}`,
    });
};
</script>

<template>
    <div>
        <div>{{ data }}</div>
        <div v-if="isFetching">Connecting...</div>
        <div v-if="isStreaming">Generating...</div>
        <button @click="sendMessage">Send Message</button>
    </div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat");

const sendMessage = () => {
    stream.send({
        message: `Current timestamp: ${Date.now()}`,
    });
};
</script>

<div>
    <div>{$stream.data}</div>
    {#if $stream.isFetching}
        <div>Connecting...</div>
    {/if}
    {#if $stream.isStreaming}
        <div>Generating...</div>
    {/if}
    <button onclick={sendMessage}>Send Message</button>
</div>
```

Al enviar datos de vuelta al flujo mediante `send`, la conexión activa con el flujo se cancela antes de enviar los datos nuevos. Todas las solicitudes se envían como solicitudes `POST` en JSON:

> [!WARNING]
> Como el hook `useStream` realiza una solicitud `POST` a tu aplicación, se requiere un token CSRF válido. La forma más sencilla de proporcionar el token CSRF es [incluirlo mediante una etiqueta meta en el encabezado del layout de tu aplicación](/docs/{{version}}/csrf#csrf-x-csrf-token).

El segundo argumento dado a `useStream` es un objeto de opciones que puedes usar para personalizar el comportamiento de consumo del flujo. Los valores predeterminados de este objeto se muestran a continuación:

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data } = useStream("chat", {
        id: undefined,
        initialInput: undefined,
        headers: undefined,
        csrfToken: undefined,
        onResponse: (response: Response) => void,
        onData: (data: string) => void,
        onCancel: () => void,
        onFinish: () => void,
        onError: (error: Error) => void,
    });

    return <div>{data}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data } = useStream("chat", {
    id: undefined,
    initialInput: undefined,
    headers: undefined,
    csrfToken: undefined,
    onResponse: (response: Response) => void,
    onData: (data: string) => void,
    onCancel: () => void,
    onFinish: () => void,
    onError: (error: Error) => void,
});
</script>

<template>
    <div>{{ data }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat", {
    id: undefined,
    initialInput: undefined,
    headers: undefined,
    csrfToken: undefined,
    onResponse: (response) => {},
    onData: (data) => {},
    onCancel: () => {},
    onFinish: () => {},
    onError: (error) => {},
});
</script>

<div>{$stream.data}</div>
```

`onResponse` se activa después de una respuesta inicial correcta desde el flujo y la [Response](https://developer.mozilla.org/en-US/docs/Web/API/Response) sin procesar se pasa a la devolución de llamada. `onData` se llama a medida que se recibe cada fragmento: el fragmento actual se pasa a la devolución de llamada. `onFinish` se llama cuando un flujo ha terminado y cuando se produce un error durante el ciclo de obtención y lectura.

De forma predeterminada, no se realiza ninguna solicitud al flujo al inicializarse. Puedes pasar una carga inicial al flujo usando la opción `initialInput`:

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data } = useStream("chat", {
        initialInput: {
            message: "Introduce yourself.",
        },
    });

    return <div>{data}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data } = useStream("chat", {
    initialInput: {
        message: "Introduce yourself.",
    },
});
</script>

<template>
    <div>{{ data }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat", {
    initialInput: {
        message: "Introduce yourself.",
    },
});
</script>

<div>{$stream.data}</div>
```

Para cancelar un flujo manualmente, puedes usar el método `cancel` devuelto por el hook:

```tsx tab=React
import { useStream } from "@laravel/stream-react";

function App() {
    const { data, cancel } = useStream("chat");

    return (
        <div>
            <div>{data}</div>
            <button onClick={cancel}>Cancel</button>
        </div>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const { data, cancel } = useStream("chat");
</script>

<template>
    <div>
        <div>{{ data }}</div>
        <button @click="cancel">Cancel</button>
    </div>
</template>
```

```svelte tab=Svelte
<script>
import { useStream } from "@laravel/stream-svelte";

const stream = useStream("chat");
</script>

<div>
    <div>{$stream.data}</div>
    <button onclick={() => stream.cancel()}>Cancel</button>
</div>
```

Cada vez que se usa el hook `useStream`, se genera un `id` aleatorio para identificar el flujo. Esto se envía de vuelta al servidor con cada solicitud en el encabezado `X-STREAM-ID`. Al consumir el mismo flujo desde varios componentes, puedes leer y escribir en el flujo proporcionando tu propio `id`:

```tsx tab=React
// App.tsx
import { useStream } from "@laravel/stream-react";

function App() {
    const { data, id } = useStream("chat");

    return (
        <div>
            <div>{data}</div>
            <StreamStatus id={id} />
        </div>
    );
}

// StreamStatus.tsx
import { useStream } from "@laravel/stream-react";

function StreamStatus({ id }) {
    const { isFetching, isStreaming } = useStream("chat", { id });

    return (
        <div>
            {isFetching && <div>Connecting...</div>}
            {isStreaming && <div>Generating...</div>}
        </div>
    );
}
```

```vue tab=Vue
<!-- App.vue -->
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";
import StreamStatus from "./StreamStatus.vue";

const { data, id } = useStream("chat");
</script>

<template>
    <div>
        <div>{{ data }}</div>
        <StreamStatus :id="id" />
    </div>
</template>

<!-- StreamStatus.vue -->
<script setup lang="ts">
import { useStream } from "@laravel/stream-vue";

const props = defineProps<{
    id: string;
}>();

const { isFetching, isStreaming } = useStream("chat", { id: props.id });
</script>

<template>
    <div>
        <div v-if="isFetching">Connecting...</div>
        <div v-if="isStreaming">Generating...</div>
    </div>
</template>
```

```svelte tab=Svelte
<!-- App.svelte -->
<script>
import { useStream } from "@laravel/stream-svelte";
import StreamStatus from "./StreamStatus.svelte";

const stream = useStream("chat");
</script>

<div>
    <div>{$stream.data}</div>
    <StreamStatus id={stream.id} />
</div>

<!-- StreamStatus.svelte -->
<script>
import { useStream } from "@laravel/stream-svelte";

let { id } = $props();

const stream = useStream("chat", { id });
</script>

<div>
    {#if $stream.isFetching}
        <div>Connecting...</div>
    {/if}
    {#if $stream.isStreaming}
        <div>Generating...</div>
    {/if}
</div>
```

<a name="streamed-json-responses"></a>
### Respuestas JSON transmitidas

Si necesitas transmitir datos JSON de forma incremental, puedes utilizar el método `streamJson`. Este método es especialmente útil para conjuntos de datos grandes que deben enviarse progresivamente al navegador en un formato que JavaScript pueda analizar fácilmente:

```php
use App\Models\User;

Route::get('/users.json', function () {
    return response()->streamJson([
        'users' => User::cursor(),
    ]);
});
```

El hook `useJsonStream` es idéntico al [hook useStream](#consuming-streamed-responses), excepto que intentará analizar los datos como JSON una vez que haya terminado la transmisión:

```tsx tab=React
import { useJsonStream } from "@laravel/stream-react";

type User = {
    id: number;
    name: string;
    email: string;
};

function App() {
    const { data, send } = useJsonStream<{ users: User[] }>("users");

    const loadUsers = () => {
        send({
            query: "taylor",
        });
    };

    return (
        <div>
            <ul>
                {data?.users.map((user) => (
                    <li>
                        {user.id}: {user.name}
                    </li>
                ))}
            </ul>
            <button onClick={loadUsers}>Load Users</button>
        </div>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { useJsonStream } from "@laravel/stream-vue";

type User = {
    id: number;
    name: string;
    email: string;
};

const { data, send } = useJsonStream<{ users: User[] }>("users");

const loadUsers = () => {
    send({
        query: "taylor",
    });
};
</script>

<template>
    <div>
        <ul>
            <li v-for="user in data?.users" :key="user.id">
                {{ user.id }}: {{ user.name }}
            </li>
        </ul>
        <button @click="loadUsers">Load Users</button>
    </div>
</template>
```

```svelte tab=Svelte
<script>
import { useJsonStream } from "@laravel/stream-svelte";

const stream = useJsonStream("users");

const loadUsers = () => {
    stream.send({
        query: "taylor",
    });
};
</script>

<div>
    <ul>
        {#if $stream.data?.users}
            {#each $stream.data.users as user (user.id)}
                <li>{user.id}: {user.name}</li>
            {/each}
        {/if}
    </ul>
    <button onclick={loadUsers}>Load Users</button>
</div>
```

<a name="event-streams"></a>
### Flujos de eventos (SSE)

El método `eventStream` puede usarse para devolver una respuesta transmitida de eventos enviados desde el servidor (SSE) usando el tipo de contenido `text/event-stream`. El método `eventStream` acepta una clausura que debe [yield](https://www.php.net/manual/en/language.generators.overview.php) respuestas al flujo a medida que las respuestas estén disponibles:

```php
Route::get('/chat', function () {
    return response()->eventStream(function () {
        $stream = OpenAI::client()->chat()->createStreamed(...);

        foreach ($stream as $response) {
            yield $response->choices[0];
        }
    });
});
```

Si deseas personalizar el nombre del evento, puedes hacer yield de una instancia de la clase `StreamedEvent`:

```php
use Illuminate\Http\StreamedEvent;

yield new StreamedEvent(
    event: 'update',
    data: $response->choices[0],
);
```

<a name="consuming-event-streams"></a>
#### Consumo de flujos de eventos

Los flujos de eventos pueden consumirse usando el paquete npm `stream` de Laravel, que proporciona una API práctica para interactuar con los flujos de eventos de Laravel. Para empezar, instala el paquete `@laravel/stream-react`, `@laravel/stream-vue` o `@laravel/stream-svelte`:

```shell tab=React
npm install @laravel/stream-react
```

```shell tab=Vue
npm install @laravel/stream-vue
```

```shell tab=Svelte
npm install @laravel/stream-svelte
```

Luego, `useEventStream` puede usarse para consumir el flujo de eventos. Después de proporcionar la URL de tu flujo, el hook actualizará automáticamente el `message` con la respuesta concatenada a medida que los mensajes se devuelvan desde tu aplicación de Laravel:

```jsx tab=React
import { useEventStream } from "@laravel/stream-react";

function App() {
  const { message } = useEventStream("/chat");

  return <div>{message}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useEventStream } from "@laravel/stream-vue";

const { message } = useEventStream("/chat");
</script>

<template>
  <div>{{ message }}</div>
</template>
```

```svelte tab=Svelte
<script>
import { useEventStream } from "@laravel/stream-svelte";

const eventStream = useEventStream("/chat");
</script>

<div>{$eventStream.message}</div>
```

El segundo argumento dado a `useEventStream` es un objeto de opciones que puedes usar para personalizar el comportamiento de consumo del flujo. Los valores predeterminados de este objeto se muestran a continuación:

```jsx tab=React
import { useEventStream } from "@laravel/stream-react";

function App() {
  const { message } = useEventStream("/stream", {
    eventName: "update",
    onMessage: (message) => {
      //
    },
    onError: (error) => {
      //
    },
    onComplete: () => {
      //
    },
    endSignal: "</stream>",
    glue: " ",
  });

  return <div>{message}</div>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { useEventStream } from "@laravel/stream-vue";

const { message } = useEventStream("/chat", {
  eventName: "update",
  onMessage: (message) => {
    // ...
  },
  onError: (error) => {
    // ...
  },
  onComplete: () => {
    // ...
  },
  endSignal: "</stream>",
  glue: " ",
});
</script>
```

```svelte tab=Svelte
<script>
import { useEventStream } from "@laravel/stream-svelte";

const eventStream = useEventStream("/chat", {
    eventName: "update",
    onMessage: (event) => {
        //
    },
    onError: (error) => {
        //
    },
    onComplete: () => {
        //
    },
    endSignal: "</stream>",
    glue: " ",
    replace: false,
});
</script>
```

Los flujos de eventos también pueden consumirse manualmente mediante un objeto [EventSource](https://developer.mozilla.org/en-US/docs/Web/API/EventSource) desde el frontend de tu aplicación. El método `eventStream` enviará automáticamente una actualización `</stream>` al flujo de eventos cuando el flujo esté completo:

```js
const source = new EventSource('/chat');

source.addEventListener('update', (event) => {
    if (event.data === '</stream>') {
        source.close();

        return;
    }

    console.log(event.data);
});
```

Para personalizar el evento final que se envía al flujo de eventos, puedes proporcionar una instancia de `StreamedEvent` al argumento `endStreamWith` del método `eventStream`:

```php
return response()->eventStream(function () {
    // ...
}, endStreamWith: new StreamedEvent(event: 'update', data: '</stream>'));
```

<a name="streamed-downloads"></a>
### Descargas transmitidas

A veces puede que desees convertir la respuesta en forma de cadena de una operación determinada en una respuesta descargable sin tener que escribir el contenido de la operación en disco. Puedes usar el método `streamDownload` en este escenario. Este método acepta una devolución de llamada, un nombre de archivo y un arreglo opcional de encabezados como argumentos:

```php
use App\Services\GitHub;

return response()->streamDownload(function () {
    echo GitHub::api('repo')
        ->contents()
        ->readme('laravel', 'laravel')['contents'];
}, 'laravel-readme.md');
```

<a name="response-macros"></a>
## Macros de respuesta

Si deseas definir una respuesta personalizada que puedas reutilizar en varias de tus rutas y controladores, puedes usar el método `macro` en la fachada `Response`. Normalmente, debes llamar a este método desde el método `boot` de uno de los [proveedores de servicios](/docs/{{version}}/providers) de tu aplicación, como el proveedor de servicios `App\Providers\AppServiceProvider`:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Response;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Response::macro('caps', function (string $value) {
            return Response::make(strtoupper($value));
        });
    }
}
```

La función `macro` acepta un nombre como primer argumento y una clausura como segundo argumento. La clausura de la macro se ejecutará al llamar al nombre de la macro desde una implementación de `ResponseFactory` o el helper `response`:

```php
return response()->caps('foo');
```
