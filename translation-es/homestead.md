# Laravel Homestead

- [Introducción](#introduction)
- [Instalación y configuración](#installation-and-setup)
    - [Primeros pasos](#first-steps)
    - [Configuración de Homestead](#configuring-homestead)
    - [Configuración de sitios Nginx](#configuring-nginx-sites)
    - [Configuración de servicios](#configuring-services)
    - [Iniciar la caja de Vagrant](#launching-the-vagrant-box)
    - [Instalación por proyecto](#per-project-installation)
    - [Instalación de funciones opcionales](#installing-optional-features)
    - [Alias](#aliases)
- [Actualización de Homestead](#updating-homestead)
- [Uso diario](#daily-usage)
    - [Conexión mediante SSH](#connecting-via-ssh)
    - [Agregar sitios adicionales](#adding-additional-sites)
    - [Variables de entorno](#environment-variables)
    - [Puertos](#ports)
    - [Versiones de PHP](#php-versions)
    - [Conexión a bases de datos](#connecting-to-databases)
    - [Copias de seguridad de bases de datos](#database-backups)
    - [Configuración de horarios cron](#configuring-cron-schedules)
    - [Configuración de Mailpit](#configuring-mailpit)
    - [Configuración de Minio](#configuring-minio)
    - [Laravel Dusk](#laravel-dusk)
    - [Compartir tu entorno](#sharing-your-environment)
- [Depuración y generación de perfiles](#debugging-and-profiling)
    - [Depuración de solicitudes web con Xdebug](#debugging-web-requests)
    - [Depuración de aplicaciones CLI](#debugging-cli-applications)
    - [Generación de perfiles de aplicaciones con Blackfire](#profiling-applications-with-blackfire)
- [Interfaces de red](#network-interfaces)
- [Extensión de Homestead](#extending-homestead)
- [Configuración específica del proveedor](#provider-specific-settings)
    - [VirtualBox](#provider-specific-virtualbox)

<a name="introduction"></a>
## Introducción

> [!WARNING]
> Laravel Homestead es un paquete heredado que ya no se mantiene activamente. [Laravel Sail](/docs/{{version}}/sail) puede utilizarse como una alternativa moderna.

Laravel se esfuerza por hacer que toda la experiencia de desarrollo en PHP sea agradable, incluido tu entorno de desarrollo local. [Laravel Homestead](https://github.com/laravel/homestead) es una caja oficial de Vagrant preparada previamente que te proporciona un entorno de desarrollo maravilloso sin necesidad de instalar PHP, un servidor web ni ningún otro software de servidor en tu máquina local.

[Vagrant](https://www.vagrantup.com) ofrece una forma sencilla y elegante de gestionar y aprovisionar máquinas virtuales. Las cajas de Vagrant son completamente desechables. Si algo sale mal, ¡puedes destruir y volver a crear la caja en minutos!

Homestead funciona en cualquier sistema Windows, macOS o Linux e incluye Nginx, PHP, MySQL, PostgreSQL, Redis, Memcached, Node y todo el demás software que necesitas para desarrollar aplicaciones Laravel increíbles.

> [!WARNING]
> Si utilizas Windows, es posible que necesites habilitar la virtualización por hardware (VT-x). Por lo general, se puede habilitar a través de tu BIOS. Si utilizas Hyper-V en un sistema UEFI, es posible que además necesites deshabilitar Hyper-V para poder acceder a VT-x.

<a name="included-software"></a>
### Software incluido

<style>
    #software-list > ul {
        column-count: 2; -moz-column-count: 2; -webkit-column-count: 2;
        column-gap: 5em; -moz-column-gap: 5em; -webkit-column-gap: 5em;
        line-height: 1.9;
    }
</style>

<div id="software-list" markdown="1">

- Ubuntu 22.04
- Git
- PHP 8.3
- PHP 8.2
- PHP 8.1
- PHP 8.0
- PHP 7.4
- PHP 7.3
- PHP 7.2
- PHP 7.1
- PHP 7.0
- PHP 5.6
- Nginx
- MySQL 8.0
- lmm
- Sqlite3
- PostgreSQL 15
- Composer
- Docker
- Node (con Yarn, Bower, Grunt y Gulp)
- Redis
- Memcached
- Beanstalkd
- Mailpit
- avahi
- ngrok
- Xdebug
- XHProf / Tideways / XHGui
- wp-cli

</div>

<a name="optional-software"></a>
### Software opcional

<style>
    #software-list > ul {
        column-count: 2; -moz-column-count: 2; -webkit-column-count: 2;
        column-gap: 5em; -moz-column-gap: 5em; -webkit-column-gap: 5em;
        line-height: 1.9;
    }
</style>

<div id="software-list" markdown="1">

- Apache
- Blackfire
- Cassandra
- Chronograf
- CouchDB
- Crystal & Lucky Framework
- Elasticsearch
- EventStoreDB
- Flyway
- Gearman
- Go
- Grafana
- InfluxDB
- Logstash
- MariaDB
- Meilisearch
- MinIO
- MongoDB
- Neo4j
- Oh My Zsh
- Open Resty
- PM2
- Python
- R
- RabbitMQ
- Rust
- RVM (Ruby Version Manager)
- Solr
- TimescaleDB
- Trader <small>(extensión de PHP)</small>
- Webdriver y utilidades de Laravel Dusk

</div>

<a name="installation-and-setup"></a>
## Instalación y configuración

<a name="first-steps"></a>
### Primeros pasos

Antes de iniciar tu entorno Homestead, debes instalar [Vagrant](https://developer.hashicorp.com/vagrant/downloads) así como uno de los siguientes proveedores compatibles:

- [VirtualBox 6.1.x](https://www.virtualbox.org/wiki/Download_Old_Builds_6_1)
- [Parallels](https://www.parallels.com/products/desktop/)

Todos estos paquetes de software proporcionan instaladores visuales fáciles de usar para todos los sistemas operativos populares.

Para utilizar el proveedor Parallels, deberás instalar el [complemento de Vagrant para Parallels](https://github.com/Parallels/vagrant-parallels). Es gratuito.

<a name="installing-homestead"></a>
#### Instalación de Homestead

Puedes instalar Homestead clonando el repositorio de Homestead en tu máquina anfitriona. Considera clonar el repositorio en una carpeta `Homestead` dentro de tu directorio «home», ya que la máquina virtual de Homestead servirá como anfitrión de todas tus aplicaciones Laravel. A lo largo de esta documentación, nos referiremos a este directorio como tu «directorio de Homestead»:

```shell
git clone https://github.com/laravel/homestead.git ~/Homestead
```

Después de clonar el repositorio de Laravel Homestead, debes cambiar a la rama `release`. Esta rama siempre contiene la última versión estable de Homestead:

```shell
cd ~/Homestead

git checkout release
```

A continuación, ejecuta el comando `bash init.sh` desde el directorio de Homestead para crear el archivo de configuración `Homestead.yaml`. El archivo `Homestead.yaml` es donde configurarás todos los ajustes de tu instalación de Homestead. Este archivo se colocará en el directorio de Homestead:

```shell
# macOS / Linux...
bash init.sh

# Windows...
init.bat
```

<a name="configuring-homestead"></a>
### Configuración de Homestead

<a name="setting-your-provider"></a>
#### Configuración de tu proveedor

La clave `provider` en tu archivo `Homestead.yaml` indica qué proveedor de Vagrant debe utilizarse: `virtualbox` o `parallels`:

    provider: virtualbox

> [!WARNING]
> Si utilizas Apple Silicon, el proveedor Parallels es necesario.

<a name="configuring-shared-folders"></a>
#### Configuración de carpetas compartidas

La propiedad `folders` del archivo `Homestead.yaml` enumera todas las carpetas que deseas compartir con tu entorno Homestead. Cuando cambien los archivos dentro de estas carpetas, se mantendrán sincronizados entre tu máquina local y el entorno virtual de Homestead. Puedes configurar tantas carpetas compartidas como sea necesario:

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
```

> [!WARNING]
> Los usuarios de Windows no deben utilizar la sintaxis de ruta `~/`; en su lugar, deben utilizar la ruta completa de su proyecto, como `C:\Users\user\Code\project1`.

Siempre debes asignar aplicaciones individuales a su propia asignación de carpeta en lugar de asignar un único directorio grande que contenga todas tus aplicaciones. Cuando asignas una carpeta, la máquina virtual debe llevar un registro de toda la E/S de disco de *cada* archivo de la carpeta. Es posible que experimentes un rendimiento reducido si tienes un gran número de archivos en una carpeta:

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
    - map: ~/code/project2
      to: /home/vagrant/project2
```

> [!WARNING]
> Nunca debes montar `.` (el directorio actual) cuando utilizas Homestead. Esto hace que Vagrant no asigne la carpeta actual a `/vagrant` y romperá las funciones opcionales y provocará resultados inesperados durante el aprovisionamiento.

Para habilitar [NFS](https://developer.hashicorp.com/vagrant/docs/synced-folders/nfs), puedes agregar una opción `type` a tu asignación de carpeta:

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
      type: "nfs"
```

> [!WARNING]
> Cuando utilizas NFS en Windows, deberías considerar instalar el complemento [vagrant-winnfsd](https://github.com/winnfsd/vagrant-winnfsd). Este complemento mantendrá los permisos correctos de usuario/grupo para los archivos y directorios dentro de la máquina virtual de Homestead.

También puedes pasar cualquier opción compatible con las [Carpetas sincronizadas](https://developer.hashicorp.com/vagrant/docs/synced-folders/basic_usage) de Vagrant enumerándolas bajo la clave `options`:

```yaml
folders:
    - map: ~/code/project1
      to: /home/vagrant/project1
      type: "rsync"
      options:
          rsync__args: ["--verbose", "--archive", "--delete", "-zz"]
          rsync__exclude: ["node_modules"]
```

<a name="configuring-nginx-sites"></a>
### Configuración de sitios Nginx

¿No estás familiarizado con Nginx? No hay problema. La propiedad `sites` de tu archivo `Homestead.yaml` te permite asignar fácilmente un «dominio» a una carpeta de tu entorno Homestead. En el archivo `Homestead.yaml` se incluye una configuración de sitio de ejemplo. Nuevamente, puedes agregar tantos sitios a tu entorno Homestead como sea necesario. Homestead puede servir como un entorno virtualizado conveniente para cada aplicación Laravel en la que estés trabajando:

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
```

Si cambias la propiedad `sites` después de aprovisionar la máquina virtual de Homestead, debes ejecutar el comando `vagrant reload --provision` en tu terminal para actualizar la configuración de Nginx en la máquina virtual.

> [!WARNING]
> Los scripts de Homestead están diseñados para ser lo más idempotentes posible. Sin embargo, si experimentas problemas durante el aprovisionamiento, debes destruir y reconstruir la máquina ejecutando el comando `vagrant destroy && vagrant up`.

<a name="hostname-resolution"></a>
#### Resolución de nombres de host

Homestead publica nombres de host utilizando `mDNS` para la resolución automática de hosts. Si configuras `hostname: homestead` en tu archivo `Homestead.yaml`, el host estará disponible en `homestead.local`. macOS, iOS y las distribuciones de escritorio de Linux incluyen compatibilidad con `mDNS` de forma predeterminada. Si utilizas Windows, debes instalar [Bonjour Print Services para Windows](https://support.apple.com/kb/DL999?viewlocale=en_US&locale=en_US).

El uso de nombres de host automáticos funciona mejor para las [instalaciones por proyecto](#per-project-installation) de Homestead. Si alojas varios sitios en una sola instancia de Homestead, puedes agregar los «dominios» de tus sitios web al archivo `hosts` de tu máquina. El archivo `hosts` redirigirá las solicitudes de tus sitios de Homestead a tu máquina virtual de Homestead. En macOS y Linux, este archivo se encuentra en `/etc/hosts`. En Windows, se encuentra en `C:\Windows\System32\drivers\etc\hosts`. Las líneas que agregues a este archivo tendrán el siguiente aspecto:

```text
192.168.56.56  homestead.test
```

Asegúrate de que la dirección IP indicada sea la configurada en tu archivo `Homestead.yaml`. Una vez que hayas agregado el dominio a tu archivo `hosts` e iniciado la caja de Vagrant, podrás acceder al sitio a través de tu navegador web:

```shell
http://homestead.test
```

<a name="configuring-services"></a>
### Configuración de servicios

Homestead inicia varios servicios de forma predeterminada; sin embargo, puedes personalizar qué servicios se habilitan o deshabilitan durante el aprovisionamiento. Por ejemplo, puedes habilitar PostgreSQL y deshabilitar MySQL modificando la opción `services` dentro de tu archivo `Homestead.yaml`:

```yaml
services:
    - enabled:
        - "postgresql"
    - disabled:
        - "mysql"
```

Los servicios especificados se iniciarán o detendrán según su orden en las directivas `enabled` y `disabled`.

<a name="launching-the-vagrant-box"></a>
### Iniciar la caja de Vagrant

Una vez que hayas editado `Homestead.yaml` a tu gusto, ejecuta el comando `vagrant up` desde tu directorio de Homestead. Vagrant iniciará la máquina virtual y configurará automáticamente tus carpetas compartidas y sitios Nginx.

Para destruir la máquina, puedes utilizar el comando `vagrant destroy`.

<a name="per-project-installation"></a>
### Instalación por proyecto

En lugar de instalar Homestead globalmente y compartir la misma máquina virtual de Homestead entre todos tus proyectos, puedes configurar una instancia de Homestead para cada proyecto que gestiones. Instalar Homestead por proyecto puede ser beneficioso si deseas incluir un `Vagrantfile` con tu proyecto, lo que permite a otras personas que trabajan en el proyecto ejecutar `vagrant up` inmediatamente después de clonar el repositorio del proyecto.

Puedes instalar Homestead en tu proyecto utilizando el gestor de paquetes Composer:

```shell
composer require laravel/homestead --dev
```

Una vez instalado Homestead, invoca el comando `make` de Homestead para generar el `Vagrantfile` y el archivo `Homestead.yaml` de tu proyecto. Estos archivos se colocarán en la raíz de tu proyecto. El comando `make` configurará automáticamente las directivas `sites` y `folders` en el archivo `Homestead.yaml`:

```shell
# macOS / Linux...
php vendor/bin/homestead make

# Windows...
vendor\\bin\\homestead make
```

A continuación, ejecuta el comando `vagrant up` en tu terminal y accede a tu proyecto en `http://homestead.test` en tu navegador. Recuerda que aún deberás agregar una entrada en el archivo `/etc/hosts` para `homestead.test` o el dominio de tu elección si no utilizas la [resolución de nombres de host](#hostname-resolution) automática.

<a name="installing-optional-features"></a>
### Instalación de funciones opcionales

El software opcional se instala utilizando la opción `features` dentro de tu archivo `Homestead.yaml`. La mayoría de las funciones se pueden habilitar o deshabilitar con un valor booleano, mientras que algunas funciones permiten múltiples opciones de configuración:

```yaml
features:
    - blackfire:
        server_id: "server_id"
        server_token: "server_value"
        client_id: "client_id"
        client_token: "client_value"
    - cassandra: true
    - chronograf: true
    - couchdb: true
    - crystal: true
    - dragonflydb: true
    - elasticsearch:
        version: 7.9.0
    - eventstore: true
        version: 21.2.0
    - flyway: true
    - gearman: true
    - golang: true
    - grafana: true
    - influxdb: true
    - logstash: true
    - mariadb: true
    - meilisearch: true
    - minio: true
    - mongodb: true
    - neo4j: true
    - ohmyzsh: true
    - openresty: true
    - pm2: true
    - python: true
    - r-base: true
    - rabbitmq: true
    - rustc: true
    - rvm: true
    - solr: true
    - timescaledb: true
    - trader: true
    - webdriver: true
```

<a name="elasticsearch"></a>
#### Elasticsearch

Puedes especificar una versión compatible de Elasticsearch, que debe ser un número de versión exacto (major.minor.patch). La instalación predeterminada creará un clúster llamado 'homestead'. Nunca deberías darle a Elasticsearch más de la mitad de la memoria del sistema operativo, así que asegúrate de que tu máquina virtual de Homestead tenga al menos el doble de la asignación de Elasticsearch.

> [!NOTE]
> Consulta la [documentación de Elasticsearch](https://www.elastic.co/guide/en/elasticsearch/reference/current) para saber cómo personalizar tu configuración.

<a name="mariadb"></a>
#### MariaDB

Habilitar MariaDB eliminará MySQL e instalará MariaDB. Tu aplicación debe utilizar el controlador de base de datos `mariadb` en lugar de `mysql`: ambos se conectarán, pero solo el controlador `mariadb` emite SQL específico de MariaDB, como las consultas de distancia vectorial.

<a name="mongodb"></a>
#### MongoDB

La instalación predeterminada de MongoDB establecerá el nombre de usuario de la base de datos en `homestead` y la contraseña correspondiente en `secret`.

<a name="neo4j"></a>
#### Neo4j

La instalación predeterminada de Neo4j establecerá el nombre de usuario de la base de datos en `homestead` y la contraseña correspondiente en `secret`. Para acceder al navegador de Neo4j, visita `http://homestead.test:7474` a través de tu navegador web. Los puertos `7687` (Bolt), `7474` (HTTP) y `7473` (HTTPS) están listos para atender las solicitudes del cliente de Neo4j.

<a name="aliases"></a>
### Alias

Puedes agregar alias de Bash a tu máquina virtual de Homestead modificando el archivo `aliases` dentro de tu directorio de Homestead:

```shell
alias c='clear'
alias ..='cd ..'
```

Después de actualizar el archivo `aliases`, debes re-aprovisionar la máquina virtual de Homestead utilizando el comando `vagrant reload --provision`. Esto garantizará que tus nuevos alias estén disponibles en la máquina.

<a name="updating-homestead"></a>
## Actualización de Homestead

Antes de comenzar a actualizar Homestead, debes asegurarte de haber eliminado tu máquina virtual actual ejecutando el siguiente comando en tu directorio de Homestead:

```shell
vagrant destroy
```

A continuación, debes actualizar el código fuente de Homestead. Si clonaste el repositorio, puedes ejecutar los siguientes comandos en la ubicación donde clonaste originalmente el repositorio:

```shell
git fetch

git pull origin release
```

Estos comandos descargan el código más reciente de Homestead desde el repositorio de GitHub, obtienen las etiquetas más recientes y luego cambian a la última versión etiquetada. Puedes encontrar la última versión estable en la [página de versiones de GitHub](https://github.com/laravel/homestead/releases) de Homestead.

Si has instalado Homestead a través del archivo `composer.json` de tu proyecto, debes asegurarte de que tu archivo `composer.json` contenga `"laravel/homestead": "^12"` y actualizar tus dependencias:

```shell
composer update
```

A continuación, debes actualizar la caja de Vagrant utilizando el comando `vagrant box update`:

```shell
vagrant box update
```

Después de actualizar la caja de Vagrant, debes ejecutar el comando `bash init.sh` desde el directorio de Homestead para actualizar los archivos de configuración adicionales de Homestead. Se te preguntará si deseas sobrescribir tus archivos existentes `Homestead.yaml`, `after.sh` y `aliases`:

```shell
# macOS / Linux...
bash init.sh

# Windows...
init.bat
```

Finalmente, deberás regenerar tu máquina virtual de Homestead para utilizar la instalación más reciente de Vagrant:

```shell
vagrant up
```

<a name="daily-usage"></a>
## Uso diario

<a name="connecting-via-ssh"></a>
### Conexión mediante SSH

Puedes conectarte mediante SSH a tu máquina virtual ejecutando el comando de terminal `vagrant ssh` desde tu directorio de Homestead.

<a name="adding-additional-sites"></a>
### Agregar sitios adicionales

Una vez que tu entorno Homestead esté aprovisionado y en funcionamiento, es posible que desees agregar sitios Nginx adicionales para tus otros proyectos de Laravel. Puedes ejecutar tantos proyectos de Laravel como desees en un único entorno Homestead. Para agregar un sitio adicional, agrega el sitio a tu archivo `Homestead.yaml`:

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
    - map: another.test
      to: /home/vagrant/project2/public
```

> [!WARNING]
> Debes asegurarte de haber configurado una [asignación de carpeta](#configuring-shared-folders) para el directorio del proyecto antes de agregar el sitio.

Si Vagrant no gestiona automáticamente tu archivo «hosts», es posible que también necesites agregar el nuevo sitio a ese archivo. En macOS y Linux, este archivo se encuentra en `/etc/hosts`. En Windows, se encuentra en `C:\Windows\System32\drivers\etc\hosts`:

```text
192.168.56.56  homestead.test
192.168.56.56  another.test
```

Una vez agregado el sitio, ejecuta el comando de terminal `vagrant reload --provision` desde tu directorio de Homestead.

<a name="site-types"></a>
#### Tipos de sitio

Homestead admite varios «tipos» de sitios que te permiten ejecutar fácilmente proyectos que no están basados en Laravel. Por ejemplo, podemos agregar fácilmente una aplicación Statamic a Homestead utilizando el tipo de sitio `statamic`:

```yaml
sites:
    - map: statamic.test
      to: /home/vagrant/my-symfony-project/web
      type: "statamic"
```

Los tipos de sitio disponibles son: `apache`, `apache-proxy`, `apigility`, `expressive`, `laravel` (el predeterminado), `proxy` (para nginx), `silverstripe`, `statamic`, `symfony2`, `symfony4` y `zf`.

<a name="site-parameters"></a>
#### Parámetros del sitio

Puedes agregar valores adicionales de `fastcgi_param` de Nginx a tu sitio mediante la directiva de sitio `params`:

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      params:
          - key: FOO
            value: BAR
```

<a name="environment-variables"></a>
### Variables de entorno

Puedes definir variables de entorno globales agregándolas a tu archivo `Homestead.yaml`:

```yaml
variables:
    - key: APP_ENV
      value: local
    - key: FOO
      value: bar
```

Después de actualizar el archivo `Homestead.yaml`, asegúrate de re-aprovisionar la máquina ejecutando el comando `vagrant reload --provision`. Esto actualizará la configuración de PHP-FPM para todas las versiones de PHP instaladas y también actualizará el entorno para el usuario `vagrant`.

<a name="ports"></a>
### Puertos

De forma predeterminada, los siguientes puertos se reenvían a tu entorno Homestead:

<div class="content-list" markdown="1">

- **HTTP:** 8000 &rarr; Se reenvía a 80
- **HTTPS:** 44300 &rarr; Se reenvía a 443

</div>

<a name="forwarding-additional-ports"></a>
#### Reenvío de puertos adicionales

Si lo deseas, puedes reenviar puertos adicionales a la caja de Vagrant definiendo una entrada de configuración `ports` dentro de tu archivo `Homestead.yaml`. Después de actualizar el archivo `Homestead.yaml`, asegúrate de re-aprovisionar la máquina ejecutando el comando `vagrant reload --provision`:

```yaml
ports:
    - send: 50000
      to: 5000
    - send: 7777
      to: 777
      protocol: udp
```

A continuación se muestra una lista de puertos adicionales de servicios de Homestead que es posible que desees asignar desde tu máquina anfitriona a tu caja de Vagrant:

<div class="content-list" markdown="1">

- **SSH:** 2222 &rarr; A 22
- **Interfaz de ngrok:** 4040 &rarr; A 4040
- **MySQL:** 33060 &rarr; A 3306
- **PostgreSQL:** 54320 &rarr; A 5432
- **MongoDB:** 27017 &rarr; A 27017
- **Mailpit:** 8025 &rarr; A 8025
- **Minio:** 9600 &rarr; A 9600

</div>

<a name="php-versions"></a>
### Versiones de PHP

Homestead admite la ejecución de múltiples versiones de PHP en la misma máquina virtual. Puedes especificar qué versión de PHP utilizar para un sitio determinado dentro de tu archivo `Homestead.yaml`. Las versiones de PHP disponibles son: "5.6", "7.0", "7.1", "7.2", "7.3", "7.4", "8.0", "8.1", "8.2" y "8.3", (la predeterminada):

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      php: "7.1"
```

[Dentro de tu máquina virtual de Homestead](#connecting-via-ssh), puedes utilizar cualquiera de las versiones de PHP compatibles a través de la CLI:

```shell
php5.6 artisan list
php7.0 artisan list
php7.1 artisan list
php7.2 artisan list
php7.3 artisan list
php7.4 artisan list
php8.0 artisan list
php8.1 artisan list
php8.2 artisan list
php8.3 artisan list
```

Puedes cambiar la versión predeterminada de PHP utilizada por la CLI emitiendo los siguientes comandos desde dentro de tu máquina virtual de Homestead:

```shell
php56
php70
php71
php72
php73
php74
php80
php81
php82
php83
```

<a name="connecting-to-databases"></a>
### Conexión a bases de datos

Se configura una base de datos `homestead` tanto para MySQL como para PostgreSQL de forma predeterminada. Para conectarte a tu base de datos MySQL o PostgreSQL desde el cliente de base de datos de tu máquina anfitriona, debes conectarte a `127.0.0.1` en el puerto `33060` (MySQL) o `54320` (PostgreSQL). El nombre de usuario y la contraseña de ambas bases de datos son `homestead` / `secret`.

> [!WARNING]
> Solo debes utilizar estos puertos no estándar cuando te conectas a las bases de datos desde tu máquina anfitriona. Utilizarás los puertos predeterminados 3306 y 5432 en el archivo de configuración `database` de tu aplicación Laravel, ya que Laravel se ejecuta _dentro_ de la máquina virtual.

<a name="database-backups"></a>
### Copias de seguridad de bases de datos

Homestead puede hacer una copia de seguridad de tu base de datos automáticamente cuando se destruye tu máquina virtual de Homestead. Para utilizar esta función, debes estar utilizando Vagrant 2.1.0 o superior. O bien, si utilizas una versión anterior de Vagrant, debes instalar el complemento `vagrant-triggers`. Para habilitar las copias de seguridad automáticas de la base de datos, agrega la siguiente línea a tu archivo `Homestead.yaml`:

```yaml
backup: true
```

Una vez configurado, Homestead exportará tus bases de datos a los directorios `.backup/mysql_backup` y `.backup/postgres_backup` cuando se ejecute el comando `vagrant destroy`. Estos directorios se pueden encontrar en la carpeta donde instalaste Homestead o en la raíz de tu proyecto si utilizas el método de [instalación por proyecto](#per-project-installation).

<a name="configuring-cron-schedules"></a>
### Configuración de horarios cron

Laravel proporciona una forma conveniente de [programar trabajos cron](/docs/{{version}}/scheduling) programando un único comando Artisan `schedule:run` para que se ejecute cada minuto. El comando `schedule:run` examinará el horario de trabajos definido en tu archivo `routes/console.php` para determinar qué tareas programadas ejecutar.

Si deseas que el comando `schedule:run` se ejecute para un sitio de Homestead, puedes establecer la opción `schedule` en `true` al definir el sitio:

```yaml
sites:
    - map: homestead.test
      to: /home/vagrant/project1/public
      schedule: true
```

El trabajo cron del sitio se definirá en el directorio `/etc/cron.d` de la máquina virtual de Homestead.

<a name="configuring-mailpit"></a>
### Configuración de Mailpit

[Mailpit](https://github.com/axllent/mailpit) te permite interceptar tu correo electrónico saliente y examinarlo sin enviar realmente el correo a sus destinatarios. Para comenzar, actualiza el archivo `.env` de tu aplicación para utilizar la siguiente configuración de correo:

```ini
MAIL_MAILER=smtp
MAIL_HOST=localhost
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
```

Una vez configurado Mailpit, puedes acceder al panel de Mailpit en `http://localhost:8025`.

<a name="configuring-minio"></a>
### Configuración de Minio

[Minio](https://github.com/minio/minio) es un servidor de almacenamiento de objetos de código abierto con una API compatible con Amazon S3. Para instalar Minio, actualiza tu archivo `Homestead.yaml` con la siguiente opción de configuración en la sección [features](#installing-optional-features):

    minio: true

De forma predeterminada, Minio está disponible en el puerto 9600. Puedes acceder al panel de control de Minio visitando `http://localhost:9600`. La clave de acceso predeterminada es `homestead`, mientras que la clave secreta predeterminada es `secretkey`. Al acceder a Minio, siempre debes utilizar la región `us-east-1`.

Para utilizar Minio, asegúrate de que tu archivo `.env` tenga las siguientes opciones:

```ini
AWS_USE_PATH_STYLE_ENDPOINT=true
AWS_ENDPOINT=http://localhost:9600
AWS_ACCESS_KEY_ID=homestead
AWS_SECRET_ACCESS_KEY=secretkey
AWS_DEFAULT_REGION=us-east-1
```

Para aprovisionar buckets «S3» con Minio, agrega una directiva `buckets` a tu archivo `Homestead.yaml`. Después de definir tus buckets, debes ejecutar el comando `vagrant reload --provision` en tu terminal:

```yaml
buckets:
    - name: your-bucket
      policy: public
    - name: your-private-bucket
      policy: none
```

Los valores compatibles de `policy` incluyen: `none`, `download`, `upload` y `public`.

<a name="laravel-dusk"></a>
### Laravel Dusk

Para ejecutar las pruebas de [Laravel Dusk](/docs/{{version}}/dusk) dentro de Homestead, debes habilitar la [función webdriver](#installing-optional-features) en tu configuración de Homestead:

```yaml
features:
    - webdriver: true
```

Después de habilitar la función `webdriver`, debes ejecutar el comando `vagrant reload --provision` en tu terminal.

<a name="sharing-your-environment"></a>
### Compartir tu entorno

A veces es posible que desees compartir lo que estás trabajando actualmente con compañeros de trabajo o con un cliente. Vagrant tiene compatibilidad integrada para esto a través del comando `vagrant share`; sin embargo, esto no funcionará si tienes varios sitios configurados en tu archivo `Homestead.yaml`.

Para solucionar este problema, Homestead incluye su propio comando `share`. Para comenzar, [conéctate mediante SSH a tu máquina virtual de Homestead](#connecting-via-ssh) a través de `vagrant ssh` y ejecuta el comando `share homestead.test`. Este comando compartirá el sitio `homestead.test` desde tu archivo de configuración `Homestead.yaml`. Puedes sustituir cualquiera de tus otros sitios configurados por `homestead.test`:

```shell
share homestead.test
```

Después de ejecutar el comando, verás aparecer una pantalla de Ngrok que contiene el registro de actividad y las URL accesibles públicamente del sitio compartido. Si deseas especificar una región, un subdominio u otra opción de tiempo de ejecución de Ngrok personalizada, puedes agregarlas a tu comando `share`:

```shell
share homestead.test -region=eu -subdomain=laravel
```

Si necesitas compartir contenido a través de HTTPS en lugar de HTTP, utilizar el comando `sshare` en lugar de `share` te permitirá hacerlo.

> [!WARNING]
> Recuerda que Vagrant es inherentemente inseguro y estás exponiendo tu máquina virtual a Internet cuando ejecutas el comando `share`.

<a name="debugging-and-profiling"></a>
## Depuración y generación de perfiles

<a name="debugging-web-requests"></a>
### Depuración de solicitudes web con Xdebug

Homestead incluye compatibilidad para la depuración paso a paso utilizando [Xdebug](https://xdebug.org). Por ejemplo, puedes acceder a una página en tu navegador y PHP se conectará a tu IDE para permitir la inspección y modificación del código en ejecución.

De forma predeterminada, Xdebug ya se está ejecutando y está listo para aceptar conexiones. Si necesitas habilitar Xdebug en la CLI, ejecuta el comando `sudo phpenmod xdebug` dentro de tu máquina virtual de Homestead. A continuación, sigue las instrucciones de tu IDE para habilitar la depuración. Finalmente, configura tu navegador para activar Xdebug con una extensión o con un [bookmarklet](https://www.jetbrains.com/phpstorm/marklets/).

> [!WARNING]
> Xdebug hace que PHP se ejecute significativamente más lento. Para deshabilitar Xdebug, ejecuta `sudo phpdismod xdebug` dentro de tu máquina virtual de Homestead y reinicia el servicio FPM.

<a name="autostarting-xdebug"></a>
#### Inicio automático de Xdebug

Al depurar pruebas funcionales que realizan solicitudes al servidor web, es más fácil iniciar automáticamente la depuración en lugar de modificar las pruebas para que pasen a través de un encabezado o cookie personalizados para activar la depuración. Para forzar que Xdebug se inicie automáticamente, modifica el archivo `/etc/php/7.x/fpm/conf.d/20-xdebug.ini` dentro de tu máquina virtual de Homestead y agrega la siguiente configuración:

```ini
; If Homestead.yaml contains a different subnet for the IP address, this address may be different...
xdebug.client_host = 192.168.10.1
xdebug.mode = debug
xdebug.start_with_request = yes
```

<a name="debugging-cli-applications"></a>
### Depuración de aplicaciones CLI

Para depurar una aplicación PHP CLI, utiliza el alias de shell `xphp` dentro de tu máquina virtual de Homestead:

```shell
xphp /path/to/script
```

<a name="profiling-applications-with-blackfire"></a>
### Generación de perfiles de aplicaciones con Blackfire

[Blackfire](https://blackfire.io/docs/introduction) es un servicio para generar perfiles de solicitudes web y aplicaciones CLI. Ofrece una interfaz de usuario interactiva que muestra los datos de perfil en gráficos de llamadas y líneas de tiempo. Está diseñado para su uso en desarrollo, preparación y producción, sin sobrecarga para los usuarios finales. Además, Blackfire proporciona comprobaciones de rendimiento, calidad y seguridad en el código y en los ajustes de configuración de `php.ini`.

El [Reproductor de Blackfire](https://blackfire.io/docs/player/index) es una aplicación de código abierto de rastreo web, pruebas web y extracción web que puede trabajar conjuntamente con Blackfire para crear escenarios de generación de perfiles mediante scripts.

Para habilitar Blackfire, utiliza el ajuste «features» en tu archivo de configuración de Homestead:

```yaml
features:
    - blackfire:
        server_id: "server_id"
        server_token: "server_value"
        client_id: "client_id"
        client_token: "client_value"
```

Las credenciales de servidor y de cliente de Blackfire [requieren una cuenta de Blackfire](https://blackfire.io/signup). Blackfire ofrece varias opciones para generar perfiles de una aplicación, incluida una herramienta CLI y una extensión de navegador. Por favor, [consulta la documentación de Blackfire para obtener más detalles](https://blackfire.io/docs/php/integrations/laravel/index).

<a name="network-interfaces"></a>
## Interfaces de red

La propiedad `networks` del archivo `Homestead.yaml` configura las interfaces de red de tu máquina virtual de Homestead. Puedes configurar tantas interfaces como sea necesario:

```yaml
networks:
    - type: "private_network"
      ip: "192.168.10.20"
```

Para habilitar una interfaz [con puente](https://developer.hashicorp.com/vagrant/docs/networking/public_network), configura un ajuste `bridge` para la red y cambia el tipo de red a `public_network`:

```yaml
networks:
    - type: "public_network"
      ip: "192.168.10.20"
      bridge: "en1: Wi-Fi (AirPort)"
```

Para habilitar [DHCP](https://developer.hashicorp.com/vagrant/docs/networking/public_network#dhcp), simplemente elimina la opción `ip` de tu configuración:

```yaml
networks:
    - type: "public_network"
      bridge: "en1: Wi-Fi (AirPort)"
```

Para actualizar qué dispositivo utiliza la red, puedes agregar una opción `dev` a la configuración de la red. El valor predeterminado de `dev` es `eth0`:

```yaml
networks:
    - type: "public_network"
      ip: "192.168.10.20"
      bridge: "en1: Wi-Fi (AirPort)"
      dev: "enp2s0"
```

<a name="extending-homestead"></a>
## Extensión de Homestead

Puedes extender Homestead utilizando el script `after.sh` en la raíz de tu directorio de Homestead. Dentro de este archivo, puedes agregar cualquier comando de shell que sea necesario para configurar y personalizar correctamente tu máquina virtual.

Al personalizar Homestead, Ubuntu puede preguntarte si deseas mantener la configuración original de un paquete o sobrescribirla con un nuevo archivo de configuración. Para evitar esto, debes utilizar el siguiente comando al instalar paquetes para evitar sobrescribir cualquier configuración escrita previamente por Homestead:

```shell
sudo apt-get -y \
    -o Dpkg::Options::="--force-confdef" \
    -o Dpkg::Options::="--force-confold" \
    install package-name
```

<a name="user-customizations"></a>
### Personalizaciones del usuario

Cuando utilizas Homestead con tu equipo, es posible que desees ajustar Homestead para adaptarlo mejor a tu estilo de desarrollo personal. Para lograrlo, puedes crear un archivo `user-customizations.sh` en la raíz de tu directorio de Homestead (el mismo directorio que contiene tu archivo `Homestead.yaml`). Dentro de este archivo, puedes realizar la personalización que desees; sin embargo, `user-customizations.sh` no debe estar bajo control de versiones.

<a name="provider-specific-settings"></a>
## Configuración específica del proveedor

<a name="provider-specific-virtualbox"></a>
### VirtualBox

<a name="natdnshostresolver"></a>
#### `natdnshostresolver`

De forma predeterminada, Homestead configura el ajuste `natdnshostresolver` en `on`. Esto permite que Homestead utilice los ajustes DNS del sistema operativo de tu anfitrión. Si deseas anular este comportamiento, agrega las siguientes opciones de configuración a tu archivo `Homestead.yaml`:

```yaml
provider: virtualbox
natdnshostresolver: 'off'
```
