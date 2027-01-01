# Laravel Pennant

- [Introducción](#introduction)
- [Instalación](#installation)
- [Configuración](#configuration)
- [Definición de funcionalidades](#defining-features)
    - [Funcionalidades basadas en clases](#class-based-features)
- [Comprobación de funcionalidades](#checking-features)
    - [Ejecución condicional](#conditional-execution)
    - [El trait `HasFeatures`](#the-has-features-trait)
    - [Directiva de Blade](#blade-directive)
    - [Middleware](#middleware)
    - [Interceptación de comprobaciones de funcionalidades](#intercepting-feature-checks)
    - [Caché en memoria](#in-memory-cache)
- [Ámbito](#scope)
    - [Especificación del ámbito](#specifying-the-scope)
    - [Ámbito global](#global-scope)
    - [Ámbito predeterminado](#default-scope)
    - [Ámbito anulable](#nullable-scope)
    - [Identificación del ámbito](#identifying-scope)
    - [Serialización del ámbito](#serializing-scope)
- [Valores enriquecidos de funcionalidades](#rich-feature-values)
- [Obtención de varias funcionalidades](#retrieving-multiple-features)
- [Carga anticipada](#eager-loading)
- [Actualización de valores](#updating-values)
    - [Actualizaciones en bloque](#bulk-updates)
    - [Purgado de funcionalidades](#purging-features)
- [Pruebas](#testing)
- [Adición de drivers personalizados de Pennant](#adding-custom-pennant-drivers)
    - [Implementación del driver](#implementing-the-driver)
    - [Registro del driver](#registering-the-driver)
    - [Definición externa de funcionalidades](#defining-features-externally)
- [Eventos](#events)

<a name="introduction"></a>
## Introducción

[Laravel Pennant](https://github.com/laravel/pennant) es un paquete sencillo y ligero de marcas de funcionalidades, sin extras innecesarios. Las marcas de funcionalidades permiten lanzar gradualmente nuevas funcionalidades de la aplicación con confianza, probar diseños de interfaz A/B, complementar una estrategia de desarrollo basada en trunk y mucho más.

<a name="installation"></a>
## Instalación

Primero, instale Pennant en su proyecto con el gestor de paquetes Composer:

```shell
composer require laravel/pennant
```

A continuación, debe publicar los archivos de configuración y migración de Pennant con el comando de Artisan `vendor:publish`:

```shell
php artisan vendor:publish --provider="Laravel\Pennant\PennantServiceProvider"
```

Finalmente, debe ejecutar las migraciones de la base de datos de su aplicación. Esto creará una tabla `features` que Pennant utiliza como base de su controlador `database`:

```shell
php artisan migrate
```

<a name="configuration"></a>
## Configuración

Después de publicar los recursos de Pennant, su archivo de configuración se ubicará en `config/pennant.php`. Este archivo de configuración permite especificar el mecanismo de almacenamiento predeterminado que Pennant utilizará para guardar los valores resueltos de los indicadores de funcionalidad.

Pennant incluye compatibilidad para guardar los valores resueltos de los indicadores de funcionalidad en un arreglo en memoria mediante el driver `array`. Como alternativa, Pennant puede guardarlos de forma persistente en una base de datos relacional mediante el driver `database`, que es el mecanismo de almacenamiento predeterminado que utiliza Pennant.

<a name="defining-features"></a>
## Definición de funcionalidades

Para definir una funcionalidad, puede usar el método `define` que ofrece la fachada `Feature`. Deberá indicar un nombre para la funcionalidad, así como una clausura que se invocará para resolver su valor inicial.

Normalmente, las funcionalidades se definen en un proveedor de servicios con la fachada `Feature`. La clausura recibirá el "ámbito" de la comprobación de la funcionalidad. Por lo general, el ámbito es el usuario autenticado actualmente. En este ejemplo, definirá una funcionalidad para lanzar gradualmente una nueva API a los usuarios de su aplicación:

```php
<?php

namespace App\Providers;

use App\Models\User;
use Illuminate\Support\Lottery;
use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        Feature::define('new-api', fn (User $user) => match (true) {
            $user->isInternalTeamMember() => true,
            $user->isHighTrafficCustomer() => false,
            default => Lottery::odds(1 / 100),
        });
    }
}
```

Como se puede observar, tenemos las siguientes reglas para nuestra funcionalidad:

- Todos los miembros del equipo interno deberían estar usando la nueva API.
- Ningún cliente de alto tráfico debería estar usando la nueva API.
- De lo contrario, la funcionalidad se asignará aleatoriamente a los usuarios, con una probabilidad de 1 entre 100 de que esté activa.

La primera vez que se compruebe la funcionalidad `new-api` para un usuario determinado, el driver de almacenamiento guardará el resultado del closure. La siguiente vez que se compruebe la funcionalidad para el mismo usuario, el valor se obtendrá del almacenamiento y el closure no se invocará.

Por comodidad, si la definición de una funcionalidad solo devuelve una lotería, puede omitir por completo la clausura:

    Feature::define('site-redesign', Lottery::odds(1, 1000));

<a name="class-based-features"></a>
### Funcionalidades basadas en clases

Pennant también permite definir funcionalidades basadas en clases. A diferencia de las definiciones basadas en clausuras, no es necesario registrar una funcionalidad basada en clases en un proveedor de servicios. Para crear una funcionalidad basada en clases, puede invocar el comando Artisan `pennant:feature`. De forma predeterminada, la clase de la funcionalidad se colocará en el directorio `app/Features` de su aplicación:

```shell
php artisan pennant:feature NewApi
```

Al escribir una clase de funcionalidad, solo necesita definir un método `resolve`, que se invocará para resolver el valor inicial de la funcionalidad para un ámbito determinado. Nuevamente, el ámbito suele ser el usuario autenticado actualmente:

```php
<?php

namespace App\Features;

use App\Models\User;
use Illuminate\Support\Lottery;

class NewApi
{
    /**
     * Resolver el valor inicial de la característica
     */
    public function resolve(User $user): mixed
    {
        return match (true) {
            $user->isInternalTeamMember() => true,
            $user->isHighTrafficCustomer() => false,
            default => Lottery::odds(1 / 100),
        };
    }
}
```

Si desea resolver manualmente una instancia de una funcionalidad basada en clases, puede invocar el método `instance` de la fachada `Feature`:

```php
use App\Features\NewApi;
use Laravel\Pennant\Feature;

$instance = Feature::instance(NewApi::class);
```

> [!NOTE]
> Las clases de funcionalidades se resuelven a través del [contenedor](/docs/{{version}}/container), por lo que puede inyectar dependencias en el constructor de la clase de funcionalidad cuando sea necesario.

#### Personalización del nombre almacenado de la funcionalidad

De forma predeterminada, Pennant guardará el nombre de clase completo de la clase de funcionalidad. Si desea desacoplar el nombre almacenado de la funcionalidad de la estructura interna de la aplicación, puede agregar el atributo `Name` a la clase de funcionalidad. El valor de este atributo se guardará en lugar del nombre de la clase:

```php
<?php

namespace App\Features;

use Laravel\Pennant\Attributes\Name;

#[Name('new-api')]
class NewApi
{
    // ...
}
```

<a name="checking-features"></a>
## Comprobación de funcionalidades

Para determinar si una funcionalidad está activa, puede usar el método `active` de la fachada `Feature`. De forma predeterminada, las funcionalidades se comprueban para el usuario autenticado actualmente:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Feature;

class PodcastController
{
    /**
     * Mostrar un listado del recurso
     */
    public function index(Request $request): Response
    {
        return Feature::active('new-api')
            ? $this->resolveNewApiResponse($request)
            : $this->resolveLegacyApiResponse($request);
    }

    // ...
}
```

Aunque las funcionalidades se comprueban de forma predeterminada con el usuario autenticado actualmente, puede comprobar fácilmente la funcionalidad con otro usuario o [ámbito](#scope). Para lograrlo, use el método `for` que ofrece la fachada `Feature`:

```php
return Feature::for($user)->active('new-api')
    ? $this->resolveNewApiResponse($request)
    : $this->resolveLegacyApiResponse($request);
```

Pennant también ofrece algunos métodos de conveniencia adicionales que pueden ser útiles para determinar si una funcionalidad está activa o no:

```php
// Determine if all of the given features are active...
Feature::allAreActive(['new-api', 'site-redesign']);

// Determine if any of the given features are active...
Feature::someAreActive(['new-api', 'site-redesign']);

// Determine if a feature is inactive...
Feature::inactive('new-api');

// Determine if all of the given features are inactive...
Feature::allAreInactive(['new-api', 'site-redesign']);

// Determine if any of the given features are inactive...
Feature::someAreInactive(['new-api', 'site-redesign']);
```

> [!NOTE]
> Al usar Pennant fuera de un contexto HTTP, como en un comando de Artisan o en un trabajo en cola, normalmente debería [especificar explícitamente el ámbito de la funcionalidad](#specifying-the-scope). Como alternativa, puede definir un [ámbito predeterminado](#default-scope) que tenga en cuenta tanto los contextos HTTP autenticados como los no autenticados.

<a name="checking-class-based-features"></a>
#### Comprobación de funcionalidades basadas en clases

Para las funcionalidades basadas en clases, debe indicar el nombre de la clase al comprobar la funcionalidad:

```php
<?php

namespace App\Http\Controllers;

use App\Features\NewApi;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Feature;

class PodcastController
{
    /**
     * Mostrar un listado del recurso
     */
    public function index(Request $request): Response
    {
        return Feature::active(NewApi::class)
            ? $this->resolveNewApiResponse($request)
            : $this->resolveLegacyApiResponse($request);
    }

    // ...
}
```

<a name="conditional-execution"></a>
### Ejecución condicional

El método `when` puede usarse para ejecutar de forma fluida un closure determinado si una funcionalidad está activa. Además, puede indicarse un segundo closure, que se ejecutará si la funcionalidad está inactiva:

```php
<?php

namespace App\Http\Controllers;

use App\Features\NewApi;
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Feature;

class PodcastController
{
    /**
     * Mostrar un listado del recurso
     */
    public function index(Request $request): Response
    {
        return Feature::when(NewApi::class,
            fn () => $this->resolveNewApiResponse($request),
            fn () => $this->resolveLegacyApiResponse($request),
        );
    }

    // ...
}
```

El método `unless` es el inverso del método `when` y ejecuta la primera clausura si la funcionalidad está inactiva:

```php
return Feature::unless(NewApi::class,
    fn () => $this->resolveLegacyApiResponse($request),
    fn () => $this->resolveNewApiResponse($request),
);
```

<a name="the-has-features-trait"></a>
### El trait `HasFeatures`

El trait `HasFeatures` de Pennant puede agregarse al modelo `User` de su aplicación (o a cualquier otro modelo que tenga funcionalidades) para ofrecer una manera fluida y conveniente de comprobar funcionalidades directamente desde el modelo:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Laravel\Pennant\Concerns\HasFeatures;

class User extends Authenticatable
{
    use HasFeatures;

    // ...
}
```

Una vez agregado el trait a su modelo, puede comprobar fácilmente las funcionalidades invocando el método `features`:

```php
if ($user->features()->active('new-api')) {
    // ...
}
```

Por supuesto, el método `features` también permite acceder a muchos otros métodos convenientes para interactuar con las funcionalidades:

```php
// Values...
$value = $user->features()->value('purchase-button');
$values = $user->features()->values(['new-api', 'purchase-button']);

// State...
$user->features()->active('new-api');
$user->features()->allAreActive(['new-api', 'server-api']);
$user->features()->someAreActive(['new-api', 'server-api']);

$user->features()->inactive('new-api');
$user->features()->allAreInactive(['new-api', 'server-api']);
$user->features()->someAreInactive(['new-api', 'server-api']);

// Ejecución condicional
$user->features()->when('new-api',
    fn () => /* ... */,
    fn () => /* ... */,
);

$user->features()->unless('new-api',
    fn () => /* ... */,
    fn () => /* ... */,
);
```

<a name="blade-directive"></a>
### Directiva de Blade

Para que comprobar funcionalidades en Blade sea una experiencia fluida, Pennant ofrece las directivas `@feature` y `@featureany`:

```blade
@feature('site-redesign')
    <!-- 'site-redesign' is active -->
@else
    <!-- 'site-redesign' is inactive -->
@endfeature

@featureany(['site-redesign', 'beta'])
    <!-- 'site-redesign' or `beta` is active -->
@endfeatureany
```

<a name="middleware"></a>
### Middleware

Pennant también incluye un [middleware](/docs/{{version}}/middleware) que puede usarse para verificar que el usuario autenticado actualmente tenga acceso a una funcionalidad antes incluso de que se invoque una ruta. Puede asignar el middleware a una ruta y especificar las funcionalidades necesarias para acceder a ella. Si alguna de las funcionalidades especificadas está inactiva para el usuario autenticado actualmente, la ruta devolverá una respuesta HTTP `400 Bad Request`. Pueden pasarse varias funcionalidades al método estático `using`.

```php
use Illuminate\Support\Facades\Route;
use Laravel\Pennant\Middleware\EnsureFeaturesAreActive;

Route::get('/api/servers', function () {
    // ...
})->middleware(EnsureFeaturesAreActive::using('new-api', 'servers-api'));
```

<a name="customizing-the-response"></a>
#### Personalización de la respuesta

Si desea personalizar la respuesta que devuelve el middleware cuando una de las funcionalidades enumeradas está inactiva, puede usar el método `whenInactive` que ofrece el middleware `EnsureFeaturesAreActive`. Normalmente, este método debe invocarse dentro del método `boot` de uno de los proveedores de servicios de su aplicación:

```php
use Illuminate\Http\Request;
use Illuminate\Http\Response;
use Laravel\Pennant\Middleware\EnsureFeaturesAreActive;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    EnsureFeaturesAreActive::whenInactive(
        function (Request $request, array $features) {
            return new Response(status: 403);
        }
    );

    // ...
}
```

<a name="intercepting-feature-checks"></a>
### Interceptación de comprobaciones de funcionalidades

A veces puede ser útil realizar algunas comprobaciones en memoria antes de obtener el valor almacenado de una funcionalidad determinada. Suponga que está desarrollando una nueva API detrás de un indicador de funcionalidad y desea poder deshabilitar la nueva API sin perder ninguno de los valores resueltos de la funcionalidad en el almacenamiento. Si detecta un error en la nueva API, podría deshabilitarla fácilmente para todos excepto para los miembros del equipo interno, corregir el error y luego volver a habilitar la nueva API para los usuarios que anteriormente tenían acceso a la funcionalidad.

Puede lograrlo con el método `before` de una [funcionalidad basada en clases](#class-based-features). Cuando está presente, el método `before` siempre se ejecuta en memoria antes de obtener el valor del almacenamiento. Si el método devuelve un valor distinto de `null`, ese valor se utilizará en lugar del valor almacenado de la funcionalidad durante toda la solicitud:

```php
<?php

namespace App\Features;

use App\Models\User;
use Illuminate\Support\Facades\Config;
use Illuminate\Support\Lottery;

class NewApi
{
    /**
     * Ejecutar una comprobación siempre en memoria antes de recuperar el valor almacenado
     */
    public function before(User $user): mixed
    {
        if (Config::get('features.new-api.disabled')) {
            return $user->isInternalTeamMember();
        }
    }

    /**
     * Resolver el valor inicial de la característica
     */
    public function resolve(User $user): mixed
    {
        return match (true) {
            $user->isInternalTeamMember() => true,
            $user->isHighTrafficCustomer() => false,
            default => Lottery::odds(1 / 100),
        };
    }
}
```

También podría usar esta capacidad para programar el lanzamiento global de una funcionalidad que anteriormente estaba detrás de un indicador de funcionalidad:

```php
<?php

namespace App\Features;

use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Config;

class NewApi
{
    /**
     * Ejecutar una comprobación siempre en memoria antes de recuperar el valor almacenado
     */
    public function before(User $user): mixed
    {
        if (Config::get('features.new-api.disabled')) {
            return $user->isInternalTeamMember();
        }

        if (Carbon::parse(Config::get('features.new-api.rollout-date'))->isPast()) {
            return true;
        }
    }

    // ...
}
```

<a name="in-memory-cache"></a>
### Caché en memoria

Al comprobar una funcionalidad, Pennant creará una caché en memoria del resultado. Si está usando el driver `database`, esto significa que volver a comprobar el mismo indicador de funcionalidad dentro de una sola solicitud no activará consultas adicionales a la base de datos. Esto también garantiza que la funcionalidad tenga un resultado consistente durante toda la solicitud.

Si necesita vaciar manualmente la caché en memoria, puede usar el método `flushCache` que ofrece la fachada `Feature`:

```php
Feature::flushCache();
```

<a name="scope"></a>
## Ámbito

<a name="specifying-the-scope"></a>
### Especificación del ámbito

Como se mencionó, las funcionalidades normalmente se comprueban con el usuario autenticado actualmente. Sin embargo, esto no siempre se adapta a sus necesidades. Por lo tanto, es posible especificar el ámbito con el que desea comprobar una funcionalidad determinada mediante el método `for` de la fachada `Feature`:

```php
return Feature::for($user)->active('new-api')
    ? $this->resolveNewApiResponse($request)
    : $this->resolveLegacyApiResponse($request);
```

Por supuesto, los ámbitos de las funcionalidades no se limitan a los "usuarios". Suponga que ha creado una nueva experiencia de facturación que está lanzando a equipos completos en lugar de a usuarios individuales. Tal vez desee que los equipos más antiguos tengan un lanzamiento más lento que los equipos más recientes. Su clausura de resolución de la funcionalidad podría ser similar a la siguiente:

```php
use App\Models\Team;
use Illuminate\Support\Carbon;
use Illuminate\Support\Lottery;
use Laravel\Pennant\Feature;

Feature::define('billing-v2', function (Team $team) {
    if ($team->created_at->isAfter(new Carbon('1st Jan, 2023'))) {
        return true;
    }

    if ($team->created_at->isAfter(new Carbon('1st Jan, 2019'))) {
        return Lottery::odds(1 / 100);
    }

    return Lottery::odds(1 / 1000);
});
```

Observará que la clausura que hemos definido no espera un `User`, sino un modelo `Team`. Para determinar si esta funcionalidad está activa para el equipo de un usuario, debe pasar el equipo al método `for` que ofrece la fachada `Feature`:

```php
if (Feature::for($user->team)->active('billing-v2')) {
    return redirect('/billing/v2');
}

// ...
```

<a name="global-scope"></a>
### Ámbito global

Para comprobar o interactuar con una funcionalidad usando un ámbito global, independientemente del mecanismo de resolución de ámbito predeterminado configurado, use el método `globally`. Esto es útil para indicadores de funcionalidad de toda la aplicación, como habilitar temporalmente el comportamiento de mantenimiento o lanzar una funcionalidad a todos los usuarios:

```php
Feature::globally()->active('new-api');

Feature::globally()->activate('new-api');
```

<a name="default-scope"></a>
### Ámbito predeterminado

También es posible personalizar el ámbito predeterminado que Pennant utiliza para comprobar las funcionalidades. Por ejemplo, tal vez todas sus funcionalidades se comprueben con el equipo del usuario autenticado actualmente y no con el usuario. En lugar de tener que llamar a `Feature::for($user->team)` cada vez que comprueba una funcionalidad, puede especificar el equipo como ámbito predeterminado. Normalmente, esto debe hacerse en uno de los proveedores de servicios de su aplicación:

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Auth;
use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        Feature::resolveScopeUsing(fn ($driver) => Auth::user()?->team);

        // ...
    }
}
```

Si no se indica explícitamente ningún ámbito mediante el método `for`, la comprobación de la funcionalidad utilizará ahora el equipo del usuario autenticado actualmente como ámbito predeterminado:

```php
Feature::active('billing-v2');

// Is now equivalent to...

Feature::for($user->team)->active('billing-v2');
```

<a name="nullable-scope"></a>
### Ámbito anulable

Si el ámbito que indica al comprobar una funcionalidad es `null` y la definición de la funcionalidad no admite `null` mediante un tipo anulable o al incluir `null` en un tipo de unión, Pennant devolverá automáticamente `false` como valor de resultado de la funcionalidad.

Por lo tanto, si el ámbito que pasa a una funcionalidad podría ser `null` y desea que se invoque el resolver de valores de la funcionalidad, debe tenerlo en cuenta en la definición de la funcionalidad. Un ámbito `null` puede producirse si comprueba una funcionalidad dentro de un comando de Artisan, un trabajo en cola o una ruta no autenticada. Como normalmente no hay un usuario autenticado en estos contextos, el ámbito predeterminado será `null`.

Si no siempre [especifica explícitamente el ámbito de su funcionalidad](#specifying-the-scope), debe asegurarse de que el tipo del ámbito sea "anulable" y gestionar el valor de ámbito `null` dentro de la lógica de definición de su funcionalidad:

```php
use App\Models\User;
use Illuminate\Support\Lottery;
use Laravel\Pennant\Feature;

Feature::define('new-api', fn (User $user) => match (true) {// [tl! remove]
Feature::define('new-api', fn (User|null $user) => match (true) {// [tl! add]
    $user === null => true,// [tl! add]
    $user->isInternalTeamMember() => true,
    $user->isHighTrafficCustomer() => false,
    default => Lottery::odds(1 / 100),
});
```

<a name="identifying-scope"></a>
### Identificación del ámbito

Los controladores de almacenamiento integrados `array` y `database` de Pennant saben cómo guardar correctamente los identificadores de ámbito para todos los tipos de datos de PHP, así como para los modelos de Eloquent. Sin embargo, si su aplicación utiliza un controlador de Pennant de terceros, ese controlador podría no saber cómo guardar correctamente un identificador para un modelo de Eloquent u otros tipos personalizados de su aplicación.

En vista de esto, Pennant permite dar formato a los valores de ámbito para su almacenamiento implementando el contrato `FeatureScopeable` en los objetos de su aplicación que se utilizan como ámbitos de Pennant.

Por ejemplo, suponga que está usando dos drivers de funcionalidades diferentes en una sola aplicación: el driver integrado `database` y un driver de terceros "Flag Rocket". El driver "Flag Rocket" no sabe cómo guardar correctamente un modelo de Eloquent. En su lugar, requiere una instancia de `FlagRocketUser`. Al implementar el método `toFeatureIdentifier` definido por el contrato `FeatureScopeable`, puede personalizar el valor de ámbito almacenable que se proporciona a cada driver utilizado por su aplicación:

```php
<?php

namespace App\Models;

use FlagRocket\FlagRocketUser;
use Illuminate\Database\Eloquent\Model;
use Laravel\Pennant\Contracts\FeatureScopeable;

class User extends Model implements FeatureScopeable
{
    /**
     * Convertir el objeto a un identificador de ámbito de característica para el controlador dado
     */
    public function toFeatureIdentifier(string $driver): mixed
    {
        return match($driver) {
            'database' => $this,
            'flag-rocket' => FlagRocketUser::fromId($this->flag_rocket_id),
        };
    }
}
```

<a name="serializing-scope"></a>
### Serialización del ámbito

De forma predeterminada, Pennant utilizará un nombre de clase completo al guardar una funcionalidad asociada a un modelo de Eloquent. Si ya está utilizando un [morph map de Eloquent](/docs/{{version}}/eloquent-relationships#custom-polymorphic-types), puede optar por que Pennant también utilice el morph map para desacoplar la funcionalidad almacenada de la estructura de su aplicación.

Para lograrlo, después de definir su morph map de Eloquent en un proveedor de servicios, puede invocar el método `useMorphMap` de la fachada `Feature`:

```php
use Illuminate\Database\Eloquent\Relations\Relation;
use Laravel\Pennant\Feature;

Relation::enforceMorphMap([
    'post' => 'App\Models\Post',
    'video' => 'App\Models\Video',
]);

Feature::useMorphMap();
```

<a name="rich-feature-values"></a>
## Valores enriquecidos de funcionalidades

Hasta ahora, hemos mostrado principalmente las funcionalidades como si estuvieran en un estado binario, es decir, "activas" o "inactivas", pero Pennant también permite guardar valores enriquecidos.

Por ejemplo, suponga que está probando tres colores nuevos para el botón "Buy now" de su aplicación. En lugar de devolver `true` o `false` desde la definición de la funcionalidad, puede devolver una cadena:

```php
use Illuminate\Support\Arr;
use Laravel\Pennant\Feature;

Feature::define('purchase-button', fn (User $user) => Arr::random([
    'blue-sapphire',
    'seafoam-green',
    'tart-orange',
]));
```

Puede obtener el valor de la funcionalidad `purchase-button` mediante el método `value`:

```php
$color = Feature::value('purchase-button');
```

La directiva de Blade incluida en Pennant también facilita renderizar contenido de forma condicional según el valor actual de la funcionalidad:

```blade
@feature('purchase-button', 'blue-sapphire')
    <!-- 'blue-sapphire' is active -->
@elsefeature('purchase-button', 'seafoam-green')
    <!-- 'seafoam-green' is active -->
@elsefeature('purchase-button', 'tart-orange')
    <!-- 'tart-orange' is active -->
@endfeature
```

> [!NOTE]
> Al usar valores enriquecidos, es importante saber que una funcionalidad se considera "activa" cuando su valor es distinto de `false`.

Al llamar al método [condicional `when`](#conditional-execution), el valor enriquecido de la funcionalidad se proporcionará a la primera clausura:

```php
Feature::when('purchase-button',
    fn ($color) => /* ... */,
    fn () => /* ... */,
);
```

Del mismo modo, al llamar al método condicional `unless`, el valor enriquecido de la funcionalidad se proporcionará a la segunda clausura opcional:

```php
Feature::unless('purchase-button',
    fn () => /* ... */,
    fn ($color) => /* ... */,
);
```

<a name="retrieving-multiple-features"></a>
## Obtención de varias funcionalidades

El método `values` permite obtener varias funcionalidades para un ámbito determinado:

```php
Feature::values(['billing-v2', 'purchase-button']);

// [
//     'billing-v2' => false,
//     'purchase-button' => 'blue-sapphire',
// ]
```

Como alternativa, puede usar el método `all` para obtener los valores de todas las funcionalidades definidas para un ámbito determinado:

```php
Feature::all();

// [
//     'billing-v2' => false,
//     'purchase-button' => 'blue-sapphire',
//     'site-redesign' => true,
// ]
```

Sin embargo, las funcionalidades basadas en clases se registran dinámicamente y Pennant no las conoce hasta que se comprueban explícitamente. Esto significa que las funcionalidades basadas en clases de su aplicación podrían no aparecer en los resultados que devuelve el método `all` si no se han comprobado ya durante la solicitud actual.

Si desea asegurarse de que las clases de funcionalidades siempre se incluyan al usar el método `all`, puede utilizar las capacidades de descubrimiento de funcionalidades de Pennant. Para comenzar, invoque el método `discover` en uno de los proveedores de servicios de su aplicación:

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        Feature::discover();

        // ...
    }
}
```

El método `discover` registrará todas las clases de funcionalidades del directorio `app/Features` de su aplicación. El método `all` ahora incluirá estas clases en sus resultados, independientemente de si se han comprobado durante la solicitud actual:

```php
Feature::all();

// [
//     'App\Features\NewApi' => true,
//     'billing-v2' => false,
//     'purchase-button' => 'blue-sapphire',
//     'site-redesign' => true,
// ]
```

<a name="eager-loading"></a>
## Carga anticipada

Aunque Pennant mantiene una caché en memoria de todas las funcionalidades resueltas para una sola solicitud, todavía es posible encontrarse con problemas de rendimiento. Para aliviarlo, Pennant ofrece la posibilidad de cargar anticipadamente los valores de las funcionalidades.

Para ilustrar esto, suponga que estamos comprobando si una funcionalidad está activa dentro de un bucle:

```php
use Laravel\Pennant\Feature;

foreach ($users as $user) {
    if (Feature::for($user)->active('notifications-beta')) {
        $user->notify(new RegistrationSuccess);
    }
}
```

Si suponemos que estamos usando el driver `database`, este código ejecutará una consulta a la base de datos por cada usuario del bucle, con lo que ejecutará potencialmente cientos de consultas. Sin embargo, usando el método `load` de Pennant, podemos eliminar este posible cuello de botella de rendimiento cargando anticipadamente los valores de la funcionalidad para una colección de usuarios o ámbitos:

```php
Feature::for($users)->load(['notifications-beta']);

foreach ($users as $user) {
    if (Feature::for($user)->active('notifications-beta')) {
        $user->notify(new RegistrationSuccess);
    }
}
```

Para cargar los valores de las funcionalidades solo cuando aún no se hayan cargado, puede usar el método `loadMissing`:

```php
Feature::for($users)->loadMissing([
    'new-api',
    'purchase-button',
    'notifications-beta',
]);
```

Puede cargar todas las funcionalidades definidas usando el método `loadAll`:

```php
Feature::for($users)->loadAll();
```

<a name="updating-values"></a>
## Actualización de valores

Cuando el valor de una funcionalidad se resuelve por primera vez, el driver subyacente guardará el resultado en el almacenamiento. Esto suele ser necesario para garantizar una experiencia consistente para sus usuarios en las distintas solicitudes. Sin embargo, a veces puede que desee actualizar manualmente el valor almacenado de la funcionalidad.

Para lograrlo, puede usar los métodos `activate` y `deactivate` para activar o desactivar una funcionalidad:

```php
use Laravel\Pennant\Feature;

// Activate the feature for the default scope...
Feature::activate('new-api');

// Deactivate the feature for the given scope...
Feature::for($user->team)->deactivate('billing-v2');
```

También es posible establecer manualmente un valor enriquecido para una funcionalidad indicando un segundo argumento al método `activate`:

```php
Feature::activate('purchase-button', 'seafoam-green');
```

Para indicar a Pennant que olvide el valor almacenado de una funcionalidad, puede usar el método `forget`. Cuando la funcionalidad vuelva a comprobarse, Pennant resolverá su valor a partir de su definición:

```php
Feature::forget('purchase-button');
```

<a name="bulk-updates"></a>
### Actualizaciones en bloque

Para actualizar en bloque los valores almacenados de las funcionalidades, puede usar los métodos `activateForEveryone` y `deactivateForEveryone`.

Por ejemplo, suponga que ahora confía en la estabilidad de la funcionalidad `new-api` y ha elegido el mejor color para el botón `'purchase-button'` de su flujo de pago; puede actualizar en consecuencia el valor almacenado para todos los usuarios:

```php
use Laravel\Pennant\Feature;

Feature::activateForEveryone('new-api');

Feature::activateForEveryone('purchase-button', 'seafoam-green');
```

Como alternativa, puede desactivar la funcionalidad para todos los usuarios:

```php
Feature::deactivateForEveryone('new-api');
```

> [!NOTE]
> Esto solo actualizará los valores resueltos de las funcionalidades que haya guardado el driver de almacenamiento de Pennant. También deberá actualizar la definición de la funcionalidad en su aplicación.

<a name="purging-features"></a>
### Purgado de funcionalidades

A veces puede ser útil purgar por completo una funcionalidad del almacenamiento. Esto suele ser necesario si ha eliminado la funcionalidad de su aplicación o ha realizado ajustes en su definición que desea lanzar a todos los usuarios.

Puede eliminar todos los valores almacenados de una funcionalidad usando el método `purge`:

```php
// Purging a single feature...
Feature::purge('new-api');

// Purging multiple features...
Feature::purge(['new-api', 'purchase-button']);
```

Si desea purgar _todas_ las funcionalidades del almacenamiento, puede invocar el método `purge` sin ningún argumento:

```php
Feature::purge();
```

Como puede ser útil purgar funcionalidades como parte del proceso de despliegue de su aplicación, Pennant incluye un comando de Artisan `pennant:purge` que purgará del almacenamiento las funcionalidades indicadas:

```shell
php artisan pennant:purge new-api

php artisan pennant:purge new-api purchase-button
```

También es posible purgar todas las funcionalidades _excepto_ las incluidas en una lista determinada. Por ejemplo, suponga que desea purgarlas todas, pero conservar en el almacenamiento los valores de las funcionalidades "new-api" y "purchase-button". Para ello, puede pasar esos nombres de funcionalidad a la opción `--except`:

```shell
php artisan pennant:purge --except=new-api --except=purchase-button
```

Por comodidad, el comando `pennant:purge` también admite una marca `--except-registered`. Esta marca indica que deben purgarse todas las funcionalidades excepto las registradas explícitamente en un proveedor de servicios:

```shell
php artisan pennant:purge --except-registered
```

<a name="testing"></a>
## Pruebas

Al probar código que interactúa con indicadores de funcionalidad, la forma más sencilla de controlar el valor que devuelve el indicador de funcionalidad en sus pruebas es simplemente volver a definir la funcionalidad. Por ejemplo, suponga que tiene la siguiente funcionalidad definida en uno de los proveedores de servicios de su aplicación:

```php
use Illuminate\Support\Arr;
use Laravel\Pennant\Feature;

Feature::define('purchase-button', fn () => Arr::random([
    'blue-sapphire',
    'seafoam-green',
    'tart-orange',
]));
```

Para modificar el valor que devuelve la funcionalidad en sus pruebas, puede volver a definirla al principio de la prueba. La siguiente prueba siempre pasará, aunque la implementación de `Arr::random()` siga presente en el proveedor de servicios:

```php tab=Pest
use Laravel\Pennant\Feature;

test('it can control feature values', function () {
    Feature::define('purchase-button', 'seafoam-green');

    expect(Feature::value('purchase-button'))->toBe('seafoam-green');
});
```

```php tab=PHPUnit
use Laravel\Pennant\Feature;

public function test_it_can_control_feature_values()
{
    Feature::define('purchase-button', 'seafoam-green');

    $this->assertSame('seafoam-green', Feature::value('purchase-button'));
}
```

Ese enfoque también se puede usar para las funcionalidades basadas en clases:

```php tab=Pest
use Laravel\Pennant\Feature;

test('it can control feature values', function () {
    Feature::define(NewApi::class, true);

    expect(Feature::value(NewApi::class))->toBeTrue();
});
```

```php tab=PHPUnit
use App\Features\NewApi;
use Laravel\Pennant\Feature;

public function test_it_can_control_feature_values()
{
    Feature::define(NewApi::class, true);

    $this->assertTrue(Feature::value(NewApi::class));
}
```

Si su funcionalidad devuelve una instancia de `Lottery`, hay algunas [funciones auxiliares de prueba útiles](/docs/{{version}}/helpers#testing-lotteries).

<a name="store-configuration"></a>
#### Configuración del almacén

Puede configurar el almacén que Pennant utilizará durante las pruebas definiendo la variable de entorno `PENNANT_STORE` en el archivo `phpunit.xml` de su aplicación:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<phpunit colors="true">
    <!-- ... -->
    <php>
        <env name="PENNANT_STORE" value="array"/>
        <!-- ... -->
    </php>
</phpunit>
```

<a name="adding-custom-pennant-drivers"></a>
## Adición de drivers personalizados de Pennant

<a name="implementing-the-driver"></a>
#### Implementación del driver

Si ninguno de los drivers de almacenamiento existentes de Pennant se adapta a las necesidades de su aplicación, puede escribir su propio driver de almacenamiento. Su driver personalizado debe implementar la interfaz `Laravel\Pennant\Contracts\Driver`:

```php
<?php

namespace App\Extensions;

use Laravel\Pennant\Contracts\Driver;

class RedisFeatureDriver implements Driver
{
    public function define(string $feature, callable $resolver): void {}
    public function defined(): array {}
    public function getAll(array $features): array {}
    public function get(string $feature, mixed $scope): mixed {}
    public function set(string $feature, mixed $scope, mixed $value): void {}
    public function setForAllScopes(string $feature, mixed $value): void {}
    public function delete(string $feature, mixed $scope): void {}
    public function purge(array|null $features): void {}
}
```

Ahora solo falta implementar cada uno de estos métodos con una conexión a Redis. Para ver un ejemplo de cómo implementar cada uno de estos métodos, consulte `Laravel\Pennant\Drivers\DatabaseDriver` en el [código fuente de Pennant](https://github.com/laravel/pennant/blob/1.x/src/Drivers/DatabaseDriver.php)

> [!NOTE]
> Laravel no incluye un directorio que contenga sus extensiones. Puede colocarlas donde desee. En este ejemplo, hemos creado un directorio `Extensions` para alojar `RedisFeatureDriver`.

<a name="registering-the-driver"></a>
#### Registro del driver

Una vez implementado su driver, ya puede registrarlo en Laravel. Para agregar drivers adicionales a Pennant, puede usar el método `extend` que ofrece la fachada `Feature`. Debe llamar al método `extend` desde el método `boot` de un [proveedor de servicios](/docs/{{version}}/providers) de su aplicación:

```php
<?php

namespace App\Providers;

use App\Extensions\RedisFeatureDriver;
use Illuminate\Contracts\Foundation\Application;
use Illuminate\Support\ServiceProvider;
use Laravel\Pennant\Feature;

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
        Feature::extend('redis', function (Application $app) {
            return new RedisFeatureDriver($app->make('redis'), $app->make('events'), []);
        });
    }
}
```

Una vez registrado el driver, puede usar el driver `redis` en el archivo de configuración `config/pennant.php` de su aplicación:

```php
'stores' => [

    'redis' => [
        'driver' => 'redis',
        'connection' => null,
    ],

    // ...

],
```

<a name="defining-features-externally"></a>
### Definición externa de funcionalidades

Si su controlador es un envoltorio de una plataforma de marcas de funcionalidades de terceros, probablemente definirá las funcionalidades en la plataforma en lugar de usar el método `Feature::define` de Pennant. Si ese es el caso, su controlador personalizado también debe implementar la interfaz `Laravel\Pennant\Contracts\DefinesFeaturesExternally`:

```php
<?php

namespace App\Extensions;

use Laravel\Pennant\Contracts\Driver;
use Laravel\Pennant\Contracts\DefinesFeaturesExternally;

class FeatureFlagServiceDriver implements Driver, DefinesFeaturesExternally
{
    /**
     * Obtener las características definidas para el ámbito dado
     */
    public function definedFeaturesForScope(mixed $scope): array {}

    /* ... */
}
```

El método `definedFeaturesForScope` debe devolver una lista de nombres de funcionalidad definidos para el ámbito indicado.

<a name="events"></a>
## Eventos

Pennant envía una variedad de eventos que pueden ser útiles para rastrear los indicadores de funcionalidad en toda su aplicación.

### `Laravel\Pennant\Events\FeatureRetrieved`

Este evento se envía cada vez que se [comprueba una funcionalidad](#checking-features). Este evento puede ser útil para crear y rastrear métricas sobre el uso de un indicador de funcionalidad en toda su aplicación.

### `Laravel\Pennant\Events\FeatureResolved`

Este evento se envía la primera vez que se resuelve el valor de una funcionalidad para un ámbito específico.

### `Laravel\Pennant\Events\UnknownFeatureResolved`

Este evento se envía la primera vez que se resuelve una funcionalidad desconocida para un ámbito específico. Escuchar este evento puede ser útil si pretendía eliminar un indicador de funcionalidad, pero dejó por error referencias residuales a este en la aplicación:

```php
<?php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;
use Laravel\Pennant\Events\UnknownFeatureResolved;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Inicializar los servicios de la aplicación
     */
    public function boot(): void
    {
        Event::listen(function (UnknownFeatureResolved $event) {
            Log::error("Resolving unknown feature [{$event->feature}].");
        });
    }
}
```

### `Laravel\Pennant\Events\DynamicallyRegisteringFeatureClass`

Este evento se envía cuando una [funcionalidad basada en clases](#class-based-features) se comprueba dinámicamente por primera vez durante una solicitud.

### `Laravel\Pennant\Events\UnexpectedNullScopeEncountered`

Este evento se envía cuando se pasa un ámbito `null` a una definición de funcionalidad que [no admite null](#nullable-scope).

Esta situación se gestiona de forma ordenada y la funcionalidad devolverá `false`. Sin embargo, si desea prescindir de este comportamiento ordenado predeterminado de la funcionalidad, puede registrar un oyente para este evento en el método `boot` del `AppServiceProvider` de su aplicación:

```php
use Illuminate\Support\Facades\Log;
use Laravel\Pennant\Events\UnexpectedNullScopeEncountered;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Event::listen(UnexpectedNullScopeEncountered::class, fn () => abort(500));
}
```

### `Laravel\Pennant\Events\FeatureUpdated`

Este evento se envía al actualizar una funcionalidad para un ámbito, normalmente al llamar a `activate` o `deactivate`.

### `Laravel\Pennant\Events\FeatureUpdatedForAllScopes`

Este evento se envía al actualizar una funcionalidad para todos los ámbitos, normalmente al llamar a `activateForEveryone` o `deactivateForEveryone`.

### `Laravel\Pennant\Events\FeatureDeleted`

Este evento se envía al eliminar una funcionalidad para un ámbito, normalmente al llamar a `forget`.

### `Laravel\Pennant\Events\FeaturesPurged`

Este evento se envía al purgar funcionalidades específicas.

### `Laravel\Pennant\Events\AllFeaturesPurged`

Este evento se envía al purgar todas las funcionalidades.
