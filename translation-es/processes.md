# Procesos

- [Introducción](#introduction)
- [Invocación de procesos](#invoking-processes)
    - [Opciones del proceso](#process-options)
    - [Salida del proceso](#process-output)
    - [Canalizaciones](#process-pipelines)
- [Procesos asíncronos](#asynchronous-processes)
    - [ID de procesos y señales](#process-ids-and-signals)
    - [Salida de procesos asíncronos](#asynchronous-process-output)
    - [Tiempos de espera de procesos asíncronos](#asynchronous-process-timeouts)
- [Procesos concurrentes](#concurrent-processes)
    - [Nombrar procesos del grupo](#naming-pool-processes)
    - [ID de procesos del grupo y señales](#pool-process-ids-and-signals)
- [Pruebas](#testing)
    - [Simulación de procesos](#faking-processes)
    - [Simulación de procesos específicos](#faking-specific-processes)
    - [Simulación de secuencias de procesos](#faking-process-sequences)
    - [Simulación de ciclos de vida de procesos asíncronos](#faking-asynchronous-process-lifecycles)
    - [Aserciones disponibles](#available-assertions)
    - [Prevención de procesos no controlados](#preventing-stray-processes)

<a name="introduction"></a>
## Introducción

Laravel proporciona una API expresiva y mínima alrededor del [componente Process de Symfony](https://symfony.com/doc/current/components/process.html), lo que te permite invocar procesos externos desde tu aplicación de Laravel de forma práctica. Las funciones de procesos de Laravel se centran en los casos de uso más comunes y en una excelente experiencia para desarrolladores.

<a name="invoking-processes"></a>
## Invocación de procesos

Para invocar un proceso, puedes utilizar los métodos `run` y `start` que ofrece la fachada `Process`. El método `run` invocará un proceso y esperará a que termine su ejecución, mientras que el método `start` se utiliza para la ejecución asíncrona de procesos. Examinaremos ambos enfoques en esta documentación. Primero, veamos cómo invocar un proceso síncrono básico e inspeccionar su resultado:

```php
use Illuminate\Support\Facades\Process;

$result = Process::run('ls -la');

return $result->output();
```

Por supuesto, la instancia de `Illuminate\Contracts\Process\ProcessResult` que devuelve el método `run` ofrece una variedad de métodos útiles que pueden utilizarse para inspeccionar el resultado del proceso:

```php
$result = Process::run('ls -la');

$result->command();
$result->successful();
$result->failed();
$result->output();
$result->errorOutput();
$result->exitCode();
```

<a name="throwing-exceptions"></a>
#### Lanzar excepciones

Si tienes un resultado de proceso y deseas lanzar una instancia de `Illuminate\Process\Exceptions\ProcessFailedException` si el código de salida es mayor que cero (lo que indica un fallo), puedes utilizar los métodos `throw` y `throwIf`. Si el proceso no falló, se devolverá la instancia de `ProcessResult`:

```php
$result = Process::run('ls -la')->throw();

$result = Process::run('ls -la')->throwIf($condition);
```

<a name="process-options"></a>
### Opciones del proceso

Por supuesto, es posible que necesites personalizar el comportamiento de un proceso antes de invocarlo. Afortunadamente, Laravel te permite ajustar una variedad de funciones de procesos, como el directorio de trabajo, el tiempo de espera y las variables de entorno.

<a name="working-directory-path"></a>
#### Ruta del directorio de trabajo

Puedes utilizar el método `path` para especificar el directorio de trabajo del proceso. Si este método no se invoca, el proceso heredará el directorio de trabajo del script PHP que se está ejecutando actualmente:

```php
$result = Process::path(__DIR__)->run('ls -la');
```

<a name="input"></a>
#### Entrada

Puedes proporcionar entrada a través de la "entrada estándar" del proceso utilizando el método `input`:

```php
$result = Process::input('Hello World')->run('cat');
```

<a name="timeouts"></a>
#### Tiempos de espera

Por defecto, los procesos lanzarán una instancia de `Illuminate\Process\Exceptions\ProcessTimedOutException` después de ejecutarse durante más de 60 segundos. Sin embargo, puedes personalizar este comportamiento mediante el método `timeout`:

```php
$result = Process::timeout(120)->run('bash import.sh');
```

Los métodos `timeout` e `idleTimeout` también aceptan instancias de `CarbonInterval`:

```php
use function Illuminate\Support\minutes;

$result = Process::timeout(minutes(2))->run('bash import.sh');
```

O bien, si deseas desactivar por completo el tiempo de espera del proceso, puedes invocar el método `forever`:

```php
$result = Process::forever()->run('bash import.sh');
```

El método `idleTimeout` puede utilizarse para especificar el número máximo de segundos que el proceso puede ejecutarse sin devolver ninguna salida:

```php
$result = Process::timeout(60)->idleTimeout(30)->run('bash import.sh');
```

<a name="environment-variables"></a>
#### Variables de entorno

Las variables de entorno pueden proporcionarse al proceso mediante el método `env`. El proceso invocado también heredará todas las variables de entorno definidas por tu sistema:

```php
$result = Process::forever()
    ->env(['IMPORT_PATH' => __DIR__])
    ->run('bash import.sh');
```

Si deseas eliminar una variable de entorno heredada del proceso invocado, puedes proporcionar esa variable de entorno con un valor de `false`:

```php
$result = Process::forever()
    ->env(['LOAD_PATH' => false])
    ->run('bash import.sh');
```

<a name="tty-mode"></a>
#### Modo TTY

El método `tty` puede utilizarse para habilitar el modo TTY para tu proceso. El modo TTY conecta la entrada y la salida del proceso con la entrada y la salida de tu programa, lo que permite que tu proceso abra un editor como Vim o Nano como un proceso:

```php
Process::forever()->tty()->run('vim');
```

> [!WARNING]
> El modo TTY no es compatible con Windows.

<a name="process-output"></a>
### Salida del proceso

Como se explicó anteriormente, la salida del proceso puede accederse utilizando los métodos `output` (stdout) y `errorOutput` (stderr) en un resultado de proceso:

```php
use Illuminate\Support\Facades\Process;

$result = Process::run('ls -la');

echo $result->output();
echo $result->errorOutput();
```

Sin embargo, la salida también puede recopilarse en tiempo real pasando una closure como segundo argumento al método `run`. La closure recibirá dos argumentos: el "tipo" de salida (`stdout` o `stderr`) y la propia cadena de salida:

```php
$result = Process::run('ls -la', function (string $type, string $output) {
    echo $output;
});
```

Laravel también ofrece los métodos `seeInOutput` y `seeInErrorOutput`, que proporcionan una forma práctica de determinar si una cadena determinada estaba contenida en la salida del proceso:

```php
if (Process::run('ls -la')->seeInOutput('laravel')) {
    // ...
}
```

<a name="disabling-process-output"></a>
#### Desactivar la salida del proceso

Si tu proceso está escribiendo una cantidad significativa de salida que no te interesa, puedes ahorrar memoria desactivando por completo la recuperación de la salida. Para lograrlo, invoca el método `quietly` mientras construyes el proceso:

```php
use Illuminate\Support\Facades\Process;

$result = Process::quietly()->run('bash import.sh');
```

<a name="process-pipelines"></a>
### Canalizaciones

A veces es posible que quieras convertir la salida de un proceso en la entrada de otro proceso. Esto se conoce a menudo como "canalizar" la salida de un proceso hacia otro. El método `pipe` que proporcionan las fachadas `Process` facilita su realización. El método `pipe` ejecutará los procesos canalizados de forma síncrona y devolverá el resultado del proceso para el último proceso de la canalización:

```php
use Illuminate\Process\Pipe;
use Illuminate\Support\Facades\Process;

$result = Process::pipe(function (Pipe $pipe) {
    $pipe->command('cat example.txt');
    $pipe->command('grep -i "laravel"');
});

if ($result->successful()) {
    // ...
}
```

Si no necesitas personalizar los procesos individuales que conforman la canalización, puedes simplemente pasar un arreglo de cadenas de comandos al método `pipe`:

```php
$result = Process::pipe([
    'cat example.txt',
    'grep -i "laravel"',
]);
```

La salida del proceso puede recopilarse en tiempo real pasando una closure como segundo argumento al método `pipe`. La closure recibirá dos argumentos: el "tipo" de salida (`stdout` o `stderr`) y la propia cadena de salida:

```php
$result = Process::pipe(function (Pipe $pipe) {
    $pipe->command('cat example.txt');
    $pipe->command('grep -i "laravel"');
}, function (string $type, string $output) {
    echo $output;
});
```

Laravel también te permite asignar claves de cadena a cada proceso dentro de una canalización mediante el método `as`. Esta clave también se pasará a la closure de salida proporcionada al método `pipe`, lo que te permitirá determinar a qué proceso pertenece la salida:

```php
$result = Process::pipe(function (Pipe $pipe) {
    $pipe->as('first')->command('cat example.txt');
    $pipe->as('second')->command('grep -i "laravel"');
}, function (string $type, string $output, string $key) {
    // ...
});
```

<a name="asynchronous-processes"></a>
## Procesos asíncronos

Mientras que el método `run` invoca procesos de forma síncrona, el método `start` puede utilizarse para invocar un proceso de forma asíncrona. Esto permite que tu aplicación siga realizando otras tareas mientras el proceso se ejecuta en segundo plano. Una vez que el proceso ha sido invocado, puedes utilizar el método `running` para determinar si el proceso sigue en ejecución:

```php
$process = Process::timeout(120)->start('bash import.sh');

while ($process->running()) {
    // ...
}

$result = $process->wait();
```

Como habrás notado, puedes invocar el método `wait` para esperar hasta que el proceso termine su ejecución y recuperar la instancia de `ProcessResult`:

```php
$process = Process::timeout(120)->start('bash import.sh');

// ...

$result = $process->wait();
```

<a name="process-ids-and-signals"></a>
### ID de procesos y señales

El método `id` puede utilizarse para recuperar el ID de proceso asignado por el sistema operativo del proceso en ejecución:

```php
$process = Process::start('bash import.sh');

return $process->id();
```

Puedes utilizar el método `signal` para enviar una "señal" al proceso en ejecución. Puedes encontrar una lista de constantes de señales predefinidas en la [documentación de PHP](https://www.php.net/manual/en/pcntl.constants.php):

```php
$process->signal(SIGUSR2);
```

<a name="asynchronous-process-output"></a>
### Salida de procesos asíncronos

Mientras un proceso asíncrono se está ejecutando, puedes acceder a toda su salida actual utilizando los métodos `output` y `errorOutput`; sin embargo, puedes utilizar `latestOutput` y `latestErrorOutput` para acceder a la salida del proceso que ha ocurrido desde la última vez que se recuperó la salida:

```php
$process = Process::timeout(120)->start('bash import.sh');

while ($process->running()) {
    echo $process->latestOutput();
    echo $process->latestErrorOutput();

    sleep(1);
}
```

Al igual que el método `run`, la salida también puede recopilarse en tiempo real desde procesos asíncronos pasando una closure como segundo argumento al método `start`. La closure recibirá dos argumentos: el "tipo" de salida (`stdout` o `stderr`) y la propia cadena de salida:

```php
$process = Process::start('bash import.sh', function (string $type, string $output) {
    echo $output;
});

$result = $process->wait();
```

En lugar de esperar hasta que el proceso haya terminado, puedes utilizar el método `waitUntil` para dejar de esperar según la salida del proceso. Laravel dejará de esperar a que el proceso termine cuando la closure proporcionada al método `waitUntil` devuelva `true`:

```php
$process = Process::start('bash import.sh');

$process->waitUntil(function (string $type, string $output) {
    return $output === 'Ready...';
});
```

<a name="asynchronous-process-timeouts"></a>
### Tiempos de espera de procesos asíncronos

Mientras un proceso asíncrono se está ejecutando, puedes verificar que el proceso no haya agotado su tiempo de espera utilizando el método `ensureNotTimedOut`. Este método lanzará una [excepción por tiempo de espera agotado](#timeouts) si el proceso ha agotado su tiempo de espera:

```php
$process = Process::timeout(120)->start('bash import.sh');

while ($process->running()) {
    $process->ensureNotTimedOut();

    // ...

    sleep(1);
}
```

<a name="concurrent-processes"></a>
## Procesos concurrentes

Laravel también facilita enormemente la gestión de un grupo de procesos concurrentes y asíncronos, lo que te permite ejecutar fácilmente muchas tareas simultáneamente. Para empezar, invoca el método `pool`, que acepta una closure que recibe una instancia de `Illuminate\Process\Pool`.

Dentro de esta closure, puedes definir los procesos que pertenecen al grupo. Una vez que un grupo de procesos se haya iniciado mediante el método `start`, puedes acceder a la [colección](/docs/{{version}}/collections) de procesos en ejecución mediante el método `running`:

```php
use Illuminate\Process\Pool;
use Illuminate\Support\Facades\Process;

$pool = Process::pool(function (Pool $pool) {
    $pool->path(__DIR__)->command('bash import-1.sh');
    $pool->path(__DIR__)->command('bash import-2.sh');
    $pool->path(__DIR__)->command('bash import-3.sh');
})->start(function (string $type, string $output, int $key) {
    // ...
});

while ($pool->running()->isNotEmpty()) {
    // ...
}

$results = $pool->wait();
```

Como puedes ver, puedes esperar a que todos los procesos del grupo terminen su ejecución y resolver sus resultados mediante el método `wait`. El método `wait` devuelve un objeto accesible como arreglo que te permite acceder a la instancia de `ProcessResult` de cada proceso en el grupo mediante su clave:

```php
$results = $pool->wait();

echo $results[0]->output();
```

O bien, por conveniencia, el método `concurrently` puede utilizarse para iniciar un grupo de procesos asíncronos y esperar inmediatamente sus resultados. Esto puede proporcionar una sintaxis particularmente expresiva cuando se combina con las capacidades de desestructuración de arreglos de PHP:

```php
[$first, $second, $third] = Process::concurrently(function (Pool $pool) {
    $pool->path(__DIR__)->command('ls -la');
    $pool->path(app_path())->command('ls -la');
    $pool->path(storage_path())->command('ls -la');
});

echo $first->output();
```

<a name="naming-pool-processes"></a>
### Nombrar procesos del grupo

Acceder a los resultados del grupo de procesos mediante una clave numérica no es muy expresivo; por lo tanto, Laravel te permite asignar claves de cadena a cada proceso dentro de un grupo mediante el método `as`. Esta clave también se pasará a la closure proporcionada al método `start`, lo que te permitirá determinar a qué proceso pertenece la salida:

```php
$pool = Process::pool(function (Pool $pool) {
    $pool->as('first')->command('bash import-1.sh');
    $pool->as('second')->command('bash import-2.sh');
    $pool->as('third')->command('bash import-3.sh');
})->start(function (string $type, string $output, string $key) {
    // ...
});

$results = $pool->wait();

return $results['first']->output();
```

<a name="pool-process-ids-and-signals"></a>
### ID de procesos del grupo y señales

Dado que el método `running` del grupo de procesos proporciona una colección de todos los procesos invocados dentro del grupo, puedes acceder fácilmente a los ID de procesos subyacentes del grupo:

```php
$processIds = $pool->running()->map->id();
```

Y, por conveniencia, puedes invocar el método `signal` en un grupo de procesos para enviar una señal a cada proceso dentro del grupo:

```php
$pool->signal(SIGUSR2);
```

<a name="testing"></a>
## Pruebas

Muchos servicios de Laravel proporcionan funcionalidad para ayudarte a escribir pruebas de forma fácil y expresiva, y el servicio de procesos de Laravel no es una excepción. El método `fake` de la fachada `Process` te permite indicar a Laravel que devuelva resultados simulados / ficticios cuando se invocan procesos.

<a name="faking-processes"></a>
### Simulación de procesos

Para explorar la capacidad de Laravel para simular procesos, imaginemos una ruta que invoca un proceso:

```php
use Illuminate\Support\Facades\Process;
use Illuminate\Support\Facades\Route;

Route::get('/import', function () {
    Process::run('bash import.sh');

    return 'Import complete!';
});
```

Al probar esta ruta, podemos indicar a Laravel que devuelva un resultado de proceso simulado y exitoso para cada proceso invocado llamando al método `fake` en la fachada `Process` sin argumentos. Además, incluso podemos [comprobar](#available-assertions) que un proceso determinado fue "ejecutado":

```php tab=Pest
<?php

use Illuminate\Contracts\Process\ProcessResult;
use Illuminate\Process\PendingProcess;
use Illuminate\Support\Facades\Process;

test('process is invoked', function () {
    Process::fake();

    $response = $this->get('/import');

    // Simple process assertion...
    Process::assertRan('bash import.sh');

    // Or, inspecting the process configuration...
    Process::assertRan(function (PendingProcess $process, ProcessResult $result) {
        return $process->command === 'bash import.sh' &&
               $process->timeout === 60;
    });
});
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Contracts\Process\ProcessResult;
use Illuminate\Process\PendingProcess;
use Illuminate\Support\Facades\Process;
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_process_is_invoked(): void
    {
        Process::fake();

        $response = $this->get('/import');

        // Simple process assertion...
        Process::assertRan('bash import.sh');

        // Or, inspecting the process configuration...
        Process::assertRan(function (PendingProcess $process, ProcessResult $result) {
            return $process->command === 'bash import.sh' &&
                   $process->timeout === 60;
        });
    }
}
```

Como se explicó, invocar el método `fake` en la fachada `Process` indicará a Laravel que siempre devuelva un resultado de proceso exitoso sin salida. Sin embargo, puedes especificar fácilmente la salida y el código de salida para los procesos simulados utilizando el método `result` de la fachada `Process`:

```php
Process::fake([
    '*' => Process::result(
        output: 'Test output',
        errorOutput: 'Test error output',
        exitCode: 1,
    ),
]);
```

<a name="faking-specific-processes"></a>
### Simulación de procesos específicos

Como habrás notado en un ejemplo anterior, la fachada `Process` te permite especificar diferentes resultados simulados por proceso pasando un arreglo al método `fake`.

Las claves del arreglo deben representar los patrones de comandos que deseas simular y sus resultados asociados. El carácter `*` puede utilizarse como carácter comodín. Cualquier comando de proceso que no haya sido simulado se invocará realmente. Puedes utilizar el método `result` de la fachada `Process` para construir resultados simulados / ficticios para estos comandos:

```php
Process::fake([
    'cat *' => Process::result(
        output: 'Test "cat" output',
    ),
    'ls *' => Process::result(
        output: 'Test "ls" output',
    ),
]);
```

Si no necesitas personalizar el código de salida o la salida de error de un proceso simulado, puede que te resulte más práctico especificar los resultados de procesos simulados como cadenas simples:

```php
Process::fake([
    'cat *' => 'Test "cat" output',
    'ls *' => 'Test "ls" output',
]);
```

<a name="faking-process-sequences"></a>
### Simulación de secuencias de procesos

Si el código que estás probando invoca múltiples procesos con el mismo comando, es posible que desees asignar un resultado de proceso simulado diferente a cada invocación de proceso. Puedes lograrlo mediante el método `sequence` de la fachada `Process`:

```php
Process::fake([
    'ls *' => Process::sequence()
        ->push(Process::result('First invocation'))
        ->push(Process::result('Second invocation')),
]);
```

<a name="faking-asynchronous-process-lifecycles"></a>
### Simulación de ciclos de vida de procesos asíncronos

Hasta ahora, hemos hablado principalmente de simular procesos que se invocan de forma síncrona utilizando el método `run`. Sin embargo, si intentas probar código que interactúa con procesos asíncronos invocados mediante `start`, es posible que necesites un enfoque más sofisticado para describir tus procesos simulados.

Por ejemplo, imaginemos la siguiente ruta que interactúa con un proceso asíncrono:

```php
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Route;

Route::get('/import', function () {
    $process = Process::start('bash import.sh');

    while ($process->running()) {
        Log::info($process->latestOutput());
        Log::info($process->latestErrorOutput());
    }

    return 'Done';
});
```

Para simular correctamente este proceso, necesitamos poder describir cuántas veces el método `running` debería devolver `true`. Además, es posible que queramos especificar múltiples líneas de salida que deberían devolverse en secuencia. Para lograrlo, podemos utilizar el método `describe` de la fachada `Process`:

```php
Process::fake([
    'bash import.sh' => Process::describe()
        ->output('First line of standard output')
        ->errorOutput('First line of error output')
        ->output('Second line of standard output')
        ->exitCode(0)
        ->iterations(3),
]);
```

Examinemos el ejemplo anterior en detalle. Utilizando los métodos `output` y `errorOutput`, podemos especificar múltiples líneas de salida que se devolverán en secuencia. El método `exitCode` puede utilizarse para especificar el código de salida final del proceso simulado. Por último, el método `iterations` puede utilizarse para especificar cuántas veces el método `running` debería devolver `true`.

<a name="available-assertions"></a>
### Aserciones disponibles

Como [se trató anteriormente](#faking-processes), Laravel proporciona varias aserciones de procesos para tus pruebas de características. A continuación discutiremos cada una de estas aserciones.

<a name="assert-process-ran"></a>
#### assertRan

Comprueba que un proceso determinado fue invocado:

```php
use Illuminate\Support\Facades\Process;

Process::assertRan('ls -la');
```

Cuando el proceso fue invocado con un arreglo de argumentos, puedes pasar el mismo arreglo a la aserción:

```php
Process::assertRan(['php', 'artisan', 'migrate']);
```

Los métodos `assertRanTimes` y `assertDidntRun` también aceptan comandos en forma de arreglo.

El método `assertRan` también acepta una closure, que recibirá una instancia de un proceso y un resultado de proceso, lo que te permitirá inspeccionar las opciones configuradas del proceso. Si esta closure devuelve `true`, la aserción se considerará "aprobada":

```php
Process::assertRan(fn ($process, $result) =>
    $process->command === 'ls -la' &&
    $process->path === __DIR__ &&
    $process->timeout === 60
);
```

El `$process` pasado a la closure de `assertRan` es una instancia de `Illuminate\Process\PendingProcess`, mientras que el `$result` es una instancia de `Illuminate\Contracts\Process\ProcessResult`.

<a name="assert-process-didnt-run"></a>
#### assertDidntRun

Comprueba que un proceso determinado no fue invocado:

```php
use Illuminate\Support\Facades\Process;

Process::assertDidntRun('ls -la');
```

Al igual que el método `assertRan`, el método `assertDidntRun` también acepta una closure, que recibirá una instancia de un proceso y un resultado de proceso, lo que te permitirá inspeccionar las opciones configuradas del proceso. Si esta closure devuelve `true`, la aserción se considerará "fallida":

```php
Process::assertDidntRun(fn (PendingProcess $process, ProcessResult $result) =>
    $process->command === 'ls -la'
);
```

<a name="assert-process-ran-times"></a>
#### assertRanTimes

Comprueba que un proceso determinado fue invocado un número determinado de veces:

```php
use Illuminate\Support\Facades\Process;

Process::assertRanTimes('ls -la', times: 3);
```

El método `assertRanTimes` también acepta una closure, que recibirá una instancia de `PendingProcess` y `ProcessResult`, lo que te permitirá inspeccionar las opciones configuradas del proceso. Si esta closure devuelve `true` y el proceso fue invocado el número de veces especificado, la aserción se considerará "aprobada":

```php
Process::assertRanTimes(function (PendingProcess $process, ProcessResult $result) {
    return $process->command === 'ls -la';
}, times: 3);
```

<a name="assert-processes-ran-in-order"></a>
#### assertRanInOrder

Comprueba que los procesos fueron invocados en un orden determinado:

```php
Process::assertRanInOrder([
    'git fetch',
    'composer install',
]);
```

El método `assertRanInOrder` acepta cadenas de comandos, arreglos de argumentos de comandos o closures como las demás aserciones de procesos.

<a name="preventing-stray-processes"></a>
### Prevención de procesos no controlados

Si deseas asegurarte de que todos los procesos invocados hayan sido simulados en tu prueba individual o en tu conjunto completo de pruebas, puedes llamar al método `preventStrayProcesses`. Después de llamar a este método, cualquier proceso que no tenga un resultado simulado correspondiente lanzará una excepción en lugar de iniciar un proceso real:

```php
use Illuminate\Support\Facades\Process;

Process::preventStrayProcesses();

Process::fake([
    'ls *' => 'Test output...',
]);

// Fake response is returned...
Process::run('ls -la');

// An exception is thrown...
Process::run('bash import.sh');
```
