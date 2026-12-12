# Laravel Envoy

- [Introducción](#introduction)
- [Instalación](#installation)
- [Escribir tareas](#writing-tasks)
    - [Definir tareas](#defining-tasks)
    - [Varios servidores](#multiple-servers)
    - [Configuración](#setup)
    - [Variables](#variables)
    - [Historias](#stories)
    - [Ganchos](#completion-hooks)
- [Ejecutar tareas](#running-tasks)
    - [Confirmar la ejecución de tareas](#confirming-task-execution)
- [Notificaciones](#notifications)
    - [Slack](#slack)
    - [Discord](#discord)
    - [Telegram](#telegram)
    - [Microsoft Teams](#microsoft-teams)

<a name="introduction"></a>
## Introducción

[Laravel Envoy](https://github.com/laravel/envoy) es una herramienta para ejecutar las tareas comunes que ejecuta en sus servidores remotos. Usando la sintaxis estilo [Blade](/docs/{{version}}/blade), puede configurar fácilmente tareas para la implementación, comandos de Artisan y mucho más. Actualmente, Envoy solo es compatible con los sistemas operativos Mac y Linux. Sin embargo, la compatibilidad con Windows puede lograrse usando [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install-win10).

<a name="installation"></a>
## Instalación

Primero, instale Envoy en su proyecto usando el gestor de paquetes Composer:

```shell
composer require laravel/envoy --dev
```

Una vez instalado Envoy, el binario de Envoy estará disponible en el directorio `vendor/bin` de su aplicación:

```shell
php vendor/bin/envoy
```

<a name="writing-tasks"></a>
## Escribir tareas

<a name="defining-tasks"></a>
### Definir tareas

Las tareas son el bloque básico de construcción de Envoy. Las tareas definen los comandos de shell que deben ejecutarse en sus servidores remotos cuando se invoca la tarea. Por ejemplo, puede definir una tarea que ejecute el comando `php artisan queue:restart` en todos los servidores de trabajadores de cola de su aplicación.

Todas sus tareas de Envoy deben definirse en un archivo `Envoy.blade.php` en la raíz de su aplicación. Este es un ejemplo para empezar:

```blade
@servers(['web' => ['user@192.168.1.1'], 'workers' => ['user@192.168.1.2']])

@task('restart-queues', ['on' => 'workers'])
    cd /home/user/example.com
    php artisan queue:restart
@endtask
```

Como puede ver, se define una matriz de `@servers` en la parte superior del archivo, lo que le permite hacer referencia a estos servidores mediante la opción `on` de sus declaraciones de tareas. La declaración `@servers` siempre debe colocarse en una sola línea. Dentro de sus declaraciones `@task`, debe colocar los comandos de shell que deben ejecutarse en sus servidores cuando se invoca la tarea.

<a name="local-tasks"></a>
#### Tareas locales

Puede forzar que un script se ejecute en su equipo local especificando la dirección IP del servidor como `127.0.0.1`:

```blade
@servers(['localhost' => '127.0.0.1'])
```

<a name="importing-envoy-tasks"></a>
#### Importar tareas de Envoy

Usando la directiva `@import`, puede importar otros archivos de Envoy para que sus historias y tareas se agreguen a las suyas. Después de importar los archivos, puede ejecutar las tareas que contienen como si estuvieran definidas en su propio archivo de Envoy:

```blade
@import('vendor/package/Envoy.blade.php')
```

<a name="multiple-servers"></a>
### Varios servidores

Envoy le permite ejecutar fácilmente una tarea en varios servidores. Primero, agregue servidores adicionales a su declaración `@servers`. A cada servidor se le debe asignar un nombre único. Una vez definidos los servidores adicionales, puede enumerar cada uno de los servidores en la matriz `on` de la tarea:

```blade
@servers(['web-1' => '192.168.1.1', 'web-2' => '192.168.1.2'])

@task('deploy', ['on' => ['web-1', 'web-2']])
    cd /home/user/example.com
    git pull origin {{ $branch }}
    php artisan migrate --force
@endtask
```

<a name="parallel-execution"></a>
#### Ejecución en paralelo

De forma predeterminada, las tareas se ejecutarán en cada servidor de forma secuencial. En otras palabras, una tarea terminará de ejecutarse en el primer servidor antes de continuar con el segundo servidor. Si desea ejecutar una tarea en varios servidores en paralelo, agregue la opción `parallel` a su declaración de tarea:

```blade
@servers(['web-1' => '192.168.1.1', 'web-2' => '192.168.1.2'])

@task('deploy', ['on' => ['web-1', 'web-2'], 'parallel' => true])
    cd /home/user/example.com
    git pull origin {{ $branch }}
    php artisan migrate --force
@endtask
```

<a name="setup"></a>
### Configuración

A veces, puede necesitar ejecutar código PHP arbitrario antes de ejecutar sus tareas de Envoy. Puede usar la directiva `@setup` para definir un bloque de código PHP que debe ejecutarse antes de sus tareas:

```blade
@setup
    $now = new DateTime;
@endsetup
```

Si necesita requerir otros archivos PHP antes de que se ejecute su tarea, puede usar la directiva `@include` en la parte superior de su archivo `Envoy.blade.php`:

```blade
@include('vendor/autoload.php')

@task('restart-queues')
    # ...
@endtask
```

<a name="variables"></a>
### Variables

Si es necesario, puede pasar argumentos a las tareas de Envoy especificándolos en la línea de comandos al invocar Envoy:

```shell
php vendor/bin/envoy run deploy --branch=master
```

Puede acceder a las opciones dentro de sus tareas usando la sintaxis "echo" de Blade. También puede definir sentencias `if` de Blade y bucles dentro de sus tareas. Por ejemplo, verifiquemos la presencia de la variable `$branch` antes de ejecutar el comando `git pull`:

```blade
@servers(['web' => ['user@192.168.1.1']])

@task('deploy', ['on' => 'web'])
    cd /home/user/example.com

    @if ($branch)
        git pull origin {{ $branch }}
    @endif

    php artisan migrate --force
@endtask
```

<a name="stories"></a>
### Historias

Las historias agrupan un conjunto de tareas bajo un único nombre conveniente. Por ejemplo, una historia `deploy` puede ejecutar las tareas `update-code` e `install-dependencies` enumerando los nombres de las tareas dentro de su definición:

```blade
@servers(['web' => ['user@192.168.1.1']])

@story('deploy')
    update-code
    install-dependencies
@endstory

@task('update-code')
    cd /home/user/example.com
    git pull origin master
@endtask

@task('install-dependencies')
    cd /home/user/example.com
    composer install
@endtask
```

Una vez escrita la historia, puede invocarla del mismo modo que invocaría una tarea:

```shell
php vendor/bin/envoy run deploy
```

<a name="completion-hooks"></a>
### Ganchos

Cuando se ejecutan tareas e historias, se ejecuta una serie de ganchos. Los tipos de gancho que admite Envoy son `@before`, `@after`, `@error`, `@success` y `@finished`. Todo el código de estos ganchos se interpreta como PHP y se ejecuta localmente, no en los servidores remotos con los que interactúan sus tareas.

Puede definir tantos de cada uno de estos ganchos como desee. Se ejecutarán en el orden en que aparecen en su script de Envoy.

<a name="hook-before"></a>
#### `@before`

Antes de cada ejecución de tarea, se ejecutarán todos los ganchos `@before` registrados en su script de Envoy. Los ganchos `@before` reciben el nombre de la tarea que se ejecutará:

```blade
@before
    if ($task === 'deploy') {
        // ...
    }
@endbefore
```

<a name="completion-after"></a>
#### `@after`

Después de cada ejecución de tarea, se ejecutarán todos los ganchos `@after` registrados en su script de Envoy. Los ganchos `@after` reciben el nombre de la tarea que se ejecutó:

```blade
@after
    if ($task === 'deploy') {
        // ...
    }
@endafter
```

<a name="completion-error"></a>
#### `@error`

Después de cada fallo de tarea (sale con un código de estado mayor que `0`), se ejecutarán todos los ganchos `@error` registrados en su script de Envoy. Los ganchos `@error` reciben el nombre de la tarea que se ejecutó:

```blade
@error
    if ($task === 'deploy') {
        // ...
    }
@enderror
```

<a name="completion-success"></a>
#### `@success`

Si todas las tareas se han ejecutado sin errores, se ejecutarán todos los ganchos `@success` registrados en su script de Envoy:

```blade
@success
    // ...
@endsuccess
```

<a name="completion-finished"></a>
#### `@finished`

Después de ejecutar todas las tareas (sin importar el estado de salida), se ejecutarán todos los ganchos `@finished`. Los ganchos `@finished` reciben el código de estado de la tarea completada, que puede ser `null` o un `integer` mayor o igual que `0`:

```blade
@finished
    if ($exitCode > 0) {
        // There were errors in one of the tasks...
    }
@endfinished
```

<a name="running-tasks"></a>
## Ejecutar tareas

Para ejecutar una tarea o historia definida en el archivo `Envoy.blade.php` de su aplicación, ejecute el comando `run` de Envoy, pasando el nombre de la tarea o historia que desea ejecutar. Envoy ejecutará la tarea y mostrará la salida de sus servidores remotos mientras se ejecuta la tarea:

```shell
php vendor/bin/envoy run deploy
```

<a name="confirming-task-execution"></a>
### Confirmar la ejecución de tareas

Si desea que se le solicite confirmación antes de ejecutar una tarea determinada en sus servidores, debe agregar la directiva `confirm` a su declaración de tarea. Esta opción es especialmente útil para operaciones destructivas:

```blade
@task('deploy', ['on' => 'web', 'confirm' => true])
    cd /home/user/example.com
    git pull origin {{ $branch }}
    php artisan migrate
@endtask
```

<a name="notifications"></a>
## Notificaciones

<a name="slack"></a>
### Slack

Envoy admite el envío de notificaciones a [Slack](https://slack.com) después de ejecutar cada tarea. La directiva `@slack` acepta una URL de gancho de Slack y un nombre de canal / usuario. Puede obtener su URL de webhook creando una integración "Incoming WebHooks" en su panel de control de Slack.

Debe pasar la URL completa del webhook como primer argumento dado a la directiva `@slack`. El segundo argumento dado a la directiva `@slack` debe ser un nombre de canal (`#channel`) o un nombre de usuario (`@user`):

```blade
@finished
    @slack('webhook-url', '#bots')
@endfinished
```

De forma predeterminada, las notificaciones de Envoy enviarán un mensaje al canal de notificaciones describiendo la tarea que se ejecutó. Sin embargo, puede sobrescribir este mensaje con su propio mensaje personalizado pasando un tercer argumento a la directiva `@slack`:

```blade
@finished
    @slack('webhook-url', '#bots', 'Hello, Slack.')
@endfinished
```

<a name="discord"></a>
### Discord

Envoy también admite el envío de notificaciones a [Discord](https://discord.com) después de ejecutar cada tarea. La directiva `@discord` acepta una URL de gancho de Discord y un mensaje. Puede obtener su URL de webhook creando un "Webhook" en la configuración de su servidor y eligiendo el canal en el que debe publicar el webhook. Debe pasar la URL completa del Webhook a la directiva `@discord`:

```blade
@finished
    @discord('discord-webhook-url')
@endfinished
```

<a name="telegram"></a>
### Telegram

Envoy también admite el envío de notificaciones a [Telegram](https://telegram.org) después de ejecutar cada tarea. La directiva `@telegram` acepta un ID de Bot de Telegram y un ID de Chat. Puede obtener su ID de Bot creando un nuevo bot con [BotFather](https://t.me/botfather). Puede obtener un ID de Chat válido usando [@username_to_id_bot](https://t.me/username_to_id_bot). Debe pasar el ID de Bot completo y el ID de Chat a la directiva `@telegram`:

```blade
@finished
    @telegram('bot-id','chat-id')
@endfinished
```

<a name="microsoft-teams"></a>
### Microsoft Teams

Envoy también admite el envío de notificaciones a [Microsoft Teams](https://www.microsoft.com/en-us/microsoft-teams) después de ejecutar cada tarea. La directiva `@microsoftTeams` acepta un Webhook de Teams (obligatorio), un mensaje, un color de tema (success, info, warning, error), y una matriz de opciones. Puede obtener su Webhook de Teams creando un nuevo [webhook entrante](https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/add-incoming-webhook). La API de Teams tiene muchos otros atributos para personalizar su cuadro de mensaje, como el título, el resumen y las secciones. Puede encontrar más información en la [documentación de Microsoft Teams](https://docs.microsoft.com/en-us/microsoftteams/platform/webhooks-and-connectors/how-to/connectors-using?tabs=cURL#example-of-connector-message). Debe pasar la URL completa del Webhook a la directiva `@microsoftTeams`:

```blade
@finished
    @microsoftTeams('webhook-url')
@endfinished
```
