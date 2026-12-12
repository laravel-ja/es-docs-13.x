# Laravel Head

- [Introducción](#introduction)
- [Instalación](#installation)
- [Inicio rápido](#quickstart)
- [Precedencia de resolución](#resolution-precedence)
- [Definición de metadatos](#defining-metadata)
    - [Valores predeterminados](#defaults)
    - [Metadatos de ruta](#route-metadata)
    - [Metadatos en tiempo de ejecución](#runtime-metadata)
    - [Páginas de error](#error-pages)
- [Open Graph](#open-graph)
    - [Tarjetas de X / Twitter](#twitter-cards)
- [Colores del tema](#theme-colors)
- [Metadatos e iconos de la aplicación](#app-metadata-and-icons)
- [Aplicaciones web progresivas](#progressive-web-apps)
- [Rendimiento y descubrimiento](#performance-and-discovery)
- [Etiquetas personalizadas](#custom-tags)
- [Esquemas](#schemas)
    - [Migas de pan](#breadcrumbs)
    - [Preguntas frecuentes](#faqs)
    - [Esquemas personalizados](#custom-schemas)
- [Renderizado](#rendering)
    - [Blade](#blade)
    - [Livewire](#livewire)
    - [Inertia](#inertia)

<a name="introduction"></a>
## Introducción

[Laravel Head](https://github.com/laravel/head) proporciona una API fluida para gestionar el elemento `<head>` del documento de tu aplicación, incluidos el título y las etiquetas meta, los metadatos de Open Graph, las URL canónicas, las directivas para robots, las sugerencias de rendimiento y los datos estructurados. Funciona con Blade, Livewire e Inertia.

<a name="installation"></a>
## Instalación

Puedes instalar Laravel Head con el gestor de paquetes Composer:

```shell
composer require laravel/head
```

<a name="quickstart"></a>
## Inicio rápido

Registra los valores predeterminados para todo el sitio en un proveedor de servicios:

```php
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head
    ->title('Laravel', suffix: ' - Laravel')
    ->description('Build something great.'));
```

Define en tiempo de ejecución los metadatos específicos de cada página:

```php
Head::title($post->title)
    ->description($post->description);
```

Renderiza las etiquetas resueltas en tu diseño:

```blade
<head>
    @head
</head>
```

<a name="resolution-precedence"></a>
## Precedencia de resolución

Los metadatos de la página se resuelven desde cinco capas, ordenadas de menor a mayor prioridad:

1. Valores predeterminados de la página
2. Metadatos del grupo de rutas
3. Metadatos de la ruta
4. Metadatos en tiempo de ejecución
5. Metadatos de error

Las capas superiores reemplazan a las inferiores campo a campo. Por ejemplo, un título en tiempo de ejecución reemplaza al título de la ruta sin reemplazar a la descripción de la ruta. Las secciones siguientes describen cómo definir metadatos en cada capa. Para obtener información sobre cómo renderizar los metadatos resueltos en Blade, Livewire e Inertia, consulta [Renderizado](#rendering).

<a name="defining-metadata"></a>
## Definición de metadatos

Laravel Head te permite definir metadatos mediante valores predeterminados para todo el sitio, metadatos de ruta, llamadas en tiempo de ejecución y definiciones de páginas de error.

<a name="defaults"></a>
### Valores predeterminados

Registra los valores predeterminados de la página en un proveedor de servicios:

```php
use Laravel\Head\Enums\OgType;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(function (HeadBuilder $head) {
    $head
        ->title('Laravel', suffix: ' - Laravel')
        ->description('Build something great.')
        ->canonical()
        ->og(siteName: 'Laravel', type: OgType::Website)
        ->searchableByRobots()
        ->preconnect('https://fonts.example.com');
});
```

Los valores predeterminados son la capa de metadatos de página de menor prioridad. Si ningún metadato de ruta, de tiempo de ejecución o de error define un título, `Laravel` se renderiza tal cual. Cuando una capa superior define un título de página, se aplica el sufijo heredado, por lo que `Head::title('About')` se renderiza como `About - Laravel`. Pasa `exact: true` para los títulos que deben ignorar un prefijo o sufijo heredado.

Al llamar a `Head::canonical()` se renderiza una URL canónica usando la URL de la solicitud actual. Para definir una URL explícita, pasa una cadena como `Head::canonical('/about')`. Las URL canónicas se normalizan a `https` de forma predeterminada; pasa `forceHttps: false` para conservar el esquema de la solicitud.

Las directivas para robots pueden pasarse como una cadena sin procesar, como casos del enum `RobotsRule` o como una lista que combine ambas formas. Las listas se renderizan como directivas separadas por comas, por lo que `Head::robots([RobotsRule::NoIndex, RobotsRule::NoFollow])` se renderiza como `noindex, nofollow`.

Por comodidad, el método `searchableByRobots` renderiza `all`, mientras que el método `hiddenFromRobots` renderiza `none`.

<a name="route-metadata"></a>
### Metadatos de ruta

Puedes definir metadatos directamente en las rutas, lo cual es especialmente útil para páginas semiestáticas cuyos metadatos se conocen de antemano.

<a name="routes-and-groups"></a>
#### Rutas y grupos

```php
Route::view('/contact', 'contact')
    ->name('contact')
    ->withHead(
        title: 'Contact Us',
        description: 'Get in touch.',
    );
```

Los metadatos compartidos de ruta pueden aplicarse a un grupo en cualquier posición de la cadena:

```php
Route::withHead(robots: 'noindex, nofollow')
    ->prefix('admin')
    ->name('admin.')
    ->group(function () {
        Route::get('/dashboard', DashboardController::class)
            ->name('dashboard')
            ->withHead(title: 'Dashboard');
    });
```

También puedes definir metadatos para rutas de recurso y singleton:

```php
Route::resource('posts', PostController::class)->withHead(
    robots: 'index, follow',
);

Route::singleton('profile', ProfileController::class)->withHead(
    title: 'Your Profile',
);
```

El método `withHead` almacena arreglos simples mediante la API nativa de metadatos de ruta de Laravel. Equivale a llamar al método `metadata` con los atributos anidados bajo una clave `head`, por lo que los metadatos siguen siendo compatibles con las rutas en caché.

Los argumentos con nombre se limitan intencionalmente a las propiedades de ruta integradas de Laravel Head para que los editores y el análisis estático puedan detectar nombres mal escritos. Los atributos de ruta registrados por constructores de etiquetas personalizadas pueden pasarse mediante `extensions`:

```php
Route::get('/article', ArticleController::class)->withHead(
    title: 'Article',
    extensions: ['readingTime' => 4],
);
```

<a name="supported-properties"></a>
#### Propiedades admitidas

Las propiedades de ruta admitidas se corresponden con los mismos nombres que los métodos del constructor fluido:

| Categoría | Propiedades |
| --- | --- |
| Documento | `title`, `description`, `canonical`, `robots` |
| Metadatos de la aplicación | `themeColor`, `applicationName`, `colorScheme`, `referrer`, `viewport`, `appleWebAppTitle`, `webAppCapable`, `appleWebAppStatusBarStyle` |
| Social | `og`, `ogImage`, `ogVideo`, `ogAudio`, `twitter`, `twitterImage` |
| Rendimiento | `preload`, `prefetch`, `preconnect`, `dnsPrefetch` |
| Descubrimiento | `alternates`, `feed`, `icon`, `favicon`, `appleTouchIcon`, `appleTouchStartupImage`, `maskIcon`, `manifest` |
| Datos estructurados | `schema` |
| Etiquetas personalizadas | `meta`, `link` |

Los nombres de las opciones anidadas usan la misma nomenclatura `camelCase` que la API fluida, como `forceHttps`, `siteName` y `secureUrl`.

Las propiedades repetibles, como `ogImage`, `preload`, `feed`, `schema`, `icon` y `appleTouchStartupImage`, aceptan un valor único o una lista.

<a name="runtime-metadata"></a>
### Metadatos en tiempo de ejecución

Cuando un valor no se conoce hasta que llega una solicitud, como el título de una publicación que se está viendo, puedes definirlo en tiempo de ejecución:

```php
use Laravel\Head\Facades\Head;

public function __invoke(Post $post): Response
{
    Head::title($post->title);

    // ...
}
```

Las llamadas en tiempo de ejecución realizadas mediante la fachada `Head` reemplazan a los metadatos de ruta para los datos que dependen de la solicitud. Los controladores y las acciones son los lugares más habituales para realizar estas llamadas:

```php
use App\Models\Post;
use Laravel\Head\Facades\Head;

public function show(Post $post)
{
    Head::title($post->title)
        ->description($post->description);

    return view('posts.show', ['post' => $post]);
}
```

Varias llamadas en tiempo de ejecución se combinan en el orden en que se ejecutan. Para los campos de valor único, como el título, la descripción, la URL canónica y las directivas para robots, la llamada posterior tiene precedencia. Los campos repetibles conservan varias entradas, pero agregar la misma clave otra vez actualiza la entrada anterior. Para el método `ogImage`, la URL es la clave:

```php
Head::ogImage('/images/cover.jpg', alt: 'Draft cover')
    ->ogImage('/images/gallery.jpg', alt: 'Gallery image')
    ->ogImage('/images/cover.jpg', alt: 'Final cover', width: 1200, height: 630);
```

```html
<meta property="og:image" content="/images/cover.jpg">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="Final cover">
<meta property="og:image" content="/images/gallery.jpg">
<meta property="og:image:alt" content="Gallery image">
```

Los medios de Open Graph heredados de tus valores predeterminados actúan como respaldo. Cuando los metadatos de ruta, en tiempo de ejecución o de error definen sus propios medios del mismo tipo, los medios predeterminados se reemplazan en lugar de combinarse, por lo que la propiedad `og:image` de una página tiene precedencia sobre una imagen predeterminada para todo el sitio.

Puedes definir metadatos condicionales de forma fluida usando los métodos `when` y `unless`:

```php
Head::title($post->title)
    ->when($post->isDraft(), fn ($head) => $head->hiddenFromRobots());
```

<a name="error-pages"></a>
### Páginas de error

Normalmente, debes registrar los metadatos de error dentro del método `boot` de la clase `AppServiceProvider` de tu aplicación:

```php
use Laravel\Head\ErrorPages;
use Laravel\Head\Facades\Head;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Head::errors(function (ErrorPages $errors) {
        $errors->defaults(robots: 'noindex, follow');

        $errors->status(
            404,
            title: 'Page Not Found',
            description: 'The page you are looking for could not be found.',
        );
    });
}
```

Los métodos `defaults` y `status` también aceptan el mismo callback del constructor fluido que utiliza `Head::defaults()`:

```php
use Laravel\Head\ErrorPages;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::errors(function (ErrorPages $errors) {
    $errors->status(404, fn (HeadBuilder $head) => $head
        ->title('Page Not Found')
        ->description('The page you are looking for could not be found.'));
});
```

Cuando se renderiza una respuesta para un código de estado de error registrado, esos metadatos tienen precedencia sobre cualquier otra capa.

Laravel detecta automáticamente el estado de la respuesta al renderizar una vista de error o al ejecutar un hook de fase de respuesta como el método `handleExceptionsUsing()` de Inertia. Si renderizas una respuesta de error dentro de un callback `$exceptions->render()`, llama a `Head::status(404)` antes de renderizar para que se apliquen los metadatos de error.

<a name="open-graph"></a>
## Open Graph

Puedes definir propiedades de Open Graph usando el método `og`. Los recursos multimedia repetibles pueden agregarse usando los métodos de nivel superior, que aceptan argumentos con nombre directamente:

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\OgType;

Head::og(type: OgType::Article, title: $post->title)
    ->ogImage($post->hero_image_url)
    ->ogImage(
        $post->gallery_image_url,
        alt: $post->gallery_image_alt,
        width: 1200,
        height: 630,
        type: ImageType::Jpeg,
    );
```

Los métodos `ogImage`, `ogVideo` y `ogAudio` aceptan una URL como primer argumento, junto con argumentos con nombre opcionales como `alt`, `width`, `height`, `type` y `secureUrl` cuando la especificación de Open Graph los admite.

Puedes pasar tipos MIME de imagen como casos del enum `ImageType` en cualquier lugar donde la API acepte un `type` de imagen, como `ImageType::Svg`, `ImageType::Png`, `ImageType::Jpeg` e `ImageType::Webp`.

Para una sola imagen de Open Graph sin otros atributos, puedes pasar el argumento con nombre `image` al método `og`:

```php
Head::og(
    type: OgType::Website,
    title: $page->title,
    description: $page->description,
    image: $page->og_image_url,
);
```

Las llamadas a `og(image: ...)` y `ogImage(...)` escriben en la misma lista de imágenes subyacente, por lo que puedes usar la que resulte más expresiva en el punto de la llamada. Puedes usar el método [`meta`](#custom-tags) para extensiones personalizadas de Open Graph, como propiedades de producto o de artículo.

> [!NOTE]
> `title` y `description` del documento completan automáticamente los valores faltantes de `og:title` y `og:description`.

Cuando una página renderiza etiquetas de Open Graph sin una propiedad `url`, Laravel Head usa la [URL canónica](#defaults) de la página como valor de `og:url`. Dado que la URL canónica se resuelve para cada solicitud, puedes registrar ambas en tus valores predeterminados:

```php
use Laravel\Head\Enums\OgType;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head
    ->canonical()
    ->og(siteName: 'Laravel', type: OgType::Website));
```

Para una solicitud a `/pricing`, esto se renderiza como:

```html
<link rel="canonical" href="https://example.com/pricing">
<meta property="og:type" content="website">
<meta property="og:site_name" content="Laravel">
<meta property="og:url" content="https://example.com/pricing">
```

Si no se define una URL canónica, se omite `og:url`. Una propiedad `url` explícita pasada al método `og` siempre tiene precedencia sobre la URL canónica.

<a name="twitter-cards"></a>
### Tarjetas de X / Twitter

Para renderizar tarjetas de X / Twitter a partir del mismo título, descripción e imagen usados por Open Graph, registra `twitter()` en tus valores predeterminados:

```php
use Laravel\Head\Enums\TwitterCard;
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::defaults(fn (HeadBuilder $head) => $head->twitter(
    card: TwitterCard::SummaryWithLargeImage,
));
```

A continuación, define los metadatos a nivel de página:

```php
Head::title('Introducing Laravel Head')
    ->description('A fluent API for Laravel document head metadata.')
    ->ogImage('https://example.com/social.jpg', alt: 'Introducing Laravel Head');
```

Esto renderiza las etiquetas de Twitter correspondientes:

```html
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Introducing Laravel Head">
<meta name="twitter:description" content="A fluent API for Laravel document head metadata.">
<meta name="twitter:image" content="https://example.com/social.jpg">
<meta name="twitter:image:alt" content="Introducing Laravel Head">
```

Puedes personalizar páginas individuales con valores explícitos de Twitter:

```php
Head::twitter(title: $post->social_title)
    ->twitterImage($post->social_image_url, alt: $post->title);
```

Los metadatos de ruta aceptan `twitter` y `twitterImage`.

<a name="theme-colors"></a>
## Colores del tema

Puedes definir colores del tema globalmente, por ruta o en tiempo de ejecución:

```php
Head::themeColor('#0f172a');
```

Esto renderiza una etiqueta `<meta name="theme-color">`. Para colores del tema específicos para un medio, puedes usar el enum `Media`:

```php
use Laravel\Head\Enums\Media;

Head::themeColor('#ffffff', media: Media::Light)
    ->themeColor('#111827', media: Media::Dark);
```

El enum `Media` también incluye `Portrait` y `Landscape`. El argumento `media` también acepta una consulta de medio personalizada.

Los metadatos de ruta admiten un solo color del tema mediante la misma clave `camelCase`:

```php
Route::view('/dashboard', 'dashboard')->withHead(
    themeColor: '#0f172a',
);
```

<a name="app-metadata-and-icons"></a>
## Metadatos e iconos de la aplicación

Laravel Head incluye métodos para metadatos comunes del navegador y de la aplicación:

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\Media;

Head::applicationName('Laravel')
    ->colorScheme('light dark')
    ->referrer('strict-origin-when-cross-origin')
    ->viewport('width=device-width, initial-scale=1')
    ->appleWebAppTitle('Laravel')
    ->webAppCapable()
    ->appleWebAppStatusBarStyle('black')
    ->favicon('/favicon.svg', type: ImageType::Svg)
    ->icon('/favicon-32x32.png', type: ImageType::Png, sizes: '32x32')
    ->appleTouchIcon('/apple-touch-icon.png', sizes: '180x180')
    ->appleTouchStartupImage('/launch.png', media: Media::Portrait)
    ->maskIcon('/safari-pinned-tab.svg', color: '#111827')
    ->manifest('/site.webmanifest');
```

El método `favicon` es un alias del método `icon` y acepta los mismos argumentos `type`, `sizes` y `media`.

Los metadatos de ruta usan los mismos nombres:

```php
use Laravel\Head\Enums\ImageType;
use Laravel\Head\Enums\Media;

Route::view('/dashboard', 'dashboard')->withHead(
    applicationName: 'Laravel',
    colorScheme: 'light dark',
    appleWebAppTitle: 'Laravel',
    webAppCapable: true,
    appleWebAppStatusBarStyle: 'black',
    favicon: [
        ['href' => '/favicon.svg', 'type' => ImageType::Svg],
        ['href' => '/favicon-32x32.png', 'type' => ImageType::Png, 'sizes' => '32x32'],
    ],
    appleTouchIcon: ['href' => '/apple-touch-icon.png', 'sizes' => '180x180'],
    appleTouchStartupImage: ['href' => '/launch.png', 'media' => Media::Portrait],
    manifest: '/site.webmanifest',
);
```

<a name="progressive-web-apps"></a>
## Aplicaciones web progresivas

El método `pwa` configura las etiquetas comunes del documento `<head>` necesarias para una aplicación web instalable:

```php
Head::pwa(
    name: 'Laravel',
    manifest: '/site.webmanifest',
    themeColor: '#0f172a',
    appleTouchIcon: '/apple-touch-icon.png',
    appleWebAppStatusBarStyle: 'black',
);
```

Esto renderiza el nombre de la aplicación, el enlace al manifiesto de la aplicación web y los metadatos independientes de iOS. Si se proporcionan, también se renderizan el color del tema, el estilo de la barra de estado de Apple y el icono táctil de Apple. Crear el manifiesto de la aplicación web y registrar un service worker sigue siendo responsabilidad de tu aplicación.

Puedes usar el método `pwa` en los valores predeterminados o en los metadatos en tiempo de ejecución. Los metadatos de ruta admiten las propiedades individuales mostradas anteriormente.

<a name="performance-and-discovery"></a>
## Rendimiento y descubrimiento

Laravel Head renderiza sugerencias de rendimiento, enlaces de paginación, alternativas por idioma y región, y descubrimiento de feeds:

```php
Head::preload(asset('fonts/inter.woff2'), as: 'font', crossorigin: true)
    ->prefetch(asset('images/next.webp'))
    ->preconnect('https://cdn.example.com')
    ->dnsPrefetch('https://analytics.example.com')
    ->paginate($posts)
    ->alternates([
        'en' => 'https://example.com/en/about',
        'fr' => 'https://example.com/fr/about',
        'x-default' => 'https://example.com/about',
    ])
    ->feed('/feed', title: 'Laravel RSS')
    ->feed('/feed.atom', type: 'atom', title: 'Laravel Atom');
```

Para archivos locales, `preloadAsset()` y `prefetchAsset()` resuelven la URL mediante la función auxiliar `asset()` y detectan el atributo `as` a partir de la extensión del archivo. Las precargas de fuentes incluyen automáticamente `crossorigin`, que la especificación de preload requiere incluso para fuentes del mismo origen:

```php
Head::preloadAsset('fonts/inter.woff2')
    ->prefetchAsset('images/next.webp');
```

```html
<link rel="preload" href="https://example.com/fonts/inter.woff2" as="font" crossorigin>
<link rel="prefetch" href="https://example.com/images/next.webp" as="image">
```

Puedes pasar `as` explícitamente para anular la detección. El método `preloadAsset` lanzará una excepción cuando el atributo `as` no pueda detectarse a partir de la extensión, porque los navegadores ignoran las precargas sin este atributo; el método `prefetchAsset` simplemente lo omitirá.

<a name="custom-tags"></a>
## Etiquetas personalizadas

Para etiquetas sin un método dedicado, usa `meta()` y `link()`:

```php
Head::meta('format-detection', 'telephone=no')
    ->meta('article:author', $post->author->name)
    ->link('search', '/opensearch.xml', [
        'type' => 'application/opensearchdescription+xml',
        'title' => 'Laravel Search',
    ])
    ->link('me', 'https://social.example.com/@laravel');
```

Puedes incluir una consulta de medio en una etiqueta meta cuando el navegador solo debe aplicar la etiqueta en condiciones coincidentes:

```php
use Laravel\Head\Enums\Media;

Head::meta('theme-color', '#ffffff', media: Media::Light)
    ->meta('theme-color', '#111827', media: Media::Dark);
```

El método `meta` usa el atributo `name` para las etiquetas meta normales. Para las claves que suelen usar el atributo `property`, como Open Graph (`og:`) o los metadatos de artículo (`article:`), el método cambia automáticamente:

```php
Head::meta('description', 'About Laravel')
    ->meta('og:title', 'About Laravel');
```

```html
<meta name="description" content="About Laravel">
<meta property="og:title" content="About Laravel">
```

Puedes pasar `property: true` o `property: false` para seleccionar explícitamente cualquiera de los dos atributos.

<a name="schemas"></a>
## Esquemas

Los constructores de esquemas integrados cubren los tipos comunes de JSON-LD:

```php
use Laravel\Head\Enums\OfferAvailability;
use Laravel\Head\Facades\Schema;

Head::schema(
    Schema::product()
        ->name($product->name)
        ->offers(
            Schema::offer()
                ->price($product->price)
                ->currency('USD')
                ->availability(OfferAvailability::InStock)
        )
);
```

Los métodos factory integrados son `article`, `blogPosting`, `product`, `offer`, `brand`, `breadcrumbs`, `faq`, `organization`, `person`, `webPage` y `webSite`. Los métodos factory desconocidos crean un objeto de esquema genérico, por lo que aún puedes expresar tipos personalizados de schema.org.

Cuando los datos de esquema JSON-LD no son válidos, Laravel Head lanza una excepción en entornos que no son de producción y registra una advertencia en producción.

<a name="breadcrumbs"></a>
### Migas de pan

Los elementos de las migas de pan pueden agregarse uno a uno o en bloque. Las posiciones se asignan automáticamente en el orden en que se agregan los elementos:

```php
Head::schema(
    Schema::breadcrumbs()->items([
        'Home' => route('home'),
        'Shop' => route('shop.index'),
        'Shoes' => route('shop.category', 'shoes'),
    ])
);
```

Puedes usar el método `item` para agregar un solo elemento de miga de pan:

```php
Schema::breadcrumbs()
    ->item('Home', route('home'))
    ->item('Shop', route('shop.index'));
```

<a name="faqs"></a>
### Preguntas frecuentes

Las entradas de preguntas frecuentes siguen el mismo patrón. Puedes agregarlas una a una usando el método `question` o en bloque usando el método `questions`:

```php
Head::schema(
    Schema::faq()->questions([
        'What is Laravel Head?' => 'A fluent API for managing the document head.',
        'Is it free?' => 'Yes, it is open source.',
    ])
);
```

<a name="custom-schemas"></a>
### Esquemas personalizados

Puedes registrar tipos de esquema personalizados explícitamente:

```php
use DateTimeInterface;
use Laravel\Head\Facades\Schema;
use Laravel\Head\Schema\SchemaObject;
use Laravel\Head\SchemaType;

#[SchemaType('JobPosting')]
class JobPosting extends SchemaObject
{
    public function title(string $title): static
    {
        return $this->set('title', $title);
    }

    public function datePosted(DateTimeInterface|string $date): static
    {
        return $this->date('datePosted', $date);
    }
}

Schema::register(JobPosting::class);

Head::schema(
    Schema::jobPosting()
        ->title('Senior Laravel Developer')
        ->datePosted(now())
);
```

<a name="rendering"></a>
## Renderizado

Laravel Head resuelve los metadatos de la página en etiquetas para la respuesta actual. La forma en que se renderizan estas etiquetas depende del stack de tu aplicación.

El renderizador HTML impulsa la directiva `@head` y los elementos renderizados que Laravel Head comparte con Inertia mediante la propiedad `head`. El renderizador de arreglos impulsa `Head::toArray()` para las aplicaciones que necesitan los metadatos resueltos como datos estructurados.

<a name="blade"></a>
### Blade

Renderiza las etiquetas acumuladas en el elemento `<head>` de tu diseño con la directiva `@head`:

```blade
<head>
    <meta charset="utf-8">
    @head
</head>
```

La directiva `@head` se renderiza de forma síncrona, por lo que debes definir los metadatos de la página antes de que se renderice el diseño.

<a name="livewire"></a>
### Livewire

Las aplicaciones de Livewire usan la misma directiva `@head` en el diseño de su documento:

```blade
<head>
    @head
</head>

<body>
    {{ $slot }}

    @livewireScripts
</body>
```

No se requiere configuración específica de Livewire. Los metadatos de Laravel Head se resuelven por solicitud y el mecanismo de resolución tiene ámbito de solicitud. Por lo tanto, cada visita con `wire:navigate` obtiene un documento nuevo cuya salida de `@head` refleja los metadatos de la ruta de destino. Las páginas visitadas usando `wire:navigate` reciben los metadatos de ruta, en tiempo de ejecución y de error adecuados sin requerir código de head a nivel de componente.

<a name="inertia"></a>
### Inertia

Usa la misma directiva `@head` en la plantilla raíz de Inertia, junto a los propios componentes de Inertia:

```blade
<html>
<head>
    <meta charset="utf-8">
    @head

    @viteReactRefresh
    @vite(['resources/css/app.css', 'resources/js/app.tsx'])
    <x-inertia::head />
</head>
<body>
    <x-inertia::app />
</body>
</html>
```

Cuando Inertia está instalado, Laravel Head comparte automáticamente el head gestionado por la página como un array de cadenas de elementos renderizados bajo una propiedad `head` en cada objeto de página:

```json
{
    "props": {
        "head": [
            "<title data-inertia=\"title\">Dashboard - Laravel</title>",
            "<meta data-inertia=\"description\" name=\"description\" content=\"Your application overview.\">"
        ]
    }
}
```

Habilita la opción `serverHead` de Inertia siempre que tu aplicación llame a `createInertiaApp()`. La opción está disponible en Inertia 3.5 y versiones posteriores:

```js
createInertiaApp({
    // ...
    serverHead: true,
});
```

Cada elemento gestionado por la página tiene una clave `data-inertia` estable. La directiva `@head` renderiza el documento inicial, después de lo cual Inertia adopta esos elementos y los mantiene sincronizados durante las visitas estándar, las [visitas instantáneas](https://inertiajs.com/docs/v3/the-basics/instant-visits) y la navegación hacia atrás y hacia adelante. Los elementos están presentes en la respuesta HTML inicial, por lo que los rastreadores y los bots de vista previa de enlaces pueden leerlos sin ejecutar JavaScript. No se requiere ningún componente `<Head>` del lado del cliente.

Esto funciona con o sin [renderizado del lado del servidor (SSR)](https://inertiajs.com/docs/v3/advanced/server-side-rendering). Si tu aplicación tiene un punto de entrada SSR separado, habilita `serverHead` también allí. Laravel Head elimina automáticamente los duplicados de los elementos gestionados por la página entre `@head` y `<x-inertia::head />`, independientemente de su orden, mientras conserva otros elementos de head producidos por el SSR de JavaScript.

> [!NOTE]
> Al agregar Laravel Head a una aplicación de Inertia existente, elimina cualquier callback de título de `resources/js/app.tsx` y `resources/js/ssr.tsx` para que Laravel Head pueda gestionar el título final del documento, y mueve las etiquetas gestionadas por el componente [`<Head>`](https://inertiajs.com/docs/v3/the-basics/title-and-meta) de Inertia a Laravel Head para que ambos nunca definan el mismo elemento.

La propiedad `head` se omite en las respuestas de recarga parcial, por lo que Inertia conserva el head de la última página completa. Las visitas instantáneas también conservan el head actual hasta que llega la respuesta en segundo plano. Si tu aplicación ya usa la propiedad `head`, cambia su nombre en un proveedor de servicios:

```php
use Laravel\Head\Facades\Head;

public function boot(): void
{
    Head::inertia(prop: '_head');
}
```

A continuación, apunta Inertia a la misma propiedad con `serverHead: '_head'`.

<a name="static-inertia-tags"></a>
#### Etiquetas estáticas de Inertia

La mayoría de las etiquetas deben estar en los valores predeterminados, los metadatos de ruta o los metadatos en tiempo de ejecución para que Laravel Head pueda resolver el valor correcto para cada página. Usa los globales de Inertia solo para etiquetas del documento renderizadas en la primera respuesta HTML y que Inertia deja sin cambios durante el resto de la sesión.

Regístralas en un proveedor de servicios con `Head::inertiaGlobals()`:

```php
use Laravel\Head\Facades\Head;
use Laravel\Head\HeadBuilder;

Head::inertiaGlobals(function (HeadBuilder $head) {
    $head
        ->viewport('width=device-width, initial-scale=1')
        ->colorScheme('light dark')
        ->icon('/favicon.svg', type: 'image/svg+xml')
        ->appleTouchIcon('/apple-touch-icon.png', sizes: '180x180')
        ->manifest('/site.webmanifest');
});
```

Los globales de Inertia se excluyen de la propiedad `head`, se renderizan sin atributos de propiedad `data-inertia` y nunca se actualizan después de la primera respuesta. Estos globales son adecuados para sugerencias estables del navegador, como el viewport, el esquema de color, los favicons, los iconos táctiles y los manifiestos. Si una etiqueta es específica para una página, relevante para SEO o puede ser anulada más adelante, colócala en su lugar en `defaults`, los metadatos de ruta o los metadatos en tiempo de ejecución.

Las aplicaciones que necesitan los metadatos resueltos como datos estructurados en lugar de etiquetas renderizadas pueden llamar a `Head::toArray()`. Los datos devueltos incluyen títulos, valores de Open Graph, esquemas JSON-LD y otros metadatos resueltos.
