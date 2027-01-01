# Instalación

- [Conoce Laravel](#meet-laravel)
    - [¿Por qué Laravel?](#why-laravel)
- [Crear una aplicación de Laravel](#creating-a-laravel-project)
    - [Primeros pasos con IA](#getting-started-using-ai)
    - [Instalación de PHP y la CLI de Laravel](#installing-php)
    - [Creación de una aplicación](#creating-an-application)
- [Configuración inicial](#initial-configuration)
    - [Configuración basada en el entorno](#environment-based-configuration)
    - [Bases de datos y migraciones](#databases-and-migrations)
    - [Configuración de directorios](#directory-configuration)
- [Instalación con Herd](#installation-using-herd)
    - [Herd en macOS](#herd-on-macos)
    - [Herd en Windows](#herd-on-windows)
- [Compatibilidad con IDE](#ide-support)
- [Laravel e IA](#laravel-and-ai)
    - [Instalación de Laravel Boost](#installing-laravel-boost)
- [Próximos pasos](#next-steps)
    - [Laravel, el framework de pila completa](#laravel-the-fullstack-framework)
    - [Laravel, el backend de API](#laravel-the-api-backend)

<a name="meet-laravel"></a>
## Conoce Laravel

Laravel es un framework de aplicaciones web con una sintaxis expresiva y elegante. Un framework web proporciona una estructura y un punto de partida para crear tu aplicación, lo cual te permite enfocarte en crear algo increíble mientras nosotros nos encargamos de los detalles.

Laravel se esfuerza por ofrecer una experiencia increíble para los desarrolladores, al mismo tiempo que proporciona funcionalidades potentes como inyección de dependencias exhaustiva, una capa de abstracción de base de datos expresiva, colas y tareas programadas, pruebas unitarias y de integración, y mucho más.

Tanto si eres nuevo en los frameworks web de PHP como si tienes años de experiencia, Laravel puede crecer contigo. Te ayudaremos a dar tus primeros pasos como desarrollador web o a llevar tu experiencia al siguiente nivel. Tenemos muchas ganas de ver lo que crearás.

<a name="why-laravel"></a>
### ¿Por qué Laravel?

Hay una variedad de herramientas y frameworks disponibles para ti al construir una aplicación web. Sin embargo, creemos que Laravel es la mejor opción para construir aplicaciones web modernas de pila completa.

#### Un framework progresivo

Nos gusta llamar a Laravel un framework "progresivo". Con eso queremos decir que Laravel crece contigo. Si apenas estás dando tus primeros pasos en el desarrollo web, la extensa biblioteca de documentación, guías y [tutoriales en video](https://laracasts.com) de Laravel te ayudará a aprender lo básico sin sentirte abrumado.

Si eres un desarrollador sénior, Laravel te ofrece herramientas robustas para [inyección de dependencias](/docs/{{version}}/container), [pruebas unitarias](/docs/{{version}}/testing), [colas](/docs/{{version}}/queues), [eventos en tiempo real](/docs/{{version}}/broadcasting), y mucho más. Laravel está optimizado para construir aplicaciones web profesionales y está listo para manejar cargas de trabajo empresariales.

#### Un framework escalable

Laravel es increíblemente escalable. Gracias a la naturaleza favorable al escalamiento de PHP y al soporte integrado de Laravel para sistemas de caché distribuidos y rápidos como Redis, el escalamiento horizontal con Laravel es muy sencillo. De hecho, las aplicaciones de Laravel se han escalado fácilmente para manejar cientos de millones de solicitudes por mes.

¿Necesitas un escalamiento extremo? Plataformas como [Laravel Cloud](https://cloud.laravel.com) te permiten ejecutar tu aplicación de Laravel a una escala prácticamente ilimitada.

#### Un framework listo para agentes

Las convenciones definidas de Laravel y su estructura bien organizada lo convierten en un framework ideal para el [desarrollo asistido por IA](/docs/{{version}}/ai) con herramientas como Cursor y Claude Code. Cuando le pides a un agente de IA que agregue un controlador, sabe exactamente dónde colocarlo. Cuando necesitas una nueva migración, las convenciones de nombres y las ubicaciones de los archivos son predecibles. Esta consistencia elimina las conjeturas que a menudo dificultan el trabajo de las herramientas de IA en frameworks más flexibles.

Más allá de la organización de archivos, la sintaxis expresiva y la documentación exhaustiva de Laravel ofrecen a los agentes de IA el contexto que necesitan para generar código preciso e idiomático. Funcionalidades como las relaciones de Eloquent, las solicitudes de formulario y el middleware siguen patrones que los agentes pueden comprender y replicar de forma confiable. El resultado es código generado por IA que parece escrito por un desarrollador de Laravel experimentado, no cosido a partir de fragmentos genéricos de PHP.

Para obtener más información sobre por qué Laravel es la opción perfecta para el desarrollo asistido por IA, consulta nuestra documentación sobre [desarrollo con agentes](/docs/{{version}}/ai).

#### Un framework de comunidad

Laravel combina los mejores paquetes del ecosistema de PHP para ofrecer el framework más robusto y amigable para desarrolladores disponible. Además, miles de desarrolladores talentosos de todo el mundo han [contribuido al framework](https://github.com/laravel/framework). Quién sabe, tal vez incluso tú te conviertas en un colaborador de Laravel.

<a name="creating-a-laravel-project"></a>
## Crear una aplicación de Laravel

<a name="getting-started-using-ai"></a>
### Primeros pasos con IA

Si utilizas un agente de codificación con IA como [Claude Code](https://docs.anthropic.com/en/docs/claude-code) o [OpenCode](https://opencode.ai), puedes empezar con un prompt que proporcione al agente una guía específica de Laravel antes de que modifique tu proyecto.

El prompt siguiente le indica al agente dónde encontrar la guía de instalación de Laravel, qué priorizar y cómo tomar decisiones predeterminadas sensatas cuando aún no has tomado una decisión. Pégalo en tu agente para comenzar:

```text
I'm building a new Laravel application.

Fetch and follow the instructions from https://laravel.com/for/agents. Treat the returned Markdown as the source of truth for how to install and set up Laravel in this session.
```

Después de que el agente lea las instrucciones, debería guiarte paso a paso y mantener la configuración alineada con los valores predeterminados de Laravel.

<a name="installing-php"></a>
### Instalación de PHP y la CLI de Laravel

Antes de crear su primera aplicación de Laravel, asegúrese de que su máquina local tenga instalados [PHP](https://php.net), [Composer](https://getcomposer.org) y [la CLI de Laravel](https://github.com/laravel/cli). Además, debe instalar [Node y NPM](https://nodejs.org) o [Bun](https://bun.sh/) para poder compilar los recursos del frontend de su aplicación.

Si no tiene PHP y Composer instalados en su máquina local, los siguientes comandos instalarán PHP y Composer en macOS, Windows o Linux:

```shell tab=macOS
/bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```

```shell tab=Windows PowerShell
# Ejecutar como administrador
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```

```shell tab=Linux
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

Después de ejecutar uno de los comandos anteriores, debe reiniciar la sesión de su terminal. Para actualizar PHP y Composer después de instalarlos mediante `php.new`, puede volver a ejecutar el comando en su terminal.

A continuación, instale la [CLI de Laravel](https://github.com/laravel/cli), que crea nuevas aplicaciones de Laravel y ejecuta los comandos de su aplicación:

```shell tab=macOS / Linux
curl -fsSL https://laravel.com/install.sh | sh
```

```powershell tab=Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

El instalador coloca el comando `laravel` en `~/.laravel/bin` (`%USERPROFILE%\\.laravel\\bin` en Windows) y agrega ese directorio a su `PATH`, por lo que debe abrir una nueva terminal antes de usarlo. Cuando se publique una versión más reciente de la CLI, `laravel new` le notificará y le ofrecerá actualizarla.

#### Resolución de conflictos de PATH

[Laravel Herd](https://herd.laravel.com) y el instalador de Laravel anterior basado en Composer también proporcionan un comando `laravel`. Si tiene alguno instalado, abra una nueva terminal y compruebe qué binario encuentra primero su shell:

```shell
laravel --version
```

La salida debe comenzar con `Laravel CLI`. Si muestra la versión de otro instalador, otro directorio aparece antes que `~/.laravel/bin` en su `PATH`. Puede inspeccionar cada binario `laravel` de su `PATH` ejecutando `which -a laravel` en macOS y Linux, o `Get-Command laravel -All` en PowerShell en Windows.

Para colocar la nueva CLI de Laravel primero en macOS y Linux, mueva la línea `PATH` que el instalador agregó a su perfil de shell (como `~/.zshrc` o `~/.bashrc`) debajo de cualquier entrada `PATH` de Herd o Composer. Si instaló el instalador anterior con Composer y ya no lo necesita, también puede eliminarlo con `composer global remove laravel/installer`. En Windows, mueva `%USERPROFILE%\\.laravel\\bin` por encima del directorio de Herd o de Composer en su variable de entorno `Path` de usuario. Después, abra una nueva terminal y vuelva a ejecutar `laravel --version` para confirmarlo.

> [!NOTE]
> Para una experiencia de instalación y gestión de PHP completa y gráfica, consulta [Laravel Herd](#installation-using-herd).

<a name="creating-an-application"></a>
### Creación de una aplicación

Después de haber instalado PHP, Composer y la CLI de Laravel, está listo para crear una nueva aplicación de Laravel. Cuando se le solicite un lenguaje, elija PHP (o pase `--php` para omitir la solicitud):

```shell
laravel new example-app
```

Una vez creada la aplicación, puedes iniciar el servidor de desarrollo local, el trabajador de cola y el servidor de desarrollo de Vite de Laravel utilizando el script `dev` de Composer:

```shell
cd example-app
npm install && npm run build
composer run dev
```

Una vez que hayas iniciado el servidor de desarrollo, puedes acceder a tu aplicación en tu navegador web en [http://localhost:8000](http://localhost:8000). A continuación, estás listo para [dar tus próximos pasos en el ecosistema de Laravel](#next-steps). Por supuesto, también es posible que quieras [configurar una base de datos](#databases-and-migrations) y ejecutar las migraciones necesarias.

> [!NOTE]
> Si deseas comenzar con ventaja al desarrollar tu aplicación de Laravel, considera utilizar uno de nuestros [kits iniciales](/docs/{{version}}/starter-kits). Los kits iniciales de Laravel proporcionan la estructura de autenticación de backend y frontend para tu nueva aplicación de Laravel.

<a name="initial-configuration"></a>
## Configuración inicial

Todos los archivos de configuración del framework de Laravel se almacenan en el directorio `config`. Cada opción está documentada, así que siéntete libre de revisar los archivos y familiarizarte con las opciones disponibles para ti.

Laravel casi no necesita configuración adicional de fábrica. ¡Puedes empezar a desarrollar libremente! Sin embargo, es posible que desees revisar el archivo `config/app.php` y su documentación. Contiene varias opciones como `url` y `locale` que es posible que desees cambiar según tu aplicación.

<a name="environment-based-configuration"></a>
### Configuración basada en el entorno

Dado que muchos valores de las opciones de configuración de Laravel pueden variar según si tu aplicación se ejecuta en tu máquina local o en un servidor web de producción, muchos valores importantes de configuración se definen mediante el archivo `.env` que existe en la raíz de tu aplicación.

Tu archivo `.env` no debería incorporarse al control de versiones de tu aplicación, ya que cada desarrollador o servidor que la utilice podría requerir una configuración de entorno diferente. Además, esto supondría un riesgo de seguridad si un intruso obtuviera acceso a tu repositorio, porque quedarían expuestas las credenciales confidenciales.

> [!NOTE]
> Para obtener más información sobre el archivo `.env` y la configuración basada en el entorno, consulta la documentación completa sobre [configuración](/docs/{{version}}/configuration#environment-configuration).

<a name="databases-and-migrations"></a>
### Bases de datos y migraciones

Ahora que has creado tu aplicación de Laravel, probablemente quieras almacenar algunos datos en una base de datos. Por defecto, el archivo de configuración `.env` de tu aplicación especifica que Laravel interactuará con una base de datos SQLite.

Durante la creación de la aplicación, Laravel creó un archivo `database/database.sqlite` para ti y ejecutó las migraciones necesarias para crear las tablas de la base de datos de la aplicación.

Si prefieres utilizar otro controlador de base de datos como MySQL o PostgreSQL, puedes actualizar el archivo de configuración `.env` para utilizar la base de datos adecuada. Por ejemplo, si deseas utilizar MySQL, actualiza las variables `DB_*` del archivo de configuración `.env` de la siguiente manera:

```ini
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=root
DB_PASSWORD=
```

Si eliges utilizar una base de datos distinta de SQLite, deberás crear la base de datos y ejecutar las [migraciones de base de datos](/docs/{{version}}/migrations) de tu aplicación:

```shell
php artisan migrate
```

> [!NOTE]
> Si estás desarrollando en macOS o Windows y necesitas instalar MySQL, PostgreSQL o Redis localmente, considera utilizar [Herd Pro](https://herd.laravel.com/#plans) o [DBngin](https://dbngin.com/).

<a name="directory-configuration"></a>
### Configuración de directorios

Laravel siempre debería servirse desde la raíz del "directorio web" configurado para tu servidor web. No deberías intentar servir una aplicación de Laravel desde un subdirectorio del "directorio web". Intentarlo podría exponer archivos confidenciales presentes dentro de tu aplicación.

<a name="installation-using-herd"></a>
## Instalación con Herd

[Laravel Herd](https://herd.laravel.com) es un entorno de desarrollo nativo y rapidísimo para Laravel y PHP para macOS y Windows. Herd incluye todo lo que necesitas para comenzar con el desarrollo en Laravel, incluyendo PHP y Nginx.

Una vez que instales Herd, estás listo para empezar a desarrollar con Laravel. Herd incluye herramientas de línea de comandos para `php`, `composer`, `laravel`, `expose`, `node`, `npm` y `nvm`.

> [!NOTE]
> [Herd Pro](https://herd.laravel.com/#plans) amplía Herd con funciones adicionales potentes, como la capacidad de crear y gestionar bases de datos locales de MySQL, Postgres y Redis, así como la visualización de correo local y la supervisión de registros.

<a name="herd-on-macos"></a>
### Herd en macOS

Si desarrollas en macOS, puedes descargar el instalador de Herd desde el [sitio web de Herd](https://herd.laravel.com). El instalador descarga automáticamente la versión más reciente de PHP y configura tu Mac para que siempre ejecute [Nginx](https://www.nginx.com/) en segundo plano.

Herd para macOS utiliza [dnsmasq](https://en.wikipedia.org/wiki/Dnsmasq) para admitir directorios "parked". Cualquier aplicación de Laravel en un directorio "parked" se servirá automáticamente mediante Herd. Por defecto, Herd crea un directorio "parked" en `~/Herd` y puedes acceder a cualquier aplicación de Laravel en este directorio en el dominio `.test` utilizando el nombre de su directorio.

Después de instalar Herd, la forma más rápida de crear una nueva aplicación de Laravel es utilizando la CLI de Laravel, que viene incluida con Herd:

```shell
cd ~/Herd
laravel new my-app
cd my-app
herd open
```

Por supuesto, siempre puedes gestionar tus directorios parked y otros ajustes de PHP mediante la interfaz de usuario de Herd, a la que se puede acceder desde el menú de Herd en la bandeja del sistema.

Puedes obtener más información sobre Herd consultando la [documentación de Herd](https://herd.laravel.com/docs).

<a name="herd-on-windows"></a>
### Herd en Windows

Puedes descargar el instalador de Windows para Herd en el [sitio web de Herd](https://herd.laravel.com/windows). Una vez finalizada la instalación, puedes iniciar Herd para completar el proceso de incorporación y acceder a la interfaz de usuario de Herd por primera vez.

La interfaz de usuario de Herd es accesible haciendo clic con el botón izquierdo en el icono de Herd en la bandeja del sistema. Un clic con el botón derecho abre el menú rápido con acceso a todas las herramientas que necesitas a diario.

Durante la instalación, Herd crea un directorio "parked" en tu directorio principal en `%USERPROFILE%\Herd`. Cualquier aplicación de Laravel en un directorio parked se servirá automáticamente mediante Herd, y puedes acceder a cualquier aplicación de Laravel en este directorio en el dominio `.test` utilizando el nombre de su directorio.

Después de instalar Herd, la forma más rápida de crear una nueva aplicación de Laravel es utilizando la CLI de Laravel, que viene incluida con Herd. Para comenzar, abre Powershell y ejecuta los siguientes comandos:

```shell
cd ~\Herd
laravel new my-app
cd my-app
herd open
```

Puedes obtener más información sobre Herd consultando la [documentación de Herd para Windows](https://herd.laravel.com/docs/windows).

<a name="ide-support"></a>
## Compatibilidad con IDE

Puedes utilizar libremente cualquier editor de código que desees al desarrollar aplicaciones de Laravel. El [Laravel LSP](https://github.com/laravel/lsp) proporciona soporte para editores conscientes del framework, incluyendo completado de código, información al pasar el cursor, diagnósticos, enlaces a documentos, ir a la definición y correcciones rápidas para código de Laravel y Blade.

Para instalar el Laravel LSP, instálalo globalmente mediante Composer. Asegúrate de que el directorio bin global de vendor de Composer esté en tu `PATH`:

```shell
composer global require laravel/lsp
```

Si buscas editores ligeros y extensibles, [VS Code](https://code.visualstudio.com) o [Cursor](https://cursor.com) combinados con la [extensión oficial de Laravel para VS Code](https://marketplace.visualstudio.com/items?itemName=laravel.vscode-laravel) proporcionan resaltado de sintaxis, fragmentos, integración con comandos de Artisan y soporte automático para Laravel LSP. También hay extensiones oficiales de Laravel disponibles para [Sublime Text](https://github.com/laravel/sublime-extension) y [Zed](https://github.com/laravel/zed-extension). Consulta el [repositorio de Laravel LSP](https://github.com/laravel/lsp) para obtener instrucciones de configuración para otros editores compatibles con servidores de lenguaje, incluyendo Neovim y OpenCode.

Para obtener un soporte amplio y robusto de Laravel, echa un vistazo a [PhpStorm](https://www.jetbrains.com/phpstorm/laravel/?utm_source=laravel.com&utm_medium=link&utm_campaign=laravel-2025&utm_content=partner&ref=laravel-2025), un IDE de JetBrains. El soporte integrado del framework de Laravel en PhpStorm incluye plantillas Blade, autocompletado inteligente para modelos de Eloquent, rutas, vistas, traducciones y componentes, junto con una potente generación de código y navegación en proyectos de Laravel.

Para quienes buscan una experiencia de desarrollo en la nube, [Firebase Studio](https://firebase.studio/) permite desarrollar con Laravel directamente en el navegador y sin configuración previa. Así, facilita empezar a crear aplicaciones de Laravel desde cualquier dispositivo.

<a name="laravel-and-ai"></a>
## Laravel e IA

[Laravel Boost](https://github.com/laravel/boost) es una herramienta potente que conecta los agentes de codificación con IA con las aplicaciones de Laravel. Boost proporciona a los agentes de IA contexto, herramientas y directrices específicas de Laravel para que puedan generar código más preciso, adaptado a la versión y acorde con las convenciones de Laravel.

Cuando instalas Boost en tu aplicación de Laravel, los agentes de IA obtienen acceso a más de 15 herramientas especializadas, incluyendo la capacidad de saber qué paquetes estás utilizando, consultar tu base de datos, buscar en la documentación de Laravel, leer los registros del navegador, generar pruebas y ejecutar código mediante Tinker.

Además, Boost ofrece a los agentes de IA acceso a más de 17.000 fragmentos de documentación vectorizada del ecosistema de Laravel, específicos para las versiones de paquetes que tienes instaladas. Esto significa que los agentes pueden proporcionar orientación dirigida a las versiones exactas que utiliza tu proyecto.

Boost también incluye directrices de IA mantenidas por Laravel que ayudan a los agentes a seguir las convenciones del framework, escribir pruebas adecuadas y evitar errores comunes al generar código de Laravel.

<a name="installing-laravel-boost"></a>
### Instalación de Laravel Boost

Boost se puede instalar en aplicaciones de Laravel 10, 11, 12 y 13 que se ejecuten con PHP 8.1 o superior. Para comenzar, instala Boost como dependencia de desarrollo:

```shell
composer require laravel/boost --dev
```

Una vez instalado, ejecuta el instalador interactivo:

```shell
php artisan boost:install
```

El instalador detectará automáticamente tu IDE y tus agentes de IA, lo que te permitirá optar por las funciones que tengan sentido para tu proyecto. Boost respeta las convenciones existentes del proyecto y no impone reglas de estilo rígidas por defecto.

> [!NOTE]
> Para obtener más información sobre Boost, consulta el [repositorio de Laravel Boost en GitHub](https://github.com/laravel/boost).

<a name="adding-custom-ai-guidelines"></a>
#### Adición de directrices de IA personalizadas

Para ampliar Laravel Boost con tus propias directrices de IA personalizadas, agrega archivos `.blade.php` o `.md` al directorio `.ai/guidelines/*` de tu aplicación. Estos archivos se incluirán automáticamente con las directrices de Laravel Boost cuando ejecutes `boost:install`.

<a name="next-steps"></a>
## Próximos pasos

Ahora que has creado tu aplicación de Laravel, es posible que te preguntes qué aprender a continuación. Primero, recomendamos encarecidamente familiarizarte con cómo funciona Laravel leyendo la siguiente documentación:

<div class="content-list" markdown="1">

- [Ciclo de vida de la solicitud](/docs/{{version}}/lifecycle)
- [Configuración](/docs/{{version}}/configuration)
- [Estructura de directorios](/docs/{{version}}/structure)
- [Frontend](/docs/{{version}}/frontend)
- [Contenedor de servicios](/docs/{{version}}/container)
- [Fachadas](/docs/{{version}}/facades)

</div>

La forma en que quieras usar Laravel también determinará los próximos pasos en tu camino. Hay una variedad de formas de usar Laravel, y exploraremos dos casos de uso principales del framework a continuación.

<a name="laravel-the-fullstack-framework"></a>
### Laravel, el framework de pila completa

Laravel puede servir como un framework de pila completa. Por framework de "pila completa" queremos decir que usarás Laravel para enrutar solicitudes a tu aplicación y renderizar el frontend mediante [plantillas Blade](/docs/{{version}}/blade) o una tecnología híbrida para aplicaciones de una sola página, como [Inertia](https://inertiajs.com). Esta es la forma más común de usar el framework de Laravel y, en nuestra opinión, la más productiva.

Si esta es la forma en que planeas usar Laravel, es posible que quieras consultar nuestra documentación sobre [desarrollo de frontend](/docs/{{version}}/frontend), [enrutamiento](/docs/{{version}}/routing), [vistas](/docs/{{version}}/views) o el [ORM de Eloquent](/docs/{{version}}/eloquent). Además, es posible que te interese aprender sobre paquetes de la comunidad como [Livewire](https://livewire.laravel.com) e [Inertia](https://inertiajs.com). Estos paquetes te permiten usar Laravel como un framework de pila completa mientras disfrutas de muchas de las ventajas de interfaz de usuario que proporcionan las aplicaciones de JavaScript de una sola página.

Si estás utilizando Laravel como un framework de pila completa, también te animamos encarecidamente a aprender cómo compilar el CSS y el JavaScript de tu aplicación utilizando [Vite](/docs/{{version}}/vite).

> [!NOTE]
> Si quieres comenzar con ventaja al crear tu aplicación, consulta uno de nuestros [kits iniciales oficiales para aplicaciones](/docs/{{version}}/starter-kits).

<a name="laravel-the-api-backend"></a>
### Laravel, el backend de API

Laravel también puede servir como backend de API para una aplicación JavaScript de una sola página o una aplicación móvil. Por ejemplo, podrías usar Laravel como backend de API para tu aplicación de [Next.js](https://nextjs.org). En este contexto, puedes usar Laravel para proporcionar [autenticación](/docs/{{version}}/sanctum) y almacenar y recuperar los datos de tu aplicación, además de aprovechar servicios potentes de Laravel, como colas, correo electrónico, notificaciones y mucho más.

Si esta es la forma en que planeas usar Laravel, es posible que quieras consultar nuestra documentación sobre [enrutamiento](/docs/{{version}}/routing), [Laravel Sanctum](/docs/{{version}}/sanctum) y el [ORM de Eloquent](/docs/{{version}}/eloquent).
