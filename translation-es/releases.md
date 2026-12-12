# Notas de la versión

- [Esquema de versionado](#versioning-scheme)
- [Política de soporte](#support-policy)
- [Laravel 13](#laravel-13)

<a name="versioning-scheme"></a>
## Esquema de versionado

Laravel y sus otros paquetes first-party siguen el [versionado semántico](https://semver.org). Las versiones principales del framework se publican cada año (~Q1), mientras que las versiones menores y de parches pueden publicarse con una frecuencia de cada semana. Las versiones menores y de parches **nunca** deben contener cambios incompatibles.

Al referenciar el framework de Laravel o sus componentes desde su aplicación o paquete, siempre debe utilizar una restricción de versión como `^13.0`, ya que las versiones principales de Laravel sí incluyen cambios incompatibles. Sin embargo, nos esforzamos por garantizar siempre que pueda actualizar a una nueva versión principal en un día o menos.

<a name="named-arguments"></a>
#### Argumentos con nombre

Los [argumentos con nombre](https://www.php.net/manual/en/functions.arguments.php#functions.named-arguments) no están cubiertos por las directrices de compatibilidad hacia atrás de Laravel. Podemos optar por renombrar los argumentos de las funciones cuando sea necesario para mejorar la base de código de Laravel. Por lo tanto, el uso de argumentos con nombre al llamar a métodos de Laravel debe hacerse con precaución y entendiendo que los nombres de los parámetros pueden cambiar en el futuro.

<a name="support-policy"></a>
## Política de soporte

Para todas las versiones de Laravel, se proporcionan correcciones de errores durante 18 meses y correcciones de seguridad durante 2 años. Para todas las bibliotecas adicionales, solo la versión principal más reciente recibe correcciones de errores. Además, revise las versiones de base de datos [compatibles con Laravel](/docs/{{version}}/database#introduction).

<div class="overflow-auto">

| Versión | PHP (*)   | Lanzamiento         | Correcciones de errores hasta     | Correcciones de seguridad hasta |
| ------- |-----------| ------------------- | ------------------- | -------------------- |
| 10      | 8.1 - 8.3 | 14 de febrero de 2023 | 6 de agosto de 2024    | 4 de febrero de 2025   |
| 11      | 8.2 - 8.4 | 12 de marzo de 2024    | 3 de septiembre de 2025 | 12 de marzo de 2026     |
| 12      | 8.2 - 8.5 | 24 de febrero de 2025 | 13 de agosto de 2026   | 24 de febrero de 2027  |
| 13      | 8.3 - 8.5 | 17 de marzo de 2026    | Q3 2027             | 17 de marzo de 2028     |

</div>

<div class="version-colors">
    <div class="end-of-life">
        <div class="color-box"></div>
        <div>End of life</div>
    </div>
    <div class="security-fixes">
        <div class="color-box"></div>
        <div>Security fixes only</div>
    </div>
</div>

(*) Versiones de PHP compatibles

<a name="laravel-13"></a>
## Laravel 13

Laravel 13 continúa con la cadencia anual de versiones de Laravel, con un enfoque en los flujos de trabajo nativos de IA, valores predeterminados más sólidos y API de desarrollador más expresivas. Esta versión incluye primitivas de IA first-party, recursos JSON:API, capacidades de búsqueda semántica y vectorial, y mejoras incrementales en colas, caché y seguridad.

<a name="minimal-breaking-changes"></a>
### Cambios incompatibles mínimos

Gran parte de nuestro enfoque durante este ciclo de versión se ha centrado en minimizar los cambios incompatibles. En su lugar, nos hemos dedicado a publicar de forma continua mejoras de calidad de vida a lo largo del año que no rompen las aplicaciones existentes.

Por lo tanto, la versión de Laravel 13 es una actualización relativamente sencilla en cuanto al esfuerzo, aunque sigue ofreciendo nuevas capacidades sustanciales. A la luz de esto, la mayoría de las aplicaciones de Laravel pueden actualizarse a Laravel 13 sin cambiar mucho el código de la aplicación.

<a name="php-8"></a>
### PHP 8.3

Laravel 13.x requiere una versión mínima de PHP de 8.3.

<a name="ai-sdk"></a>
### Laravel AI SDK

Laravel 13 introduce el [Laravel AI SDK](https://laravel.com/ai) propio de Laravel, que proporciona una API unificada para la generación de texto, agentes con llamada a herramientas, embeddings, audio, imágenes e integraciones con almacenes vectoriales.

Con el AI SDK, puede crear funcionalidades de IA agnósticas respecto al proveedor manteniendo una experiencia de desarrollador coherente y nativa de Laravel.

Por ejemplo, un agente básico puede recibir indicaciones con una sola llamada:

```php
use App\Ai\Agents\SalesCoach;

$response = SalesCoach::make()->prompt('Analyze this sales transcript...');

return (string) $response;
```

El Laravel AI SDK también puede generar imágenes, audio y embeddings:

Para casos de uso de generación visual, el SDK ofrece una API sencilla para crear imágenes a partir de indicaciones en lenguaje natural:

```php
use Laravel\Ai\Image;

$image = Image::of('A donut sitting on the kitchen counter')->generate();

$rawContent = (string) $image;
```

Para experiencias de voz, puede sintetizar audio con sonido natural a partir de texto para asistentes, narraciones y funcionalidades de accesibilidad:

```php
use Laravel\Ai\Audio;

$audio = Audio::of('I love coding with Laravel.')->generate();

$rawContent = (string) $audio;
```

Y para flujos de búsqueda semántica y recuperación, puede generar embeddings directamente a partir de cadenas:

```php
use Illuminate\Support\Str;

$embeddings = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

<a name="json-api"></a>
### Recursos JSON:API

Laravel ahora incluye [recursos JSON:API](/docs/{{version}}/eloquent-resources#jsonapi-resources) first-party, lo que facilita devolver respuestas conformes a la especificación JSON:API.

Los recursos JSON:API gestionan la serialización de objetos de recurso, la inclusión de relaciones, los conjuntos de campos dispersos, los enlaces y los encabezados de respuesta conformes a JSON:API.

<a name="request-forgery-protection"></a>
### Protección contra la falsificación de solicitudes

Por seguridad, el middleware de [protección contra la falsificación de solicitudes](/docs/{{version}}/csrf#preventing-csrf-requests) de Laravel se ha reforzado y formalizado como `PreventRequestForgery`, lo que añade una verificación de solicitudes que tiene en cuenta el origen manteniendo la compatibilidad con la protección CSRF basada en tokens.

<a name="queue-routing"></a>
### Enrutamiento de colas

Laravel 13 añade el [enrutamiento de colas por clase](/docs/{{version}}/queues#queue-routing) mediante `Queue::route(...)`, lo que le permite definir reglas predeterminadas de enrutamiento de cola / conexión para trabajos específicos en un lugar central:

```php
Queue::route(ProcessPodcast::class, connection: 'redis', queue: 'podcasts');
```

<a name="php-attributes"></a>
### Atributos PHP ampliados

Laravel 13 sigue ampliando el soporte de atributos PHP first-party en todo el framework, haciendo que la configuración común y los aspectos de comportamiento sean más declarativos y estén colocados junto a sus clases y métodos.

Las novedades destacadas incluyen atributos de controlador y de autorización como [`#[Middleware]`](/docs/{{version}}/controllers#controller-middleware) y [`#[Authorize]`](/docs/{{version}}/controllers#authorization-attributes), así como controles de trabajos orientados a colas como [`#[Tries]`](/docs/{{version}}/queues#max-job-attempts-and-timeout), [`#[Backoff]`](/docs/{{version}}/queues#dealing-with-failed-jobs), [`#[Timeout]`](/docs/{{version}}/queues#max-job-attempts-and-timeout) y [`#[FailOnTimeout]`](/docs/{{version}}/queues#failing-on-timeout).

Por ejemplo, el middleware de controlador y las comprobaciones de políticas ahora pueden declararse directamente en clases y métodos:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Comment;
use App\Models\Post;
use Illuminate\Routing\Attributes\Controllers\Authorize;
use Illuminate\Routing\Attributes\Controllers\Middleware;

#[Middleware('auth')]
class CommentController
{
    #[Middleware('subscribed')]
    #[Authorize('create', [Comment::class, 'post'])]
    public function store(Post $post)
    {
        // ...
    }
}
```

También se han introducido atributos adicionales en las API de Eloquent, eventos, notificaciones, validación, pruebas y serialización de recursos, lo que le ofrece una opción coherente centrada en atributos en más áreas del framework.

<a name="cache-touch"></a>
### Extensión del TTL de caché

Laravel ahora incluye [`Cache::touch(...)`](/docs/{{version}}/cache), que le permite extender el TTL de un elemento de caché existente sin recuperar ni volver a almacenar su valor.

<a name="semantic-search"></a>
### Búsqueda semántica / vectorial

Laravel 13 refuerza su apuesta por la búsqueda semántica con soporte nativo de consultas vectoriales, flujos de trabajo de embeddings y API relacionadas documentadas en [búsqueda](/docs/{{version}}/search#semantic-vector-search), [consultas](/docs/{{version}}/queries#vector-similarity-clauses) y el [AI SDK](/docs/{{version}}/ai-sdk#embeddings).

Estas funcionalidades facilitan la creación de experiencias de búsqueda impulsadas por IA con PostgreSQL + `pgvector`, incluida la búsqueda por similitud contra embeddings generados directamente a partir de cadenas.

Por ejemplo, puede ejecutar búsquedas por similitud semántica directamente desde el constructor de consultas:

```php
$documents = DB::table('documents')
    ->whereVectorSimilarTo('embedding', 'Best wineries in Napa Valley')
    ->limit(10)
    ->get();
```
