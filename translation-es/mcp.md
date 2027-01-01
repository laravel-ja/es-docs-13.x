# Laravel MCP

- [Introducción](#introduction)
- [Instalación](#installation)
    - [Publicación de rutas](#publishing-routes)
- [Creación de servidores](#creating-servers)
    - [Registro de servidores](#server-registration)
    - [Servidores web](#web-servers)
    - [Servidores locales](#local-servers)
    - [Sugerencias de caché](#cache-hints)
- [Herramientas](#tools)
    - [Creación de herramientas](#creating-tools)
    - [Catálogos de herramientas con búsqueda](#searchable-tool-catalogs)
    - [Esquemas de entrada de la herramienta](#tool-input-schemas)
    - [Esquemas de salida de la herramienta](#tool-output-schemas)
    - [Validación de argumentos de la herramienta](#validating-tool-arguments)
    - [Inyección de dependencias de la herramienta](#tool-dependency-injection)
    - [Anotaciones de la herramienta](#tool-annotations)
    - [Registro condicional de herramientas](#conditional-tool-registration)
    - [Respuestas de la herramienta](#tool-responses)
- [Indicaciones](#prompts)
    - [Creación de indicaciones](#creating-prompts)
    - [Argumentos de la indicación](#prompt-arguments)
    - [Validación de argumentos de la indicación](#validating-prompt-arguments)
    - [Inyección de dependencias de la indicación](#prompt-dependency-injection)
    - [Registro condicional de indicaciones](#conditional-prompt-registration)
    - [Respuestas de la indicación](#prompt-responses)
- [Recursos](#resources)
    - [Creación de recursos](#creating-resources)
    - [Plantillas de recursos](#resource-templates)
    - [URI y tipo MIME del recurso](#resource-uri-and-mime-type)
    - [Solicitud del recurso](#resource-request)
    - [Inyección de dependencias del recurso](#resource-dependency-injection)
    - [Anotaciones del recurso](#resource-annotations)
    - [Registro condicional de recursos](#conditional-resource-registration)
    - [Respuestas del recurso](#resource-responses)
- [Aplicaciones](#apps)
    - [Creación de recursos de aplicación](#creating-app-resources)
    - [Renderización de aplicaciones desde las herramientas](#rendering-apps-from-tools)
    - [Visibilidad de herramientas de aplicación](#app-tool-visibility)
    - [Configuración de la aplicación](#app-configuration)
    - [Creación de aplicaciones con Boost](#building-apps-with-boost)
- [Habilidades](#skills)
- [Metadatos](#metadata)
- [Iconos](#icons)
- [Capacidades del cliente](#client-capabilities)
- [Autenticación](#authentication)
    - [OAuth 2.1](#oauth)
    - [Sanctum](#sanctum)
- [Autorización](#authorization)
- [Cliente MCP](#client)
    - [Conexión a servidores](#client-connecting)
    - [Clientes con nombre](#named-clients)
    - [Autenticación del cliente](#client-authentication)
    - [Herramientas](#client-tools)
    - [Indicaciones](#client-prompts)
    - [Recursos](#client-resources)
- [Pruebas de servidores](#testing-servers)
    - [MCP Inspector](#mcp-inspector)
    - [Pruebas unitarias](#unit-tests)

<a name="introduction"></a>
## Introducción

[Laravel MCP](https://github.com/laravel/mcp) ofrece una forma sencilla y elegante de que los clientes de IA interactúen con su aplicación de Laravel a través del [Model Context Protocol](https://modelcontextprotocol.io/docs/getting-started/intro). Ofrece una interfaz expresiva y fluida para definir servidores, herramientas, recursos e indicaciones que posibilitan interacciones impulsadas por IA con su aplicación.

<a name="installation"></a>
## Instalación

Para empezar, instale Laravel MCP en su proyecto mediante el gestor de paquetes Composer:

```shell
composer require laravel/mcp
```

<a name="publishing-routes"></a>
### Publicación de rutas

Después de instalar Laravel MCP, ejecute el comando de Artisan `vendor:publish` para publicar el archivo `routes/ai.php`, donde definirá sus servidores MCP:

```shell
php artisan vendor:publish --tag=ai-routes
```

Este comando crea el archivo `routes/ai.php` en el directorio `routes` de su aplicación, que utilizará para registrar sus servidores MCP.

<a name="creating-servers"></a>
## Creación de servidores

Puede crear un servidor MCP con el comando de Artisan `make:mcp-server`. Los servidores actúan como el punto central de comunicación que expone capacidades MCP como herramientas, recursos e indicaciones a los clientes de IA:

```shell
php artisan make:mcp-server WeatherServer
```

Este comando creará una nueva clase de servidor en el directorio `app/Mcp/Servers`. La clase de servidor generada extiende la clase base `Laravel\Mcp\Server` de Laravel MCP y proporciona atributos y propiedades para configurar el servidor y registrar herramientas, recursos e indicaciones:

```php
<?php

namespace App\Mcp\Servers;

use Laravel\Mcp\Server\Attributes\Instructions;
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Version;
use Laravel\Mcp\Server;

#[Name('Weather Server')]
#[Version('1.0.0')]
#[Instructions('This server provides weather information and forecasts.')]
class WeatherServer extends Server
{
    /**
     * Las herramientas registradas en este servidor MCP
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Tool>>
     */
    protected array $tools = [
        // GetCurrentWeatherTool::class,
    ];

    /**
     * The resources registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Resource>>
     */
    protected array $resources = [
        // WeatherGuidelinesResource::class,
    ];

    /**
     * The prompts registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Prompt>>
     */
    protected array $prompts = [
        // DescribeWeatherPrompt::class,
    ];
}
```

<a name="server-registration"></a>
### Registro de servidores

Una vez creado un servidor, debe registrarlo en su archivo `routes/ai.php` para que sea accesible. Laravel MCP proporciona dos métodos para registrar servidores: `web` para servidores accesibles por HTTP y `local` para servidores de línea de comandos.

<a name="web-servers"></a>
### Servidores web

Los servidores web son los tipos de servidor más comunes y son accesibles mediante solicitudes HTTP POST, lo que los hace ideales para clientes de IA remotos o integraciones basadas en la web. Registre un servidor web con el método `web`:

```php
use App\Mcp\Servers\WeatherServer;
use Laravel\Mcp\Facades\Mcp;

Mcp::web('/mcp/weather', WeatherServer::class);
```

Al igual que las rutas normales, puede aplicar middleware para proteger sus servidores web:

```php
Mcp::web('/mcp/weather', WeatherServer::class)
    ->middleware(['throttle:mcp']);
```

<a name="local-servers"></a>
### Servidores locales

Los servidores locales se ejecutan como comandos de Artisan y son perfectos para crear integraciones locales con asistentes de IA como [Laravel Boost](/docs/{{version}}/installation#installing-laravel-boost). Registre un servidor local con el método `local`:

```php
use App\Mcp\Servers\WeatherServer;
use Laravel\Mcp\Facades\Mcp;

Mcp::local('weather', WeatherServer::class);
```

Una vez registrado, normalmente no necesitará ejecutar manualmente el comando de Artisan `mcp:start`. En su lugar, configure su cliente MCP (agente de IA) para que inicie el servidor o utilice el [MCP Inspector](#mcp-inspector).

<a name="cache-hints"></a>
### Sugerencias de caché

Laravel MCP incluye sugerencias de caché en las respuestas que pueden almacenarse en caché, como el descubrimiento del servidor, los listados de elementos primitivos y las lecturas de recursos. De forma predeterminada, estas respuestas se marcan como privadas con un tiempo de vida de cero milisegundos.

Puede personalizar la sugerencia de caché predeterminada de un servidor con el atributo `Cacheable`:

```php
use Laravel\Mcp\Enums\CacheScope;
use Laravel\Mcp\Server\Attributes\Cacheable;

#[Cacheable(ttlMs: 60_000, scope: CacheScope::Public)]
class WeatherServer extends Server
{
    /**
     * Obtener las sugerencias de caché para métodos MCP individuales
     *
     * @return array<string, \Laravel\Mcp\Server\Attributes\Cacheable>
     */
    protected function cacheHints(): array
    {
        return [
            'tools/list' => new Cacheable(ttlMs: 30_000, scope: CacheScope::Public),
        ];
    }
}
```

El ámbito `CacheScope::Private` limita las respuestas almacenadas en caché al mismo contexto de autorización, mientras que `CacheScope::Public` permite compartir las respuestas entre usuarios. Las sugerencias de caché son orientativas; el cliente MCP o el host determina si una respuesta se almacena realmente en caché. Las sugerencias específicas del método que devuelve `cacheHints` tienen prioridad sobre el atributo `Cacheable` del servidor.

Puede sobrescribir la sugerencia de caché del servidor para un recurso individual aplicando el atributo `Cacheable` a la clase del recurso:

```php
#[Cacheable(ttlMs: 300_000, scope: CacheScope::Public)]
class WeatherGuidelinesResource extends Resource
{
    // ...
}
```

El atributo `Cacheable` de un recurso tiene prioridad sobre la sugerencia específica del método y sobre la sugerencia predeterminada del servidor.

<a name="tools"></a>
## Herramientas

Las herramientas permiten que su servidor exponga funcionalidades que los clientes de IA pueden invocar. Permiten que los modelos de lenguaje realicen acciones, ejecuten código o interactúen con sistemas externos:

```php
<?php

namespace App\Mcp\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\Tool;

#[Description('Fetches the current weather forecast for a specified location.')]
class CurrentWeatherTool extends Tool
{
    /**
     * Manejar la solicitud de la herramienta
     */
    public function handle(Request $request): Response
    {
        $location = $request->get('location');

        // Get weather...

        return Response::text('The weather is...');
    }

    /**
     * Obtener el esquema de entrada de la herramienta
     *
     * @return array<string, \Illuminate\JsonSchema\Types\Type>
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'location' => $schema->string()
                ->description('The location to get the weather for.')
                ->required(),
        ];
    }
}
```

<a name="creating-tools"></a>
### Creación de herramientas

Para crear una herramienta, ejecute el comando de Artisan `make:mcp-tool`:

```shell
php artisan make:mcp-tool CurrentWeatherTool
```

Después de crear una herramienta, regístrela en la propiedad `$tools` de su servidor:

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Tools\CurrentWeatherTool;
use Laravel\Mcp\Server;

class WeatherServer extends Server
{
    /**
     * The tools registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Tool>>
     */
    protected array $tools = [
        CurrentWeatherTool::class,
    ];
}
```

<a name="searchable-tool-catalogs"></a>
### Catálogos de herramientas con búsqueda

Los servidores con muchas herramientas pueden colocar algunas de ellas en un catálogo con búsqueda en lugar de anunciarlas todas al cliente de IA. Un catálogo con búsqueda expone dos herramientas: `search_tools`, que busca en el catálogo por nombre, descripción y esquema de entrada de la herramienta; y `execute_tools`, que invoca una o varias herramientas devueltas por una búsqueda.

Para crear un catálogo con búsqueda, utilice la clase `ToolSearch` como clave de arreglo en la propiedad `$tools` de su servidor:

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Tools\CurrentWeatherTool;
use App\Mcp\Tools\HistoricalWeatherTool;
use App\Mcp\Tools\WeatherAlertsTool;
use Laravel\Mcp\Server;
use Laravel\Mcp\Server\Tools\ToolSearch;

class WeatherServer extends Server
{
    /**
     * The tools registered with this MCP server.
     *
     * @var array<int|string, \Laravel\Mcp\Server\Tool|class-string<\Laravel\Mcp\Server\Tool>|array<int, \Laravel\Mcp\Server\Tool|class-string<\Laravel\Mcp\Server\Tool>>>
     */
    protected array $tools = [
        CurrentWeatherTool::class,

        ToolSearch::class => [
            HistoricalWeatherTool::class,
            WeatherAlertsTool::class,
        ],
    ];
}
```

En este ejemplo, `CurrentWeatherTool` se anuncia directamente, mientras que las herramientas de clima histórico y de alertas meteorológicas están disponibles a través del catálogo con búsqueda. El registro condicional de herramientas se sigue respetando cuando se buscan o ejecutan las herramientas del catálogo.

El número máximo de herramientas que pueden ejecutarse en una llamada a `execute_tools` y el tamaño máximo de respuesta se controlan con los valores de configuración `mcp.tool_search.max_tool_calls` y `mcp.tool_search.max_output_bytes`.

<a name="tool-name-title-description"></a>
#### Nombre, título y descripción de la herramienta

Por defecto, el nombre y el título de la herramienta se derivan del nombre de la clase. Por ejemplo, `CurrentWeatherTool` tendrá el nombre `current-weather-tool` y el título `Current Weather Tool`. Puede personalizar estos valores utilizando los atributos `Name` y `Title`:

```php
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Title;

#[Name('get-optimistic-weather')]
#[Title('Get Optimistic Weather Forecast')]
class CurrentWeatherTool extends Tool
{
    // ...
}
```

Las descripciones de las herramientas no se generan automáticamente. Siempre debe proporcionar una descripción significativa con el atributo `Description`:

```php
use Laravel\Mcp\Server\Attributes\Description;

#[Description('Fetches the current weather forecast for a specified location.')]
class CurrentWeatherTool extends Tool
{
    //
}
```

> [!NOTE]
> La descripción es una parte fundamental de los metadatos de la herramienta, ya que ayuda a los modelos de IA a comprender cuándo y cómo utilizarla de forma eficaz.

<a name="tool-input-schemas"></a>
### Esquemas de entrada de la herramienta

Las herramientas pueden definir esquemas de entrada para especificar qué argumentos aceptan de los clientes de IA. Utilice el constructor `Illuminate\Contracts\JsonSchema\JsonSchema` de Laravel para definir los requisitos de entrada de su herramienta:

```php
<?php

namespace App\Mcp\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Get the tool's input schema.
     *
     * @return array<string, \Illuminate\JsonSchema\Types\Type>
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'location' => $schema->string()
                ->description('The location to get the weather for.')
                ->required(),

            'units' => $schema->string()
                ->enum(['celsius', 'fahrenheit'])
                ->description('The temperature units to use.')
                ->default('celsius'),
        ];
    }
}
```

<a name="tool-output-schemas"></a>
### Esquemas de salida de la herramienta

Las herramientas pueden definir [esquemas de salida](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#output-schema) para especificar la estructura de sus respuestas. Esto permite una mejor integración con los clientes de IA que necesitan resultados de herramientas que puedan procesarse. Utilice el método `outputSchema` para definir la estructura de salida de su herramienta:

```php
<?php

namespace App\Mcp\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Get the tool's output schema.
     *
     * @return array<string, \Illuminate\JsonSchema\Types\Type>
     */
    public function outputSchema(JsonSchema $schema): array
    {
        return [
            'temperature' => $schema->number()
                ->description('Temperature in Celsius')
                ->required(),

            'conditions' => $schema->string()
                ->description('Weather conditions')
                ->required(),

            'humidity' => $schema->integer()
                ->description('Humidity percentage')
                ->required(),
        ];
    }
}
```

<a name="validating-tool-arguments"></a>
### Validación de argumentos de la herramienta

Las definiciones de JSON Schema proporcionan una estructura básica para los argumentos de la herramienta, pero también es posible que desee aplicar reglas de validación más complejas.

Laravel MCP se integra perfectamente con las [funciones de validación](/docs/{{version}}/validation) de Laravel. Puede validar los argumentos entrantes de la herramienta dentro del método `handle` de su herramienta:

```php
<?php

namespace App\Mcp\Tools;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Handle the tool request.
     */
    public function handle(Request $request): Response
    {
        $validated = $request->validate([
            'location' => 'required|string|max:100',
            'units' => 'in:celsius,fahrenheit',
        ]);

        // Obtener datos meteorológicos usando los argumentos validados
    }
}
```

Si la validación falla, los clientes de IA actuarán según los mensajes de error que usted proporcione. Por ello, es fundamental proporcionar mensajes de error claros y accionables:

```php
$validated = $request->validate([
    'location' => ['required','string','max:100'],
    'units' => 'in:celsius,fahrenheit',
],[
    'location.required' => 'You must specify a location to get the weather for. For example, "New York City" or "Tokyo".',
    'units.in' => 'You must specify either "celsius" or "fahrenheit" for the units.',
]);
```

<a name="tool-dependency-injection"></a>
#### Inyección de dependencias de la herramienta

El [contenedor de servicios](/docs/{{version}}/container) de Laravel se utiliza para resolver todas las herramientas. Como resultado, puede declarar el tipo de cualquier dependencia que su herramienta pueda necesitar en su constructor. Las dependencias declaradas se resolverán e inyectarán automáticamente en la instancia de la herramienta:

```php
<?php

namespace App\Mcp\Tools;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Crear una nueva instancia de herramienta
     */
    public function __construct(
        protected WeatherRepository $weather,
    ) {}

    // ...
}
```

Además de la inyección en el constructor, también puede indicar el tipo de las dependencias en el método `handle()` de su herramienta. El contenedor de servicios resolverá e inyectará automáticamente las dependencias cuando se llame al método:

```php
<?php

namespace App\Mcp\Tools;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Handle the tool request.
     */
    public function handle(Request $request, WeatherRepository $weather): Response
    {
        $location = $request->get('location');

        $forecast = $weather->getForecastFor($location);

        // ...
    }
}
```

<a name="tool-annotations"></a>
### Anotaciones de la herramienta

Puede mejorar sus herramientas con [anotaciones](https://modelcontextprotocol.io/specification/2026-07-28/schema#toolannotations) para proporcionar metadatos adicionales a los clientes de IA. Estas anotaciones ayudan a los modelos de IA a comprender el comportamiento y las capacidades de la herramienta. Las anotaciones se añaden a las herramientas mediante atributos:

```php
<?php

namespace App\Mcp\Tools;

use Laravel\Mcp\Server\Tools\Annotations\IsIdempotent;
use Laravel\Mcp\Server\Tools\Annotations\IsReadOnly;
use Laravel\Mcp\Server\Tool;

#[IsIdempotent]
#[IsReadOnly]
class CurrentWeatherTool extends Tool
{
    //
}
```

Las anotaciones disponibles incluyen:

<div class="overflow-auto">

| Anotación         | Tipo    | Descripción                                                                                  |
| ------------------ | ------- | -------------------------------------------------------------------------------------------- |
| `#[IsReadOnly]`    | boolean | Indica que la herramienta no modifica su entorno.                                          |
| `#[IsDestructive]` | boolean | Indica que la herramienta puede realizar actualizaciones destructivas (solo tiene sentido cuando no es de solo lectura).     |
| `#[IsIdempotent]`  | boolean | Indica que llamadas repetidas con los mismos argumentos no tienen efecto adicional (cuando no es de solo lectura). |
| `#[IsOpenWorld]`   | boolean | Indica que la herramienta puede interactuar con entidades externas.                                      |

</div>

Los valores de anotación pueden establecerse explícitamente con argumentos booleanos:

```php
use Laravel\Mcp\Server\Tools\Annotations\IsReadOnly;
use Laravel\Mcp\Server\Tools\Annotations\IsDestructive;
use Laravel\Mcp\Server\Tools\Annotations\IsOpenWorld;
use Laravel\Mcp\Server\Tools\Annotations\IsIdempotent;
use Laravel\Mcp\Server\Tool;

#[IsReadOnly(true)]
#[IsDestructive(false)]
#[IsOpenWorld(false)]
#[IsIdempotent(true)]
class CurrentWeatherTool extends Tool
{
    //
}
```

<a name="conditional-tool-registration"></a>
### Registro condicional de herramientas

Puede registrar herramientas condicionalmente en tiempo de ejecución implementando el método `shouldRegister` en su clase de herramienta. Este método le permite determinar si una herramienta debería estar disponible según el estado de la aplicación, la configuración o los parámetros de la solicitud:

```php
<?php

namespace App\Mcp\Tools;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Determinar si la herramienta debe registrarse
     */
    public function shouldRegister(Request $request): bool
    {
        return $request?->user()?->subscribed() ?? false;
    }
}
```

Cuando el método `shouldRegister` de una herramienta devuelve `false`, no aparecerá en la lista de herramientas disponibles y los clientes de IA no podrán invocarla.

<a name="tool-responses"></a>
### Respuestas de la herramienta

Las herramientas deben devolver una instancia de `Laravel\Mcp\Response`. La clase Response proporciona varios métodos prácticos para crear diferentes tipos de respuestas:

Para respuestas de texto simples, utilice el método `text`:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    // ...

    return Response::text('Weather Summary: Sunny, 72°F');
}
```

Para indicar que se ha producido un error durante la ejecución de la herramienta, utilice el método `error`:

```php
return Response::error('Unable to fetch weather data. Please try again.');
```

Para devolver contenido de imagen o audio, utilice los métodos `image` y `audio`:

```php
return Response::image(file_get_contents(storage_path('weather/radar.png')), 'image/png');

return Response::audio(file_get_contents(storage_path('weather/alert.mp3')), 'audio/mp3');
```

También puede cargar contenido de imagen y audio directamente desde un disco del sistema de archivos de Laravel con el método `fromStorage`. El tipo MIME se detectará automáticamente a partir del archivo:

```php
return Response::fromStorage('weather/radar.png');
```

Si es necesario, puede especificar un disco concreto o sobrescribir el tipo MIME:

```php
return Response::fromStorage('weather/radar.png', disk: 's3');

return Response::fromStorage('weather/radar.png', mimeType: 'image/webp');
```

<a name="multiple-content-responses"></a>
#### Respuestas con contenido múltiple

Las herramientas pueden devolver varios contenidos mediante un arreglo de instancias de `Response`:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 *
 * @return array<int, \Laravel\Mcp\Response>
 */
public function handle(Request $request): array
{
    // ...

    return [
        Response::text('Weather Summary: Sunny, 72°F'),
        Response::text("**Detailed Forecast**\n- Morning: 65°F\n- Afternoon: 78°F\n- Evening: 70°F")
    ];
}
```

<a name="embedded-resource-responses"></a>
#### Respuestas de recursos incrustados

Las herramientas y las indicaciones pueden incrustar el contenido de un recurso directamente en su respuesta utilizando el método `embeddedResource`. La URI, el tipo MIME, las anotaciones y el contenido se toman del método `handle` del recurso, por lo que el cliente de IA recibe el mismo contenido que recibiría al leer el recurso, sin realizar una solicitud separada:

```php
return Response::embeddedResource(WeatherGuidelinesResource::class);
```

Al incrustar una [plantilla de recurso](#resource-templates), pase las variables de la plantilla como segundo argumento. También puede sobrescribir las anotaciones del recurso utilizando el argumento `annotations`:

```php
return Response::embeddedResource(UserFileResource::class, ['userId' => 42, 'fileId' => 'notes.md']);

return Response::embeddedResource(WeatherGuidelinesResource::class, annotations: ['priority' => 0.9]);
```

Para incrustar contenido de texto o blob que no pertenece a una clase de recurso, encadene el método `asResource` a una respuesta `text` o `blob`, proporcionando la URI y un tipo MIME opcional:

```php
return Response::text($report)->asResource('file:///reports/weather.md', 'text/markdown');

return Response::blob($radar)->asResource('file:///images/radar.png', 'image/png');
```

<a name="structured-responses"></a>
#### Respuestas estructuradas

Las herramientas pueden devolver [contenido estructurado](https://modelcontextprotocol.io/specification/2026-07-28/server/tools#structured-content) con el método `structured`. Esto proporciona datos analizables para los clientes de IA manteniendo la compatibilidad retroactiva con una representación de texto codificada en JSON:

```php
return Response::structured([
    'temperature' => 22.5,
    'conditions' => 'Partly cloudy',
    'humidity' => 65,
]);
```

Si necesita proporcionar texto personalizado junto con el contenido estructurado, utilice el método `withStructuredContent` en la fábrica de respuestas:

```php
return Response::make(
    Response::text('Weather is 22.5°C and sunny')
)->withStructuredContent([
    'temperature' => 22.5,
    'conditions' => 'Sunny',
]);
```

<a name="streaming-responses"></a>
#### Respuestas en streaming

Para operaciones de larga duración o transmisión de datos en tiempo real, las herramientas pueden devolver un [generador](https://www.php.net/manual/en/language.generators.overview.php) desde su método `handle`. Esto permite enviar actualizaciones intermedias al cliente antes de la respuesta final:

```php
<?php

namespace App\Mcp\Tools;

use Generator;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class CurrentWeatherTool extends Tool
{
    /**
     * Handle the tool request.
     *
     * @return \Generator<int, \Laravel\Mcp\Response>
     */
    public function handle(Request $request): Generator
    {
        $locations = $request->array('locations');

        foreach ($locations as $index => $location) {
            yield Response::notification('processing/progress', [
                'current' => $index + 1,
                'total' => count($locations),
                'location' => $location,
            ]);

            yield Response::text($this->forecastFor($location));
        }
    }
}
```

Al utilizar servidores basados en la web, las respuestas en streaming abren automáticamente un flujo SSE (Server-Sent Events) y envían cada mensaje generado como un evento al cliente.

Para emitir notificaciones estándar de progreso MCP (`notifications/progress`), genere `Response::progress` desde su generador. Puede proporcionar el valor actual del progreso junto con los argumentos opcionales `total` y `message`:

```php
<?php

namespace App\Mcp\Tools;

use Generator;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Tool;

class ImportFilesTool extends Tool
{
    /**
     * Handle the tool request.
     *
     * @return \Generator<int, \Laravel\Mcp\Response>
     */
    public function handle(Request $request): Generator
    {
        $files = $request->array('files');

        foreach ($files as $index => $file) {
            yield Response::progress(
                $index + 1,
                total: count($files),
                message: "Importing {$file}...",
            );

            $this->import($file);
        }

        yield Response::text('All files imported.');
    }
}
```

El servidor adjunta automáticamente el `_meta.progressToken` de la solicitud a cada notificación de progreso. Si el cliente no incluyó un `progressToken` con la solicitud, las notificaciones de progreso se omiten.

<a name="prompts"></a>
## Indicaciones

Las [indicaciones](https://modelcontextprotocol.io/specification/2026-07-28/server/prompts) permiten que su servidor comparta plantillas de indicaciones reutilizables que los clientes de IA pueden utilizar para interactuar con los modelos de lenguaje. Proporcionan una forma estandarizada de estructurar consultas e interacciones comunes.

<a name="creating-prompts"></a>
### Creación de indicaciones

Para crear una indicación, ejecute el comando de Artisan `make:mcp-prompt`:

```shell
php artisan make:mcp-prompt DescribeWeatherPrompt
```

Después de crear una indicación, regístrela en la propiedad `$prompts` de su servidor:

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Prompts\DescribeWeatherPrompt;
use Laravel\Mcp\Server;

class WeatherServer extends Server
{
    /**
     * The prompts registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Prompt>>
     */
    protected array $prompts = [
        DescribeWeatherPrompt::class,
    ];
}
```

<a name="prompt-name-title-and-description"></a>
#### Nombre, título y descripción de la indicación

Por defecto, el nombre y el título de la indicación se derivan del nombre de la clase. Por ejemplo, `DescribeWeatherPrompt` tendrá el nombre `describe-weather-prompt` y el título `Describe Weather Prompt`. Puede personalizar estos valores utilizando los atributos `Name` y `Title`:

```php
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Title;

#[Name('weather-assistant')]
#[Title('Weather Assistant Prompt')]
class DescribeWeatherPrompt extends Prompt
{
    // ...
}
```

Las descripciones de las indicaciones no se generan automáticamente. Siempre debe proporcionar una descripción significativa con el atributo `Description`:

```php
use Laravel\Mcp\Server\Attributes\Description;

#[Description('Generates a natural-language explanation of the weather for a given location.')]
class DescribeWeatherPrompt extends Prompt
{
    //
}
```

> [!NOTE]
> La descripción es una parte fundamental de los metadatos de la indicación, ya que ayuda a los modelos de IA a comprender cuándo y cómo aprovechar al máximo la indicación.

<a name="prompt-arguments"></a>
### Argumentos de la indicación

Las indicaciones pueden definir argumentos que permiten a los clientes de IA personalizar la plantilla de la indicación con valores concretos. Utilice el método `arguments` para definir qué argumentos acepta su indicación:

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Server\Prompt;
use Laravel\Mcp\Server\Prompts\Argument;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Get the prompt's arguments.
     *
     * @return array<int, \Laravel\Mcp\Server\Prompts\Argument>
     */
    public function arguments(): array
    {
        return [
            new Argument(
                name: 'tone',
                description: 'The tone to use in the weather description (e.g., formal, casual, humorous).',
                required: true,
            ),
        ];
    }
}
```

<a name="validating-prompt-arguments"></a>
### Validación de argumentos de la indicación

Los argumentos de la indicación se validan automáticamente según su definición, pero también es posible que desee aplicar reglas de validación más complejas.

Laravel MCP se integra perfectamente con las [funciones de validación](/docs/{{version}}/validation) de Laravel. Puede validar los argumentos entrantes de la indicación dentro del método `handle` de su indicación:

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Handle the prompt request.
     */
    public function handle(Request $request): Response
    {
        $validated = $request->validate([
            'tone' => 'required|string|max:50',
        ]);

        $tone = $validated['tone'];

        // Generar la respuesta del prompt usando el tono proporcionado
    }
}
```

Si la validación falla, los clientes de IA actuarán según los mensajes de error que usted proporcione. Por ello, es fundamental proporcionar mensajes de error claros y accionables:

```php
$validated = $request->validate([
    'tone' => ['required','string','max:50'],
],[
    'tone.*' => 'You must specify a tone for the weather description. Examples include "formal", "casual", or "humorous".',
]);
```

<a name="prompt-dependency-injection"></a>
### Inyección de dependencias de la indicación

El [contenedor de servicios](/docs/{{version}}/container) de Laravel se utiliza para resolver todas las indicaciones. Como resultado, puede indicar el tipo de cualquier dependencia que su indicación pueda necesitar en su constructor. Las dependencias declaradas se resolverán e inyectarán automáticamente en la instancia de la indicación:

```php
<?php

namespace App\Mcp\Prompts;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Crear una nueva instancia de prompt
     */
    public function __construct(
        protected WeatherRepository $weather,
    ) {}

    //
}
```

Además de la inyección en el constructor, también puede indicar el tipo de las dependencias en el método `handle` de su indicación. El contenedor de servicios resolverá e inyectará automáticamente las dependencias cuando se llame al método:

```php
<?php

namespace App\Mcp\Prompts;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Handle the prompt request.
     */
    public function handle(Request $request, WeatherRepository $weather): Response
    {
        $isAvailable = $weather->isServiceAvailable();

        // ...
    }
}
```

<a name="conditional-prompt-registration"></a>
### Registro condicional de indicaciones

Puede registrar indicaciones condicionalmente en tiempo de ejecución implementando el método `shouldRegister` en su clase de indicación. Este método le permite determinar si una indicación debería estar disponible según el estado de la aplicación, la configuración o los parámetros de la solicitud:

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Prompt;

class CurrentWeatherPrompt extends Prompt
{
    /**
     * Determinar si el prompt debe registrarse
     */
    public function shouldRegister(Request $request): bool
    {
        return $request?->user()?->subscribed() ?? false;
    }
}
```

Cuando el método `shouldRegister` de una indicación devuelve `false`, no aparecerá en la lista de indicaciones disponibles y los clientes de IA no podrán invocarla.

<a name="prompt-responses"></a>
### Respuestas de la indicación

Las indicaciones pueden devolver una sola instancia de `Laravel\Mcp\Response` o un iterable de instancias de `Laravel\Mcp\Response`. Estas respuestas encapsulan el contenido que se enviará al cliente de IA:

```php
<?php

namespace App\Mcp\Prompts;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Prompt;

class DescribeWeatherPrompt extends Prompt
{
    /**
     * Handle the prompt request.
     *
     * @return array<int, \Laravel\Mcp\Response>
     */
    public function handle(Request $request): array
    {
        $tone = $request->string('tone');

        $systemMessage = "You are a helpful weather assistant. Please provide a weather description in a {$tone} tone.";

        $userMessage = "What is the current weather like in New York City?";

        return [
            Response::text($systemMessage)->asAssistant(),
            Response::text($userMessage),
        ];
    }
}
```

Puede utilizar el método `asAssistant()` para indicar que un mensaje de respuesta debe tratarse como procedente del asistente de IA, mientras que los mensajes normales se tratan como entrada del usuario.

<a name="resources"></a>
## Recursos

Los [recursos](https://modelcontextprotocol.io/specification/2026-07-28/server/resources) permiten que su servidor exponga datos y contenido que los clientes de IA pueden leer y utilizar como contexto al interactuar con los modelos de lenguaje. Proporcionan una forma de compartir información estática o dinámica como documentación, configuración o cualquier dato que ayude a fundamentar las respuestas de la IA.

<a name="creating-resources"></a>
## Creación de recursos

Para crear un recurso, ejecute el comando de Artisan `make:mcp-resource`:

```shell
php artisan make:mcp-resource WeatherGuidelinesResource
```

Después de crear un recurso, regístrelo en la propiedad `$resources` de su servidor:

```php
<?php

namespace App\Mcp\Servers;

use App\Mcp\Resources\WeatherGuidelinesResource;
use Laravel\Mcp\Server;

class WeatherServer extends Server
{
    /**
     * The resources registered with this MCP server.
     *
     * @var array<int, class-string<\Laravel\Mcp\Server\Resource>>
     */
    protected array $resources = [
        WeatherGuidelinesResource::class,
    ];
}
```

<a name="resource-name-title-and-description"></a>
#### Nombre, título y descripción del recurso

Por defecto, el nombre y el título del recurso se derivan del nombre de la clase. Por ejemplo, `WeatherGuidelinesResource` tendrá el nombre `weather-guidelines-resource` y el título `Weather Guidelines Resource`. Puede personalizar estos valores utilizando los atributos `Name` y `Title`:

```php
use Laravel\Mcp\Server\Attributes\Name;
use Laravel\Mcp\Server\Attributes\Title;

#[Name('weather-api-docs')]
#[Title('Weather API Documentation')]
class WeatherGuidelinesResource extends Resource
{
    // ...
}
```

Las descripciones de los recursos no se generan automáticamente. Siempre debe proporcionar una descripción significativa con el atributo `Description`:

```php
use Laravel\Mcp\Server\Attributes\Description;

#[Description('Comprehensive guidelines for using the Weather API.')]
class WeatherGuidelinesResource extends Resource
{
    //
}
```

> [!NOTE]
> La descripción es una parte fundamental de los metadatos del recurso, ya que ayuda a los modelos de IA a comprender cuándo y cómo utilizar el recurso de forma eficaz.

<a name="resource-templates"></a>
### Plantillas de recursos

Las [plantillas de recursos](https://modelcontextprotocol.io/specification/2026-07-28/server/resources#resource-templates) permiten que su servidor exponga recursos dinámicos que coincidan con patrones URI con variables. En lugar de definir una URI estática para cada recurso, puede crear un solo recurso que gestione varias URI basándose en un patrón de plantilla.

<a name="creating-resource-templates"></a>
#### Creación de plantillas de recursos

Para crear una plantilla de recurso, implemente la interfaz `HasUriTemplate` en su clase de recurso y defina un método `uriTemplate` que devuelva una instancia de `UriTemplate`:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\Attributes\MimeType;
use Laravel\Mcp\Server\Contracts\HasUriTemplate;
use Laravel\Mcp\Server\Resource;
use Laravel\Mcp\Support\UriTemplate;

#[Description('Access user files by ID')]
#[MimeType('text/plain')]
class UserFileResource extends Resource implements HasUriTemplate
{
    /**
     * Get the URI template for this resource.
     */
    public function uriTemplate(): UriTemplate
    {
        return new UriTemplate('file://users/{userId}/files/{fileId}');
    }

    /**
     * Manejar la solicitud del recurso
     */
    public function handle(Request $request): Response
    {
        $userId = $request->get('userId');
        $fileId = $request->get('fileId');

        // Obtener y devolver el contenido del archivo

        return Response::text($content);
    }
}
```

Cuando un recurso implementa la interfaz `HasUriTemplate`, se registrará como plantilla de recurso en lugar de recurso estático. Los clientes de IA pueden entonces solicitar recursos con URI que coincidan con el patrón de plantilla, y las variables de la URI se extraerán automáticamente y quedarán disponibles en el método `handle` de su recurso.

<a name="uri-template-syntax"></a>
#### Sintaxis de plantillas URI

Las plantillas URI utilizan marcadores de posición entre llaves para definir segmentos variables en la URI:

```php
new UriTemplate('file://users/{userId}');
new UriTemplate('file://users/{userId}/files/{fileId}');
new UriTemplate('https://api.example.com/{version}/{resource}/{id}');
```

<a name="accessing-template-variables"></a>
#### Acceso a variables de la plantilla

Cuando una URI coincide con su plantilla de recurso, las variables extraídas se fusionan automáticamente en la solicitud y puede acceder a ellas con el método `get`:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Contracts\HasUriTemplate;
use Laravel\Mcp\Server\Resource;
use Laravel\Mcp\Support\UriTemplate;

class UserProfileResource extends Resource implements HasUriTemplate
{
    public function uriTemplate(): UriTemplate
    {
        return new UriTemplate('file://users/{userId}/profile');
    }

    public function handle(Request $request): Response
    {
        // Acceder a la variable extraída
        $userId = $request->get('userId');

        // Access the full URI if needed
        $uri = $request->uri();

        // Obtener el perfil del usuario

        return Response::text("Profile for user {$userId}");
    }
}
```

El objeto `Request` proporciona tanto las variables extraídas como la URI original solicitada, lo que le ofrece todo el contexto necesario para procesar la solicitud del recurso.

<a name="resource-uri-and-mime-type"></a>
### URI y tipo MIME del recurso

Cada recurso se identifica mediante una URI única y tiene un tipo MIME asociado que ayuda a los clientes de IA a comprender el formato del recurso.

Por defecto, la URI del recurso se genera a partir del nombre del recurso, por lo que `WeatherGuidelinesResource` tendrá una URI de `file://resources/weather-guidelines-resource`. El tipo MIME predeterminado es `text/plain`.

Puede personalizar estos valores con los atributos `Uri` y `MimeType`:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Server\Attributes\MimeType;
use Laravel\Mcp\Server\Attributes\Uri;
use Laravel\Mcp\Server\Resource;

#[Uri('weather://resources/guidelines')]
#[MimeType('application/pdf')]
class WeatherGuidelinesResource extends Resource
{
}
```

La URI y el tipo MIME ayudan a los clientes de IA a determinar cómo procesar e interpretar el contenido del recurso de forma adecuada.

<a name="resource-request"></a>
### Solicitud del recurso

A diferencia de las herramientas y las indicaciones, los recursos no pueden definir esquemas de entrada ni argumentos. Sin embargo, aún puede interactuar con el objeto de solicitud dentro del método `handle` de su recurso:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Handle the resource request.
     */
    public function handle(Request $request): Response
    {
        // ...
    }
}
```

<a name="resource-dependency-injection"></a>
### Inyección de dependencias del recurso

El [contenedor de servicios](/docs/{{version}}/container) de Laravel se utiliza para resolver todos los recursos. Como resultado, puede indicar el tipo de cualquier dependencia que su recurso pueda necesitar en su constructor. Las dependencias declaradas se resolverán e inyectarán automáticamente en la instancia del recurso:

```php
<?php

namespace App\Mcp\Resources;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Crear una nueva instancia de recurso
     */
    public function __construct(
        protected WeatherRepository $weather,
    ) {}

    // ...
}
```

Además de la inyección en el constructor, también puede indicar el tipo de las dependencias en el método `handle` de su recurso. El contenedor de servicios resolverá e inyectará automáticamente las dependencias cuando se llame al método:

```php
<?php

namespace App\Mcp\Resources;

use App\Repositories\WeatherRepository;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Handle the resource request.
     */
    public function handle(WeatherRepository $weather): Response
    {
        $guidelines = $weather->guidelines();

        return Response::text($guidelines);
    }
}
```

<a name="resource-annotations"></a>
### Anotaciones del recurso

Puede mejorar sus recursos con [anotaciones](https://modelcontextprotocol.io/specification/2026-07-28/schema#annotations) para proporcionar metadatos adicionales a los clientes de IA. Las anotaciones se añaden a los recursos mediante atributos:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Enums\Role;
use Laravel\Mcp\Server\Annotations\Audience;
use Laravel\Mcp\Server\Annotations\LastModified;
use Laravel\Mcp\Server\Annotations\Priority;
use Laravel\Mcp\Server\Resource;

#[Audience(Role::User)]
#[LastModified('2025-01-12T15:00:58Z')]
#[Priority(0.9)]
class UserDashboardResource extends Resource
{
    //
}
```

Las anotaciones disponibles incluyen:

<div class="overflow-auto">

| Anotación        | Tipo          | Descripción                                                                 |
| ----------------- | ------------- | --------------------------------------------------------------------------- |
| `#[Audience]`     | Role o arreglo | Especifica la audiencia prevista (`Role::User`, `Role::Assistant` o ambas). |
| `#[Priority]`     | float         | Puntuación numérica entre 0.0 y 1.0 que indica la importancia del recurso.       |
| `#[LastModified]` | string        | Marca de tiempo ISO 8601 que muestra cuándo se actualizó el recurso por última vez.           |

</div>

<a name="conditional-resource-registration"></a>
### Registro condicional de recursos

Puede registrar recursos condicionalmente en tiempo de ejecución implementando el método `shouldRegister` en su clase de recurso. Este método le permite determinar si un recurso debería estar disponible según el estado de la aplicación, la configuración o los parámetros de la solicitud:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Resource;

class WeatherGuidelinesResource extends Resource
{
    /**
     * Determinar si el recurso debe registrarse
     */
    public function shouldRegister(Request $request): bool
    {
        return $request?->user()?->subscribed() ?? false;
    }
}
```

Cuando el método `shouldRegister` de un recurso devuelve `false`, no aparecerá en la lista de recursos disponibles y los clientes de IA no podrán acceder a él.

<a name="resource-responses"></a>
### Respuestas del recurso

Los recursos deben devolver una instancia de `Laravel\Mcp\Response`. La clase Response proporciona varios métodos prácticos para crear diferentes tipos de respuestas:

Para contenido de texto simple, utilice el método `text`:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the resource request.
 */
public function handle(Request $request): Response
{
    // ...

    return Response::text($weatherData);
}
```

<a name="resource-link-responses"></a>
#### Respuestas con enlaces a recursos

Para devolver un enlace a un recurso, utilice el método `resourceLink`, proporcionando la URI y el nombre. A diferencia de un recurso incrustado, un enlace a un recurso devuelve un puntero URI que el cliente de IA obtiene de forma independiente:

```php
return Response::resourceLink(
    uri: 'file:///data/report.json',
    name: 'monthly-report',
    mimeType: 'application/json',
);
```

También puede pasar una clase o instancia de recurso registrado, que heredará automáticamente la URI, el nombre, el título, la descripción y el tipo MIME del recurso:

```php
return Response::resourceLink(new WeatherForecastResource);
```

<a name="resource-blob-responses"></a>
#### Respuestas blob

Para devolver contenido blob, utilice el método `blob`, proporcionando el contenido blob:

```php
return Response::blob(file_get_contents(storage_path('weather/radar.png')));
```

Al devolver contenido blob, el tipo MIME se determinará a partir del tipo MIME configurado de su recurso:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Server\Attributes\MimeType;
use Laravel\Mcp\Server\Resource;

#[MimeType('image/png')]
class WeatherGuidelinesResource extends Resource
{
    //
}
```

<a name="resource-error-responses"></a>
#### Respuestas de error

Para indicar que se ha producido un error durante la recuperación del recurso, utilice el método `error()`:

```php
return Response::error('Unable to fetch weather data for the specified location.');
```

<a name="apps"></a>
## Aplicaciones

Laravel MCP admite [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview), una extensión del Model Context Protocol que permite a las herramientas renderizar aplicaciones HTML interactivas dentro de iframes aislados en hosts compatibles. Esto le permite crear paneles, formularios, visualizaciones y otras experiencias enriquecidas que van más allá de las respuestas de texto plano.

Una aplicación MCP consta de dos partes que funcionan juntas:

- Un **recurso de aplicación** que devuelve el HTML autocontenido de su aplicación.
- Una **herramienta** vinculada al recurso de aplicación con el atributo `#[RendersApp]`. Cuando se llama a la herramienta, el host obtiene y renderiza el recurso vinculado.

<a name="creating-app-resources"></a>
### Creación de recursos de aplicación

Puede crear un recurso de aplicación con el comando de Artisan `make:mcp-app-resource`:

```shell
php artisan make:mcp-app-resource WeatherDashboardApp
```

Este comando crea dos archivos: una clase PHP en `app/Mcp/Resources` y una vista Blade en `resources/views/mcp`. El nombre de la vista se infiere automáticamente del nombre de la clase. Por ejemplo, `WeatherDashboardApp` se asigna a `mcp.weather-dashboard-app`:

```php
<?php

namespace App\Mcp\Resources;

use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\AppMeta;
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\AppResource;

#[Description('An interactive weather dashboard.')]
#[AppMeta]
class WeatherDashboardApp extends AppResource
{
    /**
     * Handle the app resource request.
     */
    public function handle(Request $request): Response
    {
        return Response::view('mcp.weather-dashboard-app', [
            'title' => $this->title(),
        ]);
    }
}
```

`AppResource` extiende la clase base `Resource` y configura automáticamente el esquema URI `ui://` y el tipo MIME `text/html;profile=mcp-app` requeridos por la especificación de MCP Apps. Como cualquier otro recurso, debe registrarlo en el arreglo `$resources` de su servidor.

La vista Blade generada utiliza el componente `<x-mcp::app>`, que renderiza un documento HTML completo con el SDK MCP del lado del cliente incluido y listo para usar:

```blade
<x-mcp::app :title="$title">
    <x-slot:head>
        <script type="module">
        createMcpApp(async (app) => {
            document.getElementById('run-btn').addEventListener('click', async () => {
                const result = await app.callServerTool('get-weather-data', {});
                document.getElementById('output').textContent = result.content[0]?.text ?? '';
            });
        });
        </script>
    </x-slot:head>

    <div id="app">
        <button id="run-btn">Refresh</button>
        <p id="output"></p>
    </div>
</x-mcp::app>
```

El global `createMcpApp` lo proporciona el SDK incluido y se encarga de conectar el iframe al servidor, aplicar el tema del host y exponer ayudantes como `callServerTool`, `sendMessage`, `openLink` y devoluciones de eventos. Para consultar la API completa del lado del cliente, consulte la [especificación de MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview).

<a name="rendering-apps-from-tools"></a>
### Renderización de aplicaciones desde las herramientas

Para mostrar un recurso de aplicación, vincule una herramienta a él con el atributo `#[RendersApp]`. Cuando se llama a la herramienta, Laravel MCP incluye la URI del recurso en los metadatos de la herramienta para que el host pueda renderizar la aplicación en un iframe aislado:

```php
<?php

namespace App\Mcp\Tools;

use App\Mcp\Resources\WeatherDashboardApp;
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\Server\Attributes\RendersApp;
use Laravel\Mcp\Server\Tool;

#[RendersApp(resource: WeatherDashboardApp::class)]
class ShowWeatherDashboard extends Tool
{
    /**
     * Manejar la solicitud de la herramienta
     */
    public function handle(Request $request): Response
    {
        return Response::text('Weather dashboard loaded.');
    }
}
```

Laravel MCP anuncia automáticamente la extensión `io.modelcontextprotocol/ui` dentro de la capacidad `extensions` del servidor siempre que se registra cualquier `AppResource`, por lo que no se requiere configuración adicional del servidor.

<a name="app-tool-visibility"></a>
### Visibilidad de herramientas de aplicación

Cada herramienta `#[RendersApp]` puede limitar quién puede invocarla mediante el argumento `visibility`. Esto es útil para exponer herramientas privadas, exclusivas de la aplicación, que la interfaz de usuario invoca para cargar o actualizar datos sin hacer que esas herramientas sean visibles para el modelo:

```php
use Laravel\Mcp\Server\Attributes\RendersApp;
use Laravel\Mcp\Server\Ui\Enums\Visibility;

#[RendersApp(resource: WeatherDashboardApp::class, visibility: [Visibility::App])]
class GetWeatherData extends Tool
{
    // ...
}
```

La enumeración `Visibility` tiene dos casos, `Model` y `App`, y su valor predeterminado incluye ambos. Utilice `[Visibility::App]` para acciones del servidor que la interfaz de usuario llama directamente, o `[Visibility::Model]` para que una herramienta no esté disponible para la interfaz de usuario.

<a name="app-configuration"></a>
### Configuración de la aplicación

El atributo `#[AppMeta]` de su recurso de aplicación configura la Content Security Policy del iframe, los permisos del navegador y cualquier script de biblioteca que deba incluirse en el `<head>` de la vista:

```php
use Laravel\Mcp\Server\Attributes\AppMeta;
use Laravel\Mcp\Server\Ui\Enums\Library;
use Laravel\Mcp\Server\Ui\Enums\Permission;

#[AppMeta(
    connectDomains: ['https://api.weather.com'],
    permissions: [Permission::Geolocation],
    libraries: [Library::Tailwind, Library::Alpine],
)]
class WeatherDashboardApp extends AppResource
{
    // ...
}
```

La enumeración `Library` incluye scripts CDN preconfigurados para bibliotecas front-end comunes, como `Library::Tailwind` y `Library::Alpine`, y sus orígenes CDN se fusionan automáticamente en la CSP. La enumeración `Permission` abarca permisos del navegador como `Camera`, `Microphone`, `Geolocation` y `ClipboardWrite`.

Para una configuración calculada o dinámica, sobrescriba el método `appMeta` de su recurso utilizando los constructores fluidos `AppMeta`, `Csp` y `Permissions` del espacio de nombres `Laravel\Mcp\Server\Ui`.

<a name="building-apps-with-boost"></a>
### Creación de aplicaciones con Boost

Laravel MCP incluye una referencia de habilidad dedicada de [Boost](/docs/{{version}}/boost) para crear aplicaciones MCP. Si tiene instalado [Laravel Boost](/docs/{{version}}/boost), su agente de codificación de IA puede invocar la habilidad `mcp-development` y pedirle que le genere un recurso de aplicación, una vista Blade y una herramienta vinculada.

Para consultar la referencia completa del protocolo, incluida la API completa del lado del cliente y los detalles del esquema, consulte la documentación oficial de [MCP Apps](https://modelcontextprotocol.io/extensions/apps/overview).

<a name="skills"></a>
## Habilidades

Laravel MCP admite servir [Agent Skills](https://agentskills.io/specification) a través de la [extensión MCP Skills](https://skills.extensions.modelcontextprotocol.io/specification/beta/skills) (`io.modelcontextprotocol/skills`). Los clientes descubren habilidades mediante `skills/list` y `skills/get` y leen sus archivos a través de `resources/read`.

Cada habilidad reside en un directorio que contiene un archivo `SKILL.md` con frontmatter YAML (`name` coincidente con el nombre del directorio y `description`) junto con cualquier archivo de soporte:

```markdown
---
name: release-checklist
description: Prepare a release using the bundled checklist.
---

# Release Checklist

Read [the checklist](references/checklist.md) before preparing a release.
```

Puede registrar directorios de habilidades directamente en su servidor con la propiedad `$skills`. Las rutas relativas se resuelven desde `resource_path()` y definir `$skills` hace que se anuncien automáticamente la extensión de habilidades y la capacidad `resources`:

```php
use App\Mcp\Skills\ReleaseChecklist;
use Laravel\Mcp\Server;

class ProjectServer extends Server
{
    protected array $skills = [
        'skills/house-style',
        ReleaseChecklist::class,
    ];
}
```

Cuando una habilidad necesita registro condicional o una URI personalizada, genere una clase `Skill` y un archivo `SKILL.md` con el comando de Artisan `make:mcp-skill`:

```shell
php artisan make:mcp-skill ReleaseChecklist
```

Puede definir un método `shouldRegister` (resuelto a través del contenedor) para ocultar la habilidad de todos los endpoints de habilidades y recursos cuando devuelve `false`, y utilizar el atributo `#[Uri]` para personalizar su URI (con el valor predeterminado `skill://{name}/SKILL.md`):

```php
<?php

namespace App\Mcp\Skills;

use Laravel\Mcp\Request;
use Laravel\Mcp\Server\Attributes\Uri;
use Laravel\Mcp\Server\Skill;

#[Uri('skill://engineering/release-checklist/SKILL.md')]
class ReleaseChecklist extends Skill
{
    public function path(): string
    {
        return 'skills/release-checklist';
    }

    public function shouldRegister(Request $request): bool
    {
        return $request->user()?->can('prepare-releases') ?? false;
    }
}
```

Solo `SKILL.md` aparece en `resources/list`, mientras que todos los archivos de soporte del directorio son legibles a través de `resources/read`. Los archivos ocultos y los enlaces simbólicos se omiten, y cada habilidad está limitada a 512 archivos y 16 MiB.

Si sus habilidades no se almacenan en disco, como las habilidades almacenadas en su base de datos, puede definirlas desde su contenido utilizando el método `Skill::make`. El frontmatter `SKILL.md` se genera a partir del nombre y la descripción dados, y las claves del arreglo `files` son las rutas de los archivos de soporte dentro de la habilidad. Dado que la propiedad `$skills` se lee después de que se ejecuta el método `boot` de su servidor, puede construir la lista para cada solicitud:

```php
use App\Models\SkillRecord;
use Laravel\Mcp\Server;
use Laravel\Mcp\Server\Skill;

class ProjectServer extends Server
{
    /**
     * Bootstrap the server.
     */
    protected function boot(): void
    {
        $this->skills = SkillRecord::all()
            ->map(fn (SkillRecord $record) => Skill::make(
                name: $record->name,
                description: $record->description,
                instructions: $record->instructions,
                files: [
                    'references/checklist.md' => $record->checklist,
                ],
            ))
            ->all();
    }
}
```

Las habilidades definidas utilizando `Skill::make` se sirven en `skill://{name}/SKILL.md` y siguen las mismas reglas de nomenclatura y los mismos límites que los directorios de habilidades.

<a name="metadata"></a>
## Metadatos

Laravel MCP también admite el campo `_meta` tal como se define en la [especificación MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic#_meta), requerido por ciertos clientes o integraciones MCP. Los metadatos pueden aplicarse a todas las primitivas MCP, incluidas las herramientas, los recursos y las indicaciones, así como a sus respuestas.

Puede adjuntar metadatos a contenido de respuesta individual con el método `withMeta`:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    return Response::text('The weather is sunny.')
        ->withMeta(['source' => 'weather-api', 'cached' => true]);
}
```

Para los metadatos del resultado que se aplican a todo el contenedor de la respuesta, envuelva sus respuestas con `Response::make` y llame a `withMeta` en la instancia de fábrica de respuestas devuelta:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;
use Laravel\Mcp\ResponseFactory;

/**
 * Manejar la solicitud de la herramienta
 */
public function handle(Request $request): ResponseFactory
{
    return Response::make(
        Response::text('The weather is sunny.')
    )->withMeta(['request_id' => '12345']);
}
```

Para adjuntar metadatos a una herramienta, recurso o indicación en sí, defina una propiedad `$meta` en la clase:

```php
use Laravel\Mcp\Server\Attributes\Description;
use Laravel\Mcp\Server\Tool;

#[Description('Fetches the current weather forecast.')]
class CurrentWeatherTool extends Tool
{
    protected ?array $meta = [
        'version' => '2.0',
        'author' => 'Weather Team',
    ];

    // ...
}
```

<a name="icons"></a>
## Iconos

Los clientes MCP pueden mostrar iconos para su servidor y sus elementos primitivos. Puede declarar iconos en un servidor, herramienta, recurso o indicación con el atributo `Icon`:

```php
use Laravel\Mcp\Enums\IconTheme;
use Laravel\Mcp\Server\Attributes\Icon;

#[Icon('mcp/server.png', mimeType: 'image/png', sizes: ['48x48'])]
#[Icon('mcp/server-dark.svg', theme: IconTheme::Dark)]
class WeatherServer extends Server
{
    // ...
}
```

El atributo `Icon` es repetible, por lo que puede declarar varios iconos para proporcionar diferentes tamaños o variantes de tema claro y oscuro.

Como alternativa, puede definir iconos programáticamente sobrescribiendo el método `icons`, lo cual es útil cuando un icono depende de condiciones en tiempo de ejecución:

```php
use Laravel\Mcp\Schema\Icon;

class CurrentWeatherTool extends Tool
{
    /**
     * Get the tool's icons.
     *
     * @return array<int, Icon>
     */
    public function icons(): array
    {
        return [
            Icon::from('mcp/tool.png', mimeType: 'image/png'),
        ];
    }
}
```

Los iconos definidos mediante el atributo y el método `icons` se combinan automáticamente. Las rutas de iconos se resuelven de la siguiente manera:

<div class="content-list" markdown="1">

- Las rutas con un esquema URI, como `https:` o `data:`, se utilizan tal cual.
- Las rutas relativas se resuelven a una URL utilizando la función auxiliar `asset` de Laravel.

</div>

<a name="client-capabilities"></a>
## Capacidades del cliente

Los clientes MCP anuncian sus capacidades durante la inicialización y las incluyen en las solicitudes. Dentro de cualquier manejador de herramienta, indicación o recurso, puede inspeccionar si el cliente conectado declaró una capacidad utilizando el método `clientSupports` en la instancia de `Laravel\Mcp\Request`, con notación de puntos para capacidades anidadas:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    if ($request->clientSupports('sampling.tools')) {
        // ...
    }

    return Response::text('Done.');
}
```

Los objetos de capacidad declarados como arreglos (incluidos los objetos vacíos como `['sampling' => ['tools' => []]]`) se evalúan como `true`. Los indicadores booleanos de capacidad se devuelven tal como se declararon, por lo que `['roots' => ['listChanged' => true]]` devuelve `true` para `roots.listChanged`, mientras que `['sampling' => ['enabled' => false]]` devuelve `false` para `sampling.enabled`.

Dado que los identificadores de extensión como `io.modelcontextprotocol/ui` contienen puntos, debe utilizar el método `clientSupportsExtension` para determinar si el cliente declaró una extensión. Este método acepta un caso `Laravel\\Mcp\\Enums\\Extension` o una cadena identificadora de extensión:

```php
use Laravel\Mcp\Enums\Extension;

if ($request->clientSupportsExtension(Extension::Ui)) {
    // ...
}

if ($request->clientSupportsExtension('io.modelcontextprotocol/tasks')) {
    // ...
}
```

<a name="authentication"></a>
## Autenticación

Al igual que las rutas, puede autenticar los servidores web MCP con middleware. Añadir autenticación a su servidor MCP requerirá que un usuario se autentique antes de utilizar cualquier capacidad del servidor.

Esta sección abarca a los clientes de IA externos que acceden a **los servidores MCP de su aplicación**. Para conectar su aplicación al servidor MCP de otro servicio utilizando las credenciales de un usuario, consulte en su lugar la [autenticación del cliente](#client-authentication).

Hay dos formas de autenticar el acceso a su servidor MCP: autenticación sencilla basada en tokens mediante [Laravel Sanctum](/docs/{{version}}/sanctum) o cualquier token que se pase mediante el encabezado HTTP `Authorization`. O bien, puede autenticarse mediante OAuth utilizando [Laravel Passport](/docs/{{version}}/passport).

<a name="oauth"></a>
### OAuth 2.1

La forma más sólida de proteger sus servidores web MCP es con OAuth utilizando [Laravel Passport](/docs/{{version}}/passport).

Al autenticar su servidor MCP mediante OAuth, invoque el método `Mcp::oauthRoutes` en su archivo `routes/ai.php` para registrar las rutas necesarias de descubrimiento OAuth2 y registro de clientes. Después, aplique el middleware `auth:api` de Passport a su ruta `Mcp::web` en su archivo `routes/ai.php`:

```php
use App\Mcp\Servers\WeatherExample;
use Laravel\Mcp\Facades\Mcp;

Mcp::oauthRoutes();

Mcp::web('/mcp/weather', WeatherExample::class)
    ->middleware('auth:api');
```

<a name="new-passport-installation"></a>
#### Instalación nueva de Passport

Si su aplicación aún no utiliza Laravel Passport, siga la [guía de instalación y despliegue](/docs/{{version}}/passport#installation) de Passport para añadir Passport a su aplicación. Debería tener un modelo `OAuthenticatable`, un nuevo guard de autenticación y las claves de Passport antes de continuar.

A continuación, debe publicar la vista de autorización de Passport que proporciona Laravel MCP:

```shell
php artisan vendor:publish --tag=mcp-views
```

Después, instruya a Passport para que utilice esta vista con el método `Passport::authorizationView`. Normalmente, este método debería invocarse en el método `boot` del `AppServiceProvider` de su aplicación:

```php
use Laravel\Passport\Passport;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Passport::authorizationView(function ($parameters) {
        return view('mcp.authorize', $parameters);
    });
}
```

Esta vista se mostrará al usuario final durante la autenticación para rechazar o aprobar el intento de autenticación del agente de IA.

![Authorization screen example](data:image/png;base64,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)

> [!NOTE]
> En este escenario, simplemente se utiliza OAuth como capa de traducción hacia el modelo autenticable subyacente. Se ignoran muchos aspectos de OAuth, como los ámbitos.

#### Uso de una instalación existente de Passport

Si su aplicación ya utiliza Laravel Passport, Laravel MCP debería funcionar perfectamente dentro de su instalación existente de Passport, pero los ámbitos personalizados aún no se admiten, ya que OAuth se utiliza principalmente como capa de traducción hacia el modelo autenticable subyacente.

Laravel MCP, mediante el método `Mcp::oauthRoutes` analizado anteriormente, añade, anuncia y utiliza un único ámbito `mcp:use`.

#### Passport frente a Sanctum

OAuth2.1 es el mecanismo de autenticación documentado en la especificación del Model Context Protocol y es el más ampliamente admitido entre los clientes MCP. Por esa razón, recomendamos utilizar Passport cuando sea posible.

Si su aplicación ya utiliza [Sanctum](/docs/{{version}}/sanctum), añadir Passport puede resultar engorroso. En ese caso, recomendamos utilizar Sanctum sin Passport hasta que tenga un requisito claro y necesario de utilizar un cliente MCP que solo admita OAuth.

<a name="rate-limiting-oauth-routes"></a>
#### Limitación de velocidad de las rutas OAuth

Tal como se espera de la especificación MCP y la RFC 7591, la ruta de registro dinámico de clientes registrada por `Mcp::oauthRoutes` es accesible públicamente y permite que cualquier cliente MCP se registre sin autenticación. Como cada registro crea un nuevo cliente OAuth en su base de datos, debe proteger estas rutas con una limitación de velocidad adecuada al tráfico de su aplicación. Puede hacerlo registrando las rutas dentro de un grupo de rutas que aplique el middleware `throttle` de Laravel:

```php
use Illuminate\Support\Facades\Route;
use Laravel\Mcp\Facades\Mcp;

Route::middleware('throttle:10,1')->group(function () {
    Mcp::oauthRoutes();
});
```

Si sus clientes MCP no necesitan registrarse dinámicamente, puede desactivar por completo la ruta de registro de clientes pasando `false` al argumento `registration`:

```php
Mcp::oauthRoutes(registration: false);
```

<a name="sanctum"></a>
### Sanctum

Si desea proteger su servidor MCP utilizando [Sanctum](/docs/{{version}}/sanctum), simplemente añada el middleware de autenticación de Sanctum a su servidor en su archivo `routes/ai.php`. Después, asegúrese de que sus clientes MCP proporcionen un encabezado `Authorization: Bearer <token>` para garantizar una autenticación correcta:

```php
use App\Mcp\Servers\WeatherExample;
use Laravel\Mcp\Facades\Mcp;

Mcp::web('/mcp/demo', WeatherExample::class)
    ->middleware('auth:sanctum');
```

<a name="custom-mcp-authentication"></a>
#### Autenticación MCP personalizada

Si su aplicación emite sus propios tokens de API personalizados, puede autenticar su servidor MCP asignando cualquier middleware que desee a sus rutas `Mcp::web`. Su middleware personalizado puede inspeccionar el encabezado `Authorization` manualmente para autenticar la solicitud MCP entrante.

<a name="authorization"></a>
## Autorización

Puede acceder al usuario autenticado actualmente mediante el método `$request->user()`, lo que le permite realizar [comprobaciones de autorización](/docs/{{version}}/authorization) dentro de sus herramientas y recursos MCP:

```php
use Laravel\Mcp\Request;
use Laravel\Mcp\Response;

/**
 * Handle the tool request.
 */
public function handle(Request $request): Response
{
    if (! $request->user()->can('read-weather')) {
        return Response::error('Permission denied.');
    }

    // ...
}
```

Para obtener orientación sobre cómo proteger clientes y servidores MCP, consulte las [prácticas recomendadas de seguridad](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices) del MCP.

<a name="client"></a>
## Cliente MCP

Además de crear servidores, Laravel MCP incluye un cliente para conectarse a otros servidores MCP, ya sean propios o de terceros. El cliente permite que su aplicación descubra e invoque las herramientas expuestas por un servidor MCP, lo cual es especialmente útil para dar a sus [agentes de IA](/docs/{{version}}/ai-sdk#mcp-tools) acceso a capacidades proporcionadas por servidores MCP externos.

Por ejemplo, una aplicación de chat puede conectarse al servidor MCP de GitHub utilizando el token de GitHub de cada usuario, lo que permite que su agente responda a preguntas sobre los repositorios de ese usuario. En este escenario, su aplicación es el cliente MCP; no necesita crear un servidor MCP ni registrar rutas `Mcp::web`.

<a name="client-connecting"></a>
### Conexión a servidores

Puede conectarse a un servidor MCP accesible por HTTP con el método `Client::web`, pasando la URL del servidor:

```php
use Laravel\Mcp\Client;

$client = Client::web('https://api.githubcopilot.com/mcp/');
```

Para conectarse a un servidor MCP local que se ejecuta como comando, utilice el método `Client::local`, proporcionando el comando y cualquier argumento necesario para iniciar el servidor:

```php
use Laravel\Mcp\Client;

$client = Client::local('php', ['artisan', 'mcp:start']);
```

El cliente se conecta de forma diferida y establece automáticamente la conexión la primera vez que enumera o invoca herramientas. Si necesita gestionar la conexión manualmente, puede usar los métodos `connect`, `connected` y `disconnect`:

```php
$client->connect();

if ($client->connected()) {
    $capabilities = $client->capabilities();
    $server = $client->serverInfo();
}

$client->disconnect();
```

Puede personalizar el tiempo de espera de la solicitud con el método `withTimeout`:

```php
$client = Client::web('https://api.githubcopilot.com/mcp/')->withTimeout(30);
```

<a name="named-clients"></a>
### Clientes con nombre

En lugar de construir un cliente cada vez que lo necesita, puede registrar opcionalmente clientes reutilizables con nombre. El método `registerClient` nombra una conexión saliente; no expone un servidor MCP ni autoriza a un usuario. El registro suele realizarse en el método `boot` de un proveedor de servicios utilizando la fachada `Mcp`:

```php
use Laravel\Mcp\Client;
use Laravel\Mcp\Facades\Mcp;

Mcp::registerClient('github', fn () => Client::web('https://api.githubcopilot.com/mcp/'));
```

Una vez registrado, puede resolver el cliente en cualquier parte de su aplicación por nombre:

```php
use Laravel\Mcp\Facades\Mcp;

$client = Mcp::client('github');
```

Los clientes con nombre se resuelven una vez por solicitud y se desconectan automáticamente al final del ciclo de vida de la solicitud.

<a name="client-authentication"></a>
### Autenticación del cliente

<a name="client-bearer-tokens"></a>
#### Tokens portadores

Para conectarse a un servidor MCP web protegido por un token portador, utilice el método `withToken`. Puede pasar una cadena de token o un closure que resuelva el token de forma diferida:

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Mcp\Client;

$client = Client::web('https://api.githubcopilot.com/mcp/')->withToken(
    config('services.github_mcp.token'),
);

$client = Client::web('https://api.githubcopilot.com/mcp/')->withToken(
    fn () => Auth::user()->github_mcp_token,
);
```

Si ya ha obtenido un token adecuado mediante [Socialite](/docs/{{version}}/socialite) u otro flujo de vinculación de cuentas, páselo a `withToken`; no necesita registrar rutas OAuth de MCP.

<a name="client-oauth"></a>
#### Vinculación de cuentas de usuario con OAuth

Imagine una aplicación de chat en la que los usuarios conectan un servicio de gestión de proyectos y después preguntan a un agente cosas como "¿Cuáles de mis tareas están vencidas?". El servicio externo de gestión de proyectos expone un servidor MCP protegido por OAuth. Su aplicación debe redirigir a cada usuario a la pantalla de consentimiento del servicio, intercambiar su aprobación por un token y almacenar ese token para futuras llamadas a herramientas.

Laravel MCP gestiona este flujo de vinculación de cuentas utilizando `withOAuth` y `Mcp::oAuthRoutesFor`. En primer lugar, registre un cliente con nombre en un proveedor de servicios. Las credenciales del cliente OAuth identifican su aplicación ante el servicio, mientras que `withToken` suministra el token de acceso guardado del usuario conectado al invocar herramientas:

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Mcp\Client;
use Laravel\Mcp\Facades\Mcp;

Mcp::registerClient('projects', fn () => Client::web('https://projects.example.com/mcp')
    ->withOAuth(
        clientId: config('services.projects.client_id'),
        clientSecret: config('services.projects.client_secret'),
    )
    ->withToken(fn () => Auth::user()->projects_token));
```

> [!NOTE]
> Los argumentos `clientId` y `clientSecret` pueden omitirse. Laravel utilizará un [documento de metadatos de ID de cliente](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization/client-registration#client-id-metadata-documents) cuando el servidor de autorización los admita, recurriendo al [registro dinámico de clientes](https://datatracker.ietf.org/doc/html/rfc7591) para servidores heredados.

El servidor de autorización debe anunciar compatibilidad con el método de desafío de código PKCE `S256` en sus metadatos de servidor de autorización. Laravel rechazará el intento de autorización si no se anuncia compatibilidad con PKCE.

A continuación, registre las rutas de vinculación de cuentas en su archivo `routes/ai.php`. La devolución de llamada recibe el nombre del cliente y el `TokenSet` resultante, lo que le permite guardar el token para el usuario que ha iniciado sesión:

```php
use Illuminate\Support\Facades\Auth;
use Laravel\Mcp\Client\OAuth\TokenSet;
use Laravel\Mcp\Facades\Mcp;

Mcp::oAuthRoutesFor('projects', function (string $client, TokenSet $token) {
    Auth::user()->update([
        'projects_token' => $token->accessToken,
    ]);

    return redirect('/chat');
}, middleware: ['web', 'auth']);
```

El método `oAuthRoutesFor` registra tres rutas con nombre: una ruta de conexión (`mcp.oauth.{client}.connect`) que redirige al usuario al servidor de autorización, una ruta de devolución de llamada (`mcp.oauth.{client}.callback`) que intercambia el código de autorización e invoca su controlador, y una ruta pública de documento de metadatos de ID de cliente (`mcp.oauth.{client}.client-metadata`).

Las rutas de conexión y devolución de llamada utilizan el grupo de middleware `web` de forma predeterminada; el ejemplo de vinculación de cuentas anterior añade `auth` para exigir un usuario que haya iniciado sesión. La ruta de metadatos no utiliza este middleware porque el servidor de autorización debe poder recuperarla.

Su botón "Connect Project Service" debería enviar al usuario a la ruta de conexión:

```php
return redirect()->route('mcp.oauth.projects.connect');
```

Laravel redirige al usuario al servicio para aprobar el acceso, intercambia el código de autorización cuando regresa e invoca su devolución de llamada. En solicitudes de chat posteriores, el cliente con nombre utiliza el token guardado. Por ejemplo, un [agente del AI SDK](/docs/{{version}}/ai-sdk#mcp-tools) puede exponer las herramientas del servicio:

```php
public function tools(): iterable
{
    return [
        ...Mcp::client('projects')->tools(),
    ];
}
```

Almacene los tokens utilizando [conversiones cifradas](/docs/{{version}}/eloquent-mutators#encrypted-casting) y ocúltelos de la serialización del modelo. Si el servicio emite tokens que caducan, persista también el token de actualización y la información de caducidad del `TokenSet` y gestione la renovación antes de realizar llamadas a herramientas. Para agentes en cola, resuelva las credenciales a partir de un usuario proporcionado explícitamente en lugar de `Auth::user()`.

> [!NOTE]
> `Mcp::oAuthRoutesFor` conecta a sus usuarios con un servicio externo. En cambio, `Mcp::oauthRoutes` permite que clientes de IA externos se autentiquen en sus propios servidores MCP utilizando Passport. No necesita Passport ni `Mcp::oauthRoutes` para el flujo de vinculación de cuentas descrito anteriormente.

<a name="client-metadata"></a>
#### Metadatos del cliente

El documento de metadatos describe su aplicación como un cliente OAuth público y utiliza la `APP_URL` de su aplicación para generar el ID de cliente y la URL de devolución de llamada. Por lo tanto, debe asegurarse de que la variable de entorno `APP_URL` esté correctamente establecida en producción. Puede personalizar la ruta de metadatos y proporcionar metadatos adicionales con los argumentos `clientMetadataUri` y `clientMetadata`:

```php
use Laravel\Mcp\Client\OAuth\TokenSet;
use Laravel\Mcp\Facades\Mcp;

Mcp::oAuthRoutesFor(
    'projects',
    function (string $client, TokenSet $token) {
        // Store the token...

        return redirect('/dashboard');
    },
    clientMetadataUri: 'oauth/projects/client.json',
    clientMetadata: [
        'client_name' => 'Acme Dashboard',
        'logo_uri' => 'https://acme.com/logo.png',
    ],
);
```

<a name="client-tools"></a>
### Herramientas

Puede recuperar las herramientas expuestas por un servidor MCP con el método `tools`, que devuelve una colección de herramientas indexadas por nombre:

```php
use Laravel\Mcp\Facades\Mcp;

$tools = Mcp::client('github')->tools();

foreach ($tools as $tool) {
    $tool->name;
    $tool->title;
    $tool->description;
    $tool->inputSchema;
}
```

El cliente pagina automáticamente todas las herramientas disponibles. Puede limitar el número de herramientas devueltas con el argumento `limit`:

```php
$tools = Mcp::client('github')->tools(limit: 10);
```

Para invocar una herramienta, utilice el método `callTool`, pasando el nombre de la herramienta y un arreglo de argumentos. La instancia de `ToolResult` que se devuelve expone la respuesta de la herramienta:

```php
use Laravel\Mcp\Facades\Mcp;

$result = Mcp::client('github')->callTool('list_issues', [
    'owner' => 'laravel',
    'repo' => 'framework',
]);

$result->text(); // El contenido de texto de la respuesta
(string) $result; // Equivalente a llamar a text()
$result->isError; // Whether the tool reported an error...
$result->structuredContent;  // Structured content, if any...
```

Como alternativa, puede llamar a una herramienta directamente desde una instancia de herramienta enumerada:

```php
$tools = Mcp::client('github')->tools();

$result = $tools['list_issues']->call([
    'owner' => 'laravel',
    'repo' => 'framework',
]);
```

Si está creando agentes con el [AI SDK de Laravel](/docs/{{version}}/ai-sdk), también puede proporcionar herramientas de un cliente MCP directamente a un agente, lo que permite que el modelo las invoque mientras responde a una indicación. Consulte la sección de [Herramientas MCP](/docs/{{version}}/ai-sdk#mcp-tools) de la documentación del AI SDK para obtener más información.

<a name="client-prompts"></a>
### Indicaciones

Puede recuperar las indicaciones expuestas por un servidor MCP con el método `prompts`, que devuelve una colección de indicaciones indexadas por nombre:

```php
use Laravel\Mcp\Facades\Mcp;

$prompts = Mcp::client('github')->prompts();

foreach ($prompts as $prompt) {
    $prompt->name;
    $prompt->title;
    $prompt->description;
    $prompt->arguments;
}
```

El cliente pagina automáticamente todas las indicaciones disponibles. Puede limitar el número de indicaciones devueltas con el argumento `limit`:

```php
$prompts = Mcp::client('github')->prompts(limit: 10);
```

Para recuperar una indicación, utilice el método `getPrompt`, pasando el nombre de la indicación y un arreglo de argumentos. La instancia devuelta de `PromptResult` expone los mensajes generados:

```php
use Laravel\Mcp\Facades\Mcp;

$result = Mcp::client('github')->getPrompt('issue_to_fix_workflow', [
    'owner' => 'laravel',
    'repo' => 'framework',
    'title' => 'Fix typo in README',
    'description' => 'The installation section has a typo.',
]);

$result->text(); // El contenido de texto de los mensajes
(string) $result; // Equivalente a llamar a text()
$result->messages; // Los mensajes sin procesar devueltos por el prompt
$result->description; // The prompt description, if any...
```

<a name="client-resources"></a>
### Recursos

Puede recuperar los recursos expuestos por un servidor MCP con el método `resources`, que devuelve una colección de recursos indexados por URI:

```php
use Laravel\Mcp\Facades\Mcp;

$resources = Mcp::client('github')->resources();

foreach ($resources as $resource) {
    $resource->uri;
    $resource->name;
    $resource->title;
    $resource->description;
    $resource->mimeType;
    $resource->size;
}
```

El cliente pagina automáticamente todos los recursos disponibles. Puede limitar el número de recursos devueltos con el argumento `limit`:

```php
$resources = Mcp::client('github')->resources(limit: 10);
```

Para leer un recurso, utilice el método `readResource`, pasando la URI del recurso. La instancia devuelta de `ResourceReadResult` expone el contenido del recurso:

```php
use Laravel\Mcp\Facades\Mcp;

$result = Mcp::client('github')->readResource('repo://laravel/framework/contents/README.md');

$result->content(); // El contenido del recurso, decodificando blobs base64 según sea necesario
(string) $result; // Equivalente a llamar a content()
$result->mimeType(); // The MIME type of the resource, if any...
$result->contents; // The raw contents returned by the resource...
```

<a name="testing-servers"></a>
## Pruebas de servidores

Puede probar sus servidores MCP utilizando el MCP Inspector integrado o escribiendo pruebas unitarias.

<a name="mcp-inspector"></a>
### MCP Inspector

El [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector) es una herramienta interactiva para probar y depurar sus servidores MCP. Utilícela para conectarse a su servidor, verificar la autenticación y probar herramientas, recursos e indicaciones.

Puede ejecutar el inspector para cualquier servidor registrado:

```shell
# Web server...
php artisan mcp:inspector mcp/weather

# Local server named "weather"...
php artisan mcp:inspector weather
```

Este comando inicia el MCP Inspector y proporciona los ajustes del cliente que puede copiar en su cliente MCP para asegurarse de que todo esté configurado correctamente. Si su servidor web está protegido por un middleware de autenticación, asegúrese de incluir los encabezados necesarios, como un token portador `Authorization`, al conectarse.

<a name="unit-tests"></a>
### Pruebas unitarias

Puede escribir pruebas unitarias para sus servidores, herramientas, recursos e indicaciones MCP.

Para empezar, cree un nuevo caso de prueba e invoque el elemento primitivo deseado en el servidor que lo registra. Por ejemplo, para probar una herramienta en el `WeatherServer`:

```php tab=Pest
test('tool', function () {
    $response = WeatherServer::tool(CurrentWeatherTool::class, [
        'location' => 'New York City',
        'units' => 'fahrenheit',
    ]);

    $response
        ->assertOk()
        ->assertSee('The current weather in New York City is 72°F and sunny.');
});
```

```php tab=PHPUnit
/**
 * Probar una herramienta
 */
public function test_tool(): void
{
    $response = WeatherServer::tool(CurrentWeatherTool::class, [
        'location' => 'New York City',
        'units' => 'fahrenheit',
    ]);

    $response
        ->assertOk()
        ->assertSee('The current weather in New York City is 72°F and sunny.');
}
```

Del mismo modo, puede probar indicaciones y recursos:

```php
$response = WeatherServer::prompt(...);
$response = WeatherServer::resource(...);
```

También puede actuar como un usuario autenticado encadenando el método `actingAs` antes de invocar el elemento primitivo:

```php
$response = WeatherServer::actingAs($user)->tool(...);
```

Para simular un cliente que anuncia [capacidades del cliente](#client-capabilities) concretas, encadene el método `withClientCapabilities` antes de invocar una herramienta, indicación, recurso o autocompletado. De forma predeterminada, el cliente de prueba no declara ninguna capacidad:

```php
$response = WeatherServer::withClientCapabilities([
    'sampling' => ['tools' => []],
])->tool(CurrentWeatherTool::class);
```

Una vez recibida la respuesta, puede utilizar varios métodos de aserción para verificar el contenido y el estado de la respuesta.

Puede afirmar que una respuesta es correcta utilizando el método `assertOk`. Esto comprueba que la respuesta no tiene errores:

```php
$response->assertOk();
```

Puede afirmar que una respuesta contiene un texto concreto utilizando el método `assertSee`:

```php
$response->assertSee('The current weather in New York City is 72°F and sunny.');
```

Para herramientas que devuelven [contenido estructurado](#structured-responses), puede afirmar conteos, valores en rutas concretas y la estructura de la respuesta:

```php
$response
    ->assertStructuredContentCount(2, 'data')
    ->assertStructuredContentPath('data.0.location', 'New York City')
    ->assertStructuredContentPaths([
        'data.0.temperature' => 72,
        'data.1.temperature' => 68,
    ])
    ->assertStructuredContentStructure([
        'data' => [
            '*' => ['location', 'temperature'],
        ],
    ]);
```

Las rutas admiten notación de puntos. El método `assertStructuredContentPath` también acepta una clausura para determinar si el valor supera una prueba de veracidad determinada:

```php
$response->assertStructuredContentPath('data.0.temperature', fn (int $temperature): bool => $temperature > 70);
```

Están disponibles las siguientes aserciones de contenido estructurado:

| Método | Descripción |
| --- | --- |
| `assertExactStructuredContent($data)` | Afirma que el contenido estructurado coincide exactamente con el arreglo proporcionado. |
| `assertSimilarStructuredContent($data)` | Afirma que el contenido estructurado coincide con el arreglo proporcionado, ignorando el orden. |
| `assertStructuredContentCount($count, $key = null)` | Afirma el número de elementos, opcionalmente en una clave determinada. |
| `assertStructuredContentPath($path, $expect)` | Afirma el valor en una ruta determinada. |
| `assertStructuredContentPaths($paths)` | Afirma varios pares ruta/valor. |
| `assertStructuredContentPathCanonicalizing($path, $expect)` | Afirma los valores en una ruta determinada, ignorando el orden. |
| `assertStructuredContentPathsCanonicalizing($paths)` | Afirma varios pares ruta / valor, ignorando el orden. |
| `assertStructuredContentFragment($data)` | Afirma que un fragmento aparece en cualquier parte del contenido estructurado. |
| `assertStructuredContentFragments($data)` | Afirma que cada fragmento proporcionado aparece en el contenido estructurado. |
| `assertStructuredContentMissing($data)` | Afirma que un fragmento no aparece en el contenido estructurado. |
| `assertStructuredContentMissingExact($data)` | Afirma que un fragmento exacto no aparece en el contenido estructurado. |
| `assertStructuredContentMissingPath($path)` | Afirma que una ruta no existe. |
| `assertStructuredContentMissingPaths($paths)` | Afirma que varias rutas no existen. |
| `assertStructuredContentStructure($structure)` | Afirma que existen las claves proporcionadas, permitiendo claves adicionales. |
| `assertExactStructuredContentStructure($structure)` | Afirma que solo existen las claves proporcionadas. |
| `assertStructuredContentIsArray($key = null)` | Afirma que el contenido estructurado, opcionalmente en una clave determinada, es un arreglo JSON. |
| `assertStructuredContentIsObject($key = null)` | Afirma que el contenido estructurado, opcionalmente en una clave determinada, es un objeto JSON. |

Puede afirmar que una respuesta contiene un error utilizando el método `assertHasErrors`:

```php
$response->assertHasErrors();

$response->assertHasErrors([
    'Something went wrong.',
]);
```

Puede afirmar que una respuesta no contiene un error utilizando el método `assertHasNoErrors`:

```php
$response->assertHasNoErrors();
```

Para afirmar que una respuesta de error JSON-RPC lleva un código de error concreto y, opcionalmente, datos de error en `data`, utilice el método `assertErrorCode`:

```php
$response->assertErrorCode(-32602);

$response->assertErrorCode(-32021, [
    'requiredCapabilities' => ['sampling' => []],
]);
```

Puede afirmar que una respuesta contiene metadatos concretos utilizando los métodos `assertName()`, `assertTitle()` y `assertDescription()`:

```php
$response->assertName('current-weather-tool');
$response->assertTitle('Current Weather Tool');
$response->assertDescription('Fetches the current weather forecast for a specified location.');
```

Puede afirmar que se enviaron notificaciones utilizando los métodos `assertSentNotification` y `assertNotificationCount`:

```php
$response->assertSentNotification('processing/progress', [
    'step' => 1,
    'total' => 5,
]);

$response->assertSentNotification('processing/progress', [
    'step' => 2,
    'total' => 5,
]);

$response->assertNotificationCount(5);
```

Para herramientas en streaming que generan `Response::progress`, puede afirmar las notificaciones de progreso emitidas utilizando el método `assertSentProgress`:

```php
$response
    ->assertSentProgress(1, total: 2, message: 'Importing report.csv...')
    ->assertSentProgress(2, total: 2);
```

Por último, si desea inspeccionar el contenido sin procesar de la respuesta, puede utilizar los métodos `dd` o `dump` para mostrar la respuesta con fines de depuración:

```php
$response->dd();
$response->dump();
```
