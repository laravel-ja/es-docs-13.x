# Búsqueda

- [Introducción](#introduction)
    - [Búsqueda de texto completo](#introduction-full-text-search)
    - [Búsqueda semántica / vectorial](#introduction-semantic-vector-search)
    - [Reordenamiento](#introduction-reranking)
    - [Motores de búsqueda de Scout](#introduction-scout-search-engines)
- [Búsqueda de texto completo](#full-text-search)
    - [Agregar índices de texto completo](#adding-full-text-indexes)
    - [Ejecutar consultas de texto completo](#running-full-text-queries)
- [Búsqueda semántica / vectorial](#semantic-vector-search)
    - [Generar embeddings](#generating-embeddings)
    - [Almacenar e indexar vectores](#storing-and-indexing-vectors)
    - [Consultar por similitud](#querying-by-similarity)
- [Reordenar resultados](#reranking-results)
- [Laravel Scout](#laravel-scout)
    - [Motor de base de datos](#database-engine)
    - [Motores de terceros](#third-party-engines)
- [Combinar técnicas](#combining-techniques)

<a name="introduction"></a>
## Introducción

Casi todas las aplicaciones necesitan búsqueda. Ya sea que tus usuarios busquen artículos relevantes en una base de conocimiento, exploren un catálogo de productos o hagan preguntas en lenguaje natural sobre un conjunto de documentos, Laravel ofrece herramientas integradas para manejar cada uno de estos escenarios, y a menudo no necesitas ningún servicio externo para lograrlo.

La mayoría de las aplicaciones descubrirá que las opciones integradas basadas en la base de datos que ofrece Laravel son más que suficientes; los servicios externos de búsqueda solo son necesarios cuando necesitas funciones como el filtrado facetado o la búsqueda geográfica a gran escala.

<a name="introduction-full-text-search"></a>
#### Búsqueda de texto completo

Cuando necesitas una clasificación por relevancia de palabras clave, en la que la base de datos puntúa y ordena los resultados según lo bien que coinciden con los términos de búsqueda, el método del constructor de consultas `whereFullText` de Laravel aprovecha los índices nativos de texto completo en MariaDB, MySQL y PostgreSQL. La búsqueda de texto completo entiende los límites de las palabras y el stemming, por lo que una búsqueda de "running" puede coincidir con registros que contienen "run". No se requiere ningún servicio externo.

<a name="introduction-semantic-vector-search"></a>
#### Búsqueda semántica / vectorial

Para la búsqueda semántica impulsada por IA que coincide los resultados por su *significado* en lugar de por palabras clave exactas, el método del constructor de consultas `whereVectorSimilarTo` usa embeddings vectoriales almacenados en PostgreSQL con la extensión `pgvector` o en MariaDB. Por ejemplo, una búsqueda de "best wineries in Napa Valley" puede mostrar un artículo titulado "Top Vineyards to Visit", aunque las palabras no coincidan. La búsqueda vectorial requiere PostgreSQL con la extensión `pgvector` o MariaDB 11.7 o posterior, así como el [Laravel AI SDK](/docs/{{version}}/ai-sdk).

<a name="introduction-reranking"></a>
#### Reordenamiento

El [AI SDK](/docs/{{version}}/ai-sdk) de Laravel ofrece capacidades de reordenamiento que usan modelos de IA para reordenar cualquier conjunto de resultados según su relevancia semántica respecto a una consulta. El reordenamiento es especialmente potente como segunda etapa después de un paso inicial rápido de recuperación, como la búsqueda de texto completo, ya que te da tanto velocidad como precisión semántica.

<a name="introduction-scout-search-engines"></a>
#### Búsqueda con Laravel Scout

Para las aplicaciones que desean un rasgo `Searchable` que mantenga automáticamente los índices de búsqueda sincronizados con los modelos de Eloquent, [Laravel Scout](/docs/{{version}}/scout) ofrece tanto un motor de base de datos integrado como controladores para servicios de terceros como Algolia, Meilisearch, Typesense y Turbopuffer.

<a name="full-text-search"></a>
## Búsqueda de texto completo

Aunque las consultas `LIKE` funcionan bien para la coincidencia simple de subcadenas, no entienden el lenguaje. Una búsqueda `LIKE` de "running" no encontrará un registro que contenga "run", y los resultados no se ordenan por relevancia, sino que simplemente se devuelven en el orden en que la base de datos los encuentra. La búsqueda de texto completo resuelve ambos problemas utilizando índices especializados que entienden los límites de las palabras, el stemming y la puntuación de relevancia, lo que permite que la base de datos devuelva primero los resultados más relevantes.

La búsqueda rápida de texto completo está integrada en MariaDB, MySQL y PostgreSQL; no se requiere ningún servicio externo de búsqueda. Solo necesitas agregar un índice de texto completo a las columnas que quieres buscar y luego usar el método del constructor de consultas `whereFullText` para buscar en ellas.

> [!WARNING]
> La búsqueda de texto completo actualmente es compatible con MariaDB, MySQL y PostgreSQL.

<a name="adding-full-text-indexes"></a>
### Agregar índices de texto completo

Para usar la búsqueda de texto completo, primero agrega un índice de texto completo a las columnas que quieres buscar. Puedes agregar el índice a una sola columna o pasar un arreglo de columnas para crear un índice compuesto que busque en varios campos a la vez:

```php
Schema::create('articles', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('body');
    $table->timestamps();

    $table->fullText(['title', 'body']);
});
```

En PostgreSQL, puedes especificar una configuración de idioma para el índice, la cual controla cómo se aplica el stemming a las palabras:

```php
$table->fullText('body')->language('english');
```

Para obtener más información sobre la creación de índices, consulta la [documentación de migraciones](/docs/{{version}}/migrations#available-index-types).

<a name="running-full-text-queries"></a>
### Ejecutar consultas de texto completo

Una vez que el índice está en su lugar, usa el método del constructor de consultas `whereFullText` para buscar en él. Laravel generará el SQL apropiado para el controlador de tu base de datos; por ejemplo, `MATCH(...) AGAINST(...)` en MariaDB y MySQL, y `to_tsvector(...) @@ plainto_tsquery(...)` en PostgreSQL:

```php
$articles = Article::whereFullText('body', 'web developer')->get();
```

Cuando usas MariaDB y MySQL, los resultados se ordenan automáticamente por puntuación de relevancia. En PostgreSQL, `whereFullText` filtra los registros coincidentes pero no los ordena por relevancia; si necesitas un orden automático por relevancia en PostgreSQL, considera usar el [motor de base de datos de Scout](#database-engine), que se encarga de ello por ti.

Si creaste un índice compuesto de texto completo en varias columnas, puedes buscar en todas ellas pasando el mismo arreglo de columnas a `whereFullText`:

```php
$articles = Article::whereFullText(
    ['title', 'body'], 'web developer'
)->get();
```

El método `orWhereFullText` se puede usar para agregar una cláusula de búsqueda de texto completo como condición "or". Para obtener todos los detalles, consulta la [documentación del constructor de consultas](/docs/{{version}}/queries#full-text-where-clauses).

<a name="semantic-vector-search"></a>
## Búsqueda semántica / vectorial

La búsqueda de texto completo se basa en la coincidencia de palabras clave: las palabras de la consulta deben aparecer (en alguna forma) en los datos. La búsqueda semántica adopta un enfoque fundamentalmente diferente: usa embeddings vectoriales generados por IA para representar el *significado* del texto como arreglos de números y luego encuentra los resultados cuyo significado es más similar a la consulta. Por ejemplo, una búsqueda de "best wineries in Napa Valley" puede mostrar un artículo titulado "Top Vineyards to Visit", aunque las palabras no coincidan en absoluto.

El flujo de trabajo básico para la búsqueda vectorial es: generar un embedding (un arreglo numérico) para cada contenido y almacenarlo junto a tus datos; luego, en el momento de la búsqueda, generar un embedding para la consulta del usuario y encontrar los embeddings almacenados que estén más cerca de él en el espacio vectorial.

> [!NOTE]
> La búsqueda vectorial requiere el [Laravel AI SDK](/docs/{{version}}/ai-sdk) y es compatible con PostgreSQL (requiere la extensión `pgvector`), MariaDB 11.7 o posterior y MongoDB (requiere el [paquete Laravel MongoDB](https://laravel.com/docs/13.x/mongodb)). Todas las bases de datos de Postgres en [Laravel Cloud](https://laravel.com/cloud) ya tienen `pgvector` instalado.

<a name="generating-embeddings"></a>
### Generar embeddings

Un embedding es un arreglo numérico de alta dimensión (normalmente cientos o miles de números) que representa el significado semántico de un texto. Puedes generar embeddings para una cadena mediante el método `toEmbeddings` disponible en la clase `Stringable` de Laravel:

```php
use Illuminate\Support\Str;

$embedding = Str::of('Napa Valley has great wine.')->toEmbeddings();
```

Para generar embeddings para varias entradas a la vez, lo cual es más eficiente que generarlos uno por uno ya que solo requiere una única llamada a la API al proveedor de embeddings, usa la clase `Embeddings`:

```php
use Laravel\Ai\Embeddings;

$response = Embeddings::for([
    'Napa Valley has great wine.',
    'Laravel is a PHP framework.',
])->generate();

$response->embeddings; // [[0.123, 0.456, ...], [0.789, 0.012, ...]]
```

Para obtener más detalles sobre la configuración de proveedores de embeddings, la personalización de dimensiones y el almacenamiento en caché, consulta la [documentación del AI SDK](/docs/{{version}}/ai-sdk#embeddings).

<a name="storing-and-indexing-vectors"></a>
### Almacenar e indexar vectores

Para almacenar embeddings vectoriales, define una columna `vector` en tu migración, indicando el número de dimensiones que coincide con la salida de tu proveedor de embeddings (por ejemplo, 1536 para el modelo `text-embedding-3-small` de OpenAI). También debes llamar a `index` en la columna para crear un índice HNSW (Hierarchical Navigable Small World), que acelera enormemente las búsquedas por similitud en conjuntos de datos grandes:

```php
Schema::ensureVectorExtensionExists();

Schema::create('documents', function (Blueprint $table) {
    $table->id();
    $table->string('title');
    $table->text('content');
    $table->vector('embedding', dimensions: 1536)->index();
    $table->timestamps();
});
```

El método `Schema::ensureVectorExtensionExists` garantiza que la extensión `pgvector` esté habilitada en tu base de datos PostgreSQL antes de crear la tabla.

En tu modelo de Eloquent, usa el cast `AsVector` para que Laravel gestione automáticamente la conversión entre los arreglos de PHP y el formato vectorial de la base de datos:

```php
use Illuminate\Database\Eloquent\Casts\AsVector;

protected function casts(): array
{
    return [
        'embedding' => AsVector::class,
    ];
}
```

Para obtener más detalles sobre las columnas y los índices vectoriales, consulta la [documentación de migraciones](/docs/{{version}}/migrations#available-column-types).

<a name="querying-by-similarity"></a>
### Consultar por similitud

Una vez que hayas almacenado los embeddings de tu contenido, puedes buscar registros similares mediante el método `whereVectorSimilarTo`. Este método compara el embedding proporcionado con los vectores almacenados utilizando la similitud del coseno, filtra los resultados por debajo del umbral `minSimilarity` y ordena automáticamente los resultados por relevancia, con los registros más similares primero. El umbral debe ser un valor entre `0.0` y `1.0`, donde `1.0` significa que los vectores son idénticos:

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', $queryEmbedding, minSimilarity: 0.4)
    ->limit(10)
    ->get();
```

Como comodidad, cuando se proporciona una cadena simple en lugar de un arreglo de embedding, Laravel generará automáticamente el embedding por ti utilizando tu proveedor de embeddings configurado. Esto significa que puedes pasar directamente la consulta de búsqueda del usuario sin convertirla manualmente primero a un embedding:

```php
$documents = Document::query()
    ->whereVectorSimilarTo('embedding', 'best wineries in Napa Valley')
    ->limit(10)
    ->get();
```

Para un control de menor nivel sobre las consultas vectoriales, también están disponibles los métodos `whereVectorDistanceLessThan`, `selectVectorDistance` y `orderByVectorDistance`. Estos métodos te permiten trabajar directamente con valores de distancia en lugar de puntuaciones de similitud, seleccionar la distancia calculada como una columna en tus resultados o controlar manualmente el orden. Para obtener todos los detalles, consulta la [documentación del constructor de consultas](/docs/{{version}}/queries#vector-similarity-clauses) y la [documentación del AI SDK](/docs/{{version}}/ai-sdk#querying-embeddings).

<a name="reranking-results"></a>
## Reordenar resultados

El reordenamiento es una técnica en la que un modelo de IA reordena un conjunto de resultados según lo semánticamente relevante que es cada resultado para una consulta determinada. A diferencia de la búsqueda vectorial, que requiere que precalcules y almacenes embeddings, el reordenamiento funciona con cualquier colección de texto: toma el contenido sin procesar y la consulta como entrada y devuelve los elementos ordenados por relevancia.

El reordenamiento es especialmente potente como segunda etapa después de un paso inicial rápido de recuperación. Por ejemplo, podrías usar la búsqueda de texto completo para reducir rápidamente miles de registros a los 50 candidatos principales y luego usar el reordenamiento para colocar los resultados más relevantes en la parte superior. Este patrón de "recuperar y luego reordenar" te da tanto velocidad como precisión semántica.

Puedes reordenar un arreglo de cadenas mediante la clase `Reranking`:

```php
use Laravel\Ai\Reranking;

$response = Reranking::of([
    'Django is a Python web framework.',
    'Laravel is a PHP web application framework.',
    'React is a JavaScript library for building user interfaces.',
])->rerank('PHP frameworks');

$response->first()->document; // "Laravel is a PHP web application framework."
```

Las colecciones de Laravel también tienen una macro `rerank` que acepta un nombre de campo (o un cierre) y una consulta, lo que facilita reordenar resultados de Eloquent:

```php
$articles = Article::all()
    ->rerank('body', 'Laravel tutorials');
```

Para obtener todos los detalles sobre la configuración de proveedores de reordenamiento y las opciones disponibles, consulta la [documentación del AI SDK](/docs/{{version}}/ai-sdk#reranking).

<a name="laravel-scout"></a>
## Laravel Scout

Las técnicas de búsqueda descritas anteriormente son métodos del constructor de consultas que llamas directamente en tu código. [Laravel Scout](/docs/{{version}}/scout) adopta un enfoque diferente: proporciona un rasgo `Searchable` que agregas a tus modelos de Eloquent, y Scout mantiene automáticamente tus índices de búsqueda sincronizados a medida que se crean, actualizan y eliminan registros. Esto es especialmente conveniente cuando quieres que tus modelos siempre se puedan buscar sin gestionar manualmente las actualizaciones de los índices.

<a name="database-engine"></a>
### Motor de base de datos

El motor de base de datos integrado de Scout realiza búsquedas de texto completo y `LIKE` en tu base de datos existente, sin necesidad de un servicio externo ni infraestructura adicional. Simplemente agrega el rasgo `Searchable` a tu modelo y define un método `toSearchableArray` que devuelva las columnas que quieres que se puedan buscar.

Puedes usar atributos de PHP para controlar la estrategia de búsqueda de cada columna. `SearchUsingFullText` usará el índice de texto completo de tu base de datos, `SearchUsingPrefix` solo coincidirá desde el principio de la cadena (`example%`), y cualquier columna sin atributo usa una estrategia `LIKE` predeterminada con comodines a ambos lados (`%example%`):

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;
use Laravel\Scout\Searchable;

class Article extends Model
{
    use Searchable;

    #[SearchUsingPrefix(['id'])]
    #[SearchUsingFullText(['title', 'body'])]
    public function toSearchableArray(): array
    {
        return [
            'id' => $this->id,
            'title' => $this->title,
            'body' => $this->body,
        ];
    }
}
```

> [!WARNING]
> Antes de especificar que una columna debe usar restricciones de consulta de texto completo, asegúrate de que a la columna se le haya asignado un [índice de texto completo](/docs/{{version}}/migrations#available-index-types).

Una vez agregado el rasgo, puedes buscar en tu modelo mediante el método `search` de Scout. El motor de base de datos de Scout ordenará automáticamente los resultados por relevancia, incluso en PostgreSQL:

```php
$articles = Article::search('Laravel')->get();
```

El motor de base de datos es una excelente opción cuando tus necesidades de búsqueda son moderadas y quieres la comodidad de la sincronización automática de índices de Scout sin implementar un servicio externo. Maneja bien los casos de uso de búsqueda más comunes, incluidos el filtrado, la paginación y la gestión de registros eliminados suavemente. Para obtener todos los detalles, consulta la [documentación de Scout](/docs/{{version}}/scout#database-engine).

En PostgreSQL, Scout también es compatible con la [búsqueda de texto completo ponderada y la tolerancia a errores tipográficos](/docs/{{version}}/scout#postgresql-full-text-search) mediante columnas `tsvector` almacenadas y la extensión `pg_trgm`.

<a name="third-party-engines"></a>
### Motores de terceros

Scout también es compatible con motores de búsqueda de terceros como [Algolia](https://www.algolia.com/), [Meilisearch](https://www.meilisearch.com) y [Typesense](https://typesense.org). Estos servicios de búsqueda dedicados ofrecen funciones avanzadas como tolerancia a errores tipográficos, filtrado facetado, búsqueda geográfica y reglas de clasificación personalizadas: funciones que cobran importancia a muy gran escala o cuando necesitas una experiencia de búsqueda mientras escribes muy pulida.

Dado que Scout proporciona una API unificada en todos sus controladores, cambiar más adelante del motor de base de datos a un motor de terceros requiere cambios mínimos en el código. Puedes empezar con el motor de base de datos y migrar a un servicio de terceros solo si las necesidades de tu aplicación superan lo que la base de datos puede ofrecer.

Para obtener todos los detalles sobre la configuración de motores de terceros, consulta la [documentación de Scout](/docs/{{version}}/scout).

> [!NOTE]
> Muchas aplicaciones nunca necesitan un motor de búsqueda externo. Las técnicas integradas descritas en esta página cubren la gran mayoría de los casos de uso.

<a name="combining-techniques"></a>
## Combinar técnicas

Las técnicas de búsqueda descritas en esta página no son mutuamente excluyentes: combinarlas a menudo produce los mejores resultados. Aquí hay dos patrones comunes que demuestran cómo funcionan juntas estas herramientas.

**Recuperación de texto completo + reordenamiento**

Usa la búsqueda de texto completo para reducir rápidamente un conjunto de datos grande a un conjunto de candidatos y luego aplica el reordenamiento para ordenar esos candidatos por relevancia semántica. Esto te da la velocidad de la búsqueda de texto completo nativa de la base de datos con la precisión de la puntuación de relevancia impulsada por IA:

```php
$articles = Article::query()
    ->whereFullText('body', $request->input('query'))
    ->limit(50)
    ->get()
    ->rerank('body', $request->input('query'), limit: 10);
```

**Búsqueda vectorial + filtros tradicionales**

Combina la similitud vectorial con cláusulas `where` estándar para limitar la búsqueda semántica a un subconjunto de registros. Esto es útil cuando quieres una búsqueda basada en el significado pero necesitas restringir los resultados por propiedad, categoría o cualquier otro atributo:

```php
$documents = Document::query()
    ->where('team_id', $user->team_id)
    ->whereVectorSimilarTo('embedding', $request->input('query'))
    ->limit(10)
    ->get();
```
