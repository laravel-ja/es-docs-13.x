# Agent Kit

- [Introducción](#introduction)
- [Creación de una aplicación](#creating-an-application)
    - [Configuración de su proveedor de IA](#configuring-your-ai-provider)
    - [Estructura de la aplicación](#application-structure)
- [Creación de su primer agente](#building-your-first-agent)
    - [Redacción de las instrucciones](#writing-the-instructions)
    - [Incorporación de una herramienta al agente](#giving-the-agent-a-tool)
    - [Registro del bot](#registering-the-bot)
    - [Chat con el agente](#chatting-with-the-agent)
    - [Evaluación del agente](#evaluating-the-agent)
    - [Despliegue del agente](#deploying-the-agent)
    - [Conexión del agente a Slack](#connecting-the-agent-to-slack)
- [Pasos siguientes](#next-steps)

<a name="introduction"></a>
## Introducción

[Agent Kit](https://github.com/laravel/agent-kit) es un kit inicial de Laravel para crear agentes de IA que trabajan junto a su equipo en Slack, Telegram, GitHub y Microsoft Teams. Reúne el [SDK de IA de Laravel](/docs/{{version}}/ai-sdk) para escribir sus agentes y herramientas, [Laravel Converse](/docs/{{version}}/converse) para conectarlos con las plataformas de chat y [Laravel MCP](/docs/{{version}}/mcp) para invocar herramientas en servidores MCP externos. La memoria de conversaciones, el enrutamiento de webhooks y el procesamiento en cola ya están configurados, para que pueda centrarse en lo que hace su agente.

Agent Kit no incluye un frontend web ni autenticación de usuario. Si desea que los usuarios conversen con su agente en las páginas propias de su aplicación, parta de uno de los [kits iniciales](/docs/{{version}}/starter-kits) completos de Laravel y siga en su lugar la [guía de chat web](/docs/{{version}}/converse#web-chat) de Converse.

<a name="creating-an-application"></a>
## Creación de una aplicación

Agent Kit requiere PHP 8.4 o superior. Cree una nueva aplicación con el comando `create-project` de Composer:

```shell
composer create-project laravel/agent-kit my-agent
```

Este comando instala las dependencias de su aplicación, crea su archivo `.env` y su base de datos SQLite, genera una clave de aplicación y ejecuta sus migraciones de base de datos. A continuación, ejecuta el instalador de [Laravel Boost](/docs/{{version}}/boost), que le pregunta qué agentes de codificación utiliza, como Claude Code o Cursor, y configura las directrices para el SDK de IA, Converse y Agent Kit.

<a name="configuring-your-ai-provider"></a>
### Configuración de su proveedor de IA

Una nueva aplicación utiliza OpenAI de forma predeterminada. Añada su clave de API de OpenAI a `.env`:

```ini
OPENAI_API_KEY=sk-your-key
```

Puede utilizar cualquier proveedor compatible con el [SDK de IA](/docs/{{version}}/ai-sdk#provider-support). Por ejemplo, si prefiere utilizar Anthropic, establezca `ANTHROPIC_API_KEY` en `.env` y cambie la opción `default` en `config/ai.php` por `anthropic`.

<a name="application-structure"></a>
### Estructura de la aplicación

Agent Kit sigue la [estructura de directorios](/docs/{{version}}/structure) de Laravel, reducida para los agentes con algunas adiciones:

<div class="content-list" markdown="1">

- `app/Ai/Agents` contiene sus agentes. Una nueva aplicación comienza con un agente `Assistant`.
- `app/Ai/Tools` contiene las herramientas que sus agentes pueden invocar. Artisan crea este directorio la primera vez que ejecuta `make:tool`.
- `routes/bot.php` registra los bots que conectan sus agentes con las plataformas de chat.
- `tests/Evals` contiene sus evaluaciones, que envían indicaciones reales a sus agentes y califican sus respuestas.

</div>

<a name="building-your-first-agent"></a>
## Creación de su primer agente

Para ver cómo encajan las piezas, crearemos un agente meteorológico que responda preguntas en Slack. Escribirá sus instrucciones, le dará una herramienta que consulta datos meteorológicos en tiempo real, hablará con él en su terminal, verificará sus respuestas con una evaluación y lo conectará a Slack.

<a name="writing-the-instructions"></a>
### Redacción de las instrucciones

Una nueva aplicación comienza con un agente `Assistant` en `app/Ai/Agents/Assistant.php`. La clase define las instrucciones que el agente debe seguir y las herramientas que puede invocar:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Concerns\RemembersConversations;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Promptable;
use Laravel\Ai\Providers\Tools\ProviderTool;
use Stringable;

class Assistant implements Agent, Conversational, HasTools
{
    use Promptable, RemembersConversations;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return <<<'MD'
        You are a helpful assistant.
        MD;
    }

    /**
     * Obtener las herramientas disponibles para el agente
     *
     * @return list<Agent|Tool|ProviderTool>
     */
    public function tools(): iterable
    {
        return [
            // ...Mcp::client('github')->tools(),
        ];
    }
}
```

El trait [`RemembersConversations`](/docs/{{version}}/ai-sdk#remembering-conversations) almacena cada conversación en su base de datos, de modo que el agente conserva los mensajes anteriores de un hilo de Slack en su historial de conversaciones.

El método `instructions` de un agente puede devolver una cadena simple o una [vista Blade](/docs/{{version}}/blade). Devolver una vista le permite incluir datos de la aplicación en tiempo real, como la fecha de hoy, directamente en la indicación. Como una nueva aplicación no incluye un directorio `resources`, cree `resources/views/instructions/assistant.blade.php`:

```blade
You are a weather assistant for a team spread across many cities.

Answer questions about the weather and nothing else. Keep replies to a
sentence or two. You are talking in a chat window, not writing a report.
Always name the city a reading is for.

Today is {{ now()->toFormattedDateString() }}.
```

A continuación, actualice `app/Ai/Agents/Assistant.php` para que su método `instructions` devuelva esa vista:

```php
/**
 * Get the instructions that the agent should follow.
 */
public function instructions(): Stringable|string
{
    return view('instructions.assistant');
}
```

<a name="giving-the-agent-a-tool"></a>
### Incorporación de una herramienta al agente

Las herramientas permiten que un agente consulte datos en tiempo real y realice acciones. Sin una herramienta, el modelo solo puede basarse en lo que aprendió durante su entrenamiento, por lo que no tiene ninguna forma de comprobar el clima de hoy. Genere una herramienta meteorológica con el comando de Artisan `make:tool`:

```shell
php artisan make:tool CurrentWeatherTool
```

Cada herramienta define tres métodos: `description` explica qué hace la herramienta, `schema` declara los argumentos que acepta y `handle` se ejecuta cuando el modelo la invoca. Esta herramienta obtiene datos meteorológicos en tiempo real de [Open-Meteo](https://open-meteo.com), que es gratuita y no requiere una clave de API. Reemplace el contenido de `app/Ai/Tools/CurrentWeatherTool.php` por el siguiente:

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Illuminate\Support\Facades\Http;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class CurrentWeatherTool implements Tool
{
    /**
     * Obtener la descripción del propósito de la herramienta
     */
    public function description(): Stringable|string
    {
        return 'Get the current weather in a city.';
    }

    /**
     * Ejecutar la herramienta
     */
    public function handle(Request $request): Stringable|string
    {
        $city = $request->string('city')->trim()->toString();

        $place = Http::get('https://geocoding-api.open-meteo.com/v1/search', [
            'name' => $city,
            'count' => 1,
        ])->json('results.0');

        if ($place === null) {
            return "No city named [{$city}] could be found. Ask the user to confirm the spelling.";
        }

        $current = Http::get('https://api.open-meteo.com/v1/forecast', [
            'latitude' => $place['latitude'],
            'longitude' => $place['longitude'],
            'current' => 'temperature_2m,wind_speed_10m',
        ])->json('current');

        return "{$place['name']}, {$place['country']}: {$current['temperature_2m']}°C, wind {$current['wind_speed_10m']} km/h.";
    }

    /**
     * Obtener la definición del esquema de la herramienta
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'city' => $schema->string()
                ->description('The city to look up, such as "Lisbon" or "Austin, Texas".')
                ->required(),
        ];
    }
}
```

La primera solicitud resuelve las coordenadas de la ciudad y la segunda obtiene la temperatura actual y la velocidad del viento en esas coordenadas. Si Open-Meteo no encuentra la ciudad, la herramienta devuelve un mensaje sencillo para que el modelo pueda pedir al usuario que compruebe la ortografía. El modelo lee `description` y las descripciones de los argumentos en `schema` para decidir cuándo invocar la herramienta y qué argumentos pasar.

A continuación, registre la herramienta en `app/Ai/Agents/Assistant.php` devolviéndola desde el método `tools`:

```php
use App\Ai\Tools\CurrentWeatherTool;

/**
 * Get the tools available to the agent.
 *
 * @return list<Agent|Tool|ProviderTool>
 */
public function tools(): iterable
{
    return [
        new CurrentWeatherTool,
    ];
}
```

El SDK de IA pasa cada herramienta al modelo con el nombre de su clase, por lo que puede hacer referencia a `CurrentWeatherTool` por su nombre en su indicación. Actualice `resources/views/instructions/assistant.blade.php` para exigir la herramienta en cada pregunta sobre el clima:

```blade
You are a weather assistant for a team spread across many cities.

Use the `CurrentWeatherTool` tool before answering any question about the weather.
It is your only source, so never answer from memory.

Answer questions about the weather and nothing else. Keep replies to a
sentence or two. You are talking in a chat window, not writing a report.
Always name the city a reading is for.

Today is {{ now()->toFormattedDateString() }}.
```

<a name="registering-the-bot"></a>
### Registro del bot

Un [bot](/docs/{{version}}/converse#defining-bots) conecta un agente con una o más plataformas de chat. Registre los bots en `routes/bot.php`, indicando para cada bot un nombre, una clase de agente y las conexiones en las que escucha. Una nueva aplicación registra `Assistant` como `assistant` sin ninguna conexión de plataforma. Reemplace `routes/bot.php` para llamar al bot `weather` y habilitar la conexión `slack`:

```php
<?php

use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('weather', Assistant::class)
    ->connection('slack');
```

El nombre del bot pasa a formar parte de su ruta de webhook, por lo que este bot recibe los eventos de Slack en `/converse/weather/slack`. Una vez conectado, el bot responde a los mensajes directos y a las menciones en el canal. Después de que alguien mencione al bot en un hilo de un canal, Converse suscribe al bot a ese hilo para que las respuestas posteriores no necesiten otra mención.

Para verificar el registro de su bot, ejecute el comando de Artisan `converse:list`:

```shell
php artisan converse:list
```

La salida enumera `weather` como un bot de tipo `agent` que escucha en `slack` y `terminal`. Converse adjunta automáticamente la conexión `terminal` a cada bot para que pueda conversar con él desde la línea de comandos:

```text
+---------+-------+-------------------------+-----------------+----------+-----------+
| Bot     | Kind  | Handlers                | Connections     | Debounce | Schedules |
+---------+-------+-------------------------+-----------------+----------+-----------+
| weather | agent | App\Ai\Agents\Assistant | slack, terminal | 0s       | -         |
+---------+-------+-------------------------+-----------------+----------+-----------+
```

<a name="chatting-with-the-agent"></a>
### Chat con el agente

Antes de conectar su agente a Slack, pruébelo localmente en su terminal con `converse:chat`. El chat por terminal se ejecuta de forma síncrona en su shell, por lo que no necesita un trabajador de la cola, un despliegue ni una aplicación de Slack:

```shell
php artisan converse:chat weather
```

Haga una pregunta sobre el clima. A medida que el agente responde, la terminal muestra cada llamada a la herramienta y su salida, seguidos de la respuesta del agente, el recuento de tokens y el tiempo transcurrido:

```text
 ┌ You ─────────────────────────────────────────────────────────┐
 │ Do I need a jacket in Lisbon?                                │
 └──────────────────────────────────────────────────────────────┘

  ⋮ is thinking...
  ⋮ Running CurrentWeatherTool...
  ⏺ CurrentWeatherTool(city: "Lisbon") 812ms
    ⎿ Lisbon, Portugal: 18.4°C, wind 12.6 km/h.

  weather ───────────────────────────────────────────────────────
  It is 18°C and breezy in Lisbon, so a light jacket is enough.

  498 tokens · 2.4s
```

Escriba `exit` o pulse Escape para salir del chat.

<a name="evaluating-the-agent"></a>
### Evaluación del agente

Como la redacción de un agente varía de una ejecución a otra, las aserciones de cadena exacta son frágiles. Las evaluaciones envían indicaciones reales a su agente y piden a un modelo que evalúe si cada respuesta cumple los criterios que usted describe. Agent Kit incluye el complemento de evaluaciones de [Pest](https://pestphp.com), que proporciona la expectativa `toSatisfy`. Reemplace la evaluación de ejemplo en `tests/Evals/AssistantTest.php` por una prueba para su agente meteorológico:

```php
<?php

use App\Ai\Agents\Assistant;

it('reports the weather for a city', function () {
    expect(Assistant::class)
        ->prompt('Do I need a jacket in Lisbon?')
        ->toSatisfy('Gives the current temperature in Lisbon');
});
```

Como esta evaluación solicita directamente a `Assistant` en lugar de hacerlo a través de un hilo de Converse, el agente no recibe las [herramientas integradas que Converse añade](/docs/{{version}}/converse#agent-tools) durante el chat, como `ListMessages`.

Pest omite las evaluaciones durante las ejecuciones normales de pruebas para que sus pruebas unitarias sigan siendo rápidas y sin coste. Ejecute sus evaluaciones pasando `--evals` al script de Composer `test`:

```shell
composer test -- --evals
```

> [!WARNING]
> Las evaluaciones envían solicitudes en tiempo real a su proveedor de IA y califican cada respuesta con OpenAI de forma predeterminada, por lo que cada ejecución genera costes de API. Para calificar las respuestas con un proveedor diferente, establezca `PEST_EVALS_LARAVEL_SCORING_PROVIDER` y `PEST_EVALS_LARAVEL_SCORING_MODEL` en `.env`.

<a name="deploying-the-agent"></a>
### Despliegue del agente

Antes de conectar su bot a Slack, su aplicación debe ser accesible en una URL HTTPS pública para que Slack pueda verificar su endpoint de webhook y entregar los eventos. La forma más rápida de poner su agente en línea es desplegarlo en [Laravel Cloud](https://cloud.laravel.com), que proporciona a cada entorno un dominio `laravel.cloud` gratuito con HTTPS y le permite adjuntar un dominio personalizado posteriormente.

Suba su aplicación a un repositorio de Git en GitHub, GitLab o Bitbucket y, a continuación, cree una aplicación de Laravel Cloud desde ese repositorio. En la configuración de su entorno, adjunte una base de datos, habilite un trabajador de la cola y añada su variable de entorno `OPENAI_API_KEY` antes de desplegar. Converse procesa cada evento entrante de Slack en su cola, por lo que el bot necesita que un trabajador de la cola esté en ejecución para poder responder.

Una vez desplegado, la URL del webhook de Slack de su bot es el dominio de su entorno seguido de la ruta del webhook del bot:

```text
https://weather-agent.laravel.cloud/converse/weather/slack
```

> [!NOTE]
> Si prefiere probar su agente en Slack antes de desplegarlo, ejecute `composer run dev` para iniciar juntos un servidor de desarrollo local y un trabajador de la cola. Exponga ese servidor con un túnel como [Expose](https://expose.dev), [ngrok](https://ngrok.com) o [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/), e introduzca la URL HTTPS del túnel cuando `converse:setup` le pregunte la URL de su aplicación.

<a name="connecting-the-agent-to-slack"></a>
### Conexión del agente a Slack

Converse conecta su bot con una plataforma de chat mediante el comando de Artisan `converse:setup`. Asegúrese de que su bot ya esté registrado en la conexión `slack` en `routes/bot.php`, porque Converse responde con un código de estado `404` a los webhooks de cualquier conexión en la que un bot no esté registrado. Ejecute el comando de configuración para Slack:

```shell
php artisan converse:setup slack
```

El comando le guía para crear la aplicación de Slack, escribe sus credenciales en su archivo `.env` local y apunta la aplicación de Slack a la URL del webhook de su bot. Copie las variables que `converse:setup` escribió en las variables de su entorno de Laravel Cloud y vuelva a desplegar. A continuación, ejecute de nuevo `php artisan converse:setup slack` e introduzca su URL desplegada. Vuelva a ejecutar este comando cada vez que cambie la URL de su aplicación.

A continuación, invite al bot a cada canal que deba leer enviando `/invite @weather` en el canal. El bot recibe los mensajes directos sin necesidad de una invitación.

Ahora mencione `@weather` en un canal al que lo haya invitado. Mientras `CurrentWeatherTool` se ejecuta, Slack muestra el estado "Running CurrentWeatherTool...", y el bot responde entonces en el hilo.

Si su bot utiliza comandos slash, añádalos en la página **Slash Commands** de su aplicación de Slack, ya que `converse:setup` no los crea por usted. Ejecutar de nuevo `converse:setup slack` también actualiza sus comandos slash existentes para que apunten a la nueva URL.

> [!NOTE]
> Si el bot no responde a una mención, compruebe que su entorno tiene un trabajador de la cola en ejecución y que `OPENAI_API_KEY` está establecida.

<a name="next-steps"></a>
## Pasos siguientes

Ahora que su agente meteorológico responde preguntas en Slack, está listo para ampliar lo que puede hacer. Para devolver salida estructurada, exigir la [aprobación humana de herramientas](/docs/{{version}}/ai-sdk#human-tool-approval), configurar la conmutación por error del proveedor o simular agentes en sus pruebas, consulte la [documentación del SDK de IA](/docs/{{version}}/ai-sdk).

Para enviar tarjetas interactivas, gestionar comandos slash o reaccionar a mensajes en el chat, consulte la [documentación de Converse](/docs/{{version}}/converse). Su sección de [agentes de IA](/docs/{{version}}/converse#ai-agents) explica las [herramientas integradas del agente](/docs/{{version}}/converse#agent-tools), las [aprobaciones de herramientas](/docs/{{version}}/converse#tool-approvals) y los [turnos programados](/docs/{{version}}/converse#scheduled-turns).

También puede conectar su bot a [Telegram](/docs/{{version}}/converse#telegram), [GitHub](/docs/{{version}}/converse#github) o [Microsoft Teams](/docs/{{version}}/converse#microsoft-teams). Añada las conexiones en `routes/bot.php`:

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('weather', Assistant::class)
    ->connection('slack', 'telegram', 'github', 'teams');
```

A continuación, ejecute `converse:setup` para cada conexión nueva, como `php artisan converse:setup telegram`.

Agent Kit también incluye [Laravel MCP](/docs/{{version}}/mcp), y `config/mcp.php` ya define clientes para GitHub, Linear y Playwright. Para dar a su agente las [herramientas de un servidor MCP](/docs/{{version}}/ai-sdk#mcp-tools), devuélvalas desde su método `tools` en `app/Ai/Agents/Assistant.php`:

```php
use App\Ai\Tools\CurrentWeatherTool;
use Laravel\Mcp\Facades\Mcp;

/**
 * Get the tools available to the agent.
 *
 * @return list<Agent|Tool|ProviderTool>
 */
public function tools(): iterable
{
    return [
        new CurrentWeatherTool,
        ...Mcp::client('github')->tools(),
    ];
}
```

El cliente `github` se autentica con un token de acceso personal de GitHub, por lo que establezca `MCP_GITHUB_TOKEN` en `.env` antes de devolver sus herramientas.
