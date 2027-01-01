# Laravel Valet

- [Introducción](#introduction)
- [Instalación](#installation)
    - [Actualización de Valet](#upgrading-valet)
- [Servir sitios](#serving-sites)
    - [El comando "Park"](#the-park-command)
    - [El comando "Link"](#the-link-command)
    - [Proteger sitios con TLS](#securing-sites)
    - [Servir un sitio predeterminado](#serving-a-default-site)
    - [Versiones de PHP por sitio](#per-site-php-versions)
- [Compartir sitios](#sharing-sites)
    - [Compartir sitios en su red local](#sharing-sites-on-your-local-network)
- [Variables de entorno específicas del sitio](#site-specific-environment-variables)
- [Servicios proxy](#proxying-services)
- [Controladores de Valet personalizados](#custom-valet-drivers)
    - [Controladores locales](#local-drivers)
- [Otros comandos de Valet](#other-valet-commands)
- [Directorios y archivos de Valet](#valet-directories-and-files)
    - [Acceso al disco](#disk-access)

<a name="introduction"></a>
## Introducción

> [!NOTE]
> ¿Busca una forma aún más sencilla de desarrollar aplicaciones de Laravel en macOS o Windows? Consulte [Laravel Herd](https://herd.laravel.com). Herd incluye todo lo necesario para empezar a desarrollar con Laravel, incluidos Valet, PHP y Composer.

[Laravel Valet](https://github.com/laravel/valet) es un entorno de desarrollo para minimalistas de macOS. Laravel Valet configura su Mac para que siempre ejecute [Nginx](https://www.nginx.com/) en segundo plano cuando se inicia su máquina. Luego, utilizando [DnsMasq](https://en.wikipedia.org/wiki/Dnsmasq), Valet actúa como proxy de todas las solicitudes en el dominio `*.test` para que apunten a los sitios instalados en su máquina local.

En otras palabras, Valet es un entorno de desarrollo de Laravel extremadamente rápido que utiliza aproximadamente 7 MB de RAM. Valet no es un reemplazo completo de [Sail](/docs/{{version}}/sail) ni de [Homestead](/docs/{{version}}/homestead), pero ofrece una excelente alternativa si desea funciones básicas flexibles, prefiere una velocidad extrema o trabaja en una máquina con una cantidad limitada de RAM.

De forma predeterminada, la compatibilidad de Valet incluye, entre otros:

<style>
    #valet-support > ul {
        column-count: 3; -moz-column-count: 3; -webkit-column-count: 3;
        line-height: 1.9;
    }
</style>

<div id="valet-support" markdown="1">

- [Laravel](https://laravel.com)
- [Bedrock](https://roots.io/bedrock/)
- [CakePHP 3](https://cakephp.org)
- [ConcreteCMS](https://www.concretecms.com/)
- [Contao](https://contao.org/en/)
- [Craft](https://craftcms.com)
- [Drupal](https://www.drupal.org/)
- [ExpressionEngine](https://www.expressionengine.com/)
- [Jigsaw](https://jigsaw.tighten.co)
- [Joomla](https://www.joomla.org/)
- [Katana](https://github.com/themsaid/katana)
- [Kirby](https://getkirby.com/)
- [Magento](https://magento.com/)
- [OctoberCMS](https://octobercms.com/)
- [Sculpin](https://sculpin.io/)
- [Slim](https://www.slimframework.com)
- [Statamic](https://statamic.com)
- HTML estático
- [Symfony](https://symfony.com)
- [WordPress](https://wordpress.org)
- [Zend](https://framework.zend.com)

</div>

Sin embargo, puede ampliar Valet con sus propios [controladores personalizados](#custom-valet-drivers).

<a name="installation"></a>
## Instalación

> [!WARNING]
> Valet requiere macOS y [Homebrew](https://brew.sh/). Antes de la instalación, debe asegurarse de que ningún otro programa, como Apache o Nginx, esté usando el puerto 80 de su máquina local.

Para empezar, primero debe asegurarse de que Homebrew esté actualizado utilizando el comando `update`:

```shell
brew update
```

A continuación, debe utilizar Homebrew para instalar PHP:

```shell
brew install php
```

Después de instalar PHP, ya puede instalar el [administrador de paquetes Composer](https://getcomposer.org). Además, debe asegurarse de que el directorio `$HOME/.composer/vendor/bin` esté en el "PATH" de su sistema. Una vez instalado Composer, puede instalar Laravel Valet como paquete global de Composer:

```shell
composer global require laravel/valet
```

Por último, puede ejecutar el comando `install` de Valet. Esto configurará e instalará Valet y DnsMasq. Además, los demonios de los que depende Valet se configurarán para iniciarse cuando se inicie su sistema:

```shell
valet install
```

Una vez instalado Valet, intente hacer ping a cualquier dominio `*.test` en su terminal utilizando un comando como `ping foobar.test`. Si Valet está instalado correctamente, debería ver que este dominio responde en `127.0.0.1`.

Valet iniciará automáticamente los servicios necesarios cada vez que se inicie su máquina.

<a name="php-versions"></a>
#### Versiones de PHP

> [!NOTE]
> En lugar de modificar su versión global de PHP, puede indicarle a Valet que utilice versiones de PHP específicas por sitio mediante el [comando](#per-site-php-versions) `isolate`.

Valet le permite cambiar las versiones de PHP utilizando el comando `valet use php@version`. Valet instalará la versión de PHP especificada mediante Homebrew si aún no está instalada:

```shell
valet use php@8.2

valet use php
```

También puede crear un archivo `.valetrc` en la raíz de su proyecto. El archivo `.valetrc` debe contener la versión de PHP que el sitio debe utilizar:

```shell
php=php@8.2
```

Una vez creado este archivo, simplemente puede ejecutar el comando `valet use` y el comando determinará la versión de PHP preferida del sitio leyendo el archivo.

> [!WARNING]
> Valet solo sirve una versión de PHP a la vez, incluso si tiene instaladas varias versiones de PHP.

<a name="database"></a>
#### Base de datos

Si su aplicación necesita una base de datos, consulte [DBngin](https://dbngin.com), que proporciona una herramienta gratuita de gestión de bases de datos todo en uno que incluye MySQL, PostgreSQL y Redis. Después de instalar DBngin, puede conectarse a su base de datos en `127.0.0.1` utilizando el nombre de usuario `root` y una cadena vacía como contraseña.

<a name="resetting-your-installation"></a>
#### Restablecer su instalación

Si tiene problemas para que su instalación de Valet funcione correctamente, ejecutar el comando `composer global require laravel/valet` seguido de `valet install` restablecerá su instalación y puede resolver diversos problemas. En casos excepcionales, puede ser necesario "restablecer por completo" Valet ejecutando `valet uninstall --force` seguido de `valet install`.

<a name="upgrading-valet"></a>
### Actualización de Valet

Puede actualizar su instalación de Valet ejecutando el comando `composer global require laravel/valet` en su terminal. Después de la actualización, es una buena práctica ejecutar el comando `valet install` para que Valet pueda realizar actualizaciones adicionales en sus archivos de configuración si es necesario.

<a name="upgrading-to-valet-4"></a>
#### Actualización a Valet 4

Si está actualizando de Valet 3 a Valet 4, siga los siguientes pasos para actualizar correctamente su instalación de Valet:

<div class="content-list" markdown="1">

- Si ha agregado archivos `.valetphprc` para personalizar la versión de PHP de su sitio, renombre cada archivo `.valetphprc` a `.valetrc`. Luego, agregue `php=` al principio del contenido existente del archivo `.valetrc`.
- Actualice cualquier controlador personalizado para que coincida con el espacio de nombres, la extensión, las declaraciones de tipo y las declaraciones de tipo de retorno del nuevo sistema de controladores. Puede consultar [SampleValetDriver](https://github.com/laravel/valet/blob/d7787c025e60abc24a5195dc7d4c5c6f2d984339/cli/stubs/SampleValetDriver.php) de Valet como ejemplo.
- Si utiliza PHP 7.1 - 7.4 para servir sus sitios, asegúrese de seguir utilizando Homebrew para instalar una versión de PHP 8.0 o superior, ya que Valet utilizará esta versión, incluso si no es su versión principal enlazada, para ejecutar algunos de sus scripts.

</div>

<a name="serving-sites"></a>
## Servir sitios

Una vez instalado Valet, ya puede empezar a servir sus aplicaciones de Laravel. Valet proporciona dos comandos para ayudarle a servir sus aplicaciones: `park` y `link`.

<a name="the-park-command"></a>
### El comando `park`

El comando `park` registra un directorio en su máquina que contiene sus aplicaciones. Una vez que el directorio ha sido "registrado" con Valet, todos los directorios dentro de ese directorio serán accesibles en su navegador web en `http://<directory-name>.test`:

```shell
cd ~/Sites

valet park
```

Eso es todo. Ahora, cualquier aplicación que cree dentro de su directorio "registrado" se servirá automáticamente utilizando la convención `http://<directory-name>.test`. Por lo tanto, si su directorio registrado contiene un directorio llamado "laravel", la aplicación dentro de ese directorio será accesible en `http://laravel.test`. Además, Valet le permite acceder automáticamente al sitio utilizando subdominios comodín (`http://foo.laravel.test`).

<a name="the-link-command"></a>
### El comando `link`

El comando `link` también se puede utilizar para servir sus aplicaciones de Laravel. Este comando es útil si desea servir un único sitio en un directorio y no todo el directorio:

```shell
cd ~/Sites/laravel

valet link
```

Una vez que una aplicación ha sido enlazada a Valet utilizando el comando `link`, puede acceder a la aplicación utilizando el nombre de su directorio. Por lo tanto, al sitio que se enlazó en el ejemplo anterior se puede acceder en `http://laravel.test`. Además, Valet le permite acceder automáticamente al sitio utilizando subdominios comodín (`http://foo.laravel.test`).

Si desea servir la aplicación en un nombre de host diferente, puede pasar el nombre de host al comando `link`. Por ejemplo, puede ejecutar el siguiente comando para que una aplicación esté disponible en `http://application.test`:

```shell
cd ~/Sites/laravel

valet link application
```

Por supuesto, también puede servir aplicaciones en subdominios utilizando el comando `link`:

```shell
valet link api.application
```

Puede ejecutar el comando `links` para mostrar una lista de todos sus directorios enlazados:

```shell
valet links
```

El comando `unlink` se puede utilizar para eliminar el enlace simbólico de un sitio:

```shell
cd ~/Sites/laravel

valet unlink
```

<a name="securing-sites"></a>
### Proteger sitios con TLS

De forma predeterminada, Valet sirve los sitios mediante HTTP. Sin embargo, si desea servir un sitio mediante TLS cifrado utilizando HTTP/2, puede utilizar el comando `secure`. Por ejemplo, si Valet está sirviendo su sitio en el dominio `laravel.test`, debe ejecutar el siguiente comando para protegerlo:

```shell
valet secure laravel
```

Para "desproteger" un sitio y volver a servir su tráfico mediante HTTP simple, utilice el comando `unsecure`. Al igual que el comando `secure`, este comando acepta el nombre de host que desea desproteger:

```shell
valet unsecure laravel
```

<a name="serving-a-default-site"></a>
### Servir un sitio predeterminado

A veces, puede desear configurar Valet para que sirva un sitio "predeterminado" en lugar de un `404` cuando visita un dominio `test` desconocido. Para lograrlo, puede agregar una opción `default` a su archivo de configuración `~/.config/valet/config.json` que contenga la ruta del sitio que debe servir como su sitio predeterminado:

    "default": "/Users/Sally/Sites/example-site",

<a name="per-site-php-versions"></a>
### Versiones de PHP por sitio

De forma predeterminada, Valet utiliza su instalación global de PHP para servir sus sitios. Sin embargo, si necesita admitir varias versiones de PHP en distintos sitios, puede utilizar el comando `isolate` para especificar qué versión de PHP debe utilizar un sitio en particular. El comando `isolate` configura Valet para que utilice la versión de PHP especificada para el sitio ubicado en su directorio de trabajo actual:

```shell
cd ~/Sites/example-site

valet isolate php@8.0
```

Si el nombre de su sitio no coincide con el nombre del directorio que lo contiene, puede especificar el nombre del sitio utilizando la opción `--site`:

```shell
valet isolate php@8.0 --site="site-name"
```

Por comodidad, puede utilizar los comandos `valet php`, `composer` y `which-php` para redirigir las llamadas a la CLI de PHP o a la herramienta adecuada según la versión de PHP configurada para el sitio:

```shell
valet php
valet composer
valet which-php
```

Puede ejecutar el comando `isolated` para mostrar una lista de todos sus sitios aislados y sus versiones de PHP:

```shell
valet isolated
```

Para volver a que un sitio utilice la versión de PHP instalada globalmente por Valet, puede invocar el comando `unisolate` desde el directorio raíz del sitio:

```shell
valet unisolate
```

<a name="sharing-sites"></a>
## Compartir sitios

Valet incluye un comando para compartir sus sitios locales con el mundo, lo que proporciona una forma sencilla de probar su sitio en dispositivos móviles o compartirlo con miembros de su equipo y clientes.

De forma predeterminada, Valet admite compartir sus sitios mediante ngrok o Expose. Antes de compartir un sitio, debe actualizar su configuración de Valet utilizando el comando `share-tool`, especificando `ngrok`, `expose` o `cloudflared`:

```shell
valet share-tool ngrok
```

Si elige una herramienta y no la tiene instalada mediante Homebrew (para ngrok y cloudflared) o Composer (para Expose), Valet le pedirá automáticamente que la instale. Por supuesto, ambas herramientas requieren que autentique su cuenta de ngrok o Expose antes de poder empezar a compartir sitios.

Para compartir un sitio, vaya al directorio del sitio en su terminal y ejecute el comando `share` de Valet. Se colocará una URL públicamente accesible en su portapapeles y estará lista para pegarla directamente en su navegador o compartirla con su equipo:

```shell
cd ~/Sites/laravel

valet share
```

Para dejar de compartir su sitio, puede presionar `Control + C`.

> [!WARNING]
> Si está utilizando un servidor DNS personalizado (como `1.1.1.1`), compartir mediante ngrok puede no funcionar correctamente. Si este es el caso en su máquina, abra los ajustes del sistema de su Mac, vaya a los ajustes de Red, abra los ajustes Avanzados, luego vaya a la pestaña DNS y agregue `127.0.0.1` como su primer servidor DNS.

<a name="sharing-sites-via-ngrok"></a>
#### Compartir sitios mediante Ngrok

Compartir su sitio utilizando ngrok requiere que [cree una cuenta de ngrok](https://dashboard.ngrok.com/signup) y [configure un token de autenticación](https://dashboard.ngrok.com/get-started/your-authtoken). Una vez que tenga un token de autenticación, puede actualizar su configuración de Valet con ese token:

```shell
valet set-ngrok-token YOUR_TOKEN_HERE
```

> [!NOTE]
> Puede pasar parámetros adicionales de ngrok al comando share, como `valet share --region=eu`. Para obtener más información, consulte la [documentación de ngrok](https://ngrok.com/docs).

<a name="sharing-sites-via-expose"></a>
#### Compartir sitios mediante Expose

Compartir su sitio utilizando Expose requiere que [cree una cuenta de Expose](https://expose.dev/register) y [se autentique con Expose mediante su token de autenticación](https://expose.dev/docs/getting-started/authentication).

Puede consultar la [documentación de Expose](https://expose.dev/docs) para obtener información sobre los parámetros adicionales de línea de comandos que admite.

<a name="sharing-sites-on-your-local-network"></a>
### Compartir sitios en su red local

Valet restringe el tráfico entrante a la interfaz interna `127.0.0.1` de forma predeterminada para que su máquina de desarrollo no quede expuesta a riesgos de seguridad de Internet.

Si desea permitir que otros dispositivos de su red local accedan a los sitios de Valet en su máquina mediante la dirección IP de su máquina (por ejemplo: `192.168.1.10/application.test`), deberá editar manualmente el archivo de configuración de Nginx adecuado para ese sitio para eliminar la restricción en la directiva `listen`. Debe eliminar el prefijo `127.0.0.1:` en la directiva `listen` para los puertos 80 y 443.

Si no ha ejecutado `valet secure` en el proyecto, puede abrir el acceso de red para todos los sitios que no sean HTTPS editando el archivo `/usr/local/etc/nginx/valet/valet.conf`. Sin embargo, si está sirviendo el sitio del proyecto mediante HTTPS (ha ejecutado `valet secure` para el sitio), debe editar el archivo `~/.config/valet/Nginx/app-name.test`.

Una vez que haya actualizado su configuración de Nginx, ejecute el comando `valet restart` para aplicar los cambios de configuración.

<a name="site-specific-environment-variables"></a>
## Variables de entorno específicas del sitio

Algunas aplicaciones que utilizan otros frameworks pueden depender de variables de entorno del servidor, pero no proporcionan una forma de configurar esas variables dentro de su proyecto. Valet le permite configurar variables de entorno específicas del sitio agregando un archivo `.valet-env.php` dentro de la raíz de su proyecto. Este archivo debe devolver un arreglo de pares de sitio/variable de entorno que se agregarán al arreglo global `$_SERVER` para cada sitio especificado en el arreglo:

```php
<?php

return [
    // Establecer $_SERVER['key'] en "value" para el sitio laravel.test
    'laravel' => [
        'key' => 'value',
    ],

    // Set $_SERVER['key'] to "value" for all sites...
    '*' => [
        'key' => 'value',
    ],
];
```

<a name="proxying-services"></a>
## Servicios proxy

A veces puede desear actuar como proxy de un dominio de Valet a otro servicio en su máquina local. Por ejemplo, puede necesitar ocasionalmente ejecutar Valet mientras también ejecuta un sitio separado en Docker; sin embargo, Valet y Docker no pueden enlazar el puerto 80 al mismo tiempo.

Para resolver esto, puede utilizar el comando `proxy` para generar un proxy. Por ejemplo, puede actuar como proxy de todo el tráfico desde `http://elasticsearch.test` a `http://127.0.0.1:9200`:

```shell
# Proxy over HTTP...
valet proxy elasticsearch http://127.0.0.1:9200

# Proxy over TLS + HTTP/2...
valet proxy elasticsearch http://127.0.0.1:9200 --secure
```

Puede eliminar un proxy utilizando el comando `unproxy`:

```shell
valet unproxy elasticsearch
```

Puede utilizar el comando `proxies` para enumerar todas las configuraciones de sitios que utilizan un proxy:

```shell
valet proxies
```

<a name="custom-valet-drivers"></a>
## Controladores de Valet personalizados

Puede escribir su propio "controlador" de Valet para servir aplicaciones PHP que se ejecutan en un framework o CMS que Valet no admite de forma nativa. Cuando instala Valet, se crea un directorio `~/.config/valet/Drivers` que contiene un archivo `SampleValetDriver.php`. Este archivo contiene una implementación de controlador de ejemplo para demostrar cómo escribir un controlador personalizado. Escribir un controlador solo requiere que implemente tres métodos: `serves`, `isStaticFile` y `frontControllerPath`.

Los tres métodos reciben los valores `$sitePath`, `$siteName` y `$uri` como argumentos. `$sitePath` es la ruta completa al sitio que se está sirviendo en su máquina, como `/Users/Lisa/Sites/my-project`. `$siteName` es la parte de "host"/"nombre del sitio" del dominio (`my-project`). `$uri` es la URI de la solicitud entrante (`/foo/bar`).

Una vez que haya completado su controlador personalizado de Valet, colóquelo en el directorio `~/.config/valet/Drivers` utilizando la convención de nombres `FrameworkValetDriver.php`. Por ejemplo, si está escribiendo un controlador personalizado de Valet para WordPress, su nombre de archivo debe ser `WordPressValetDriver.php`.

Veamos una implementación de ejemplo de cada método que su controlador personalizado de Valet debe implementar.

<a name="the-serves-method"></a>
#### El método `serves`

El método `serves` debe devolver `true` si su controlador debe gestionar la solicitud entrante. De lo contrario, el método debe devolver `false`. Por lo tanto, dentro de este método, debe intentar determinar si el `$sitePath` dado contiene un proyecto del tipo que está intentando servir.

Por ejemplo, imagine que está escribiendo un `WordPressValetDriver`. Su método `serves` podría verse así:

```php
/**
 * Determine if the driver serves the request.
 */
public function serves(string $sitePath, string $siteName, string $uri): bool
{
    return is_dir($sitePath.'/wp-admin');
}
```

<a name="the-isstaticfile-method"></a>
#### El método `isStaticFile`

El método `isStaticFile` debe determinar si la solicitud entrante es para un archivo "estático", como una imagen o una hoja de estilos. Si el archivo es estático, el método debe devolver la ruta completa al archivo estático en el disco. Si la solicitud entrante no es para un archivo estático, el método debe devolver `false`:

```php
/**
 * Determine if the incoming request is for a static file.
 *
 * @return string|false
 */
public function isStaticFile(string $sitePath, string $siteName, string $uri)
{
    if (file_exists($staticFilePath = $sitePath.'/public/'.$uri)) {
        return $staticFilePath;
    }

    return false;
}
```

> [!WARNING]
> El método `isStaticFile` solo se llamará si el método `serves` devuelve `true` para la solicitud entrante y la URI de la solicitud no es `/`.

<a name="the-frontcontrollerpath-method"></a>
#### El método `frontControllerPath`

El método `frontControllerPath` debe devolver la ruta completa al "controlador frontal" de su aplicación, que normalmente es un archivo "index.php" o equivalente:

```php
/**
 * Get the fully resolved path to the application's front controller.
 */
public function frontControllerPath(string $sitePath, string $siteName, string $uri): string
{
    return $sitePath.'/public/index.php';
}
```

<a name="local-drivers"></a>
### Controladores locales

Si desea definir un controlador personalizado de Valet para una sola aplicación, cree un archivo `LocalValetDriver.php` en el directorio raíz de la aplicación. Su controlador personalizado puede extender la clase base `ValetDriver` o extender un controlador existente específico de la aplicación, como `LaravelValetDriver`:

```php
use Valet\Drivers\LaravelValetDriver;

class LocalValetDriver extends LaravelValetDriver
{
    /**
     * Determinar si el controlador atiende la solicitud
     */
    public function serves(string $sitePath, string $siteName, string $uri): bool
    {
        return true;
    }

    /**
     * Obtener la ruta completamente resuelta al controlador frontal de la aplicación
     */
    public function frontControllerPath(string $sitePath, string $siteName, string $uri): string
    {
        return $sitePath.'/public_html/index.php';
    }
}
```

<a name="other-valet-commands"></a>
## Otros comandos de Valet

<div class="overflow-auto">

| Comando | Descripción |
| --- | --- |
| `valet list` | Muestre una lista de todos los comandos de Valet. |
| `valet diagnose` | Muestre diagnósticos para ayudar a depurar Valet. |
| `valet directory-listing` | Determine el comportamiento de listado de directorios. El valor predeterminado es "off", lo que muestra una página 404 para los directorios. |
| `valet forget` | Ejecute este comando desde un directorio "registrado" para eliminarlo de la lista de directorios registrados. |
| `valet log` | Vea una lista de registros escritos por los servicios de Valet. |
| `valet paths` | Vea todas sus rutas "registradas". |
| `valet restart` | Reinicie los demonios de Valet. |
| `valet start` | Inicie los demonios de Valet. |
| `valet stop` | Detenga los demonios de Valet. |
| `valet trust` | Agregue archivos sudoers para Brew y Valet para permitir que los comandos de Valet se ejecuten sin solicitar su contraseña. |
| `valet uninstall` | Desinstale Valet; se muestran instrucciones para la desinstalación manual. Pase la opción `--force` para eliminar agresivamente todos los recursos de Valet. |

</div>

<a name="valet-directories-and-files"></a>
## Directorios y archivos de Valet

Es posible que la siguiente información sobre directorios y archivos le resulte útil al solucionar problemas con su entorno de Valet:

#### `~/.config/valet`

Contiene toda la configuración de Valet. Es posible que desee mantener una copia de seguridad de este directorio.

#### `~/.config/valet/dnsmasq.d/`

Este directorio contiene la configuración de DNSMasq.

#### `~/.config/valet/Drivers/`

Este directorio contiene los controladores de Valet. Los controladores determinan cómo se sirve un framework o CMS en particular.

#### `~/.config/valet/Nginx/`

Este directorio contiene todas las configuraciones de sitios de Nginx de Valet. Estos archivos se reconstruyen al ejecutar los comandos `install` y `secure`.

#### `~/.config/valet/Sites/`

Este directorio contiene todos los enlaces simbólicos para sus [proyectos enlazados](#the-link-command).

#### `~/.config/valet/config.json`

Este es el archivo de configuración principal de Valet.

#### `~/.config/valet/valet.sock`

Este archivo es el socket de PHP-FPM utilizado por la instalación de Nginx de Valet. Este archivo solo existirá si PHP se está ejecutando correctamente.

#### `~/.config/valet/Log/fpm-php.www.log`

Este archivo es el registro de usuario para errores de PHP.

#### `~/.config/valet/Log/nginx-error.log`

Este archivo es el registro de usuario para errores de Nginx.

#### `/usr/local/var/log/php-fpm.log`

Este archivo es el registro del sistema para errores de PHP-FPM.

#### `/usr/local/var/log/nginx`

Este directorio contiene los registros de acceso y de errores de Nginx.

#### `/usr/local/etc/php/X.X/conf.d`

Este directorio contiene los archivos `*.ini` para diversas configuraciones de PHP.

#### `/usr/local/etc/php/X.X/php-fpm.d/valet-fpm.conf`

Este archivo es el archivo de configuración del pool de PHP-FPM.

#### `~/.composer/vendor/laravel/valet/cli/stubs/secure.valet.conf`

Este archivo es la configuración predeterminada de Nginx utilizada para generar certificados SSL para sus sitios.

<a name="disk-access"></a>
### Acceso al disco

Desde macOS 10.14, [el acceso a algunos archivos y directorios está restringido de forma predeterminada](https://manuals.info.apple.com/MANUALS/1000/MA1902/en_US/apple-platform-security-guide.pdf). Estas restricciones incluyen los directorios Escritorio, Documentos y Descargas. Además, el acceso a volúmenes de red y a volúmenes extraíbles está restringido. Por lo tanto, Valet recomienda que sus carpetas de sitios se encuentren fuera de estas ubicaciones protegidas.

Sin embargo, si desea servir sitios desde una de esas ubicaciones, deberá conceder a Nginx "Acceso completo al disco". De lo contrario, puede encontrar errores del servidor u otro comportamiento impredecible de Nginx, especialmente al servir activos estáticos. Normalmente, macOS le pedirá automáticamente que conceda a Nginx acceso completo a estas ubicaciones. O bien, puede hacerlo manualmente mediante `System Preferences` > `Security & Privacy` > `Privacy` y seleccionando `Full Disk Access`. A continuación, habilite cualquier entrada `nginx` en el panel principal de la ventana.
