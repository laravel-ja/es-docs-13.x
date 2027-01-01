# Pruebas HTTP

- [Introducción](#introduction)
- [Realizar solicitudes](#making-requests)
    - [Personalizar los encabezados de la solicitud](#customizing-request-headers)
    - [Cookies](#cookies)
    - [Sesión / Autenticación](#session-and-authentication)
    - [Depurar respuestas](#debugging-responses)
    - [Manejo de excepciones](#exception-handling)
- [Probar APIs JSON](#testing-json-apis)
    - [Pruebas JSON fluidas](#fluent-json-testing)
- [Probar la carga de archivos](#testing-file-uploads)
- [Probar vistas](#testing-views)
    - [Representación de Blade y componentes](#rendering-blade-and-components)
- [Caché de rutas](#caching-routes)
- [Aserciones disponibles](#available-assertions)
    - [Aserciones de respuesta](#response-assertions)
    - [Aserciones de autenticación](#authentication-assertions)
    - [Aserciones de validación](#validation-assertions)

<a name="introduction"></a>
## Introducción

Laravel proporciona una API muy fluida para realizar solicitudes HTTP a tu aplicación y examinar las respuestas. Por ejemplo, observa la prueba de funcionalidad definida a continuación:

```php tab=Pest
<?php

test('the application returns a successful response', function () {
    $response = $this->get('/');

    $response->assertStatus(200);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_the_application_returns_a_successful_response(): void
    {
        $response = $this->get('/');

        $response->assertStatus(200);
    }
}
```

El método `get` realiza una solicitud `GET` a la aplicación, mientras que el método `assertStatus` afirma que la respuesta devuelta debe tener el código de estado HTTP indicado. Además de esta afirmación sencilla, Laravel también incluye una variedad de afirmaciones para inspeccionar los encabezados, el contenido, la estructura JSON de la respuesta y más.

<a name="making-requests"></a>
## Realizar solicitudes

Para realizar una solicitud a tu aplicación, puedes invocar los métodos `get`, `post`, `put`, `patch` o `delete` dentro de tu prueba. Estos métodos no emiten una solicitud HTTP "real" a tu aplicación. En su lugar, toda la solicitud de red se simula internamente.

En lugar de devolver una instancia de `Illuminate\Http\Response`, los métodos de solicitud de prueba devuelven una instancia de `Illuminate\Testing\TestResponse`, que proporciona una [variedad de afirmaciones útiles](#available-assertions) que te permiten inspeccionar las respuestas de tu aplicación:

```php tab=Pest
<?php

test('basic request', function () {
    $response = $this->get('/');

    $response->assertStatus(200);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_a_basic_request(): void
    {
        $response = $this->get('/');

        $response->assertStatus(200);
    }
}
```

En general, cada una de tus pruebas debería realizar solo una solicitud a tu aplicación. Puede producirse un comportamiento inesperado si se ejecutan varias solicitudes dentro de un único método de prueba.

> [!NOTE]
> Para mayor comodidad, el middleware CSRF se desactiva automáticamente al ejecutar las pruebas.

<a name="customizing-request-headers"></a>
### Personalizar los encabezados de la solicitud

Puedes usar el método `withHeaders` para personalizar los encabezados de la solicitud antes de enviarla a la aplicación. Este método te permite agregar a la solicitud cualquier encabezado personalizado que desees:

```php tab=Pest
<?php

test('interacting with headers', function () {
    $response = $this->withHeaders([
        'X-Header' => 'Value',
    ])->post('/user', ['name' => 'Sally']);

    $response->assertStatus(201);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_interacting_with_headers(): void
    {
        $response = $this->withHeaders([
            'X-Header' => 'Value',
        ])->post('/user', ['name' => 'Sally']);

        $response->assertStatus(201);
    }
}
```

<a name="cookies"></a>
### Cookies

Puedes usar los métodos `withCookie` o `withCookies` para establecer valores de cookies antes de realizar una solicitud. El método `withCookie` acepta un nombre y un valor de cookie como sus dos argumentos, mientras que el método `withCookies` acepta un arreglo de pares nombre/valor:

```php tab=Pest
<?php

test('interacting with cookies', function () {
    $response = $this->withCookie('color', 'blue')->get('/');

    $response = $this->withCookies([
        'color' => 'blue',
        'name' => 'Taylor',
    ])->get('/');

    //
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_interacting_with_cookies(): void
    {
        $response = $this->withCookie('color', 'blue')->get('/');

        $response = $this->withCookies([
            'color' => 'blue',
            'name' => 'Taylor',
        ])->get('/');

        //
    }
}
```

<a name="session-and-authentication"></a>
### Sesión/Autenticación

Laravel proporciona varias funciones auxiliares para interactuar con la sesión durante las pruebas HTTP. Primero, puedes establecer los datos de la sesión en un arreglo dado usando el método `withSession`. Esto es útil para cargar la sesión con datos antes de emitir una solicitud a tu aplicación:

```php tab=Pest
<?php

test('interacting with the session', function () {
    $response = $this->withSession(['banned' => false])->get('/');

    //
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_interacting_with_the_session(): void
    {
        $response = $this->withSession(['banned' => false])->get('/');

        //
    }
}
```

La sesión de Laravel normalmente se usa para mantener el estado del usuario autenticado actualmente. Por lo tanto, el método auxiliar `actingAs` proporciona una forma sencilla de autenticar a un usuario dado como el usuario actual. Por ejemplo, podemos usar una [fábrica de modelos](/docs/{{version}}/eloquent-factories) para generar y autenticar a un usuario:

```php tab=Pest
<?php

use App\Models\User;

test('an action that requires authentication', function () {
    $user = User::factory()->create();

    $response = $this->actingAs($user)
        ->withSession(['banned' => false])
        ->get('/');

    //
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Models\User;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_an_action_that_requires_authentication(): void
    {
        $user = User::factory()->create();

        $response = $this->actingAs($user)
            ->withSession(['banned' => false])
            ->get('/');

        //
    }
}
```

También puedes especificar qué guard debe usarse para autenticar al usuario dado pasando el nombre del guard como segundo argumento al método `actingAs`. El guard proporcionado al método `actingAs` también se convertirá en el guard predeterminado durante la prueba:

```php
$this->actingAs($user, 'web');
```

Si deseas asegurarte de que la solicitud no esté autenticada, puedes usar el método `actingAsGuest`:

```php
$this->actingAsGuest();
```

<a name="debugging-responses"></a>
### Depurar respuestas

Después de realizar una solicitud de prueba a tu aplicación, puedes usar los métodos `dump`, `dumpHeaders` y `dumpSession` para examinar y depurar el contenido de la respuesta:

```php tab=Pest
<?php

test('basic test', function () {
    $response = $this->get('/');

    $response->dump();
    $response->dumpHeaders();
    $response->dumpSession();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_basic_test(): void
    {
        $response = $this->get('/');

        $response->dump();
        $response->dumpHeaders();
        $response->dumpSession();
    }
}
```

Alternativamente, puedes usar los métodos `dd`, `ddHeaders`, `ddBody`, `ddJson` y `ddSession` para mostrar información sobre la respuesta y luego detener la ejecución:

```php tab=Pest
<?php

test('basic test', function () {
    $response = $this->get('/');

    $response->dd();
    $response->ddHeaders();
    $response->ddBody();
    $response->ddJson();
    $response->ddSession();
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_basic_test(): void
    {
        $response = $this->get('/');

        $response->dd();
        $response->ddHeaders();
        $response->ddBody();
        $response->ddJson();
        $response->ddSession();
    }
}
```

<a name="exception-handling"></a>
### Manejo de excepciones

A veces es posible que necesites comprobar que tu aplicación está lanzando una excepción específica. Para lograrlo, puedes «simular» el manejador de excepciones a través de la fachada `Exceptions`. Una vez simulado el manejador de excepciones, puedes utilizar los métodos `assertReported` y `assertNotReported` para hacer afirmaciones sobre las excepciones que se lanzaron durante la solicitud:

```php tab=Pest
<?php

use App\Exceptions\InvalidOrderException;
use Illuminate\Support\Facades\Exceptions;

test('exception is thrown', function () {
    Exceptions::fake();

    $response = $this->get('/order/1');

    // Assert an exception was thrown...
    Exceptions::assertReported(InvalidOrderException::class);

    // Assert against the exception...
    Exceptions::assertReported(function (InvalidOrderException $e) {
        return $e->getMessage() === 'The order was invalid.';
    });
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Exceptions\InvalidOrderException;
use Illuminate\Support\Facades\Exceptions;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic test example.
     */
    public function test_exception_is_thrown(): void
    {
        Exceptions::fake();

        $response = $this->get('/');

        // Assert an exception was thrown...
        Exceptions::assertReported(InvalidOrderException::class);

        // Assert against the exception...
        Exceptions::assertReported(function (InvalidOrderException $e) {
            return $e->getMessage() === 'The order was invalid.';
        });
    }
}
```

Los métodos `assertNotReported` y `assertNothingReported` se pueden usar para afirmar que una excepción dada no se lanzó durante la solicitud o que no se lanzó ninguna excepción:

```php
Exceptions::assertNotReported(InvalidOrderException::class);

Exceptions::assertNothingReported();
```

Puedes desactivar por completo el manejo de excepciones para una solicitud dada invocando el método `withoutExceptionHandling` antes de realizar tu solicitud:

```php
$response = $this->withoutExceptionHandling()->get('/');
```

Además, si deseas asegurarte de que tu aplicación no está utilizando características que han quedado obsoletas en el lenguaje PHP o en las bibliotecas que utiliza tu aplicación, puedes invocar el método `withoutDeprecationHandling` antes de realizar tu solicitud. Cuando el manejo de obsolescencias está desactivado, las advertencias de obsolescencia se convertirán en excepciones, lo que hará que tu prueba falle:

```php
$response = $this->withoutDeprecationHandling()->get('/');
```

El método `assertThrows` se puede usar para afirmar que el código dentro de una clausura dada lanza una excepción del tipo especificado:

```php
$this->assertThrows(
    fn () => (new ProcessOrder)->execute(),
    OrderInvalid::class
);
```

Si deseas inspeccionar la excepción lanzada y hacer afirmaciones al respecto, puedes proporcionar una clausura como segundo argumento al método `assertThrows`:

```php
$this->assertThrows(
    fn () => (new ProcessOrder)->execute(),
    fn (OrderInvalid $e) => $e->orderId() === 123
);
```

El método `assertDoesntThrow` se puede usar para afirmar que el código dentro de una clausura dada no lanza ninguna excepción:

```php
$this->assertDoesntThrow(fn () => (new ProcessOrder)->execute());
```

<a name="testing-json-apis"></a>
## Probar APIs JSON

Laravel también proporciona varias funciones auxiliares para probar APIs JSON y sus respuestas. Por ejemplo, los métodos `json`, `getJson`, `postJson`, `putJson`, `patchJson`, `deleteJson` y `optionsJson` se pueden usar para emitir solicitudes JSON con varios verbos HTTP. También puedes pasar datos y encabezados fácilmente a estos métodos. Para empezar, escribamos una prueba para realizar una solicitud `POST` a `/api/user` y afirmar que se devolvieron los datos JSON esperados:

```php tab=Pest
<?php

test('making an api request', function () {
    $response = $this->postJson('/api/user', ['name' => 'Sally']);

    $response
        ->assertStatus(201)
        ->assertJson([
            'created' => true,
        ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_making_an_api_request(): void
    {
        $response = $this->postJson('/api/user', ['name' => 'Sally']);

        $response
            ->assertStatus(201)
            ->assertJson([
                'created' => true,
            ]);
    }
}
```

Además, los datos de la respuesta JSON se pueden consultar como variables de arreglo en la respuesta, lo que te permite inspeccionar convenientemente los valores individuales devueltos dentro de una respuesta JSON:

```php tab=Pest
expect($response['created'])->toBeTrue();
```

```php tab=PHPUnit
$this->assertTrue($response['created']);
```

> [!NOTE]
> El método `assertJson` convierte la respuesta en un arreglo para verificar que el arreglo dado existe dentro de la respuesta JSON devuelta por la aplicación. Por lo tanto, si hay otras propiedades en la respuesta JSON, esta prueba seguirá pasando mientras esté presente el fragmento dado.

<a name="verifying-exact-match"></a>
#### Confirmar coincidencias exactas de JSON

Como se mencionó anteriormente, el método `assertJson` se puede usar para afirmar que un fragmento de JSON existe dentro de la respuesta JSON. Si deseas verificar que un arreglo dado **coincide exactamente** con el JSON devuelto por tu aplicación, debes usar el método `assertExactJson`:

```php tab=Pest
<?php

test('asserting an exact json match', function () {
    $response = $this->postJson('/user', ['name' => 'Sally']);

    $response
        ->assertStatus(201)
        ->assertExactJson([
            'created' => true,
        ]);
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_asserting_an_exact_json_match(): void
    {
        $response = $this->postJson('/user', ['name' => 'Sally']);

        $response
            ->assertStatus(201)
            ->assertExactJson([
                'created' => true,
            ]);
    }
}
```

<a name="verifying-json-paths"></a>
#### Confirmar rutas JSON

Si deseas verificar que la respuesta JSON contiene los datos dados en una ruta especificada, debes usar el método `assertJsonPath`:

```php tab=Pest
<?php

test('asserting a json path value', function () {
    $response = $this->postJson('/user', ['name' => 'Sally']);

    $response
        ->assertStatus(201)
        ->assertJsonPath('team.owner.name', 'Darian');
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    /**
     * A basic functional test example.
     */
    public function test_asserting_a_json_paths_value(): void
    {
        $response = $this->postJson('/user', ['name' => 'Sally']);

        $response
            ->assertStatus(201)
            ->assertJsonPath('team.owner.name', 'Darian');
    }
}
```

El método `assertJsonPath` también acepta un closure, que se puede usar para determinar dinámicamente si la afirmación debe pasar:

```php
$response->assertJsonPath('team.owner.name', fn (string $name) => strlen($name) >= 3);
```

Si necesitas afirmar varias rutas JSON a la vez, puedes usar el método `assertJsonPaths`. El valor esperado para cada ruta también puede ser una clausura:

```php
$response->assertJsonPaths([
    'team.owner.name' => 'Darian',
    'team.owner.email' => fn (string $email) => str($email)->is('*@laravel.com'),
    'team.members.0.name' => 'Sally',
]);
```

Puedes usar el método `assertJsonMissingPaths` para afirmar que faltan varias rutas JSON en la respuesta:

```php
$response->assertJsonMissingPaths([
    'team.owner.password',
    'team.members.0.api_token',
]);
```

<a name="fluent-json-testing"></a>
### Pruebas JSON fluidas

Laravel también ofrece una forma elegante de probar de forma fluida las respuestas JSON de tu aplicación. Para empezar, pasa una clausura al método `assertJson`. Esta clausura se invocará con una instancia de `Illuminate\Testing\Fluent\AssertableJson` que se puede usar para hacer afirmaciones sobre el JSON devuelto por tu aplicación. El método `where` se puede usar para hacer afirmaciones sobre un atributo particular del JSON, mientras que el método `missing` se puede usar para afirmar que un atributo particular falta en el JSON:

```php tab=Pest
use Illuminate\Testing\Fluent\AssertableJson;

test('fluent json', function () {
    $response = $this->getJson('/users/1');

    $response
        ->assertJson(fn (AssertableJson $json) =>
            $json->where('id', 1)
                ->where('name', 'Victoria Faith')
                ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                ->whereNot('status', 'pending')
                ->missing('password')
                ->etc()
        );
});
```

```php tab=PHPUnit
use Illuminate\Testing\Fluent\AssertableJson;

/**
 * Un ejemplo básico de prueba funcional
 */
public function test_fluent_json(): void
{
    $response = $this->getJson('/users/1');

    $response
        ->assertJson(fn (AssertableJson $json) =>
            $json->where('id', 1)
                ->where('name', 'Victoria Faith')
                ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                ->whereNot('status', 'pending')
                ->missing('password')
                ->etc()
        );
}
```

#### Comprender el método `etc`

En el ejemplo anterior, quizás hayas notado que invocamos el método `etc` al final de nuestra cadena de afirmaciones. Este método informa a Laravel de que puede haber otros atributos presentes en el objeto JSON. Si no se usa el método `etc`, la prueba fallará si existen otros atributos sobre los que no hiciste afirmaciones en el objeto JSON.

La intención detrás de este comportamiento es protegerte de exponer involuntariamente información sensible en tus respuestas JSON, obligándote a afirmar explícitamente el atributo o a permitir explícitamente atributos adicionales a través del método `etc`.

Sin embargo, debes ser consciente de que no incluir el método `etc` en tu cadena de afirmaciones no garantiza que no se estén agregando atributos adicionales a los arreglos anidados dentro de tu objeto JSON. El método `etc` solo garantiza que no existan atributos adicionales en el nivel de anidamiento en el que se invoca el método `etc`.

<a name="asserting-json-attribute-presence-and-absence"></a>
#### Confirmar la presencia/ausencia de atributos

Para afirmar que un atributo está presente o ausente, puedes usar los métodos `has` y `missing`:

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->has('data')
        ->missing('message')
);
```

Además, los métodos `hasAll` y `missingAll` permiten afirmar la presencia o ausencia de varios atributos simultáneamente:

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->hasAll(['status', 'data'])
        ->missingAll(['message', 'code'])
);
```

Puedes usar el método `hasAny` para determinar si está presente al menos uno de una lista dada de atributos:

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->has('status')
        ->hasAny('data', 'message', 'code')
);
```

<a name="asserting-against-json-collections"></a>
#### Confirmar colecciones JSON

A menudo, tu ruta devolverá una respuesta JSON que contiene varios elementos, como varios usuarios:

```php
Route::get('/users', function () {
    return User::all();
});
```

En estas situaciones, podemos usar el método `has` del objeto JSON fluido para hacer afirmaciones sobre los usuarios incluidos en la respuesta. Por ejemplo, afirmemos que la respuesta JSON contiene tres usuarios. A continuación, haremos algunas afirmaciones sobre el primer usuario de la colección usando el método `first`. El método `first` acepta un closure que recibe otra instancia de JSON afirmable que podemos usar para hacer afirmaciones sobre el primer objeto de la colección JSON:

```php
$response
    ->assertJson(fn (AssertableJson $json) =>
        $json->has(3)
            ->first(fn (AssertableJson $json) =>
                $json->where('id', 1)
                    ->where('name', 'Victoria Faith')
                    ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                    ->missing('password')
                    ->etc()
            )
    );
```

Si deseas hacer las mismas afirmaciones sobre cada elemento de una colección JSON, puedes usar el método `each`:

```php
$response
  ->assertJson(fn (AssertableJson $json) =>
      $json->has(3)
          ->each(fn (AssertableJson $json) =>
              $json->whereType('id', 'integer')
                  ->whereType('name', 'string')
                  ->whereType('email', 'string')
                  ->missing('password')
                  ->etc()
          )
  );
```

<a name="scoping-json-collection-assertions"></a>
#### Delimitar las afirmaciones sobre colecciones JSON

A veces, las rutas de tu aplicación devolverán colecciones JSON a las que se asignan claves con nombre:

```php
Route::get('/users', function () {
    return [
        'meta' => [...],
        'users' => User::all(),
    ];
});
```

Al probar estas rutas, puedes usar el método `has` para afirmar el número de elementos de la colección. Además, puedes usar el método `has` para delimitar una cadena de afirmaciones:

```php
$response
    ->assertJson(fn (AssertableJson $json) =>
        $json->has('meta')
            ->has('users', 3)
            ->has('users.0', fn (AssertableJson $json) =>
                $json->where('id', 1)
                    ->where('name', 'Victoria Faith')
                    ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                    ->missing('password')
                    ->etc()
            )
    );
```

Sin embargo, en lugar de hacer dos llamadas separadas al método `has` para afirmar sobre la colección `users`, puedes hacer una sola llamada que proporcione un closure como tercer parámetro. Al hacerlo, el closure se invocará automáticamente y se aplicará al primer elemento de la colección:

```php
$response
    ->assertJson(fn (AssertableJson $json) =>
        $json->has('meta')
            ->has('users', 3, fn (AssertableJson $json) =>
                $json->where('id', 1)
                    ->where('name', 'Victoria Faith')
                    ->where('email', fn (string $email) => str($email)->is('victoria@gmail.com'))
                    ->missing('password')
                    ->etc()
            )
    );
```

<a name="asserting-json-types"></a>
#### Confirmar tipos JSON

Es posible que solo desees afirmar que las propiedades de la respuesta JSON son de un determinado tipo. La clase `Illuminate\Testing\Fluent\AssertableJson` proporciona los métodos `whereType` y `whereAllType` para lograr precisamente eso:

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->whereType('id', 'integer')
        ->whereAllType([
            'users.0.name' => 'string',
            'meta' => 'array'
        ])
);
```

Puedes especificar varios tipos usando el carácter `|`, o pasando un arreglo de tipos como segundo parámetro al método `whereType`. La afirmación tendrá éxito si el valor de la respuesta es cualquiera de los tipos enumerados:

```php
$response->assertJson(fn (AssertableJson $json) =>
    $json->whereType('name', 'string|null')
        ->whereType('id', ['string', 'integer'])
);
```

Los métodos `whereType` y `whereAllType` reconocen los siguientes tipos: `string`, `integer`, `double`, `boolean`, `array` y `null`.

<a name="testing-file-uploads"></a>
## Probar la carga de archivos

La clase `Illuminate\Http\UploadedFile` proporciona un método `fake` que se puede usar para generar archivos o imágenes ficticios para pruebas. Esto, combinado con el método `fake` de la fachada `Storage`, simplifica en gran medida la prueba de la carga de archivos. Por ejemplo, puedes combinar estas dos características para probar fácilmente un formulario de carga de avatar:

```php tab=Pest
<?php

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;

test('avatars can be uploaded', function () {
    Storage::fake('avatars');

    $file = UploadedFile::fake()->image('avatar.jpg');

    $response = $this->post('/avatar', [
        'avatar' => $file,
    ]);

    Storage::disk('avatars')->assertExists($file->hashName());
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Http\UploadedFile;
use Illuminate\Support\Facades\Storage;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_avatars_can_be_uploaded(): void
    {
        Storage::fake('avatars');

        $file = UploadedFile::fake()->image('avatar.jpg');

        $response = $this->post('/avatar', [
            'avatar' => $file,
        ]);

        Storage::disk('avatars')->assertExists($file->hashName());
    }
}
```

Si deseas afirmar que un archivo dado no existe, puedes usar el método `assertMissing` proporcionado por la fachada `Storage`:

```php
Storage::fake('avatars');

// ...

Storage::disk('avatars')->assertMissing('missing.jpg');
```

<a name="fake-file-customization"></a>
#### Personalizar archivos falsos

Al crear archivos usando el método `fake` proporcionado por la clase `UploadedFile`, puedes especificar el ancho, el alto y el tamaño de la imagen (en kilobytes) para probar mejor las reglas de validación de tu aplicación:

```php
UploadedFile::fake()->image('avatar.jpg', $width, $height)->size(100);
```

Además de crear imágenes, puedes crear archivos de cualquier otro tipo usando el método `create`:

```php
UploadedFile::fake()->create('document.pdf', $sizeInKilobytes);
```

Si es necesario, puedes pasar un argumento `$mimeType` al método para definir explícitamente el tipo MIME que el archivo debe devolver:

```php
UploadedFile::fake()->create(
    'document.pdf', $sizeInKilobytes, 'application/pdf'
);
```

<a name="testing-views"></a>
## Probar vistas

Laravel también te permite representar una vista sin realizar una solicitud HTTP simulada a la aplicación. Para lograrlo, puedes llamar al método `view` dentro de tu prueba. El método `view` acepta el nombre de la vista y un arreglo opcional de datos. El método devuelve una instancia de `Illuminate\Testing\TestView`, que ofrece varios métodos para hacer cómodamente afirmaciones sobre el contenido de la vista:

```php tab=Pest
<?php

test('a welcome view can be rendered', function () {
    $view = $this->view('welcome', ['name' => 'Taylor']);

    $view->assertSee('Taylor');
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_a_welcome_view_can_be_rendered(): void
    {
        $view = $this->view('welcome', ['name' => 'Taylor']);

        $view->assertSee('Taylor');
    }
}
```

La clase `TestView` proporciona los siguientes métodos de afirmación: `assertSee`, `assertSeeHtml`, `assertSeeHtmlInOrder`, `assertSeeInOrder`, `assertSeeText`, `assertSeeTextInOrder`, `assertDontSee`, `assertDontSeeHtml` y `assertDontSeeText`.

Si es necesario, puedes obtener el contenido de la vista representado en bruto convirtiendo la instancia de `TestView` a una cadena:

```php
$contents = (string) $this->view('welcome');
```

<a name="sharing-errors"></a>
#### Compartir errores

Algunas vistas pueden depender de los errores compartidos en la [bolsa de errores global proporcionada por Laravel](/docs/{{version}}/validation#quick-displaying-the-validation-errors). Para rellenar la bolsa de errores con mensajes de error, puedes usar el método `withViewErrors`:

```php
$view = $this->withViewErrors([
    'name' => ['Please provide a valid name.']
])->view('form');

$view->assertSee('Please provide a valid name.');
```

<a name="rendering-blade-and-components"></a>
### Representar Blade y componentes

Si es necesario, puedes usar el método `blade` para evaluar y representar una cadena [Blade](/docs/{{version}}/blade) en bruto. Al igual que el método `view`, el método `blade` devuelve una instancia de `Illuminate\Testing\TestView`:

```php
$view = $this->blade(
    '<x-component :name="$name" />',
    ['name' => 'Taylor']
);

$view->assertSee('Taylor');
```

Puedes usar el método `component` para evaluar y representar un [componente Blade](/docs/{{version}}/blade#components). El método `component` devuelve una instancia de `Illuminate\Testing\TestComponent`:

```php
$view = $this->component(Profile::class, ['name' => 'Taylor']);

$view->assertSee('Taylor');
```

<a name="caching-routes"></a>
## Caché de rutas

Antes de que se ejecute una prueba, Laravel arranca una instancia nueva de la aplicación, lo que incluye recopilar todas las rutas definidas. Si tus aplicaciones tienen muchos archivos de rutas, es posible que desees agregar el trait `Illuminate\Foundation\Testing\WithCachedRoutes` a tus casos de prueba. En las pruebas que usan este trait, las rutas se construyen una vez y se almacenan en memoria, lo que significa que el proceso de recopilación de rutas solo se ejecuta una vez para todo el conjunto de pruebas:

```php tab=Pest
<?php

use App\Http\Controllers\UserController;
use Illuminate\Foundation\Testing\WithCachedRoutes;

pest()->use(WithCachedRoutes::class);

test('basic example', function () {
    $this->get(action([UserController::class, 'index']));

    // ...
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use App\Http\Controllers\UserController;
use Illuminate\Foundation\Testing\WithCachedRoutes;
use Tests\TestCase;

class BasicTest extends TestCase
{
    use WithCachedRoutes;

    /**
     * A basic functional test example.
     */
    public function test_basic_example(): void
    {
        $response = $this->get(action([UserController::class, 'index']));

        // ...
    }
}
```

<a name="available-assertions"></a>
## Aserciones disponibles

<a name="response-assertions"></a>
### Aserciones de respuesta

La clase `Illuminate\Testing\TestResponse` de Laravel proporciona una variedad de métodos de afirmación personalizados que puedes utilizar al probar tu aplicación. Se puede acceder a estas afirmaciones en la respuesta devuelta por los métodos de prueba `json`, `get`, `post`, `put` y `delete`:

<style>
    .collection-method-list > p {
        columns: 14.4em 2; -moz-columns: 14.4em 2; -webkit-columns: 14.4em 2;
    }

    .collection-method-list a {
        display: block;
        overflow: hidden;
        text-overflow: ellipsis;
        white-space: nowrap;
    }
</style>

<div class="collection-method-list" markdown="1">

[assertAccepted](#assert-accepted)
[assertBadRequest](#assert-bad-request)
[assertClientError](#assert-client-error)
[assertConflict](#assert-conflict)
[assertCookie](#assert-cookie)
[assertCookieExpired](#assert-cookie-expired)
[assertCookieNotExpired](#assert-cookie-not-expired)
[assertCookieMissing](#assert-cookie-missing)
[assertCreated](#assert-created)
[assertDontSee](#assert-dont-see)
[assertDontSeeHtml](#assert-dont-see-html)
[assertDontSeeText](#assert-dont-see-text)
[assertDownload](#assert-download)
[assertExactJson](#assert-exact-json)
[assertExactJsonStructure](#assert-exact-json-structure)
[assertFailedDependency](#assert-failed-dependency)
[assertForbidden](#assert-forbidden)
[assertFound](#assert-found)
[assertGone](#assert-gone)
[assertHeader](#assert-header)
[assertHeaderContains](#assert-header-contains)
[assertHeaderMissing](#assert-header-missing)
[assertInternalServerError](#assert-internal-server-error)
[assertJson](#assert-json)
[assertJsonCount](#assert-json-count)
[assertJsonFragment](#assert-json-fragment)
[assertJsonIsArray](#assert-json-is-array)
[assertJsonIsObject](#assert-json-is-object)
[assertJsonMissing](#assert-json-missing)
[assertJsonMissingExact](#assert-json-missing-exact)
[assertJsonMissingValidationErrors](#assert-json-missing-validation-errors)
[assertJsonPath](#assert-json-path)
[assertJsonPaths](#assert-json-paths)
[assertJsonMissingPath](#assert-json-missing-path)
[assertJsonMissingPaths](#assert-json-missing-paths)
[assertJsonStructure](#assert-json-structure)
[assertJsonValidationErrors](#assert-json-validation-errors)
[assertJsonValidationErrorFor](#assert-json-validation-error-for)
[assertLocation](#assert-location)
[assertMethodNotAllowed](#assert-method-not-allowed)
[assertMovedPermanently](#assert-moved-permanently)
[assertContent](#assert-content)
[assertNoContent](#assert-no-content)
[assertStreamed](#assert-streamed)
[assertNotStreamed](#assert-not-streamed)
[assertStreamedContent](#assert-streamed-content)
[assertStreamedJsonContent](#assert-streamed-json-content)
[assertNotFound](#assert-not-found)
[assertOk](#assert-ok)
[assertPaymentRequired](#assert-payment-required)
[assertPlainCookie](#assert-plain-cookie)
[assertRedirect](#assert-redirect)
[assertRedirectBack](#assert-redirect-back)
[assertRedirectBackWithErrors](#assert-redirect-back-with-errors)
[assertRedirectBackWithoutErrors](#assert-redirect-back-without-errors)
[assertRedirectContains](#assert-redirect-contains)
[assertRedirectToAction](#assert-redirect-to-action)
[assertRedirectToRoute](#assert-redirect-to-route)
[assertRedirectToSignedRoute](#assert-redirect-to-signed-route)
[assertRequestTimeout](#assert-request-timeout)
[assertSee](#assert-see)
[assertSeeHtml](#assert-see-html)
[assertSeeHtmlInOrder](#assert-see-html-in-order)
[assertSeeInOrder](#assert-see-in-order)
[assertSeeText](#assert-see-text)
[assertSeeTextInOrder](#assert-see-text-in-order)
[assertServerError](#assert-server-error)
[assertServiceUnavailable](#assert-service-unavailable)
[assertSessionHas](#assert-session-has)
[assertSessionHasInput](#assert-session-has-input)
[assertSessionHasAll](#assert-session-has-all)
[assertSessionHasErrors](#assert-session-has-errors)
[assertSessionHasErrorsIn](#assert-session-has-errors-in)
[assertSessionHasNoErrors](#assert-session-has-no-errors)
[assertSessionDoesntHaveErrors](#assert-session-doesnt-have-errors)
[assertSessionMissing](#assert-session-missing)
[assertSessionMissingInput](#assert-session-missing-input)
[assertStatus](#assert-status)
[assertSuccessful](#assert-successful)
[assertTooManyRequests](#assert-too-many-requests)
[assertUnauthorized](#assert-unauthorized)
[assertUnprocessable](#assert-unprocessable)
[assertUnsupportedMediaType](#assert-unsupported-media-type)
[assertValid](#assert-valid)
[assertInvalid](#assert-invalid)
[assertViewHas](#assert-view-has)
[assertViewHasAll](#assert-view-has-all)
[assertViewIs](#assert-view-is)
[assertViewMissing](#assert-view-missing)

</div>

<a name="assert-accepted"></a>
#### assertAccepted

Afirma que la respuesta tiene un código de estado HTTP de aceptado (202):

```php
$response->assertAccepted();
```

<a name="assert-bad-request"></a>
#### assertBadRequest

Afirma que la respuesta tiene un código de estado HTTP de solicitud incorrecta (400):

```php
$response->assertBadRequest();
```

<a name="assert-client-error"></a>
#### assertClientError

Afirma que la respuesta tiene un código de estado HTTP de error del cliente (>= 400, < 500):

```php
$response->assertClientError();
```

<a name="assert-conflict"></a>
#### assertConflict

Afirma que la respuesta tiene un código de estado HTTP de conflicto (409):

```php
$response->assertConflict();
```

<a name="assert-cookie"></a>
#### assertCookie

Afirma que la respuesta contiene la cookie dada:

```php
$response->assertCookie($cookieName, $value = null);
```

<a name="assert-cookie-expired"></a>
#### assertCookieExpired

Afirma que la respuesta contiene la cookie dada y que ha caducado:

```php
$response->assertCookieExpired($cookieName);
```

<a name="assert-cookie-not-expired"></a>
#### assertCookieNotExpired

Afirma que la respuesta contiene la cookie dada y que no ha caducado:

```php
$response->assertCookieNotExpired($cookieName);
```

<a name="assert-cookie-missing"></a>
#### assertCookieMissing

Afirma que la respuesta no contiene la cookie dada:

```php
$response->assertCookieMissing($cookieName);
```

<a name="assert-created"></a>
#### assertCreated

Afirma que la respuesta tiene un código de estado HTTP 201:

```php
$response->assertCreated();
```

<a name="assert-dont-see"></a>
#### assertDontSee

Afirma que la cadena dada no está contenida en la respuesta devuelta por la aplicación. Esta afirmación escapará automáticamente la cadena dada a menos que pases un segundo argumento de `false`:

```php
$response->assertDontSee($value, $escape = true);
```

<a name="assert-dont-see-html"></a>
#### assertDontSeeHtml

Afirma que la cadena HTML dada no está contenida en la respuesta devuelta por la aplicación. Esta afirmación es un alias de `assertDontSee` con su argumento de escape establecido en `false`:

```php
$response->assertDontSeeHtml($value);
```

<a name="assert-dont-see-text"></a>
#### assertDontSeeText

Afirma que la cadena dada no está contenida en el texto de la respuesta. Esta afirmación escapará automáticamente la cadena dada a menos que pases un segundo argumento de `false`. Este método pasará el contenido de la respuesta a la función PHP `strip_tags` antes de hacer la afirmación:

```php
$response->assertDontSeeText($value, $escape = true);
```

<a name="assert-download"></a>
#### assertDownload

Afirma que la respuesta es una "descarga". Normalmente, esto significa que la ruta invocada que devolvió la respuesta devolvió una respuesta `Response::download`, `BinaryFileResponse` o `Storage::download`:

```php
$response->assertDownload();
```

Si lo deseas, puedes afirmar que al archivo descargable se le asignó un nombre de archivo dado:

```php
$response->assertDownload('image.jpg');
```

<a name="assert-exact-json"></a>
#### assertExactJson

Afirma que la respuesta contiene una coincidencia exacta de los datos JSON dados:

```php
$response->assertExactJson(array $data);
```

<a name="assert-exact-json-structure"></a>
#### assertExactJsonStructure

Afirma que la respuesta contiene una coincidencia exacta de la estructura JSON dada:

```php
$response->assertExactJsonStructure(array $data);
```

Este método es una variante más estricta de [assertJsonStructure](#assert-json-structure). A diferencia de `assertJsonStructure`, este método fallará si la respuesta contiene alguna clave que no esté incluida explícitamente en la estructura JSON esperada.

<a name="assert-failed-dependency"></a>
#### assertFailedDependency

Afirma que la respuesta tiene un código de estado HTTP de dependencia fallida (424):

```php
$response->assertFailedDependency();
```

<a name="assert-forbidden"></a>
#### assertForbidden

Afirma que la respuesta tiene un código de estado HTTP de prohibido (403):

```php
$response->assertForbidden();
```

<a name="assert-found"></a>
#### assertFound

Afirma que la respuesta tiene un código de estado HTTP de encontrado (302):

```php
$response->assertFound();
```

<a name="assert-gone"></a>
#### assertGone

Afirma que la respuesta tiene un código de estado HTTP de desaparecido (410):

```php
$response->assertGone();
```

<a name="assert-header"></a>
#### assertHeader

Afirma que el encabezado y el valor dados están presentes en la respuesta:

```php
$response->assertHeader($headerName, $value = null);
```

<a name="assert-header-contains"></a>
#### assertHeaderContains

Afirma que el encabezado dado contiene un valor de subcadena dado:

```php
$response->assertHeaderContains($headerName, $value);
```

<a name="assert-header-missing"></a>
#### assertHeaderMissing

Afirma que el encabezado dado no está presente en la respuesta:

```php
$response->assertHeaderMissing($headerName);
```

<a name="assert-internal-server-error"></a>
#### assertInternalServerError

Afirma que la respuesta tiene un código de estado HTTP de "Error interno del servidor" (500):

```php
$response->assertInternalServerError();
```

<a name="assert-json"></a>
#### assertJson

Afirma que la respuesta contiene los datos JSON dados:

```php
$response->assertJson(array $data, $strict = false);
```

El método `assertJson` convierte la respuesta en un arreglo para verificar que el arreglo dado existe dentro de la respuesta JSON devuelta por la aplicación. Por lo tanto, si hay otras propiedades en la respuesta JSON, esta prueba seguirá pasando mientras esté presente el fragmento dado.

<a name="assert-json-count"></a>
#### assertJsonCount

Afirma que el JSON de la respuesta tiene un arreglo con el número esperado de elementos en la clave dada:

```php
$response->assertJsonCount($count, $key = null);
```

<a name="assert-json-fragment"></a>
#### assertJsonFragment

Afirma que la respuesta contiene los datos JSON dados en cualquier lugar de la respuesta:

```php
Route::get('/users', function () {
    return [
        'users' => [
            [
                'name' => 'Taylor Otwell',
            ],
        ],
    ];
});

$response->assertJsonFragment(['name' => 'Taylor Otwell']);
```

<a name="assert-json-is-array"></a>
#### assertJsonIsArray

Afirma que el JSON de la respuesta es un arreglo:

```php
$response->assertJsonIsArray();
```

<a name="assert-json-is-object"></a>
#### assertJsonIsObject

Afirma que el JSON de la respuesta es un objeto:

```php
$response->assertJsonIsObject();
```

<a name="assert-json-missing"></a>
#### assertJsonMissing

Afirma que la respuesta no contiene los datos JSON dados:

```php
$response->assertJsonMissing(array $data);
```

<a name="assert-json-missing-exact"></a>
#### assertJsonMissingExact

Afirma que la respuesta no contiene los datos JSON exactos:

```php
$response->assertJsonMissingExact(array $data);
```

<a name="assert-json-missing-validation-errors"></a>
#### assertJsonMissingValidationErrors

Afirma que la respuesta no tiene errores de validación JSON para las claves dadas:

```php
$response->assertJsonMissingValidationErrors($keys);
```

> [!NOTE]
> El método más genérico [assertValid](#assert-valid) se puede usar para afirmar que una respuesta no tiene errores de validación devueltos como JSON **y** que no se almacenó ningún error en la sesión.

<a name="assert-json-path"></a>
#### assertJsonPath

Afirma que la respuesta contiene los datos dados en la ruta especificada:

```php
$response->assertJsonPath($path, $expectedValue);
```

Por ejemplo, si tu aplicación devuelve la siguiente respuesta JSON:

```json
{
    "user": {
        "name": "Steve Schoger"
    }
}
```

Puedes afirmar que la propiedad `name` del objeto `user` coincide con un valor dado de la siguiente manera:

```php
$response->assertJsonPath('user.name', 'Steve Schoger');
```

<a name="assert-json-paths"></a>
#### assertJsonPaths

Afirma que la respuesta contiene los datos dados en las rutas especificadas:

```php
$response->assertJsonPaths(array $paths);
```

Por ejemplo, puedes afirmar varios valores dentro de la respuesta a la vez:

```php
$response->assertJsonPaths([
    'user.name' => 'Steve Schoger',
    'user.email' => fn (string $email) => str($email)->endsWith('@laravel.com'),
]);
```

<a name="assert-json-missing-path"></a>
#### assertJsonMissingPath

Afirma que la respuesta no contiene la ruta dada:

```php
$response->assertJsonMissingPath($path);
```

Por ejemplo, si tu aplicación devuelve la siguiente respuesta JSON:

```json
{
    "user": {
        "name": "Steve Schoger"
    }
}
```

Puedes afirmar que no contiene la propiedad `email` del objeto `user`:

```php
$response->assertJsonMissingPath('user.email');
```

<a name="assert-json-missing-paths"></a>
#### assertJsonMissingPaths

Afirma que la respuesta no contiene las rutas dadas:

```php
$response->assertJsonMissingPaths($paths);
```

Por ejemplo, puedes afirmar que faltan varias rutas en la respuesta:

```php
$response->assertJsonMissingPaths([
    'user.email',
    'user.password',
]);
```

<a name="assert-json-structure"></a>
#### assertJsonStructure

Afirma que la respuesta tiene una estructura JSON dada:

```php
$response->assertJsonStructure(array $structure);
```

Por ejemplo, si la respuesta JSON devuelta por tu aplicación contiene los siguientes datos:

```json
{
    "user": {
        "name": "Steve Schoger"
    }
}
```

Puedes afirmar que la estructura JSON coincide con tus expectativas de la siguiente manera:

```php
$response->assertJsonStructure([
    'user' => [
        'name',
    ]
]);
```

A veces, las respuestas JSON devueltas por tu aplicación pueden contener arreglos de objetos:

```json
{
    "user": [
        {
            "name": "Steve Schoger",
            "age": 55,
            "location": "Earth"
        },
        {
            "name": "Mary Schoger",
            "age": 60,
            "location": "Earth"
        }
    ]
}
```

En esta situación, puedes usar el carácter `*` para afirmar sobre la estructura de todos los objetos del arreglo:

```php
$response->assertJsonStructure([
    'user' => [
        '*' => [
             'name',
             'age',
             'location'
        ]
    ]
]);
```

<a name="assert-json-validation-errors"></a>
#### assertJsonValidationErrors

Afirma que la respuesta tiene los errores de validación JSON dados para las claves dadas. Este método debe usarse al afirmar sobre respuestas en las que los errores de validación se devuelven como una estructura JSON en lugar de almacenarse en la sesión:

```php
$response->assertJsonValidationErrors(array $data, $responseKey = 'errors');
```

> [!NOTE]
> El método más genérico [assertInvalid](#assert-invalid) se puede usar para afirmar que una respuesta tiene errores de validación devueltos como JSON **o** que se almacenaron errores en el almacenamiento de la sesión.

<a name="assert-json-validation-error-for"></a>
#### assertJsonValidationErrorFor

Afirma que la respuesta tiene algún error de validación JSON para la clave dada:

```php
$response->assertJsonValidationErrorFor(string $key, $responseKey = 'errors');
```

<a name="assert-method-not-allowed"></a>
#### assertMethodNotAllowed

Afirma que la respuesta tiene un código de estado HTTP de método no permitido (405):

```php
$response->assertMethodNotAllowed();
```

<a name="assert-moved-permanently"></a>
#### assertMovedPermanently

Afirma que la respuesta tiene un código de estado HTTP de traslado permanente (301):

```php
$response->assertMovedPermanently();
```

<a name="assert-location"></a>
#### assertLocation

Afirma que la respuesta tiene el valor de URI dado en el encabezado `Location`:

```php
$response->assertLocation($uri);
```

<a name="assert-content"></a>
#### assertContent

Afirma que la cadena dada coincide con el contenido de la respuesta:

```php
$response->assertContent($value);
```

<a name="assert-no-content"></a>
#### assertNoContent

Afirma que la respuesta tiene el código de estado HTTP dado y ningún contenido:

```php
$response->assertNoContent($status = 204);
```

<a name="assert-streamed"></a>
#### assertStreamed

Afirma que la respuesta fue una respuesta en flujo:

```php
$response->assertStreamed();
```

<a name="assert-not-streamed"></a>
#### assertNotStreamed

Afirma que la respuesta no fue una respuesta en flujo:

```php
$response->assertNotStreamed();
```

<a name="assert-streamed-content"></a>
#### assertStreamedContent

Afirma que la cadena dada coincide con el contenido de la respuesta en flujo:

```php
$response->assertStreamedContent($value);
```

<a name="assert-streamed-json-content"></a>
#### assertStreamedJsonContent

Afirma que los datos dados coinciden con el contenido de la respuesta JSON en flujo:

```php
$response->assertStreamedJsonContent($value);
```

<a name="assert-not-found"></a>
#### assertNotFound

Afirma que la respuesta tiene un código de estado HTTP de no encontrado (404):

```php
$response->assertNotFound();
```

<a name="assert-ok"></a>
#### assertOk

Afirma que la respuesta tiene un código de estado HTTP 200:

```php
$response->assertOk();
```

<a name="assert-payment-required"></a>
#### assertPaymentRequired

Afirma que la respuesta tiene un código de estado HTTP de pago requerido (402):

```php
$response->assertPaymentRequired();
```

<a name="assert-plain-cookie"></a>
#### assertPlainCookie

Afirma que la respuesta contiene la cookie dada sin cifrar:

```php
$response->assertPlainCookie($cookieName, $value = null);
```

<a name="assert-redirect"></a>
#### assertRedirect

Afirma que la respuesta es una redirección a la URI dada:

```php
$response->assertRedirect($uri = null);
```

<a name="assert-redirect-back"></a>
#### assertRedirectBack

Afirma si la respuesta está redirigiendo a la página anterior:

```php
$response->assertRedirectBack();
```

<a name="assert-redirect-back-with-errors"></a>
#### assertRedirectBackWithErrors

Afirma si la respuesta está redirigiendo a la página anterior y la [sesión tiene los errores dados](#assert-session-has-errors):

```php
$response->assertRedirectBackWithErrors(
    array $keys = [], $format = null, $errorBag = 'default'
);
```

<a name="assert-redirect-back-without-errors"></a>
#### assertRedirectBackWithoutErrors

Afirma si la respuesta está redirigiendo a la página anterior y la sesión no contiene ningún mensaje de error:

```php
$response->assertRedirectBackWithoutErrors();
```

<a name="assert-redirect-contains"></a>
#### assertRedirectContains

Afirma si la respuesta está redirigiendo a una URI que contiene la cadena dada:

```php
$response->assertRedirectContains($string);
```

<a name="assert-redirect-to-action"></a>
#### assertRedirectToAction

Afirma que la respuesta es una redirección a la [acción del controlador](/docs/{{version}}/controllers) dada:

```php
$response->assertRedirectToAction($name, parameters: []);
```

<a name="assert-redirect-to-route"></a>
#### assertRedirectToRoute

Afirma que la respuesta es una redirección a la [ruta con nombre](/docs/{{version}}/routing#named-routes) dada:

```php
$response->assertRedirectToRoute($name, $parameters = []);
```

<a name="assert-redirect-to-signed-route"></a>
#### assertRedirectToSignedRoute

Afirma que la respuesta es una redirección a la [ruta firmada](/docs/{{version}}/urls#signed-urls) dada:

```php
$response->assertRedirectToSignedRoute($name = null, $parameters = []);
```

<a name="assert-request-timeout"></a>
#### assertRequestTimeout

Afirma que la respuesta tiene un código de estado HTTP de tiempo de espera de solicitud (408):

```php
$response->assertRequestTimeout();
```

<a name="assert-see"></a>
#### assertSee

Afirma que la cadena dada está contenida en la respuesta. Esta afirmación escapará automáticamente la cadena dada a menos que pases un segundo argumento de `false`:

```php
$response->assertSee($value, $escape = true);
```

<a name="assert-see-html"></a>
#### assertSeeHtml

Afirma que la cadena HTML dada o el arreglo de cadenas HTML dadas están contenidos en la respuesta. Esta afirmación es un alias de `assertSee` con su argumento de escape establecido en `false`:

```php
$response->assertSeeHtml($value);
```

<a name="assert-see-html-in-order"></a>
#### assertSeeHtmlInOrder

Afirma que las cadenas HTML dadas están contenidas en orden dentro de la respuesta. Esta afirmación es un alias de `assertSeeInOrder` con su argumento de escape establecido en `false`:

```php
$response->assertSeeHtmlInOrder(array $values);
```

<a name="assert-see-in-order"></a>
#### assertSeeInOrder

Afirma que las cadenas dadas están contenidas en orden dentro de la respuesta. Esta afirmación escapará automáticamente las cadenas dadas a menos que pases un segundo argumento de `false`:

```php
$response->assertSeeInOrder(array $values, $escape = true);
```

<a name="assert-see-text"></a>
#### assertSeeText

Afirma que la cadena dada está contenida en el texto de la respuesta. Esta afirmación escapará automáticamente la cadena dada a menos que pases un segundo argumento de `false`. El contenido de la respuesta se pasará a la función PHP `strip_tags` antes de hacer la afirmación:

```php
$response->assertSeeText($value, $escape = true);
```

<a name="assert-see-text-in-order"></a>
#### assertSeeTextInOrder

Afirma que las cadenas dadas están contenidas en orden dentro del texto de la respuesta. Esta afirmación escapará automáticamente las cadenas dadas a menos que pases un segundo argumento de `false`. El contenido de la respuesta se pasará a la función PHP `strip_tags` antes de hacer la afirmación:

```php
$response->assertSeeTextInOrder(array $values, $escape = true);
```

<a name="assert-server-error"></a>
#### assertServerError

Afirma que la respuesta tiene un código de estado HTTP de error del servidor (>= 500 , < 600):

```php
$response->assertServerError();
```

<a name="assert-service-unavailable"></a>
#### assertServiceUnavailable

Afirma que la respuesta tiene un código de estado HTTP de "Servicio no disponible" (503):

```php
$response->assertServiceUnavailable();
```

<a name="assert-session-has"></a>
#### assertSessionHas

Afirma que la sesión contiene un dato dado:

```php
$response->assertSessionHas($key, $value = null);
```

Si es necesario, se puede proporcionar un closure como segundo argumento al método `assertSessionHas`. La afirmación pasará si el closure devuelve `true`:

```php
$response->assertSessionHas($key, function (User $value) {
    return $value->name === 'Taylor Otwell';
});
```

<a name="assert-session-has-input"></a>
#### assertSessionHasInput

Afirma que la sesión tiene un valor dado en el [arreglo de entrada temporal](/docs/{{version}}/responses#redirecting-with-flashed-session-data):

```php
$response->assertSessionHasInput($key, $value = null);
```

Si es necesario, se puede proporcionar una clausura como segundo argumento al método `assertSessionHasInput`. La afirmación pasará si la clausura devuelve `true`:

```php
use Illuminate\Support\Facades\Crypt;

$response->assertSessionHasInput($key, function (string $value) {
    return Crypt::decryptString($value) === 'secret';
});
```

<a name="assert-session-has-all"></a>
#### assertSessionHasAll

Afirma que la sesión contiene un arreglo dado de pares clave/valor:

```php
$response->assertSessionHasAll(array $data);
```

Por ejemplo, si la sesión de tu aplicación contiene las claves `name` y `status`, puedes afirmar que ambas existen y tienen los valores especificados de la siguiente manera:

```php
$response->assertSessionHasAll([
    'name' => 'Taylor Otwell',
    'status' => 'active',
]);
```

<a name="assert-session-has-errors"></a>
#### assertSessionHasErrors

Afirma que la sesión contiene un error para las `$keys` dadas. Si `$keys` es un arreglo asociativo, afirma que la sesión contiene un mensaje de error específico (valor) para cada campo (clave). Este método debe usarse al probar rutas que almacenan errores de validación en la sesión en lugar de devolverlos como una estructura JSON:

```php
$response->assertSessionHasErrors(
    array $keys = [], $format = null, $errorBag = 'default'
);
```

Por ejemplo, para afirmar que los campos `name` y `email` tienen mensajes de error de validación que se almacenaron en la sesión, puedes invocar el método `assertSessionHasErrors` de la siguiente manera:

```php
$response->assertSessionHasErrors(['name', 'email']);
```

O bien, puedes afirmar que un campo dado tiene un mensaje de error de validación particular:

```php
$response->assertSessionHasErrors([
    'name' => 'The given name was invalid.'
]);
```

> [!NOTE]
> El método más genérico [assertInvalid](#assert-invalid) se puede usar para afirmar que una respuesta tiene errores de validación devueltos como JSON **o** que se almacenaron errores en el almacenamiento de la sesión.

<a name="assert-session-has-errors-in"></a>
#### assertSessionHasErrorsIn

Afirma que la sesión contiene un error para las `$keys` dadas dentro de una [bolsa de errores](/docs/{{version}}/validation#named-error-bags) específica. Si `$keys` es un arreglo asociativo, afirma que la sesión contiene un mensaje de error específico (valor) para cada campo (clave), dentro de la bolsa de errores:

```php
$response->assertSessionHasErrorsIn($errorBag, $keys = [], $format = null);
```

<a name="assert-session-has-no-errors"></a>
#### assertSessionHasNoErrors

Afirma que la sesión no tiene errores de validación:

```php
$response->assertSessionHasNoErrors();
```

<a name="assert-session-doesnt-have-errors"></a>
#### assertSessionDoesntHaveErrors

Afirma que la sesión no tiene errores de validación para las claves dadas:

```php
$response->assertSessionDoesntHaveErrors($keys = [], $format = null, $errorBag = 'default');
```

> [!NOTE]
> El método más genérico [assertValid](#assert-valid) se puede usar para afirmar que una respuesta no tiene errores de validación devueltos como JSON **y** que ningún error se almacenó en el almacenamiento de la sesión.

<a name="assert-session-missing"></a>
#### assertSessionMissing

Afirma que la sesión no contiene la clave dada:

```php
$response->assertSessionMissing($key);
```

<a name="assert-session-missing-input"></a>
#### assertSessionMissingInput

Afirma que falta la clave de entrada dada en el arreglo de entrada temporal de la sesión:

```php
$response->assertSessionMissingInput($key);
```

<a name="assert-status"></a>
#### assertStatus

Afirma que la respuesta tiene un código de estado HTTP dado:

```php
$response->assertStatus($code);
```

<a name="assert-successful"></a>
#### assertSuccessful

Afirma que la respuesta tiene un código de estado HTTP exitoso (>= 200 y < 300):

```php
$response->assertSuccessful();
```

<a name="assert-too-many-requests"></a>
#### assertTooManyRequests

Afirma que la respuesta tiene un código de estado HTTP de demasiadas solicitudes (429):

```php
$response->assertTooManyRequests();
```

<a name="assert-unauthorized"></a>
#### assertUnauthorized

Afirma que la respuesta tiene un código de estado HTTP de no autorizado (401):

```php
$response->assertUnauthorized();
```

<a name="assert-unprocessable"></a>
#### assertUnprocessable

Afirma que la respuesta tiene un código de estado HTTP de entidad no procesable (422):

```php
$response->assertUnprocessable();
```

<a name="assert-unsupported-media-type"></a>
#### assertUnsupportedMediaType

Afirma que la respuesta tiene un código de estado HTTP de tipo de medio no admitido (415):

```php
$response->assertUnsupportedMediaType();
```

<a name="assert-valid"></a>
#### assertValid

Afirma que la respuesta no tiene errores de validación para las claves dadas. Este método se puede usar para afirmar sobre respuestas en las que los errores de validación se devuelven como una estructura JSON o en las que los errores de validación se almacenaron en la sesión:

```php
// Assert that no validation errors are present...
$response->assertValid();

// Assert that the given keys do not have validation errors...
$response->assertValid(['name', 'email']);
```

<a name="assert-invalid"></a>
#### assertInvalid

Afirma que la respuesta tiene errores de validación para las claves dadas. Este método se puede usar para afirmar sobre respuestas en las que los errores de validación se devuelven como una estructura JSON o en las que los errores de validación se almacenaron en la sesión:

```php
$response->assertInvalid(['name', 'email']);
```

También puedes afirmar que una clave dada tiene un mensaje de error de validación particular. Al hacerlo, puedes proporcionar el mensaje completo o solo una pequeña parte del mensaje:

```php
$response->assertInvalid([
    'name' => 'The name field is required.',
    'email' => 'valid email address',
]);
```

Si deseas afirmar que los campos dados son los únicos campos con errores de validación, puedes usar el método `assertOnlyInvalid`:

```php
$response->assertOnlyInvalid(['name', 'email']);
```

<a name="assert-view-has"></a>
#### assertViewHas

Afirma que la vista de la respuesta contiene un dato dado:

```php
$response->assertViewHas($key, $value = null);
```

Pasar una clausura como segundo argumento al método `assertViewHas` te permitirá inspeccionar un dato particular de la vista y hacer afirmaciones al respecto:

```php
$response->assertViewHas('user', function (User $user) {
    return $user->name === 'Taylor';
});
```

Además, los datos de la vista se pueden consultar como variables de arreglo en la respuesta, lo que te permite inspeccionarlos convenientemente:

```php tab=Pest
expect($response['name'])->toBe('Taylor');
```

```php tab=PHPUnit
$this->assertEquals('Taylor', $response['name']);
```

<a name="assert-view-has-all"></a>
#### assertViewHasAll

Afirma que la vista de la respuesta tiene una lista dada de datos:

```php
$response->assertViewHasAll(array $data);
```

Este método se puede usar para afirmar que la vista simplemente contiene datos que coinciden con las claves dadas:

```php
$response->assertViewHasAll([
    'name',
    'email',
]);
```

O bien, puedes afirmar que los datos de la vista están presentes y tienen valores específicos:

```php
$response->assertViewHasAll([
    'name' => 'Taylor Otwell',
    'email' => 'taylor@example.com,',
]);
```

<a name="assert-view-is"></a>
#### assertViewIs

Afirma que la ruta devolvió la vista dada:

```php
$response->assertViewIs($value);
```

<a name="assert-view-missing"></a>
#### assertViewMissing

Afirma que la clave de datos dada no se puso a disposición de la vista devuelta en la respuesta de la aplicación:

```php
$response->assertViewMissing($key);
```

<a name="authentication-assertions"></a>
### Aserciones de autenticación

Laravel también proporciona una variedad de afirmaciones relacionadas con la autenticación que puedes utilizar en las pruebas de funcionalidad de tu aplicación. Ten en cuenta que estos métodos se invocan en la propia clase de prueba y no en la instancia de `Illuminate\Testing\TestResponse` devuelta por métodos como `get` y `post`.

<a name="assert-authenticated"></a>
#### assertAuthenticated

Afirma que un usuario está autenticado:

```php
$this->assertAuthenticated($guard = null);
```

<a name="assert-guest"></a>
#### assertGuest

Afirma que un usuario no está autenticado:

```php
$this->assertGuest($guard = null);
```

<a name="assert-authenticated-as"></a>
#### assertAuthenticatedAs

Afirma que un usuario específico está autenticado:

```php
$this->assertAuthenticatedAs($user, $guard = null);
```

<a name="validation-assertions"></a>
## Aserciones de validación

Laravel proporciona dos afirmaciones principales relacionadas con la validación que puedes usar para asegurarte de que los datos proporcionados en tu solicitud eran válidos o no válidos.

<a name="validation-assert-valid"></a>
#### assertValid

Afirma que la respuesta no tiene errores de validación para las claves dadas. Este método se puede usar para afirmar sobre respuestas en las que los errores de validación se devuelven como una estructura JSON o en las que los errores de validación se almacenaron en la sesión:

```php
// Assert that no validation errors are present...
$response->assertValid();

// Assert that the given keys do not have validation errors...
$response->assertValid(['name', 'email']);
```

<a name="validation-assert-invalid"></a>
#### assertInvalid

Afirma que la respuesta tiene errores de validación para las claves dadas. Este método se puede usar para afirmar sobre respuestas en las que los errores de validación se devuelven como una estructura JSON o en las que los errores de validación se almacenaron en la sesión:

```php
$response->assertInvalid(['name', 'email']);
```

También puedes afirmar que una clave dada tiene un mensaje de error de validación particular. Al hacerlo, puedes proporcionar el mensaje completo o solo una pequeña parte del mensaje:

```php
$response->assertInvalid([
    'name' => 'The name field is required.',
    'email' => 'valid email address',
]);
```
