# Guía de actualización

- [Actualización a 13.0 desde 12.x](#upgrade-13.0)
    - [Actualización con IA](#upgrading-using-ai)

<a name="high-impact-changes"></a>
## Cambios de alto impacto

<div class="content-list" markdown="1">

- [Actualización de dependencias](#updating-dependencies)
- [Actualización del instalador de Laravel](#updating-the-laravel-installer)
- [Protección contra falsificación de solicitudes](#request-forgery-protection)

</div>

<a name="medium-impact-changes"></a>
## Cambios de impacto medio

<div class="content-list" markdown="1">

- [Configuración de caché `serializable_classes`](#cache-serializable_classes-configuration)
- [Base de datos `upsert` con MySQL o MariaDB](#database-upsert-mariadb-mysql)

</div>

<a name="low-impact-changes"></a>
## Cambios de bajo impacto

<div class="content-list" markdown="1">

- [Prefijos de caché y nombres de cookies de sesión](#cache-prefixes-and-session-cookie-names)
- [La serialización de modelos de colección restaura las relaciones cargadas anticipadamente](#collection-model-serialization-restores-eager-loaded-relations)
- [`Container::call` y valores predeterminados de clase anulables](#containercall-and-nullable-class-defaults)
- [Prioridad en el registro de rutas por dominio](#domain-route-registration-precedence)
- [Eliminación de alcances globales en condiciones `where` anidadas](#global-scope-removal-in-nested-where-conditions)
- [Carga útil de excepción del evento `JobAttempted`](#jobattempted-event-exception-payload)
- [Enlace del callback `extend` del manager](#manager-extend-callback-binding)
- [Consultas `DELETE` de MySQL con `JOIN`, `ORDER BY` y `LIMIT`](#mysql-delete-queries-with-join-order-by-and-limit)
- [Nombres de vistas de paginación de Bootstrap](#pagination-bootstrap-view-names)
- [Generación de nombres de tablas pivote polimórficas](#polymorphic-pivot-table-name-generation)
- [Cambio de nombre de la propiedad del evento `QueueBusy`](#queuebusy-event-property-rename)
- [Configuración de `serialization` de sesión](#session-serialization-configuration)
- [Restablecimiento de las factorías `Str` entre pruebas](#str-factories-reset-between-tests)

</div>

<a name="upgrade-13.0"></a>
## Actualización a 13.0 desde 12.x

#### Tiempo estimado de actualización: 10 minutos

> [!NOTE]
> Intentamos documentar todos los posibles cambios incompatibles. Como algunos de estos cambios incompatibles se encuentran en partes poco comunes del framework, es posible que solo una parte de ellos afecte realmente a tu aplicación. Para ahorrar tiempo, puedes usar [Shift](https://laravelshift.com). Shift es un servicio mantenido por la comunidad que automatiza las actualizaciones de Laravel.

<a name="upgrading-using-ai"></a>
### Actualización con IA

Puedes automatizar tu actualización usando [Laravel Boost](https://github.com/laravel/boost). Boost es un servidor MCP oficial que proporciona a tu asistente de IA prompts guiados de actualización — una vez instalado en cualquier aplicación Laravel 12, usa el comando con barra diagonal `/upgrade-laravel-v13` en Claude Code, Cursor, OpenCode, Gemini o VS Code para comenzar la actualización a Laravel 13. Este comando requiere Laravel Boost `^2.0`.

<a name="updating-dependencies"></a>
### Actualización de dependencias

**Probabilidad de impacto: alta**

Debes actualizar las siguientes dependencias en el archivo `composer.json` de tu aplicación:

<div class="content-list" markdown="1">

- `laravel/framework` a `^13.0`
- `laravel/boost` a `^2.0`
- `laravel/tinker` a `^3.0`
- `phpunit/phpunit` a `^12.0`
- `pestphp/pest` a `^4.0`

</div>

<a name="updating-the-laravel-installer"></a>
### Actualización del instalador de Laravel

Si usas la herramienta CLI del instalador de Laravel para crear nuevas aplicaciones Laravel, debes actualizar tu instalación del instalador para que sea compatible con Laravel 13.x.

Si instalaste el instalador de Laravel mediante `composer global require`, puedes actualizar el instalador usando `composer global update`:

```shell
composer global update laravel/installer
```

O bien, si usas la copia incluida del instalador de Laravel en [Laravel Herd](https://herd.laravel.com), debes actualizar tu instalación de Herd a la versión más reciente.

<a name="cache"></a>
### Caché

<a name="cache-prefixes-and-session-cookie-names"></a>
#### Prefijos de caché y nombres de cookies de sesión

**Probabilidad de impacto: baja**

Los prefijos predeterminados de caché de Laravel y de claves de Redis ahora usan sufijos separados por guiones.

En la mayoría de las aplicaciones, este cambio no se aplicará porque los archivos de configuración a nivel de aplicación ya definen estos valores. Afecta principalmente a las aplicaciones que dependen de la configuración de reserva a nivel de framework cuando no hay valores de configuración de aplicación correspondientes.

Si tu aplicación depende de estos valores predeterminados generados, las claves de caché y los nombres de cookies de sesión pueden cambiar después de la actualización:

```php
// Laravel <= 12.x
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_cache_';
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_database_';
Str::slug((string) env('APP_NAME', 'laravel'), '_').'_session';

// Laravel >= 13.x
Str::slug((string) env('APP_NAME', 'laravel')).'-cache-';
Str::slug((string) env('APP_NAME', 'laravel')).'-database-';
Str::slug((string) env('APP_NAME', 'laravel')).'-session';
```

Para conservar el comportamiento anterior, configura explícitamente `CACHE_PREFIX`, `REDIS_PREFIX` y `SESSION_COOKIE` en tu entorno.

<a name="store-and-repository-contracts-touch"></a>
#### Contratos `Store` y `Repository`: `touch`

**Probabilidad de impacto: muy baja**

Los contratos de caché ahora incluyen un método `touch` para extender el TTL de los elementos. Si mantienes implementaciones personalizadas de almacenes de caché, debes agregar este método:

```php
// Illuminate\Contracts\Cache\Store
public function touch($key, $seconds);
```

<a name="cache-serializable_classes-configuration"></a>
#### Configuración de caché `serializable_classes`

**Probabilidad de impacto: media**

La configuración predeterminada de la aplicación para `cache` ahora incluye la opción `serializable_classes`, cuyo valor es `false`. Esto refuerza el comportamiento de deserialización de la caché para ayudar a prevenir ataques mediante cadenas de gadgets de deserialización de PHP si se filtra el `APP_KEY` de tu aplicación. Si tu aplicación almacena intencionalmente objetos PHP en la caché, debes enumerar explícitamente las clases que se pueden deserializar:

```php
'serializable_classes' => [
    App\Data\CachedDashboardStats::class,
    App\Support\CachedPricingSnapshot::class,
],
```

Si tu aplicación anteriormente dependía de deserializar objetos en caché arbitrarios, deberás migrar ese uso a listas permitidas explícitas de clases o a cargas útiles de caché que no sean objetos (como arreglos).

<a name="container"></a>
### Contenedor

<a name="containercall-and-nullable-class-defaults"></a>
#### `Container::call` y valores predeterminados de clase anulables

**Probabilidad de impacto: baja**

`Container::call` ahora respeta los valores predeterminados de parámetros de clase anulables cuando no existe ningún enlace, lo que coincide con el comportamiento de inyección mediante el constructor introducido en Laravel 12:

```php
$container->call(function (?Carbon $date = null) {
    return $date;
});

// Laravel <= 12.x: Carbon instance
// Laravel >= 13.x: null
```

Si tu lógica de inyección por llamada a métodos dependía del comportamiento anterior, es posible que debas actualizarla.

<a name="contracts"></a>
### Contratos

<a name="dispatcher-contract-dispatchafterresponse"></a>
#### Contrato `Dispatcher`: `dispatchAfterResponse`

**Probabilidad de impacto: muy baja**

El contrato `Illuminate\Contracts\Bus\Dispatcher` ahora incluye el método `dispatchAfterResponse($command, $handler = null)`.

Si mantienes una implementación personalizada del dispatcher, agrega este método a tu clase.

<a name="responsefactory-contract-eventstream"></a>
#### Contrato `ResponseFactory`: `eventStream`

**Probabilidad de impacto: muy baja**

El contrato `Illuminate\Contracts\Routing\ResponseFactory` ahora incluye una firma `eventStream`.

Si mantienes una implementación personalizada de este contrato, debes agregar este método.

<a name="mustverifyemail-contract-markemailasunverified"></a>
#### Contrato `MustVerifyEmail`: `markEmailAsUnverified`

**Probabilidad de impacto: muy baja**

El contrato `Illuminate\Contracts\Auth\MustVerifyEmail` ahora incluye `markEmailAsUnverified()`.

Si proporcionas una implementación personalizada de este contrato, agrega este método para mantener la compatibilidad.

<a name="database"></a>
### Base de datos

<a name="database-upsert-mariadb-mysql"></a>
#### `upsert` de base de datos con MySQL o MariaDB

**Probabilidad de impacto: media**

Laravel ahora valida que quien llama proporcione un valor no vacío para `uniqueBy`, y lanzará una `InvalidArgumentException` en lugar de generar SQL no válido.

Aunque los controladores de base de datos de MariaDB y MySQL ignoran el valor de `uniqueBy` y siempre usan los índices primarios y únicos de la tabla para detectar registros existentes, la validación sigue aplicándose. Se lanzará una `InvalidArgumentException` si `uniqueBy` está vacío.

<a name="mysql-delete-queries-with-join-order-by-and-limit"></a>
#### Consultas `DELETE` de MySQL con `JOIN`, `ORDER BY` y `LIMIT`

**Probabilidad de impacto: baja**

Laravel ahora compila consultas completas `DELETE ... JOIN` que incluyen `ORDER BY` y `LIMIT` para la gramática de MySQL.

En versiones anteriores, las cláusulas `ORDER BY` / `LIMIT` podían ignorarse silenciosamente en eliminaciones con JOIN. En Laravel 13, estas cláusulas se incluyen en el SQL generado. Como resultado, los motores de base de datos que no admiten esta sintaxis (MySQL, y MariaDB antes de 11.8.1) ahora pueden lanzar una `QueryException` en lugar de ejecutar una eliminación sin límites.

<a name="eloquent"></a>
### Eloquent

<a name="model-booting-and-nested-instantiation"></a>
#### Arranque del modelo e instanciación anidada

**Probabilidad de impacto: muy baja**

Crear una nueva instancia de modelo mientras ese modelo aún se está arrancando ahora está prohibido y lanza una `LogicException`.

Esto afecta al código que instancia modelos desde dentro de métodos `boot` del modelo o métodos `boot*` de traits:

```php
protected static function boot()
{
    parent::boot();

    // No longer allowed during booting...
    (new static())->getTable();
}
```

Mueve esta lógica fuera del ciclo de arranque para evitar el arranque anidado.

<a name="polymorphic-pivot-table-name-generation"></a>
#### Generación de nombres de tablas pivote polimórficas

**Probabilidad de impacto: baja**

Cuando se infieren nombres de tablas para modelos pivote polimórficos usando clases personalizadas de modelo pivote, Laravel ahora genera nombres en plural.

Si tu aplicación dependía de los nombres inferidos anteriores en singular para las tablas pivote polimórficas y usaba clases pivote personalizadas, debes definir explícitamente el nombre de la tabla en tu modelo pivote.

<a name="collection-model-serialization-restores-eager-loaded-relations"></a>
#### La serialización de modelos de colección restaura las relaciones cargadas anticipadamente

**Probabilidad de impacto: baja**

Cuando las colecciones de modelos de Eloquent se serializan y restauran (como en trabajos en cola), las relaciones cargadas anticipadamente ahora se restauran para los modelos de la colección.

Si tu código dependía de que las relaciones no estuvieran presentes después de la deserialización, es posible que debas ajustar esa lógica.

<a name="http-client"></a>
### Cliente HTTP

<a name="http-client-response-throw-and-throwif-signatures"></a>
#### Firmas de `Response::throw` y `throwIf` del cliente HTTP

**Probabilidad de impacto: muy baja**

Los métodos de respuesta del cliente HTTP ahora declaran sus parámetros de callback en las firmas de los métodos:

```php
public function throw($callback = null);
public function throwIf($condition, $callback = null);
```

Si sobrescribes estos métodos en clases personalizadas de respuesta, asegúrate de que tus firmas de métodos sean compatibles.

<a name="notifications"></a>
### Notificaciones

<a name="default-password-reset-subject"></a>
#### Asunto predeterminado de restablecimiento de contraseña

**Probabilidad de impacto: muy baja**

El asunto predeterminado del correo electrónico de restablecimiento de contraseña de Laravel ha cambiado:

```text
// Laravel <= 12.x
Reset Password Notification

// Laravel >= 13.x
Reset your password
```

Si tus pruebas, aserciones o anulaciones de traducción dependían de la cadena predeterminada anterior, actualízalas en consecuencia.

<a name="queued-notifications-and-missing-models"></a>
#### Notificaciones en cola y modelos faltantes

**Probabilidad de impacto: muy baja**

Las notificaciones en cola ahora respetan el atributo `#[DeleteWhenMissingModels]` y la propiedad `$deleteWhenMissingModels` definida en la clase de notificación.

En versiones anteriores, los modelos faltantes aún podían hacer que los trabajos de notificación en cola fallaran en casos en los que esperabas que se eliminaran.

<a name="queue"></a>
### Cola

<a name="jobattempted-event-exception-payload"></a>
#### Carga útil de excepción del evento `JobAttempted`

**Probabilidad de impacto: baja**

El evento `Illuminate\Queue\Events\JobAttempted` ahora expone el objeto de excepción (o `null`) mediante `$exception`, reemplazando la propiedad booleana anterior `$exceptionOccurred`:

```php
// Laravel <= 12.x
$event->exceptionOccurred;

// Laravel >= 13.x
$event->exception;
```

Si escuchas este evento, actualiza el código de tu listener en consecuencia.

<a name="queuebusy-event-property-rename"></a>
#### Cambio de nombre de la propiedad del evento `QueueBusy`

**Probabilidad de impacto: baja**

La propiedad `$connection` del evento `Illuminate\Queue\Events\QueueBusy` ha sido renombrada a `$connectionName` para mantener coherencia con otros eventos de cola.

Si tus listeners hacen referencia a `$connection`, actualízalos a `$connectionName`.

<a name="queue-contract-method-additions"></a>
#### Adiciones de métodos al contrato `Queue`

**Probabilidad de impacto: muy baja**

El contrato `Illuminate\Contracts\Queue\Queue` ahora incluye métodos de inspección del tamaño de la cola que antes solo se declaraban en docblocks.

Si mantienes implementaciones personalizadas de controladores de cola de este contrato, agrega implementaciones para:

<div class="content-list" markdown="1">

- `pendingSize`
- `delayedSize`
- `reservedSize`
- `creationTimeOfOldestPendingJob`

</div>

<a name="routing"></a>
### Enrutamiento

<a name="domain-route-registration-precedence"></a>
#### Prioridad en el registro de rutas por dominio

**Probabilidad de impacto: baja**

Las rutas con un dominio explícito ahora tienen prioridad sobre las rutas sin dominio en la coincidencia de rutas.

Esto permite que las rutas comodín de subdominio se comporten de forma coherente incluso cuando las rutas sin dominio se registran antes. Si tu aplicación dependía de la prioridad de registro anterior entre rutas con dominio y sin dominio, revisa el comportamiento de coincidencia de rutas.

<a name="session"></a>
### Sesión

<a name="session-serialization-configuration"></a>
#### Configuración de `serialization` de sesión

**Probabilidad de impacto: baja**

Para ayudar a prevenir ataques mediante cadenas de gadgets de deserialización de PHP, el esqueleto predeterminado de aplicación ahora establece la opción `serialization` de sesión en `json` en el archivo `config/session.php`.

Si estás actualizando una aplicación existente y sincronizando tus archivos de configuración con el esqueleto de Laravel 13, actualizar este valor de `php` a `json` invalidará todas las sesiones activas de usuario.

Si deseas mantener activas las sesiones durante tu actualización sin interrumpirlas, asegúrate de que este valor siga siendo `php`. Sin embargo, si tu aplicación no almacena objetos PHP en la sesión y no te importa que tus usuarios tengan que volver a autenticarse, recomendamos cambiar el valor a `json` para mejorar la seguridad.

<a name="scheduling"></a>
### Programación

<a name="withscheduling-registration-timing"></a>
#### Momento de registro de `withScheduling`

**Probabilidad de impacto: muy baja**

Las programaciones registradas mediante `ApplicationBuilder::withScheduling()` ahora se difieren hasta que se resuelve `Schedule`.

Si tu aplicación dependía de que el registro de la programación se realizara inmediatamente durante el arranque, quizá debas ajustar esa lógica.

<a name="security"></a>
### Seguridad

<a name="request-forgery-protection"></a>
#### Protección contra falsificación de solicitudes

**Probabilidad de impacto: alta**

El middleware CSRF de Laravel ahora se llama `PreventRequestForgery` en lugar de `VerifyCsrfToken` e incluye la verificación del origen de la solicitud mediante el encabezado `Sec-Fetch-Site`.

`VerifyCsrfToken` y `ValidateCsrfToken` permanecen como alias obsoletos, pero las referencias directas deben actualizarse a `PreventRequestForgery`, especialmente al excluir middleware en pruebas o definiciones de rutas:

```php
use Illuminate\Foundation\Http\Middleware\PreventRequestForgery;
use Illuminate\Foundation\Http\Middleware\VerifyCsrfToken;

// Laravel <= 12.x
->withoutMiddleware([VerifyCsrfToken::class]);

// Laravel >= 13.x
->withoutMiddleware([PreventRequestForgery::class]);
```

La API de configuración del middleware ahora también proporciona `preventRequestForgery(...)`.

<a name="support"></a>
### Soporte

<a name="manager-extend-callback-binding"></a>
#### Enlace del callback `extend` del manager

**Probabilidad de impacto: baja**

Los closures de drivers personalizados registrados mediante los métodos `extend` del manager ahora están enlazados a la instancia del manager.

Si anteriormente dependías de otro objeto enlazado (como una instancia de proveedor de servicios) como `$this` dentro de estos callbacks, debes mover esos valores a capturas de closure usando `use (...)`.

<a name="str-factories-reset-between-tests"></a>
#### Restablecimiento de las factorías `Str` entre pruebas

**Probabilidad de impacto: baja**

Laravel ahora restablece las fábricas personalizadas de `Str` al finalizar las pruebas.

Si tus pruebas dependían de que las factorías personalizadas de UUID / ULID / cadenas aleatorias persistieran entre métodos de prueba, debes establecerlas en cada prueba relevante o hook de configuración.

<a name="jsfrom-uses-unescaped-unicode-by-default"></a>
#### `Js::from` usa Unicode sin escapar de forma predeterminada

**Probabilidad de impacto: muy baja**

`Illuminate\Support\Js::from` ahora usa `JSON_UNESCAPED_UNICODE` de forma predeterminada.

Si tus pruebas o comparaciones de salida del frontend dependían de secuencias Unicode escapadas (por ejemplo `\u00e8`), actualiza tus expectativas.

<a name="utilities"></a>
### Utilidades

<a name="symfony-polyfill"></a>
#### Polyfill de Symfony para PHP 8.5 y conflictos de funciones globales

**Probabilidad de impacto: baja**

Laravel 13 introduce una dependencia de `symfony/polyfill-php85`. En versiones de PHP inferiores a 8.5, este polyfill define funciones globales como `array_first()` y `array_last()` a menos que ya se hayan definido anteriormente durante el arranque.

Estas funciones pueden entrar en conflicto con paquetes auxiliares heredados como `laravel/helpers` o con auxiliares globales personalizados que usan los mismos nombres. Por ejemplo, el auxiliar histórico `array_first()` aceptaba un callback para devolver el primer elemento coincidente, mientras que la versión con polyfill solo devuelve el primer elemento del arreglo.

Para evitar conflictos y garantizar un comportamiento coherente entre versiones de PHP, debes preferir los métodos de `Illuminate\Support\Arr`:

```php
use Illuminate\Support\Arr;

Arr::first($array, function ($value) {
  return /* condition */;
});
```

<a name="views"></a>
### Vistas

<a name="pagination-bootstrap-view-names"></a>
#### Nombres de vistas de paginación de Bootstrap

**Probabilidad de impacto: baja**

Los nombres internos de vistas de paginación para los valores predeterminados de Bootstrap 3 ahora son explícitos:

```text
// Laravel <= 12.x
pagination::default
pagination::simple-default

// Laravel >= 13.x
pagination::bootstrap-3
pagination::simple-bootstrap-3
```

Si tu aplicación hace referencia directamente a los nombres antiguos de vistas de paginación, actualiza esas referencias.

<a name="eloquent-global-scopes"></a>
### Alcances globales de Eloquent

<a name="global-scope-removal-in-nested-where-conditions"></a>
#### Eliminación de alcances globales en condiciones `where` anidadas

**Probabilidad de impacto: baja**

La eliminación de alcances globales dentro de un closure `where` anidado ahora se aplica a toda la consulta. En versiones anteriores, Laravel los ignoraba silenciosamente y seguía aplicando el alcance a la consulta externa. Esto afecta a los closures pasados a `where`, `orWhere`, `whereNot` y `orWhereNot` que llaman a `withoutGlobalScope`, `withoutGlobalScopes` o a un alcance local que elimina un alcance global, como `onlyTrashed`:

```php
User::where(function ($query) {
    $query->withoutGlobalScope('active');
})->get();

// Laravel <= 12.x: the "active" scope is still applied
// Laravel >= 13.x: the "active" scope is removed from the entire query
```

Como el alcance ya no se aplica a la consulta externa, estas consultas ahora pueden devolver registros que antes excluían. Si tu aplicación dependía del comportamiento antiguo, quita del closure anidado la llamada que elimina el alcance. Si querías eliminar el alcance, llámalo en el builder externo en su lugar, por ejemplo `User::withoutGlobalScope('active')->where(...)`.

<a name="miscellaneous"></a>
### Varios

También te recomendamos consultar los cambios en el [repositorio de GitHub](https://github.com/laravel/laravel) de `laravel/laravel`. Si bien muchos de estos cambios no son obligatorios, es posible que desees mantener estos archivos sincronizados con tu aplicación. Algunos de estos cambios se tratarán en esta guía de actualización, pero otros, como los cambios en archivos de configuración o comentarios, no se tratarán. Puedes consultar fácilmente los cambios con la [herramienta de comparación de GitHub](https://github.com/laravel/laravel/compare/12.x...13.x) y elegir qué actualizaciones son importantes para ti.
