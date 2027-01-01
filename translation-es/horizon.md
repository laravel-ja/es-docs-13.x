# Laravel Horizon

- [Introducción](#introduction)
- [Instalación](#installation)
    - [Configuración](#configuration)
    - [Autorización del panel](#dashboard-authorization)
    - [Intentos máximos por trabajo](#max-job-attempts)
    - [Tiempo de espera del trabajo](#job-timeout)
    - [Backoff del trabajo](#job-backoff)
    - [Otras opciones de los trabajadores](#other-worker-options)
    - [Trabajos silenciados](#silenced-jobs)
- [Estrategias de balanceo](#balancing-strategies)
    - [Balanceo automático](#auto-balancing)
    - [Balanceo simple](#simple-balancing)
    - [Sin balanceo](#no-balancing)
- [Actualización de Horizon](#upgrading-horizon)
- [Ejecución de Horizon](#running-horizon)
    - [Despliegue de Horizon](#deploying-horizon)
- [Etiquetas](#tags)
- [Notificaciones](#notifications)
- [Métricas](#metrics)
- [Eliminación de trabajos fallidos](#deleting-failed-jobs)
- [Limpieza de trabajos de las colas](#clearing-jobs-from-queues)

<a name="introduction"></a>
## Introducción

> [!NOTE]
> Antes de profundizar en Laravel Horizon, deberías familiarizarte con los [servicios de cola](/docs/{{version}}/queues) básicos de Laravel. Horizon amplía la cola de Laravel con funciones adicionales que pueden resultar confusas si aún no estás familiarizado con las funciones básicas de cola que ofrece Laravel.

[Laravel Horizon](https://github.com/laravel/horizon) proporciona un panel atractivo y una configuración basada en código para tus [colas de Redis](/docs/{{version}}/queues) impulsadas por Laravel. Horizon te permite supervisar fácilmente métricas clave de tu sistema de colas, como el rendimiento de los trabajos, el tiempo de ejecución y los fallos de los trabajos.

Al utilizar Horizon, toda la configuración de tus trabajadores de cola se almacena en un único archivo de configuración sencillo. Al definir la configuración de los trabajadores de tu aplicación en un archivo controlado por versiones, puedes escalar o modificar fácilmente los trabajadores de cola de tu aplicación al desplegarla.

<img src="https://laravel.com/img/docs/horizon-example.png">

<a name="installation"></a>
## Instalación

> [!WARNING]
> Laravel Horizon requiere que uses [Redis](https://redis.io) para hacer funcionar tu cola. Por lo tanto, debes asegurarte de que tu conexión de cola esté configurada como `redis` en el archivo de configuración `config/queue.php` de tu aplicación. Actualmente, Horizon no es compatible con Redis Cluster.

Puedes instalar Horizon en tu proyecto utilizando el gestor de paquetes de Composer:

```shell
composer require laravel/horizon
```

Después de instalar Horizon, publica sus recursos utilizando el comando de Artisan `horizon:install`:

```shell
php artisan horizon:install
```

<a name="configuration"></a>
### Configuración

Después de publicar los recursos de Horizon, su archivo de configuración principal se encontrará en `config/horizon.php`. Este archivo de configuración te permite configurar las opciones de los trabajadores de cola de tu aplicación. Cada opción de configuración incluye una descripción de su finalidad, así que asegúrate de explorar este archivo detenidamente.

> [!WARNING]
> Horizon utiliza internamente una conexión de Redis llamada `horizon`. Este nombre de conexión de Redis está reservado y no debe asignarse a otra conexión de Redis en el archivo de configuración `database.php` ni como valor de la opción `use` en el archivo de configuración `horizon.php`.

<a name="content-security-policy-csp-nonce"></a>
#### Nonce de la Content Security Policy (CSP)

Si deseas utilizar un [atributo nonce](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/nonce) en las etiquetas de script y estilo utilizadas en las vistas de Horizon como parte de tu [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP), puedes utilizar el método `Horizon::cspNonce` para especificar el nonce que se usará. Este método normalmente debe invocarse dentro de un middleware para que se asigne un nuevo nonce a cada solicitud:

```php
use Closure;
use Illuminate\Http\Request;
use Laravel\Horizon\Horizon;
use Symfony\Component\HttpFoundation\Response;

public function handle(Request $request, Closure $next): Response
{
    Horizon::cspNonce('csp-nonce');

    return $next($request);
}
```

Puedes agregar este middleware a la opción `middleware` en el archivo de configuración `config/horizon.php` de tu aplicación:

```php
'middleware' => [
    'web',
    App\Http\Middleware\AddHorizonCspNonce::class,
],
```

<a name="environments"></a>
#### Entornos

Después de la instalación, la principal opción de configuración de Horizon con la que deberías familiarizarte es la opción de configuración `environments`. Esta opción de configuración es un arreglo de entornos en los que se ejecuta tu aplicación y define las opciones de los procesos trabajadores para cada entorno. De forma predeterminada, esta entrada contiene un entorno `production` y otro `local`. Sin embargo, eres libre de agregar más entornos según sea necesario:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            'maxProcesses' => 10,
            'balanceMaxShift' => 1,
            'balanceCooldown' => 3,
        ],
    ],

    'local' => [
        'supervisor-1' => [
            'maxProcesses' => 3,
        ],
    ],
],
```

También puedes definir un entorno comodín (`*`) que se utilizará cuando no se encuentre ningún otro entorno coincidente:

```php
'environments' => [
    // ...

    '*' => [
        'supervisor-1' => [
            'maxProcesses' => 3,
        ],
    ],
],
```

Cuando inicies Horizon, utilizará las opciones de configuración de los procesos trabajadores para el entorno en el que se ejecuta tu aplicación. Normalmente, el entorno está determinado por el valor de la `APP_ENV` [variable de entorno](/docs/{{version}}/configuration#determining-the-current-environment). Por ejemplo, el entorno `local` predeterminado de Horizon está configurado para iniciar tres procesos trabajadores y balancear automáticamente el número de procesos trabajadores asignados a cada cola. El entorno `production` predeterminado está configurado para iniciar un máximo de 10 procesos trabajadores y balancear automáticamente el número de procesos trabajadores asignados a cada cola.

> [!WARNING]
> Debes asegurarte de que la sección `environments` de tu archivo de configuración `horizon` contenga una entrada para cada [entorno](/docs/{{version}}/configuration#environment-configuration) en el que planees ejecutar Horizon.

<a name="supervisors"></a>
#### Supervisores

Como puedes ver en el archivo de configuración predeterminado de Horizon, cada entorno puede contener uno o más "supervisores". De forma predeterminada, el archivo de configuración define este supervisor como `supervisor-1`; sin embargo, eres libre de nombrar tus supervisores como desees. Cada supervisor es, en esencia, responsable de "supervisar" un grupo de procesos trabajadores y se encarga de balancear los procesos trabajadores entre las colas.

Puedes agregar supervisores adicionales a un entorno determinado si deseas definir un nuevo grupo de procesos trabajadores que deba ejecutarse en ese entorno. Puedes optar por hacer esto si deseas definir una estrategia de balanceo distinta o una cantidad distinta de procesos trabajadores para una cola determinada utilizada por tu aplicación.

<a name="maintenance-mode"></a>
#### Modo de mantenimiento

Mientras tu aplicación esté en [modo de mantenimiento](/docs/{{version}}/configuration#maintenance-mode), los trabajos en cola no serán procesados por Horizon, a menos que la opción `force` del supervisor esté definida como `true` en el archivo de configuración de Horizon:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'force' => true,
        ],
    ],
],
```

<a name="default-values"></a>
#### Valores predeterminados

En el archivo de configuración predeterminado de Horizon, notarás una opción de configuración `defaults`. Esta opción de configuración especifica los valores predeterminados para los [supervisores](#supervisors) de tu aplicación. Los valores de configuración predeterminados del supervisor se combinarán con la configuración del supervisor de cada entorno, lo que te permite evitar repeticiones innecesarias al definir tus supervisores.

<a name="dashboard-authorization"></a>
### Autorización del panel

Se puede acceder al panel de Horizon mediante la ruta `/horizon`. De forma predeterminada, solo podrás acceder a este panel en el entorno `local`. Sin embargo, dentro de tu archivo `app/Providers/HorizonServiceProvider.php`, existe una definición de [puerta de autorización](/docs/{{version}}/authorization#gates). Esta puerta de autorización controla el acceso a Horizon en entornos **distintos de local**. Eres libre de modificar esta puerta según sea necesario para restringir el acceso a tu instalación de Horizon:

```php
/**
 * Register the Horizon gate.
 *
 * This gate determines who can access Horizon in non-local environments.
 */
protected function gate(): void
{
    Gate::define('viewHorizon', function (User $user) {
        return in_array($user->email, [
            'taylor@laravel.com',
        ]);
    });
}
```

<a name="alternative-authentication-strategies"></a>
#### Estrategias de autenticación alternativas

Recuerda que Laravel inyecta automáticamente el usuario autenticado en el closure de la puerta. Si tu aplicación proporciona la seguridad de Horizon mediante otro método, como restricciones de IP, entonces es posible que tus usuarios de Horizon no necesiten "iniciar sesión". Por lo tanto, deberás cambiar la firma del closure `function (User $user)` anterior a `function (User $user = null)` para obligar a Laravel a no requerir autenticación.

<a name="max-job-attempts"></a>
### Intentos máximos por trabajo

> [!NOTE]
> Antes de refinar estas opciones, asegúrate de estar familiarizado con los [servicios de cola](/docs/{{version}}/queues#max-job-attempts-and-timeout) predeterminados de Laravel y con el concepto de "intentos".

Puedes definir el número máximo de intentos que un trabajo puede consumir dentro de la configuración de un supervisor:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'tries' => 10,
        ],
    ],
],
```

> [!NOTE]
> Esta opción es similar a la opción `--tries` al utilizar el comando de Artisan para procesar colas.

Ajustar la opción `tries` es esencial al utilizar middlewares como `WithoutOverlapping` o `RateLimited`, porque consumen intentos. Para manejarlo, ajusta el valor de configuración `tries` ya sea a nivel del supervisor o definiendo la propiedad `$tries` en la clase del trabajo.

Si no estableces la opción `tries`, Horizon utiliza un solo intento de forma predeterminada, a menos que la clase del trabajo defina `$tries`, lo cual tiene precedencia sobre la configuración de Horizon.

Establecer `tries` o `$tries` en 0 permite intentos ilimitados, lo cual es ideal cuando el número de intentos es incierto. Para evitar fallos infinitos, puedes limitar el número de excepciones permitidas estableciendo la propiedad `$maxExceptions` en la clase del trabajo.

<a name="job-timeout"></a>
### Tiempo de espera del trabajo

De manera similar, puedes establecer un valor de `timeout` a nivel del supervisor, que especifica cuántos segundos puede permanecer un proceso trabajador ejecutando un trabajo antes de que se fuerce su detención. Una vez detenido el proceso, el trabajo se reintentará o se marcará como fallido, según la configuración de la cola:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'timeout' => 60,
        ],
    ],
],
```

> [!WARNING]
> Al utilizar la estrategia de balanceo `auto`, Horizon considerará que los trabajadores que están procesando trabajos se han quedado bloqueados y los terminará por la fuerza al reducir la escala, una vez transcurrido el tiempo de espera de Horizon. Asegúrate siempre de que el tiempo de espera de Horizon sea mayor que cualquier tiempo de espera configurado para un trabajo; de lo contrario, los trabajos podrían interrumpirse a mitad de su ejecución. Además, el valor de `timeout` siempre debe ser al menos unos segundos menor que el valor de `retry_after` definido en el archivo de configuración `config/queue.php`. De lo contrario, los trabajos podrían procesarse dos veces.

<a name="job-backoff"></a>
### Backoff del trabajo

Puedes definir el valor de `backoff` a nivel del supervisor para especificar cuánto tiempo debe esperar Horizon antes de reintentar un trabajo que encuentra una excepción no controlada:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'backoff' => 10,
        ],
    ],
],
```

También puedes configurar backoffs "exponenciales" utilizando un arreglo para el valor de `backoff`. En este ejemplo, el retraso de reintento será de 1 segundo para el primer reintento, 5 segundos para el segundo reintento, 10 segundos para el tercer reintento y 10 segundos para cada reintento posterior si quedan más intentos disponibles:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'backoff' => [1, 5, 10],
        ],
    ],
],
```

<a name="other-worker-options"></a>
### Otras opciones de los trabajadores

Además de `tries`, `timeout` y `backoff`, cada supervisor acepta varias otras opciones que controlan cómo se comportan sus procesos trabajadores y cuándo se reinician automáticamente. Reiniciar periódicamente los trabajadores es una buena práctica para procesos de larga duración, ya que ayuda a protegerse contra fugas de memoria:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'memory' => 128,
            'maxJobs' => 1000,
            'maxTime' => 3600,
            'sleep' => 3,
            'rest' => 0,
            'nice' => 0,
        ],
    ],
],
```

<div class="content-list" markdown="1">

- `memory` define la cantidad máxima de memoria, en megabytes, que un solo proceso trabajador puede consumir antes de reiniciarse. De forma predeterminada, este valor es `128`.
- `maxJobs` define el número de trabajos que un trabajador debe procesar antes de reiniciarse. Un valor de `0` indica que los trabajadores no deben reiniciarse en función del número de trabajos procesados. De forma predeterminada, este valor es `0`.
- `maxTime` define el número de segundos que un trabajador debe ejecutarse antes de reiniciarse. Un valor de `0` indica que los trabajadores no deben reiniciarse en función del tiempo. De forma predeterminada, este valor es `0`.
- `sleep` define el número de segundos que un trabajador debe esperar cuando no hay ningún trabajo disponible antes de consultar la cola de nuevo en busca de nuevos trabajos. De forma predeterminada, este valor es `3`.
- `rest` define el número de segundos de pausa entre el procesamiento de cada trabajo. De forma predeterminada, este valor es `0`.
- `nice` define la "prioridad de programación" (niceness) de los procesos trabajadores. Un valor más alto otorga al proceso una prioridad menor. De forma predeterminada, este valor es `0`.

</div>

<a name="silenced-jobs"></a>
### Trabajos silenciados

A veces, es posible que no te interese ver ciertos trabajos enviados por tu aplicación o por paquetes de terceros. En lugar de que estos trabajos ocupen espacio en tu lista de "Trabajos completados", puedes silenciarlos. Para empezar, agrega el nombre de la clase del trabajo a la opción de configuración `silenced` en el archivo de configuración `horizon` de tu aplicación:

```php
'silenced' => [
    App\Jobs\ProcessPodcast::class,
],
```

Además de silenciar trabajos de clases concretas, Horizon también permite silenciar trabajos según sus [etiquetas](#tags). Esto puede ser útil si deseas ocultar varios trabajos que comparten una misma etiqueta:

```php
'silenced_tags' => [
    'notifications'
],
```

Como alternativa, el trabajo que deseas silenciar puede implementar la interfaz `Laravel\Horizon\Contracts\Silenced`. Si un trabajo implementa esta interfaz, se silenciará automáticamente, incluso si no está presente en el arreglo de configuración `silenced`:

```php
use Laravel\Horizon\Contracts\Silenced;

class ProcessPodcast implements ShouldQueue, Silenced
{
    use Queueable;

    // ...
}
```

<a name="balancing-strategies"></a>
## Estrategias de balanceo

Cada supervisor puede procesar una o más colas, pero a diferencia del sistema de colas predeterminado de Laravel, Horizon te permite elegir entre tres estrategias de balanceo de trabajadores: `auto`, `simple` y `false`.

<a name="auto-balancing"></a>
### Balanceo automático

La estrategia `auto`, que es la estrategia predeterminada, ajusta el número de procesos trabajadores por cola en función de la carga de trabajo actual de la cola. Por ejemplo, si tu cola `notifications` tiene 1.000 trabajos pendientes mientras tu cola `default` está vacía, Horizon asignará más trabajadores a tu cola `notifications` hasta que la cola esté vacía.

Al utilizar la estrategia `auto`, también puedes configurar las opciones de configuración `minProcesses` y `maxProcesses`:

<div class="content-list" markdown="1">

- `minProcesses` define el número mínimo de procesos trabajadores por cola. Este valor debe ser mayor o igual que 1.
- `maxProcesses` define el número total máximo de procesos trabajadores al que Horizon puede escalar en todas las colas. Por lo general, este valor debería ser mayor que el número de colas multiplicado por el valor de `minProcesses`. Para evitar que el supervisor cree cualquier proceso, puedes establecer este valor en 0.

</div>

Por ejemplo, puedes configurar Horizon para mantener al menos un proceso por cola y escalar hasta un total de 10 procesos trabajadores:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            'connection' => 'redis',
            'queue' => ['default', 'notifications'],
            'balance' => 'auto',
            'autoScalingStrategy' => 'time',
            'minProcesses' => 1,
            'maxProcesses' => 10,
            'balanceMaxShift' => 1,
            'balanceCooldown' => 3,
        ],
    ],
],
```

La opción de configuración `autoScalingStrategy` determina cómo Horizon asignará más procesos trabajadores a las colas. Puedes elegir entre tres estrategias:

<div class="content-list" markdown="1">

- La estrategia `time` asignará trabajadores en función del tiempo total estimado que se tardará en vaciar la cola.
- La estrategia `size` asignará trabajadores en función del número total de trabajos en la cola.
- La estrategia `log` asignará trabajadores en función del logaritmo del número de trabajos en la cola. Esto evita que una cola significativamente más grande reciba una proporción desproporcionadamente grande de trabajadores.

</div>

Los valores de configuración `balanceMaxShift` y `balanceCooldown` determinan la rapidez con la que Horizon escalará para satisfacer la demanda de trabajadores. En el ejemplo anterior, se creará o destruirá un máximo de un proceso nuevo cada tres segundos. Eres libre de ajustar estos valores según sea necesario en función de las necesidades de tu aplicación.

<a name="auto-queue-priorities"></a>
#### Prioridades de cola y balanceo automático

Al utilizar la estrategia de balanceo `auto`, Horizon no impone una prioridad estricta entre las colas. El orden de las colas en la configuración de un supervisor no afecta a cómo se asignan los procesos trabajadores. En su lugar, Horizon se basa en la `autoScalingStrategy` seleccionada para asignar dinámicamente los procesos trabajadores en función de la carga de la cola.

Por ejemplo, en la siguiente configuración, la cola high no tiene prioridad sobre la cola default, a pesar de aparecer primera en la lista:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'queue' => ['high', 'default'],
            'minProcesses' => 1,
            'maxProcesses' => 10,
        ],
    ],
],
```

Si necesitas imponer una prioridad relativa entre las colas, puedes definir varios supervisores y asignar explícitamente los recursos de procesamiento:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'queue' => ['default'],
            'minProcesses' => 1,
            'maxProcesses' => 10,
        ],
        'supervisor-2' => [
            // ...
            'queue' => ['images'],
            'minProcesses' => 1,
            'maxProcesses' => 1,
        ],
    ],
],
```

En este ejemplo, la `queue` predeterminada puede escalar hasta 10 procesos, mientras que la cola `images` está limitada a un proceso. Esta configuración garantiza que tus colas puedan escalar de forma independiente.

> [!NOTE]
> Al enviar trabajos que consumen muchos recursos, a veces es mejor asignarlos a una cola dedicada con un valor limitado de `maxProcesses`. De lo contrario, estos trabajos podrían consumir demasiados recursos de CPU y sobrecargar tu sistema.

<a name="simple-balancing"></a>
### Balanceo simple

La estrategia `simple` distribuye los procesos trabajadores de manera uniforme entre las colas especificadas. Con esta estrategia, Horizon no escala automáticamente el número de procesos trabajadores. En cambio, utiliza un número fijo de procesos:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'queue' => ['default', 'notifications'],
            'balance' => 'simple',
            'processes' => 10,
        ],
    ],
],
```

En el ejemplo anterior, Horizon asignará 5 procesos a cada cola y repartirá equitativamente los 10 procesos entre todas ellas.

Si deseas controlar el número de procesos trabajadores asignados a cada cola de forma individual, puedes definir varios supervisores:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'queue' => ['default'],
            'balance' => 'simple',
            'processes' => 10,
        ],
        'supervisor-notifications' => [
            // ...
            'queue' => ['notifications'],
            'balance' => 'simple',
            'processes' => 2,
        ],
    ],
],
```

Con esta configuración, Horizon asignará 10 procesos a la cola `default` y 2 procesos a la cola `notifications`.

<a name="no-balancing"></a>
### Sin balanceo

Cuando la opción `balance` se establece en `false`, Horizon procesa las colas estrictamente en el orden en que aparecen, de forma similar al sistema de colas predeterminado de Laravel. Sin embargo, aun así escalará el número de procesos trabajadores si los trabajos comienzan a acumularse:

```php
'environments' => [
    'production' => [
        'supervisor-1' => [
            // ...
            'queue' => ['default', 'notifications'],
            'balance' => false,
            'minProcesses' => 1,
            'maxProcesses' => 10,
        ],
    ],
],
```

En el ejemplo anterior, los trabajos de la cola `default` siempre tienen prioridad sobre los trabajos de la cola `notifications`. Por ejemplo, si hay 1.000 trabajos en `default` y solo 10 en `notifications`, Horizon procesará por completo todos los trabajos de `default` antes de atender cualquier trabajo de `notifications`.

Puedes controlar la capacidad de Horizon para escalar los procesos trabajadores utilizando las opciones `minProcesses` y `maxProcesses`:

<div class="content-list" markdown="1">

- `minProcesses` define el número mínimo de procesos trabajadores en total. Este valor debe ser mayor o igual que 1.
- `maxProcesses` define el número total máximo de procesos trabajadores al que Horizon puede escalar.

</div>

<a name="upgrading-horizon"></a>
## Actualización de Horizon

Al actualizar a una nueva versión principal de Horizon, es importante que revises cuidadosamente [la guía de actualización](https://github.com/laravel/horizon/blob/master/UPGRADE.md).

<a name="running-horizon"></a>
## Ejecución de Horizon

Una vez que hayas configurado tus supervisores y trabajadores en el archivo de configuración `config/horizon.php` de tu aplicación, puedes iniciar Horizon utilizando el comando de Artisan `horizon`. Este único comando iniciará todos los procesos trabajadores configurados para el entorno actual:

```shell
php artisan horizon
```

Puedes pausar el proceso de Horizon e indicarle que continúe procesando trabajos utilizando los comandos de Artisan `horizon:pause` y `horizon:continue`:

```shell
php artisan horizon:pause

php artisan horizon:continue
```

También puedes pausar y continuar [supervisores](#supervisors) específicos de Horizon utilizando los comandos de Artisan `horizon:pause-supervisor` y `horizon:continue-supervisor`:

```shell
php artisan horizon:pause-supervisor supervisor-1

php artisan horizon:continue-supervisor supervisor-1
```

Puedes comprobar el estado actual del proceso de Horizon utilizando el comando de Artisan `horizon:status`:

```shell
php artisan horizon:status
```

Puedes comprobar el estado actual de un [supervisor](#supervisors) específico de Horizon utilizando el comando de Artisan `horizon:supervisor-status`:

```shell
php artisan horizon:supervisor-status supervisor-1
```

Puedes terminar el proceso de Horizon de forma ordenada utilizando el comando de Artisan `horizon:terminate`. Cualquier trabajo que se esté procesando actualmente se completará y luego Horizon dejará de ejecutarse:

```shell
php artisan horizon:terminate
```

<a name="automatically-restarting-horizon"></a>
#### Reinicio automático de Horizon

Durante el desarrollo local, puedes ejecutar el comando `horizon:listen`. Al utilizar el comando `horizon:listen`, no tienes que reiniciar Horizon manualmente cuando desees recargar tu código actualizado. Antes de utilizar esta función, debes asegurarte de que [Node](https://nodejs.org) esté instalado en tu entorno de desarrollo local. Además, debes instalar la biblioteca de vigilancia de archivos [Chokidar](https://github.com/paulmillr/chokidar) dentro de tu proyecto:

```shell
npm install --save-dev chokidar
```

Una vez instalado Chokidar, puedes iniciar Horizon utilizando el comando `horizon:listen`:

```shell
php artisan horizon:listen
```

Al ejecutarse dentro de Docker o Vagrant, debes utilizar la opción `--poll`:

```shell
php artisan horizon:listen --poll
```

Puedes configurar los directorios y archivos que deben vigilarse utilizando la opción de configuración `watch` dentro del archivo de configuración `config/horizon.php` de tu aplicación:

```php
'watch' => [
    'app',
    'bootstrap',
    'config',
    'database',
    'public/**/*.php',
    'resources/**/*.php',
    'routes',
    'composer.lock',
    '.env',
],
```

<a name="deploying-horizon"></a>
### Despliegue de Horizon

Cuando estés listo para desplegar Horizon en el servidor real de tu aplicación, debes configurar un monitor de procesos que supervise el comando `php artisan horizon` y lo reinicie si termina de forma inesperada. No te preocupes, más adelante explicaremos cómo instalar un monitor de procesos.

Durante el despliegue de tu aplicación, debes indicar al proceso de Horizon que termine para que el monitor de procesos lo reinicie y Horizon cargue los cambios de código:

```shell
php artisan horizon:terminate
```

<a name="installing-supervisor"></a>
#### Instalación de Supervisor

Supervisor es un monitor de procesos para el sistema operativo Linux y reiniciará automáticamente tu proceso `horizon` si deja de ejecutarse. Para instalar Supervisor en Ubuntu, puedes utilizar el siguiente comando. Si no utilizas Ubuntu, probablemente puedas instalar Supervisor utilizando el gestor de paquetes de tu sistema operativo:

```shell
sudo apt-get install supervisor
```

> [!NOTE]
> Si configurar Supervisor tú mismo te parece abrumador, considera utilizar [Laravel Cloud](https://cloud.laravel.com), que puede gestionar los procesos en segundo plano de tus aplicaciones Laravel.

<a name="supervisor-configuration"></a>
#### Configuración de Supervisor

Los archivos de configuración de Supervisor normalmente se almacenan dentro del directorio `/etc/supervisor/conf.d` de tu servidor. Dentro de este directorio, puedes crear cualquier número de archivos de configuración que indiquen a supervisor cómo deben supervisarse tus procesos. Por ejemplo, creemos un archivo `horizon.conf` que inicie y supervise un proceso `horizon`:

```ini
[program:horizon]
process_name=%(program_name)s
command=php /home/forge/example.com/artisan horizon
autostart=true
autorestart=true
user=forge
redirect_stderr=true
stdout_logfile=/home/forge/example.com/horizon.log
stopwaitsecs=3600
```

Al definir tu configuración de Supervisor, debes asegurarte de que el valor de `stopwaitsecs` sea mayor que el número de segundos que consume tu trabajo de mayor duración. De lo contrario, Supervisor puede terminar el trabajo antes de que termine de procesarse.

> [!NOTE]
> Aunque los ejemplos anteriores son válidos para servidores basados en Ubuntu, la ubicación y la extensión de archivo que se espera de los archivos de configuración de Supervisor pueden variar en otros sistemas operativos de servidor. Consulta la documentación de tu servidor para obtener más información.

<a name="starting-supervisor"></a>
#### Inicio de Supervisor

Una vez creado el archivo de configuración, puedes actualizar la configuración de Supervisor e iniciar los procesos supervisados utilizando los siguientes comandos:

```shell
sudo supervisorctl reread

sudo supervisorctl update

sudo supervisorctl start horizon
```

> [!NOTE]
> Para obtener más información sobre la ejecución de Supervisor, consulta la [documentación de Supervisor](http://supervisord.org/index.html).

<a name="tags"></a>
## Etiquetas

Horizon te permite asignar "etiquetas" a los trabajos, incluidos los mailables, los eventos de difusión, las notificaciones y los escuchadores de eventos en cola. De hecho, Horizon etiquetará de forma inteligente y automática la mayoría de los trabajos según los modelos de Eloquent adjuntos al trabajo. Por ejemplo, echa un vistazo al siguiente trabajo:

```php
<?php

namespace App\Jobs;

use App\Models\Video;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Queue\Queueable;

class RenderVideo implements ShouldQueue
{
    use Queueable;

    /**
     * Crear una nueva instancia de trabajo
     */
    public function __construct(
        public Video $video,
    ) {}

    /**
     * Execute the job.
     */
    public function handle(): void
    {
        // ...
    }
}
```

Si este trabajo se pone en cola con una instancia de `App\Models\Video` que tiene un atributo `id` con valor `1`, recibirá automáticamente la etiqueta `App\Models\Video:1`. Esto se debe a que Horizon buscará en las propiedades del trabajo cualquier modelo de Eloquent. Si se encuentran modelos de Eloquent, Horizon etiquetará el trabajo de forma inteligente utilizando el nombre de la clase del modelo y su clave principal:

```php
use App\Jobs\RenderVideo;
use App\Models\Video;

$video = Video::find(1);

RenderVideo::dispatch($video);
```

<a name="manually-tagging-jobs"></a>
#### Etiquetado manual de trabajos

Si deseas definir manualmente las etiquetas de uno de tus objetos encolables, puedes definir un método `tags` en la clase:

```php
class RenderVideo implements ShouldQueue
{
    /**
     * Get the tags that should be assigned to the job.
     *
     * @return array<int, string>
     */
    public function tags(): array
    {
        return ['render', 'video:'.$this->video->id];
    }
}
```

<a name="manually-tagging-event-listeners"></a>
#### Etiquetado manual de escuchadores de eventos

Al recuperar las etiquetas de un escuchador de eventos en cola, Horizon pasará automáticamente la instancia del evento al método `tags`, lo que te permite agregar datos del evento a las etiquetas:

```php
class SendRenderNotifications implements ShouldQueue
{
    /**
     * Get the tags that should be assigned to the listener.
     *
     * @return array<int, string>
     */
    public function tags(VideoRendered $event): array
    {
        return ['video:'.$event->video->id];
    }
}
```

<a name="notifications"></a>
## Notificaciones

> [!NOTE]
> Al configurar Horizon para enviar notificaciones de Slack o SMS, debes revisar los [prerrequisitos del canal de notificación correspondiente](/docs/{{version}}/notifications).

Si deseas recibir una notificación cuando una de tus colas tenga un tiempo de espera prolongado, puedes utilizar los métodos `Horizon::routeMailNotificationsTo`, `Horizon::routeSlackNotificationsTo` y `Horizon::routeSmsNotificationsTo`. Puedes llamar a estos métodos desde el método `boot` de `App\Providers\HorizonServiceProvider` de tu aplicación:

```php
/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    parent::boot();

    Horizon::routeSmsNotificationsTo('15556667777');
    Horizon::routeMailNotificationsTo('example@example.com');
    Horizon::routeSlackNotificationsTo('slack-webhook-url', '#channel');
}
```

<a name="configuring-notification-wait-time-thresholds"></a>
#### Configuración de los umbrales de tiempo de espera de las notificaciones

Puedes configurar cuántos segundos se consideran una "espera prolongada" dentro del archivo de configuración `config/horizon.php` de tu aplicación. La opción de configuración `waits` dentro de este archivo te permite controlar el umbral de espera prolongada para cada combinación de conexión / cola. Cualquier combinación de conexión / cola no definida utilizará de forma predeterminada un umbral de espera prolongada de 60 segundos:

```php
'waits' => [
    'redis:critical' => 30,
    'redis:default' => 60,
    'redis:batch' => 120,
],
```

Establecer el umbral de una cola en `0` desactivará las notificaciones de espera prolongada para esa cola.

<a name="metrics"></a>
## Métricas

Horizon incluye un panel de métricas que proporciona información sobre los tiempos de espera y el rendimiento de tus trabajos y colas. Para completar este panel, debes configurar el comando de Artisan `snapshot` de Horizon para que se ejecute cada cinco minutos en el archivo `routes/console.php` de tu aplicación:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('horizon:snapshot')->everyFiveMinutes();
```

Puedes configurar cuántas instantáneas conserva Horizon para sus gráficos de métricas utilizando la opción `metrics.trim_snapshots` en el archivo de configuración `config/horizon.php` de tu aplicación. Como esta opción limita el número de instantáneas en lugar de su antigüedad, el período de retención depende de la frecuencia con la que se ejecute el comando `horizon:snapshot`:

```php
'metrics' => [
    'trim_snapshots' => [
        'job' => 24,
        'queue' => 24,
    ],
],
```

Si deseas eliminar todos los datos de métricas, puedes invocar el comando de Artisan `horizon:clear-metrics`:

```shell
php artisan horizon:clear-metrics
```

<a name="deleting-failed-jobs"></a>
## Eliminación de trabajos fallidos

Si deseas eliminar un trabajo fallido, puedes utilizar el comando `horizon:forget`. El comando `horizon:forget` acepta el ID o UUID del trabajo fallido como su único argumento:

```shell
php artisan horizon:forget 5
```

Si deseas eliminar todos los trabajos fallidos, puedes proporcionar la opción `--all` al comando `horizon:forget`:

```shell
php artisan horizon:forget --all
```

<a name="clearing-jobs-from-queues"></a>
## Limpieza de trabajos de las colas

Si deseas eliminar todos los trabajos de la cola predeterminada de tu aplicación, puedes hacerlo utilizando el comando de Artisan `horizon:clear`:

```shell
php artisan horizon:clear
```

Puedes proporcionar la opción `queue` para eliminar trabajos de una cola específica:

```shell
php artisan horizon:clear --queue=emails
```
