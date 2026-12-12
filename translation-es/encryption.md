# Cifrado

- [Introducción](#introduction)
- [Configuración](#configuration)
    - [Rotación sin interrupción de las claves de cifrado](#gracefully-rotating-encryption-keys)
- [Uso del encriptador](#using-the-encrypter)

<a name="introduction"></a>
## Introducción

Los servicios de cifrado de Laravel proporcionan una interfaz sencilla y práctica para cifrar y descifrar texto mediante OpenSSL utilizando el cifrado AES-256 y AES-128. Todos los valores cifrados de Laravel se firman mediante un código de autenticación de mensaje (MAC) para que su valor subyacente no pueda modificarse ni manipularse una vez cifrados.

<a name="configuration"></a>
## Configuración

Antes de utilizar el encriptador de Laravel, debe establecer la opción de configuración `key` en su archivo de configuración `config/app.php`. Este valor de configuración está controlado por la variable de entorno `APP_KEY`. Debe utilizar el comando `php artisan key:generate` para generar el valor de esta variable, ya que el comando `key:generate` utilizará el generador seguro de bytes aleatorios de PHP para crear una clave criptográficamente segura para su aplicación. Por lo general, el valor de la variable de entorno `APP_KEY` se generará automáticamente durante la [instalación de Laravel](/docs/{{version}}/installation).

<a name="gracefully-rotating-encryption-keys"></a>
### Rotación sin interrupción de las claves de cifrado

Si cambia la clave de cifrado de su aplicación, se cerrará la sesión de todos los usuarios autenticados en su aplicación. Esto se debe a que todas las cookies, incluidas las cookies de sesión, son cifradas por Laravel. Además, ya no será posible descifrar ningún dato que se haya cifrado con su clave de cifrado anterior.

Para mitigar este problema, Laravel le permite incluir sus claves de cifrado anteriores en la variable de entorno `APP_PREVIOUS_KEYS` de su aplicación. Esta variable puede contener una lista de todas sus claves de cifrado anteriores delimitada por comas:

```ini
APP_KEY="base64:J63qRTDLub5NuZvP+kb8YIorGS6qFYHKVo6u7179stY="
APP_PREVIOUS_KEYS="base64:2nLsGFGzyoae2ax3EF2Lyq/hH6QghBGLIq5uL+Gp8/w="
```

Cuando establezca esta variable de entorno, Laravel siempre utilizará la clave de cifrado «actual» al cifrar valores. Sin embargo, al descifrar valores, Laravel primero intentará utilizar la clave actual y, si el descifrado falla con la clave actual, Laravel intentará utilizar todas las claves anteriores hasta que una de ellas pueda descifrar el valor.

Este enfoque de descifrado sin interrupciones permite a los usuarios seguir utilizando su aplicación sin interrupciones incluso si se rota su clave de cifrado.

<a name="using-the-encrypter"></a>
## Uso del encriptador

<a name="encrypting-a-value"></a>
#### Cifrado de un valor

Puede cifrar un valor utilizando el método `encryptString` proporcionado por la fachada `Crypt`. Todos los valores cifrados se cifran mediante OpenSSL y el cifrado AES-256-CBC. Además, todos los valores cifrados se firman con un código de autenticación de mensaje (MAC). El código de autenticación de mensaje integrado impedirá el descifrado de cualquier valor que haya sido manipulado por usuarios malintencionados:

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\RedirectResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Crypt;

class DigitalOceanTokenController extends Controller
{
    /**
     * Store a DigitalOcean API token for the user.
     */
    public function store(Request $request): RedirectResponse
    {
        $request->user()->fill([
            'token' => Crypt::encryptString($request->token),
        ])->save();

        return redirect('/secrets');
    }
}
```

<a name="decrypting-a-value"></a>
#### Descifrado de un valor

Puede descifrar valores utilizando el método `decryptString` proporcionado por la fachada `Crypt`. Si el valor no puede descifrarse correctamente, por ejemplo, cuando el código de autenticación de mensaje no es válido, se lanzará una excepción `Illuminate\Contracts\Encryption\DecryptException`:

```php
use Illuminate\Contracts\Encryption\DecryptException;
use Illuminate\Support\Facades\Crypt;

try {
    $decrypted = Crypt::decryptString($encryptedValue);
} catch (DecryptException $e) {
    // ...
}
```
