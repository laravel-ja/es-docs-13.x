# Hashing

- [Introducción](#introduction)
- [Configuración](#configuration)
- [Uso básico](#basic-usage)
    - [Hashing de contraseñas](#hashing-passwords)
    - [Verificación de que una contraseña coincide con un hash](#verifying-that-a-password-matches-a-hash)
    - [Determinar si es necesario volver a aplicar el hash a una contraseña](#determining-if-a-password-needs-to-be-rehashed)
- [Verificación del algoritmo de hash](#hash-algorithm-verification)

<a name="introduction"></a>
## Introducción

La fachada `Hash` de Laravel ofrece un hashing seguro con Bcrypt y Argon2 para almacenar las contraseñas de los usuarios. Si utilizas uno de los [kits iniciales de aplicaciones de Laravel](/docs/{{version}}/starter-kits), Bcrypt se usará de forma predeterminada para el registro y la autenticación.

Bcrypt es una buena opción para generar hashes de contraseñas porque su "factor de trabajo" es ajustable: a medida que aumenta la potencia del hardware, también puede aumentarse el tiempo necesario para generar un hash. Para las contraseñas, cuanto más lento sea el proceso, mejor. Cuanto más tarde un algoritmo en calcular el hash de una contraseña, más tardarán los usuarios malintencionados en generar "tablas arcoíris" (rainbow tables) con todos los posibles valores hash de cadenas que podrían usarse en ataques de fuerza bruta contra las aplicaciones.

<a name="configuration"></a>
## Configuración

De forma predeterminada, Laravel utiliza el controlador de hashing `bcrypt` al aplicar hashing a los datos. Sin embargo, se admiten varios otros controladores de hashing, incluidos [argon](https://en.wikipedia.org/wiki/Argon2) y [argon2id](https://en.wikipedia.org/wiki/Argon2).

Puedes especificar el controlador de hashing de tu aplicación mediante la variable de entorno `HASH_DRIVER`. Sin embargo, si quieres personalizar todas las opciones del controlador de hashing de Laravel, debes publicar el archivo de configuración `hashing` completo mediante el comando Artisan `config:publish`:

```shell
php artisan config:publish hashing
```

<a name="basic-usage"></a>
## Uso básico

<a name="hashing-passwords"></a>
### Hashing de contraseñas

Puedes generar el hash de una contraseña llamando al método `make` de la fachada `Hash`:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Hash;

class PasswordController extends Controller
{
    /**
     * Update the password for the user.
     */
    public function update(Request $request): RedirectResponse
    {
        // Validar la longitud de la nueva contraseña

        $request->user()->fill([
            'password' => Hash::make($request->newPassword)
        ])->save();

        return redirect('/profile');
    }
}
```

<a name="adjusting-the-bcrypt-work-factor"></a>
#### Ajuste del factor de trabajo de Bcrypt

Si utilizas el algoritmo Bcrypt, el método `make` te permite gestionar el factor de trabajo del algoritmo mediante la opción `rounds`; sin embargo, el factor de trabajo predeterminado que gestiona Laravel es aceptable para la mayoría de las aplicaciones:

```php
$hashed = Hash::make('password', [
    'rounds' => 12,
]);
```

<a name="adjusting-the-argon2-work-factor"></a>
#### Ajuste del factor de trabajo de Argon2

Si utilizas el algoritmo Argon2, el método `make` te permite gestionar el factor de trabajo del algoritmo mediante las opciones `memory`, `time` y `threads`; sin embargo, los valores predeterminados que gestiona Laravel son aceptables para la mayoría de las aplicaciones:

```php
$hashed = Hash::make('password', [
    'memory' => 1024,
    'time' => 2,
    'threads' => 2,
]);
```

> [!NOTE]
> Para obtener más información sobre estas opciones, consulta la [documentación oficial de PHP sobre cómo generar hashes con Argon](https://secure.php.net/manual/en/function.password-hash.php).

<a name="verifying-that-a-password-matches-a-hash"></a>
### Verificación de que una contraseña coincide con un hash

El método `check` que proporciona la fachada `Hash` te permite verificar que una cadena de texto plano determinada corresponde a un hash determinado:

```php
if (Hash::check('plain-text', $hashedPassword)) {
    // The passwords match...
}
```

<a name="determining-if-a-password-needs-to-be-rehashed"></a>
### Determinar si una contraseña necesita volver a aplicarse el hash

El método `needsRehash` que proporciona la fachada `Hash` te permite determinar si el factor de trabajo utilizado por el algoritmo de hash ha cambiado desde que se aplicó el hash a la contraseña. Algunas aplicaciones eligen realizar esta comprobación durante el proceso de autenticación de la aplicación:

```php
if (Hash::needsRehash($hashed)) {
    $hashed = Hash::make('plain-text');
}
```

<a name="hash-algorithm-verification"></a>
## Verificación del algoritmo de hash

Para evitar la manipulación del algoritmo de hash, el método `Hash::check` de Laravel comprobará primero que el hash indicado se haya generado con el algoritmo de hash seleccionado por la aplicación. Si los algoritmos no coinciden, se lanzará una excepción `RuntimeException`.

Este es el comportamiento esperado en la mayoría de las aplicaciones, ya que no se espera que cambie el algoritmo de hash y el uso de uno diferente puede indicar un ataque malicioso. Sin embargo, si necesitas admitir varios algoritmos de hash en tu aplicación, por ejemplo, al migrar de uno a otro, puedes desactivar la verificación del algoritmo de hash estableciendo la variable de entorno `HASH_VERIFY` en `false`:

```ini
HASH_VERIFY=false
```
