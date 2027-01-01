# SDK de IA de Laravel

- [Introducción](#introduction)
- [Instalación](#installation)
    - [Configuración](#configuration)
    - [URL base personalizadas](#custom-base-urls)
    - [Proveedores compatibles con OpenAI](#openai-compatible-providers)
    - [Proveedores bajo demanda](#on-demand-providers)
    - [Compatibilidad de proveedores](#provider-support)
- [Agentes](#agents)
    - [Envío de prompts](#prompting)
    - [Contexto de la conversación](#conversation-context)
    - [Salida estructurada](#structured-output)
    - [Archivos adjuntos](#attachments)
    - [Streaming](#streaming)
    - [Difusión](#broadcasting)
    - [Encolado](#queueing)
    - [Herramientas](#tools)
    - [Carga diferida de herramientas](#deferred-tool-loading)
    - [Herramientas de almacenamiento de archivos](#file-storage-tools)
    - [Herramientas MCP](#mcp-tools)
    - [Skills](#skills)
    - [Herramientas del proveedor](#provider-tools)
    - [Subagentes](#sub-agents)
    - [Middleware](#middleware)
    - [Agentes anónimos](#anonymous-agents)
    - [Configuración del agente](#agent-configuration)
    - [Opciones del proveedor](#provider-options)
    - [Caché de prompts](#prompt-caching)
- [Aprobación humana de herramientas](#human-tool-approval)
    - [Flujo completo de aprobación](#complete-approval-flow)
- [Imágenes](#images)
- [Audio (TTS)](#audio)
- [Transcripción (STT)](#transcription)
- [Resumen de texto](#text-summarization)
- [Embeddings](#embeddings)
    - [Embeddings multimodales](#multimodal-embeddings)
    - [Consulta de embeddings](#querying-embeddings)
    - [Caché de embeddings](#caching-embeddings)
- [Reordenamiento (reranking)](#reranking)
    - [Reordenamiento de colecciones](#reranking-collections)
- [Clasificación](#classification)
    - [Clasificación de imágenes](#classifying-images)
    - [Decisiones de sí o no](#yes-or-no-decisions)
    - [Selección desde colecciones](#choosing-from-collections)
- [Archivos](#files)
    - [Uso de archivos almacenados en conversaciones](#using-stored-files-in-conversations)
- [Almacenes vectoriales](#vector-stores)
    - [Agregar archivos a los almacenes](#adding-files-to-stores)
    - [Listado de documentos del almacén](#listing-store-documents)
- [Uso](#usage)
- [Conmutación por error (failover)](#failover)
- [Pruebas](#testing)
    - [Agentes](#testing-agents)
    - [Imágenes](#testing-images)
    - [Audio](#testing-audio)
    - [Transcripciones](#testing-transcriptions)
    - [Embeddings](#testing-embeddings)
    - [Reordenamiento](#testing-reranking)
    - [Clasificación](#testing-classification)
    - [Archivos](#testing-files)
    - [Almacenes vectoriales](#testing-vector-stores)
- [Eventos](#events)

<a name="introduction"></a>
## Introducción

El [SDK de IA de Laravel](https://github.com/laravel/ai) ofrece una API unificada y expresiva para interactuar con proveedores de IA como OpenAI, Anthropic, Gemini y muchos otros. Con el SDK de IA, puede crear agentes inteligentes con herramientas y salida estructurada, generar imágenes, sintetizar y transcribir audio, crear embeddings vectoriales y mucho más, todo con una interfaz consistente y adaptada a Laravel.

Para conectar sus agentes a Slack, Telegram, GitHub o al chat web, utilice [Laravel Converse](/docs/{{version}}/converse). Para empezar un nuevo agente con todo ya conectado, utilice [Agent Kit](/docs/{{version}}/agent-kit).

<a name="installation"></a>
## Instalación

Puede instalar el SDK de IA de Laravel mediante Composer:

```shell
composer require laravel/ai
```

A continuación, debe publicar los archivos de configuración y las migraciones del SDK de IA con el comando de Artisan `vendor:publish`:

```shell
php artisan vendor:publish --provider="Laravel\Ai\AiServiceProvider"
```

Por último, debe ejecutar las migraciones de la base de datos de su aplicación. Esto creará las tablas `agent_conversations` y `agent_conversation_messages` que el SDK de IA usa para almacenar las conversaciones:

```shell
php artisan migrate
```

<a name="configuration"></a>
### Configuración

Puede definir las credenciales de su proveedor de IA en el archivo de configuración `config/ai.php` de su aplicación o como variables de entorno en el archivo `.env` de su aplicación:

```ini
ANTHROPIC_API_KEY=
AZURE_OPENAI_API_KEY=
COHERE_API_KEY=
DEEPSEEK_API_KEY=
ELEVENLABS_API_KEY=
GEMINI_API_KEY=
GROQ_API_KEY=
LARAVEL_CLOUD_MODEL_GATEWAY_API_KEY=
MISTRAL_API_KEY=
OLLAMA_API_KEY=
OPENAI_API_KEY=
OPENAI_COMPATIBLE_API_KEY=
OPENAI_COMPATIBLE_URL=
OPENROUTER_API_KEY=
JINA_API_KEY=
TYPESAFE_API_KEY=
VOYAGEAI_API_KEY=
XAI_API_KEY=
```

Los modelos predeterminados utilizados para texto, imágenes, audio, transcripción y embeddings también se pueden configurar en el archivo de configuración `config/ai.php` de su aplicación.

<a name="custom-base-urls"></a>
### URL base personalizadas

De forma predeterminada, el SDK de IA de Laravel se conecta directamente al endpoint público de la API de cada proveedor. Sin embargo, es posible que necesite dirigir las solicitudes a través de un endpoint diferente; por ejemplo, cuando usa un servicio proxy para centralizar la gestión de claves de API, limitar la frecuencia de las solicitudes o dirigir el tráfico a través de una puerta de enlace corporativa.

Puede configurar URL base personalizadas agregando un parámetro `url` a la configuración de su proveedor:

```php
'providers' => [
    'openai' => [
        'driver' => 'openai',
        'key' => env('OPENAI_API_KEY'),
        'url' => env('OPENAI_URL'),
    ],

    'anthropic' => [
        'driver' => 'anthropic',
        'key' => env('ANTHROPIC_API_KEY'),
        'url' => env('ANTHROPIC_URL'),
    ],
],
```

Esto resulta útil cuando se dirigen las solicitudes a través de un servicio proxy (como LiteLLM o Azure OpenAI Gateway) o se usan endpoints alternativos.

Las URL base personalizadas son compatibles con los siguientes proveedores: OpenAI, Anthropic, Gemini, Groq, Cohere, DeepSeek, xAI, OpenRouter y TypeSafe.

<a name="openai-compatible-providers"></a>
### Proveedores compatibles con OpenAI

Si usa una API compatible con OpenAI, como LM Studio, vLLM, Together, Fireworks o una puerta de enlace local, puede configurar un proveedor `openai-compatible`. La opción `url` es obligatoria, mientras que la opción `key` es opcional y se enviará como token bearer cuando esté presente:

```php
'providers' => [
    'local' => [
        'driver' => 'openai-compatible',
        'url' => env('LOCAL_AI_URL'),
        'key' => env('LOCAL_AI_API_KEY'),
    ],
],
```

Una vez configurado, puede usar el proveedor con nombre como cualquier otro proveedor:

```php
agent()->prompt('What is Laravel?', provider: 'local', model: 'local-model');
```

También puede configurar un modelo de texto predeterminado para el proveedor para no tener que pasar un modelo explícitamente:

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'text' => [
            'default' => env('LOCAL_AI_MODEL'),
        ],
    ],
],
```

Puede agregar encabezados HTTP personalizados a cada solicitud saliente del proveedor definiendo un arreglo `headers` en su configuración. Esto resulta útil cuando un endpoint requiere un encabezado adicional de identificación o autenticación más allá del token bearer:

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'headers' => [
        'X-Tenant-Id' => env('LOCAL_AI_TENANT_ID'),
    ],
],
```

Los proveedores compatibles con OpenAI admiten generación de texto, streaming, herramientas, salida estructurada, archivos adjuntos de imagen, embeddings, transcripción y clasificación. Si su endpoint requiere campos adicionales en el cuerpo de la solicitud, proporcione esos valores usando [opciones del proveedor](#provider-options).

<a name="openai-compatible-embeddings"></a>
#### Embeddings compatibles con OpenAI

Como los endpoints arbitrarios no tienen modelos conocidos, debe configurar un modelo de embeddings predeterminado para usar `embeddings()` con un proveedor compatible con OpenAI. También puede configurar un valor fijo de dimensiones; si se omite, la solicitud se envía sin un parámetro `dimensions` y se usan las dimensiones nativas del modelo.

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'embeddings' => [
            'default' => 'text-embedding-qwen3-embedding-0.6b',
            'dimensions' => 1024, // optional
        ],
    ],
],
```

<a name="openai-compatible-transcriptions"></a>
#### Transcripciones compatibles con OpenAI

Del mismo modo, debe configurar un modelo de transcripción predeterminado para usar `Transcription` con un proveedor compatible con OpenAI. El audio se cargará en la ruta `/audio/transcriptions` del endpoint como una solicitud multipart estándar:

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'transcription' => [
            'default' => 'whisper-1',
        ],
    ],
],
```

> [!NOTE]
> Los proveedores compatibles con OpenAI y Groq no admiten la diarización. Invocar el método `diarize` al usar estos proveedores lanzará una excepción.

<a name="openai-compatible-classification"></a>
#### Clasificación compatible con OpenAI

Si su endpoint implementa el endpoint de decisiones de OpenAI, puede usar la [clasificación](#classification) con un proveedor compatible con OpenAI. El SDK envía las preguntas a la ruta `/decisions` del endpoint y admite [archivos adjuntos de imagen](#classifying-images). Como el SDK no sabe qué modelos admite su endpoint, configure un modelo de clasificación predeterminado o pase un modelo al método `classify`:

```php
'local' => [
    'driver' => 'openai-compatible',
    'url' => env('LOCAL_AI_URL'),
    'key' => env('LOCAL_AI_API_KEY'),
    'models' => [
        'classification' => [
            'default' => env('LOCAL_AI_MODEL'),
        ],
    ],
],
```

<a name="on-demand-providers"></a>
### Proveedores bajo demanda

En ocasiones puede necesitar usar credenciales de proveedor que no están definidas en el archivo de configuración de su aplicación, como claves de API almacenadas en su base de datos para cada tenant de una aplicación multi-tenant. Puede usar el método `Ai::build` para crear un proveedor a partir de un arreglo de configuración. El arreglo debe tener la misma estructura que una entrada de proveedor en el archivo de configuración `config/ai.php` de su aplicación:

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Ai;

$response = (new SalesCoach)->prompt('Analyze this sales transcript...', provider: [
    Ai::build([
        'driver' => 'anthropic',
        'key' => $user->anthropic_key,
    ]),
]);
```

Los proveedores bajo demanda se pueden usar en cualquier lugar donde se acepte un proveedor, incluidas las listas de [failover](#failover) y al generar imágenes, audio, transcripciones y embeddings. Para especificar un modelo para un proveedor bajo demanda, incluya un arreglo `models` en su configuración:

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...', provider: [
    Ai::build(['driver' => 'anthropic', 'key' => $user->anthropic_key]),
    Ai::build([
        'driver' => 'openai',
        'key' => $user->openai_key,
        'models' => ['text' => ['default' => 'gpt-6']],
    ]),
]);
```

Cuando un agente siempre debe usar un proveedor bajo demanda, puede devolver el proveedor desde el método `provider` del agente. Como el proveedor se reconstruye cuando se usa el agente, este enfoque también funciona bien para los agentes [encolados](#queueing):

```php
use Laravel\Ai\Ai;
use Laravel\Ai\Providers\Provider;

public function provider(): Provider
{
    return Ai::build($this->user->aiConfiguration());
}
```

> [!NOTE]
> Debe pasar los proveedores bajo demanda dentro de un arreglo, como se muestra en los ejemplos anteriores. Si asigna un `name` a un proveedor bajo demanda en su arreglo de configuración, el nombre no debe coincidir con un proveedor integrado ni con un proveedor definido en su archivo de configuración `config/ai.php`.

<a name="provider-support"></a>
### Compatibilidad de proveedores

El SDK de IA admite una variedad de proveedores en sus distintas características. La siguiente tabla resume qué proveedores están disponibles para cada característica:

<div class="overflow-auto">

| Característica | Proveedores |
|---|---|
| Texto | OpenAI, OpenAI Compatible, Anthropic, Gemini, Azure, Bedrock, Groq, xAI, DeepSeek, Mistral, Ollama, OpenRouter, Cohere, Laravel Cloud |
| Imágenes | OpenAI, Gemini, xAI, Azure, Bedrock, OpenRouter |
| TTS | OpenAI, ElevenLabs, Gemini, Mistral, OpenRouter |
| STT | OpenAI, OpenAI Compatible, ElevenLabs, Groq, Mistral, Gemini, OpenRouter |
| Embeddings | OpenAI, OpenAI Compatible, Gemini, Azure, Bedrock, Cohere, Mistral, Jina, VoyageAI, Ollama, OpenRouter, Laravel Cloud |
| Reordenamiento | Cohere, Jina, VoyageAI, Bedrock, OpenRouter |
| Clasificación | OpenAI, OpenAI Compatible, Gemini, TypeSafe, OpenRouter, Laravel Cloud |
| Archivos | OpenAI, Anthropic, Gemini, Azure, OpenRouter |

</div>

El enum `Laravel\Ai\Enums\Lab` se puede usar para hacer referencia a los proveedores en todo su código en lugar de usar cadenas simples:

```php
use Laravel\Ai\Enums\Lab;

Lab::Anthropic;
Lab::OpenAI;
Lab::OpenAICompatible;
Lab::Gemini;
// ...
```

<a name="agents"></a>
## Agentes

Los agentes son el bloque fundamental para interactuar con proveedores de IA en el SDK de IA de Laravel. Cada agente es una clase PHP dedicada que encapsula las instrucciones, el contexto de la conversación, las herramientas y el esquema de salida necesarios para interactuar con un modelo de lenguaje grande. Piense en un agente como un asistente especializado —un coach de ventas, un analizador de documentos, un bot de soporte— que configura una vez y al que le envía mensajes según sea necesario en toda su aplicación.

Puede crear un agente mediante el comando de Artisan `make:agent`:

```shell
php artisan make:agent SalesCoach

php artisan make:agent SalesCoach --structured
```

Dentro de la clase de agente generada, puede definir el prompt del sistema / las instrucciones, el contexto de los mensajes, las herramientas disponibles y el esquema de salida (si corresponde):

```php
<?php

namespace App\Ai\Agents;

use App\Ai\Tools\RetrievePreviousTranscripts;
use App\Models\History;
use App\Models\User;
use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Messages\Message;
use Laravel\Ai\Promptable;
use Stringable;

class SalesCoach implements Agent, Conversational, HasTools, HasStructuredOutput
{
    use Promptable;

    public function __construct(public User $user) {}

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): Stringable|string
    {
        return 'You are a sales coach, analyzing transcripts and providing feedback and an overall sales strength score.';
    }

    /**
     * Obtener la lista de mensajes que componen la conversación hasta el momento
     */
    public function messages(): iterable
    {
        return History::where('user_id', $this->user->id)
            ->latest()
            ->limit(50)
            ->get()
            ->reverse()
            ->map(function ($message) {
                return new Message($message->role, $message->content);
            })->all();
    }

    /**
     * Obtener las herramientas disponibles para el agente
     *
     * @return Tool[]
     */
    public function tools(): iterable
    {
        return [
            new RetrievePreviousTranscripts,
        ];
    }

    /**
     * Obtener la definición del esquema de salida estructurada del agente
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'feedback' => $schema->string()->required(),
            'score' => $schema->integer()->min(1)->max(10)->required(),
        ];
    }
}
```

<a name="prompting"></a>
### Envío de prompts

Para enviar un prompt a un agente, primero cree una instancia con el método `make` o mediante instanciación estándar y luego llame a `prompt`:

```php
$response = (new SalesCoach)
    ->prompt('Analyze this sales transcript...');

return (string) $response;
```

El método `make` resuelve su agente desde el contenedor, lo que permite la inyección automática de dependencias. También puede pasar argumentos al constructor del agente:

```php
$agent = SalesCoach::make(user: $user);
```

Al pasar argumentos adicionales al método `prompt`, puede anular el proveedor, el modelo o el tiempo de espera HTTP predeterminados al enviar el prompt:

```php
$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: Lab::Anthropic,
    model: 'claude-sonnet-5',
    timeout: 120,
);
```

<a name="raw-http-responses"></a>
#### Respuestas HTTP sin procesar

Toda respuesta devuelta por un agente que genera texto expone la respuesta HTTP sin procesar de la llamada a la API del proveedor subyacente mediante una propiedad `raw`. Esto le da acceso a información específica del proveedor que no forma parte de la respuesta genérica del SDK de IA: encabezados de limitación de solicitudes, ID de solicitud u otros campos exactos de la carga útil:

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

$response->raw; // Illuminate\Http\Client\Response|null

$response->raw->header('X-RateLimit-Remaining-Requests');
$response->raw->json('id');
```

En un ciclo de llamada a herramientas, cada paso conserva la respuesta sin procesar de su propia solicitud:

```php
foreach ($response->steps as $step) {
    $step->raw?->header('X-RateLimit-Remaining-Requests');
}
```

Las respuestas de imagen, transcripción, embeddings, reordenamiento, clasificación y archivos exponen la misma propiedad `raw`. Por ejemplo, puede leer el costo que OpenRouter informa para una solicitud:

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for(['Hello world'])->generate(provider: 'openrouter');

$response->raw?->json('usage.cost');
```

> **Nota:** La propiedad `raw` es `null` al transmitir una respuesta en streaming, al usar el proveedor Bedrock (que realiza sus llamadas a la API mediante el SDK de AWS en lugar de un cliente HTTP), en embeddings servidos por completo desde la [caché](#caching-embeddings), en respuestas serializadas y en respuestas falsas a menos que se proporcione una explícitamente mediante `withRawResponse`.

<a name="conversation-context"></a>
### Contexto de la conversación

Si su agente implementa la interfaz `Conversational`, puede usar el método `messages` para devolver el contexto de la conversación anterior, si corresponde:

```php
/**
 * Get the list of messages comprising the conversation so far.
 */
public function messages(): iterable
{
    return $this->user->history()
        ->latest()
        ->limit(50)
        ->get()
        ->reverse()
        ->map(fn ($message) => new Message(
            $message->role, $message->content,
        ))->all();
}
```

Si su agente no implementa la interfaz `Conversational`, puede usar el método `withMessages` para proporcionar el historial de la conversación para una sola ejecución, como un historial publicado por el frontend de su aplicación:

```php
use Laravel\Ai\Messages\Message;

$response = (new SalesCoach)
    ->withMessages([
        new Message('user', 'Analyze this sales transcript...'),
        new Message('assistant', 'The rep never asked for the close.'),
    ])
    ->prompt('What should they say next time?');
```

Los agentes que implementan la interfaz `Conversational` cargan su propio historial, por lo que combinar ambos enfoques lanzará una `LogicException`.

<a name="remembering-conversations"></a>
#### Memorización de conversaciones

> **Advertencia:** Antes de usar el trait `RemembersConversations`, debe publicar y ejecutar las migraciones del SDK de IA con el comando de Artisan `vendor:publish`. Estas migraciones crearán las tablas de base de datos necesarias para almacenar las conversaciones.

Si desea que Laravel almacene y recupere automáticamente el historial de la conversación de su agente, puede usar el trait `RemembersConversations`. Este trait ofrece una forma sencilla de persistir los mensajes de la conversación en la base de datos sin implementar manualmente la interfaz `Conversational`:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Concerns\RemembersConversations;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\Conversational;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, Conversational
{
    use Promptable, RemembersConversations;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): string
    {
        return 'You are a sales coach...';
    }
}
```

Al usar el trait `RemembersConversations`, no defina manualmente un método `messages` en la clase de su agente. Si existe un método `messages`, tendrá precedencia sobre la implementación del trait y el historial de la conversación no se cargará desde la base de datos.

Para iniciar una nueva conversación para un usuario, llame al método `forUser` antes de enviar el prompt:

```php
$response = (new SalesCoach)->forUser($user)->prompt('Hello!');

$conversationId = $response->conversationId;
```

El ID de la conversación se devuelve en la respuesta y se puede almacenar para referencia futura. Si desea recuperar todas las conversaciones de un usuario con Eloquent, puede agregar el trait `HasConversations` a su modelo de usuario:

```php
<?php

namespace App\Models;

use Illuminate\Foundation\Auth\User as Authenticatable;
use Laravel\Ai\Concerns\HasConversations;

class User extends Authenticatable
{
    use HasConversations;
}
```

Una vez agregado el trait a su modelo, puede recuperar y consultar las conversaciones del usuario mediante la relación `conversations`:

```php
$conversations = $user->conversations()
    ->latest('updated_at')
    ->paginate(20);
```

Para continuar una conversación existente, use el método `continue`:

```php
$response = (new SalesCoach)
    ->continue($conversationId, as: $user)
    ->prompt('Tell me more about that.');
```

El método `continueOrStart` se puede usar para continuar la conversación indicada o iniciar una nueva conversación si el ID indicado es `null`:

```php
$response = (new SalesCoach)
    ->continueOrStart($conversationId, as: $user)
    ->prompt('Hello!');
```

Al usar el trait `RemembersConversations`, los mensajes anteriores se cargan automáticamente y se incluyen en el contexto de la conversación al enviar el prompt. Los mensajes nuevos (tanto del usuario como del asistente) se almacenan automáticamente después de cada interacción. Cada respuesta también contiene los ID de la conversación y de los mensajes almacenados:

```php
$response->conversationId;
$response->userMessageId;
$response->assistantMessageId;
```

De forma predeterminada, el SDK de IA genera un título para cada nueva conversación realizando una solicitud adicional a la IA. Si desea desactivar los títulos de conversación generados por IA, puede establecer la opción de configuración `ai.conversations.generate_title` en `false` en el archivo de configuración `config/ai.php` de su aplicación:

```php
'conversations' => [
    'generate_title' => false,
],
```

Cuando los títulos de conversación generados por IA están desactivados, se utilizará en su lugar una versión truncada del prompt inicial como título de la conversación.

<a name="conversation-participants"></a>
#### Participantes de la conversación

Aunque los usuarios son los participantes más comunes en una conversación, las conversaciones pueden pertenecer a cualquier modelo de Eloquent. Use el método `forParticipant` para iniciar una conversación para otro tipo de modelo:

```php
$response = (new SalesCoach)
    ->forParticipant($team)
    ->prompt('Review our latest sales results.');
```

La clase morph y la clave primaria del participante se almacenan junto con la conversación. Por lo tanto, modelos de distintos tipos que tengan la misma clave primaria, como el `User` con ID `1` y el `Team` con ID `1`, tienen historiales de conversación separados. El método `forUser` es un alias de `forParticipant`.

Puede continuar la conversación más reciente del participante con el agente usando el método `continueLastConversation`. Las conversaciones tienen un ámbito limitado al agente, por lo que solo se continuarán las conversaciones en las que el agente haya participado:

```php
$response = (new SalesCoach)
    ->continueLastConversation($team)
    ->prompt('Tell me more about that.');
```

Al continuar una conversación específica, pase el participante al método `continue`:

```php
$response = (new SalesCoach)
    ->continue($conversationId, as: $team)
    ->prompt('Tell me more about that.');
```

El trait `HasConversations` se puede agregar a cualquier modelo de Eloquent que participe en conversaciones. La relación `conversations` resultante es una relación polimórfica con ámbito limitado al tipo y la clave primaria de ese modelo. También puede acceder al participante propietario de una conversación mediante su relación inversa:

```php
$conversations = $team->conversations;

$participant = $conversation->participant;
```

Si su aplicación usa varios tipos de modelos de participante, considere definir un [mapa morph de Eloquent](/docs/{{version}}/eloquent-relationships#custom-polymorphic-types) para que los tipos de participante almacenados no estén acoplados a los nombres de clase de sus modelos.

> [!WARNING]
> Los métodos `continue` y `continueOrStart` no verifican que el participante indicado sea el propietario de la conversación. Su aplicación debe autorizar el acceso a la conversación antes de continuarla.

<a name="inspecting-stored-conversations"></a>
#### Inspección de conversaciones almacenadas

Al mostrar una conversación a sus usuarios, a menudo necesita detalles como los ID de los mensajes, las marcas de tiempo y las llamadas a herramientas. Puede resolver el almacén de conversaciones desde el contenedor de servicios para leer los mensajes almacenados sin consultar directamente las tablas del SDK de IA:

```php
use Laravel\Ai\Contracts\ConversationStore;

$store = app(ConversationStore::class);
```

Los mensajes se paginan de más recientes a más antiguos usando un cursor y se devuelven como instancias de `StoredMessage`, que contienen el ID de cada mensaje, sus marcas de tiempo, el uso, los metadatos y los archivos adjuntos:

```php
$messages = $store->paginateConversationMessages($conversationId, perPage: 25);

foreach ($messages as $message) {
    $message->id;
    $message->role;
    $message->content;
    $message->createdAt;
    $message->usage;
    $message->status;
}
```

Cada turno, que consiste en un prompt del usuario y la respuesta del asistente, se almacena como una lista de pasos. Un paso es una sola solicitud al proveedor, por lo que un turno en el que el modelo llama a herramientas contendrá varios pasos. Cada resultado de herramienta se registra en la llamada a herramienta que lo produjo. Los métodos `toolCalls`, `providerToolCalls` y `toolResults` aplanan estos pasos en orden, por lo que no necesita recorrerlos usted mismo:

```php
$message->steps;

$message->toolCalls();
$message->providerToolCalls();
$message->toolResults();
```

Una llamada a herramienta contiene un `result` una vez que se ha ejecutado. Las llamadas a herramienta que contienen un `approval_reason` pero ningún `result` siguen esperando una [aprobación de herramienta](#human-tool-approval).

La propiedad `status` contiene una instancia de `Laravel\Ai\Enums\MessageStatus`. Un turno que falló a medio camino se almacena como `Failed` junto con los pasos que ya había completado, por lo que las llamadas a herramienta ejecutadas antes del fallo permanecen en el historial. Cuando la conversación continúa, cualquier llamada a herramienta sin un resultado registrado se envía al modelo marcada como interrumpida, ya que Laravel no puede determinar si se ejecutó.

Antes de continuar una conversación mediante un ID proporcionado por el frontend de su aplicación, debe verificar que la conversación se haya almacenado para el participante indicado:

```php
abort_unless($store->conversationBelongsTo(
    $conversationId, $user->getMorphClass(), $user->getKey()
), 403);
```

Si el turno más reciente está pausado a la espera de una [aprobación de herramienta](#human-tool-approval), puede mostrar sus llamadas a herramienta pendientes después de una recarga de página sin reanudar la ejecución:

```php
foreach ($store->pendingApprovalsFor($conversationId) as $approval) {
    // $approval->id, $approval->tool, $approval->arguments, $approval->reason...
}
```

Estos métodos están definidos por los contratos `PaginatesConversations`, `VerifiesConversationOwnership` y `ResolvesPendingApprovals`. El almacén de base de datos incluido implementa los tres, mientras que un almacén personalizado puede implementar solo los contratos que necesite.

<a name="structured-output"></a>
### Salida estructurada

Si desea que su agente devuelva salida estructurada, implemente la interfaz `HasStructuredOutput`, que requiere que su agente defina un método `schema`:

```php
<?php

namespace App\Ai\Agents;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasStructuredOutput
{
    use Promptable;

    // ...

    /**
     * Get the agent's structured output schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'score' => $schema->integer()->required(),
        ];
    }
}
```

Al enviar un prompt a un agente que devuelve salida estructurada, puede acceder a la `StructuredAgentResponse` devuelta como un arreglo:

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

return $response['score'];
```

<a name="structured-output-nested-objects"></a>
#### Objetos anidados

Para definir salida estructurada anidada, use el método `object` con un closure:

```php
<?php

namespace App\Ai\Agents;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasStructuredOutput;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasStructuredOutput
{
    use Promptable;

    // ...

    /**
     * Get the agent's structured output schema definition.
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'score' => $schema->integer()->required(),
            'metadata' => $schema->object(fn ($schema) => [
                'confidence' => $schema->string()->enum(['low', 'medium', 'high'])->required(),
                'language' => $schema->string()->required(),
            ])->required(),
        ];
    }
}
```

<a name="structured-output-arrays-of-objects"></a>
#### Arreglos de objetos

Si su agente debe devolver una lista de elementos estructurados, combine los métodos `array` y `object`:

```php
public function schema(JsonSchema $schema): array
{
    return [
        'feedback' => $schema->array()
            ->items(
                $schema->object(fn ($schema) => [
                    'comment' => $schema->string()->required(),
                    'score' => $schema->integer()->required(),
                ])
            )
            ->required(),
    ];
}
```

Si un valor puede coincidir con uno de varios esquemas, use el método `anyOf`:

```php
public function schema(JsonSchema $schema): array
{
    return [
        'content' => $schema->anyOf([
            $schema->object(fn ($schema) => [
                'type' => $schema->string()->enum(['article'])->required(),
                'title' => $schema->string()->required(),
            ]),
            $schema->object(fn ($schema) => [
                'type' => $schema->string()->enum(['image'])->required(),
                'url' => $schema->string()->required(),
            ]),
        ])->required(),
    ];
}
```

<a name="attachments"></a>
### Archivos adjuntos

Al enviar un prompt, también puede pasar archivos adjuntos junto con el prompt para permitir que el modelo inspeccione imágenes y documentos:

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Files;

$response = (new SalesCoach)->prompt(
    'Analyze the attached sales transcript...',
    attachments: [
        Files\Document::fromStorage('transcript.pdf'), // Attach a document from a filesystem disk...
        Files\Document::fromPath('/home/laravel/transcript.md'), // Attach a document from a local path...
        $request->file('transcript'), // Attach an uploaded file...
    ]
);
```

Del mismo modo, la clase `Laravel\Ai\Files\Image` se puede usar para adjuntar imágenes a un prompt:

```php
use App\Ai\Agents\ImageAnalyzer;
use Laravel\Ai\Files;

$response = (new ImageAnalyzer)->prompt(
    'What is in this image?',
    attachments: [
        Files\Image::fromStorage('photo.jpg'), // Attach an image from a filesystem disk...
        Files\Image::fromPath('/home/laravel/photo.jpg'), // Attach an image from a local path...
        $request->file('photo'), // Attach an uploaded file...
    ]
);
```

<a name="streaming"></a>
### Streaming

Puede transmitir la respuesta de un agente en streaming invocando el método `stream`. La `StreamableAgentResponse` devuelta se puede devolver desde una ruta para enviar automáticamente una respuesta en streaming (SSE) al cliente:

```php
use App\Ai\Agents\SalesCoach;

Route::get('/coach', function () {
    return (new SalesCoach)->stream('Analyze this sales transcript...');
});
```

El método `then` se puede usar para proporcionar un closure que se invocará cuando toda la respuesta se haya transmitido al cliente:

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Responses\StreamedAgentResponse;

Route::get('/coach', function () {
    return (new SalesCoach)
        ->stream('Analyze this sales transcript...')
        ->then(function (StreamedAgentResponse $response) {
            // $response->text, $response->events, $response->usage...
        });
});
```

Como alternativa, puede recorrer manualmente los eventos transmitidos:

```php
$stream = (new SalesCoach)->stream('Analyze this sales transcript...');

foreach ($stream as $event) {
    // ...
}
```

La respuesta también contiene el razonamiento del modelo y las fuentes que citó. Ambos se almacenan junto con el mensaje del asistente cuando se usa el trait `RemembersConversations`:

```php
use Laravel\Ai\Responses\StreamedAgentResponse;

(new SalesCoach)
    ->stream('Analyze this sales transcript...')
    ->then(function (StreamedAgentResponse $response) {
        $response->reasoning; // '' a menos que el modelo haya devuelto texto de razonamiento
        $response->meta->citations;
    });
```

El razonamiento también está disponible en las respuestas devueltas por el método `prompt`.

<a name="streaming-using-the-vercel-ai-sdk-protocol"></a>
<a name="stream-protocols"></a>
#### Protocolos de streaming

De forma predeterminada, las respuestas en streaming usan el propio formato de eventos del SDK de IA. Sin embargo, puede usar en su lugar un protocolo de streaming para el frontend, lo que le permite combinar su agente con una interfaz de chat existente en lugar de crear la suya.

Puede transmitir los eventos usando el [protocolo de streaming del SDK de IA de Vercel](https://ai-sdk.dev/docs/ai-sdk-ui/stream-protocol) invocando el método `usingVercelDataProtocol` en la respuesta que admite streaming:

```php
use App\Ai\Agents\SalesCoach;

Route::get('/coach', function () {
    return (new SalesCoach)
        ->stream('Analyze this sales transcript...')
        ->usingVercelDataProtocol();
});
```

Puede pasar un ID de mensaje si el frontend de su aplicación asigna el suyo:

```php
->usingVercelDataProtocol($request->string('messageId'));
```

Como alternativa, el método `usingAgentUserInteractionProtocol` se puede usar para transmitir usando el [protocolo Agent User Interaction (AG-UI)](https://docs.ag-ui.com):

```php
Route::post('/coach', function (Request $request) {
    return (new SalesCoach)
        ->forUser($request->user())
        ->stream($request->string('prompt'))
        ->usingAgentUserInteractionProtocol();
});
```

Los argumentos `threadId` y `runId` son opcionales y por defecto corresponden al ID de la conversación y al ID de invocación:

```php
->usingAgentUserInteractionProtocol(
    threadId: $request->input('threadId'),
    runId: $request->input('runId'),
);
```

Para usar un protocolo que el SDK de IA no implementa, puede pasar su propia implementación de `Laravel\Ai\Streaming\Protocols\StreamProtocol` al método `usingProtocol`:

```php
use App\Ai\Protocols\CustomProtocol;

return (new SalesCoach)
    ->stream('Analyze this sales transcript...')
    ->usingProtocol(new CustomProtocol);
```

<a name="chat-requests"></a>
<a name="frontend-integration"></a>
#### Integración con el frontend

Para agregar una interfaz de chat a las páginas de su aplicación, utilice el [chat web de Laravel Converse](/docs/{{version}}/converse#web-chat).

Si está creando su propia interfaz con una biblioteca como `useChat` de Vercel o CopilotKit, su aplicación solo necesita encargarse de las solicitudes que envía. Cada solicitud contiene el historial de la conversación, el mensaje más reciente del usuario y cualquier respuesta de aprobación de herramientas.

Los métodos `Vercel::chat` y `AgentUserInteraction::chat` convierten dicha solicitud en un objeto que se puede pasar directamente al método `stream` de un agente:

```php
use Laravel\Ai\Vercel\Vercel;

Route::post('/chat', function (Request $request) {
    $chat = Vercel::chat($request);

    return (new SupportAgent)
        ->withMessages($chat->history())
        ->stream($chat)
        ->usingProtocol($chat->protocol());
});
```

Si la solicitud contiene [decisiones de aprobación](#human-tool-approval), la ejecución del agente se reanudará a partir de esas decisiones. En caso contrario, se enviará al agente un prompt con el mensaje más reciente del usuario y los archivos adjuntos de la solicitud. El método `protocol` devuelve el protocolo usado por el cliente.

> [!NOTE]
> Los agentes que implementan la interfaz `Conversational` cargan su propio historial, por lo que el método `withMessages` se puede omitir.

El método `AgentUserInteraction::chat` proporciona la misma API para clientes AG-UI, además de los ID de hilo y de ejecución de la solicitud:

```php
use Laravel\Ai\AgentUserInteraction\AgentUserInteraction;

$chat = AgentUserInteraction::chat($request);

$chat->threadId();
$chat->runId();
```

También puede convertir los mensajes almacenados de nuevo al formato que espera un cliente, lo que permite al cliente mostrar una conversación anterior, por ejemplo después de una recarga de página:

```php
$messages = $conversation->messages()->oldest()->get();

return ['messages' => Vercel::toUiMessages($messages)];
```

El método `AgentUserInteraction::toClientState` realiza la misma conversión para clientes AG-UI, además de devolver cualquier interrupción de aprobación pendiente:

```php
return AgentUserInteraction::toClientState($messages);
```

<a name="broadcasting"></a>
### Difusión

Puede difundir eventos en streaming de varias formas distintas. Primero, puede simplemente invocar el método `broadcast` o `broadcastNow` en un evento en streaming:

```php
use App\Ai\Agents\SalesCoach;
use Illuminate\Broadcasting\Channel;

$stream = (new SalesCoach)->stream('Analyze this sales transcript...');

foreach ($stream as $event) {
    $event->broadcast(new Channel('channel-name'));
}
```

O bien, puede invocar el método `broadcastOnQueue` de un agente para encolar la operación del agente y difundir los eventos en streaming a medida que estén disponibles:

```php
(new SalesCoach)->broadcastOnQueue(
    'Analyze this sales transcript...',
    new Channel('channel-name'),
);
```

Cada evento se difunde con su tipo, como `stream_start`, `text_delta`, `tool_call`, `tool_result` y `stream_end`. Los errores devueltos por el proveedor siempre se difunden como `error`, y el código de error propio del proveedor está disponible en la clave `type` de la carga útil. Cuando una difusión encolada falla, se difunde un evento `stream_failed` para que su frontend pueda dejar de esperar la respuesta. Como se trata de [nombres de difusión personalizados](/docs/{{version}}/broadcasting#broadcast-name), debe prefijarlos con un `.` al [escucharlos con Laravel Echo](/docs/{{version}}/broadcasting#listening-for-events):

```js
Echo.channel('channel-name')
    .listen('.text_delta', (event) => {
        // event.delta...
    })
    .listen('.error', (event) => {
        // event.type, event.message...
    })
    .listen('.stream_failed', (event) => {
        // ...
    });
```

<a name="skipping-oversized-events"></a>
#### Omisión de eventos de gran tamaño

Algunas plataformas de difusión limitan los mensajes de WebSocket a unos 10 KB. Los eventos en streaming con muchos datos, como resultados de herramientas grandes, pueden superar este límite y hacer que la difusión falle. Puede excluir tipos de eventos específicos de la difusión usando el atributo `WithoutBroadcasting`:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Attributes\WithoutBroadcasting;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;
use Laravel\Ai\Streaming\Events\ToolCall;
use Laravel\Ai\Streaming\Events\ToolResult;

#[WithoutBroadcasting(ToolCall::class, ToolResult::class)]
class SearchAgent implements Agent, HasTools
{
    use Promptable;

    // ...
}
```

Los eventos excluidos nunca se difunden, pero aun así se guardan en la tabla `agent_conversation_messages`, por lo que su frontend puede cargar los datos completos de la herramienta después de que el streaming termine. Esto funciona tanto para la difusión encolada (`broadcastOnQueue`) como para la difusión síncrona (`broadcast` / `broadcastNow`).

<a name="queueing"></a>
### Encolado

Con el método `queue` de un agente, puede enviarle un prompt y permitir que procese la respuesta en segundo plano para que su aplicación siga siendo rápida y ágil. Los métodos `then` y `catch` se pueden usar para registrar closures que se invocarán cuando haya una respuesta disponible o si ocurre una excepción:

```php
use Illuminate\Http\Request;
use Laravel\Ai\Responses\AgentResponse;
use Throwable;

Route::post('/coach', function (Request $request) {
    (new SalesCoach)
        ->queue($request->input('transcript'))
        ->then(function (AgentResponse $response) {
            // ...
        })
        ->catch(function (Throwable $e) {
            // ...
        });

    return back();
});
```

<a name="tools"></a>
### Herramientas

Las herramientas se pueden usar para dar a los agentes funcionalidad adicional que puedan utilizar al responder a los prompts. Las herramientas se pueden crear usando el comando de Artisan `make:tool`:

```shell
php artisan make:tool RandomNumberGenerator
```

La herramienta generada se colocará en el directorio `app/Ai/Tools` de su aplicación. Cada herramienta contiene un método `handle` que el agente invocará cuando necesite utilizar la herramienta:

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class RandomNumberGenerator implements Tool
{
    /**
     * Obtener la descripción del propósito de la herramienta
     */
    public function description(): Stringable|string
    {
        return 'This tool may be used to generate cryptographically secure random numbers.';
    }

    /**
     * Execute the tool.
     */
    public function handle(Request $request): Stringable|string
    {
        return (string) random_int($request['min'], $request['max']);
    }

    /**
     * Obtener la definición del esquema de la herramienta
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'min' => $schema->integer()->min(0)->required(),
            'max' => $schema->integer()->required(),
        ];
    }
}
```

Una vez definida su herramienta, puede devolverla desde el método `tools` de cualquiera de sus agentes:

```php
use App\Ai\Tools\RandomNumberGenerator;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        new RandomNumberGenerator,
    ];
}
```

<a name="runtime-tool-overrides"></a>
#### Anulaciones de herramientas en tiempo de ejecución

El método `withTools` se puede usar para reemplazar las herramientas declaradas por una instancia de agente. Esto resulta útil para conjuntos de herramientas por tenant o controlados por marcas:

```php
$response = (new SupportAgent)
    ->withTools([new LookupOrder])
    ->prompt('Where is order 12345?');
```

También puede pasar un closure, que recibe las herramientas declaradas del agente y le permite agregarlas o filtrarlas:

```php
$response = (new SupportAgent)
    ->withTools(fn (array $tools) => [...$tools, new LookupOrder])
    ->prompt('Where is order 12345?');
```

<a name="validating-tool-arguments"></a>
#### Validación de argumentos de herramientas

Aunque el esquema de su herramienta restringe los argumentos que un modelo puede proporcionar, puede validar los argumentos entrantes usando el método `validate` de la solicitud:

```php
public function handle(Request $request): Stringable|string
{
    $validated = $request->validate([
        'city' => 'required|string',
        'days' => 'required|integer|max:7',
    ]);

    return $this->forecast($validated['city'], $validated['days']);
}
```

Cuando la validación falla, los mensajes de validación se devuelven al modelo como el resultado de la herramienta, lo que le permite corregir los argumentos y volver a llamar a la herramienta.

<a name="repairing-tool-calls"></a>
#### Reparación de llamadas a herramientas

Use el atributo `RepairToolCalls` para permitir que un agente se recupere cuando un modelo llama a una herramienta local desconocida. Laravel devuelve la llamada fallida al modelo junto con los nombres de las herramientas locales disponibles, lo que le permite corregir la llamada:

```php
use Laravel\Ai\Attributes\RepairToolCalls;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;

#[RepairToolCalls]
class SupportAgent implements Agent, HasTools
{
    use Promptable;

    // ...
}
```

Cuando Laravel deriva automáticamente el número máximo de pasos, este atributo agrega un paso para la llamada reparada. Los límites explícitos de `MaxSteps` no cambian.

<a name="handling-tool-failures"></a>
#### Manejo de fallos de herramientas

Cuando una herramienta lanza una excepción, la ejecución del agente continúa. La excepción se informa al controlador de excepciones de su aplicación, se despacha un [evento](#events) `ToolFailed` y el modelo recibe el fallo como el resultado de la herramienta, lo que le permite explicar qué salió mal o probar otro enfoque. Por ejemplo, si una herramienta lanza una excepción con el mensaje "Order 1234 can no longer be refunded.", el modelo recibe:

```text
The tool call failed: Order 1234 can no longer be refunded.
```

El resultado fallido está disponible mediante `toolResults` de la respuesta, y las respuestas en streaming lo emiten como un evento `tool_result` fallido. Los [subagentes](#sub-agents) usados como herramientas se manejan de la misma manera cuando lanzan una excepción.

<a name="similarity-search"></a>
#### Búsqueda por similitud

La herramienta `SimilaritySearch` permite a los agentes buscar documentos similares a una consulta determinada mediante embeddings vectoriales almacenados en su base de datos. Esto resulta útil para la generación aumentada por recuperación (RAG) cuando desea que los agentes puedan buscar en los datos de su aplicación.

La forma más sencilla de crear una herramienta de búsqueda por similitud es usando el método `usingModel` con un modelo de Eloquent que tenga embeddings vectoriales:

```php
use App\Models\Document;
use Laravel\Ai\Tools\SimilaritySearch;

public function tools(): iterable
{
    return [
        SimilaritySearch::usingModel(Document::class, 'embedding'),
    ];
}
```

El primer argumento es la clase del modelo de Eloquent y el segundo argumento es la columna que contiene los embeddings vectoriales.

También puede proporcionar un umbral mínimo de similitud entre `0.0` y `1.0` y un closure para personalizar la consulta:

```php
SimilaritySearch::usingModel(
    model: Document::class,
    column: 'embedding',
    minSimilarity: 0.7,
    limit: 10,
    query: fn ($query) => $query->where('published', true),
),
```

Para mayor control, puede crear una herramienta de búsqueda por similitud con un closure personalizado que devuelva los resultados de la búsqueda:

```php
use App\Models\Document;
use Laravel\Ai\Tools\SimilaritySearch;

public function tools(): iterable
{
    return [
        new SimilaritySearch(using: function (string $query) {
            return Document::query()
                ->where('user_id', $this->user->id)
                ->whereVectorSimilarTo('embedding', $query)
                ->limit(10)
                ->get();
        }),
    ];
}
```

Puede personalizar la descripción de la herramienta usando el método `withDescription`:

```php
SimilaritySearch::usingModel(Document::class, 'embedding')
    ->withDescription('Search the knowledge base for relevant articles.'),
```

<a name="deferred-tool-loading"></a>
### Carga diferida de herramientas

De forma predeterminada, cada herramienta que expone un agente se envía al proveedor con cada solicitud. Cuando un agente proporciona una gran cantidad de herramientas, esto consume tokens y puede reducir la precisión de la selección de herramientas del modelo. Con la herramienta de proveedor `ToolSearch` de OpenAI, Azure o Anthropic, puede posponer la carga de las definiciones de herramientas para que el proveedor solo las cargue cuando las necesite:

```php
use App\Ai\Tools\RefundOrder;
use App\Ai\Tools\SearchInvoices;
use App\Ai\Tools\Weather;
use Laravel\Ai\Providers\Tools\ToolSearch;

public function tools(): iterable
{
    return [
        new Weather,
        new ToolSearch(tools: [
            new SearchInvoices,
            new RefundOrder,
        ]),
    ];
}
```

Las herramientas envueltas no requieren ninguna modificación. El proveedor las buscará y cargará cuando sean relevantes para el prompt, tras lo cual el agente podrá llamarlas como cualquier otra herramienta.

Al usar Anthropic, el argumento `strategy` se puede usar para determinar cómo debe buscar el proveedor las herramientas diferidas. Las estrategias admitidas son `regex` (predeterminada) y `bm25`:

```php
new ToolSearch(tools: [new SearchInvoices], strategy: 'bm25'),
```

Al usar Anthropic, se pueden pasar opciones adicionales específicas del proveedor a la herramienta de búsqueda usando el método `withProviderOptions`:

```php
(new ToolSearch(tools: [new SearchInvoices]))
    ->withProviderOptions(['cache_control' => ['type' => 'ephemeral']]),
```

> [!WARNING]
> Los proveedores que no admiten la búsqueda de herramientas lanzarán una excepción en lugar de descartar silenciosamente las herramientas diferidas. Además, Anthropic requiere que al menos una herramienta se proporcione fuera del envoltorio `ToolSearch`.

<a name="file-storage-tools"></a>
### Herramientas de almacenamiento de archivos

La factoría de herramientas `FileStorage` le permite dar a los agentes acceso a un [disco del sistema de archivos](/docs/{{version}}/filesystem) de Laravel. El método `all` devuelve herramientas que permiten al agente listar, leer, inspeccionar, generar URL para, escribir, eliminar, copiar y mover archivos en el disco indicado:

```php
use Laravel\Ai\Tools\FileStorage;

public function tools(): iterable
{
    return FileStorage::all('local');
}
```

Si su agente solo debe poder inspeccionar archivos, use el método `readOnly`:

```php
return FileStorage::readOnly('local');
```

Estos métodos devuelven una `Illuminate\Support\Collection`, lo que le permite filtrar aún más las herramientas proporcionadas al agente:

```php
use Laravel\Ai\Tools\Filesystem\DeleteFile;

return FileStorage::all('s3')
    ->reject(fn ($tool) => $tool instanceof DeleteFile);
```

<a name="mcp-tools"></a>
### Herramientas MCP

Si su aplicación usa [Laravel MCP](/docs/{{version}}/mcp), puede proporcionar a sus agentes herramientas ofrecidas por servidores [Model Context Protocol](https://modelcontextprotocol.io). Con el [cliente MCP de Laravel](/docs/{{version}}/mcp#client), puede conectarse a un servidor MCP remoto o local y pasar sus herramientas directamente a su agente.

> [!NOTE]
> Las herramientas MCP requieren que el paquete [Laravel MCP](/docs/{{version}}/mcp) esté instalado en su aplicación.

Como el método `tools` de un cliente MCP devuelve una colección, expándalo en el arreglo `tools` de su agente usando el operador `...`:

```php
use App\Ai\Tools\RandomNumberGenerator;
use Laravel\Mcp\Client;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Client::web('https://mcp.example.com')
            ->withToken($token)
            ->tools(),

        new RandomNumberGenerator,
    ];
}
```

El SDK de IA envuelve automáticamente cada herramienta MCP para que el agente pueda llamarla como cualquier otra herramienta. También puede usar un [cliente MCP con nombre](/docs/{{version}}/mcp#named-clients):

```php
use Laravel\Mcp\Facades\Mcp;

public function tools(): iterable
{
    return [
        ...Mcp::client('github')->tools(),
    ];
}
```

O conéctese a un [servidor MCP local](/docs/{{version}}/mcp#client-connecting):

```php
use Laravel\Mcp\Client;

public function tools(): iterable
{
    return [
        ...Client::local('php', ['artisan', 'mcp:start'])->tools(),
    ];
}
```

Para obtener más información sobre cómo crear y autenticar clientes MCP, incluidos tokens bearer y OAuth, consulte la [documentación del cliente MCP](/docs/{{version}}/mcp#client).

<a name="skills"></a>
### Skills

[Agent Skills](https://agentskills.io) son carpetas de instrucciones y archivos de apoyo que enseñan a un agente cómo realizar una tarea específica. Como las skills siguen un estándar abierto, la misma skill se puede compartir entre los agentes de su aplicación y los agentes de codificación que usa para crear su aplicación.

Cada skill es un directorio dentro del directorio `resources/skills` de su aplicación que contiene un archivo `SKILL.md`. Cualquier otro archivo del directorio, como documentos de referencia, se incluye junto con la skill:

```text
resources/skills/
└── refund-policy/
    ├── SKILL.md
    └── references/EDGE-CASES.md
```

El archivo `SKILL.md` comienza con un frontmatter YAML que contiene el `name` de la skill y una `description` que indica cuándo debe usarse, seguido de las instrucciones de la skill:

```markdown
---
name: refund-policy
description: Use when a customer asks for a refund or disputes a charge.
---

# Refund Policy

Customers may request a full refund within 30 days of purchase...
```

Si se omite el `name`, se usará el nombre del directorio de la skill. Las skills sin una `description` se ignoran.

Para dar a un agente acceso a sus skills, implemente la interfaz `HasSkills` y devuelva sus fuentes de skills desde el método `skills`:

```php
use Laravel\Ai\Contracts\HasSkills;
use Laravel\Ai\Skills\Skill;

class SupportAgent implements Agent, HasSkills
{
    use Promptable;

    public function skills(): iterable
    {
        return [
            resource_path('skills'),
            base_path('.agents/skills'),
            new Skill('house-style', 'Use when you write copy for a customer.', view('skills.house-style')),
            fn () => $this->user->team->skills->map(
                fn ($skill) => new Skill($skill->name, $skill->description, $skill->instructions)
            ),
        ];
    }
}
```

Las fuentes pueden ser directorios, instancias de `Skill` o closures que devuelven skills, que solo se invocan cuando el agente las necesita. Cuando dos skills comparten un nombre, la fuente enumerada primero tiene precedencia.

El agente recibe una herramienta `LoadSkill` que enumera el nombre y la descripción de cada skill y carga las instrucciones completas de una skill y sus archivos de texto incluidos solo cuando un prompt lo requiere. Los archivos binarios y los archivos de más de 256 KB no se devuelven.

<a name="provider-tools"></a>
### Herramientas del proveedor

Las herramientas del proveedor son herramientas especiales implementadas de forma nativa por los proveedores de IA, que ofrecen capacidades como búsqueda web, obtención de URL y búsqueda de archivos. A diferencia de las herramientas normales, las herramientas del proveedor las ejecuta el propio proveedor en lugar de su aplicación.

Las herramientas del proveedor se pueden devolver desde el método `tools` de su agente.

<a name="web-search"></a>
#### Búsqueda web

La herramienta del proveedor `WebSearch` permite a los agentes buscar en la web información en tiempo real. Esto resulta útil para responder preguntas sobre eventos actuales, datos recientes o temas que pueden haber cambiado desde la fecha de corte del entrenamiento del modelo.

**Proveedores compatibles:** Anthropic, OpenAI, Azure, Gemini, xAI, Groq, OpenRouter

```php
use Laravel\Ai\Providers\Tools\WebSearch;

public function tools(): iterable
{
    return [
        new WebSearch,
    ];
}
```

Puede configurar la herramienta de búsqueda web para limitar el número de búsquedas o restringir los resultados a dominios específicos:

```php
(new WebSearch)->max(5)->allow(['laravel.com', 'php.net']),
```

Para refinar los resultados de búsqueda según la ubicación del usuario, use el método `location`:

```php
(new WebSearch)->location(
    city: 'New York',
    region: 'NY',
    country: 'US'
);
```

> [!NOTE]
> Groq solo admite la búsqueda web en sus modelos GPT-OSS e ignora los métodos `max`, `allow` y `location`.

<a name="web-fetch"></a>
#### Obtención web

La herramienta del proveedor `WebFetch` permite a los agentes obtener y leer el contenido de páginas web. Esto resulta útil cuando necesita que el agente analice URL específicas o recupere información detallada de páginas web conocidas.

**Proveedores compatibles:** Anthropic, Gemini, OpenRouter

```php
use Laravel\Ai\Providers\Tools\WebFetch;

public function tools(): iterable
{
    return [
        new WebFetch,
    ];
}
```

Puede configurar la herramienta para limitar el número de páginas web que obtiene o restringirla a dominios específicos:

```php
(new WebFetch)->max(3)->allow(['docs.laravel.com']),
```

<a name="file-search"></a>
#### Búsqueda de archivos

La herramienta del proveedor `FileSearch` permite a los agentes buscar en [archivos](#files) almacenados en [almacenes vectoriales](#vector-stores). Esto habilita la generación aumentada por recuperación (RAG), ya que permite que el agente busque en sus documentos cargados la información relevante.

**Proveedores compatibles:** OpenAI, Azure, Gemini, xAI

```php
use Laravel\Ai\Providers\Tools\FileSearch;

public function tools(): iterable
{
    return [
        new FileSearch(stores: ['store_id']),
    ];
}
```

Puede proporcionar varios ID de almacenes vectoriales para buscar en varios almacenes:

```php
new FileSearch(stores: ['store_1', 'store_2']);
```

Si sus archivos tienen [metadatos](#adding-files-to-stores), puede filtrar los resultados de búsqueda proporcionando un argumento `where`. Para filtros simples de igualdad, pase un arreglo:

```php
new FileSearch(stores: ['store_id'], where: [
    'author' => 'Taylor Otwell',
    'year' => 2026,
]);
```

Para filtros más complejos, puede pasar un closure que recibe una instancia de `FileSearchQuery`:

```php
use Laravel\Ai\Providers\Tools\FileSearchQuery;

new FileSearch(stores: ['store_id'], where: fn (FileSearchQuery $query) =>
    $query->where('author', 'Taylor Otwell')
        ->whereNot('status', 'draft')
        ->whereIn('category', ['news', 'updates'])
);
```

<a name="code-execution"></a>
#### Ejecución de código

La herramienta del proveedor `CodeExecution` permite a los agentes ejecutar código en un entorno aislado (sandbox) alojado por el proveedor de IA. Esto resulta útil para realizar cálculos y analizar datos.

**Proveedores compatibles:** Anthropic, OpenAI, Azure, Gemini, xAI, Groq

```php
use Laravel\Ai\Providers\Tools\CodeExecution;

public function tools(): iterable
{
    return [new CodeExecution];
}
```

Al usar OpenAI o Azure, puede poner [archivos almacenados](#files) a disposición del entorno aislado mediante opciones del proveedor:

```php
(new CodeExecution)->withProviderOptions([
    'container' => ['type' => 'auto', 'file_ids' => ['file_123']],
]);
```

> [!NOTE]
> Groq solo admite la ejecución de código en sus modelos GPT-OSS.

<a name="sub-agents"></a>
### Subagentes

Los agentes también se pueden devolver desde el método `tools` de otro agente. Cuando se ofrece un agente como herramienta, el agente principal puede delegarle una tarea específica al subagente y usar su respuesta para contestar el prompt original. Esto resulta útil cuando un agente de propósito general necesita acceder a agentes especializados con instrucciones, herramientas, configuración de modelo o preferencias de proveedor propias.

Por ejemplo, un agente de atención al cliente podría delegar las preguntas sobre elegibilidad para reembolsos en un agente dedicado a reembolsos:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasTools;
use Laravel\Ai\Promptable;

class CustomerSupportAgent implements Agent, HasTools
{
    use Promptable;

    /**
     * Get the instructions that the agent should follow.
     */
    public function instructions(): string
    {
        return 'You help customers with account, order, and billing questions. Delegate refund policy questions to the refunds specialist.';
    }

    /**
     * Obtener las herramientas disponibles para el agente
     *
     * @return Tool[]
     */
    public function tools(): iterable
    {
        return [
            new RefundsAgent,
        ];
    }
}
```

Para personalizar cómo se presenta el subagente al agente principal, implemente la interfaz `CanActAsTool` en el subagente y defina el nombre y la descripción con los que se presentará como herramienta:

```php
use Laravel\Ai\Attributes\Provider;
use Laravel\Ai\Contracts\CanActAsTool;
use Laravel\Ai\Enums\Lab;

#[Provider(Lab::Anthropic)]
class RefundsAgent implements Agent, CanActAsTool, HasTools
{
    /**
     * Get the agent's tool name.
     */
    public function name(): string
    {
        return 'refunds_specialist';
    }

    /**
     * Obtener la descripción de la herramienta del agente
     */
    public function description(): string
    {
        return 'Determine whether an order is eligible for a refund and explain the next step.';
    }

    // ...
}
```

Si un subagente no implementa `CanActAsTool`, Laravel usará el nombre base de la clase del agente como nombre de la herramienta y una descripción genérica que pide al agente principal que pase una descripción clara y completa de la tarea. Cada invocación de subagente se ejecuta de forma aislada y no recibe el historial de la conversación del agente principal.

> [!WARNING]
> Los subagentes actualmente no admiten herramientas que requieren [aprobación humana](#human-tool-approval). Si una herramienta del subagente requiere aprobación, el subagente se pausa. Sin embargo, el agente principal recibe un resultado de herramienta normal y continúa su ejecución sin notificar a su aplicación de la aprobación pendiente. Registre las herramientas que requieren aprobación en el agente de nivel superior.

Cuando el agente principal está [en streaming](#streaming), sus subagentes también transmiten en streaming, a menos que produzcan [salida estructurada](#structured-output). Para subagentes en streaming, el agente principal emite eventos preliminares de `ToolResult` que contienen el texto que el subagente ha producido hasta ese momento. El resultado final de la llamada a herramienta sigue a estos eventos, por lo que puede omitir los eventos preliminares al iterar manualmente por los eventos:

```php
use Laravel\Ai\Streaming\Events\ToolResult;

foreach ($stream as $event) {
    if ($event instanceof ToolResult && $event->preliminary) {
        continue;
    }

    // ...
}
```

Los valores de respuesta como `text`, `usage` y `toolResults` ignoran los eventos preliminares. El [protocolo de Vercel](#stream-protocols) los muestra como salida nativa de streaming de herramientas, por lo que `useChat` muestra el progreso sin código personalizado, mientras que el protocolo AG-UI los informa como instantáneas de actividad. El texto final del subagente se convierte en el resultado de la llamada a herramienta, disponible mediante `toolResults` de la respuesta completada. Los valores `text`, `reasoning`, `citations` y `usage` de la respuesta completada solo incluyen la salida propia del agente principal. Para rastrear el uso de un subagente, puede escuchar el [evento](#events) `AgentStreamed` y comparar el `prompt->parentInvocationId` del evento con el `invocationId` de la respuesta principal.

<a name="middleware"></a>
### Middleware

Los agentes admiten middleware, lo que le permite interceptar y modificar cada paso de generación antes de enviarlo al proveedor. El middleware se invoca una vez por paso, por lo que una ejecución de tres pasos lo invocará tres veces. El middleware se puede crear usando el comando de Artisan `make:agent-middleware`:

```shell
php artisan make:agent-middleware LogPrompts
```

El middleware generado se colocará en el directorio `app/Ai/Middleware` de su aplicación. Para agregar middleware a un agente, implemente la interfaz `HasMiddleware` y defina un método `middleware` que devuelva un arreglo de clases de middleware:

```php
<?php

namespace App\Ai\Agents;

use App\Ai\Middleware\LogPrompts;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasMiddleware;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasMiddleware
{
    use Promptable;

    // ...

    /**
     * Get the agent's middleware.
     */
    public function middleware(): array
    {
        return [
            new LogPrompts,
        ];
    }
}
```

Cada clase de middleware debe definir un método `handle` que reciba un `PendingStep` y un `Closure` que pase el paso al siguiente middleware:

```php
<?php

namespace App\Ai\Middleware;

use Closure;
use Illuminate\Support\Facades\Log;
use Laravel\Ai\PendingStep;

class LogPrompts
{
    /**
     * Handle the pending generation step.
     */
    public function handle(PendingStep $step, Closure $next)
    {
        Log::info('Prompting agent', ['model' => $step->model]);

        return $next($step);
    }
}
```

Además del `provider`, `model`, `instructions`, `messages` y `tools` que se van a enviar, el paso expone los pasos que ya se completaron, su uso combinado y el progreso de la ejecución:

```php
$step->steps;
$step->usage;

$step->number;
$step->isFirstStep();
$step->isFinalStep;
```

Los métodos `withModel`, `withInstructions`, `withMessages`, `withTools`, `onlyTools`, `withoutTools`, `withToolChoice`, `withMaxTokens` y `withProviderOptions` devuelven cada uno una copia del paso. Por ejemplo, puede eliminar una herramienta costosa una vez que el agente la haya usado:

```php
public function handle(PendingStep $step, Closure $next)
{
    if (! $step->isFirstStep()) {
        $step = $step->withoutTools('SearchDocumentation');
    }

    return $next($step);
}
```

O bien, puede mantener un ciclo largo de llamadas a herramientas dentro de la ventana de contexto resumiendo la parte central de la conversación:

```php
use App\Ai\Agents\Summarizer;
use Laravel\Ai\Messages\UserMessage;

public function handle(PendingStep $step, Closure $next)
{
    if (count($step->messages) > 40) {
        $summary = (new Summarizer)->prompt(
            collect(array_slice($step->messages, 1, -10))->map->content->implode("\n"),
        )->text;

        $step = $step->withMessages([
            $step->messages[0],
            new UserMessage("Summary of the conversation so far: {$summary}"),
            ...array_slice($step->messages, -10),
        ]);
    }

    return $next($step);
}
```

Los mensajes pasados al método `withMessages` solo cambian lo que se envía para el paso actual. Los pasos posteriores y la conversación almacenada siguen usando el historial completo y sin resumir.

Puede usar el método `then` para ejecutar código una vez que el modelo haya respondido al paso, antes de que se ejecuten sus llamadas a herramientas. Esto funciona tanto para respuestas síncronas como en streaming:

```php
use Laravel\Ai\Gateway\StepResponse;

public function handle(PendingStep $step, Closure $next)
{
    return $next($step)->then(function (StepResponse $response) {
        Log::info('Agent responded', ['text' => $response->text]);
    });
}
```

El middleware debe devolver el resultado de `$next`, un `StepResponse` o `StepResult::stop()`. Devuelva un `StepResponse` para responder al paso sin invocar el modelo, como cuando se sirve una respuesta en caché. Devuelva `StepResult::stop()` para terminar la ejecución. Cualquier otro valor de retorno provoca una `LogicException`.

<a name="stopping-runs"></a>
#### Detención de ejecuciones

Para terminar la ejecución de un agente antes de su siguiente llamada al modelo, use el middleware `Stop`. Por ejemplo, puede detener una ejecución cuando un usuario presiona un botón de "detener" o cuando la ejecución alcanza un presupuesto de tokens de entrada. La respuesta conserva los pasos completados y su uso combinado:

```php
use Illuminate\Support\Facades\Cache;
use Laravel\Ai\Contracts\HasMiddleware;
use Laravel\Ai\Middleware\Stop;
use Laravel\Ai\PendingStep;

public function middleware(): array
{
    return [
        // Stop when the user has pressed the "stop" button...
        Stop::when(fn (PendingStep $step) => Cache::has("chat:{$this->user->id}:stopped")),

        // Detener cuando la ejecución haya usado al menos 50,000 tokens de entrada
        Stop::unless(fn (PendingStep $step) => $step->usage->inputTokens < 50_000),
    ];
}
```

Antes de cada paso, `when` detiene la ejecución si la condición es verdadera y `unless` detiene la ejecución si la condición es falsa. Una ejecución en streaming detenida tiene un motivo de finalización `cancelled`.

El middleware personalizado también puede terminar la ejecución devolviendo `StepResult::stop()` en lugar del resultado de `$next`:

```php
use Laravel\Ai\Gateway\StepResult;

public function handle(PendingStep $step, Closure $next)
{
    return $this->cancelled($step) ? StepResult::stop() : $next($step);
}
```

<a name="anonymous-agents"></a>
### Agentes anónimos

En ocasiones puede desear interactuar rápidamente con un modelo sin crear una clase de agente dedicada. Puede crear un agente anónimo ad hoc usando la función `agent`:

```php
use function Laravel\Ai\{agent};

$response = agent(
    instructions: 'You are an expert at software development.',
    messages: [],
    tools: [],
)->prompt('Tell me about Laravel');
```

Los agentes anónimos también pueden producir salida estructurada:

```php
use Illuminate\Contracts\JsonSchema\JsonSchema;

use function Laravel\Ai\{agent};

$response = agent(
    schema: fn (JsonSchema $schema) => [
        'number' => $schema->integer()->required(),
    ],
)->prompt('Generate a random number less than 100');
```

<a name="agent-configuration"></a>
### Configuración del agente

Puede configurar las opciones de generación de texto de un agente usando atributos de PHP. Los siguientes atributos están disponibles:

- `MaxSteps`: El número máximo de pasos que el agente puede dar al usar herramientas.
- `MaxTokens`: El número máximo de tokens que el modelo puede generar.
- `Model`: El modelo que el agente debe usar.
- `Provider`: El proveedor de IA (o proveedores para failover) que se debe usar para el agente.
- `Temperature`: La temperatura de muestreo que se debe usar para la generación (0.0 a 1.0).
- `Timeout`: El tiempo de espera HTTP en segundos para las solicitudes del agente (predeterminado: 60).
- `TopP`: La probabilidad de muestreo por núcleo que se debe usar para la generación (0.0 a 1.0).
- `UseCheapestModel`: Use el modelo de texto más barato del proveedor para optimizar el costo.
- `UseSmartestModel`: Use el modelo de texto más capaz del proveedor para tareas complejas.

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Attributes\MaxSteps;
use Laravel\Ai\Attributes\MaxTokens;
use Laravel\Ai\Attributes\Model;
use Laravel\Ai\Attributes\Provider;
use Laravel\Ai\Attributes\Temperature;
use Laravel\Ai\Attributes\Timeout;
use Laravel\Ai\Attributes\TopP;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Promptable;

#[Provider(Lab::Anthropic)]
#[Model('claude-sonnet-5')]
#[MaxSteps(10)]
#[MaxTokens(4096)]
#[Temperature(0.7)]
#[Timeout(120)]
#[TopP(0.9)]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

Los atributos `UseCheapestModel` y `UseSmartestModel` le permiten seleccionar automáticamente el modelo más rentable o más capaz para un proveedor dado sin especificar un nombre de modelo. Esto resulta útil cuando desea optimizar el costo o la capacidad entre distintos proveedores:

```php
use Laravel\Ai\Attributes\UseCheapestModel;
use Laravel\Ai\Attributes\UseSmartestModel;
use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Promptable;

#[UseCheapestModel]
class SimpleSummarizer implements Agent
{
    use Promptable;

    // Will use the cheapest model (e.g., Haiku)...
}

#[UseSmartestModel]
class ComplexReasoner implements Agent
{
    use Promptable;

    // Usará el modelo más capaz (por ejemplo, Opus)
}
```

> [!NOTE]
> El modelo subyacente seleccionado por `UseCheapestModel` y `UseSmartestModel` puede cambiar entre versiones del SDK de IA de Laravel a medida que los proveedores lanzan nuevos modelos. Cambiar de modelo puede introducir cambios de comportamiento, parámetros obsoletos y diferencias significativas de costo. Si necesita un modelo y unos precios estables y predecibles, especifique el modelo explícitamente usando el atributo `Model`.

<a name="provider-options"></a>
### Opciones del proveedor

Si su agente necesita pasar opciones específicas del proveedor (como el esfuerzo de razonamiento de OpenAI o la configuración de penalizaciones), implemente el contrato `HasProviderOptions` y defina un método `providerOptions`:

```php
<?php

namespace App\Ai\Agents;

use Laravel\Ai\Contracts\Agent;
use Laravel\Ai\Contracts\HasProviderOptions;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Promptable;

class SalesCoach implements Agent, HasProviderOptions
{
    use Promptable;

    // ...

    /**
     * Get provider-specific generation options.
     */
    public function providerOptions(Lab|string $provider): array
    {
        return match ($provider) {
            Lab::OpenAI => [
                'reasoning' => ['effort' => 'low'],
                'frequency_penalty' => 0.5,
                'presence_penalty' => 0.3,
            ],
            Lab::Anthropic => [
                'thinking' => ['budget_tokens' => 1024],
                'cache_control' => ['type' => 'ephemeral'],
            ],
            default => [],
        };
    }
}
```

El método `providerOptions` recibe el proveedor que se está usando actualmente (enum `Lab` o cadena), lo que le permite devolver opciones distintas según el proveedor. Esto resulta especialmente útil al usar [failover](#failover), ya que cada proveedor de respaldo puede recibir su propia configuración.

El ejemplo de Anthropic anterior también habilita la [caché de prompts](#prompt-caching) mediante `cache_control`.

Los constructores de [imagen](#images), [audio](#audio), [transcripción](#transcription), [embedding](#embeddings) y [reordenamiento](#reranking) también aceptan opciones del proveedor:

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')
    ->withProviderOptions(['speed' => 1.25])
    ->generate();
```

También puede pasar un closure en lugar de un arreglo, que recibirá el proveedor que se está usando actualmente.

<a name="custom-http-headers"></a>
#### Encabezados HTTP personalizados

Los encabezados configurados para un proveedor dentro del archivo de configuración `config/ai.php` de su aplicación se envían con cada solicitud que ese proveedor realiza. Para enviar encabezados por solicitud, como metadatos usados por una puerta de enlace de IA, puede usar el método `withHeaders`, disponible en los constructores de imagen, audio, transcripción, embedding y reordenamiento, así como en las [cargas de archivos](#files):

```php
use Laravel\Ai\Embeddings;

$embeddings = Embeddings::for($chunks)
    ->withHeaders(['cf-aig-metadata' => json_encode(['team' => $team->id])])
    ->withProviderOptions(['dimensions' => 1024])
    ->generate();
```

Los encabezados también se pueden indicar como un closure, que recibe el proveedor que se está usando actualmente. Los encabezados no se incluyen en el cuerpo de la solicitud y no afectan a las [claves de caché de embeddings](#caching-embeddings).

<a name="prompt-caching"></a>
### Caché de prompts

La mayoría de los proveedores almacenan en caché automáticamente los prefijos repetidos de prompts y facturan la parte almacenada en caché con descuento. OpenAI, Gemini, Groq, DeepSeek y xAI no requieren configuración, y puede consultar el ahorro a través del uso que reporta la respuesta:

```php
$response->usage->cacheReadInputTokens;
$response->usage->cacheWriteInputTokens;
```

Ambos recuentos son subconjuntos del total de tokens de entrada, que se analiza con más detalle en la [documentación de uso](#usage).

Los proveedores `anthropic` y `bedrock` solo almacenan en caché cuando se les pide. Los atributos `CacheInstructions` y `CacheToolDefinitions` colocan un punto de corte de caché al final de las instrucciones y las definiciones de herramientas de su agente, para que cada conversación lea ese prefijo desde la caché en lugar de volver a escribirlo:

```php
use Laravel\Ai\Attributes\CacheInstructions;
use Laravel\Ai\Attributes\CacheToolDefinitions;

#[CacheInstructions]
#[CacheToolDefinitions]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

Si sus instrucciones cambian en cada solicitud, como cuando incrustan la fecha actual, use solo `CacheToolDefinitions`. Almacenar en caché un prefijo que cambia en cada solicitud crea una nueva entrada de caché cada vez, por lo que paga por escribirlo en la caché sin reutilizarlo nunca.

Los proveedores que no admiten estos atributos los ignoran, por lo que un agente puede declararlos de forma segura mientras usa [failover](#failover).

Los prefijos almacenados en caché se conservan durante cinco minutos de forma predeterminada. Anthropic puede conservarlos durante una hora si pasa un TTL al atributo:

```php
#[CacheInstructions('1h')]
#[CacheToolDefinitions('1h')]
```

Como alternativa, la caché automática de Anthropic se puede habilitar mediante una opción de [proveedor](#provider-options) `cache_control` de nivel superior. Esto coloca un único punto de corte después del último bloque de la solicitud, por lo que el punto de corte avanza a medida que crece la conversación y cada turno lee los turnos anteriores desde la caché. Ambos mecanismos se pueden combinar.

El atributo `CacheMessages` es el equivalente como atributo de la caché automática. Coloca un punto de corte después del último mensaje, por lo que el punto de corte avanza a medida que crece la conversación, y acepta un TTL opcional de `'1h'`. Es compatible con los proveedores `anthropic`, `bedrock` y `openrouter`:

```php
use Laravel\Ai\Attributes\CacheMessages;
use Laravel\Ai\Attributes\CacheToolDefinitions;

#[CacheToolDefinitions]
#[CacheMessages]
class SalesCoach implements Agent
{
    use Promptable;

    // ...
}
```

Si además pasa una opción de proveedor `cache_control` de nivel superior, esta tiene precedencia sobre el atributo `CacheMessages`.

> [!WARNING]
> Los proveedores construyen los prompts en el orden herramientas, instrucciones y mensajes, por lo que un punto de corte de una hora puede quedar antes que otro de menor duración. Por ejemplo, `#[CacheToolDefinitions('1h')]` con `#[CacheInstructions('5m')]` está permitido, pero `#[CacheInstructions('1h')]` con `#[CacheToolDefinitions('5m')]` lanza una `InvalidArgumentException`. Del mismo modo, un atributo `CacheMessages` de una hora o una opción `cache_control` de nivel superior lanzan una excepción si las instrucciones o definiciones de herramientas se almacenan en caché por menos de una hora.

<a name="human-tool-approval"></a>
## Aprobación humana de herramientas

> [!WARNING]
> La aprobación de herramientas requiere que el historial del turno pausado esté disponible cuando se reanude la ejecución. Debe usar un agente `Conversational`, como uno que use el trait `RemembersConversations`, o proporcionar el historial desde el frontend de su aplicación mediante el [método `withMessages`](#conversation-context). Los agentes que no hagan ninguna de las dos cosas lanzarán una `ApprovalNotResumableException` cuando una herramienta pause el turno.

Las herramientas que realizan acciones sensibles o irreversibles pueden requerir aprobación humana antes de ejecutarse. Para que una herramienta sea aprobable, implemente el contrato `Approvable` y use el trait `InteractsWithApprovals`. De forma predeterminada, las herramientas aprobables requieren aprobación:

```php
<?php

namespace App\Ai\Tools;

use Illuminate\Contracts\JsonSchema\JsonSchema;
use Illuminate\Support\Facades\Storage;
use Laravel\Ai\Concerns\InteractsWithApprovals;
use Laravel\Ai\Contracts\Approvable;
use Laravel\Ai\Contracts\Tool;
use Laravel\Ai\Tools\Request;
use Stringable;

class DeleteFile implements Approvable, Tool
{
    use InteractsWithApprovals;

    /**
     * Obtener la descripción del propósito de la herramienta
     */
    public function description(): Stringable|string
    {
        return 'Delete a file from storage.';
    }

    /**
     * Ejecutar la herramienta
     */
    public function handle(Request $request): Stringable|string
    {
        Storage::delete($request['path']);

        return "Deleted [{$request['path']}].";
    }

    /**
     * Obtener la definición del esquema de la herramienta
     */
    public function schema(JsonSchema $schema): array
    {
        return [
            'path' => $schema->string()->required(),
        ];
    }
}
```

Para determinar si se necesita aprobación según los argumentos de la llamada a herramienta, defina un método `needsApproval` en la herramienta. Este método puede devolver un valor booleano o una instancia de `Approval` que incluye un motivo para la solicitud de aprobación:

```php
use Laravel\Ai\Approvals\Approval;

/**
 * Determine whether the tool needs approval for the given request.
 */
protected function needsApproval(Request $request): Approval|bool
{
    return str_starts_with($request['path'], 'temporary/')
        ? false
        : Approval::required('This will permanently delete a file.');
}
```

Puede anular el requisito de aprobación de una herramienta al devolverla desde el método `tools` de un agente:

```php
public function tools(): iterable
{
    return [
        (new SendNotification)->withoutApproval(),
        (new DeleteFile)->requireApproval('Deletion review required.'),
    ];
}
```

Cuando se llama a una herramienta aprobable, el agente se pausa antes de ejecutarla. Puede inspeccionar las aprobaciones pendientes de la respuesta, que contienen el ID de cada llamada a herramienta, el nombre de la herramienta, los argumentos y el motivo de aprobación:

```php
$response = (new FileAssistant)
    ->forUser($user)
    ->prompt('Delete the old invoice.');

if ($response->hasPendingApprovals()) {
    foreach ($response->pendingApprovals as $approval) {
        // $approval->id
        // $approval->tool
        // $approval->arguments
        // $approval->reason
    }
}
```

Para reanudar el agente, continúe la conversación y proporcione una instancia de `Decisions` que contenga una decisión para cada llamada a herramienta pendiente. Las decisiones pueden aprobar la llamada, rechazarla o editar sus argumentos antes de la ejecución:

```php
use Laravel\Ai\Approvals\Decision;
use Laravel\Ai\Approvals\Decisions;

$response = (new FileAssistant)
    ->continue($conversationId, as: $user)
    ->prompt(Decisions::from([
        'call_abc' => Decision::approve(),
        'call_ghi' => Decision::reject('The invoice must be retained.'),
    ]));
```

> [!WARNING]
> Los turnos pausados se asocian con la conversación y las llamadas a herramientas pendientes correspondientes, no con el participante que los pausó. Por lo tanto, su aplicación debe autorizar el acceso a la conversación antes de reanudarla, como se muestra en el [flujo completo de aprobación](#complete-approval-flow), o verificar el acceso mediante el método `conversationBelongsTo` del almacén de conversaciones.

Los valores booleanos `true` y `false` se pueden usar como atajo para la aprobación y el rechazo. Cada llamada a herramienta pendiente debe recibir una decisión. Los ID de llamadas a herramienta desconocidos, ausentes o resueltos previamente provocarán que se lance una `ApprovalMismatchException`. Puede proporcionar un valor predeterminado para las llamadas sin una decisión explícita usando los métodos `approveRemaining` o `rejectRemaining`:

```php
$decisions = Decisions::from([
    'call_abc' => true,
])->rejectRemaining('Not approved.');

$response = (new FileAssistant)
    ->continue($conversationId, as: $user)
    ->prompt($decisions);
```

Un rechazo con un resultado, como `Decision::reject('Not approved.')`, se devuelve al modelo para que pueda seguir respondiendo. Un rechazo sin un resultado detiene el ciclo de generación después de registrar el rechazo.

La aprobación de herramientas es compatible con los métodos `prompt`, `stream`, `queue`, `broadcast`, `broadcastNow` y `broadcastOnQueue`.

Durante el streaming y la difusión, una pausa se representa mediante un evento `tool_approval_request`. Al usar el [protocolo de streaming del SDK de IA de Vercel](#stream-protocols), las solicitudes y los resultados de aprobación se emiten usando las partes nativas de aprobación de herramientas del protocolo, y el protocolo Agent User Interaction los informa como interrupciones.

Los clientes que usan cualquiera de los dos protocolos publican sus decisiones junto con el resto de la conversación, por lo que una [solicitud de chat](#frontend-integration) se puede pasar directamente al agente:

```php
$chat = Vercel::chat($request);

return (new FileAssistant)
    ->continue($conversationId, as: $request->user())
    ->stream($chat)
    ->usingProtocol($chat->protocol());
```

Cuando un turno pausado se reanuda, los pasos reanudados se fusionan en ese turno, por lo que cada turno se almacena como un único mensaje del asistente. El `assistantMessageId` de la respuesta contiene el ID del mensaje pausado, y el uso de ese mensaje incluye tanto la pausa como la reanudación.

Para los agentes encolados, la respuesta resultante se pasa al callback `then`, y Laravel también despacha un evento `ToolApprovalRequested`.

Laravel almacena el resultado de una herramienta aprobada antes de pedir al modelo que continúe. Si la generación falla después, la aprobación ya se habrá resuelto. Continúe la conversación con un prompt de texto normal en lugar de enviar las mismas decisiones de aprobación de nuevo.

<a name="complete-approval-flow"></a>
### Flujo completo de aprobación

La siguiente ruta demuestra un flujo completo de aprobación y acepta ya sea un nuevo prompt de texto o decisiones de aprobación desde la pantalla de chat. Este ejemplo supone que el modelo `User` de la aplicación usa el trait `HasConversations`:

```php
use App\Ai\Agents\FileAssistant;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Gate;
use Illuminate\Support\Facades\Route;
use Illuminate\Validation\Rule;
use Laravel\Ai\Approvals\Decision;
use Laravel\Ai\Approvals\Decisions;
use Laravel\Ai\Models\Conversation;

Route::post('/chat/{conversation}', function (Request $request, Conversation $conversation) {
    Gate::authorize('view', $conversation);

    $validated = $request->validate([
        'message' => ['nullable', 'string', 'required_without:decisions', 'prohibits:decisions'],
        'decisions' => ['nullable', 'array', 'required_without:message', 'prohibits:message'],
        'decisions.*.action' => ['required_with:decisions', Rule::in(['approve', 'reject'])],
        'decisions.*.result' => ['nullable', 'string'],
    ]);

    $prompt = isset($validated['decisions'])
        ? Decisions::from(collect($validated['decisions'])->map(
            fn (array $decision) => match ($decision['action']) {
                'approve' => Decision::approve(),
                'reject' => Decision::reject($decision['result'] ?? null),
            }
        )->all())
        : $validated['message'];

    $response = (new FileAssistant)
        ->continue($conversation->id, as: $request->user())
        ->prompt($prompt);

    return [
        'conversation_id' => $response->conversationId,
        'status' => $response->hasPendingApprovals() ? 'awaiting_approval' : 'complete',
        'message' => $response->text,
        'approvals' => $response->pendingApprovals,
    ];
})->middleware('auth');
```

Cuando el estado de la respuesta es `awaiting_approval`, la pantalla de chat debe mostrar las aprobaciones pendientes y enviar las elecciones del usuario al mismo endpoint usando el ID de la llamada a herramienta como clave de cada decisión. En caso contrario, la pantalla puede enviar un valor `message` simple:

```json
{
    "decisions": {
        "call_abc": {
            "action": "approve"
        },
        "call_def": {
            "action": "reject",
            "result": "The invoice must be retained."
        }
    }
}
```

<a name="images"></a>
## Imágenes

La clase `Laravel\Ai\Image` se puede usar para generar imágenes usando los proveedores `openai`, `gemini` o `xai`:

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')->generate();

$rawContent = (string) $image;
```

Los métodos `square`, `portrait` y `landscape` se pueden usar para controlar la relación de aspecto de la imagen, mientras que el método `quality` se puede usar para guiar al modelo sobre la calidad final de la imagen (`high`, `medium`, `low`). El método `timeout` se puede usar para especificar el tiempo de espera HTTP en segundos:

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')
    ->quality('high')
    ->landscape()
    ->timeout(120)
    ->generate();
```

Puede adjuntar imágenes de referencia usando el método `attachments`:

```php
use Laravel\Ai\Files;
use Laravel\Ai\Image;

$image = Image::of('Update this photo of me to be in the style of an impressionist painting.')
    ->attachments([
        Files\Image::fromStorage('photo.jpg'),
        // Files\Image::fromPath('/home/laravel/photo.jpg'),
        // Files\Image::fromUrl('https://example.com/photo.jpg'),
        // $request->file('photo'),
    ])
    ->landscape()
    ->generate();
```

Algunos proveedores pueden generar varias imágenes en una sola solicitud. OpenAI, Azure y xAI aceptan una opción de [proveedor](#provider-options) `n`, y la respuesta contendrá todas las imágenes devueltas:

```php
$response = Image::of('A donut sitting on the kitchen counter')
    ->withProviderOptions(['n' => 4])
    ->generate();

count($response);           // 4
$response->images;          // A collection of generated images...
$response->firstImage();    // The first generated image...
```

Las imágenes generadas se pueden almacenar fácilmente en el disco predeterminado configurado en el archivo de configuración `config/filesystems.php` de su aplicación:

```php
$image = Image::of('A donut sitting on the kitchen counter')->generate();

$path = $image->store();
$path = $image->storeAs('image.jpg');
$path = $image->storePublicly();
$path = $image->storePubliclyAs('image.jpg');
```

La generación de imágenes también se puede encolar:

```php
use Laravel\Ai\Image;
use Laravel\Ai\Responses\ImageResponse;

Image::of('A donut sitting on the kitchen counter')
    ->portrait()
    ->queue()
    ->then(function (ImageResponse $image) {
        $path = $image->store();

        // ...
    });
```

<a name="audio"></a>
## Audio

La clase `Laravel\Ai\Audio` se puede usar para generar audio a partir del texto indicado:

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')->generate();

$rawContent = (string) $audio;
```

También puede generar audio a partir de una cadena usando el método `toAudio` disponible mediante la clase `Stringable` de Laravel:

```php
use Illuminate\Support\Str;

$audio = Str::of('I love coding with Laravel.')->toAudio();
```

Los métodos `male`, `female` y `voice` se pueden usar para determinar la voz del audio generado:

```php
$audio = Audio::of('I love coding with Laravel.')
    ->female()
    ->generate();

$audio = Audio::of('I love coding with Laravel.')
    ->voice('voice-id-or-name')
    ->generate();
```

Del mismo modo, el método `instructions` se puede usar para guiar dinámicamente al modelo sobre cómo debe sonar el audio generado:

```php
$audio = Audio::of('I love coding with Laravel.')
    ->female()
    ->instructions('Said like a pirate')
    ->generate();
```

El audio generado se puede almacenar fácilmente en el disco predeterminado configurado en el archivo de configuración `config/filesystems.php` de su aplicación:

```php
$audio = Audio::of('I love coding with Laravel.')->generate();

$path = $audio->store();
$path = $audio->storeAs('audio.mp3');
$path = $audio->storePublicly();
$path = $audio->storePubliclyAs('audio.mp3');
```

La generación de audio también se puede encolar:

```php
use Laravel\Ai\Audio;
use Laravel\Ai\Responses\AudioResponse;

Audio::of('I love coding with Laravel.')
    ->queue()
    ->then(function (AudioResponse $audio) {
        $path = $audio->store();

        // ...
    });
```

<a name="transcription"></a>
## Transcripciones

La clase `Laravel\Ai\Transcription` se puede usar para generar una transcripción del audio indicado:

```php
use Laravel\Ai\Transcription;

$transcript = Transcription::fromPath('/home/laravel/audio.mp3')->generate();
$transcript = Transcription::fromStorage('audio.mp3')->generate();
$transcript = Transcription::fromUpload($request->file('audio'))->generate();

return (string) $transcript;
```

El método `diarize` se puede usar para indicar que desea que la respuesta incluya la transcripción diarizada además de la transcripción de texto sin procesar, lo que le permite acceder a la transcripción segmentada por hablante:

```php
$transcript = Transcription::fromStorage('audio.mp3')
    ->diarize()
    ->generate();
```

La generación de transcripciones también se puede encolar:

```php
use Laravel\Ai\Transcription;
use Laravel\Ai\Responses\TranscriptionResponse;

Transcription::fromStorage('audio.mp3')
    ->queue()
    ->then(function (TranscriptionResponse $transcript) {
        // ...
    });
```

<a name="text-summarization"></a>
## Resumen de texto

Puede resumir texto usando el método `summarize` disponible mediante la clase `Stringable` de Laravel. De forma predeterminada, el resumen contendrá como máximo tres frases y se generará usando el modelo de texto más barato del proveedor configurado:

```php
use Illuminate\Support\Str;

$summary = Str::of($article)->summarize();
```

Puede especificar el número máximo de frases, el proveedor, el modelo y el tiempo de espera usados para generar el resumen. La clase `Str` también ofrece una versión estática del método:

```php
use Laravel\Ai\Enums\Lab;

$summary = Str::of($article)->summarize(
    sentences: 4,
    provider: Lab::Anthropic,
    model: 'claude-sonnet-5',
    timeout: 30,
);

$summary = Str::summarize($article, sentences: 4);
```

<a name="embeddings"></a>
## Embeddings

Puede generar fácilmente embeddings vectoriales para cualquier cadena indicada usando el nuevo método `toEmbeddings` disponible mediante la clase `Stringable` de Laravel:

```php
use Illuminate\Support\Str;

$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

Como alternativa, puede usar la clase `Embeddings` para generar embeddings para varias entradas a la vez:

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for([
    'Napa Valley has great wine.',
    'Laravel is a PHP framework.',
])->generate();

$response->embeddings; // [[0.123, 0.456, ...], [0.789, 0.012, ...]]
```

Puede especificar las dimensiones y el proveedor de los embeddings:

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->dimensions(1536)
    ->generate(Lab::OpenAI, 'text-embedding-3-small');
```

<a name="multimodal-embeddings"></a>
### Embeddings multimodales

Además de cadenas, el método `Embeddings::for` acepta entradas de imagen, audio, documento y video, lo que le permite generar embeddings para contenido no textual. Gemini admite embeddings de imagen, audio, documento y video, mientras que VoyageAI admite embeddings de imagen y video:

```php
use Laravel\Ai\Embeddings;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Files\Image;
use Laravel\Ai\Files\Video;

$response = Embeddings::for([
    'A vineyard at sunset.',
    Image::fromStorage('vineyard.jpg'),
    Video::fromPath('/home/laravel/tour.mp4'),
])->generate(Lab::Gemini);
```

Las entradas multimodales usan las mismas [clases de archivo usadas para los archivos adjuntos](#attachments). Estos archivos se pueden crear a partir de una ruta local, un disco del sistema de archivos, una URL remota o contenido codificado en Base64. Las imágenes, los documentos y los videos también se pueden crear a partir de archivos cargados, mientras que los documentos se pueden crear a partir de contenido de cadena sin procesar:

```php
use Laravel\Ai\Files\Audio;
use Laravel\Ai\Files\Document;
use Laravel\Ai\Files\Image;
use Laravel\Ai\Files\Video;

Image::fromPath('/home/laravel/photo.jpg');
Image::fromStorage('photo.jpg');
Image::fromUpload($request->file('photo'));

Audio::fromPath('/home/laravel/clip.mp3');
Audio::fromStorage('clip.mp3');

Video::fromPath('/home/laravel/video.mp4');
Video::fromStorage('video.mp4');
Video::fromUpload($request->file('video'));

Document::fromUrl('https://example.com/report.pdf');
Document::fromString('Laravel is a PHP framework.', 'text/plain');
Document::fromUpload($request->file('report'));
```

> [!NOTE]
> VoyageAI no permite mezclar medios de URL remota y medios codificados en Base64 en una sola solicitud. Los archivos locales, almacenados y cargados se envían como contenido codificado en Base64, y las entradas de texto se pueden combinar con cualquiera de las dos fuentes de medios. Consulte la documentación de su proveedor para determinar qué modelos multimodales y entradas están disponibles.

<a name="querying-embeddings"></a>
### Consulta de embeddings

Una vez generados los embeddings, normalmente los almacenará en una columna `vector` de su base de datos para consultarlos más tarde. Laravel ofrece soporte nativo para columnas vectoriales en PostgreSQL mediante la extensión `pgvector` y en MariaDB. Para empezar, defina una columna `vector` en su migración y especifique el número de dimensiones:

```php
Schema::ensureVectorExtensionExists();

Schema::create('documents', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('content');
    $table->vector('embedding', dimensions: 1536);
    $table->timestamps();
});
```

También puede agregar un índice vectorial para acelerar las búsquedas por similitud. Al llamar a `index` en una columna vectorial, Laravel creará automáticamente un índice HNSW con distancia coseno:

```php
$table->vector('embedding', dimensions: 1536)->index();
```

En su modelo de Eloquent, debe convertir la columna vectorial usando el cast `AsVector`:

```php
use Illuminate\Database\Eloquent\Casts\AsVector;

protected function casts(): array
{
    return [
        'embedding' => AsVector::class,
    ];
}
```

Para consultar registros similares, use el método `whereVectorSimilarTo`. Este método filtra los resultados por una similitud coseno mínima (entre `0.0` y `1.0`, donde `1.0` es idéntica) y ordena los resultados por similitud:

```php
use App\Models\Document;

$documents = Document::query()
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

El `$queryEmbedding` puede ser un arreglo de números flotantes o una cadena sencilla. Cuando se proporciona una cadena, Laravel generará automáticamente embeddings para ella:

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', 'best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

Si necesita más control, puede usar de forma independiente los métodos de nivel inferior `whereVectorDistanceLessThan`, `selectVectorDistance` y `orderByVectorDistance`:

```php
$documents = Document::query()
    ->select('*')
    ->selectVectorDistance('embedding', $queryEmbedding, as: 'distance')
    ->whereVectorDistanceLessThan('embedding', $queryEmbedding, maxDistance: 0.3)
    ->orderByVectorDistance('embedding', $queryEmbedding)
    ->limit(10)
    ->get();
```

Si desea dar a un agente la capacidad de realizar búsquedas por similitud como herramienta, consulte la documentación de la herramienta de [búsqueda por similitud](#similarity-search).

> [!NOTE]
> Las consultas vectoriales actualmente solo son compatibles en conexiones PostgreSQL que usen la extensión `pgvector`, o en MariaDB 11.7 o posterior usando su soporte vectorial nativo.

<a name="caching-embeddings"></a>
### Caché de embeddings

La generación de embeddings se puede almacenar en caché para evitar llamadas redundantes a la API con entradas idénticas. Para habilitar la caché, establezca la opción de configuración `ai.caching.embeddings.cache` en `true`:

```php
'caching' => [
    'embeddings' => [
        'cache' => true,
        'store' => env('CACHE_STORE', 'database'),
        'individually' => true,
        // ...
    ],
],
```

Cuando la caché está habilitada, los embeddings se almacenan en caché durante 30 días. La clave de caché se basa en el proveedor, el modelo, las dimensiones y el contenido de entrada, lo que garantiza que las solicitudes idénticas devuelvan resultados en caché mientras que las configuraciones distintas generan embeddings nuevos.

De forma predeterminada, el embedding de cada entrada se almacena en caché con su propia clave, por lo que una solicitud posterior puede encontrar en caché entradas ya procesadas incluso si ha cambiado el conjunto de entradas o su orden. Si, en cambio, desea almacenar en caché todo el conjunto de entradas bajo una sola clave, establezca la opción de configuración `ai.caching.embeddings.individually` en `false`.

También puede habilitar la caché para una solicitud específica usando el método `cache`, incluso cuando la caché global está deshabilitada:

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->cache()
    ->generate();
```

Puede especificar una duración personalizada de la caché en segundos:

```php
$response = Embeddings::for(['Napa Valley has great wine.'])
    ->cache(seconds: 3600) // Cache for 1 hour
    ->generate();
```

El método de Stringable `toEmbeddings` también acepta un argumento `cache`:

```php
// Almacenar en caché con la duración predeterminada
$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings(cache: true);

// Cache for a specific duration...
$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings(cache: 3600);
```

<a name="reranking"></a>
## Reordenamiento

El reordenamiento le permite reordenar una lista de documentos según su relevancia para una consulta dada. Esto resulta útil para mejorar los resultados de búsqueda usando comprensión semántica:

La clase `Laravel\Ai\Reranking` se puede usar para reordenar documentos:

```php
use Laravel\Ai\Reranking;

$response = Reranking::of([
    'Django is a Python web framework.',
    'Laravel is a PHP web application framework.',
    'React is a JavaScript library for building user interfaces.',
])->rerank('PHP frameworks');

// Acceder al resultado principal
$response->first()->document; // "Laravel is a PHP web application framework."
$response->first()->score;    // 0.95
$response->first()->index;    // 1 (posición original)
```

El método `limit` se puede usar para restringir el número de resultados devueltos, mientras que el método `timeout` se puede usar para especificar el tiempo de espera HTTP en segundos, que por defecto es 30:

```php
$response = Reranking::of($documents)
    ->limit(5)
    ->timeout(60)
    ->rerank('search query');
```

<a name="reranking-collections"></a>
### Reordenamiento de colecciones

Por comodidad, las colecciones de Laravel se pueden reordenar usando la macro `rerank`. El primer argumento especifica qué campo(s) usar para el reordenamiento y el segundo argumento es la consulta:

```php
// Rerank by a single field...
$posts = Post::all()
    ->rerank('body', 'Laravel tutorials');

// Reordenar por varios campos (enviados como JSON)
$reranked = $posts->rerank(['title', 'body'], 'Laravel tutorials');

// Reordenar usando un closure para construir el documento
$reranked = $posts->rerank(
    fn ($post) => $post->title.': '.$post->body,
    'Laravel tutorials'
);
```

También puede limitar el número de resultados y especificar un proveedor:

```php
$reranked = $posts->rerank(
    by: 'content',
    query: 'Laravel tutorials',
    limit: 10,
    provider: Lab::Cohere,
    timeout: 60,
);
```

<a name="classification"></a>
## Clasificación

> [!WARNING]
> La clasificación actualmente es experimental y su API puede cambiar en futuras versiones menores del SDK de IA.

La clasificación le permite formular un conjunto fijo de preguntas sobre una cadena o arreglo de datos dado y recibir una respuesta tipada, respaldada por una probabilidad, para cada pregunta en lugar de texto libre. Esto resulta útil para enrutamiento, moderación y puntuación, donde necesita comparar una respuesta con un umbral o hacer afirmaciones sobre ella en sus pruebas.

La clase `Laravel\Ai\Classification` se puede usar para clasificar contenido. Cada pregunta recibe una clave, y la respuesta correspondiente se puede recuperar de la respuesta usando esa clave:

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Classification\Boolean;
use Laravel\Ai\Classification\Choice;
use Laravel\Ai\Classification\Score;

$result = Classification::of($supportRequest)
    ->questions([
        'urgent' => new Boolean('Does this request need an immediate response?', [
            'true' => 'Explicitly time-sensitive',
            'false' => 'No urgency expressed',
        ]),
        'department' => new Choice('Which team should handle this request?', [
            'billing' => 'Payments, invoices, and refunds',
            'technical' => 'Bugs, outages, and integrations',
            'sales' => 'Pricing, plans, and upgrades',
        ]),
        'frustration' => new Score('How frustrated is the customer?', [
            'Calm',
            'Frustrated',
            'Very angry',
        ]),
    ])
    ->classify();
```

Las preguntas `Boolean` devuelven la probabilidad de que la respuesta sea "true". El método `isTrue` se puede usar para determinar si esa probabilidad cumple un umbral dado, que por defecto es `0.5`:

```php
$result['urgent']->probability;             // 0.94
$result['urgent']->isTrue(threshold: 0.8);  // true
```

Las preguntas `Choice` devuelven una de las opciones dadas junto con la probabilidad de cada opción. La propiedad `confidence` indica cuán seguro está el proveedor en todo el conjunto de probabilidades, y será `null` cuando el proveedor no pueda medirla:

```php
$result['department']->choice;                      // 'technical'
$result['department']->probabilityOf('technical');  // 0.87
$result['department']->probabilities;               // ['billing' => 0.08, 'technical' => 0.87, 'sales' => 0.05]
$result['department']->confidence;                  // 0.82
```

Las preguntas `Score` devuelven una posición en los niveles ordenados proporcionados. La propiedad `score` está ponderada por probabilidad y puede quedar entre dos niveles, mientras que los métodos `level` y `label` describen el nivel más probable:

```php
$result['frustration']->score;          // 1.24, the probability-weighted level
$result['frustration']->level();        // 1, the most probable level
$result['frustration']->label();        // 'Frustrated'
$result['frustration']->normalized();   // 0.62, the score as a fraction of the highest level
$result['frustration']->probabilities;  // [0.12, 0.52, 0.36]
```

Los criterios de una pregunta `Boolean`, las descripciones de las opciones de una pregunta `Choice` y los niveles de una pregunta `Score` pueden proporcionarse como arreglos cuando una sola frase no basta. Las preguntas `Choice` requieren al menos dos opciones, mientras que las preguntas `Score` requieren al menos dos niveles.

La respuesta se puede iterar y contar, y se puede acceder a ella como un arreglo. Además, el método `answer` se puede usar para recuperar una sola respuesta, mientras que el método `collect` devuelve todas las respuestas como una [colección](/docs/{{version}}/collections):

```php
$result->answer('urgent');
$result->collect();

$result->usage;
$result->meta->provider;
```

<a name="classifying-images"></a>
### Clasificación de imágenes

Al usar los proveedores OpenAI, compatibles con OpenAI, Gemini, TypeSafe, OpenRouter o Laravel Cloud, las imágenes se pueden clasificar junto con el contenido indicado pasándolas como el segundo argumento del método `of`. Las imágenes se pueden crear usando las mismas [clases de archivo que se usan para los archivos adjuntos](#attachments):

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Classification\Boolean;
use Laravel\Ai\Files\Image;

$result = Classification::of('Inspect the product in this photo.', [
    Image::fromPath($photo),
])
    ->question('damaged', new Boolean('Does the product have visible damage?'))
    ->classify(provider: 'openai');
```

Para hacer referencia a una imagen específica en una pregunta, adjunte imágenes con claves de cadena. El SDK envía la clave de cada imagen al proveedor como su nombre:

```php
$result = Classification::of('Inspect the products in these photos.', [
    'front' => Image::fromPath($front),
    'back' => Image::fromPath($back),
])
    ->question('damaged', new Boolean('Is the product in `front` or `back` damaged?'))
    ->classify();
```

<a name="yes-or-no-decisions"></a>
### Decisiones de sí o no

Para una sola decisión de sí o no, puede usar el método `decide` disponible mediante la clase `Stringable` de Laravel, que devuelve un valor booleano en lugar de una respuesta completa. Puede describir qué significan un "sí" y un "no", y especificar la probabilidad que la respuesta debe alcanzar, que por defecto es `0.5`:

```php
use Illuminate\Support\Str;

if (Str::of($message)->decide('Is this spam?')) {
    // ...
}

$spam = Str::of($message)->decide('Is this spam?', criteria: [
    'true' => 'Unsolicited bulk mail.',
    'false' => 'A genuine message from a customer.',
], threshold: 0.9);
```

<a name="choosing-from-collections"></a>
### Selección desde colecciones

Para elegir rápidamente un solo elemento de una lista de opciones, puede usar el método `decide` disponible en la clase `Collection` de Laravel. El método acepta una pregunta y el texto que se debe clasificar, y devuelve el elemento elegido de la colección.

Las colecciones de cadenas y enums se pueden usar directamente, mientras que otros elementos deben nombrarse usando el argumento `by`. También puede proporcionar un campo, un arreglo de campos o un closure mediante el argumento `describe` para dar al modelo más detalle sobre cada opción:

```php
$department = collect(['billing', 'technical', 'sales'])
    ->decide('Which team should handle this request?', $ticket->body);

$priority = collect(Priority::cases())
    ->decide('How urgent is this request?', $ticket->body);

$department = Department::all()->decide(
    'Which department should handle this request?',
    $ticket->body,
    by: 'name',
    describe: 'description',
);
```

La descripción definida mediante el argumento `describe` sirve como criterio que el modelo usa para determinar si el texto coincide con esa opción, lo cual resulta útil cuando el nombre de una opción por sí solo es ambiguo. Cuando se proporciona un closure al argumento `describe`, este recibe cada elemento y debe devolver una cadena o un arreglo que lo describa:

```php
$priority = collect(Priority::cases())->decide(
    'How urgent is this request?',
    $ticket->body,
    describe: fn (Priority $priority) => $priority->description(),
);
```

Cuando una colección de cadenas tiene claves de cadena, sus claves se usan como las opciones y sus valores como sus descripciones, y se devuelve la clave elegida. Si se proporciona un `threshold` y la probabilidad de la opción elegida está por debajo de él, se devuelve `null`:

```php
$department = collect([
    'billing' => 'Payments, invoices, and refunds',
    'technical' => 'Bugs, outages, and integrations',
])->decide('Which team should handle this request?', $ticket->body, threshold: 0.6) ?? 'triage';
```

<a name="files"></a>
## Archivos

La clase `Laravel\Ai\Files` o las clases de archivo individuales se pueden usar para almacenar archivos con su proveedor de IA para su uso posterior en conversaciones. Esto resulta útil para documentos grandes o archivos que desea referenciar varias veces sin volver a cargarlos:

```php
use Laravel\Ai\Files\Document;
use Laravel\Ai\Files\Image;

// Store a file from a local path...
$response = Document::fromPath('/home/laravel/document.pdf')->put();
$response = Image::fromPath('/home/laravel/photo.jpg')->put();

// Store a file that is stored on a filesystem disk...
$response = Document::fromStorage('document.pdf', disk: 'local')->put();
$response = Image::fromStorage('photo.jpg', disk: 'local')->put();

// Store a file that is stored on a remote URL...
$response = Document::fromUrl('https://example.com/document.pdf')->put();
$response = Image::fromUrl('https://example.com/photo.jpg')->put();

return $response->id;
```

También puede almacenar contenido sin procesar o archivos cargados:

```php
use Laravel\Ai\Files;
use Laravel\Ai\Files\Document;

// Store raw content...
$stored = Document::fromString('Hello, World!', 'text/plain')->put();

// Store an uploaded file...
$stored = Document::fromUpload($request->file('document'))->put();
```

Una vez almacenado un archivo, puede hacer referencia al archivo al generar texto mediante agentes en lugar de volver a cargarlo:

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Files;

$response = (new SalesCoach)->prompt(
    'Analyze the attached sales transcript...',
    attachments: [
        Files\Document::fromId('file-id') // Attach a stored document...
    ]
);
```

Para recuperar un archivo almacenado previamente, use el método `get` en una instancia de archivo:

```php
use Laravel\Ai\Files\Document;

$file = Document::fromId('file-id')->get();

$file->id;
$file->mimeType();
```

Para eliminar un archivo del proveedor, use el método `delete`:

```php
Document::fromId('file-id')->delete();
```

De forma predeterminada, la clase `Files` usa el proveedor de IA predeterminado configurado en el archivo de configuración `config/ai.php` de su aplicación. Para la mayoría de las operaciones, puede especificar un proveedor distinto usando el argumento `provider`:

```php
$response = Document::fromPath(
    '/home/laravel/document.pdf'
)->put(provider: Lab::Anthropic);
```

Puede pasar opciones de carga específicas del proveedor usando el método `withProviderOptions`. Por ejemplo, puede establecer el `purpose` del archivo en OpenAI:

```php
use Laravel\Ai\Files\Document;

$response = Document::fromPath('/home/laravel/knowledge.txt')
    ->withProviderOptions(['purpose' => 'assistants'])
    ->put();
```

Para limitar el ámbito de las opciones por proveedor, pase un closure que reciba el proveedor actual:

```php
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Files\Document;

$response = Document::fromPath('/home/laravel/training.jsonl')
    ->withProviderOptions(fn (Lab|string $provider) => match ($provider) {
        Lab::OpenAI => ['purpose' => 'fine-tune'],
        default => [],
    })
    ->put();
```

<a name="using-stored-files-in-conversations"></a>
### Uso de archivos almacenados en conversaciones

Una vez que un archivo se ha almacenado con un proveedor, puede hacer referencia a él en las conversaciones del agente usando el método `fromId` en las clases `Document` o `Image`:

```php
use App\Ai\Agents\DocumentAnalyzer;
use Laravel\Ai\Files;
use Laravel\Ai\Files\Document;

$stored = Document::fromPath('/path/to/report.pdf')->put();

$response = (new DocumentAnalyzer)->prompt(
    'Summarize this document.',
    attachments: [
        Document::fromId($stored->id),
    ],
);
```

Del mismo modo, las imágenes almacenadas se pueden referenciar usando la clase `Image`:

```php
use Laravel\Ai\Files;
use Laravel\Ai\Files\Image;

$stored = Image::fromPath('/path/to/photo.jpg')->put();

$response = (new ImageAnalyzer)->prompt(
    'What is in this image?',
    attachments: [
        Image::fromId($stored->id),
    ],
);
```

<a name="vector-stores"></a>
## Almacenes vectoriales

Los almacenes vectoriales le permiten crear colecciones de archivos que se pueden buscar y que pueden usarse para generación aumentada por recuperación (RAG). La clase `Laravel\Ai\Stores` ofrece métodos para crear, recuperar y eliminar almacenes vectoriales:

```php
use Laravel\Ai\Stores;

// Create a new vector store...
$store = Stores::create('Knowledge Base');

// Create a store with additional options...
$store = Stores::create(
    name: 'Knowledge Base',
    description: 'Documentation and reference materials.',
    expiresWhenIdleFor: days(30),
);

return $store->id;
```

Para recuperar un almacén vectorial existente por su ID, use el método `get`:

```php
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

$store->id;
$store->name;
$store->fileCounts;
$store->ready;
```

Para eliminar un almacén vectorial, use el método `delete` en la clase `Stores` o en la instancia del almacén:

```php
use Laravel\Ai\Stores;

// Delete by ID...
Stores::delete('store_id');

// Or delete via a store instance...
$store = Stores::get('store_id');

$store->delete();
```

<a name="adding-files-to-stores"></a>
### Agregar archivos a los almacenes

Una vez que tenga un almacén vectorial, puede agregarle [archivos](#files) usando el método `add`. Los archivos agregados a un almacén se indexan automáticamente para la búsqueda semántica usando la [herramienta del proveedor de búsqueda de archivos](#file-search):

```php
use Laravel\Ai\Files\Document;
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

// Add a file that has already been stored with the provider...
$document = $store->add('file_id');
$document = $store->add(Document::fromId('file_id'));

// Or, store and add a file in one step...
$document = $store->add(Document::fromPath('/path/to/document.pdf'));
$document = $store->add(Document::fromStorage('manual.pdf'));
$document = $store->add($request->file('document'));

$document->id;
$document->fileId;
```

> **Nota:** Por lo general, al agregar archivos previamente almacenados a almacenes vectoriales, el ID de documento devuelto coincidirá con el ID asignado anteriormente al archivo; sin embargo, algunos proveedores de almacenamiento vectorial pueden devolver un "ID de documento" nuevo y distinto. Por lo tanto, se recomienda almacenar siempre ambos ID en su base de datos para referencia futura.

Al agregar un archivo a un almacén de Gemini, Laravel espera a que termine la importación para que el documento se pueda buscar en cuanto finaliza la llamada. Se lanzará una `Laravel\Ai\Exceptions\AiException` si la importación falla o supera los cinco minutos, por lo que quizá le convenga agregar archivos de Gemini mediante un [trabajo en cola](/docs/{{version}}/queues).

Puede adjuntar metadatos a los archivos al agregarlos a un almacén. Estos metadatos pueden usarse más tarde para filtrar los resultados de búsqueda al usar la [herramienta del proveedor de búsqueda de archivos](#file-search):

```php
$store->add(Document::fromPath('/path/to/document.pdf'), metadata: [
    'author' => 'Taylor Otwell',
    'department' => 'Engineering',
    'year' => 2026,
]);
```

Para eliminar un archivo de un almacén, use el método `remove`:

```php
$store->remove('file_id');
```

Eliminar un archivo de un almacén vectorial no lo elimina del [almacenamiento de archivos](#files) del proveedor. Para eliminar un archivo del almacén vectorial y borrarlo permanentemente del almacenamiento de archivos, use el argumento `deleteFile`:

```php
$store->remove('file_abc123', deleteFile: true);
```

<a name="listing-store-documents"></a>
### Listado de documentos del almacén

**Proveedores compatibles:** OpenAI, Azure, Gemini

Para enumerar los documentos de un almacén, utilice el método `documents`. Este método devuelve una [colección perezosa](/docs/{{version}}/collections#lazy-collections), por lo que cada página de documentos solo se solicita al proveedor a medida que itera sobre la colección:

```php
use Laravel\Ai\Stores;

$store = Stores::get('store_id');

foreach ($store->documents() as $document) {
    $document->id;
    $document->fileId;
    $document->status;
    $document->metadata;
}
```

La propiedad `status` es un valor de enumeración `Laravel\\Ai\\Enums\\StoreDocumentStatus` de `Completed`, `Pending` o `Failed`, o `null` si el proveedor no informa de un estado. Puede utilizar el método `completed` para determinar si el proveedor ha terminado de procesar un documento. Cualquier metadato adjuntado cuando se agregó el archivo se devuelve como un arreglo.

El ID de un documento no siempre coincide con el ID del archivo del que se creó, por lo que debe pasar el propio documento, o su `id`, al método `remove`. Gemini no devuelve el ID del archivo original, por lo que la propiedad `fileId` será `null` en los almacenes de Gemini.

Dado que eliminar documentos cambia las páginas devueltas por el proveedor, debe reunir los documentos que desee eliminar utilizando el método `collect` antes de eliminarlos:

```php
use Laravel\Ai\Enums\StoreDocumentStatus;
use Laravel\Ai\Responses\Data\StoreDocument;

$store->documents()
    ->filter(fn (StoreDocument $document) => $document->status === StoreDocumentStatus::Failed)
    ->collect()
    ->each(fn (StoreDocument $document) => $store->remove($document));
```

<a name="usage"></a>
## Uso

Toda respuesta contiene una propiedad `usage` con los recuentos de tokens informados por el proveedor. Los recuentos de entrada y salida son totales, por lo que los tokens contados como tokens en caché o de razonamiento también se incluyen en el total al que pertenecen:

```php
$response = (new SalesCoach)->prompt('Analyze this sales transcript...');

$response->usage->inputTokens;
$response->usage->outputTokens;
$response->usage->totalTokens();
```

La generación de texto devuelve una instancia de `Laravel\Ai\Responses\Data\TextUsage`, que desglosa estos totales aún más. Cada uno de estos valores será `null`, en lugar de `0`, cuando el proveedor no lo informe:

```php
$response->usage->cacheReadInputTokens; // Subset of the input tokens read from a prompt cache...
$response->usage->cacheWriteInputTokens; // Subset of the input tokens written to a prompt cache...
$response->usage->reasoningTokens; // Subset of the output tokens spent on reasoning...

$response->usage->uncachedInputTokens(); // Input tokens that were neither read from nor written to the cache...
```

Las lecturas de caché, las escrituras de caché y la entrada sin caché se facturan a tasas distintas, por lo que debe calcular el precio de estos tres recuentos por separado en lugar de usar solo el total de entrada.

Las capacidades restantes devuelven un objeto de uso que contiene los recuentos específicos de cada una:

<div class="overflow-auto">

| Capacidad | Objeto de uso | Agrega |
|---|---|---|
| Texto, clasificación | `TextUsage` | Tokens de lectura de caché, escritura de caché y razonamiento |
| Imágenes | `ImageUsage` | `imageInputTokens` e `imageOutputTokens` |
| Transcripción | `TranscriptionUsage` | `audioSeconds`, la duración del audio transcrito |
| Reordenamiento | `RerankingUsage` | `searchUnits`, que algunos proveedores facturan en lugar de tokens |
| Audio, embeddings | `Usage` | |

</div>

No todos los proveedores informan todos los recuentos, y los recuentos que un proveedor no informe serán `null`:

```php
use Laravel\Ai\Image;
use Laravel\Ai\Transcription;

Image::of('A donut sitting on the kitchen counter')->generate()->usage->imageOutputTokens;

Transcription::fromPath('/home/laravel/meeting.mp3')->generate()->usage->audioSeconds;
```

<a name="failover"></a>
## Conmutación por error

Al enviar prompts o generar otros medios, puede proporcionar un arreglo de proveedores o modelos para cambiar automáticamente a un proveedor o modelo de respaldo si el proveedor principal sufre una interrupción del servicio o alcanza un límite de solicitudes:

```php
use App\Ai\Agents\SalesCoach;
use Laravel\Ai\Enums\Lab;
use Laravel\Ai\Image;

$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: [Lab::OpenAI, Lab::Anthropic],
);

$image = Image::of('A donut sitting on the kitchen counter')
    ->generate(provider: [Lab::Gemini, Lab::xAI]);
```

La conmutación por error solo se produce cuando se lanza una `FailoverableException`, por ejemplo, por un límite de solicitudes (`RateLimitedException`), un proveedor sobrecargado o no disponible (`ProviderOverloadedException`) o créditos insuficientes (`InsufficientCreditsException`). Los errores comunes, como un error de validación o una solicitud incorrecta, no activarán la conmutación por error.

Cuando pasa una lista simple de proveedores, como `[Lab::OpenAI, Lab::Anthropic]`, cada proveedor usa su modelo predeterminado. Para especificar un modelo particular para cada proveedor en la cadena de conmutación por error, pase un arreglo asociativo indexado por proveedor y use el `value` del enum `Lab` como clave (los casos del enum no se pueden usar directamente como claves de arreglos PHP):

```php
use Laravel\Ai\Enums\Lab;

$response = (new SalesCoach)->prompt(
    'Analyze this sales transcript...',
    provider: [
        Lab::Gemini->value => 'gemini-3-flash-preview',
        Lab::DeepSeek->value => 'deepseek-v4-pro',
    ],
);
```

<a name="testing"></a>
## Pruebas

Al falsificar la generación encolada de imágenes, audio, transcripción o embeddings, cualquier callback `then` registrado en la generación encolada se invocará con la respuesta falsificada, lo que le permite probar la lógica contenida en el callback. Si prefiere que estos callbacks no se invoquen, también puede falsificar la cola usando `Queue::fake()`.

<a name="testing-agents"></a>
### Agentes

Para falsificar las respuestas de un agente durante las pruebas, llame al método `fake` en la clase del agente. Opcionalmente, puede proporcionar un arreglo de respuestas o un closure:

```php
use App\Ai\Agents\SalesCoach;

// Generar automáticamente una respuesta fija para cada prompt
SalesCoach::fake();

// Provide a list of prompt responses...
SalesCoach::fake([
    'First response',
    'Second response',
]);

// Manejar dinámicamente las respuestas a prompts según el prompt entrante
SalesCoach::fake(function (string $prompt) {
    return 'Response for: '.$prompt;
});
```

Al falsificar un agente que devuelve salida estructurada, puede proporcionar arreglos como respuestas. El agente devolverá una respuesta estructurada que contiene los datos indicados:

```php
SalesCoach::fake([
    ['score' => 87],
]);
```

También puede falsificar una respuesta que está esperando aprobación de herramienta:

```php
use Laravel\Ai\Approvals\PendingApproval;
use Laravel\Ai\Responses\AgentResponse;

FileAssistant::fake([
    AgentResponse::fakeWithPendingApprovals([
        new PendingApproval(
            id: 'call_abc',
            tool: 'DeleteFile',
            arguments: ['path' => 'invoice.pdf'],
            reason: 'This will permanently delete a file.',
        ),
    ]),
]);

$response = (new FileAssistant)->prompt('Delete the invoice.');

$response->hasPendingApprovals(); // true
```

Además, puede falsificar una respuesta que incluye razonamiento. La instancia falsa emite eventos de razonamiento, por lo que el razonamiento también se informa en las ejecuciones en streaming:

```php
use Laravel\Ai\Responses\AgentResponse;

SalesCoach::fake([
    AgentResponse::fakeWithReasoning('They asked about pricing.', 'Plans start at $10.'),
]);

$response = (new SalesCoach)->stream('What does it cost?');

foreach ($response as $event) {
    // ...
}

$response->reasoning; // 'They asked about pricing.'
```

> **Nota:** Cuando `Agent::fake()` se invoca en un agente que devuelve salida estructurada y no se proporcionó explícitamente una salida falsa, Laravel generará automáticamente datos falsos que coincidan con el esquema de salida definido por su agente.

Después de enviar el prompt al agente, puede hacer afirmaciones sobre los prompts recibidos:

```php
use Laravel\Ai\Prompts\AgentPrompt;

SalesCoach::assertPrompted('Analyze this...');

SalesCoach::assertPrompted(function (AgentPrompt $prompt) {
    return $prompt->contains('Analyze');
});

SalesCoach::assertPromptedTimes(3);

SalesCoach::assertNotPrompted('Missing prompt');

SalesCoach::assertNeverPrompted();
```

Al comprobar una continuación de aprobación, puede inspeccionar las decisiones de aprobación del prompt:

```php
use Laravel\Ai\Approvals\Decisions;
use Laravel\Ai\Prompts\AgentPrompt;

FileAssistant::fake();

(new FileAssistant)->prompt(Decisions::from([
    'call_abc' => true,
]));

FileAssistant::assertPrompted(function (AgentPrompt $prompt) {
    return $prompt->hasApprovalDecisions()
        && $prompt->approvalDecisions->get('call_abc')->isApproved();
});
```

Para las invocaciones de agentes encolados, use los métodos de aserción para operaciones encoladas:

```php
use Laravel\Ai\QueuedAgentPrompt;

SalesCoach::assertQueued('Analyze this...');

SalesCoach::assertQueued(function (QueuedAgentPrompt $prompt) {
    return $prompt->contains('Analyze');
});

SalesCoach::assertNotQueued('Missing prompt');

SalesCoach::assertNeverQueued();
```

Para asegurar que todas las invocaciones de agente tengan una respuesta falsa correspondiente, puede usar `preventStrayPrompts`. Si un agente se invoca sin una respuesta falsa definida, se lanzará una excepción:

```php
SalesCoach::fake()->preventStrayPrompts();
```

<a name="testing-images"></a>
### Imágenes

Las generaciones de imágenes se pueden falsificar invocando el método `fake` en la clase `Image`. Una vez falsificada la imagen, se pueden realizar diversas afirmaciones sobre los prompts de generación de imagen registrados:

```php
use Laravel\Ai\Image;
use Laravel\Ai\Prompts\ImagePrompt;
use Laravel\Ai\Prompts\QueuedImagePrompt;

// Generar automáticamente una respuesta fija para cada prompt
Image::fake();

// Provide a list of prompt responses...
Image::fake([
    base64_encode($firstImage),
    base64_encode($secondImage),
]);

// Dynamically handle prompt responses based on the incoming prompt...
Image::fake(function (ImagePrompt $prompt) {
    return base64_encode('...');
});
```

Después de generar imágenes, puede hacer afirmaciones sobre los prompts recibidos:

```php
Image::assertGenerated(function (ImagePrompt $prompt) {
    return $prompt->contains('sunset') && $prompt->isLandscape();
});

Image::assertNotGenerated(
    fn (ImagePrompt $prompt) => $prompt->contains('Missing prompt')
);

Image::assertNothingGenerated();
```

Para las generaciones de imágenes encoladas, use los métodos de afirmación encolados:

```php
Image::assertQueued(
    fn (QueuedImagePrompt $prompt) => $prompt->contains('sunset')
);

Image::assertNotQueued(
    fn (QueuedImagePrompt $prompt) => $prompt->contains('Missing prompt')
);

Image::assertNothingQueued();
```

Para asegurar que todas las generaciones de imágenes tengan una respuesta falsa correspondiente, puede usar `preventStrayImages`. Si se genera una imagen sin una respuesta falsa definida, se lanzará una excepción:

```php
Image::fake()->preventStrayImages();
```

<a name="testing-audio"></a>
### Audio

Las generaciones de audio se pueden falsificar invocando el método `fake` en la clase `Audio`. Una vez falsificado el audio, se pueden realizar diversas afirmaciones sobre los prompts de generación de audio registrados:

```php
use Laravel\Ai\Audio;
use Laravel\Ai\Prompts\AudioPrompt;
use Laravel\Ai\Prompts\QueuedAudioPrompt;

// Generar automáticamente una respuesta fija para cada prompt
Audio::fake();

// Provide a list of prompt responses...
Audio::fake([
    base64_encode($firstAudio),
    base64_encode($secondAudio),
]);

// Dynamically handle prompt responses based on the incoming prompt...
Audio::fake(function (AudioPrompt $prompt) {
    return base64_encode('...');
});
```

Después de generar audio, puede hacer afirmaciones sobre los prompts recibidos:

```php
Audio::assertGenerated(function (AudioPrompt $prompt) {
    return $prompt->contains('Hello') && $prompt->isFemale();
});

Audio::assertNotGenerated(
    fn (AudioPrompt $prompt) => $prompt->contains('Missing prompt')
);

Audio::assertNothingGenerated();
```

Para las generaciones de audio encoladas, use los métodos de afirmación encolados:

```php
Audio::assertQueued(
    fn (QueuedAudioPrompt $prompt) => $prompt->contains('Hello')
);

Audio::assertNotQueued(
    fn (QueuedAudioPrompt $prompt) => $prompt->contains('Missing prompt')
);

Audio::assertNothingQueued();
```

Para asegurar que todas las generaciones de audio tengan una respuesta falsa correspondiente, puede usar `preventStrayAudio`. Si se genera audio sin una respuesta falsa definida, se lanzará una excepción:

```php
Audio::fake()->preventStrayAudio();
```

<a name="testing-transcriptions"></a>
### Transcripciones

Las generaciones de transcripción se pueden falsificar invocando el método `fake` en la clase `Transcription`. Una vez falsificada la transcripción, se pueden realizar diversas afirmaciones sobre los prompts de generación de transcripción registrados:

```php
use Laravel\Ai\Transcription;
use Laravel\Ai\Prompts\TranscriptionPrompt;
use Laravel\Ai\Prompts\QueuedTranscriptionPrompt;

// Generar automáticamente una respuesta fija para cada prompt
Transcription::fake();

// Provide a list of prompt responses...
Transcription::fake([
    'First transcription text.',
    'Second transcription text.',
]);

// Manejar dinámicamente las respuestas a prompts según el prompt entrante
Transcription::fake(function (TranscriptionPrompt $prompt) {
    return 'Transcribed text...';
});
```

Después de generar transcripciones, puede hacer afirmaciones sobre los prompts recibidos:

```php
Transcription::assertGenerated(function (TranscriptionPrompt $prompt) {
    return $prompt->language === 'en' && $prompt->isDiarized();
});

Transcription::assertNotGenerated(
    fn (TranscriptionPrompt $prompt) => $prompt->language === 'fr'
);

Transcription::assertNothingGenerated();
```

Para las generaciones de transcripción encoladas, use los métodos de afirmación encolados:

```php
Transcription::assertQueued(
    fn (QueuedTranscriptionPrompt $prompt) => $prompt->isDiarized()
);

Transcription::assertNotQueued(
    fn (QueuedTranscriptionPrompt $prompt) => $prompt->language === 'fr'
);

Transcription::assertNothingQueued();
```

Para asegurar que todas las generaciones de transcripción tengan una respuesta falsa correspondiente, puede usar `preventStrayTranscriptions`. Si se genera una transcripción sin una respuesta falsa definida, se lanzará una excepción:

```php
Transcription::fake()->preventStrayTranscriptions();
```

<a name="testing-embeddings"></a>
### Embeddings

Las generaciones de embeddings se pueden falsificar invocando el método `fake` en la clase `Embeddings`. Una vez falsificados los embeddings, se pueden realizar diversas afirmaciones sobre los prompts de generación de embeddings registrados:

```php
use Laravel\Ai\Embeddings;
use Laravel\Ai\Prompts\EmbeddingsPrompt;
use Laravel\Ai\Prompts\QueuedEmbeddingsPrompt;

// Automatically generate fake embeddings of the proper dimensions for every prompt...
Embeddings::fake();

// Proporcionar una lista de respuestas a prompts
Embeddings::fake([
    [$firstEmbeddingVector],
    [$secondEmbeddingVector],
]);

// Manejar dinámicamente las respuestas a prompts según el prompt entrante
Embeddings::fake(function (EmbeddingsPrompt $prompt) {
    return array_map(
        fn () => Embeddings::fakeEmbedding($prompt->dimensions),
        $prompt->inputs
    );
});
```

Después de generar embeddings, puede hacer afirmaciones sobre los prompts recibidos:

```php
Embeddings::assertGenerated(function (EmbeddingsPrompt $prompt) {
    return $prompt->contains('Laravel') && $prompt->dimensions === 1536;
});

Embeddings::assertNotGenerated(
    fn (EmbeddingsPrompt $prompt) => $prompt->contains('Other')
);

Embeddings::assertNothingGenerated();
```

Para las generaciones de embeddings encoladas, use los métodos de afirmación encolados:

```php
Embeddings::assertQueued(
    fn (QueuedEmbeddingsPrompt $prompt) => $prompt->contains('Laravel')
);

Embeddings::assertNotQueued(
    fn (QueuedEmbeddingsPrompt $prompt) => $prompt->contains('Other')
);

Embeddings::assertNothingQueued();
```

Para asegurar que todas las generaciones de embeddings tengan una respuesta falsa correspondiente, puede usar `preventStrayEmbeddings`. Si se generan embeddings sin una respuesta falsa definida, se lanzará una excepción:

```php
Embeddings::fake()->preventStrayEmbeddings();
```

<a name="testing-reranking"></a>
### Reordenamiento

Las operaciones de reordenamiento se pueden falsificar invocando el método `fake` en la clase `Reranking`:

```php
use Laravel\Ai\Reranking;
use Laravel\Ai\Prompts\RerankingPrompt;
use Laravel\Ai\Responses\Data\RankedDocument;

// Automatically generate a fake reranked responses...
Reranking::fake();

// Proporcionar respuestas personalizadas
Reranking::fake([
    [
        new RankedDocument(index: 0, document: 'First', score: 0.95),
        new RankedDocument(index: 1, document: 'Second', score: 0.80),
    ],
]);
```

Después del reordenamiento, puede hacer afirmaciones sobre las operaciones realizadas:

```php
Reranking::assertReranked(function (RerankingPrompt $prompt) {
    return $prompt->contains('Laravel') && $prompt->limit === 5;
});

Reranking::assertNotReranked(
    fn (RerankingPrompt $prompt) => $prompt->contains('Django')
);

Reranking::assertNothingReranked();
```

<a name="testing-classification"></a>
### Clasificación

La clasificación se puede falsificar invocando el método `fake` en la clase `Classification`. Si no se proporcionan respuestas personalizadas, Laravel generará automáticamente respuestas que coincidan con la forma de cada pregunta:

```php
use Laravel\Ai\Classification;
use Laravel\Ai\Prompts\ClassificationPrompt;
use Laravel\Ai\Responses\Data\BooleanAnswer;
use Laravel\Ai\Responses\Data\ChoiceAnswer;

// Automatically generate fake answers...
Classification::fake();

// Proporcionar respuestas para preguntas específicas
Classification::fake([
    [
        'urgent' => new BooleanAnswer(0.94),
        'department' => new ChoiceAnswer('technical', [
            'billing' => 0.08,
            'technical' => 0.87,
            'sales' => 0.05,
        ], confidence: 0.82),
    ],
]);

// Construir respuestas a partir del prompt
Classification::fake(fn (ClassificationPrompt $prompt) => [
    'urgent' => new BooleanAnswer($prompt->contains('ASAP') ? 1.0 : 0.0),
]);
```

Las preguntas omitidas de una respuesta falsa seguirán recibiendo una respuesta generada, por lo que sus pruebas solo necesitan proporcionar las respuestas sobre las que hacen afirmaciones.

Después de clasificar, puede hacer afirmaciones sobre las operaciones realizadas:

```php
Classification::assertClassified(function (ClassificationPrompt $prompt) {
    return $prompt->contains('refund') && $prompt->asks('department');
});

Classification::assertNotClassified(
    fn (ClassificationPrompt $prompt) => $prompt->asks('sentiment')
);

Classification::assertNothingClassified();
```

<a name="testing-files"></a>
### Archivos

Las operaciones con archivos se pueden falsificar invocando el método `fake` en la clase `Files`:

```php
use Laravel\Ai\Files;

Files::fake();
```

Una vez falsificadas las operaciones con archivos, puede hacer afirmaciones sobre las cargas y eliminaciones que ocurrieron:

```php
use Laravel\Ai\Contracts\Files\StorableFile;
use Laravel\Ai\Files\Document;

// Store files...
Document::fromString('Hello, Laravel!', mimeType: 'text/plain')
    ->as('hello.txt')
    ->put();

// Hacer aserciones
Files::assertStored(fn (StorableFile $file) =>
    (string) $file === 'Hello, Laravel!' &&
        $file->mimeType() === 'text/plain'
);

Files::assertNotStored(fn (StorableFile $file) =>
    (string) $file === 'Hello, World!'
);

Files::assertNothingStored();
```

Para hacer aserciones sobre eliminaciones de archivos, puede pasar un ID de archivo:

```php
Files::assertDeleted('file-id');
Files::assertNotDeleted('file-id');
Files::assertNothingDeleted();
```

<a name="testing-vector-stores"></a>
### Almacenes vectoriales

Las operaciones con almacenes vectoriales se pueden falsificar invocando el método `fake` en la clase `Stores`. Falsificar almacenes también falsificará automáticamente las [operaciones con archivos](#files):

```php
use Laravel\Ai\Stores;

Stores::fake();
```

Una vez falsificadas las operaciones con almacenes, puede hacer afirmaciones sobre los almacenes creados o eliminados:

```php
use Laravel\Ai\Stores;

// Create store...
$store = Stores::create('Knowledge Base');

// Make assertions...
Stores::assertCreated('Knowledge Base');

Stores::assertCreated(fn (string $name, ?string $description) =>
    $name === 'Knowledge Base'
);

Stores::assertNotCreated('Other Store');

Stores::assertNothingCreated();
```

Para afirmar sobre eliminaciones de almacenes, puede proporcionar el ID del almacén:

```php
Stores::assertDeleted('store_id');
Stores::assertNotDeleted('other_store_id');
Stores::assertNothingDeleted();
```

Para afirmar que se agregaron o eliminaron archivos de un almacén, use los métodos de afirmación en una instancia de `Store` dada:

```php
Stores::fake();

$store = Stores::get('store_id');

// Add / remove files...
$store->add('added_id');
$store->remove('removed_id');

// Make assertions...
$store->assertAdded('added_id');
$store->assertRemoved('removed_id');

$store->assertNotAdded('other_file_id');
$store->assertNotRemoved('other_file_id');
```

Si un archivo se almacena en el [almacenamiento de archivos](#files) del proveedor y se agrega a un almacén vectorial en la misma solicitud, es posible que no conozca el ID del proveedor del archivo. En este caso, puede pasar un closure al método `assertAdded` para afirmar sobre el contenido del archivo agregado:

```php
use Laravel\Ai\Contracts\Files\StorableFile;
use Laravel\Ai\Files\Document;

$store->add(Document::fromString('Hello, World!', 'text/plain')->as('hello.txt'));

$store->assertAdded(fn (StorableFile $file) => $file->name() === 'hello.txt');
$store->assertAdded(fn (StorableFile $file) => $file->content() === 'Hello, World!');
```

Cuando las operaciones del almacén se falsifican, los archivos agregados a un almacén se devuelven mediante el método `documents` del almacén, y los eliminados no. También puede sembrar un almacén falsificado con documentos utilizando el método `withDocuments`, que acepta IDs de archivo o instancias `StoreDocument`:

```php
use Laravel\Ai\Enums\StoreDocumentStatus;
use Laravel\Ai\Responses\Data\StoreDocument;
use Laravel\Ai\Stores;

Stores::fake()->withDocuments('store_id', [
    'file_id',
    new StoreDocument('document_id', status: StoreDocumentStatus::Pending),
]);

$documents = Stores::get('store_id')->documents();
```

<a name="events"></a>
## Eventos

El SDK de IA de Laravel despacha una variedad de [eventos](/docs/{{version}}/events), incluidos:

- `AddingFileToStore`
- `AddingFileToStoreFailed`
- `AgentFailed`
- `AgentFailedOver`
- `AgentPrompted`
- `AgentStreamed`
- `AudioFailed`
- `AudioGenerated`
- `ClassificationFailed`
- `Classified`
- `Classifying`
- `CreatingStore`
- `CreatingStoreFailed`
- `EmbeddingsFailed`
- `EmbeddingsGenerated`
- `FileAddedToStore`
- `FileDeleted`
- `FileRemovedFromStore`
- `FileStored`
- `GeneratingAudio`
- `GeneratingEmbeddings`
- `GeneratingImage`
- `GeneratingTranscription`
- `ImageFailed`
- `ImageGenerated`
- `InvokingTool`
- `PromptingAgent`
- `ProviderFailedOver`
- `RemovingFileFromStore`
- `RemovingFileFromStoreFailed`
- `Reranked`
- `Reranking`
- `RerankingFailed`
- `StartingStep`
- `StepCompleted`
- `StepFailed`
- `StoreCreated`
- `StoreDeleted`
- `StoringFile`
- `StoringFileFailed`
- `StreamingAgent`
- `ToolApprovalRequested`
- `ToolApprovalResolved`
- `ToolFailed`
- `ToolInvoked`
- `TranscriptionFailed`
- `TranscriptionGenerated`

Puede escuchar cualquiera de estos eventos para registrar o almacenar información de uso del SDK de IA.
