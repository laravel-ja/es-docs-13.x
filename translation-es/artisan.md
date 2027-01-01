# Consola Artisan

- [Introducción](#introduction)
    - [Tinker (REPL)](#tinker)
- [Escritura de comandos](#writing-commands)
    - [Generación de comandos](#generating-commands)
    - [Estructura del comando](#command-structure)
    - [Comandos basados en closures](#closure-commands)
    - [Comandos aislables](#isolatable-commands)
- [Definición de la entrada esperada](#defining-input-expectations)
    - [Argumentos](#arguments)
    - [Opciones](#options)
    - [Arreglos de entrada](#input-arrays)
    - [Descripciones de la entrada](#input-descriptions)
    - [Solicitud de entrada faltante](#prompting-for-missing-input)
- [Entrada y salida de comandos](#command-io)
    - [Obtención de la entrada](#retrieving-input)
    - [Solicitud de entrada](#prompting-for-input)
    - [Escritura de la salida](#writing-output)
- [Registro de comandos](#registering-commands)
- [Ejecución programática de comandos](#programmatically-executing-commands)
    - [Llamada a comandos desde otros comandos](#calling-commands-from-other-commands)
- [Manejo de señales](#signal-handling)
- [El comando dev](#the-dev-command)
    - [Personalización de procesos de desarrollo](#customizing-dev-processes)
    - [Filtrado de procesos de desarrollo](#filtering-dev-processes)
- [Personalización de stubs](#stub-customization)
- [Eventos](#events)

<a name="introduction"></a>
## Introducción

Artisan es la interfaz de línea de comandos incluida con Laravel. Artisan se encuentra en la raíz de su aplicación como el script `artisan` y proporciona una serie de comandos útiles que puede utilizar mientras desarrolla su aplicación. Para ver una lista de todos los comandos Artisan disponibles, puede utilizar el comando `list`:

```shell
php artisan list
```

Cada comando también incluye una pantalla de "ayuda" que muestra y describe los argumentos y las opciones disponibles del comando. Para ver una pantalla de ayuda, anteponga `help` al nombre del comando:

```shell
php artisan help migrate
```

<a name="laravel-sail"></a>
#### Laravel Sail

Si utiliza [Laravel Sail](/docs/{{version}}/sail) como su entorno de desarrollo local, recuerde utilizar la línea de comandos `sail` para invocar los comandos Artisan. Sail ejecutará sus comandos Artisan dentro de los contenedores Docker de su aplicación:

```shell
./vendor/bin/sail artisan list
```

<a name="tinker"></a>
### Tinker (REPL)

[Laravel Tinker](https://github.com/laravel/tinker) es un REPL potente para el framework Laravel, impulsado por el paquete [PsySH](https://github.com/bobthecow/psysh).

<a name="installation"></a>
#### Instalación

Todas las aplicaciones de Laravel incluyen Tinker de manera predeterminada. Sin embargo, puede instalar Tinker con Composer si lo ha retirado anteriormente de su aplicación:

```shell
composer require laravel/tinker
```

> [!NOTE]
> ¿Busca recarga en caliente, edición de código en varias líneas y autocompletado al interactuar con su aplicación Laravel? ¡Eche un vistazo a [Tinkerwell](https://tinkerwell.app)!

<a name="usage"></a>
#### Uso

Tinker le permite interactuar con toda su aplicación Laravel en la línea de comandos, incluidos sus modelos Eloquent, trabajos, eventos y más. Para entrar al entorno Tinker, ejecute el comando Artisan `tinker`:

```shell
php artisan tinker
```

Puede publicar el archivo de configuración de Tinker con el comando `vendor:publish`:

```shell
php artisan vendor:publish --provider="Laravel\Tinker\TinkerServiceProvider"
```

> [!WARNING]
> La función auxiliar `dispatch` y el método `dispatch` de la clase `Dispatchable` dependen de la recolección de basura para colocar el trabajo en la cola. Por lo tanto, al utilizar Tinker, debe utilizar `Bus::dispatch` o `Queue::push` para despachar trabajos.

<a name="command-allow-list"></a>
#### Lista de comandos permitidos

Tinker utiliza una lista de "permitidos" para determinar qué comandos Artisan se pueden ejecutar dentro de su shell. De manera predeterminada, puede ejecutar los comandos `clear-compiled`, `down`, `env`, `inspire`, `migrate`, `migrate:install`, `up` y `optimize`. Si desea permitir más comandos, puede agregarlos al arreglo `commands` en su archivo de configuración `tinker.php`:

```php
'commands' => [
    // App\Console\Commands\ExampleCommand::class,
],
```

<a name="classes-that-should-not-be-aliased"></a>
#### Clases que no deben tener alias

Por lo general, Tinker crea alias automáticamente para las clases a medida que interactúa con ellas en Tinker. Sin embargo, es posible que no desee crear nunca alias para algunas clases. Puede lograrlo enumerando las clases en el arreglo `dont_alias` de su archivo de configuración `tinker.php`:

```php
'dont_alias' => [
    App\Models\User::class,
],
```

<a name="writing-commands"></a>
## Escritura de comandos

Además de los comandos proporcionados con Artisan, puede crear sus propios comandos personalizados. Los comandos se almacenan normalmente en el directorio `app/Console/Commands`; sin embargo, puede elegir su propia ubicación de almacenamiento siempre que indique a Laravel que [busque comandos Artisan en otros directorios](#registering-commands).

<a name="generating-commands"></a>
### Generación de comandos

Para crear un nuevo comando, puede utilizar el comando Artisan `make:command`. Este comando creará una nueva clase de comando en el directorio `app/Console/Commands`. No se preocupe si este directorio no existe en su aplicación: se creará la primera vez que ejecute el comando Artisan `make:command`:

```shell
php artisan make:command SendEmails
```

<a name="command-structure"></a>
### Estructura del comando

Después de generar su comando, debe definir la firma y la descripción del comando con los atributos `Signature` y `Description`. El atributo `Signature` también le permite definir [la entrada esperada de su comando](#defining-input-expectations). El método `handle` se llamará cuando se ejecute su comando. Puede colocar la lógica de su comando en este método.

Veamos un ejemplo de comando. Tenga en cuenta que podemos solicitar cualquier dependencia que necesitemos a través del método `handle` del comando. El [contenedor de servicios](/docs/{{version}}/container) de Laravel inyectará automáticamente todas las dependencias que tengan declaración de tipos en la firma de este método:

```php
<?php

namespace App\Console\Commands;

use App\Models\User;
use App\Support\DripEmailer;
use Illuminate\Console\Attributes\Description;
use Illuminate\Console\Attributes\Signature;
use Illuminate\Console\Command;

#[Signature('mail:send {user}')]
#[Description('Send a marketing email to a user')]
class SendEmails extends Command
{
    /**
     * Execute the console command.
     */
    public function handle(DripEmailer $drip): void
    {
        $drip->send(User::find($this->argument('user')));
    }
}
```

> [!NOTE]
> Para una mayor reutilización del código, es una buena práctica mantener sus comandos de consola ligeros y hacer que deleguen en los servicios de la aplicación para realizar sus tareas. En el ejemplo anterior, tenga en cuenta que inyectamos una clase de servicio para realizar el "trabajo pesado" de enviar los correos electrónicos.

<a name="exit-codes"></a>
#### Códigos de salida

Si el método `handle` no devuelve nada y el comando se ejecuta correctamente, el comando terminará con un código de salida `0`, lo que indica éxito. Sin embargo, el método `handle` puede devolver opcionalmente un entero para especificar manualmente el código de salida del comando:

```php
$this->error('Something went wrong.');

return 1;
```

Si desea que el comando "falle" desde cualquier método dentro del comando, puede utilizar el método `fail`. El método `fail` terminará inmediatamente la ejecución del comando y devolverá un código de salida de `1`:

```php
$this->fail('Something went wrong.');
```

<a name="closure-commands"></a>
### Comandos basados en closures

Los comandos basados en closures proporcionan una alternativa a definir los comandos de consola como clases. De la misma manera que los closures de rutas son una alternativa a los controladores, piense en los closures de comandos como una alternativa a las clases de comandos.

Aunque el archivo `routes/console.php` no define rutas HTTP, sí define puntos de entrada (rutas) basados en la consola hacia su aplicación. Dentro de este archivo, puede definir todos sus comandos de consola basados en closures con el método `Artisan::command`. El método `command` acepta dos argumentos: la [firma del comando](#defining-input-expectations) y un closure que recibe los argumentos y las opciones del comando:

```php
Artisan::command('mail:send {user}', function (string $user) {
    $this->info("Sending email to: {$user}!");
});
```

El closure está vinculado a la instancia subyacente del comando, por lo que tiene acceso completo a todos los métodos auxiliares a los que normalmente podría acceder en una clase de comando completa.

<a name="type-hinting-dependencies"></a>
#### Declaración de tipos en dependencias

Además de recibir los argumentos y las opciones de su comando, los closures de comandos también pueden declarar tipos para dependencias adicionales que desee resolver desde el [contenedor de servicios](/docs/{{version}}/container):

```php
use App\Models\User;
use App\Support\DripEmailer;
use Illuminate\Support\Facades\Artisan;

Artisan::command('mail:send {user}', function (DripEmailer $drip, string $user) {
    $drip->send(User::find($user));
});
```

<a name="closure-command-descriptions"></a>
#### Descripciones de comandos closure

Al definir un comando basado en closures, puede utilizar el método `purpose` para agregar una descripción al comando. Esta descripción se mostrará cuando ejecute los comandos `php artisan list` o `php artisan help`:

```php
Artisan::command('mail:send {user}', function (string $user) {
    // ...
})->purpose('Send a marketing email to a user');
```

<a name="isolatable-commands"></a>
### Comandos aislables

> [!WARNING]
> Para utilizar esta funcionalidad, su aplicación debe usar el controlador de caché `memcached`, `redis`, `dynamodb`, `database`, `file` o `array` como controlador de caché predeterminado de su aplicación. Además, todos los servidores deben comunicarse con el mismo servidor central de caché.

Si desea asegurarse de que solo una instancia de un comando pueda ejecutarse a la vez, puede implementar la interfaz `Illuminate\Contracts\Console\Isolatable` en su clase de comando:

```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Contracts\Console\Isolatable;

class SendEmails extends Command implements Isolatable
{
    // ...
}
```

Cuando marca un comando como `Isolatable`, Laravel pone automáticamente la opción `--isolated` a disposición del comando sin necesidad de definirla explícitamente en las opciones del comando. Cuando el comando se invoca con esa opción, Laravel se asegurará de que no se estén ejecutando ya otras instancias de ese comando. Laravel lo logra intentando adquirir un bloqueo atómico con el controlador de caché predeterminado de su aplicación. Si se están ejecutando otras instancias del comando, el comando no se ejecutará; sin embargo, el comando terminará igualmente con un código de estado de salida exitoso:

```shell
php artisan mail:send 1 --isolated
```

Si desea especificar el código de estado de salida que el comando debe devolver si no puede ejecutarse, puede proporcionar el código de estado deseado mediante la opción `isolated`:

```shell
php artisan mail:send 1 --isolated=12
```

<a name="lock-id"></a>
#### ID de bloqueo

De manera predeterminada, Laravel utilizará el nombre del comando para generar la clave de cadena que se utiliza para adquirir el bloqueo atómico en la caché de su aplicación. Sin embargo, puede personalizar esta clave definiendo un método `isolatableId` en su clase de comando Artisan, lo que le permite integrar los argumentos u opciones del comando en la clave:

```php
/**
 * Get the isolatable ID for the command.
 */
public function isolatableId(): string
{
    return $this->argument('user');
}
```

<a name="lock-expiration-time"></a>
#### Tiempo de expiración del bloqueo

De manera predeterminada, los bloqueos de aislamiento expiran después de que termina el comando. O bien, si el comando se interrumpe y no puede terminar, el bloqueo expirará después de una hora. Sin embargo, puede ajustar el tiempo de expiración del bloqueo definiendo un método `isolationLockExpiresAt` en su comando:

```php
use DateTimeInterface;
use DateInterval;

/**
 * Determine when an isolation lock expires for the command.
 */
public function isolationLockExpiresAt(): DateTimeInterface|DateInterval
{
    return now()->plus(minutes: 5);
}
```

<a name="defining-input-expectations"></a>
## Definición de la entrada esperada

Al escribir comandos de consola, es habitual recopilar la entrada del usuario mediante argumentos u opciones. Laravel facilita mucho la definición de la entrada que espera del usuario con la propiedad `signature` en sus comandos. La propiedad `signature` le permite definir el nombre, los argumentos y las opciones del comando en una sola sintaxis expresiva similar a una ruta.

<a name="arguments"></a>
### Argumentos

Todos los argumentos y opciones suministrados por el usuario se encierran entre llaves. En el siguiente ejemplo, el comando define un argumento requerido: `user`:

```php
/**
 * The name and signature of the console command.
 *
 * @var string
 */
protected $signature = 'mail:send {user}';
```

También puede hacer que los argumentos sean opcionales o definir valores predeterminados para los argumentos:

```php
// Optional argument...
'mail:send {user?}'

// Optional argument with default value...
'mail:send {user=foo}'
```

<a name="options"></a>
### Opciones

Las opciones, al igual que los argumentos, son otra forma de entrada del usuario. Las opciones se prefijan con dos guiones (`--`) cuando se proporcionan mediante la línea de comandos. Hay dos tipos de opciones: las que reciben un valor y las que no. Las opciones que no reciben un valor actúan como un "interruptor" booleano. Veamos un ejemplo de este tipo de opción:

```php
/**
 * The name and signature of the console command.
 *
 * @var string
 */
protected $signature = 'mail:send {user} {--queue}';
```

En este ejemplo, el interruptor `--queue` se puede especificar al llamar al comando Artisan. Si se pasa el interruptor `--queue`, el valor de la opción será `true`. En caso contrario, el valor será `false`:

```shell
php artisan mail:send 1 --queue
```

<a name="options-with-values"></a>
#### Opciones con valores

A continuación, veamos una opción que espera un valor. Si el usuario debe especificar un valor para una opción, debe añadir un signo `=` al final del nombre de la opción:

```php
/**
 * El nombre y la firma del comando de consola
 *
 * @var string
 */
protected $signature = 'mail:send {user} {--queue=}';
```

En este ejemplo, el usuario puede pasar un valor para la opción de la siguiente manera. Si la opción no se especifica al invocar el comando, su valor será `null`:

```shell
php artisan mail:send 1 --queue=default
```

Puede asignar valores predeterminados a las opciones especificando el valor predeterminado después del nombre de la opción. Si el usuario no pasa ningún valor para la opción, se utilizará el valor predeterminado:

```php
'mail:send {user} {--queue=default}'
```

<a name="option-shortcuts"></a>
#### Atajos de opciones

Para asignar un atajo al definir una opción, puede especificarlo antes del nombre de la opción y utilizar el carácter `|` como delimitador para separar el atajo del nombre completo de la opción:

```php
'mail:send {user} {--Q|queue=}'
```

Al invocar el comando en su terminal, los atajos de opciones deben prefijarse con un solo guion y no debe incluirse ningún carácter `=` al especificar un valor para la opción:

```shell
php artisan mail:send 1 -Qdefault
```

<a name="input-arrays"></a>
### Arreglos de entrada

Si desea definir argumentos u opciones que esperan múltiples valores de entrada, puede utilizar el carácter `*`. Primero, veamos un ejemplo que especifica un argumento de este tipo:

```php
'mail:send {user*}'
```

Al ejecutar este comando, los argumentos `user` se pueden pasar a la línea de comandos en orden. Por ejemplo, el siguiente comando establecerá el valor de `user` en un arreglo con `1` y `2` como sus valores:

```shell
php artisan mail:send 1 2
```

Este carácter `*` se puede combinar con una definición de argumento opcional para permitir cero o más instancias de un argumento:

```php
'mail:send {user?*}'
```

<a name="option-arrays"></a>
#### Arreglos de opciones

Al definir una opción que espera múltiples valores de entrada, cada valor de opción pasado al comando debe prefijarse con el nombre de la opción:

```php
'mail:send {--id=*}'
```

Un comando de este tipo se puede invocar pasando múltiples argumentos `--id`:

```shell
php artisan mail:send --id=1 --id=2
```

<a name="input-descriptions"></a>
### Descripciones de la entrada

Puede asignar descripciones a los argumentos y opciones de entrada separando el nombre del argumento de la descripción con dos puntos. Si necesita un poco más de espacio para definir su comando, siéntase libre de distribuir la definición en varias líneas:

```php
/**
 * The name and signature of the console command.
 *
 * @var string
 */
protected $signature = 'mail:send
                        {user : The ID of the user}
                        {--queue : Whether the job should be queued}';
```

<a name="prompting-for-missing-input"></a>
### Solicitud de entrada faltante

Si su comando contiene argumentos requeridos, el usuario recibirá un mensaje de error cuando no se proporcionen. Alternativamente, puede configurar su comando para que solicite automáticamente la entrada del usuario cuando falten argumentos requeridos implementando la interfaz `PromptsForMissingInput`:

```php
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Contracts\Console\PromptsForMissingInput;

class SendEmails extends Command implements PromptsForMissingInput
{
    /**
     * The name and signature of the console command.
     *
     * @var string
     */
    protected $signature = 'mail:send {user}';

    // ...
}
```

Si Laravel necesita recopilar un argumento requerido del usuario, le pedirá automáticamente el argumento al usuario formulando la pregunta de manera inteligente utilizando el nombre del argumento o su descripción. Si desea personalizar la pregunta utilizada para recopilar el argumento requerido, puede implementar el método `promptForMissingArgumentsUsing`, devolviendo un arreglo de preguntas indexado por los nombres de los argumentos:

```php
/**
 * Prompt for missing input arguments using the returned questions.
 *
 * @return array<string, string>
 */
protected function promptForMissingArgumentsUsing(): array
{
    return [
        'user' => 'Which user ID should receive the mail?',
    ];
}
```

También puede proporcionar texto de marcador de posición utilizando una tupla que contenga la pregunta y el marcador de posición:

```php
return [
    'user' => ['Which user ID should receive the mail?', 'E.g. 123'],
];
```

Si desea tener el control completo sobre el prompt, puede proporcionar un closure que debe solicitar la entrada al usuario y devolver su respuesta:

```php
use App\Models\User;
use function Laravel\Prompts\search;

// ...

return [
    'user' => fn () => search(
        label: 'Search for a user:',
        placeholder: 'E.g. Taylor Otwell',
        options: fn ($value) => strlen($value) > 0
            ? User::whereLike('name', "%{$value}%")->pluck('name', 'id')->all()
            : []
    ),
];
```

> [!NOTE]
La documentación completa de [Laravel Prompts](/docs/{{version}}/prompts) incluye información adicional sobre los prompts disponibles y su uso.

Si desea solicitar al usuario que seleccione o introduzca [opciones](#options), puede incluir prompts en el método `handle` de su comando. Sin embargo, si solo desea solicitar la entrada al usuario cuando también se le hayan solicitado automáticamente los argumentos faltantes, puede implementar el método `afterPromptingForMissingArguments`:

```php
use Symfony\Component\Console\Input\InputInterface;
use Symfony\Component\Console\Output\OutputInterface;
use function Laravel\Prompts\confirm;

// ...

/**
 * Realizar acciones después de que se soliciten al usuario los argumentos faltantes
 */
protected function afterPromptingForMissingArguments(InputInterface $input, OutputInterface $output): void
{
    $input->setOption('queue', confirm(
        label: 'Would you like to queue the mail?',
        default: $this->option('queue')
    ));
}
```

<a name="command-io"></a>
## Entrada y salida de comandos

<a name="retrieving-input"></a>
### Obtención de la entrada

Mientras se ejecuta su comando, probablemente necesitará acceder a los valores de los argumentos y opciones que acepta su comando. Para hacerlo, puede utilizar los métodos `argument` y `option`. Si un argumento o una opción no existe, se devolverá `null`:

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    $userId = $this->argument('user');
}
```

Si necesita recuperar todos los argumentos como un `array`, llame al método `arguments`:

```php
$arguments = $this->arguments();
```

Las opciones se pueden recuperar con la misma facilidad que los argumentos utilizando el método `option`. Para recuperar todas las opciones como un arreglo, llame al método `options`:

```php
// Retrieve a specific option...
$queueName = $this->option('queue');

// Retrieve all options as an array...
$options = $this->options();
```

Puede utilizar el método `input` para recuperar los argumentos y opciones de un comando como una instancia de `Illuminate\Console\CommandInput`, que proporciona los mismos accesores tipados disponibles en las solicitudes HTTP y otros contenedores de datos:

```php
use App\Enums\ReportType;

/**
 * Execute the console command.
 */
public function handle(): void
{
    $input = $this->input()->date('from');

    // ...
}
```

El método `input` también se puede utilizar para recuperar un único valor de entrada tanto de los argumentos como de las opciones:

```php
$queue = $this->input('queue', 'default');
```

<a name="prompting-for-input"></a>
### Solicitud de entrada

> [!NOTE]
> [Laravel Prompts](/docs/{{version}}/prompts) es un paquete PHP para agregar formularios atractivos y fáciles de usar a sus aplicaciones de línea de comandos, con características similares a las del navegador, como texto de marcador de posición y validación.

Además de mostrar la salida, también puede pedir al usuario que proporcione entrada durante la ejecución de su comando. El método `ask` le mostrará al usuario la pregunta indicada, aceptará su entrada y luego devolverá la entrada del usuario a su comando:

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    $name = $this->ask('What is your name?');

    // ...
}
```

El método `ask` también acepta un segundo argumento opcional que especifica el valor predeterminado que se debe devolver si el usuario no proporciona ninguna entrada:

```php
$name = $this->ask('What is your name?', 'Taylor');
```

El método `secret` es similar a `ask`, pero la entrada del usuario no será visible para él mientras escribe en la consola. Este método es útil al solicitar información confidencial, como contraseñas:

```php
$password = $this->secret('What is the password?');
```

<a name="asking-for-confirmation"></a>
#### Solicitud de confirmación

Si necesita pedir al usuario una confirmación sencilla de "sí o no", puede utilizar el método `confirm`. De manera predeterminada, este método devolverá `false`. Sin embargo, si el usuario introduce `y` o `yes` en respuesta al prompt, el método devolverá `true`.

```php
if ($this->confirm('Do you wish to continue?')) {
    // ...
}
```

Si es necesario, puede especificar que el prompt de confirmación devuelva `true` de manera predeterminada pasando `true` como segundo argumento al método `confirm`:

```php
if ($this->confirm('Do you wish to continue?', true)) {
    // ...
}
```

<a name="auto-completion"></a>
#### Autocompletado

El método `anticipate` se puede utilizar para proporcionar autocompletado para posibles elecciones. El usuario aún puede proporcionar cualquier respuesta, independientemente de las sugerencias de autocompletado:

```php
$name = $this->anticipate('What is your name?', ['Taylor', 'Dayle']);
```

Alternativamente, puede pasar un closure como segundo argumento al método `anticipate`. El closure se llamará cada vez que el usuario escriba un carácter de entrada. El closure debe aceptar un parámetro de cadena que contenga la entrada del usuario hasta ese momento y devolver un arreglo de opciones para el autocompletado:

```php
use App\Models\Address;

$name = $this->anticipate('What is your address?', function (string $input) {
    return Address::whereLike('name', "{$input}%")
        ->limit(5)
        ->pluck('name')
        ->all();
});
```

<a name="multiple-choice-questions"></a>
#### Preguntas de opción múltiple

Si necesita dar al usuario un conjunto predefinido de opciones al hacer una pregunta, puede utilizar el método `choice`. Puede establecer el índice del arreglo del valor predeterminado que se devolverá si no se elige ninguna opción pasando el índice como tercer argumento al método:

```php
$name = $this->choice(
    'What is your name?',
    ['Taylor', 'Dayle'],
    $defaultIndex
);
```

Además, el método `choice` acepta un cuarto y un quinto argumento opcionales para determinar el número máximo de intentos para seleccionar una respuesta válida y si se permiten múltiples selecciones:

```php
$name = $this->choice(
    'What is your name?',
    ['Taylor', 'Dayle'],
    $defaultIndex,
    $maxAttempts = null,
    $allowMultipleSelections = false
);
```

<a name="writing-output"></a>
### Escritura de la salida

Para enviar la salida a la consola, puede utilizar los métodos `line`, `newLine`, `info`, `comment`, `question`, `warn`, `alert` y `error`. Cada uno de estos métodos utilizará los colores ANSI apropiados para su finalidad. Por ejemplo, mostremos información general al usuario. Por lo general, el método `info` se mostrará en la consola como texto de color verde:

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    // ...

    $this->info('The command was successful!');
}
```

Para mostrar un mensaje de error, utilice el método `error`. El texto del mensaje de error se muestra normalmente en rojo:

```php
$this->error('Something went wrong!');
```

Puede utilizar el método `line` para mostrar texto plano, sin color:

```php
$this->line('Display this on the screen');
```

Puede utilizar el método `newLine` para mostrar una línea en blanco:

```php
// Write a single blank line...
$this->newLine();

// Write three blank lines...
$this->newLine(3);
```

<a name="tables"></a>
#### Tablas

El método `table` facilita el formato correcto de múltiples filas y columnas de datos. Todo lo que necesita hacer es proporcionar los nombres de las columnas y los datos de la tabla, y Laravel calculará automáticamente el ancho y la altura apropiados de la tabla por usted:

```php
use App\Models\User;

$this->table(
    ['Name', 'Email'],
    User::all(['name', 'email'])->toArray()
);
```

<a name="progress-bars"></a>
#### Barras de progreso

Para tareas de larga duración, puede ser útil mostrar una barra de progreso que informe a los usuarios qué tan completa está la tarea. Utilizando el método `withProgressBar`, Laravel mostrará una barra de progreso y avanzará su progreso en cada iteración sobre un valor iterable determinado:

```php
use App\Models\User;

$users = $this->withProgressBar(User::all(), function (User $user) {
    $this->performTask($user);
});
```

A veces, es posible que necesite un control más manual sobre cómo se avanza una barra de progreso. Primero, defina el número total de pasos por los que iterará el proceso. Luego, avance la barra de progreso después de procesar cada elemento:

```php
$users = App\Models\User::all();

$bar = $this->output->createProgressBar(count($users));

$bar->start();

foreach ($users as $user) {
    $this->performTask($user);

    $bar->advance();
}

$bar->finish();
```

> [!NOTE]
> Para opciones más avanzadas, consulte la [documentación del componente Symfony Progress Bar](https://symfony.com/doc/current/components/console/helpers/progressbar.html).

<a name="registering-commands"></a>
## Registro de comandos

De manera predeterminada, Laravel registra automáticamente todos los comandos dentro del directorio `app/Console/Commands`. Sin embargo, puede indicar a Laravel que busque comandos Artisan en otros directorios con el método `withCommands` en el archivo `bootstrap/app.php` de su aplicación:

```php
->withCommands([
    __DIR__.'/../app/Domain/Orders/Commands',
])
```

Si es necesario, también puede registrar comandos manualmente proporcionando el nombre de la clase del comando al método `withCommands`:

```php
use App\Domain\Orders\Commands\SendEmails;

->withCommands([
    SendEmails::class,
])
```

Cuando Artisan se inicia, todos los comandos de su aplicación serán resueltos por el [contenedor de servicios](/docs/{{version}}/container) y registrados en Artisan.

<a name="programmatically-executing-commands"></a>
## Ejecución programática de comandos

A veces puede desear ejecutar un comando Artisan fuera de la CLI. Por ejemplo, puede desear ejecutar un comando Artisan desde una ruta o un controlador. Para lograrlo, puede utilizar el método `call` de la fachada `Artisan`. El método `call` acepta el nombre de la firma o el nombre de la clase del comando como primer argumento, y un arreglo de parámetros del comando como segundo argumento. Se devolverá el código de salida:

```php
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Route;

Route::post('/user/{user}/mail', function (string $user) {
    $exitCode = Artisan::call('mail:send', [
        'user' => $user, '--queue' => 'default'
    ]);

    // ...
});
```

De manera alternativa, puede pasar todo el comando Artisan al método `call` como una cadena:

```php
Artisan::call('mail:send 1 --queue=default');
```

<a name="passing-array-values"></a>
#### Paso de valores de arreglo

Si su comando define una opción que acepta un arreglo, puede pasar un arreglo de valores a esa opción:

```php
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Route;

Route::post('/mail', function () {
    $exitCode = Artisan::call('mail:send', [
        '--id' => [5, 13]
    ]);
});
```

<a name="passing-boolean-values"></a>
#### Paso de valores booleanos

Si necesita especificar el valor de una opción que no acepta valores de cadena, como la marca `--force` en el comando `migrate:refresh`, debe pasar `true` o `false` como valor de la opción:

```php
$exitCode = Artisan::call('migrate:refresh', [
    '--force' => true,
]);
```

<a name="queueing-artisan-commands"></a>
#### Puesta en cola de comandos Artisan

Utilizando el método `queue` de la fachada `Artisan`, incluso puede poner comandos Artisan en cola para que los procesen en segundo plano sus [trabajadores de la cola](/docs/{{version}}/queues). Antes de utilizar este método, asegúrese de haber configurado su cola y de estar ejecutando un listener de cola:

```php
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Route;

Route::post('/user/{user}/mail', function (string $user) {
    Artisan::queue('mail:send', [
        'user' => $user, '--queue' => 'default'
    ]);

    // ...
});
```

Utilizando los métodos `onConnection` y `onQueue`, puede especificar la conexión o la cola a la que se debe despachar el comando Artisan:

```php
Artisan::queue('mail:send', [
    'user' => 1, '--queue' => 'default'
])->onConnection('redis')->onQueue('commands');
```

<a name="calling-commands-from-other-commands"></a>
### Llamada a comandos desde otros comandos

A veces puede desear llamar a otros comandos desde un comando Artisan existente. Puede hacerlo utilizando el método `call`. Este método `call` acepta el nombre del comando y un arreglo de argumentos u opciones del comando:

```php
/**
 * Ejecutar el comando de consola
 */
public function handle(): void
{
    $this->call('mail:send', [
        'user' => 1, '--queue' => 'default'
    ]);

    // ...
}
```

Si desea llamar a otro comando de consola y suprimir toda su salida, puede utilizar el método `callSilently`. El método `callSilently` tiene la misma firma que el método `call`:

```php
$this->callSilently('mail:send', [
    'user' => 1, '--queue' => 'default'
]);
```

<a name="signal-handling"></a>
## Manejo de señales

Como quizás ya sabe, los sistemas operativos permiten enviar señales a los procesos en ejecución. Por ejemplo, la señal `SIGTERM` es la forma en que los sistemas operativos solicitan a un programa que finalice de forma ordenada. Si desea escuchar señales en sus comandos de consola Artisan y ejecutar código cuando ocurren, puede utilizar el método `trap`:

```php
/**
 * Execute the console command.
 */
public function handle(): void
{
    $this->trap(SIGTERM, fn () => $this->shouldKeepRunning = false);

    while ($this->shouldKeepRunning) {
        // ...
    }
}
```

Para escuchar múltiples señales a la vez, puede proporcionar un arreglo de señales al método `trap`:

```php
$this->trap([SIGTERM, SIGQUIT], function (int $signal) {
    $this->shouldKeepRunning = false;

    dump($signal); // SIGTERM / SIGQUIT
});
```

<a name="the-dev-command"></a>
## El comando dev

El comando Artisan `dev` inicia todos los procesos necesarios para el desarrollo local en una sola ventana de terminal. De manera predeterminada, ejecuta simultáneamente el servidor de desarrollo PHP, un trabajador de la cola, el seguimiento de registros mediante [Pail](/docs/{{version}}/logging#tailing-log-messages-using-pail) y la compilación de activos de Vite:

```shell
php artisan dev
```

Internamente, el comando `dev` utiliza el paquete npm `@laravel/multiplex` para administrar los procesos, dando a cada proceso su propia pestaña con salida que se puede buscar y desplazar. Cada proceso está etiquetado y codificado por colores para que pueda distinguirlos fácilmente. Si un proceso se cierra inesperadamente, se reiniciará automáticamente y, cuando usted salga, toda la salida se escribirá de nuevo en su terminal para que no se pierda nada.

> [!NOTE]
> El comando `dev` requiere Node 22.13 o una versión posterior. En Windows, recurre al paquete npm `concurrently` y la interfaz con pestañas no está disponible.

Los procesos predeterminados son:

| Nombre | Comando |
| --- | --- |
| `server` | `php artisan serve` |
| `queue` | `php artisan queue:listen --tries=1 --timeout=0` |
| `logs` | `php artisan pail --timeout=0` |
| `vite` | `npm run dev` |

> [!NOTE]
> El proceso `vite` detecta automáticamente su administrador de paquetes de Node (npm, pnpm, Yarn o Bun) y utiliza el comando de ejecución apropiado.

<a name="customizing-dev-processes"></a>
### Personalización de procesos de desarrollo

Puede personalizar los procesos que ejecuta el comando `dev` utilizando la clase `DevCommands`, normalmente dentro del método `boot` del `AppServiceProvider` de su aplicación. El método `register` acepta una cadena de comando y un nombre opcional:

```php
use Illuminate\Foundation\DevCommands;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    DevCommands::register('some-command --flag', 'my-process');
}
```

Al registrar un comando Artisan, puede utilizar el método `artisan`, que antepone automáticamente `php artisan` al comando:

```php
DevCommands::artisan('horizon', 'horizon');
```

De la misma manera, el método `node` añade al principio del comando el comando de ejecución del administrador de paquetes detectado (por ejemplo, `npm run`), y el método `nodeExec` añade al principio del comando el comando exec del administrador de paquetes (por ejemplo, `npx`):

```php
DevCommands::node('storybook', 'storybook');

DevCommands::nodeExec('tailwindcss -i resources/css/app.css -o public/css/app.css --watch', 'tailwind');
```

Si registra un proceso con el mismo nombre que un proceso predeterminado, su proceso reemplazará al predeterminado. Por ejemplo, puede personalizar el proceso del servidor para que utilice un puerto diferente:

```php
DevCommands::artisan('serve --host=localhost --port=9000', 'server');
```

También puede personalizar el color de la etiqueta de un proceso en su terminal. Los métodos de color disponibles son `blue`, `purple`, `pink`, `orange`, `green` y `yellow`. También puede pasar un color hexadecimal personalizado al método `color`:

```php
DevCommands::register('my-command', 'my-process')->green();

DevCommands::register('my-command', 'my-process')->color('#ff6347');
```

Para ver todos los procesos de desarrollo registrados sin iniciarlos, utilice el comando `dev:list`:

```shell
php artisan dev:list
```

<a name="restarting-failed-processes"></a>
#### Reinicio de procesos fallidos

Si un proceso se cierra inesperadamente, Laravel lo reiniciará después de un breve retraso, hasta cinco veces, antes de marcarlo como fallido. Un proceso que termina dentro de un segundo de iniciarse no se reinicia, ya que probablemente nunca se inició correctamente en primer lugar. Reiniciar un proceso manualmente con `r` restablece el contador.

Puede deshabilitar este comportamiento para una sola ejecución utilizando la opción `--no-restart`:

```shell
php artisan dev --no-restart
```

O bien, puede deshabilitarlo para toda su aplicación utilizando el método `disableAutoRestart`:

```php
DevCommands::disableAutoRestart();
```

<a name="filtering-dev-processes"></a>
### Filtrado de procesos de desarrollo

Puede indicar al comando `dev` que ejecute solo procesos específicos cuando se invoca, utilizando el método `only`. De la misma manera, puede excluir procesos específicos utilizando el método `except`:

```php
// Only run the server and vite processes...
DevCommands::only('server', 'vite');

// Run all processes except the queue worker...
DevCommands::except('queue');
```

Puede excluir comandos registrados por paquetes o los comandos predeterminados de Laravel utilizando los métodos `withoutVendorCommands` y `withoutDefaultCommands`:

```php
DevCommands::withoutVendorCommands();

DevCommands::withoutDefaultCommands();
```

<a name="stub-customization"></a>
## Personalización de stubs

Los comandos `make` de la consola Artisan se utilizan para crear una variedad de clases, como controladores, trabajos, migraciones y pruebas. Estas clases se generan utilizando archivos "stub" que se rellenan con valores basados en su entrada. Sin embargo, es posible que desee hacer pequeños cambios en los archivos generados por Artisan. Para lograrlo, puede utilizar el comando `stub:publish` para publicar los stubs más comunes en su aplicación y así poder personalizarlos:

```shell
php artisan stub:publish
```

Los stubs publicados se ubicarán dentro de un directorio `stubs` en la raíz de su aplicación. Cualquier cambio que haga en estos stubs se reflejará cuando genere sus clases correspondientes utilizando los comandos `make` de Artisan.

<a name="events"></a>
## Eventos

Artisan despacha tres eventos al ejecutar comandos: `Illuminate\Console\Events\ArtisanStarting`, `Illuminate\Console\Events\CommandStarting` y `Illuminate\Console\Events\CommandFinished`. El evento `ArtisanStarting` se despacha inmediatamente cuando Artisan comienza a ejecutarse. A continuación, el evento `CommandStarting` se despacha inmediatamente antes de que se ejecute un comando. Finalmente, el evento `CommandFinished` se despacha una vez que un comando termina de ejecutarse.
