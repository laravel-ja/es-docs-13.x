# Laravel Pulse

- [Introducción](#introduction)
- [Instalación](#installation)
    - [Configuración](#configuration)
- [Panel](#dashboard)
    - [Autorización](#dashboard-authorization)
    - [Personalización](#dashboard-customization)
    - [Resolución de usuarios](#dashboard-resolving-users)
    - [Tarjetas](#dashboard-cards)
- [Captura de entradas](#capturing-entries)
    - [Grabadores](#recorders)
    - [Filtrado](#filtering)
- [Rendimiento](#performance)
    - [Uso de una base de datos diferente](#using-a-different-database)
    - [Ingesta con Redis](#ingest)
    - [Muestreo](#sampling)
    - [Recorte](#trimming)
    - [Manejo de excepciones de Pulse](#pulse-exceptions)
- [Tarjetas personalizadas](#custom-cards)
    - [Componentes de tarjeta](#custom-card-components)
    - [Estilos](#custom-card-styling)
    - [Captura y agregación de datos](#custom-card-data)

<a name="introduction"></a>
## Introducción

[Laravel Pulse](https://github.com/laravel/pulse) proporciona información sobre el rendimiento y el uso de su aplicación de un vistazo. Con Pulse, puede detectar cuellos de botella, como trabajos lentos y endpoints, encontrar a sus usuarios más activos y mucho más.

Para depurar en profundidad eventos individuales, consulte [Laravel Telescope](/docs/{{version}}/telescope).

<a name="installation"></a>
## Instalación

> [!WARNING]
> La implementación de almacenamiento propia de Pulse actualmente requiere una base de datos MySQL, MariaDB o PostgreSQL. Si utiliza un motor de base de datos diferente, necesitará una base de datos MySQL, MariaDB o PostgreSQL independiente para los datos de Pulse.

Puede instalar Pulse con el gestor de paquetes de Composer:

```shell
composer require laravel/pulse
```

A continuación, debe publicar los archivos de configuración y migración de Pulse con el comando Artisan `vendor:publish`:

```shell
php artisan vendor:publish --provider="Laravel\Pulse\PulseServiceProvider"
```

Por último, debe ejecutar el comando `migrate` para crear las tablas necesarias para almacenar los datos de Pulse:

```shell
php artisan migrate
```

Una vez ejecutadas las migraciones de la base de datos de Pulse, puede acceder al panel de Pulse a través de la ruta `/pulse`.

> [!NOTE]
> Si no desea almacenar los datos de Pulse en la base de datos principal de su aplicación, puede [especificar una conexión de base de datos dedicada](#using-a-different-database).

<a name="configuration"></a>
### Configuración

Muchas de las opciones de configuración de Pulse pueden controlarse mediante variables de entorno. Para ver las opciones disponibles, registrar nuevos grabadores o configurar opciones avanzadas, puede publicar el archivo de configuración `config/pulse.php`:

```shell
php artisan vendor:publish --tag=pulse-config
```

Si la configuración de la caché de su aplicación define un arreglo `serializable_classes`, deberá agregar estas clases a dicho arreglo para admitir las tarjetas predeterminadas de Pulse:

```php
'serializable_classes' => [
    // ...
    Carbon\CarbonImmutable::class,
    Illuminate\Support\Collection::class,
    stdClass::class,
],
```

<a name="dashboard"></a>
## Panel

<a name="dashboard-authorization"></a>
### Autorización

Se puede acceder al panel de Pulse a través de la ruta `/pulse`. De forma predeterminada, solo podrá acceder a este panel en el entorno `local`, por lo que deberá configurar la autorización para sus entornos de producción personalizando el gate de autorización `'viewPulse'`. Puede lograrlo dentro del archivo `app/Providers/AppServiceProvider.php` de su aplicación:

```php
use App\Models\User;
use Illuminate\Support\Facades\Gate;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Gate::define('viewPulse', function (User $user) {
        return $user->isAdmin();
    });

    // ...
}
```

<a name="dashboard-customization"></a>
### Personalización

Las tarjetas y el diseño del panel de Pulse pueden configurarse publicando la vista del panel. La vista del panel se publicará en `resources/views/vendor/pulse/dashboard.blade.php`:

```shell
php artisan vendor:publish --tag=pulse-dashboard
```

El panel funciona con [Livewire](https://livewire.laravel.com/) y le permite personalizar las tarjetas y el diseño sin necesidad de reconstruir ningún recurso JavaScript.

Dentro de este archivo, el componente `<x-pulse>` es responsable de representar el panel y proporciona un diseño en cuadrícula para las tarjetas. Si desea que el panel abarque todo el ancho de la pantalla, puede proporcionar la propiedad `full-width` al componente:

```blade
<x-pulse full-width>
    ...
</x-pulse>
```

De forma predeterminada, el componente `<x-pulse>` creará una cuadrícula de 12 columnas, pero puede personalizarla usando la propiedad `cols`:

```blade
<x-pulse cols="16">
    ...
</x-pulse>
```

Cada tarjeta acepta una propiedad `cols` y `rows` para controlar el espacio y la posición:

```blade
<livewire:pulse.usage cols="4" rows="2" />
```

La mayoría de las tarjetas también aceptan una propiedad `expand` para mostrar la tarjeta completa en lugar de desplazarse:

```blade
<livewire:pulse.slow-queries expand />
```

<a name="dashboard-resolving-users"></a>
### Resolución de usuarios

Para las tarjetas que muestran información sobre sus usuarios, como la tarjeta de uso de la aplicación, Pulse solo registrará el ID del usuario. Al representar el panel, Pulse resolverá los campos `name` y `email` desde su modelo `Authenticatable` predeterminado y mostrará los avatares mediante el servicio web Gravatar.

Puede personalizar los campos y el avatar invocando el método `Pulse::user` dentro de la clase `App\Providers\AppServiceProvider` de su aplicación.

El método `user` acepta una closure que recibirá el modelo `Authenticatable` que se va a mostrar y debe devolver un arreglo que contenga la información `name`, `extra` y `avatar` del usuario:

```php
use Laravel\Pulse\Facades\Pulse;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Pulse::user(fn ($user) => [
        'name' => $user->name,
        'extra' => $user->email,
        'avatar' => $user->avatar_url,
    ]);

    // ...
}
```

> [!NOTE]
> Puede personalizar por completo cómo se captura y se obtiene el usuario autenticado implementando el contrato `Laravel\Pulse\Contracts\ResolvesUsers` y vinculándolo en el [contenedor de servicios](/docs/{{version}}/container#binding-a-singleton) de Laravel.

<a name="dashboard-cards"></a>
### Tarjetas

<a name="servers-card"></a>
#### Servidores

La tarjeta `<livewire:pulse.servers />` muestra el uso de recursos del sistema de todos los servidores que ejecutan el comando `pulse:check`. Consulte la documentación sobre el [grabador de servidores](#servers-recorder) para obtener más información sobre el informe de recursos del sistema.

Si reemplaza un servidor en su infraestructura, es posible que desee dejar de mostrar el servidor inactivo en el panel de Pulse después de una duración determinada. Puede lograrlo usando la propiedad `ignore-after`, que acepta el número de segundos después de los cuales los servidores inactivos deben eliminarse del panel de Pulse. Alternativamente, puede proporcionar una cadena con un formato de tiempo relativo, como `1 hour` o `3 days and 1 hour`:

```blade
<livewire:pulse.servers ignore-after="3 hours" />
```

<a name="application-usage-card"></a>
#### Uso de la aplicación

La tarjeta `<livewire:pulse.usage />` muestra los 10 usuarios principales que realizan solicitudes a su aplicación, despachan trabajos y experimentan solicitudes lentas.

Si desea ver todas las métricas de uso en pantalla al mismo tiempo, puede incluir la tarjeta varias veces y especificar el atributo `type`:

```blade
<livewire:pulse.usage type="requests" />
<livewire:pulse.usage type="slow_requests" />
<livewire:pulse.usage type="jobs" />
```

Para aprender a personalizar cómo Pulse obtiene y muestra la información de los usuarios, consulte nuestra documentación sobre [resolución de usuarios](#dashboard-resolving-users).

> [!NOTE]
> Si su aplicación recibe muchas solicitudes o despacha muchos trabajos, es posible que desee habilitar el [muestreo](#sampling). Consulte la documentación del [grabador de solicitudes de usuario](#user-requests-recorder), el [grabador de trabajos de usuario](#user-jobs-recorder) y el [grabador de trabajos lentos](#slow-jobs-recorder) para obtener más información.

<a name="exceptions-card"></a>
#### Excepciones

La tarjeta `<livewire:pulse.exceptions />` muestra la frecuencia y la antigüedad de las excepciones que ocurren en su aplicación. De forma predeterminada, las excepciones se agrupan según la clase de la excepción y la ubicación donde ocurrió. Consulte la documentación del [grabador de excepciones](#exceptions-recorder) para obtener más información.

<a name="queues-card"></a>
#### Colas

La tarjeta `<livewire:pulse.queues />` muestra el rendimiento de las colas de su aplicación, incluido el número de trabajos en cola, en procesamiento, procesados, liberados y fallidos. Consulte la documentación del [grabador de colas](#queues-recorder) para obtener más información.

<a name="slow-requests-card"></a>
#### Solicitudes lentas

La tarjeta `<livewire:pulse.slow-requests />` muestra las solicitudes entrantes a su aplicación que superan el umbral configurado, que de forma predeterminada es de 1.000 ms. Consulte la documentación del [grabador de solicitudes lentas](#slow-requests-recorder) para obtener más información.

<a name="slow-jobs-card"></a>
#### Trabajos lentos

La tarjeta `<livewire:pulse.slow-jobs />` muestra los trabajos en cola de su aplicación que superan el umbral configurado, que de forma predeterminada es de 1.000 ms. Consulte la documentación del [grabador de trabajos lentos](#slow-jobs-recorder) para obtener más información.

<a name="slow-queries-card"></a>
#### Consultas lentas

La tarjeta `<livewire:pulse.slow-queries />` muestra las consultas a la base de datos de su aplicación que superan el umbral configurado, que de forma predeterminada es de 1.000 ms.

De forma predeterminada, las consultas lentas se agrupan según la consulta SQL (sin vinculaciones) y la ubicación donde ocurrió, pero puede optar por no capturar la ubicación si desea agrupar únicamente según la consulta SQL.

Si experimenta problemas de rendimiento en la representación debido a consultas SQL extremadamente grandes que reciben resaltado de sintaxis, puede desactivar el resaltado agregando la propiedad `without-highlighting`:

```blade
<livewire:pulse.slow-queries without-highlighting />
```

Consulte la documentación del [grabador de consultas lentas](#slow-queries-recorder) para obtener más información.

<a name="slow-outgoing-requests-card"></a>
#### Solicitudes salientes lentas

La tarjeta `<livewire:pulse.slow-outgoing-requests />` muestra las solicitudes salientes realizadas con el [cliente HTTP](/docs/{{version}}/http-client) de Laravel que superan el umbral configurado, que de forma predeterminada es de 1.000 ms.

De forma predeterminada, las entradas se agruparán por la URL completa. Sin embargo, es posible que desee normalizar o agrupar las solicitudes salientes similares usando expresiones regulares. Consulte la documentación del [grabador de solicitudes salientes lentas](#slow-outgoing-requests-recorder) para obtener más información.

<a name="cache-card"></a>
#### Caché

La tarjeta `<livewire:pulse.cache />` muestra las estadísticas de aciertos y fallos de la caché de su aplicación, tanto de forma global como para claves individuales.

De forma predeterminada, las entradas se agruparán por clave. Sin embargo, es posible que desee normalizar o agrupar claves similares usando expresiones regulares. Consulte la documentación del [grabador de interacciones de caché](#cache-interactions-recorder) para obtener más información.

<a name="capturing-entries"></a>
## Captura de entradas

La mayoría de los grabadores de Pulse capturarán entradas automáticamente según los eventos del framework despachados por Laravel. Sin embargo, el [grabador de servidores](#servers-recorder) y algunas tarjetas de terceros deben consultar información regularmente. Para usar estas tarjetas, debe ejecutar el demonio `pulse:check` en todos los servidores individuales de su aplicación:

```shell
php artisan pulse:check
```

> [!NOTE]
> Para mantener el proceso `pulse:check` en ejecución permanente en segundo plano, debe usar un monitor de procesos como Supervisor para garantizar que el comando no deje de ejecutarse.

Como el comando `pulse:check` es un proceso de larga duración, no verá cambios en su código sin reiniciarlo. Debe reiniciar el comando de forma segura llamando al comando `pulse:restart` durante el proceso de despliegue de su aplicación:

```shell
php artisan pulse:restart
```

> [!NOTE]
> Pulse usa la [caché](/docs/{{version}}/cache) para almacenar las señales de reinicio, por lo que debe verificar que un controlador de caché esté correctamente configurado para su aplicación antes de usar esta funcionalidad.

<a name="recorders"></a>
### Grabadores

Los grabadores son responsables de capturar las entradas de su aplicación para registrarlas en la base de datos de Pulse. Los grabadores se registran y se configuran en la sección `recorders` del [archivo de configuración de Pulse](#configuration).

<a name="cache-interactions-recorder"></a>
#### Interacciones de caché

El grabador `CacheInteractions` captura información sobre los aciertos y fallos de la [caché](/docs/{{version}}/cache) que ocurren en su aplicación para mostrarla en la tarjeta [Caché](#cache-card).

Opcionalmente, puede ajustar la [tasa de muestreo](#sampling) y los patrones de claves ignoradas.

También puede configurar la agrupación de claves para que las claves similares se agrupen como una sola entrada. Por ejemplo, es posible que desee eliminar los ID únicos de las claves que almacenan en caché el mismo tipo de información. Los grupos se configuran usando una expresión regular para «buscar y reemplazar» partes de la clave. En el archivo de configuración se incluye un ejemplo:

```php
Recorders\CacheInteractions::class => [
    // ...
    'groups' => [
        // '/:\d+/' => ':*',
    ],
],
```

Se usará el primer patrón que coincida. Si ningún patrón coincide, la clave se capturará tal cual.

<a name="exceptions-recorder"></a>
#### Excepciones

El grabador `Exceptions` captura información sobre las excepciones reportables que ocurren en su aplicación para mostrarla en la tarjeta [Excepciones](#exceptions-card).

Opcionalmente, puede ajustar la [tasa de muestreo](#sampling) y los patrones de excepciones ignoradas. También puede configurar si se captura la ubicación desde la que se originó la excepción. La ubicación capturada se mostrará en el panel de Pulse, lo que puede ayudar a localizar el origen de la excepción; sin embargo, si la misma excepción ocurre en varias ubicaciones, aparecerá varias veces por cada ubicación única.

<a name="queues-recorder"></a>
#### Colas

El grabador `Queues` captura información sobre las colas de su aplicación para mostrarla en la tarjeta [Colas](#queues-card).

Opcionalmente, puede ajustar la [tasa de muestreo](#sampling) y los patrones de trabajos ignorados.

<a name="slow-jobs-recorder"></a>
#### Trabajos lentos

El grabador `SlowJobs` captura información sobre los trabajos lentos que ocurren en su aplicación para mostrarla en la tarjeta [Trabajos lentos](#slow-jobs-recorder).

Opcionalmente, puede ajustar el umbral de trabajos lentos, la [tasa de muestreo](#sampling) y los patrones de trabajos ignorados.

Puede tener algunos trabajos que espera que tarden más que otros. En esos casos, puede configurar umbrales por trabajo:

```php
Recorders\SlowJobs::class => [
    // ...
    'threshold' => [
        '#^App\\Jobs\\GenerateYearlyReports$#' => 5000,
        'default' => env('PULSE_SLOW_JOBS_THRESHOLD', 1000),
    ],
],
```

Si ningún patrón de expresión regular coincide con el nombre de la clase del trabajo, se usará el valor `'default'`.

<a name="slow-outgoing-requests-recorder"></a>
#### Solicitudes salientes lentas

El grabador `SlowOutgoingRequests` captura información sobre las solicitudes HTTP salientes realizadas con el [cliente HTTP](/docs/{{version}}/http-client) de Laravel que superan el umbral configurado para mostrarla en la tarjeta [Solicitudes salientes lentas](#slow-outgoing-requests-card).

Opcionalmente, puede ajustar el umbral de solicitudes salientes lentas, la [tasa de muestreo](#sampling) y los patrones de URL ignorados.

Puede tener algunas solicitudes salientes que espera que tarden más que otras. En esos casos, puede configurar umbrales por solicitud:

```php
Recorders\SlowOutgoingRequests::class => [
    // ...
    'threshold' => [
        '#backup.zip$#' => 5000,
        'default' => env('PULSE_SLOW_OUTGOING_REQUESTS_THRESHOLD', 1000),
    ],
],
```

Si ningún patrón de expresión regular coincide con la URL de la solicitud, se usará el valor `'default'`.

También puede configurar la agrupación de URL para que las URL similares se agrupen como una sola entrada. Por ejemplo, es posible que desee eliminar los ID únicos de las rutas de URL o agrupar solo por dominio. Los grupos se configuran usando una expresión regular para «buscar y reemplazar» partes de la URL. En el archivo de configuración se incluyen algunos ejemplos:

```php
Recorders\SlowOutgoingRequests::class => [
    // ...
    'groups' => [
        // '#^https://api\.github\.com/repos/.*$#' => 'api.github.com/repos/*',
        // '#^https?://([^/]*).*$#' => '\1',
        // '#/\d+#' => '/*',
    ],
],
```

Se usará el primer patrón que coincida. Si ningún patrón coincide, la URL se capturará tal cual.

<a name="slow-queries-recorder"></a>
#### Consultas lentas

El grabador `SlowQueries` captura todas las consultas a la base de datos de su aplicación que superan el umbral configurado para mostrarlas en la tarjeta [Consultas lentas](#slow-queries-card).

Opcionalmente, puede ajustar el umbral de consultas lentas, la [tasa de muestreo](#sampling) y los patrones de consultas ignorados. También puede configurar si se captura la ubicación de la consulta. La ubicación capturada se mostrará en el panel de Pulse, lo que puede ayudar a localizar el origen de la consulta; sin embargo, si la misma consulta se realiza en varias ubicaciones, aparecerá varias veces por cada ubicación única.

Puede tener algunas consultas que espera que tarden más que otras. En esos casos, puede configurar umbrales por consulta:

```php
Recorders\SlowQueries::class => [
    // ...
    'threshold' => [
        '#^insert into `yearly_reports`#' => 5000,
        'default' => env('PULSE_SLOW_QUERIES_THRESHOLD', 1000),
    ],
],
```

Si ningún patrón de expresión regular coincide con el SQL de la consulta, se usará el valor `'default'`.

<a name="slow-requests-recorder"></a>
#### Solicitudes lentas

El grabador `Requests` captura información sobre las solicitudes realizadas a su aplicación para mostrarla en las tarjetas [Solicitudes lentas](#slow-requests-card) y [Uso de la aplicación](#application-usage-card).

Opcionalmente, puede ajustar el umbral de rutas lentas, la [tasa de muestreo](#sampling) y las rutas ignoradas.

Puede tener algunas solicitudes que espera que tarden más que otras. En esos casos, puede configurar umbrales por solicitud:

```php
Recorders\SlowRequests::class => [
    // ...
    'threshold' => [
        '#^/admin/#' => 5000,
        'default' => env('PULSE_SLOW_REQUESTS_THRESHOLD', 1000),
    ],
],
```

Si ningún patrón de expresión regular coincide con la URL de la solicitud, se usará el valor `'default'`.

<a name="servers-recorder"></a>
#### Servidores

El grabador `Servers` captura el uso de CPU, memoria y almacenamiento de los servidores que sustentan su aplicación para mostrarlo en la tarjeta [Servidores](#servers-card). Este grabador requiere que el [comando pulse:check](#capturing-entries) se ejecute en cada uno de los servidores que desee supervisar.

Cada servidor que informa debe tener un nombre único. De forma predeterminada, Pulse usará el valor devuelto por la función `gethostname` de PHP. Si desea personalizarlo, puede establecer la variable de entorno `PULSE_SERVER_NAME`:

```env
PULSE_SERVER_NAME=load-balancer
```

El archivo de configuración de Pulse también le permite personalizar los directorios supervisados.

<a name="user-jobs-recorder"></a>
#### Trabajos de usuario

El grabador `UserJobs` captura información sobre los usuarios que despachan trabajos en su aplicación para mostrarla en la tarjeta [Uso de la aplicación](#application-usage-card).

Opcionalmente, puede ajustar la [tasa de muestreo](#sampling) y los patrones de trabajos ignorados.

<a name="user-requests-recorder"></a>
#### Solicitudes de usuario

El grabador `UserRequests` captura información sobre los usuarios que realizan solicitudes a su aplicación para mostrarla en la tarjeta [Uso de la aplicación](#application-usage-card).

Opcionalmente, puede ajustar la [tasa de muestreo](#sampling) y los patrones de URL ignorados.

<a name="filtering"></a>
### Filtrado

Como hemos visto, muchos [grabadores](#recorders) ofrecen la posibilidad de, mediante la configuración, «ignorar» las entradas entrantes según su valor, como la URL de una solicitud. Pero, en ocasiones, puede resultar útil filtrar registros según otros factores, como el usuario autenticado actualmente. Para filtrar estos registros, puede pasar una closure al método `filter` de Pulse. Por lo general, el método `filter` debe invocarse dentro del método `boot` del `AppServiceProvider` de su aplicación:

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Pulse\Entry;
use Laravel\Pulse\Facades\Pulse;
use Laravel\Pulse\Value;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Pulse::filter(function (Entry|Value $entry) {
        return Auth::user()->isNotAdmin();
    });

    // ...
}
```

<a name="performance"></a>
## Rendimiento

Pulse ha sido diseñado para incorporarse a una aplicación existente sin requerir ninguna infraestructura adicional. Sin embargo, para las aplicaciones de alto tráfico, existen varias formas de eliminar cualquier impacto que Pulse pueda tener en el rendimiento de su aplicación.

<a name="using-a-different-database"></a>
### Uso de una base de datos diferente

Para las aplicaciones de alto tráfico, puede preferir usar una conexión de base de datos dedicada para Pulse a fin de evitar afectar a la base de datos de su aplicación.

Puede personalizar la [conexión de base de datos](/docs/{{version}}/database#configuration) usada por Pulse estableciendo la variable de entorno `PULSE_DB_CONNECTION`:

```env
PULSE_DB_CONNECTION=pulse
```

<a name="ingest"></a>
### Ingesta con Redis

> [!WARNING]
> La ingesta con Redis requiere Redis 6.2 o superior y `phpredis` o `predis` como controlador del cliente Redis configurado en la aplicación.

De forma predeterminada, Pulse almacenará las entradas directamente en la [conexión de base de datos configurada](#using-a-different-database) después de enviar la respuesta HTTP al cliente o de procesar un trabajo; sin embargo, puede usar el controlador de ingesta con Redis de Pulse para enviar las entradas a un flujo de Redis en su lugar. Esto puede habilitarse configurando la variable de entorno `PULSE_INGEST_DRIVER`:

```ini
PULSE_INGEST_DRIVER=redis
```

De forma predeterminada, Pulse usará su [conexión Redis](/docs/{{version}}/redis#configuration) predeterminada, pero puede personalizarla mediante la variable de entorno `PULSE_REDIS_CONNECTION`:

```ini
PULSE_REDIS_CONNECTION=pulse
```

> [!WARNING]
> Cuando use el controlador de ingesta con Redis, su instalación de Pulse siempre debe usar una conexión Redis diferente a la de su cola basada en Redis, si corresponde.

Cuando use la ingesta con Redis, necesitará ejecutar el comando `pulse:work` para supervisar el flujo y mover las entradas de Redis a las tablas de la base de datos de Pulse:

```shell
php artisan pulse:work
```

> [!NOTE]
> Para mantener el proceso `pulse:work` en ejecución permanente en segundo plano, debe usar un monitor de procesos como Supervisor para garantizar que el trabajador de Pulse no deje de ejecutarse.

Como el comando `pulse:work` es un proceso de larga duración, no verá cambios en su código sin reiniciarlo. Debe reiniciar el comando de forma segura llamando al comando `pulse:restart` durante el proceso de despliegue de su aplicación:

```shell
php artisan pulse:restart
```

> [!NOTE]
> Pulse usa la [caché](/docs/{{version}}/cache) para almacenar las señales de reinicio, por lo que debe verificar que un controlador de caché esté correctamente configurado para su aplicación antes de usar esta funcionalidad.

<a name="sampling"></a>
### Muestreo

De forma predeterminada, Pulse capturará todos los eventos relevantes que ocurran en su aplicación. Para las aplicaciones de alto tráfico, esto puede implicar tener que agregar millones de filas de la base de datos en el panel, especialmente para períodos más largos.

En lugar de ello, puede optar por habilitar el «muestreo» en determinados grabadores de datos de Pulse. Por ejemplo, establecer la tasa de muestreo en `0.1` en el grabador [Solicitudes de usuario](#user-requests-recorder) hará que solo registre aproximadamente el 10 % de las solicitudes a su aplicación. En el panel, los valores se escalarán y se prefijarán con `~` para indicar que son una aproximación.

En general, cuantas más entradas tenga para una métrica determinada, menor podrá establecer la tasa de muestreo de forma segura sin sacrificar demasiada exactitud.

<a name="trimming"></a>
### Recorte

Pulse recortará automáticamente sus entradas almacenadas una vez que queden fuera de la ventana del panel. El recorte se produce al ingerir datos mediante un sistema de lotería que puede personalizarse en el [archivo de configuración](#configuration) de Pulse.

<a name="pulse-exceptions"></a>
### Manejo de excepciones de Pulse

Si ocurre una excepción mientras se capturan datos de Pulse, como no poder conectarse a la base de datos de almacenamiento, Pulse fallará silenciosamente para evitar afectar a su aplicación.

Si desea personalizar cómo se manejan estas excepciones, puede proporcionar una closure al método `handleExceptionsUsing`:

```php
use Laravel\Pulse\Facades\Pulse;
use Illuminate\Support\Facades\Log;

Pulse::handleExceptionsUsing(function ($e) {
    Log::debug('An exception happened in Pulse', [
        'message' => $e->getMessage(),
        'stack' => $e->getTraceAsString(),
    ]);
});
```

<a name="custom-cards"></a>
## Tarjetas personalizadas

Pulse le permite crear tarjetas personalizadas para mostrar datos relevantes para las necesidades específicas de su aplicación. Pulse usa [Livewire](https://livewire.laravel.com), así que es posible que desee [revisar su documentación](https://livewire.laravel.com/docs) antes de crear su primera tarjeta personalizada.

<a name="custom-card-components"></a>
### Componentes de tarjeta

Crear una tarjeta personalizada en Laravel Pulse comienza extendiendo el componente base de Livewire `Card` y definiendo una vista correspondiente:

```php
namespace App\Livewire\Pulse;

use Laravel\Pulse\Livewire\Card;
use Livewire\Attributes\Lazy;

#[Lazy]
class TopSellers extends Card
{
    public function render()
    {
        return view('livewire.pulse.top-sellers');
    }
}
```

Cuando use la funcionalidad de [carga diferida](https://livewire.laravel.com/docs/lazy) de Livewire, el componente `Card` proporcionará automáticamente un marcador que respeta los atributos `cols` y `rows` pasados a su componente.

Al escribir la vista correspondiente de su tarjeta de Pulse, puede aprovechar los componentes Blade de Pulse para lograr un aspecto uniforme:

```blade
<x-pulse::card :cols="$cols" :rows="$rows" :class="$class" wire:poll.5s="">
    <x-pulse::card-header name="Top Sellers">
        <x-slot:icon>
            ...
        </x-slot:icon>
    </x-pulse::card-header>

    <x-pulse::scroll :expand="$expand">
        ...
    </x-pulse::scroll>
</x-pulse::card>
```

Las variables `$cols`, `$rows`, `$class` y `$expand` deben pasarse a sus respectivos componentes Blade para que el diseño de la tarjeta pueda personalizarse desde la vista del panel. También puede incluir el atributo `wire:poll.5s=""` en su vista para que la tarjeta se actualice automáticamente.

Una vez que haya definido su componente de Livewire y su plantilla, la tarjeta puede incluirse en su [vista del panel](#dashboard-customization):

```blade
<x-pulse>
    ...

    <livewire:pulse.top-sellers cols="4" />
</x-pulse>
```

> [!NOTE]
> Si su tarjeta se incluye en un paquete, deberá registrar el componente con Livewire usando el método `Livewire::component`.

<a name="custom-card-styling"></a>
### Estilos

Si su tarjeta requiere estilos adicionales más allá de las clases y los componentes incluidos con Pulse, existen algunas opciones para incluir CSS personalizado para sus tarjetas.

<a name="custom-card-styling-vite"></a>
#### Integración con Laravel Vite

Si su tarjeta personalizada se encuentra dentro de la base de código de su aplicación y está usando la [integración con Vite](/docs/{{version}}/vite) de Laravel, puede actualizar su archivo `vite.config.js` para incluir un punto de entrada CSS dedicado para su tarjeta:

```js
laravel({
    input: [
        'resources/css/pulse/top-sellers.css',
        // ...
    ],
}),
```

A continuación, puede usar la directiva Blade `@vite` en su [vista del panel](#dashboard-customization), especificando el punto de entrada CSS de su tarjeta:

```blade
<x-pulse>
    @vite('resources/css/pulse/top-sellers.css')

    ...
</x-pulse>
```

<a name="custom-card-styling-css"></a>
#### Archivos CSS

Para otros casos de uso, incluidas las tarjetas de Pulse contenidas en un paquete, puede indicar a Pulse que cargue hojas de estilo adicionales definiendo un método `css` en su componente de Livewire que devuelva la ruta del archivo a su archivo CSS:

```php
class TopSellers extends Card
{
    // ...

    protected function css()
    {
        return __DIR__.'/../../dist/top-sellers.css';
    }
}
```

Cuando esta tarjeta se incluye en el panel, Pulse incluirá automáticamente el contenido de este archivo dentro de una etiqueta `<style>` para que no sea necesario publicarlo en el directorio `public`.

<a name="custom-card-styling-tailwind"></a>
#### Tailwind CSS

Cuando use Tailwind CSS, debe crear un punto de entrada CSS dedicado. El siguiente ejemplo excluye los estilos base de [Preflight](https://tailwindcss.com/docs/preflight) de Tailwind, que Pulse ya incluye, y limita el alcance de Tailwind usando un selector CSS para evitar conflictos con las clases de Tailwind de Pulse:

```css
@import "tailwindcss/theme.css";

@custom-variant dark (&:where(.dark, .dark *));
@source "./../../views/livewire/pulse/top-sellers.blade.php";

@theme {
  /* ... */
}

#top-sellers {
  @import "tailwindcss/utilities.css" source(none);
}
```

También necesitará incluir un atributo `id` o `class` en la vista de su tarjeta que coincida con el selector CSS de su punto de entrada:

```blade
<x-pulse::card id="top-sellers" :cols="$cols" :rows="$rows" class="$class">
    ...
</x-pulse::card>
```

<a name="custom-card-data"></a>
### Captura y agregación de datos

Las tarjetas personalizadas pueden obtener y mostrar datos desde cualquier lugar; sin embargo, puede aprovechar el potente y eficiente sistema de registro y agregación de datos de Pulse.

<a name="custom-card-data-capture"></a>
#### Captura de entradas

Pulse le permite registrar «entradas» usando el método `Pulse::record`:

```php
use Laravel\Pulse\Facades\Pulse;

Pulse::record('user_sale', $user->id, $sale->amount)
    ->sum()
    ->count();
```

El primer argumento proporcionado al método `record` es el `type` de la entrada que está registrando, mientras que el segundo argumento es la `key` que determina cómo debe agruparse el dato agregado. Para la mayoría de los métodos de agregación también necesitará especificar un `value` que se agregará. En el ejemplo anterior, el valor que se está agregando es `$sale->amount`. A continuación, puede invocar uno o más métodos de agregación (como `sum`) para que Pulse pueda capturar valores preagregados en «buckets» a fin de recuperarlos de forma eficiente más adelante.

Los métodos de agregación disponibles son:

* `avg`
* `count`
* `max`
* `min`
* `sum`

> [!NOTE]
> Cuando cree un paquete de tarjeta que capture el ID del usuario autenticado actualmente, debe usar el método `Pulse::resolveAuthenticatedUserId()`, que respeta cualquier [personalización del resolvedor de usuarios](#dashboard-resolving-users) realizada en la aplicación.

<a name="custom-card-data-retrieval"></a>
#### Recuperación de datos agregados

Al extender el componente de Livewire `Card` de Pulse, puede usar el método `aggregate` para obtener los datos agregados correspondientes al período que se está viendo en el panel:

```php
class TopSellers extends Card
{
    public function render()
    {
        return view('livewire.pulse.top-sellers', [
            'topSellers' => $this->aggregate('user_sale', ['sum', 'count'])
        ]);
    }
}
```

El método `aggregate` devuelve una colección de objetos `stdClass` de PHP. Cada objeto contendrá la propiedad `key` capturada anteriormente, junto con claves para cada uno de los agregados solicitados:

```blade
@foreach ($topSellers as $seller)
    {{ $seller->key }}
    {{ $seller->sum }}
    {{ $seller->count }}
@endforeach
```

Pulse recuperará principalmente los datos de los buckets preagregados; por lo tanto, los agregados especificados deben haberse capturado de antemano usando el método `Pulse::record`. El bucket más antiguo normalmente quedará parcialmente fuera del período, así que Pulse agregará las entradas más antiguas para rellenar el hueco y proporcionar un valor exacto para todo el período, sin necesidad de agregar todo el período en cada solicitud de polling.

También puede obtener un valor total para un tipo determinado usando el método `aggregateTotal`. Por ejemplo, el siguiente método obtendría el total de todas las ventas de usuario en lugar de agruparlas por usuario.

```php
$total = $this->aggregateTotal('user_sale', 'sum');
```

<a name="custom-card-displaying-users"></a>
#### Visualización de usuarios

Cuando trabaje con agregados que registran un ID de usuario como clave, puede resolver las claves a registros de usuarios usando el método `Pulse::resolveUsers`:

```php
$aggregates = $this->aggregate('user_sale', ['sum', 'count']);

$users = Pulse::resolveUsers($aggregates->pluck('key'));

return view('livewire.pulse.top-sellers', [
    'sellers' => $aggregates->map(fn ($aggregate) => (object) [
        'user' => $users->find($aggregate->key),
        'sum' => $aggregate->sum,
        'count' => $aggregate->count,
    ])
]);
```

El método `find` devuelve un objeto que contiene las claves `name`, `extra` y `avatar`, que opcionalmente puede pasar directamente al componente Blade `<x-pulse::user-card>`:

```blade
<x-pulse::user-card :user="{{ $seller->user }}" :stats="{{ $seller->sum }}" />
```

<a name="custom-recorders"></a>
#### Grabadores personalizados

Los autores de paquetes pueden querer proporcionar clases grabadoras para permitir que los usuarios configuren la captura de datos.

Los grabadores se registran en la sección `recorders` del archivo de configuración `config/pulse.php` de la aplicación:

```php
[
    // ...
    'recorders' => [
        Acme\Recorders\Deployments::class => [
            // ...
        ],

        // ...
    ],
]
```

Los grabadores pueden escuchar eventos especificando una propiedad `$listen`. Pulse registrará automáticamente los listeners y llamará al método `record` de los grabadores:

```php
<?php

namespace Acme\Recorders;

use Acme\Events\Deployment;
use Illuminate\Support\Facades\Config;
use Laravel\Pulse\Facades\Pulse;

class Deployments
{
    /**
     * The events to listen for.
     *
     * @var array<int, class-string>
     */
    public array $listen = [
        Deployment::class,
    ];

    /**
     * Record the deployment.
     */
    public function record(Deployment $event): void
    {
        $config = Config::get('pulse.recorders.'.static::class);

        Pulse::record(
            // ...
        );
    }
}
```
