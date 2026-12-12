# Programación de tareas

- [Introducción](#introduction)
- [Definición de horarios](#defining-schedules)
    - [Programación de comandos de Artisan](#scheduling-artisan-commands)
    - [Programación de trabajos en cola](#scheduling-queued-jobs)
    - [Programación de comandos de shell](#scheduling-shell-commands)
    - [Opciones de frecuencia de horarios](#schedule-frequency-options)
    - [Zonas horarias](#timezones)
    - [Prevención de solapamientos de tareas](#preventing-task-overlaps)
    - [Ejecución de tareas en un solo servidor](#running-tasks-on-one-server)
    - [Tareas en segundo plano](#background-tasks)
    - [Modo de mantenimiento](#maintenance-mode)
    - [Pausa de tareas programadas](#pausing-scheduled-tasks)
    - [Grupos de horarios](#schedule-groups)
- [Ejecución del programador](#running-the-scheduler)
    - [Tareas programadas por debajo de un minuto](#sub-minute-scheduled-tasks)
    - [Ejecución local del programador](#running-the-scheduler-locally)
- [Salida de tareas](#task-output)
- [Funciones de enlace de tareas](#task-hooks)
- [Eventos](#events)

<a name="introduction"></a>
## Introducción

Anteriormente, es posible que haya escrito una entrada de configuración de cron para cada tarea que necesitaba programar en su servidor. Sin embargo, esto puede convertirse rápidamente en una molestia, porque su horario de tareas ya no está en el control de versiones y debe ingresar por SSH a su servidor para ver sus entradas de cron existentes o agregar entradas adicionales.

El programador de comandos de Laravel ofrece un enfoque nuevo para gestionar las tareas programadas en su servidor. El programador le permite definir de forma fluida y expresiva el horario de sus comandos en la propia aplicación de Laravel. Al utilizar el programador, solo se necesita una única entrada de cron en su servidor. El horario de las tareas se define normalmente en el archivo `routes/console.php` de su aplicación.

<a name="defining-schedules"></a>
## Definición de horarios

Puede definir todas sus tareas programadas en el archivo `routes/console.php` de su aplicación. Para empezar, veamos un ejemplo. En este ejemplo, programaremos una función de cierre (closure) que se llamará cada día a medianoche. Dentro de la función de cierre ejecutaremos una consulta a la base de datos (database) para vaciar una tabla:

```php
<?php

use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schedule;

Schedule::call(function () {
    DB::table('recent_users')->delete();
})->daily();
```

Además de programar mediante funciones de cierre (closures), también puede programar [objetos invocables](https://secure.php.net/manual/en/language.oop5.magic.php#object.invoke). Los objetos invocables son clases sencillas de PHP que contienen un método `__invoke`:

```php
Schedule::call(new DeleteRecentUsers)->daily();
```

Si prefiere reservar el archivo `routes/console.php` solo para las definiciones de comandos, puede utilizar el método `withSchedule` en el archivo `bootstrap/app.php` de su aplicación para definir sus tareas programadas. Este método acepta una función de cierre (closure) que recibe una instancia del programador:

```php
use Illuminate\Console\Scheduling\Schedule;

->withSchedule(function (Schedule $schedule) {
    $schedule->call(new DeleteRecentUsers)->daily();
})
```

Si desea ver un resumen de sus tareas programadas y la próxima vez que están programadas para ejecutarse, puede utilizar el comando de Artisan `schedule:list`:

```shell
php artisan schedule:list
```

<a name="scheduling-artisan-commands"></a>
### Programación de comandos de Artisan

Además de programar funciones de cierre (closures), también puede programar [comandos de Artisan](/docs/{{version}}/artisan) y comandos del sistema. Por ejemplo, puede utilizar el método `command` para programar un comando de Artisan usando el nombre o la clase del comando.

Al programar comandos de Artisan usando el nombre de clase del comando, puede pasar un arreglo de argumentos adicionales de línea de comandos que deben proporcionarse al comando cuando se invoque:

```php
use App\Console\Commands\SendEmailsCommand;
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send Taylor --force')->daily();

Schedule::command(SendEmailsCommand::class, ['Taylor', '--force'])->daily();
```

<a name="scheduling-artisan-closure-commands"></a>
#### Programación de comandos de Artisan con funciones de cierre

Si desea programar un comando de Artisan definido mediante una función de cierre (closure), puede encadenar los métodos relacionados con la programación después de la definición del comando:

```php
Artisan::command('delete:recent-users', function () {
    DB::table('recent_users')->delete();
})->purpose('Delete recent users')->daily();
```

Si necesita pasar argumentos al comando de función de cierre (closure), puede proporcionárselos al método `schedule`:

```php
Artisan::command('emails:send {user} {--force}', function ($user) {
    // ...
})->purpose('Send emails to the specified user')->schedule(['Taylor', '--force'])->daily();
```

<a name="scheduling-queued-jobs"></a>
### Programación de trabajos en cola

El método `job` se puede utilizar para programar un [trabajo en cola](/docs/{{version}}/queues). Este método ofrece una forma cómoda de programar trabajos en cola sin utilizar el método `call` para definir funciones de cierre (closures) que pongan el trabajo en cola:

```php
use App\Jobs\Heartbeat;
use Illuminate\Support\Facades\Schedule;

Schedule::job(new Heartbeat)->everyFiveMinutes();
```

Los argumentos opcionales segundo y tercero se pueden proporcionar al método `job`, los cuales especifican el nombre de la cola y la conexión de cola que deben utilizarse para poner el trabajo en cola:

```php
use App\Jobs\Heartbeat;
use Illuminate\Support\Facades\Schedule;

// Dispatch the job to the "heartbeats" queue on the "sqs" connection...
Schedule::job(new Heartbeat, 'heartbeats', 'sqs')->everyFiveMinutes();
```

<a name="scheduling-shell-commands"></a>
### Programación de comandos de shell

El método `exec` se puede utilizar para ejecutar un comando en el sistema operativo:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::exec('node /home/forge/script.js')->daily();
```

<a name="schedule-frequency-options"></a>
### Opciones de frecuencia de horarios

Ya hemos visto algunos ejemplos de cómo puede configurar una tarea para que se ejecute en intervalos especificados. Sin embargo, hay muchas más frecuencias de horarios de tareas que puede asignar a una tarea:

<div class="overflow-auto">

| Método                             | Descripción                                              |
| ---------------------------------- | -------------------------------------------------------- |
| `->cron('* * * * *');`             | Ejecuta la tarea con un horario cron personalizado. |
| `->everySecond();`                 | Ejecuta la tarea cada segundo. |
| `->everyTwoSeconds();`             | Ejecuta la tarea cada dos segundos. |
| `->everyFiveSeconds();`            | Ejecuta la tarea cada cinco segundos. |
| `->everyTenSeconds();`             | Ejecuta la tarea cada diez segundos. |
| `->everyFifteenSeconds();`         | Ejecuta la tarea cada quince segundos. |
| `->everyTwentySeconds();`          | Ejecuta la tarea cada veinte segundos. |
| `->everyThirtySeconds();`          | Ejecuta la tarea cada treinta segundos. |
| `->everyMinute();`                 | Ejecuta la tarea cada minuto. |
| `->everyTwoMinutes();`             | Ejecuta la tarea cada dos minutos. |
| `->everyThreeMinutes();`           | Ejecuta la tarea cada tres minutos. |
| `->everyFourMinutes();`            | Ejecuta la tarea cada cuatro minutos. |
| `->everyFiveMinutes();`            | Ejecuta la tarea cada cinco minutos. |
| `->everyTenMinutes();`             | Ejecuta la tarea cada diez minutos. |
| `->everyFifteenMinutes();`         | Ejecuta la tarea cada quince minutos. |
| `->everyThirtyMinutes();`          | Ejecuta la tarea cada treinta minutos. |
| `->hourly();`                      | Ejecuta la tarea cada hora. |
| `->hourlyAt(17);`                  | Ejecuta la tarea cada hora a los 17 minutos de la hora. |
| `->everyOddHour($minutes = 0);`    | Ejecuta la tarea cada hora impar. |
| `->everyTwoHours($minutes = 0);`   | Ejecuta la tarea cada dos horas. |
| `->everyThreeHours($minutes = 0);` | Ejecuta la tarea cada tres horas. |
| `->everyFourHours($minutes = 0);`  | Ejecuta la tarea cada cuatro horas. |
| `->everySixHours($minutes = 0);`   | Ejecuta la tarea cada seis horas. |
| `->daily();`                       | Ejecuta la tarea cada día a medianoche. |
| `->dailyAt('13:00');`              | Ejecuta la tarea cada día a las 13:00. |
| `->twiceDaily(1, 13);`             | Ejecuta la tarea a diario a las 1:00 y 13:00. |
| `->twiceDailyAt(1, 13, 15);`       | Ejecuta la tarea a diario a las 1:15 y 13:15. |
| `->daysOfMonth([1, 10, 20]);`      | Ejecuta la tarea en días específicos del mes. |
| `->weekly();`                      | Ejecuta la tarea cada domingo a las 00:00. |
| `->weeklyOn(1, '8:00');`           | Ejecuta la tarea cada semana el lunes a las 8:00. |
| `->monthly();`                     | Ejecuta la tarea el primer día de cada mes a las 00:00. |
| `->monthlyOn(4, '15:00');`         | Ejecuta la tarea cada mes el día 4 a las 15:00. |
| `->twiceMonthly(1, 16, '13:00');`  | Ejecuta la tarea cada mes los días 1 y 16 a las 13:00. |
| `->lastDayOfMonth('15:00');`       | Ejecuta la tarea el último día del mes a las 15:00. |
| `->quarterly();`                   | Ejecuta la tarea el primer día de cada trimestre a las 00:00. |
| `->quarterlyOn(4, '14:00');`       | Ejecuta la tarea cada trimestre el día 4 a las 14:00. |
| `->yearly();`                      | Ejecuta la tarea el primer día de cada año a las 00:00. |
| `->yearlyOn(6, 1, '17:00');`       | Ejecuta la tarea cada año el 1 de junio a las 17:00. |
| `->timezone('America/New_York');`  | Establece la zona horaria de la tarea. |

</div>

Estos métodos se pueden combinar con restricciones adicionales para crear horarios aún más ajustados que solo se ejecuten en determinados días de la semana. Por ejemplo, puede programar un comando para que se ejecute semanalmente los lunes:

```php
use Illuminate\Support\Facades\Schedule;

// Run once per week on Monday at 1 PM...
Schedule::call(function () {
    // ...
})->weekly()->mondays()->at('13:00');

// Run hourly from 8 AM to 5 PM on weekdays...
Schedule::command('foo')
    ->weekdays()
    ->hourly()
    ->timezone('America/Chicago')
    ->between('8:00', '17:00');
```

A continuación se muestra una lista de restricciones adicionales de horarios:

<div class="overflow-auto">

| Método                                   | Descripción                                            |
| ---------------------------------------- | ------------------------------------------------------ |
| `->weekdays();`                          | Limita la tarea a los días laborables. |
| `->weekends();`                          | Limita la tarea a los fines de semana. |
| `->sundays();`                           | Limita la tarea al domingo. |
| `->mondays();`                           | Limita la tarea al lunes. |
| `->tuesdays();`                          | Limita la tarea al martes. |
| `->wednesdays();`                        | Limita la tarea al miércoles. |
| `->thursdays();`                         | Limita la tarea al jueves. |
| `->fridays();`                           | Limita la tarea al viernes. |
| `->saturdays();`                         | Limita la tarea al sábado. |
| `->days(array\|mixed);`                  | Limit the task to specific days.                       |
| `->between($startTime, $endTime);`       | Limita la tarea para que se ejecute entre las horas de inicio y fin. |
| `->unlessBetween($startTime, $endTime);` | Limita la tarea para que no se ejecute entre las horas de inicio y fin. |
| `->when(Closure);`                       | Limita la tarea en función de una prueba de veracidad. |
| `->environments($env);`                  | Limita la tarea a entornos específicos. |

</div>

<a name="day-constraints"></a>
#### Restricciones por día

El método `days` se puede utilizar para limitar la ejecución de una tarea a días específicos de la semana. Por ejemplo, puede programar un comando para que se ejecute cada hora los domingos y los miércoles:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->hourly()
    ->days([0, 3]);
```

Alternativamente, puede utilizar las constantes disponibles en la clase `Illuminate\Console\Scheduling\Schedule` al definir los días en que debe ejecutarse una tarea:

```php
use Illuminate\Support\Facades;
use Illuminate\Console\Scheduling\Schedule;

Facades\Schedule::command('emails:send')
    ->hourly()
    ->days([Schedule::SUNDAY, Schedule::WEDNESDAY]);
```

<a name="between-time-constraints"></a>
#### Restricciones por intervalo de tiempo

El método `between` se puede utilizar para limitar la ejecución de una tarea en función de la hora del día:

```php
Schedule::command('emails:send')
    ->hourly()
    ->between('7:00', '22:00');
```

De forma similar, el método `unlessBetween` se puede utilizar para excluir la ejecución de una tarea durante un período de tiempo:

```php
Schedule::command('emails:send')
    ->hourly()
    ->unlessBetween('23:00', '4:00');
```

<a name="truth-test-constraints"></a>
#### Restricciones de prueba de veracidad

El método `when` se puede utilizar para limitar la ejecución de una tarea en función del resultado de una prueba de veracidad determinada. En otras palabras, si la función de cierre (closure) dada devuelve `true`, la tarea se ejecutará siempre que ninguna otra condición restrictiva impida la ejecución de la tarea:

```php
Schedule::command('emails:send')->daily()->when(function () {
    return true;
});
```

El método `skip` se puede considerar el inverso de `when`. Si el método `skip` devuelve `true`, la tarea programada no se ejecutará:

```php
Schedule::command('emails:send')->daily()->skip(function () {
    return true;
});
```

Al utilizar métodos `when` encadenados, el comando programado solo se ejecutará si todas las condiciones `when` devuelven `true`.

<a name="environment-constraints"></a>
#### Restricciones de entorno

El método `environments` se puede utilizar para ejecutar tareas solo en los entornos dados (tal como se definen mediante la [variable de entorno](/docs/{{version}}/configuration#environment-configuration) `APP_ENV`):

```php
Schedule::command('emails:send')
    ->daily()
    ->environments(['staging', 'production']);
```

<a name="timezones"></a>
### Zonas horarias

Utilizando el método `timezone`, puede especificar que la hora de una tarea programada debe interpretarse dentro de una zona horaria dada:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('report:generate')
    ->timezone('America/New_York')
    ->at('2:00');
```

Si asigna repetidamente la misma zona horaria a todas sus tareas programadas, puede especificar qué zona horaria debe asignarse a todos los horarios definiendo una opción `schedule_timezone` dentro del archivo de configuración `app` de su aplicación:

```php
'timezone' => 'UTC',

'schedule_timezone' => 'America/Chicago',
```

> [!WARNING]
> Recuerde que algunas zonas horarias utilizan el horario de verano. Cuando se produzcan cambios de horario de verano, su tarea programada puede ejecutarse dos veces o incluso no ejecutarse en absoluto. Por este motivo, recomendamos evitar la programación por zona horaria siempre que sea posible.

<a name="preventing-task-overlaps"></a>
### Prevención de solapamientos de tareas

De forma predeterminada, las tareas programadas se ejecutarán incluso si la instancia anterior de la tarea sigue en ejecución. Para evitarlo, puede utilizar el método `withoutOverlapping`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')->withoutOverlapping();
```

En este ejemplo, el [comando de Artisan](/docs/{{version}}/artisan) `emails:send` se ejecutará cada minuto si no se está ejecutando ya. El método `withoutOverlapping` es especialmente útil si tiene tareas cuyo tiempo de ejecución varía enormemente, lo que le impide predecir exactamente cuánto tardará una tarea determinada:

Si es necesario, puede especificar cuántos minutos deben transcurrir antes de que expire el bloqueo de «sin solapamiento». De forma predeterminada, el bloqueo expirará después de 24 horas:

```php
Schedule::command('emails:send')->withoutOverlapping(10);
```

Internamente, el método `withoutOverlapping` utiliza la [caché](/docs/{{version}}/cache) de su aplicación para obtener bloqueos. Si es necesario, puede borrar estos bloqueos de caché utilizando el comando de Artisan `schedule:clear-cache`. Esto normalmente solo es necesario si una tarea se bloquea debido a un problema inesperado del servidor:

<a name="running-tasks-on-one-server"></a>
### Ejecución de tareas en un solo servidor

> [!WARNING]
> Para utilizar esta función, su aplicación debe estar usando el controlador de caché `database`, `memcached`, `dynamodb` o `redis` como controlador de caché predeterminado de su aplicación. Además, todos los servidores deben comunicarse con el mismo servidor de caché central.

Si el programador de su aplicación se ejecuta en varios servidores, puede limitar un trabajo programado para que se ejecute solo en un único servidor. Por ejemplo, suponga que tiene una tarea programada que genera un nuevo informe cada viernes por la noche. Si el programador de tareas se ejecuta en tres servidores de trabajo, la tarea programada se ejecutará en los tres servidores y generará el informe tres veces. ¡Nada bueno!

Para indicar que la tarea debe ejecutarse solo en un servidor, utilice el método `onOneServer` al definir la tarea programada. El primer servidor que obtenga la tarea asegurará un bloqueo atómico sobre el trabajo para evitar que otros servidores ejecuten la misma tarea al mismo tiempo:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('report:generate')
    ->fridays()
    ->at('17:00')
    ->onOneServer();
```

Para aplicar `onOneServer` a todas las tareas programadas, puede llamar al método `alwaysOnOneServer` en el método `boot` de `AppServiceProvider` de su aplicación:

```php
use Illuminate\Support\Facades\Schedule;

public function boot(): void
{
    Schedule::alwaysOnOneServer();
}
```

Las funciones de cierre (closures) programadas sin un [nombre](#naming-unique-jobs) quedan excluidas y seguirán ejecutándose en cada servidor.

Puede utilizar el método `useCache` para personalizar el almacén de caché que utiliza el programador para obtener los bloqueos atómicos necesarios para las tareas de un solo servidor:

```php
Schedule::useCache('database');
```

<a name="naming-unique-jobs"></a>
#### Nombrar trabajos de un solo servidor

A veces puede necesitar programar el mismo trabajo para que se envíe con parámetros diferentes, al tiempo que instruye a Laravel para que ejecute cada permutación del trabajo en un único servidor. Para lograrlo, puede asignar un nombre único a cada definición de horario mediante el método `name`:

```php
Schedule::job(new CheckUptime('https://laravel.com'))
    ->name('check_uptime:laravel.com')
    ->everyFiveMinutes()
    ->onOneServer();

Schedule::job(new CheckUptime('https://vapor.laravel.com'))
    ->name('check_uptime:vapor.laravel.com')
    ->everyFiveMinutes()
    ->onOneServer();
```

De forma similar, las funciones de cierre (closures) programadas deben tener asignado un nombre si se pretende que se ejecuten en un solo servidor:

```php
Schedule::call(fn () => User::resetApiRequestCount())
    ->name('reset-api-request-count')
    ->daily()
    ->onOneServer();
```

<a name="background-tasks"></a>
### Tareas en segundo plano

De forma predeterminada, las múltiples tareas programadas para la misma hora se ejecutarán secuencialmente según el orden en que se definen en su método `schedule`. Si tiene tareas de larga duración, esto puede hacer que las tareas posteriores empiecen mucho más tarde de lo previsto. Si desea ejecutar las tareas en segundo plano para que todas puedan ejecutarse simultáneamente, puede utilizar el método `runInBackground`:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('analytics:report')
    ->daily()
    ->runInBackground();
```

> [!WARNING]
> El método `runInBackground` solo se puede utilizar al programar tareas mediante los métodos `command` y `exec`.

<a name="maintenance-mode"></a>
### Modo de mantenimiento

Las tareas programadas de su aplicación no se ejecutarán cuando la aplicación esté en [modo de mantenimiento](/docs/{{version}}/configuration#maintenance-mode), ya que no queremos que sus tareas interfieran con cualquier mantenimiento sin finalizar que pueda estar realizando en su servidor. Sin embargo, si desea forzar que una tarea se ejecute incluso en modo de mantenimiento, puede llamar al método `evenInMaintenanceMode` al definir la tarea:

```php
Schedule::command('emails:send')->evenInMaintenanceMode();
```

<a name="pausing-scheduled-tasks"></a>
### Pausa de tareas programadas

Puede pausar temporalmente el procesamiento de tareas programadas sin cambiar su código desplegado utilizando el comando de Artisan `schedule:pause`:

```shell
php artisan schedule:pause
```

Mientras el programador está en pausa, no se ejecutará ninguna tarea programada. Puede reanudar el procesamiento de tareas programadas utilizando el comando `schedule:continue`:

```shell
php artisan schedule:continue
```

Si una tarea debe seguir ejecutándose mientras el programador está en pausa, puede marcarla con el método `evenWhenPaused`:

```php
Schedule::command('emails:send')->evenWhenPaused();
```

<a name="schedule-groups"></a>
### Grupos de horarios

Al definir múltiples tareas programadas con configuraciones similares, puede utilizar la función de agrupación de tareas de Laravel para evitar repetir la misma configuración para cada tarea. Agrupar las tareas simplifica su código y garantiza la coherencia entre las tareas relacionadas.

Para crear un grupo de tareas programadas, invoque los métodos de configuración de tareas deseados, seguidos del método `group`. El método `group` acepta una función de cierre (closure) encargada de definir las tareas que comparten la configuración especificada:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::daily()
    ->onOneServer()
    ->timezone('America/New_York')
    ->group(function () {
        Schedule::command('emails:send --force');
        Schedule::command('emails:prune');
    });
```

<a name="running-the-scheduler"></a>
## Ejecución del programador

Ahora que hemos aprendido cómo definir tareas programadas, hablemos de cómo ejecutarlas realmente en nuestro servidor. El comando de Artisan `schedule:run` evaluará todas sus tareas programadas y determinará si deben ejecutarse en función de la hora actual del servidor.

Así pues, al utilizar el programador de Laravel, solo necesitamos agregar una única entrada de configuración de cron a nuestro servidor que ejecute el comando `schedule:run` cada minuto. Si no sabe cómo agregar entradas de cron a su servidor, considere utilizar una plataforma administrada como [Laravel Cloud](https://cloud.laravel.com), que puede gestionar la ejecución de tareas programadas por usted:

```shell
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```

<a name="sub-minute-scheduled-tasks"></a>
### Tareas programadas por debajo de un minuto

En la mayoría de los sistemas operativos, los trabajos de cron están limitados a ejecutarse como máximo una vez por minuto. Sin embargo, el programador de Laravel le permite programar tareas para que se ejecuten en intervalos más frecuentes, incluso con una frecuencia de hasta una vez por segundo:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::call(function () {
    DB::table('recent_users')->delete();
})->everySecond();
```

Cuando las tareas por debajo de un minuto están definidas en su aplicación, el comando `schedule:run` seguirá ejecutándose hasta el final del minuto actual en lugar de salir inmediatamente. Esto permite que el comando invoque todas las tareas requeridas por debajo de un minuto a lo largo del minuto.

Dado que las tareas por debajo de un minuto que tardan más de lo esperado en ejecutarse podrían retrasar la ejecución de tareas posteriores por debajo de un minuto, se recomienda que todas las tareas por debajo de un minuto envíen trabajos en cola o comandos en segundo plano para encargarse del procesamiento real de la tarea:

```php
use App\Jobs\DeleteRecentUsers;

Schedule::job(new DeleteRecentUsers)->everyTenSeconds();

Schedule::command('users:delete')->everyTenSeconds()->runInBackground();
```

<a name="interrupting-sub-minute-tasks"></a>
#### Interrupción de tareas por debajo de un minuto

Como el comando `schedule:run` se ejecuta durante todo el minuto de invocación cuando hay tareas por debajo de un minuto definidas, a veces puede necesitar interrumpir el comando al desplegar su aplicación. De lo contrario, una instancia del comando `schedule:run` que ya se esté ejecutando seguiría utilizando el código previamente desplegado de su aplicación hasta que termine el minuto actual.

Para interrumpir las invocaciones en curso de `schedule:run`, puede agregar el comando `schedule:interrupt` al script de despliegue de su aplicación. Este comando debe invocarse después de que su aplicación haya terminado de desplegarse:

```shell
php artisan schedule:interrupt
```

<a name="running-the-scheduler-locally"></a>
### Ejecución local del programador

Normalmente, no agregaría una entrada de cron del programador a su máquina de desarrollo local. En su lugar, puede utilizar el comando de Artisan `schedule:work`. Este comando se ejecutará en primer plano e invocará el programador cada minuto hasta que termine el comando. Cuando hay tareas por debajo de un minuto definidas, el programador seguirá ejecutándose dentro de cada minuto para procesar esas tareas:

```shell
php artisan schedule:work
```

<a name="task-output"></a>
## Salida de tareas

El programador de Laravel ofrece varios métodos cómodos para trabajar con la salida generada por las tareas programadas. Primero, utilizando el método `sendOutputTo`, puede enviar la salida a un archivo para su inspección posterior:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->daily()
    ->sendOutputTo($filePath);
```

Si desea agregar la salida al final de un archivo dado, puede utilizar el método `appendOutputTo`:

```php
Schedule::command('emails:send')
    ->daily()
    ->appendOutputTo($filePath);
```

Utilizando el método `emailOutputTo`, puede enviar la salida por correo electrónico a una dirección de correo electrónico de su elección. Antes de enviar la salida de una tarea por correo electrónico, debe configurar los [servicios de correo electrónico](/docs/{{version}}/mail) de Laravel:

```php
Schedule::command('report:generate')
    ->daily()
    ->sendOutputTo($filePath)
    ->emailOutputTo('taylor@example.com');
```

Si solo desea enviar la salida por correo electrónico cuando el comando de Artisan o del sistema programado termine con un código de salida distinto de cero, utilice el método `emailOutputOnFailure`:

```php
Schedule::command('report:generate')
    ->daily()
    ->emailOutputOnFailure('taylor@example.com');
```

> [!WARNING]
> Los métodos `emailOutputTo`, `emailOutputOnFailure`, `sendOutputTo` y `appendOutputTo` son exclusivos de los métodos `command` y `exec`.

<a name="task-hooks"></a>
## Funciones de enlace de tareas

Utilizando los métodos `before` y `after`, puede especificar el código que debe ejecutarse antes y después de la ejecución de la tarea programada:

```php
use Illuminate\Support\Facades\Schedule;

Schedule::command('emails:send')
    ->daily()
    ->before(function () {
        // The task is about to execute...
    })
    ->after(function () {
        // The task has executed...
    });
```

Los métodos `onSuccess` y `onFailure` le permiten especificar el código que debe ejecutarse si la tarea programada tiene éxito o falla. Un fallo indica que el comando de Artisan o del sistema programado terminó con un código de salida distinto de cero:

```php
Schedule::command('emails:send')
    ->daily()
    ->onSuccess(function () {
        // The task succeeded...
    })
    ->onFailure(function () {
        // The task failed...
    });
```

Si su comando dispone de salida, puede acceder a ella en sus funciones de enlace `after`, `onSuccess` o `onFailure` indicando el tipo de una instancia de `Illuminate\Support\Stringable` como argumento `$output` de la definición de la función de cierre (closure) de su función de enlace:

```php
use Illuminate\Support\Stringable;

Schedule::command('emails:send')
    ->daily()
    ->onSuccess(function (Stringable $output) {
        // The task succeeded...
    })
    ->onFailure(function (Stringable $output) {
        // The task failed...
    });
```

<a name="pinging-urls"></a>
#### Hacer ping a URL

Utilizando los métodos `pingBefore` y `thenPing`, el programador puede hacer ping automáticamente a una URL dada antes o después de que se ejecute una tarea. Este método es útil para notificar a un servicio externo, como [Envoyer](https://envoyer.io), que su tarea programada está empezando o ha terminado su ejecución:

```php
Schedule::command('emails:send')
    ->daily()
    ->pingBefore($url)
    ->thenPing($url);
```

Los métodos `pingOnSuccess` y `pingOnFailure` se pueden utilizar para hacer ping a una URL dada solo si la tarea tiene éxito o falla. Un fallo indica que el comando de Artisan o del sistema programado terminó con un código de salida distinto de cero:

```php
Schedule::command('emails:send')
    ->daily()
    ->pingOnSuccess($successUrl)
    ->pingOnFailure($failureUrl);
```

Los métodos `pingBeforeIf`,`thenPingIf`,`pingOnSuccessIf` y `pingOnFailureIf` se pueden utilizar para hacer ping a una URL dada solo si una condición dada es `true`:

```php
Schedule::command('emails:send')
    ->daily()
    ->pingBeforeIf($condition, $url)
    ->thenPingIf($condition, $url);

Schedule::command('emails:send')
    ->daily()
    ->pingOnSuccessIf($condition, $successUrl)
    ->pingOnFailureIf($condition, $failureUrl);
```

<a name="events"></a>
## Eventos

Laravel envía una variedad de [eventos](/docs/{{version}}/events) durante el proceso de programación. Puede [definir agentes de escucha (listeners)](/docs/{{version}}/events) para cualquiera de los siguientes eventos:

<div class="overflow-auto">

| Nombre del evento                                                  |
| ----------------------------------------------------------- |
| `Illuminate\Console\Events\ScheduledTaskStarting`           |
| `Illuminate\Console\Events\ScheduledTaskFinished`           |
| `Illuminate\Console\Events\ScheduledBackgroundTaskFinished` |
| `Illuminate\Console\Events\ScheduledTaskSkipped`            |
| `Illuminate\Console\Events\ScheduledTaskFailed`             |

</div>
