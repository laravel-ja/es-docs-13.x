# Configuración

- [Introducción](#introduction)
- [Configuración del entorno](#environment-configuration)
    - [Tipos de variables de entorno](#environment-variable-types)
    - [Obtener la configuración del entorno](#retrieving-environment-configuration)
    - [Determinar el entorno actual](#determining-the-current-environment)
    - [Cifrar archivos de entorno](#encrypting-environment-files)
- [Acceder a los valores de configuración](#accessing-configuration-values)
- [Almacenamiento en caché de la configuración](#configuration-caching)
- [Publicación de la configuración](#configuration-publishing)
- [Modo de depuración](#debug-mode)
- [Modo de mantenimiento](#maintenance-mode)

<a name="introduction"></a>
## Introducción

Todos los archivos de configuración del framework Laravel se almacenan en el directorio `config`. Cada opción está documentada, así que siéntase libre de revisar los archivos y familiarizarse con las opciones disponibles.

Estos archivos de configuración le permiten configurar aspectos como la información de conexión a la base de datos, la información del servidor de correo y otros valores centrales de configuración, como la URL de la aplicación y la clave de cifrado.

<a name="the-about-command"></a>
#### El comando `about`

Laravel puede mostrar una descripción general de la configuración, los controladores y el entorno de su aplicación mediante el comando Artisan `about`.

```shell
php artisan about
```

Si solo le interesa una sección determinada de la salida de la descripción general de la aplicación, puede filtrar esa sección con la opción `--only`:

```shell
php artisan about --only=environment
```

O bien, para explorar en detalle los valores de un archivo de configuración específico, puede usar el comando Artisan `config:show`:

```shell
php artisan config:show database
```

<a name="environment-configuration"></a>
## Configuración del entorno

A menudo es útil tener valores de configuración diferentes según el entorno en el que se ejecuta la aplicación. Por ejemplo, es posible que desee usar un controlador de caché diferente en el entorno local que en el servidor de producción.

Para facilitarlo, Laravel utiliza la biblioteca PHP [DotEnv](https://github.com/vlucas/phpdotenv). En una instalación nueva de Laravel, el directorio raíz de su aplicación contendrá un archivo `.env.example` que define muchas variables de entorno comunes. Durante el proceso de instalación de Laravel, este archivo se copiará automáticamente a `.env`.

El archivo `.env` predeterminado de Laravel contiene algunos valores de configuración comunes que pueden variar según si su aplicación se ejecuta localmente o en un servidor web de producción. Luego, los archivos de configuración dentro del directorio `config` leen estos valores mediante la función `env` de Laravel.

Si está desarrollando con un equipo, es posible que desee seguir incluyendo y actualizando el archivo `.env.example` junto con su aplicación. Al agregar valores de marcador de posición en el archivo de configuración de ejemplo, los demás desarrolladores de su equipo podrán ver claramente qué variables de entorno se necesitan para ejecutar su aplicación.

> [!NOTE]
> Cualquier variable de su archivo `.env` puede ser reemplazada por variables de entorno externas, como las variables de entorno a nivel de servidor o a nivel de sistema.

<a name="environment-file-security"></a>
#### Seguridad de los archivos de entorno

Su archivo `.env` no debe agregarse al sistema de control de versiones de su aplicación, ya que cada desarrollador o servidor que utilice su aplicación podría requerir una configuración de entorno diferente. Además, esto supondría un riesgo de seguridad si un intruso obtiene acceso a su repositorio de control de versiones, ya que se expondrían todas las credenciales confidenciales.

Sin embargo, es posible cifrar su archivo de entorno mediante el [cifrado de entorno](#encrypting-environment-files) integrado de Laravel. Los archivos de entorno cifrados pueden colocarse de forma segura en el control de versiones.

<a name="additional-environment-files"></a>
#### Archivos de entorno adicionales

Antes de cargar las variables de entorno de su aplicación, Laravel determina si se ha proporcionado externamente una variable de entorno `APP_ENV` o si se ha especificado el argumento CLI `--env`. Si es así, Laravel intentará cargar un archivo `.env.[APP_ENV]` si existe. Si no existe, se cargará el archivo `.env` predeterminado.

<a name="environment-variable-types"></a>
### Tipos de variables de entorno

Todas las variables de sus archivos `.env` normalmente se analizan como cadenas, por lo que se han creado algunos valores reservados para permitirle devolver una gama más amplia de tipos desde la función `env()`:

<div class="overflow-auto">

| Valor de `.env` | Valor de `env()` |
| ------------ | ------------- |
| true         | (bool) true   |
| (true)       | (bool) true   |
| false        | (bool) false  |
| (false)      | (bool) false  |
| empty        | (string) ''   |
| (empty)      | (string) ''   |
| null         | (null) null   |
| (null)       | (null) null   |

</div>

Si necesita definir una variable de entorno con un valor que contenga espacios, puede hacerlo encerrando el valor entre comillas dobles:

```ini
APP_NAME="My Application"
```

<a name="retrieving-environment-configuration"></a>
### Obtener la configuración del entorno

Todas las variables enumeradas en el archivo `.env` se cargarán en la superglobal `$_ENV` de PHP cuando su aplicación reciba una solicitud. Sin embargo, puede usar la función `env` para recuperar valores de estas variables en sus archivos de configuración. De hecho, si revisa los archivos de configuración de Laravel, notará que muchas de las opciones ya utilizan esta función:

```php
'debug' => (bool) env('APP_DEBUG', false),
```

El segundo valor pasado a la función `env` es el "valor predeterminado". Este valor se devolverá si no existe ninguna variable de entorno para la clave dada.

<a name="determining-the-current-environment"></a>
### Determinar el entorno actual

El entorno actual de la aplicación se determina mediante la variable `APP_ENV` de su archivo `.env`. Puede acceder a este valor mediante el método `environment` de la [fachada](/docs/{{version}}/facades) `App`:

```php
use Illuminate\Support\Facades\App;

$environment = App::environment();
```

También puede pasar argumentos al método `environment` para determinar si el entorno coincide con un valor dado. El método devolverá `true` si el entorno coincide con alguno de los valores dados:

```php
if (App::environment('local')) {
    // The environment is local
}

if (App::environment(['local', 'staging'])) {
    // The environment is either local OR staging...
}
```

> [!NOTE]
> La detección del entorno actual de la aplicación puede reemplazarse definiendo una variable de entorno `APP_ENV` a nivel de servidor.

<a name="encrypting-environment-files"></a>
### Cifrar archivos de entorno

Los archivos de entorno sin cifrar nunca deben almacenarse en el control de versiones. Sin embargo, Laravel le permite cifrar sus archivos de entorno para que puedan agregarse de forma segura al control de versiones junto con el resto de su aplicación.

<a name="encryption"></a>
#### Cifrado

Para cifrar un archivo de entorno, puede usar el comando `env:encrypt`:

```shell
php artisan env:encrypt
```

La ejecución del comando `env:encrypt` cifrará su archivo `.env` y colocará el contenido cifrado en un archivo `.env.encrypted`. La clave de descifrado se presenta en la salida del comando y debe almacenarse en un administrador de contraseñas seguro. Si desea proporcionar su propia clave de cifrado, puede usar la opción `--key` al invocar el comando:

```shell
php artisan env:encrypt --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

> [!NOTE]
> La longitud de la clave proporcionada debe coincidir con la longitud de clave requerida por el cifrado que se esté utilizando. De forma predeterminada, Laravel utilizará el cifrado `AES-256-CBC`, que requiere una clave de 32 caracteres. Puede usar cualquier cifrado compatible con el [encriptador](/docs/{{version}}/encryption) de Laravel pasando la opción `--cipher` al invocar el comando.

Si su aplicación tiene varios archivos de entorno, como `.env` y `.env.staging`, puede especificar el archivo de entorno que debe cifrarse proporcionando el nombre del entorno mediante la opción `--env`:

```shell
php artisan env:encrypt --env=staging
```

<a name="readable-variable-names"></a>
#### Nombres de variables legibles

Al cifrar su archivo de entorno, puede usar la opción `--readable` para conservar los nombres de variables visibles mientras cifra sus valores:

```shell
php artisan env:encrypt --readable
```

Esto producirá un archivo cifrado con el siguiente formato:

```ini
APP_NAME=eyJpdiI6...
APP_ENV=eyJpdiI6...
APP_KEY=eyJpdiI6...
APP_DEBUG=eyJpdiI6...
APP_URL=eyJpdiI6...
```

El uso del formato legible le permite ver qué variables de entorno existen sin exponer datos confidenciales. También facilita mucho la revisión de las solicitudes de incorporación de cambios (pull requests), ya que puede ver qué variables se agregaron, eliminaron o renombraron sin necesidad de descifrar el archivo.

Al descifrar archivos de entorno, Laravel detecta automáticamente qué formato se utilizó, por lo que no se necesitan opciones adicionales para el comando `env:decrypt`.

> [!NOTE]
> Al usar la opción `--readable`, los comentarios y las líneas en blanco del archivo de entorno original no se incluyen en la salida cifrada.

<a name="updating-readable-environment-files"></a>
#### Actualizar archivos de entorno legibles

Al actualizar un archivo de entorno cifrado legible, Laravel conserva los valores no modificados y elimina las variables que ya no existen en el archivo de entorno de origen:

```shell
php artisan env:encrypt --readable --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

El archivo cifrado se creará si no existe. Al actualizar un archivo existente, proporcione la misma clave de cifrado y el mismo cifrado utilizados para crearlo. Si el archivo no puede descifrarse, el comando fallará sin sobrescribirlo.

Para cifrar todos los valores nuevamente, use la opción `--force`. Esto le permite cambiar la clave de cifrado o reemplazar un archivo cifrado no válido:

```shell
php artisan env:encrypt --readable --force --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

<a name="decryption"></a>
#### Descifrado

Para descifrar un archivo de entorno, puede usar el comando `env:decrypt`. Este comando requiere una clave de descifrado, que Laravel recuperará de la variable de entorno `LARAVEL_ENV_ENCRYPTION_KEY`:

```shell
php artisan env:decrypt
```

O bien, la clave puede proporcionarse directamente al comando mediante la opción `--key`:

```shell
php artisan env:decrypt --key=3UVsEgGVK36XN82KKeyLFMhvosbZN1aF
```

Cuando se invoca el comando `env:decrypt`, Laravel descifrará el contenido del archivo `.env.encrypted` y colocará el contenido descifrado en el archivo `.env`.

La opción `--cipher` puede proporcionarse al comando `env:decrypt` para utilizar un cifrado de cifrado personalizado:

```shell
php artisan env:decrypt --key=qUWuNRdfuImXcKxZ --cipher=AES-128-CBC
```

Si su aplicación tiene varios archivos de entorno, como `.env` y `.env.staging`, puede especificar el archivo de entorno que debe descifrarse proporcionando el nombre del entorno mediante la opción `--env`:

```shell
php artisan env:decrypt --env=staging
```

Para sobrescribir un archivo de entorno existente, puede proporcionar la opción `--force` al comando `env:decrypt`:

```shell
php artisan env:decrypt --force
```

<a name="accessing-configuration-values"></a>
## Acceder a los valores de configuración

Puede acceder fácilmente a sus valores de configuración mediante la fachada `Config` o la función global `config` desde cualquier lugar de su aplicación. Se puede acceder a los valores de configuración usando la sintaxis de "puntos", que incluye el nombre del archivo y la opción a los que desea acceder. También se puede especificar un valor predeterminado, que se devolverá si la opción de configuración no existe:

```php
use Illuminate\Support\Facades\Config;

$value = Config::get('app.timezone');

$value = config('app.timezone');

// Retrieve a default value if the configuration value does not exist...
$value = config('app.timezone', 'Asia/Seoul');
```

Para establecer valores de configuración en tiempo de ejecución, puede invocar el método `set` de la fachada `Config` o pasar un arreglo a la función `config`:

```php
Config::set('app.timezone', 'America/Chicago');

config(['app.timezone' => 'America/Chicago']);
```

Para ayudar con el análisis estático, la fachada `Config` también proporciona métodos con tipos para recuperar la configuración. Si el valor de configuración recuperado no coincide con el tipo esperado, se lanzará una excepción:

```php
Config::string('config-key');
Config::integer('config-key');
Config::float('config-key');
Config::boolean('config-key');
Config::array('config-key');
Config::collection('config-key');
```

<a name="configuration-caching"></a>
## Almacenamiento en caché de la configuración

Para dar a su aplicación un impulso de velocidad, debe almacenar en caché todos sus archivos de configuración en un solo archivo mediante el comando Artisan `config:cache`. Esto combinará todas las opciones de configuración de su aplicación en un solo archivo que el framework podrá cargar rápidamente.

Normalmente, debe ejecutar el comando `php artisan config:cache` como parte de su proceso de implementación en producción. El comando no debe ejecutarse durante el desarrollo local, ya que las opciones de configuración deberán modificarse con frecuencia durante el desarrollo de su aplicación.

Una vez que la configuración se haya almacenado en caché, el framework no cargará el archivo `.env` de su aplicación durante las solicitudes o los comandos Artisan; por lo tanto, la función `env` solo devolverá variables de entorno externas a nivel de sistema.

Por esta razón, debe asegurarse de llamar a la función `env` únicamente desde los archivos de configuración (`config`) de su aplicación. Puede ver muchos ejemplos de esto al examinar los archivos de configuración predeterminados de Laravel. Se puede acceder a los valores de configuración desde cualquier lugar de su aplicación mediante la función `config` [descrita anteriormente](#accessing-configuration-values).

El comando `config:clear` puede usarse para purgar la configuración almacenada en caché:

```shell
php artisan config:clear
```

> [!WARNING]
> Si ejecuta el comando `config:cache` durante su proceso de implementación, debe asegurarse de llamar a la función `env` únicamente desde sus archivos de configuración. Una vez que la configuración se haya almacenado en caché, el archivo `.env` no se cargará; por lo tanto, la función `env` solo devolverá variables de entorno externas a nivel de sistema.

<a name="configuration-publishing"></a>
## Publicación de la configuración

La mayoría de los archivos de configuración de Laravel ya están publicados en el directorio `config` de su aplicación; sin embargo, algunos archivos de configuración como `cors.php` y `view.php` no se publican de forma predeterminada, ya que la mayoría de las aplicaciones nunca necesitarán modificarlos.

Sin embargo, puede usar el comando Artisan `config:publish` para publicar cualquier archivo de configuración que no se publique de forma predeterminada:

```shell
php artisan config:publish

php artisan config:publish --all
```

<a name="debug-mode"></a>
## Modo de depuración

La opción `debug` de su archivo de configuración `config/app.php` determina cuánta información sobre un error se muestra realmente al usuario. De forma predeterminada, esta opción está configurada para respetar el valor de la variable de entorno `APP_DEBUG`, que se almacena en su archivo `.env`.

> [!WARNING]
> Para el desarrollo local, debe establecer la variable de entorno `APP_DEBUG` en `true`. **En su entorno de producción, este valor siempre debe ser `false`. Si la variable se establece en `true` en producción, corre el riesgo de exponer valores de configuración confidenciales a los usuarios finales de su aplicación.**

<a name="maintenance-mode"></a>
## Modo de mantenimiento

Cuando su aplicación está en modo de mantenimiento, se mostrará una vista personalizada para todas las solicitudes a su aplicación. Esto facilita "desactivar" su aplicación mientras se actualiza o cuando está realizando tareas de mantenimiento. La comprobación del modo de mantenimiento se incluye en la pila de middleware predeterminada de su aplicación. Si la aplicación está en modo de mantenimiento, se lanzará una instancia de `Symfony\Component\HttpKernel\Exception\HttpException` con un código de estado 503.

Para habilitar el modo de mantenimiento, ejecute el comando Artisan `down`:

```shell
php artisan down
```

Si desea que se envíe el encabezado HTTP `Refresh` con todas las respuestas del modo de mantenimiento, puede proporcionar la opción `refresh` al invocar el comando `down`. El encabezado `Refresh` le indicará al navegador que actualice automáticamente la página después del número de segundos especificado:

```shell
php artisan down --refresh=15
```

También puede proporcionar una opción `retry` al comando `down`, que se establecerá como el valor del encabezado HTTP `Retry-After`, aunque los navegadores generalmente ignoran este encabezado:

```shell
php artisan down --retry=60
```

<a name="bypassing-maintenance-mode"></a>
#### Omitir el modo de mantenimiento

Para permitir que el modo de mantenimiento se omita mediante un token secreto, puede usar la opción `secret` para especificar un token de omisión del modo de mantenimiento:

```shell
php artisan down --secret=«redacted-secret»
```

Después de colocar la aplicación en modo de mantenimiento, puede navegar a la URL de la aplicación que coincida con este token y Laravel emitirá una cookie de omisión del modo de mantenimiento a su navegador:

```shell
https://example.com/1630542a-246b-4b66-afa1-dd72a4c43515
```

Si desea que Laravel genere el token secreto por usted, puede usar la opción `with-secret`. El secreto se le mostrará una vez que la aplicación esté en modo de mantenimiento:

```shell
php artisan down --with-secret
```

Al acceder a esta ruta oculta, será redirigido a la ruta `/` de la aplicación. Una vez que la cookie se haya emitido a su navegador, podrá navegar por la aplicación normalmente como si no estuviera en modo de mantenimiento.

> [!NOTE]
> Su secreto del modo de mantenimiento normalmente debe consistir en caracteres alfanuméricos y, opcionalmente, guiones. Debe evitar el uso de caracteres que tengan un significado especial en las URL, como `?` o `&`.

<a name="maintenance-mode-on-multiple-servers"></a>
#### Modo de mantenimiento en varios servidores

De forma predeterminada, Laravel determina si su aplicación está en modo de mantenimiento mediante un sistema basado en archivos. Esto significa que, para activar el modo de mantenimiento, el comando `php artisan down` debe ejecutarse en cada servidor que aloje su aplicación.

Como alternativa, Laravel ofrece un método basado en caché para gestionar el modo de mantenimiento. Este método requiere ejecutar el comando `php artisan down` en un solo servidor. Para usar este enfoque, modifique las variables del modo de mantenimiento en el archivo `.env` de su aplicación. Debe seleccionar un `store` de caché al que puedan acceder todos sus servidores. Esto garantiza que el estado del modo de mantenimiento se mantenga de forma coherente en cada servidor:

```ini
APP_MAINTENANCE_DRIVER=cache
APP_MAINTENANCE_STORE=database
```

<a name="pre-rendering-the-maintenance-mode-view"></a>
#### Representación previa de la vista del modo de mantenimiento

Si utiliza el comando `php artisan down` durante la implementación, sus usuarios aún pueden encontrar errores ocasionalmente si acceden a la aplicación mientras se actualizan sus dependencias de Composer u otros componentes de infraestructura. Esto ocurre porque una parte importante del framework Laravel debe iniciarse para determinar que su aplicación está en modo de mantenimiento y representar la vista del modo de mantenimiento mediante el motor de plantillas.

Por esta razón, Laravel le permite representar previamente una vista del modo de mantenimiento que se devolverá al comienzo mismo del ciclo de solicitud. Esta vista se representa antes de que se haya cargado cualquiera de las dependencias de su aplicación. Puede representar previamente una plantilla de su elección usando la opción `render` del comando `down`:

```shell
php artisan down --render="errors::503"
```

<a name="redirecting-maintenance-mode-requests"></a>
#### Redirigir las solicitudes del modo de mantenimiento

Mientras está en modo de mantenimiento, Laravel mostrará la vista del modo de mantenimiento para todas las URL de la aplicación a las que el usuario intente acceder. Si lo desea, puede indicar a Laravel que redirija todas las solicitudes a una URL específica. Esto puede lograrse usando la opción `redirect`. Por ejemplo, es posible que desee redirigir todas las solicitudes a la URI `/`:

```shell
php artisan down --redirect=/
```

<a name="disabling-maintenance-mode"></a>
#### Desactivar el modo de mantenimiento

Para desactivar el modo de mantenimiento, use el comando `up`:

```shell
php artisan up
```

> [!NOTE]
> Puede personalizar la plantilla predeterminada del modo de mantenimiento definiendo su propia plantilla en `resources/views/errors/503.blade.php`.

<a name="maintenance-mode-queues"></a>
#### Modo de mantenimiento y colas

Mientras su aplicación está en modo de mantenimiento, no se manejará ningún [trabajo en cola](/docs/{{version}}/queues). Los trabajos seguirán manejándose normalmente una vez que la aplicación salga del modo de mantenimiento.

<a name="alternatives-to-maintenance-mode"></a>
#### Alternativas al modo de mantenimiento

Dado que el modo de mantenimiento requiere que su aplicación tenga varios segundos de tiempo de inactividad, considere ejecutar sus aplicaciones en una plataforma totalmente administrada como [Laravel Cloud](https://cloud.laravel.com) para lograr una implementación sin tiempo de inactividad con Laravel.
