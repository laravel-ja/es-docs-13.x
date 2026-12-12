# Limitación de tasa

- [Introducción](#introduction)
    - [Configuración de la caché](#cache-configuration)
- [Uso básico](#basic-usage)
    - [Incremento manual de intentos](#manually-incrementing-attempts)
    - [Restablecimiento de intentos](#clearing-attempts)

<a name="introduction"></a>
## Introducción

Laravel incluye una abstracción sencilla de usar para la limitación de tasa que, en conjunto con la [caché](cache) de su aplicación, proporciona una forma fácil de limitar cualquier acción durante un período de tiempo especificado.

> [!NOTE]
> Si le interesa la limitación de tasa de las solicitudes HTTP entrantes, consulte la [documentación del middleware limitador de tasa](/docs/{{version}}/routing#rate-limiting).

<a name="cache-configuration"></a>
### Configuración de la caché

Por lo general, el limitador de tasa utiliza la caché predeterminada de su aplicación, tal como se define mediante la clave `default` dentro del archivo de configuración `cache` de su aplicación. Sin embargo, puede especificar qué controlador de caché debe usar el limitador de tasa definiendo una clave `limiter` dentro del archivo de configuración `cache` de su aplicación:

```php
'default' => env('CACHE_STORE', 'database'),

'limiter' => 'redis', // [tl! add]
```

<a name="basic-usage"></a>
## Uso básico

La fachada `Illuminate\Support\Facades\RateLimiter` puede usarse para interactuar con el limitador de tasa. El método más sencillo que ofrece el limitador de tasa es el método `attempt`, que limita la tasa de una función de devolución de llamada dada durante un determinado número de segundos.

El método `attempt` devuelve `false` cuando a la función de devolución de llamada no le quedan intentos disponibles; de lo contrario, el método `attempt` devolverá el resultado de la función de devolución de llamada o `true`. El primer argumento que acepta el método `attempt` es una "clave" del limitador de tasa, que puede ser cualquier cadena de su elección que represente la acción cuya tasa se está limitando:

```php
use Illuminate\Support\Facades\RateLimiter;

$executed = RateLimiter::attempt(
    'send-message:'.$user->id,
    $perMinute = 5,
    function() {
        // Send message...
    }
);

if (! $executed) {
    return 'Too many messages sent!';
}
```

Si es necesario, puede proporcionar un cuarto argumento al método `attempt`, que es el «tiempo de decaimiento», o el número de segundos hasta que los intentos disponibles se restablezcan. Por ejemplo, podemos modificar el ejemplo anterior para permitir cinco intentos cada dos minutos:

```php
$executed = RateLimiter::attempt(
    'send-message:'.$user->id,
    $perTwoMinutes = 5,
    function() {
        // Send message...
    },
    $decayRate = 120,
);
```

<a name="manually-incrementing-attempts"></a>
### Incremento manual de intentos

Si desea interactuar manualmente con el limitador de tasa, hay disponibles diversos métodos adicionales. Por ejemplo, puede invocar el método `tooManyAttempts` para determinar si una clave dada del limitador de tasa ha superado su número máximo permitido de intentos por minuto:

```php
use Illuminate\Support\Facades\RateLimiter;

if (RateLimiter::tooManyAttempts('send-message:'.$user->id, $perMinute = 5)) {
    return 'Too many attempts!';
}

RateLimiter::increment('send-message:'.$user->id);

// Send message...
```

Cuando se limita la tasa de un punto de conexión que puede recibir muchas solicitudes simultáneas, quizás desee comprobar el valor devuelto por el método `increment` en lugar de usar `tooManyAttempts` e `increment` como operaciones separadas. Cuando se utilizan los almacenes de caché `redis`, `memcached` o `database`, este valor se incrementa de forma atómica, lo que garantiza que cada solicitud concurrente reciba un recuento único:

```php
use Illuminate\Support\Facades\RateLimiter;

$perMinute = 5;

if (RateLimiter::increment('send-message:'.$user->id) > $perMinute) {
    return 'Too many attempts!';
}

// Send message...
```

Alternativamente, puede usar el método `remaining` para recuperar el número de intentos restantes para una clave dada. Si a una clave dada le quedan reintentos, puede invocar el método `increment` para incrementar el número total de intentos:

```php
use Illuminate\Support\Facades\RateLimiter;

if (RateLimiter::remaining('send-message:'.$user->id, $perMinute = 5)) {
    RateLimiter::increment('send-message:'.$user->id);

    // Send message...
}
```

Si desea incrementar el valor de una clave dada del limitador de tasa en más de uno, puede proporcionar la cantidad deseada al método `increment`:

```php
RateLimiter::increment('send-message:'.$user->id, amount: 5);
```

<a name="determining-limiter-availability"></a>
#### Determinación de la disponibilidad del limitador

Cuando a una clave no le quedan más intentos, el método `availableIn` devuelve el número de segundos restantes hasta que haya más intentos disponibles:

```php
use Illuminate\Support\Facades\RateLimiter;

if (RateLimiter::tooManyAttempts('send-message:'.$user->id, $perMinute = 5)) {
    $seconds = RateLimiter::availableIn('send-message:'.$user->id);

    return 'You may try again in '.$seconds.' seconds.';
}

RateLimiter::increment('send-message:'.$user->id);

// Send message...
```

<a name="clearing-attempts"></a>
### Restablecimiento de intentos

Puede restablecer el número de intentos de una clave dada del limitador de tasa usando el método `clear`. Por ejemplo, puede restablecer el número de intentos cuando el destinatario lee un mensaje dado:

```php
use App\Models\Message;
use Illuminate\Support\Facades\RateLimiter;

/**
 * Mark the message as read.
 */
public function read(Message $message): Message
{
    $message->markAsRead();

    RateLimiter::clear('send-message:'.$message->user_id);

    return $message;
}
```
