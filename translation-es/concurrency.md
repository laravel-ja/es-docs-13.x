# Concurrencia

- [Introducción](#introduction)
- [Ejecución de tareas concurrentes](#running-concurrent-tasks)
    - [Resultados con nombre](#named-results)
    - [Tiempos límite de las tareas](#task-timeouts)
- [Diferir tareas concurrentes](#deferring-concurrent-tasks)

<a name="introduction"></a>
## Introducción

A veces puede necesitar ejecutar varias tareas lentas que no dependen entre sí. En muchos casos, se pueden lograr mejoras importantes de rendimiento si las tareas se ejecutan de forma concurrente. La fachada `Concurrency` de Laravel ofrece una API sencilla y práctica para ejecutar closures de forma concurrente.

<a name="how-it-works"></a>
#### Cómo funciona

Laravel logra la concurrencia serializando los closures indicados y despachándolos a un comando oculto de la CLI de Artisan, que deserializa cada closure y lo invoca dentro de su propio proceso de PHP. Una vez invocado el closure, el valor resultante se serializa de vuelta al proceso principal.

La fachada `Concurrency` admite tres controladores: `process` (el predeterminado), `fork` y `sync`.

El controlador `fork` ofrece un mejor rendimiento en comparación con el controlador `process` predeterminado, pero solo puede utilizarse en el contexto de CLI de PHP, ya que PHP no admite la bifurcación (forking) durante las solicitudes web. Antes de utilizar el controlador `fork`, debe instalar el paquete `spatie/fork`:

```shell
composer require spatie/fork
```

El controlador `sync` resulta especialmente útil durante las pruebas, cuando se desea desactivar toda la concurrencia y simplemente ejecutar los closures indicados secuencialmente en el proceso principal.

<a name="running-concurrent-tasks"></a>
## Ejecución de tareas concurrentes

Para ejecutar tareas concurrentes, puede invocar el método `run` de la fachada `Concurrency`. El método `run` acepta un arreglo de closures que deben ejecutarse simultáneamente en procesos secundarios de PHP:

```php
use Illuminate\Support\Facades\Concurrency;
use Illuminate\Support\Facades\DB;

[$userCount, $orderCount] = Concurrency::run([
    fn () => DB::table('users')->count(),
    fn () => DB::table('orders')->count(),
]);
```

Para utilizar un controlador específico, puede usar el método `driver`:

```php
$results = Concurrency::driver('fork')->run(...);
```

O bien, para cambiar el controlador de concurrencia predeterminado, debe publicar el archivo de configuración `concurrency` mediante el comando de Artisan `config:publish` y actualizar la opción `default` dentro del archivo:

```shell
php artisan config:publish concurrency
```

<a name="named-results"></a>
### Resultados con nombre

Si desea acceder a los resultados de las tareas concurrentes por nombre en lugar de por posición, puede proporcionar un array asociativo de closures. Cada resultado se devolverá utilizando la misma clave que su closure correspondiente:

```php
use Illuminate\Support\Facades\Concurrency;
use Illuminate\Support\Facades\DB;

$results = Concurrency::run([
    'users' => fn () => DB::table('users')->count(),
    'orders' => fn () => DB::table('orders')->count(),
]);

$userCount = $results['users'];
$orderCount = $results['orders'];
```

<a name="task-timeouts"></a>
### Tiempos límite de las tareas

Al utilizar el controlador `process` (el predeterminado), puede especificar el número máximo de segundos que una tarea concurrente puede ejecutarse antes de ser finalizada, proporcionando un tiempo límite al método `run`:

```php
use Illuminate\Support\Facades\Concurrency;
use Illuminate\Support\Facades\DB;

[$userCount, $orderCount] = Concurrency::run([
    fn () => DB::table('users')->count(),
    fn () => DB::table('orders')->count(),
], timeout: 30);
```

También puede proporcionar una instancia de `CarbonInterval` si prefiere una definición de tiempo límite más expresiva:

```php
use Illuminate\Support\Facades\Concurrency;

use function Illuminate\Support\seconds;

Concurrency::run([...], timeout: seconds(30));
```

<a name="deferring-concurrent-tasks"></a>
## Diferir tareas concurrentes

Si desea ejecutar un array de closures de forma concurrente, pero no le interesan los resultados que devuelven esos closures, considere utilizar el método `defer`. Cuando se invoca el método `defer`, los closures indicados no se ejecutan inmediatamente. En su lugar, Laravel ejecutará los closures de forma concurrente una vez enviada la respuesta HTTP al usuario:

```php
use App\Services\Metrics;
use Illuminate\Support\Facades\Concurrency;

Concurrency::defer([
    fn () => Metrics::report('users'),
    fn () => Metrics::report('orders'),
]);
```
