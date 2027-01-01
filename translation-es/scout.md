# Laravel Scout

- [Introducción](#introduction)
- [Instalación](#installation)
    - [En cola](#queueing)
- [Requisitos previos del controlador](#driver-prerequisites)
    - [Algolia](#algolia)
    - [Meilisearch](#meilisearch)
    - [Typesense](#typesense)
    - [Turbopuffer](#turbopuffer)
- [Configuración](#configuration)
    - [Configuración de datos buscables](#configuring-searchable-data)
- [Motores de base de datos / colección](#database-and-collection-engines)
    - [Motor de base de datos](#database-engine)
    - [Motor de colección](#collection-engine)
- [Configuración de motores de terceros](#third-party-engine-configuration)
    - [Configuración de índices de modelos](#configuring-model-indexes)
    - [Algolia](#algolia-configuration)
    - [Meilisearch](#meilisearch-configuration)
    - [Typesense](#typesense-configuration)
    - [Turbopuffer](#turbopuffer-configuration)
- [Indexación con motores de terceros](#indexing)
    - [Importación por lotes](#batch-import)
    - [Agregar registros](#adding-records)
    - [Actualizar registros](#updating-records)
    - [Eliminar registros](#removing-records)
    - [Pausar la indexación](#pausing-indexing)
    - [Instancias de modelos buscables condicionalmente](#conditionally-searchable-model-instances)
- [Búsqueda](#searching)
    - [Cláusulas where](#where-clauses)
    - [Búsqueda semántica](#semantic-search)
    - [Paginación](#pagination)
    - [Eliminación suave](#soft-deleting)
    - [Personalización de búsquedas con motores](#customizing-engine-searches)
- [Motores personalizados](#custom-engines)

<a name="introduction"></a>
## Introducción

[Laravel Scout](https://github.com/laravel/scout) ofrece una solución sencilla, basada en controladores, para agregar búsqueda de texto completo a sus [modelos de Eloquent](/docs/{{version}}/eloquent). Con observadores de modelos, Scout mantendrá automáticamente sus índices de búsqueda sincronizados con sus registros de Eloquent.

Scout incluye un motor `database` integrado que usa índices de texto completo de MySQL / PostgreSQL y cláusulas `LIKE` para buscar en su base de datos existente, sin necesidad de un servicio externo. Para la mayoría de las aplicaciones, esto es todo lo que necesita. Para obtener una visión general de todas las opciones de búsqueda disponibles en Laravel, consulte la [documentación de búsqueda](/docs/{{version}}/search).

Scout también incluye controladores para [Algolia](https://www.algolia.com/), [Meilisearch](https://www.meilisearch.com), [Typesense](https://typesense.org) y [Turbopuffer](https://turbopuffer.com) cuando necesita funciones como tolerancia a errores tipográficos, filtrado facetado, búsqueda vectorial o búsqueda geográfica a gran escala. También hay disponible un controlador "collection" para el desarrollo local, y además puede escribir [motores personalizados](#custom-engines).

<a name="installation"></a>
## Instalación

Primero, instale Scout mediante el gestor de paquetes Composer:

```shell
composer require laravel/scout
```

Después de instalar Scout, debe publicar el archivo de configuración de Scout usando el comando Artisan `vendor:publish`. Este comando publicará el archivo de configuración `scout.php` en el directorio `config` de su aplicación:

```shell
php artisan vendor:publish --provider="Laravel\Scout\ScoutServiceProvider"
```

Por último, agregue el rasgo `Laravel\Scout\Searchable` al modelo que desea hacer buscable. Este rasgo registrará un observador de modelos que mantendrá automáticamente el modelo sincronizado con su controlador de búsqueda:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;
}
```

<a name="queueing"></a>
### En cola

Cuando use un motor que no sea el `database` ni el `collection`, debe considerar seriamente configurar un [controlador de cola](/docs/{{version}}/queues) antes de usar la biblioteca. Ejecutar un trabajador de la cola permitirá que Scout encole todas las operaciones que sincronizan la información de su modelo con sus índices de búsqueda, lo que proporcionará tiempos de respuesta mucho mejores para la interfaz web de su aplicación.

Una vez que haya configurado un controlador de cola, establezca el valor de la opción `queue` en su archivo de configuración `config/scout.php` en `true`:

```php
'queue' => true,
```

Incluso cuando la opción `queue` está establecida en `false`, es importante recordar que algunos controladores de Scout, como Algolia y Meilisearch, siempre indexan los registros de forma asíncrona. En otras palabras, aunque la operación de indexación ya haya finalizado dentro de su aplicación Laravel, es posible que el motor de búsqueda en sí no refleje inmediatamente los registros nuevos y actualizados.

Para especificar la conexión y la cola que utilizan los trabajos de Scout, puede definir la opción de configuración `queue` como un arreglo:

```php
'queue' => [
    'connection' => 'redis',
    'queue' => 'scout'
],
```

Por supuesto, si personaliza la conexión y la cola que utilizan los trabajos de Scout, debe ejecutar un trabajador de la cola para procesar los trabajos en esa conexión y cola:

```shell
php artisan queue:work redis --queue=scout
```

<a name="unique-jobs"></a>
#### Trabajos únicos

En las aplicaciones con muchas escrituras, es posible que desee evitar que Scout encole trabajos duplicados para los mismos registros de modelos. Puede optar por trabajos de indexación únicos registrando las clases de trabajo `MakeSearchableUniquely` y `RemoveFromSearchUniquely`, normalmente dentro del método `boot` de un proveedor de servicios:

```php
use Laravel\Scout\Jobs\MakeSearchableUniquely;
use Laravel\Scout\Jobs\RemoveFromSearchUniquely;
use Laravel\Scout\Scout;

Scout::makeSearchableUsing(MakeSearchableUniquely::class);
Scout::removeFromSearchUsing(RemoveFromSearchUniquely::class);
```

Estos trabajos usan los [bloqueos de trabajos únicos](/docs/{{version}}/queues#unique-jobs) de Laravel para evitar enviar operaciones de indexación en cola duplicadas para los mismos registros de modelos buscables mientras ya hay un trabajo coincidente en cola.

<a name="job-attempts-and-backoff"></a>
#### Intentos y tiempo de espera de los trabajos

Algunos motores de búsqueda pueden no estar disponibles ocasionalmente o tardar en responder, lo que provoca que los trabajos de indexación de Scout fallen. Para dar tiempo a que su motor de búsqueda se recupere, puede configurar los [intentos máximos](/docs/{{version}}/queues#max-attempts), el [tiempo de espera](/docs/{{version}}/queues#dealing-with-failed-jobs) y el [número máximo de excepciones](/docs/{{version}}/queues#max-exceptions) de los trabajos `MakeSearchable` y `RemoveFromSearch` agregando una opción `jobs` a su archivo de configuración `config/scout.php`:

```php
'jobs' => [
    'tries' => 3,
    'backoff' => [1, 5, 10],
    'max_exceptions' => 2,
],
```

Si ha registrado clases de trabajo personalizadas usando los métodos `Scout::makeSearchableUsing` o `Scout::removeFromSearchUsing`, cualquier valor de `tries`, `backoff` o `maxExceptions` definido por esas clases tendrá prioridad sobre estas opciones.

<a name="driver-prerequisites"></a>
## Requisitos previos del controlador

<a name="algolia"></a>
### Algolia

Cuando use el controlador Algolia, debe configurar sus credenciales `id` y `secret` de Algolia en su archivo de configuración `config/scout.php`. Una vez configuradas sus credenciales, también deberá instalar el SDK PHP de Algolia mediante el gestor de paquetes Composer:

```shell
composer require algolia/algoliasearch-client-php
```

<a name="meilisearch"></a>
### Meilisearch

[Meilisearch](https://www.meilisearch.com) es un motor de búsqueda rápido y de código abierto que admite búsqueda de texto completo, semántica e híbrida. Si no está seguro de cómo instalar Meilisearch en su máquina local, puede usar [Laravel Sail](/docs/{{version}}/sail#meilisearch), el entorno de desarrollo con Docker oficialmente compatible de Laravel. Para producción, puede [alojar Meilisearch](https://www.meilisearch.com/docs/learn/self_hosted/getting_started_with_self_hosted_meilisearch) por cuenta propia o usar [Meilisearch Cloud](https://www.meilisearch.com/cloud).

Cuando use el controlador Meilisearch, deberá instalar el SDK PHP de Meilisearch mediante el gestor de paquetes Composer:

```shell
composer require meilisearch/meilisearch-php http-interop/http-factory-guzzle
```

Luego, establezca la variable de entorno `SCOUT_DRIVER`, así como sus credenciales `host` y `key` de Meilisearch, dentro del archivo `.env` de su aplicación:

```ini
SCOUT_DRIVER=meilisearch
MEILISEARCH_HOST=http://127.0.0.1:7700
MEILISEARCH_KEY=masterKey
```

Para obtener más información sobre Meilisearch, consulte la [documentación de Meilisearch](https://www.meilisearch.com/docs/getting_started/overview).

<a name="typesense"></a>
### Typesense

[Typesense](https://typesense.org) es un motor de búsqueda de código abierto extremadamente rápido y admite búsqueda por palabras clave, búsqueda semántica, búsqueda geográfica y búsqueda vectorial.

Puede [alojar Typesense](https://typesense.org/docs/guide/install-typesense.html#option-2-local-machine-self-hosting) por cuenta propia o usar [Typesense Cloud](https://cloud.typesense.org).

Para empezar a usar Typesense con Scout, instale el SDK PHP de Typesense mediante el gestor de paquetes Composer:

```shell
composer require typesense/typesense-php
```

Luego, establezca la variable de entorno `SCOUT_DRIVER`, así como sus credenciales de host y clave API de Typesense, dentro del archivo .env de su aplicación:

```ini
SCOUT_DRIVER=typesense
TYPESENSE_API_KEY=masterKey
TYPESENSE_HOST=localhost
```

Si está usando [Laravel Sail](/docs/{{version}}/sail), es posible que necesite ajustar la variable de entorno `TYPESENSE_HOST` para que coincida con el nombre del contenedor de Docker. También puede especificar opcionalmente el puerto, la ruta y el protocolo de su instalación:

```ini
TYPESENSE_PORT=8108
TYPESENSE_PATH=
TYPESENSE_PROTOCOL=http
```

Puede encontrar ajustes adicionales y definiciones de esquemas para sus colecciones de Typesense dentro del archivo de configuración `config/scout.php` de su aplicación. Para obtener más información sobre todas las opciones de esquema disponibles, consulte la [documentación de Typesense](https://typesense.org/docs/guide/#quick-start).

<a name="turbopuffer"></a>
### Turbopuffer

[Turbopuffer](https://turbopuffer.com) es un motor de búsqueda que admite búsqueda de texto completo, semántica e híbrida. Para usar el controlador Turbopuffer, establezca la variable de entorno `SCOUT_DRIVER` y proporcione su clave API de Turbopuffer:

```ini
SCOUT_DRIVER=turbopuffer
TURBOPUFFER_API_KEY=tpuf_...
TURBOPUFFER_REGION=gcp-us-central1
```

La variable de entorno `TURBOPUFFER_REGION` es opcional y usa `gcp-us-central1` de forma predeterminada.

<a name="configuration"></a>
## Configuración

<a name="configuring-searchable-data"></a>
### Configuración de datos buscables

De forma predeterminada, la representación `toArray` completa de un modelo determinado se almacenará en su índice de búsqueda. Si desea personalizar los datos que se sincronizan con el índice de búsqueda, puede sobrescribir el método `toSearchableArray` en el modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;

    /**
     * Obtener el arreglo de datos indexables para el modelo
     *
     * @return array<string, mixed>
     */
    public function toSearchableArray(): array
    {
        $array = $this->toArray();

        // Personalizar el arreglo de datos

        return $array;
    }
}
```

Alternativamente, puede listar los campos buscables del modelo usando el atributo `SearchUsing`. Scout construirá el arreglo buscable del modelo a partir de estos campos, por lo que no necesita definir un método `toSearchableArray`. Puede incluir los atributos de modelos relacionados usando la notación de puntos, y valores dentro de columnas JSON usando el operador `->`:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchUsing;
use Laravel\Scout\Searchable;

#[SearchUsing(['title', 'body', 'meta->subtitle', 'author.name', 'tags.name'])]
class Post extends Model
{
    use Searchable;
}
```

El arreglo buscable de este modelo contendrá el `title` y el `body` de la publicación, el `subtitle` dentro de su columna JSON `meta`, el nombre de su autor y una lista de los nombres de sus etiquetas. Scout cargará de forma anticipada las relaciones `author` y `tags` antes de que los modelos se indexen. Cuando se usa el [motor de base de datos](#database-engine), los campos relacionados se buscan usando una consulta "where exists" contra la tabla del modelo relacionado.

El atributo `SearchUsing` se hereda, por lo que los modelos que extienden `Post` se buscarán usando los mismos campos.

Los campos relacionados y JSON se indexan como objetos anidados, por lo que el arreglo buscable anterior contiene un objeto `author` con una clave `name`. Si desea indexar un campo bajo un nombre plano en su lugar, asígnele un alias usando una clave de cadena:

```php
#[SearchUsing(['title', 'body', 'subtitle' => 'meta->subtitle', 'author' => 'author.name', 'tags' => 'tags.name'])]
class Post extends Model
{
    use Searchable;
}
```

Un campo con alias se indexa bajo su alias, por lo que el arreglo buscable de este modelo contiene las claves `subtitle`, `author` y `tags`. Puede usar el alias en [cláusulas where](#where-clauses) en todos los motores, y en cualquier lugar donde se acepte la ruta del campo, como el atributo `SearchUsingPrefix`. Cuando se usan los motores de base de datos o de colección, Scout traduce una cláusula where sobre un alias en una consulta contra el modelo relacionado o la columna JSON:

```php
$posts = Post::search('Laravel')->where('author', 'Taylor Otwell')->get();
```

> [!NOTE]
> Los motores de terceros solo pueden filtrar por los campos del arreglo buscable de un modelo, por lo que cualquier campo por el que filtre debe estar incluido en el atributo `SearchUsing`.

<a name="configuring-search-engines-per-model"></a>
#### Configuración de motores por modelo

Al buscar, Scout normalmente usará el motor de búsqueda predeterminado especificado en el archivo de configuración `scout` de su aplicación. Sin embargo, el motor de búsqueda de un modelo específico se puede cambiar sobrescribiendo el método `searchableUsing` en el modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Engines\Engine;
use Laravel\Scout\Scout;
use Laravel\Scout\Searchable;

class User extends Model
{
    use Searchable;

    /**
     * Obtener el motor utilizado para indexar el modelo
     */
    public function searchableUsing(): Engine
    {
        return Scout::engine('meilisearch');
    }
}
```

<a name="database-and-collection-engines"></a>
## Motores de base de datos / colección

<a name="database-engine"></a>
### Motor de base de datos

> [!WARNING]
> El motor de base de datos actualmente admite MySQL y PostgreSQL, que proporcionan compatibilidad con la indexación rápida de columnas de texto completo.

El motor `database` usa índices de texto completo de MySQL / PostgreSQL y cláusulas `LIKE` para buscar directamente en su base de datos existente. Para muchas aplicaciones, esta es la forma más sencilla y práctica de agregar búsqueda, sin necesidad de un servicio externo ni infraestructura adicional.

Para usar el motor de base de datos, establezca la variable de entorno `SCOUT_DRIVER` en `database`:

```ini
SCOUT_DRIVER=database
```

Una vez configurado, puede [definir sus datos buscables](#configuring-searchable-data) y comenzar a [ejecutar consultas de búsqueda](#searching) sobre sus modelos. A diferencia de los motores de terceros, el motor de base de datos no requiere un paso de indexación separado: busca directamente en las tablas de su base de datos.

<a name="database-semantic-and-hybrid-search"></a>
#### Búsqueda semántica e híbrida

El motor de base de datos admite búsqueda semántica e híbrida cuando se usa PostgreSQL con la extensión `pgvector`. Para empezar, agregue una columna vectorial anulable y un índice de texto completo a la tabla de su modelo. La columna vectorial debe ser anulable porque Scout almacena el embedding después de que el modelo se ha persistido:

```php
Schema::ensureVectorExtensionExists();

Schema::table('articles', function (Blueprint $table) {
    // ...

    $table->vector('embedding', dimensions: 1536)->nullable();
    $table->vectorIndex('embedding');
    $table->fullText(['title', 'body']);
});
```

A continuación, defina un método `toSearchableEmbedding` en el modelo. Este método puede devolver el texto de origen del que Scout debe generar el embedding o un arreglo de embeddings precalculado. Scout almacena los embeddings en la columna `embedding` de forma predeterminada; para usar otra columna, defina un método `searchableEmbeddingColumn` en el modelo.

#### Personalización de estrategias de búsqueda en base de datos

De forma predeterminada, el motor de base de datos ejecutará una consulta `LIKE` contra cada atributo del modelo que haya [configurado como buscable](#configuring-searchable-data). Sin embargo, puede asignar estrategias de búsqueda más eficientes a columnas específicas. El atributo `SearchUsingFullText` usará el índice de texto completo de su base de datos para esa columna, mientras que `SearchUsingPrefix` solo coincidirá con el comienzo de las cadenas (`example%`) en lugar de buscar dentro de toda la cadena (`%example%`).

Para definir este comportamiento, asigne atributos PHP al método `toSearchableArray` de su modelo. Cualquier columna sin un atributo seguirá usando la estrategia `LIKE` predeterminada:

```php
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;

/**
 * Get the indexable data array for the model.
 *
 * @return array<string, mixed>
 */
#[SearchUsingPrefix(['id', 'email'])]
#[SearchUsingFullText(['bio'])]
public function toSearchableArray(): array
{
    return [
        'id' => $this->id,
        'name' => $this->name,
        'email' => $this->email,
        'bio' => $this->bio,
    ];
}
```

Estos atributos también pueden asignarse a la clase del modelo, junto con el atributo [SearchUsing](#configuring-searchable-data). Si se asigna el mismo atributo al método `toSearchableArray`, el atributo del método tiene prioridad:

```php
use Laravel\Scout\Attributes\SearchUsing;
use Laravel\Scout\Attributes\SearchUsingFullText;
use Laravel\Scout\Attributes\SearchUsingPrefix;

#[SearchUsing(['id', 'name', 'email', 'bio', 'company.name'])]
#[SearchUsingPrefix(['id', 'email', 'company.name'])]
#[SearchUsingFullText(['bio'])]
class User extends Model
{
    use Searchable;
}
```

Al buscar un campo relacionado, como `company.name`, Scout usa las estrategias de búsqueda del modelo relacionado. Por ejemplo, si el modelo `Company` asigna el atributo `SearchUsingFullText` a su columna `name`, el campo `company.name` se buscará usando el índice de texto completo. También puede asignar el atributo `SearchUsingPrefix` directamente a un campo relacionado.

> [!WARNING]
> Antes de especificar que una columna debe usar restricciones de consulta de texto completo, asegúrese de que a la columna se le haya asignado un [índice de texto completo](/docs/{{version}}/migrations#available-index-types).

<a name="postgresql-full-text-search"></a>
#### Búsqueda de texto completo en PostgreSQL

Cuando se usa PostgreSQL, Scout puede buscar en columnas `tsvector` almacenadas para realizar una búsqueda de texto completo indexada y ponderada. Para empezar, use el método `searchable` en una migración para agregar una columna generada `search_vector` y su índice GIN:

```php
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

Schema::table('posts', function (Blueprint $table) {
    $table->searchable(['title' => 'A', 'body' => 'D']);
});
```

Los pesos de las columnas van de `A` (el más alto) a `D` (el más bajo). También puede pasar una lista de nombres de columnas sin pesos, como `['title', 'body']`, para asignar a cada columna el peso predeterminado `D`. PostgreSQL actualiza automáticamente la columna generada cuando cambian las columnas de origen.

A continuación, aplique el atributo `SearchUsingFullText` al método `toSearchableArray` de su modelo, estableciendo la opción `vector` en `true`:

```php
use Laravel\Scout\Attributes\SearchUsingFullText;

/**
 * Obtener el arreglo de datos indexables para el modelo
 *
 * @return array<string, mixed>
 */
#[SearchUsingFullText(['search_vector'], ['vector' => true])]
public function toSearchableArray(): array
{
    return ['search_vector' => null];
}
```

Solo se necesita el nombre de la columna; Scout busca directamente el valor almacenado. Devuelva solo la columna vectorial para evitar agregar cláusulas `LIKE` para otros atributos, que pueden impedir que PostgreSQL use el índice GIN.

El método `searchable` también acepta una configuración de búsqueda de texto, columnas para índices de trigramas y un nombre de columna vectorial personalizado:

```php
$table->searchable(
    columns: ['title' => 'A', 'body' => 'D'],
    language: 'english',
    trigram: ['title'],
    tsvector: 'search_vector',
);
```

Para eliminar la columna generada y sus índices al revertir una migración, use el método `dropSearchable`, pasando las mismas columnas de trigramas y el nombre de la columna vectorial:

```php
Schema::table('posts', function (Blueprint $table) {
    $table->dropSearchable(trigram: ['title'], tsvector: 'search_vector');
});
```

#### Opciones de búsqueda en PostgreSQL

Puede personalizar la búsqueda de texto completo en PostgreSQL usando el segundo argumento del atributo `SearchUsingFullText`:

| Opción | Descripción | Valor predeterminado |
| --- | --- | --- |
| `vector` | Si las columnas de texto completo son columnas `tsvector` almacenadas. | `false` |
| `language` | La configuración de búsqueda de texto, como `english` o `public.english_unaccent`. | `english` |
| `mode` | La sintaxis de consulta: `plain`, `phrase`, `websearch` o `raw`. | `plain` |
| `rank` | La función de clasificación: `ts_rank` o `ts_rank_cd`. | `ts_rank` |
| `trigram` | Un nombre de columna o un arreglo de columnas para la coincidencia tolerante a errores tipográficos. | Ninguno |
| `trigram_mode` | Si la coincidencia por trigramas se usa como `fallback` o se combina con las coincidencias de texto completo usando `blend`. | `fallback` |

El modo `plain` busca todos los términos de la consulta, mientras que `phrase` coincide con los términos en orden. El modo `websearch` admite la sintaxis de búsqueda web, como frases entrecomilladas y términos excluidos, y `raw` acepta la sintaxis `tsquery` de PostgreSQL. Al buscar en una columna vectorial almacenada, el `language` debe coincidir con la configuración de búsqueda de texto usada para generar la columna.

Para habilitar la tolerancia a errores tipográficos, especifique columnas de trigramas tanto en la migración como en las opciones del atributo:

```php
#[SearchUsingFullText(['search_vector'], ['vector' => true, 'trigram' => ['title']])]
public function toSearchableArray(): array
{
    return ['search_vector' => null];
}
```

De forma predeterminada, Scout reintenta las búsquedas usando coincidencia por trigramas solo cuando la búsqueda inicial no devuelve resultados. Establezca `trigram_mode` en `blend` para incluir las coincidencias por trigramas junto con las coincidencias de texto completo e incorporar la similitud por trigramas a la clasificación por relevancia.

> [!WARNING]
> La coincidencia por trigramas requiere que la extensión `pg_trgm` esté disponible en la ruta de búsqueda de la conexión. Cuando se proporcionan columnas de trigramas, el método de migración `searchable` crea la extensión, por lo que el usuario de la base de datos que ejecuta las migraciones debe tener permiso para crearla.

Puede sobrescribir las opciones `mode`, `language`, `rank`, `trigram` y `trigram_mode` para una búsqueda individual usando el método `options`:

```php
$posts = Post::search('"laravel scout"')->options(['mode' => 'websearch'])->get();
```

<a name="collection-engine"></a>
### Motor de colección

El motor "collection" está pensado para prototipos rápidos, conjuntos de datos extremadamente pequeños (unos pocos cientos de registros) o para ejecutar pruebas. Recupera todos los registros posibles de su base de datos y usa la función auxiliar `Str::is` de Laravel para filtrarlos en PHP, por lo que no requiere indexación ni funciones específicas de la base de datos. Para cualquier cosa más allá de casos de uso triviales, debe usar en su lugar el [motor de base de datos](#database-engine).

Para usar el motor de colección, puede simplemente establecer el valor de la variable de entorno `SCOUT_DRIVER` en `collection`, o especificar directamente el controlador `collection` en el archivo de configuración `scout` de su aplicación:

```ini
SCOUT_DRIVER=collection
```

Una vez que haya especificado el controlador de colección como su controlador preferido, puede comenzar a [ejecutar consultas de búsqueda](#searching) sobre sus modelos. La indexación en el motor de búsqueda, como la indexación necesaria para poblar los índices de Algolia, Meilisearch o Typesense, no es necesaria cuando se usa el motor de colección.

#### Diferencias con el motor de base de datos

Mientras que el motor de base de datos usa índices de texto completo y cláusulas `LIKE` para encontrar registros coincidentes de forma eficiente, el motor de colección obtiene todos los registros y los filtra en PHP. El motor de colección es la opción más portable, ya que funciona en todas las bases de datos relacionales compatibles con Laravel (incluido SQLite y SQL Server); sin embargo, es significativamente menos eficiente que el motor de base de datos y no debe usarse con conjuntos de datos grandes.

<a name="third-party-engine-configuration"></a>
## Configuración de motores de terceros

Las siguientes opciones de configuración solo son relevantes cuando se usa un motor de búsqueda de terceros como Algolia, Meilisearch o Typesense. Si está usando el [motor de base de datos](#database-engine), puede omitir esta sección.

<a name="configuring-model-indexes"></a>
### Configuración de índices de modelos

Cuando se usa un motor de terceros, cada modelo de Eloquent se sincroniza con un "índice" de búsqueda determinado, que contiene todos los registros buscables de ese modelo. De forma predeterminada, cada modelo se almacenará en un índice que coincide con el nombre de "tabla" típico del modelo. Normalmente, se trata de la forma en plural del nombre del modelo; sin embargo, puede personalizar el índice del modelo sobrescribiendo el método `searchableAs` en el modelo:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class Post extends Model
{
    use Searchable;

    /**
     * Obtener el nombre del índice asociado con el modelo
     */
    public function searchableAs(): string
    {
        return 'posts_index';
    }
}
```

Como alternativa, puede especificar el índice del modelo usando el atributo `SearchableAs`. Cuando use este atributo, el `prefix` definido en el archivo de configuración `scout` de su aplicación seguirá anteponiéndose al nombre del índice:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Attributes\SearchableAs;
use Laravel\Scout\Searchable;

#[SearchableAs('posts_index')]
class Post extends Model
{
    use Searchable;
}
```

> [!NOTE]
> El método `searchableAs` y el atributo `SearchableAs` no tienen efecto cuando se usa el motor de base de datos, que siempre busca directamente en la tabla de la base de datos del modelo.

<a name="configuring-the-model-id"></a>
#### Configuración del ID del modelo

De forma predeterminada, Scout usará la clave primaria del modelo como el ID/clave único del modelo que se almacena en el índice de búsqueda. Si necesita personalizar este comportamiento cuando se usa un motor de terceros, puede sobrescribir los métodos `getScoutKey`, `getScoutKeyName` y `getScoutKeyType` en el modelo. El método `getScoutKeyType` indica a Scout cómo consultar los modelos que coinciden con sus resultados de búsqueda, por lo que debe devolver `string` cuando su clave personalizada no es un entero:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Laravel\Scout\Searchable;

class User extends Model
{
    use Searchable;

    /**
     * Obtener el valor utilizado para indexar el modelo
     */
    public function getScoutKey(): mixed
    {
        return $this->email;
    }

    /**
     * Obtener el nombre de la clave utilizado para indexar el modelo
     */
    public function getScoutKeyName(): mixed
    {
        return 'email';
    }

    /**
     * Obtener el tipo de clave utilizado para consultar el modelo
     */
    public function getScoutKeyType(): string
    {
        return 'string';
    }
}
```

<a name="algolia-configuration"></a>
### Algolia

<a name="algolia-index-settings"></a>
#### Ajustes de índice

A veces puede desear configurar ajustes adicionales en sus índices de Algolia. Aunque puede gestionar estos ajustes mediante la interfaz de usuario de Algolia, a veces resulta más eficiente gestionar el estado deseado de la configuración de su índice directamente desde el archivo de configuración `config/scout.php` de su aplicación.

Este enfoque le permite desplegar estos ajustes mediante el proceso de despliegue automatizado de su aplicación, lo que evita la configuración manual y garantiza la consistencia entre múltiples entornos. Puede configurar atributos filtrables, la clasificación, el facetado o [cualquier otro ajuste compatible](https://www.algolia.com/doc/rest-api/search/#tag/Indices/operation/setSettings).

Para empezar, agregue ajustes para cada índice en el archivo de configuración `config/scout.php` de su aplicación:

```php
use App\Models\User;
use App\Models\Flight;

'algolia' => [
    'id' => env('ALGOLIA_APP_ID', ''),
    'secret' => env('ALGOLIA_SECRET', ''),
    'index-settings' => [
        User::class => [
            'searchableAttributes' => ['id', 'name', 'email'],
            'attributesForFaceting'=> ['filterOnly(email)'],
            // Other settings fields...
        ],
        Flight::class => [
            'searchableAttributes'=> ['id', 'destination'],
        ],
    ],
],
```

Si el modelo subyacente en un índice dado se puede eliminar de forma suave y está incluido en el arreglo `index-settings`, Scout incluirá automáticamente compatibilidad con el facetado en los modelos eliminados de forma suave en ese índice. Si no tiene otros atributos de facetado que definir para un índice de modelo eliminable de forma suave, puede simplemente agregar una entrada vacía al arreglo `index-settings` para ese modelo:

```php
'index-settings' => [
    Flight::class => []
],
```

Después de configurar los ajustes de índice de su aplicación, debe invocar el comando Artisan `scout:sync-index-settings`. Este comando informará a Algolia de los ajustes de índice configurados actualmente. Por comodidad, puede incluir este comando en su proceso de despliegue:

```shell
php artisan scout:sync-index-settings
```

<a name="algolia-identifying-users"></a>
#### Identificación de usuarios

Scout le permite identificar automáticamente a los usuarios cuando se usa Algolia. Asociar el usuario autenticado con las operaciones de búsqueda puede ser útil cuando se consultan sus análisis de búsqueda dentro del panel de Algolia. Puede habilitar la identificación de usuarios definiendo una variable de entorno `SCOUT_IDENTIFY` como `true` en el archivo `.env` de su aplicación:

```ini
SCOUT_IDENTIFY=true
```

Habilitar esta función también pasará la dirección IP de la solicitud y el identificador principal de su usuario autenticado a Algolia para que estos datos se asocien con cualquier solicitud de búsqueda realizada por el usuario.

<a name="meilisearch-configuration"></a>
### Meilisearch

<a name="meilisearch-index-settings"></a>
#### Ajustes de índice

Meilisearch requiere que predefina los ajustes de búsqueda de índice, como los atributos filtrables, los atributos ordenables y [otros campos de ajustes compatibles](https://docs.meilisearch.com/reference/api/settings.html).

Los atributos filtrables son los atributos en los que planea filtrar cuando invoca el método `where` de Scout, mientras que los atributos ordenables son los atributos por los que planea ordenar cuando invoca el método `orderBy` de Scout. Para definir sus ajustes de índice, modifique la sección `index-settings` de la entrada de configuración `meilisearch` en el archivo de configuración `scout` de su aplicación:

```php
use App\Models\User;
use App\Models\Flight;

'meilisearch' => [
    'host' => env('MEILISEARCH_HOST', 'http://localhost:7700'),
    'key' => env('MEILISEARCH_KEY', null),
    'index-settings' => [
        User::class => [
            'filterableAttributes'=> ['id', 'name', 'email'],
            'sortableAttributes' => ['created_at'],
            // Other settings fields...
        ],
        Flight::class => [
            'filterableAttributes'=> ['id', 'destination'],
            'sortableAttributes' => ['updated_at'],
        ],
    ],
],
```

Si el modelo subyacente en un índice dado se puede eliminar de forma suave y está incluido en el arreglo `index-settings`, Scout incluirá automáticamente compatibilidad con el filtrado en los modelos eliminados de forma suave en ese índice. Si no tiene otros atributos filtrables u ordenables que definir para un índice de modelo eliminable de forma suave, puede simplemente agregar una entrada vacía al arreglo `index-settings` para ese modelo:

```php
'index-settings' => [
    Flight::class => []
],
```

Después de configurar los ajustes de índice de su aplicación, debe invocar el comando Artisan `scout:sync-index-settings`. Este comando informará a Meilisearch de los ajustes de índice configurados actualmente. Por comodidad, puede incluir este comando en su proceso de despliegue:

```shell
php artisan scout:sync-index-settings
```

<a name="meilisearch-semantic-and-hybrid-search"></a>
#### Búsqueda semántica e híbrida

Para usar búsqueda semántica o híbrida con Meilisearch, configure un embedder en los ajustes de índice y los ajustes de embedding para cada modelo buscable:

```php
'meilisearch' => [
    // ...
    'index-settings' => [
        Article::class => [
            'embedders' => [
                'default' => [
                    'source' => 'userProvided',
                    'dimensions' => 1536,
                ],
            ],
        ],
    ],
    'model-settings' => [
        Article::class => [
            'embedding' => [
                'embedder' => 'default',
                'dimensions' => 1536,
            ],
        ],
    ],
],
```

El método `toSearchableEmbedding` del modelo puede devolver texto de origen, que Scout incrusta usando el [SDK de IA de Laravel](/docs/{{version}}/ai-sdk), o un arreglo de embeddings precalculado. Después de actualizar la configuración, ejecute el comando `scout:sync-index-settings`.

Como alternativa, puede usar los embeddings nativos de Meilisearch estableciendo el `driver` de embedding en `meilisearch`. En este modo, Meilisearch genera embeddings de documentos y de consultas usando el embedder configurado, por lo que no se requieren la opción `dimensions` ni el método `toSearchableEmbedding`:

```php
'meilisearch' => [
    'index-settings' => [
        Article::class => [
            'embedders' => [
                'default' => [
                    'source' => 'openAi',
                    'apiKey' => env('OPENAI_API_KEY'),
                    'model' => 'text-embedding-3-small',
                    'documentTemplate' => 'An article titled {{ doc.title }}: {{ doc.body }}',
                ],
            ],
        ],
    ],
    'model-settings' => [
        Article::class => [
            'embedding' => [
                'embedder' => 'default',
                'driver' => 'meilisearch',
            ],
        ],
    ],
],
```

Cuando se usan embeddings nativos, Scout no generará ni agregará vectores a los documentos indexados. Aún puede proporcionar un vector de consulta precalculado usando la opción de búsqueda `vector`. Como con otros ajustes de índice, ejecute el comando `scout:sync-index-settings` después de actualizar la configuración del embedder.

Para obtener más información sobre las fuentes de embedder disponibles y sus opciones, consulte la [documentación de búsqueda híbrida de Meilisearch](https://www.meilisearch.com/docs/capabilities/hybrid_search/getting_started).

<a name="meilisearch-data-types"></a>
#### Tipos de datos buscables

Meilisearch solo realizará operaciones de filtro (`>`, `<`, etc.) sobre datos del tipo correcto. Al personalizar sus datos buscables, debe asegurarse de que los valores numéricos se conviertan al tipo correcto:

```php
public function toSearchableArray()
{
    return [
        'id' => (int) $this->id,
        'name' => $this->name,
        'price' => (float) $this->price,
    ];
}
```

<a name="typesense-configuration"></a>
### Typesense

<a name="typesense-searchable-data"></a>
#### Preparación de datos buscables

Al utilizar Typesense, sus modelos buscables deben definir un método `toSearchableArray` que convierta la clave primaria de su modelo en una cadena y la fecha de creación en una marca de tiempo UNIX:

```php
/**
 * Get the indexable data array for the model.
 *
 * @return array<string, mixed>
 */
public function toSearchableArray(): array
{
    return array_merge($this->toArray(),[
        'id' => (string) $this->id,
        'created_at' => $this->created_at->timestamp,
    ]);
}
```

También debe definir los esquemas de colección de Typesense en el archivo `config/scout.php` de su aplicación. Un esquema de colección describe los tipos de datos de cada campo buscable mediante Typesense. Para obtener más información sobre todas las opciones de esquema disponibles, consulte la [documentación de Typesense](https://typesense.org/docs/latest/api/collections.html#schema-parameters).

Si necesita cambiar el esquema de la colección Typesense después de definirlo, puede ejecutar `scout:flush` y `scout:import`, que eliminarán todos los datos indexados existentes y recrearán el esquema. O bien, puede usar la API de Typesense para modificar el esquema de la colección sin eliminar ningún dato indexado.

Si su modelo buscable se puede eliminar de forma suave, debe definir un campo `__soft_deleted` en el esquema Typesense correspondiente del modelo dentro del archivo de configuración `config/scout.php` de su aplicación:

```php
User::class => [
    'collection-schema' => [
        'fields' => [
            // ...
            [
                'name' => '__soft_deleted',
                'type' => 'int32',
                'optional' => true,
            ],
        ],
    ],
],
```

<a name="typesense-embeddings"></a>
#### Embeddings

Para habilitar la búsqueda semántica e híbrida, defina un ajuste `embedding` y un campo vectorial en la configuración Typesense del modelo. De forma predeterminada, Scout usa el [SDK de IA de Laravel](/docs/{{version}}/ai-sdk) para generar embeddings:

```php
use App\Models\Article;

'model-settings' => [
    Article::class => [
        'collection-schema' => [
            'fields' => [
                ['name' => 'title', 'type' => 'string'],
                ['name' => 'embedding', 'type' => 'float[]', 'num_dim' => 1536],
            ],
        ],
        'search-parameters' => ['query_by' => 'title'],
        'embedding' => [
            'attribute' => 'embedding',
            'dimensions' => 1536,
        ],
    ],
],
```

Su método `toSearchableEmbedding` debe devolver el texto de origen que Scout debe incrustar o un arreglo de embeddings precalculado:

```php
public function toSearchableEmbedding(): string|array
{
    return $this->title.' '.$this->body;
}
```

<a name="typesense-dynamic-search-parameters"></a>
#### Parámetros de búsqueda dinámicos

Typesense le permite modificar sus [parámetros de búsqueda](https://typesense.org/docs/latest/api/search.html#search-parameters) dinámicamente al buscar mediante el método `options`:

```php
use App\Models\Todo;

Todo::search('Groceries')->options([
    'query_by' => 'title, description'
])->get();
```

<a name="turbopuffer-configuration"></a>
### Turbopuffer

Turbopuffer requiere un esquema y atributos buscables para cada modelo. Defínalos en el arreglo `model-settings` de su configuración `turbopuffer` dentro del archivo de configuración `scout`:

```php
use App\Models\Article;

'turbopuffer' => [
    // ...
    'model-settings' => [
        Article::class => [
            'searchable-attributes' => [
                'title' => 3,
                'body' => 1,
            ],
            'schema' => [
                'title' => ['type' => 'string', 'full_text_search' => true],
                'body' => ['type' => 'string', 'full_text_search' => true],
                'status' => ['type' => 'string'],
            ],
        ],
    ],
],
```

Los valores numéricos asignados a `searchable-attributes` son pesos BM25 relativos. En el ejemplo anterior, las coincidencias en el título del artículo contribuyen con el triple de la puntuación de las coincidencias en el cuerpo.

Para habilitar la búsqueda semántica e híbrida, agregue un ajuste `embedding` y un esquema vectorial a la configuración del modelo:

```php
'turbopuffer' => [
    // ...
    'model-settings' => [
        Article::class => [
            'searchable-attributes' => [
                'title' => 3,
                'body' => 1,
            ],
            'embedding' => [
                'attribute' => 'embedding',
                'dimensions' => 1536,
            ],
            'schema' => [
                'title' => ['type' => 'string', 'full_text_search' => true],
                'body' => ['type' => 'string', 'full_text_search' => true],
                'embedding' => ['type' => '[1536]f32', 'ann' => true],
            ],
        ],
    ],
],
```

Su método `toSearchableEmbedding` debe devolver el texto de origen que Scout debe incrustar o un arreglo de embeddings precalculado. Scout genera los embeddings del texto de origen usando el [SDK de IA de Laravel](/docs/{{version}}/ai-sdk).

Como alternativa, puede usar los embeddings nativos de Turbopuffer sin instalar el SDK de IA de Laravel ni definir un método `toSearchableEmbedding`. Establezca el controlador de embedding en `turbopuffer` y configure un esquema `embed` en el atributo de origen buscable:

```php
'embedding' => [
    'driver' => 'turbopuffer',
    'attribute' => 'embedding_text',
],

'schema' => [
    // ...
    'embedding_text' => [
        'type' => 'string',
        'embed' => [
            'model' => 'voyage/voyage-4',
            'dimensions' => 1024,
            'attribute' => 'embedding',
        ],
    ],
],
```

El atributo de origen debe estar incluido en la salida de `toSearchableArray` del modelo.

<a name="indexing"></a>
## Indexación con motores de terceros

> [!NOTE]
> Las funciones de indexación descritas en esta sección son principalmente relevantes cuando se usa un motor de terceros (Algolia, Meilisearch, Typesense o Turbopuffer). El motor de base de datos busca directamente en las tablas de su base de datos, por lo que no requiere una gestión manual de índices.

<a name="batch-import"></a>
### Importación por lotes

Si está instalando Scout en un proyecto existente, es posible que ya tenga registros de base de datos que necesite importar a sus índices. Scout proporciona un comando Artisan `scout:import` que puede usar para importar todos sus registros existentes a sus índices de búsqueda:

```shell
php artisan scout:import "App\Models\Post"
```

El comando `scout:queue-import` se puede usar para importar todos sus registros existentes usando [trabajos en cola](/docs/{{version}}/queues):

```shell
php artisan scout:queue-import "App\Models\Post" --chunk=500
```

El comando `flush` se puede usar para eliminar todos los registros de un modelo de sus índices de búsqueda:

```shell
php artisan scout:flush "App\Models\Post"
```

<a name="modifying-the-import-query"></a>
#### Modificación de la consulta de importación

Si desea modificar la consulta que se usa para recuperar todos sus modelos para la importación por lotes, puede definir un método `makeAllSearchableUsing` en su modelo. Este es un buen lugar para agregar cualquier carga anticipada de relaciones que pueda ser necesaria antes de importar sus modelos:

```php
use Illuminate\Database\Eloquent\Builder;

/**
 * Modify the query used to retrieve models when making all of the models searchable.
 */
protected function makeAllSearchableUsing(Builder $query): Builder
{
    return $query->with('author');
}
```

> [!WARNING]
> Cuando se usa una cola para importar modelos por lotes, las relaciones cargadas anticipadamente por el método `makeAllSearchableUsing` se [vuelven a recuperar en su totalidad](/docs/{{version}}/queues#handling-relationships) cuando se procesa el trabajo, por lo que cualquier restricción aplicada en ellas se pierde. Si necesita restringir una relación, cárguela anticipadamente en el método [`makeSearchableUsing`](#modifying-records-before-importing) en su lugar, que se ejecuta dentro del trabajo.

<a name="adding-records"></a>
### Agregar registros

Una vez que haya agregado el rasgo `Laravel\Scout\Searchable` a un modelo, todo lo que necesita hacer es `save` o `create` una instancia del modelo y se agregará automáticamente a su índice de búsqueda. Si ha configurado Scout para [usar colas](#queueing), esta operación la realizará en segundo plano su trabajador de la cola:

```php
use App\Models\Order;

$order = new Order;

// ...

$order->save();
```

<a name="adding-records-via-query"></a>
#### Agregar registros mediante consulta

Si desea agregar una colección de modelos a su índice de búsqueda mediante una consulta de Eloquent, puede encadenar el método `searchable` a la consulta de Eloquent. El método `searchable` [dividirá en fragmentos los resultados](/docs/{{version}}/eloquent#chunking-results) de la consulta y agregará los registros a su índice de búsqueda. Nuevamente, si ha configurado Scout para usar colas, todos los fragmentos se importarán en segundo plano mediante sus trabajadores de la cola:

```php
use App\Models\Order;

Order::where('price', '>', 100)->searchable();
```

También puede llamar al método `searchable` en una instancia de relación de Eloquent:

```php
$user->orders()->searchable();
```

O bien, si ya tiene una colección de modelos de Eloquent en memoria, puede llamar al método `searchable` en la instancia de la colección para agregar las instancias de modelos a su índice correspondiente:

```php
$orders->searchable();
```

> [!NOTE]
> El método `searchable` se puede considerar una operación "upsert". En otras palabras, si el registro del modelo ya está en su índice, se actualizará. Si no existe en el índice de búsqueda, se agregará al índice.

<a name="updating-records"></a>
### Actualizar registros

Para actualizar un modelo buscable, solo necesita actualizar las propiedades de la instancia del modelo y hacer `save` del modelo en su base de datos. Scout persistirá automáticamente los cambios en su índice de búsqueda:

```php
use App\Models\Order;

$order = Order::find(1);

// Update the order...

$order->save();
```

También puede invocar el método `searchable` en una instancia de consulta de Eloquent para actualizar una colección de modelos. Si los modelos no existen en su índice de búsqueda, se crearán:

```php
Order::where('price', '>', 100)->searchable();
```

Si desea actualizar los registros del índice de búsqueda de todos los modelos en una relación, puede invocar `searchable` en la instancia de la relación:

```php
$user->orders()->searchable();
```

O bien, si ya tiene una colección de modelos de Eloquent en memoria, puede llamar al método `searchable` en la instancia de la colección para actualizar las instancias de modelos en su índice correspondiente:

```php
$orders->searchable();
```

<a name="modifying-records-before-importing"></a>
#### Modificación de registros antes de la importación

A veces puede necesitar preparar la colección de modelos antes de hacerlos buscables. Por ejemplo, es posible que desee cargar anticipadamente una relación para que los datos de la relación puedan agregarse de forma eficiente a su índice de búsqueda. Para lograrlo, defina un método `makeSearchableUsing` en el modelo correspondiente:

```php
use Illuminate\Database\Eloquent\Collection;

/**
 * Modify the collection of models being made searchable.
 */
public function makeSearchableUsing(Collection $models): Collection
{
    return $models->load('author');
}
```

<a name="conditionally-updating-the-search-index"></a>
#### Actualización condicional del índice de búsqueda

De forma predeterminada, Scout reindexará un modelo actualizado independientemente de los atributos modificados. Si desea personalizar este comportamiento, puede definir un método `searchIndexShouldBeUpdated` en su modelo:

```php
/**
 * Determine if the search index should be updated.
 */
public function searchIndexShouldBeUpdated(): bool
{
    return $this->wasRecentlyCreated || $this->wasChanged(['title', 'body']);
}
```

<a name="removing-records"></a>
### Eliminar registros

Para eliminar un registro de su índice puede simplemente hacer `delete` del modelo en la base de datos. Esto se puede hacer incluso si está usando modelos de [eliminación suave](/docs/{{version}}/eloquent#soft-deleting):

```php
use App\Models\Order;

$order = Order::find(1);

$order->delete();
```

Si no desea recuperar el modelo antes de eliminar el registro, puede usar el método `unsearchable` en una instancia de consulta de Eloquent:

```php
Order::where('price', '>', 100)->unsearchable();
```

Si desea eliminar los registros del índice de búsqueda de todos los modelos en una relación, puede invocar `unsearchable` en la instancia de la relación:

```php
$user->orders()->unsearchable();
```

O bien, si ya tiene una colección de modelos de Eloquent en memoria, puede llamar al método `unsearchable` en la instancia de la colección para eliminar las instancias de modelos de su índice correspondiente:

```php
$orders->unsearchable();
```

Para eliminar todos los registros de modelos de su índice correspondiente, puede invocar el método `removeAllFromSearch`:

```php
Order::removeAllFromSearch();
```

<a name="pausing-indexing"></a>
### Pausar la indexación

A veces puede necesitar realizar un lote de operaciones de Eloquent sobre un modelo sin sincronizar los datos del modelo con su índice de búsqueda. Puede hacerlo usando el método `withoutSyncingToSearch`. Este método acepta un solo closure que se ejecutará inmediatamente. Cualquier operación sobre el modelo que ocurra dentro del closure no se sincronizará con el índice del modelo:

```php
use App\Models\Order;

Order::withoutSyncingToSearch(function () {
    // Perform model actions...
});
```

<a name="conditionally-searchable-model-instances"></a>
### Instancias de modelos buscables condicionalmente

A veces puede necesitar hacer buscable un modelo solo bajo determinadas condiciones. Por ejemplo, imagine que tiene un modelo `App\Models\Post` que puede estar en uno de dos estados: "draft" y "published". Es posible que solo desee permitir que las publicaciones "published" sean buscables. Para lograrlo, puede definir un método `shouldBeSearchable` en su modelo:

```php
/**
 * Determine if the model should be searchable.
 */
public function shouldBeSearchable(): bool
{
    return $this->isPublished();
}
```

El método `shouldBeSearchable` solo se aplica al manipular modelos mediante los métodos `save` y `create`, consultas o relaciones. Hacer buscables directamente modelos o colecciones usando el método `searchable` anulará el resultado del método `shouldBeSearchable`.

> [!WARNING]
> El método `shouldBeSearchable` no es aplicable cuando se usa el motor "database" de Scout, ya que todos los datos buscables se almacenan siempre en la base de datos. Para lograr un comportamiento similar cuando se usa el motor de base de datos, debe usar en su lugar [cláusulas where](#where-clauses).

<a name="searching"></a>
## Búsqueda

Puede empezar a buscar un modelo usando el método `search`. El método de búsqueda acepta una sola cadena que se usará para buscar sus modelos. Luego debe encadenar el método `get` a la consulta de búsqueda para recuperar los modelos de Eloquent que coincidan con la consulta de búsqueda dada:

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->get();
```

Como las búsquedas de Scout devuelven una colección de modelos de Eloquent, incluso puede devolver los resultados directamente desde una ruta o un controlador y se convertirán automáticamente a JSON:

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/search', function (Request $request) {
    return Order::search($request->search)->get();
});
```

Si desea obtener los resultados de búsqueda sin procesar antes de que se conviertan en modelos de Eloquent, puede usar el método `raw`:

```php
$orders = Order::search('Star Trek')->raw();
```

<a name="semantic-search"></a>
### Búsqueda semántica

Los motores database, Meilisearch, Typesense y Turbopuffer admiten búsqueda semántica, que coincide con los registros según el significado de una consulta. Cuando Scout genera embeddings, las búsquedas semántica e híbrida requieren el [SDK de IA de Laravel](/docs/{{version}}/ai-sdk). Los [embeddings nativos de Typesense](#typesense-embeddings), los [embeddings nativos de Turbopuffer](#turbopuffer-configuration) y los vectores de consulta precalculados no requieren el SDK de IA de Laravel.

Después de configurar los embeddings para el motor seleccionado, invoque el método `semantic` en una consulta de búsqueda:

```php
$articles = Article::search('staying cool in the summer')
    ->semantic()
    ->get();
```

Puede proporcionar un umbral mínimo de similitud cuando el motor seleccionado lo admita:

```php
$articles = Article::search('renewable energy storage')
    ->semantic(minSimilarity: 0.6)
    ->get();
```

Para combinar búsqueda de texto completo y búsqueda semántica, use el método `hybrid`. Sus dos primeros argumentos controlan los pesos relativos de los resultados de texto y semánticos:

```php
$articles = Article::search('renewable energy storage')
    ->hybrid(textWeight: 1, semanticWeight: 2)
    ->get();
```

<a name="custom-indexes"></a>
#### Índices personalizados

Al buscar con motores de terceros, las consultas de búsqueda normalmente se realizarán en el índice especificado por el método [searchableAs](#configuring-model-indexes) del modelo. Sin embargo, puede usar el método `within` para especificar un índice personalizado que debe buscarse en su lugar:

```php
$orders = Order::search('Star Trek')
    ->within('tv_shows_popularity_desc')
    ->get();
```

<a name="where-clauses"></a>
### Cláusulas where

Scout le permite agregar cláusulas "where" a sus consultas de búsqueda. Por ejemplo, las comprobaciones básicas de igualdad son útiles para delimitar las consultas de búsqueda por un ID de propietario:

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->where('user_id', 1)->get();
```

También puede usar los operadores de comparación `=`, `!=`, `<`, `>`, `>=`, `<=` para construir consultas más avanzadas:

```php
Order::search('Star Trek')
  ->where('status', '=', 'completed')
  ->where('is_refunded', '!=', true)
  ->where('total_price', '>', 100)
  ->where('shipping_cost', '<', 20)
  ->where('discount_percent', '>=', 10)
  ->where('item_count', '<=', 5)
  ->get();
```

Además, el método `whereIn` se puede usar para verificar que el valor de una columna dada esté contenido dentro del arreglo dado:

```php
$orders = Order::search('Star Trek')->whereIn(
    'status', ['open', 'paid']
)->get();
```

El método `whereNotIn` verifica que el valor de una columna dada no esté contenido en el arreglo dado:

```php
$orders = Order::search('Star Trek')->whereNotIn(
    'status', ['closed']
)->get();
```

> [!WARNING]
> Si su aplicación está usando Meilisearch, debe configurar los [atributos filtrables](#meilisearch-index-settings) de su aplicación antes de utilizar las cláusulas "where" de Scout.

<a name="customizing-the-eloquent-results-query"></a>
#### Personalización de la consulta de resultados de Eloquent

Después de que Scout recupera una lista de modelos de Eloquent coincidentes de su motor de búsqueda, Eloquent se usa para recuperar todos los modelos coincidentes por sus claves primarias. Puede personalizar esta consulta invocando el método `query`. El método `query` acepta una clausura que recibirá la instancia del constructor de consultas de Eloquent como argumento:

```php
use App\Models\Order;
use Illuminate\Database\Eloquent\Builder;

$orders = Order::search('Star Trek')
    ->query(fn (Builder $query) => $query->with('invoices'))
    ->get();
```

Cuando se usa un motor de terceros, esta devolución de llamada se invoca después de que los modelos relevantes ya se han recuperado del motor de búsqueda, por lo que no debe usarse para "filtrar" los resultados: use en su lugar las [cláusulas where de Scout](#where-clauses). Sin embargo, cuando se usa el motor de base de datos, las restricciones del método `query` se aplican directamente a la consulta de la base de datos, por lo que también puede usarlo para filtrar.

<a name="pagination"></a>
### Paginación

Además de recuperar una colección de modelos, puede paginar sus resultados de búsqueda usando el método `paginate`. Este método devolverá una instancia `Illuminate\Pagination\LengthAwarePaginator` justo como si hubiera [paginado una consulta tradicional de Eloquent](/docs/{{version}}/pagination):

```php
use App\Models\Order;

$orders = Order::search('Star Trek')->paginate();
```

Puede especificar cuántos modelos recuperar por página pasando la cantidad como primer argumento al método `paginate`:

```php
$orders = Order::search('Star Trek')->paginate(15);
```

Cuando se usa el motor de base de datos, también puede usar el método `simplePaginate`. A diferencia de `paginate`, que recupera el número total de registros coincidentes para poder mostrar los números de página, `simplePaginate` solo determina si hay más resultados más allá de la página actual, lo que lo hace más eficiente para conjuntos de datos grandes donde solo necesita enlaces "previous" y "next":

```php
$orders = Order::search('Star Trek')->simplePaginate(15);
```

Una vez recuperados los resultados, puede mostrarlos y generar los enlaces de página usando [Blade](/docs/{{version}}/blade) justo como si hubiera paginado una consulta tradicional de Eloquent:

```html
<div class="container">
    @foreach ($orders as $order)
        {{ $order->price }}
    @endforeach
</div>

{{ $orders->links() }}
```

Por supuesto, si desea recuperar los resultados de la paginación como JSON, puede devolver la instancia del paginador directamente desde una ruta o un controlador:

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/orders', function (Request $request) {
    return Order::search($request->input('query'))->paginate(15);
});
```

> [!WARNING]
> Dado que los motores de búsqueda no conocen las definiciones de ámbitos globales de su modelo de Eloquent, no debe utilizar ámbitos globales en las aplicaciones que utilizan la paginación de Scout. O bien, debe recrear las restricciones del ámbito global al buscar mediante Scout.

<a name="soft-deleting"></a>
### Eliminación suave

Si sus modelos indexados están en [eliminación suave](/docs/{{version}}/eloquent#soft-deleting) y necesita buscar sus modelos eliminados de forma suave, establezca la opción `soft_delete` del archivo de configuración `config/scout.php` en `true`:

```php
'soft_delete' => true,
```

Cuando esta opción de configuración es `true`, Scout no eliminará los modelos eliminados de forma suave del índice de búsqueda. En su lugar, establecerá un atributo oculto `__soft_deleted` en el registro indexado. Luego, puede usar los métodos `withTrashed` o `onlyTrashed` para recuperar los registros eliminados de forma suave al buscar:

```php
use App\Models\Order;

// Include trashed records when retrieving results...
$orders = Order::search('Star Trek')->withTrashed()->get();

// Only include trashed records when retrieving results...
$orders = Order::search('Star Trek')->onlyTrashed()->get();
```

> [!NOTE]
> Cuando un modelo eliminado de forma suave se elimina permanentemente usando `forceDelete`, Scout lo eliminará automáticamente del índice de búsqueda.

<a name="customizing-engine-searches"></a>
### Personalización de búsquedas con motores

Si necesita personalizar a fondo el comportamiento de búsqueda de un motor, puede pasar una clausura como segundo argumento al método `search`. Por ejemplo, puede usar esta devolución de llamada para agregar datos de geolocalización a sus opciones de búsqueda antes de que la consulta de búsqueda se pase a Algolia:

```php
use Algolia\AlgoliaSearch\SearchIndex;
use App\Models\Order;

Order::search(
    'Star Trek',
    function (SearchIndex $algolia, string $query, array $options) {
        $options['body']['query']['bool']['filter']['geo_distance'] = [
            'distance' => '1000km',
            'location' => ['lat' => 36, 'lon' => 111],
        ];

        return $algolia->search($query, $options);
    }
)->get();
```

<a name="custom-engines"></a>
## Motores personalizados

<a name="writing-the-engine"></a>
#### Escritura del motor

Si uno de los motores de búsqueda integrados de Scout no se adapta a sus necesidades, puede escribir su propio motor personalizado y registrarlo en Scout. Su motor debe extender la clase abstracta `Laravel\Scout\Engines\Engine`. Esta clase abstracta contiene ocho métodos que su motor personalizado debe implementar:

```php
use Laravel\Scout\Builder;

abstract public function update($models);
abstract public function delete($models);
abstract public function search(Builder $builder);
abstract public function paginate(Builder $builder, $perPage, $page);
abstract public function mapIds($results);
abstract public function map(Builder $builder, $results, $model);
abstract public function getTotalCount($results);
abstract public function flush($model);
```

Puede resultarle útil revisar las implementaciones de estos métodos en la clase `Laravel\Scout\Engines\AlgoliaEngine`. Esta clase le proporcionará un buen punto de partida para aprender a implementar cada uno de estos métodos en su propio motor.

<a name="registering-the-engine"></a>
#### Registro del motor

Una vez que haya escrito su motor personalizado, puede registrarlo en Scout usando el método `extend` del gestor de motores de Scout. El gestor de motores de Scout se puede resolver desde el contenedor de servicios de Laravel. Debe llamar al método `extend` desde el método `boot` de su clase `App\Providers\AppServiceProvider` o de cualquier otro proveedor de servicios utilizado por su aplicación:

```php
use App\ScoutExtensions\MySqlSearchEngine;
use Laravel\Scout\EngineManager;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    resolve(EngineManager::class)->extend('mysql', function () {
        return new MySqlSearchEngine;
    });
}
```

Una vez registrado su motor, puede especificarlo como `driver` predeterminado de Scout en el archivo de configuración `config/scout.php` de su aplicación:

```php
'driver' => 'mysql',
```
