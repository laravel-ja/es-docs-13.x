# Pruebas de consola

- [Introducción](#introduction)
- [Expectativas de éxito / fracaso](#success-failure-expectations)
- [Expectativas de entrada / salida](#input-output-expectations)
- [Eventos de consola](#console-events)

<a name="introduction"></a>
## Introducción

Además de simplificar las pruebas HTTP, Laravel proporciona una API sencilla para probar los [comandos de consola personalizados](/docs/{{version}}/artisan) de tu aplicación.

<a name="success-failure-expectations"></a>
## Expectativas de éxito / fracaso

Para empezar, exploremos cómo hacer aserciones sobre el código de salida de un comando Artisan. Para lograrlo, usaremos el método `artisan` para invocar un comando Artisan desde nuestra prueba. Luego, usaremos el método `assertExitCode` para afirmar que el comando finalizó con un código de salida determinado:

```php tab=Pest
test('console command', function () {
    $this->artisan('inspire')->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Test a console command.
 */
public function test_console_command(): void
{
    $this->artisan('inspire')->assertExitCode(0);
}
```

Puedes usar el método `assertNotExitCode` para afirmar que el comando no finalizó con un código de salida determinado:

```php
$this->artisan('inspire')->assertNotExitCode(1);
```

Por supuesto, todos los comandos de terminal suelen finalizar con un código de estado `0` cuando tienen éxito y con un código de salida distinto de cero cuando no tienen éxito. Por lo tanto, por comodidad, puedes utilizar las aserciones `assertSuccessful` y `assertFailed` para afirmar que un comando dado finalizó con un código de salida exitoso o no:

```php
$this->artisan('inspire')->assertSuccessful();

$this->artisan('inspire')->assertFailed();
```

<a name="input-output-expectations"></a>
## Expectativas de entrada / salida

Laravel te permite "simular" fácilmente la entrada del usuario para tus comandos de consola usando el método `expectsQuestion`. Además, puedes especificar el código de salida y el texto que esperas que genere el comando de consola usando los métodos `assertExitCode` y `expectsOutput`. Por ejemplo, considera el siguiente comando de consola:

```php
Artisan::command('question', function () {
    $name = $this->ask('What is your name?');

    $language = $this->choice('Which language do you prefer?', [
        'PHP',
        'Ruby',
        'Python',
    ]);

    $this->line('Your name is '.$name.' and you prefer '.$language.'.');
});
```

Puedes probar este comando con la siguiente prueba:

```php tab=Pest
test('console command', function () {
    $this->artisan('question')
        ->expectsQuestion('What is your name?', 'Taylor Otwell')
        ->expectsQuestion('Which language do you prefer?', 'PHP')
        ->expectsOutput('Your name is Taylor Otwell and you prefer PHP.')
        ->doesntExpectOutput('Your name is Taylor Otwell and you prefer Ruby.')
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Test a console command.
 */
public function test_console_command(): void
{
    $this->artisan('question')
        ->expectsQuestion('What is your name?', 'Taylor Otwell')
        ->expectsQuestion('Which language do you prefer?', 'PHP')
        ->expectsOutput('Your name is Taylor Otwell and you prefer PHP.')
        ->doesntExpectOutput('Your name is Taylor Otwell and you prefer Ruby.')
        ->assertExitCode(0);
}
```

Si estás utilizando las funciones `search` o `multisearch` proporcionadas por [Laravel Prompts](/docs/{{version}}/prompts), puedes usar la aserción `expectsSearch` para simular la entrada, los resultados de búsqueda y la selección del usuario:

```php tab=Pest
test('console command', function () {
    $this->artisan('example')
        ->expectsSearch('What is your name?', search: 'Tay', answers: [
            'Taylor Otwell',
            'Taylor Swift',
            'Darian Taylor'
        ], answer: 'Taylor Otwell')
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Test a console command.
 */
public function test_console_command(): void
{
    $this->artisan('example')
        ->expectsSearch('What is your name?', search: 'Tay', answers: [
            'Taylor Otwell',
            'Taylor Swift',
            'Darian Taylor'
        ], answer: 'Taylor Otwell')
        ->assertExitCode(0);
}
```

También puedes afirmar que un comando de consola no genera ninguna salida usando el método `doesntExpectOutput`:

```php tab=Pest
test('console command', function () {
    $this->artisan('example')
        ->doesntExpectOutput()
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Test a console command.
 */
public function test_console_command(): void
{
    $this->artisan('example')
        ->doesntExpectOutput()
        ->assertExitCode(0);
}
```

Los métodos `expectsOutputToContain` y `doesntExpectOutputToContain` se pueden usar para hacer aserciones sobre una parte de la salida:

```php tab=Pest
test('console command', function () {
    $this->artisan('example')
        ->expectsOutputToContain('Taylor')
        ->assertExitCode(0);
});
```

```php tab=PHPUnit
/**
 * Test a console command.
 */
public function test_console_command(): void
{
    $this->artisan('example')
        ->expectsOutputToContain('Taylor')
        ->assertExitCode(0);
}
```

<a name="confirmation-expectations"></a>
#### Expectativas de confirmación

Al escribir un comando que espera una confirmación en forma de una respuesta de "sí" o "no", puedes utilizar el método `expectsConfirmation`:

```php
$this->artisan('module:import')
    ->expectsConfirmation('Do you really wish to run this command?', 'no')
    ->assertExitCode(1);
```

<a name="table-expectations"></a>
#### Expectativas de tabla

Si tu comando muestra una tabla de información usando el método `table` de Artisan, puede resultar engorroso escribir expectativas de salida para toda la tabla. En su lugar, puedes usar el método `expectsTable`. Este método acepta los encabezados de la tabla como su primer argumento y los datos de la tabla como su segundo argumento:

```php
$this->artisan('users:all')
    ->expectsTable([
        'ID',
        'Email',
    ], [
        [1, 'taylor@example.com'],
        [2, 'abigail@example.com'],
    ]);
```

<a name="console-events"></a>
## Eventos de consola

De forma predeterminada, los eventos `Illuminate\Console\Events\CommandStarting` y `Illuminate\Console\Events\CommandFinished` no se envían mientras se ejecutan las pruebas de tu aplicación. Sin embargo, puedes habilitar estos eventos para una clase de prueba dada agregando el trait `Illuminate\Foundation\Testing\WithConsoleEvents` a la clase:

```php tab=Pest
<?php

use Illuminate\Foundation\Testing\WithConsoleEvents;

pest()->use(WithConsoleEvents::class);

// ...
```

```php tab=PHPUnit
<?php

namespace Tests\Feature;

use Illuminate\Foundation\Testing\WithConsoleEvents;
use Tests\TestCase;

class ConsoleEventTest extends TestCase
{
    use WithConsoleEvents;

    // ...
}
```
