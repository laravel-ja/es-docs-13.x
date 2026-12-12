# Empaquetado de recursos (Vite)

- [Introducción](#introduction)
- [Instalación y configuración](#installation)
  - [Instalación de Node](#installing-node)
  - [Instalación de Vite y del plugin de Laravel](#installing-vite-and-laravel-plugin)
  - [Configuración de Vite](#configuring-vite)
  - [Carga de tus scripts y estilos](#loading-your-scripts-and-styles)
- [Ejecución de Vite](#running-vite)
- [Trabajo con JavaScript](#working-with-scripts)
  - [Aliases](#aliases)
  - [Vue](#vue)
  - [React](#react)
  - [Svelte](#svelte)
  - [Inertia](#inertia)
  - [Procesamiento de URL](#url-processing)
- [Trabajo con hojas de estilo](#working-with-stylesheets)
- [Trabajo con fuentes](#working-with-fonts)
  - [Proveedores de fuentes](#font-providers)
  - [Fuentes locales](#local-fonts)
  - [Opciones de fuentes](#font-options)
- [Trabajo con Blade y rutas](#working-with-blade-and-routes)
  - [Procesamiento de recursos estáticos con Vite](#blade-processing-static-assets)
  - [Actualización al guardar](#blade-refreshing-on-save)
  - [Aliases](#blade-aliases)
- [Precarga anticipada de recursos](#asset-prefetching)
- [URL base personalizadas](#custom-base-urls)
- [Variables de entorno](#environment-variables)
- [Desactivación de Vite en pruebas](#disabling-vite-in-tests)
- [Renderización del lado del servidor (SSR)](#ssr)
- [Atributos de las etiquetas script y style](#script-and-style-attributes)
  - [Nonce de la Content Security Policy (CSP)](#content-security-policy-csp-nonce)
  - [Integridad de subrecursos (SRI)](#subresource-integrity-sri)
  - [Atributos arbitrarios](#arbitrary-attributes)
- [Personalización avanzada](#advanced-customization)
  - [Uso compartido de recursos de origen cruzado (CORS) del servidor de desarrollo](#cors)
  - [Corrección de las URL del servidor de desarrollo](#correcting-dev-server-urls)

<a name="introduction"></a>
## Introducción

[Vite](https://vitejs.dev) es una herramienta moderna de compilación de frontend que proporciona un entorno de desarrollo extremadamente rápido y empaqueta tu código para producción. Al crear aplicaciones con Laravel, normalmente usarás Vite para empaquetar los archivos CSS y JavaScript de tu aplicación en recursos listos para producción.

Laravel se integra perfectamente con Vite al proporcionar un plugin oficial y una directiva de Blade para cargar tus recursos en desarrollo y en producción.

<a name="installation"></a>
## Instalación y configuración

> [!NOTE]
> La siguiente documentación explica cómo instalar y configurar manualmente el plugin de Laravel para Vite. Sin embargo, los [kits de inicio](/docs/{{version}}/starter-kits) de Laravel ya incluyen todo este andamiaje y son la forma más rápida de comenzar con Laravel y Vite.

<a name="installing-node"></a>
### Instalación de Node

Debes asegurarte de que Node.js (16+) y NPM estén instalados antes de ejecutar Vite y el plugin de Laravel:

```shell
node -v
npm -v
```

Puedes instalar fácilmente la última versión de Node y NPM usando instaladores gráficos sencillos desde [el sitio web oficial de Node](https://nodejs.org/en/download/). O bien, si estás usando [Laravel Sail](https://laravel.com/docs/{{version}}/sail), puedes invocar Node y NPM a través de Sail:

```shell
./vendor/bin/sail node -v
./vendor/bin/sail npm -v
```

<a name="installing-vite-and-laravel-plugin"></a>
### Instalación de Vite y del plugin de Laravel

En una instalación nueva de Laravel, encontrarás un archivo `package.json` en la raíz de la estructura de directorios de tu aplicación. El archivo `package.json` predeterminado ya incluye todo lo que necesitas para empezar a usar Vite y el plugin de Laravel. Puedes instalar las dependencias de frontend de tu aplicación mediante NPM:

```shell
npm install
```

<a name="configuring-vite"></a>
### Configuración de Vite

Vite se configura mediante un archivo `vite.config.js` en la raíz de tu proyecto. Puedes personalizar este archivo según tus necesidades y también puedes instalar cualquier otro plugin que requiera tu aplicación, como `@vitejs/plugin-react`, `@sveltejs/vite-plugin-svelte` o `@vitejs/plugin-vue`.

El plugin de Laravel para Vite requiere que especifiques los puntos de entrada de tu aplicación. Pueden ser archivos JavaScript o CSS e incluyen lenguajes preprocesados como TypeScript, JSX, TSX y Sass.

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel([
            'resources/css/app.css',
            'resources/js/app.js',
        ]),
    ],
});
```

Si estás creando una SPA, incluidas las aplicaciones creadas con Inertia, Vite funciona mejor sin puntos de entrada CSS:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel([
            'resources/css/app.css', // [tl! remove]
            'resources/js/app.js',
        ]),
    ],
});
```

En su lugar, debes importar tu CSS mediante JavaScript. Normalmente, esto se haría en el archivo `resources/js/app.js` de tu aplicación:

```js
import './bootstrap';
import '../css/app.css'; // [tl! add]
```

El plugin de Laravel también admite múltiples puntos de entrada y opciones de configuración avanzadas, como los [puntos de entrada SSR](#ssr).

<a name="working-with-a-secure-development-server"></a>
#### Trabajo con un servidor de desarrollo seguro

Si tu servidor web de desarrollo local sirve tu aplicación mediante HTTPS, es posible que tengas problemas para conectarte al servidor de desarrollo de Vite.

Si estás usando [Laravel Herd](https://herd.laravel.com) y has asegurado el sitio o estás usando [Laravel Valet](/docs/{{version}}/valet) y has ejecutado el [comando secure](/docs/{{version}}/valet#securing-sites) en tu aplicación, el plugin de Laravel para Vite detectará y usará automáticamente el certificado TLS generado por ti.

Si aseguraste el sitio usando un host que no coincide con el nombre del directorio de la aplicación, puedes especificar manualmente el host en el archivo `vite.config.js` de tu aplicación:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            detectTls: 'my-app.test', // [tl! add]
        }),
    ],
});
```

Al usar otro servidor web, debes generar un certificado de confianza y configurar Vite manualmente para que use los certificados generados:

```js
// ...
import fs from 'fs'; // [tl! add]

const host = 'my-app.test'; // [tl! add]

export default defineConfig({
    // ...
    server: { // [tl! add]
        host, // [tl! add]
        hmr: { host }, // [tl! add]
        https: { // [tl! add]
            key: fs.readFileSync(`/path/to/${host}.key`), // [tl! add]
            cert: fs.readFileSync(`/path/to/${host}.crt`), // [tl! add]
        }, // [tl! add]
    }, // [tl! add]
});
```

Si no puedes generar un certificado de confianza para tu sistema, puedes instalar y configurar el [plugin @vitejs/plugin-basic-ssl](https://github.com/vitejs/vite-plugin-basic-ssl). Al usar certificados no confiables, deberás aceptar la advertencia del certificado para el servidor de desarrollo de Vite en tu navegador siguiendo el enlace "Local" en tu consola cuando ejecutes el comando `npm run dev`.

<a name="configuring-hmr-in-sail-on-wsl2"></a>
#### Ejecución del servidor de desarrollo en Sail en WSL2

Al ejecutar el servidor de desarrollo de Vite dentro de [Laravel Sail](/docs/{{version}}/sail) en Windows Subsystem for Linux 2 (WSL2), debes agregar la siguiente configuración a tu archivo `vite.config.js` para asegurarte de que el navegador pueda comunicarse con el servidor de desarrollo:

```js
// ...

export default defineConfig({
    // ...
    server: { // [tl! add:start]
        hmr: {
            host: 'localhost',
        },
    }, // [tl! add:end]
});
```

Si tus cambios en los archivos no se reflejan en el navegador mientras el servidor de desarrollo está en ejecución, también es posible que debas configurar la [opción server.watch.usePolling](https://vitejs.dev/config/server-options.html#server-watch) de Vite.

<a name="loading-your-scripts-and-styles"></a>
### Carga de tus scripts y estilos

Con los puntos de entrada de Vite configurados, ahora puedes hacer referencia a ellos en una directiva de Blade `@vite()` que agregas al `<head>` de la plantilla raíz de tu aplicación:

```blade
<!DOCTYPE html>
<head>
    {{-- ... --}}

    @vite(['resources/css/app.css', 'resources/js/app.js'])
</head>
```

Si estás importando tu CSS mediante JavaScript, solo necesitas incluir el punto de entrada de JavaScript:

```blade
<!DOCTYPE html>
<head>
    {{-- ... --}}

    @vite('resources/js/app.js')
</head>
```

La directiva `@vite` detectará automáticamente el servidor de desarrollo de Vite e inyectará el cliente de Vite para habilitar el Hot Module Replacement. En modo de compilación, la directiva cargará tus recursos compilados y versionados, incluido cualquier CSS importado.

Si es necesario, también puedes especificar la ruta de compilación de tus recursos compilados al invocar la directiva `@vite`:

```blade
<!doctype html>
<head>
    {{-- Given build path is relative to public path. --}}

    @vite('resources/js/app.js', 'vendor/courier/build')
</head>
```

<a name="inline-assets"></a>
#### Recursos en línea

A veces puede ser necesario incluir el contenido sin procesar de los recursos en lugar de vincular a la URL versionada del recurso. Por ejemplo, es posible que necesites incluir el contenido del recurso directamente en tu página al pasar contenido HTML a un generador de PDF. Puedes mostrar el contenido de los recursos de Vite usando el método `content` proporcionado por la fachada `Vite`:

```blade
@use('Illuminate\Support\Facades\Vite')

<!doctype html>
<head>
    {{-- ... --}}

    <style>
        {!! Vite::content('resources/css/app.css') !!}
    </style>
    <script>
        {!! Vite::content('resources/js/app.js') !!}
    </script>
</head>
```

<a name="running-vite"></a>
## Ejecución de Vite

Hay dos formas de ejecutar Vite. Puedes ejecutar el servidor de desarrollo mediante el comando `dev`, lo cual es útil mientras desarrollas localmente. El servidor de desarrollo detectará automáticamente los cambios en tus archivos y los reflejará inmediatamente en cualquier ventana del navegador abierta.

O bien, ejecutar el comando `build` versionará y empaquetará los recursos de tu aplicación y los dejará listos para desplegarlos en producción:

```shell
# Run the Vite development server...
npm run dev

# Build and version the assets for production...
npm run build
```

Si estás ejecutando el servidor de desarrollo en [Sail](/docs/{{version}}/sail) en WSL2, es posible que necesites algunas opciones de [configuración adicional](#configuring-hmr-in-sail-on-wsl2).

<a name="working-with-scripts"></a>
## Trabajo con JavaScript

<a name="aliases"></a>
### Aliases

De forma predeterminada, el plugin de Laravel proporciona un alias común para ayudarte a empezar rápidamente e importar cómodamente los recursos de tu aplicación:

```js
{
    '@' => '/resources/js'
}
```

Puedes sobrescribir el alias `'@'` agregando el tuyo propio al archivo de configuración `vite.config.js`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel(['resources/ts/app.tsx']),
    ],
    resolve: {
        alias: {
            '@': '/resources/ts',
        },
    },
});
```

<a name="vue"></a>
### Vue

Si te gustaría crear tu frontend usando el framework [Vue](https://vuejs.org/), también deberás instalar el plugin `@vitejs/plugin-vue`:

```shell
npm install --save-dev @vitejs/plugin-vue
```

Luego puedes incluir el plugin en tu archivo de configuración `vite.config.js`. Hay algunas opciones adicionales que deberás usar al utilizar el plugin de Vue con Laravel:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import vue from '@vitejs/plugin-vue';

export default defineConfig({
    plugins: [
        laravel(['resources/js/app.js']),
        vue({
            template: {
                transformAssetUrls: {
                    // The Vue plugin will re-write asset URLs, when referenced
                    // in Single File Components, to point to the Laravel web
                    // server. Setting this to `null` allows the Laravel plugin
                    // to instead re-write asset URLs to point to the Vite
                    // server instead.
                    base: null,

                    // The Vue plugin will parse absolute URLs and treat them
                    // as absolute paths to files on disk. Setting this to
                    // `false` will leave absolute URLs un-touched so they can
                    // reference assets in the public directory as expected.
                    includeAbsolute: false,
                },
            },
        }),
    ],
});
```

> [!NOTE]
> Los [kits de inicio](/docs/{{version}}/starter-kits) de Laravel ya incluyen la configuración adecuada de Laravel, Vue y Vite. Estos kits de inicio ofrecen la forma más rápida de comenzar con Laravel, Vue y Vite.

<a name="react"></a>
### React

Si te gustaría crear tu frontend usando el framework [React](https://reactjs.org/), también deberás instalar el plugin `@vitejs/plugin-react`:

```shell
npm install --save-dev @vitejs/plugin-react
```

Luego puedes incluir el plugin en tu archivo de configuración `vite.config.js`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import react from '@vitejs/plugin-react';

export default defineConfig({
    plugins: [
        laravel(['resources/js/app.jsx']),
        react(),
    ],
});
```

Deberás asegurarte de que cualquier archivo que contenga JSX tenga una extensión `.jsx` o `.tsx`, recordando actualizar tu punto de entrada, si es necesario, como se [muestra arriba](#configuring-vite).

También deberás incluir la directiva de Blade adicional `@viteReactRefresh` junto a tu directiva `@vite` existente.

```blade
@viteReactRefresh
@vite('resources/js/app.jsx')
```

La directiva `@viteReactRefresh` debe invocarse antes que la directiva `@vite`.

> [!NOTE]
> Los [kits de inicio](/docs/{{version}}/starter-kits) de Laravel ya incluyen la configuración adecuada de Laravel, React y Vite. Estos kits de inicio ofrecen la forma más rápida de comenzar con Laravel, React y Vite.

<a name="svelte"></a>
### Svelte

Si te gustaría crear tu frontend usando el framework [Svelte](https://svelte.dev/), también deberás instalar el plugin `@sveltejs/vite-plugin-svelte`:

```shell
npm install --save-dev @sveltejs/vite-plugin-svelte
```

Luego puedes incluir el plugin en tu archivo de configuración `vite.config.js`.

```js
import { svelte } from '@sveltejs/vite-plugin-svelte';
import laravel from 'laravel-vite-plugin';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [
    laravel({
      input: ['resources/js/app.ts'],
      ssr: 'resources/js/ssr.ts',
      refresh: true,
    }),
    svelte(),
  ],
});
```

> [!NOTE]
> Los [kits de inicio](/docs/{{version}}/starter-kits) de Laravel ya incluyen la configuración adecuada de Laravel, Svelte y Vite. Estos kits de inicio ofrecen la forma más rápida de comenzar con Laravel, Svelte y Vite.

<a name="inertia"></a>
### Inertia

El plugin de Laravel para Vite proporciona una función conveniente `resolvePageComponent` para ayudarte a resolver los componentes de página de Inertia. A continuación se muestra un ejemplo del helper en uso con Vue 3; sin embargo, también puedes utilizar la función en otros frameworks como React o Svelte:

```js
import { createApp, h } from 'vue';
import { createInertiaApp } from '@inertiajs/vue3';
import { resolvePageComponent } from 'laravel-vite-plugin/inertia-helpers';

createInertiaApp({
  resolve: (name) => resolvePageComponent(`./Pages/${name}.vue`, import.meta.glob('./Pages/**/*.vue')),
  setup({ el, App, props, plugin }) {
    createApp({ render: () => h(App, props) })
      .use(plugin)
      .mount(el)
  },
});
```

Si estás usando la función de división de código de Vite con Inertia, recomendamos configurar la [precarga anticipada de recursos](#asset-prefetching).

> [!NOTE]
> Los [kits de inicio](/docs/{{version}}/starter-kits) de Laravel ya incluyen la configuración adecuada de Laravel, Inertia y Vite. Estos kits de inicio ofrecen la forma más rápida de comenzar con Laravel, Inertia y Vite.

<a name="url-processing"></a>
### Procesamiento de URL

Al usar Vite y hacer referencia a recursos en el HTML, CSS o JS de tu aplicación, hay un par de advertencias a tener en cuenta. Primero, si haces referencia a recursos con una ruta absoluta, Vite no incluirá el recurso en la compilación; por lo tanto, debes asegurarte de que el recurso esté disponible en tu directorio público. Debes evitar usar rutas absolutas al usar un [punto de entrada CSS dedicado](#configuring-vite) porque, durante el desarrollo, los navegadores intentarán cargar estas rutas desde el servidor de desarrollo de Vite, donde se aloja el CSS, en lugar de desde tu directorio público.

Al hacer referencia a rutas relativas de recursos, debes recordar que las rutas son relativas al archivo donde se hace referencia a ellas. Cualquier recurso al que se haga referencia mediante una ruta relativa será reescrito, versionado y empaquetado por Vite.

Considera la siguiente estructura del proyecto:

```text
public/
  taylor.png
resources/
  js/
    Pages/
      Welcome.vue
  images/
    abigail.png
```

El siguiente ejemplo muestra cómo Vite tratará las URL relativas y absolutas:

```html
<!-- This asset is not handled by Vite and will not be included in the build -->
<img src="/taylor.png">

<!-- This asset will be re-written, versioned, and bundled by Vite -->
<img src="../../images/abigail.png">
```

<a name="working-with-stylesheets"></a>
## Trabajo con hojas de estilo

> [!NOTE]
> Los [kits de inicio](/docs/{{version}}/starter-kits) de Laravel ya incluyen la configuración adecuada de Tailwind y Vite. O bien, si te gustaría usar Tailwind y Laravel sin utilizar uno de nuestros kits de inicio, consulta la [guía de instalación de Tailwind para Laravel](https://tailwindcss.com/docs/guides/laravel).

Todas las aplicaciones de Laravel ya incluyen Tailwind y un archivo `vite.config.js` configurado correctamente. Por lo tanto, solo necesitas iniciar el servidor de desarrollo de Vite o ejecutar el comando `dev` de Composer, que iniciará tanto el servidor de desarrollo de Laravel como el de Vite:

```shell
composer run dev
```

El CSS de tu aplicación puede ubicarse dentro del archivo `resources/css/app.css`.

<a name="working-with-fonts"></a>
## Trabajo con fuentes

El plugin de Laravel para Vite puede servir fuentes optimizadas y autohospedadas para tu aplicación. Cuando las fuentes están configuradas, el plugin resuelve los archivos de fuente solicitados, los emite como recursos de Vite, genera el CSS de las fuentes y escribe un manifiesto de fuentes que Blade puede consumir mediante la [directiva `@fonts`](/docs/{{version}}/blade#fonts).

Para configurar las fuentes, importa uno o más helpers de proveedores desde `laravel-vite-plugin/fonts` y agrégalos a la opción `fonts` del plugin de Laravel:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import { google } from 'laravel-vite-plugin/fonts';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            fonts: [
                google('Inter', {
                    alias: 'sans',
                    weights: [400, 500, 600, 700],
                    styles: ['normal', 'italic'],
                    subsets: ['latin'],
                    display: 'swap',
                    preload: [
                        { weight: 400 },
                        { weight: 700 },
                    ],
                    fallbacks: ['system-ui', 'sans-serif'],
                }),
            ],
        }),
    ],
});
```

En este ejemplo, la fuente `Inter` estará disponible a través del alias `sans`. El plugin generará una variable CSS `--font-sans` y una clase de utilidad `.font-sans` que aplica la pila de fuentes generada.

<a name="font-providers"></a>
### Proveedores de fuentes

El plugin de Laravel para Vite incluye helpers de proveedores para Google Fonts, Bunny Fonts, Fontsource y fuentes locales:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import { bunny, fontsource, google, local } from 'laravel-vite-plugin/fonts';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            fonts: [
                google('Inter', { alias: 'sans' }),
                bunny('Figtree', { alias: 'body' }),
                fontsource('JetBrains Mono', { alias: 'mono' }),
                local('Brand Sans', {
                    alias: 'brand',
                    src: 'resources/fonts/brand-sans',
                }),
            ],
        }),
    ],
});
```

El proveedor `fontsource` lee las fuentes desde un paquete Fontsource instalado. De forma predeterminada, el nombre del paquete se deriva de la familia de fuentes, como `@fontsource/jetbrains-mono`. Si tu aplicación usa un nombre de paquete diferente, puedes especificarlo usando la opción `package`.

<a name="local-fonts"></a>
### Fuentes locales

Al usar fuentes locales, la opción `src` puede apuntar a un solo archivo de fuente, un directorio o un patrón glob. El plugin descubrirá los archivos de fuente compatibles e inferirá su peso y estilo a partir de sus nombres de archivo:

```js
local('Brand Sans', {
    alias: 'brand',
    src: 'resources/fonts/brand-sans/*.woff2',
})
```

Si necesitas control total sobre las variantes disponibles, puedes definirlas explícitamente usando la opción `variants`:

```js
local('Brand Sans', {
    alias: 'brand',
    variants: [
        { src: 'resources/fonts/BrandSans-Regular.woff2', weight: 400 },
        { src: 'resources/fonts/BrandSans-Italic.woff2', weight: 400, style: 'italic' },
        { src: ['resources/fonts/BrandSans-Bold.woff2', 'resources/fonts/BrandSans-Bold.ttf'], weight: 700 },
    ],
})
```

<a name="font-options"></a>
### Opciones de fuentes

Según el proveedor, las definiciones de fuentes pueden aceptar varias opciones que te permiten personalizar el CSS de fuentes generado:

<div class="content-list" markdown="1">

- `alias` define el nombre utilizado por la directiva `@fonts` de Blade y de forma predeterminada es un slug de la familia de fuentes.
- `variable` define la variable CSS generada y de forma predeterminada es `--font-{alias}`.
- `weights` define los pesos de fuente remotos o de Fontsource que deben resolverse y de forma predeterminada es `[400]`.
- `styles` define los estilos de fuente remotos o de Fontsource que deben resolverse y de forma predeterminada es `['normal']`.
- `subsets` define los subconjuntos de fuentes remotos o de Fontsource que deben resolverse y de forma predeterminada es `['latin']`.
- `display` define el valor de `font-display` y de forma predeterminada es `swap`.
- `preload` controla qué variantes de fuente WOFF2 deben precargarse. Esta opción puede ser `true`, `false` o un arreglo de selectores `{ weight, style }`.
- `fallbacks` define fuentes alternativas adicionales que deben agregarse a la pila de fuentes generada.
- `optimizedFallbacks` intenta generar caras de fuente alternativas ajustadas en métricas usando el paquete opcional `fontaine` y de forma predeterminada es `true`.

</div>

Las alternativas optimizadas requieren el paquete `fontaine`, que no se instala de forma predeterminada. Si quieres que Laravel genere caras de fuente alternativas ajustadas en métricas, debes instalar `fontaine` como dependencia de desarrollo:

```shell
npm install --save-dev fontaine
```

Si `fontaine` no está instalado o no puede leer un archivo de fuente, Laravel omitirá la alternativa optimizada para esa fuente y seguirá usando cualquier fuente configurada mediante la opción `fallbacks`.

Las fuentes locales se resuelven desde las opciones `src` o `variants` descritas anteriormente en lugar de usar `weights`, `styles` y `subsets`.

<a name="working-with-blade-and-routes"></a>
## Trabajo con Blade y rutas

<a name="blade-processing-static-assets"></a>
### Procesamiento de recursos estáticos con Vite

Al hacer referencia a recursos en tu JavaScript o CSS, Vite los procesa y versiona automáticamente. Además, al crear aplicaciones basadas en Blade, Vite también puede procesar y versionar recursos estáticos a los que hagas referencia únicamente en plantillas Blade.

Sin embargo, para lograrlo, debes hacer que Vite conozca tus recursos especificándolos en la opción `assets` del plugin. Esta opción está pensada para archivos estáticos que quieras referenciar directamente con `Vite::asset`. Si quieres que Laravel genere el CSS de las fuentes y los enlaces de precarga, usa en su lugar la [opción `fonts`](#working-with-fonts).

Por ejemplo, si quieres procesar y versionar todas las imágenes almacenadas en `resources/images` y todas las fuentes almacenadas en `resources/fonts`, debes agregar lo siguiente a tu configuración de Vite:

```js
laravel({
    input: 'resources/js/app.js',
    assets: ['resources/images/**', 'resources/fonts/**'],
})
```

Estos recursos ahora serán procesados por Vite al ejecutar `npm run build`. Luego puedes referenciar estos recursos en plantillas Blade usando el método `Vite::asset`, que devolverá la URL versionada de un recurso dado:

```blade
<img src="{{ Vite::asset('resources/images/logo.png') }}">
```

> [!NOTE]
> Antes de la versión 3 del plugin de Laravel para Vite, los recursos estáticos tenían que importarse en el punto de entrada de tu aplicación usando `import.meta.glob`. La opción `assets` se introdujo debido a cambios en Vite 8.

<a name="blade-refreshing-on-save"></a>
### Actualización al guardar

Cuando tu aplicación se crea usando renderización tradicional del lado del servidor con Blade, Vite puede mejorar tu flujo de trabajo de desarrollo actualizando automáticamente el navegador cuando hagas cambios en los archivos de vista de tu aplicación. Para empezar, simplemente puedes especificar la opción `refresh` como `true`.

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            refresh: true,
        }),
    ],
});
```

Cuando la opción `refresh` es `true`, guardar archivos en los siguientes directorios activará que el navegador realice una actualización completa de la página mientras ejecutas `npm run dev`:

- `app/Livewire/**`
- `app/View/Components/**`
- `lang/**`
- `resources/lang/**`
- `resources/views/**`
- `routes/**`

Observar el directorio `routes/**` es útil si estás utilizando [Ziggy](https://github.com/tighten/ziggy) para generar enlaces de rutas dentro del frontend de tu aplicación.

Si estas rutas predeterminadas no se adaptan a tus necesidades, puedes especificar tu propia lista de rutas para observar:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            refresh: ['resources/views/**'],
        }),
    ],
});
```

Internamente, el plugin de Laravel para Vite utiliza el paquete [vite-plugin-full-reload](https://github.com/ElMassimo/vite-plugin-full-reload), que ofrece algunas opciones de configuración avanzadas para ajustar el comportamiento de esta función. Si necesitas este nivel de personalización, puedes proporcionar una definición `config`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            refresh: [{
                paths: ['path/to/watch/**'],
                config: { delay: 300 }
            }],
        }),
    ],
});
```

<a name="blade-aliases"></a>
### Aliases

Es común en las aplicaciones JavaScript [crear alias](#aliases) para directorios a los que se hace referencia regularmente. Pero también puedes crear alias para usar en Blade usando el método `macro` en la clase `Illuminate\Support\Facades\Vite`. Normalmente, "macros" deberían definirse dentro del método `boot` de un [proveedor de servicios](/docs/{{version}}/providers):

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Vite::macro('image', fn (string $asset) => $this->asset("resources/images/{$asset}"));
}
```

Una vez definida una macro, se puede invocar dentro de tus plantillas. Por ejemplo, podemos usar la macro `image` definida anteriormente para referenciar un recurso ubicado en `resources/images/logo.png`:

```blade
<img src="{{ Vite::image('logo.png') }}" alt="Laravel Logo">
```

<a name="asset-prefetching"></a>
## Precarga anticipada de recursos

Al crear una SPA usando la función de división de código de Vite, los recursos requeridos se obtienen en cada navegación de página. Este comportamiento puede provocar un retraso en la renderización de la interfaz de usuario. Si esto es un problema para el framework de frontend de tu elección, Laravel ofrece la posibilidad de precargar anticipadamente los recursos JavaScript y CSS de tu aplicación al cargar la página inicial.

Puedes instruir a Laravel para que precargue anticipadamente tus recursos invocando el método `Vite::prefetch` en el método `boot` de un [proveedor de servicios](/docs/{{version}}/providers):

```php
<?php

namespace App\Providers;

use Illuminate\Support\Facades\Vite;
use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     */
    public function register(): void
    {
        // ...
    }

    /**
     * Bootstrap any application services.
     */
    public function boot(): void
    {
        Vite::prefetch(concurrency: 3);
    }
}
```

En el ejemplo anterior, los recursos se precargarán anticipadamente con un máximo de `3` descargas simultáneas en cada carga de página. Puedes modificar la concurrencia para adaptarla a las necesidades de tu aplicación o especificar ningún límite de concurrencia si la aplicación debería descargar todos los recursos a la vez:

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Vite::prefetch();
}
```

De forma predeterminada, la precarga anticipada comenzará cuando se dispare el [evento _load_ de la página](https://developer.mozilla.org/en-US/docs/Web/API/Window/load_event). Si te gustaría personalizar cuándo comienza la precarga anticipada, puedes especificar un evento para el que Vite escuchará:

```php
/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Vite::prefetch(event: 'vite:prefetch');
}
```

Dado el código anterior, la precarga anticipada ahora comenzará cuando despaches manualmente el evento `vite:prefetch` en el objeto `window`. Por ejemplo, podrías hacer que la precarga anticipada comience tres segundos después de cargar la página:

```html
<script>
    addEventListener('load', () => setTimeout(() => {
        dispatchEvent(new Event('vite:prefetch'))
    }, 3000))
</script>
```

<a name="custom-base-urls"></a>
## URL base personalizadas

Si tus recursos compilados por Vite se despliegan en un dominio separado de tu aplicación, como a través de una CDN, debes especificar la variable de entorno `ASSET_URL` dentro del archivo `.env` de tu aplicación:

```env
ASSET_URL=https://cdn.example.com
```

Después de configurar la URL del recurso, todas las URL reescritas a tus recursos tendrán como prefijo el valor configurado:

```text
https://cdn.example.com/build/assets/app.9dce8d17.js
```

Recuerda que [las URL absolutas no son reescritas por Vite](#url-processing), por lo que no tendrán prefijo.

<a name="environment-variables"></a>
## Variables de entorno

Puedes inyectar variables de entorno en tu JavaScript prefijándolas con `VITE_` en el archivo `.env` de tu aplicación:

```env
VITE_SENTRY_DSN_PUBLIC=http://example.com
```

Puedes acceder a las variables de entorno inyectadas mediante el objeto `import.meta.env`:

```js
import.meta.env.VITE_SENTRY_DSN_PUBLIC
```

<a name="disabling-vite-in-tests"></a>
## Desactivación de Vite en pruebas

La integración de Vite de Laravel intentará resolver tus recursos mientras se ejecutan tus pruebas, lo que requiere que ejecutes el servidor de desarrollo de Vite o compiles tus recursos.

Si prefieres simular Vite durante las pruebas, puedes llamar al método `withoutVite`, que está disponible para cualquier prueba que extienda la clase `TestCase` de Laravel:

```php tab=Pest
test('without vite example', function () {
    $this->withoutVite();

    // ...
});
```

```php tab=PHPUnit
use Tests\TestCase;

class ExampleTest extends TestCase
{
    public function test_without_vite_example(): void
    {
        $this->withoutVite();

        // ...
    }
}
```

Si te gustaría desactivar Vite para todas las pruebas, puedes llamar al método `withoutVite` desde el método `setUp` en tu clase base `TestCase`:

```php
<?php

namespace Tests;

use Illuminate\Foundation\Testing\TestCase as BaseTestCase;

abstract class TestCase extends BaseTestCase
{
    protected function setUp(): void// [tl! add:start]
    {
        parent::setUp();

        $this->withoutVite();
    }// [tl! add:end]
}
```

<a name="ssr"></a>
## Renderización del lado del servidor (SSR)

El plugin de Laravel para Vite hace que configurar la renderización del lado del servidor con Vite sea sencillo. Para empezar, crea un punto de entrada SSR en `resources/js/ssr.js` y especifica el punto de entrada pasando una opción de configuración al plugin de Laravel:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            ssr: 'resources/js/ssr.js',
        }),
    ],
});
```

Para asegurarte de no olvidar recompilar el punto de entrada SSR, recomendamos ampliar el script "build" en el `package.json` de tu aplicación para crear tu compilación SSR:

```json
"scripts": {
     "dev": "vite",
     "build": "vite build" // [tl! remove]
     "build": "vite build && vite build --ssr" // [tl! add]
}
```

Luego, para compilar e iniciar el servidor SSR, puedes ejecutar los siguientes comandos:

```shell
npm run build
node bootstrap/ssr/ssr.js
```

Si estás usando [SSR con Inertia](https://inertiajs.com/server-side-rendering), en su lugar puedes usar el comando de Artisan `inertia:start-ssr` para iniciar el servidor SSR:

```shell
php artisan inertia:start-ssr
```

> [!NOTE]
> Los [kits de inicio](/docs/{{version}}/starter-kits) de Laravel ya incluyen la configuración adecuada de Laravel, Inertia SSR y Vite. Estos kits de inicio ofrecen la forma más rápida de comenzar con Laravel, Inertia SSR y Vite.

<a name="script-and-style-attributes"></a>
## Atributos de las etiquetas script y style

<a name="content-security-policy-csp-nonce"></a>
### Nonce de la Content Security Policy (CSP)

Si deseas incluir un [atributo nonce](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/nonce) en tus etiquetas script y style como parte de tu [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP), puedes generar o especificar un nonce usando el método `useCspNonce` dentro de un [middleware](/docs/{{version}}/middleware) personalizado:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Vite;
use Symfony\Component\HttpFoundation\Response;

class AddContentSecurityPolicyHeaders
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        Vite::useCspNonce();

        return $next($request)->withHeaders([
            'Content-Security-Policy' => "script-src 'nonce-".Vite::cspNonce()."'",
        ]);
    }
}
```

Después de invocar el método `useCspNonce`, Laravel incluirá automáticamente los atributos `nonce` en todas las etiquetas script y style generadas.

Si necesitas especificar el nonce en otro lugar, incluida la [directiva `@route` de Ziggy](https://github.com/tighten/ziggy#using-routes-with-a-content-security-policy) incluida con los [kits de inicio](/docs/{{version}}/starter-kits) de Laravel, puedes recuperarlo usando el método `cspNonce`:

```blade
@routes(nonce: Vite::cspNonce())
```

Si ya tienes un nonce que te gustaría que Laravel use, puedes pasar el nonce al método `useCspNonce`:

```php
Vite::useCspNonce($nonce);
```

<a name="subresource-integrity-sri"></a>
### Integridad de subrecursos (SRI)

Si el manifiesto de Vite incluye hashes `integrity` para tus recursos, Laravel agregará automáticamente el atributo `integrity` a cualquier etiqueta script y style que genere para aplicar [Subresource Integrity](https://developer.mozilla.org/en-US/docs/Web/Security/Subresource_Integrity). De forma predeterminada, Vite no incluye el hash `integrity` en su manifiesto, pero puedes habilitarlo instalando el plugin de NPM [vite-plugin-manifest-sri](https://www.npmjs.com/package/vite-plugin-manifest-sri):

```shell
npm install --save-dev vite-plugin-manifest-sri
```

Luego puedes habilitar este plugin en tu archivo `vite.config.js`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import manifestSRI from 'vite-plugin-manifest-sri';// [tl! add]

export default defineConfig({
    plugins: [
        laravel({
            // ...
        }),
        manifestSRI(),// [tl! add]
    ],
});
```

Si es necesario, también puedes personalizar la clave del manifiesto donde se encuentra el hash de integridad:

```php
use Illuminate\Support\Facades\Vite;

Vite::useIntegrityKey('custom-integrity-key');
```

Si te gustaría desactivar esta detección automática por completo, puedes pasar `false` al método `useIntegrityKey`:

```php
Vite::useIntegrityKey(false);
```

<a name="arbitrary-attributes"></a>
### Atributos arbitrarios

Si necesitas incluir atributos adicionales en tus etiquetas script y style, como el atributo [data-turbo-track](https://turbo.hotwired.dev/handbook/drive#reloading-when-assets-change), puedes especificarlos mediante los métodos `useScriptTagAttributes` y `useStyleTagAttributes`. Normalmente, estos métodos deberían invocarse desde un [proveedor de servicios](/docs/{{version}}/providers):

```php
use Illuminate\Support\Facades\Vite;

Vite::useScriptTagAttributes([
    'data-turbo-track' => 'reload', // Specify a value for the attribute...
    'async' => true, // Specify an attribute without a value...
    'integrity' => false, // Exclude an attribute that would otherwise be included...
]);

Vite::useStyleTagAttributes([
    'data-turbo-track' => 'reload',
]);
```

Si necesitas agregar atributos condicionalmente, puedes pasar una devolución de llamada que recibirá la ruta de origen del recurso, su URL, su fragmento del manifiesto y el manifiesto completo:

```php
use Illuminate\Support\Facades\Vite;

Vite::useScriptTagAttributes(fn (string $src, string $url, array|null $chunk, array|null $manifest) => [
    'data-turbo-track' => $src === 'resources/js/app.js' ? 'reload' : false,
]);

Vite::useStyleTagAttributes(fn (string $src, string $url, array|null $chunk, array|null $manifest) => [
    'data-turbo-track' => $chunk && $chunk['isEntry'] ? 'reload' : false,
]);
```

> [!WARNING]
> Los argumentos `$chunk` y `$manifest` serán `null` mientras el servidor de desarrollo de Vite esté en ejecución.

<a name="advanced-customization"></a>
## Personalización avanzada

De forma predeterminada, el plugin de Laravel para Vite utiliza convenciones sensatas que deberían funcionar para la mayoría de las aplicaciones; sin embargo, a veces es posible que necesites personalizar el comportamiento de Vite. Para habilitar opciones de personalización adicionales, ofrecemos los siguientes métodos y opciones que pueden utilizarse en lugar de la directiva de Blade `@vite`:

```blade
<!doctype html>
<head>
    {{-- ... --}}

    {{
        Vite::useHotFile(storage_path('vite.hot')) // Customize the "hot" file...
            ->useBuildDirectory('bundle') // Customize the build directory...
            ->useManifestFilename('assets.json') // Customize the manifest filename...
            ->withEntryPoints(['resources/js/app.js']) // Specify the entry points...
            ->createAssetPathsUsing(function (string $path, ?bool $secure) { // Customize the backend path generation for built assets...
                return "https://cdn.example.com/{$path}";
            })
    }}
</head>
```

Dentro del archivo `vite.config.js`, luego debes especificar la misma configuración:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            hotFile: 'storage/vite.hot', // Customize the "hot" file...
            buildDirectory: 'bundle', // Customize the build directory...
            input: ['resources/js/app.js'], // Specify the entry points...
        }),
    ],
    build: {
      manifest: 'assets.json', // Customize the manifest filename...
    },
});
```

<a name="cors"></a>
### Uso compartido de recursos de origen cruzado (CORS) del servidor de desarrollo

Si estás experimentando problemas de Cross-Origin Resource Sharing (CORS) en el navegador al obtener recursos desde el servidor de desarrollo de Vite, es posible que necesites conceder acceso a tu origen personalizado al servidor de desarrollo. Vite combinado con el plugin de Laravel permite los siguientes orígenes sin ninguna configuración adicional:

- `::1`
- `127.0.0.1`
- `localhost`
- `*.test`
- `*.localhost`
- `APP_URL` en el `.env` del proyecto

La forma más sencilla de permitir un origen personalizado para tu proyecto es asegurarte de que la variable de entorno `APP_URL` de tu aplicación coincida con el origen que estás visitando en tu navegador. Por ejemplo, si estás visitando `https://my-app.laravel`, debes actualizar tu `.env` para que coincida:

```env
APP_URL=https://my-app.laravel
```

Si necesitas un control más detallado sobre los orígenes, como admitir múltiples orígenes, debes utilizar la [configuración CORS integrada, completa y flexible del servidor de Vite](https://vite.dev/config/server-options.html#server-cors). Por ejemplo, puedes especificar múltiples orígenes en la opción de configuración `server.cors.origin` en el archivo `vite.config.js` del proyecto:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            refresh: true,
        }),
    ],
    server: {  // [tl! add]
        cors: {  // [tl! add]
            origin: [  // [tl! add]
                'https://backend.laravel',  // [tl! add]
                'http://admin.laravel:8566',  // [tl! add]
            ],  // [tl! add]
        },  // [tl! add]
    },  // [tl! add]
});
```

También puedes incluir patrones regex, lo que puede ser útil si te gustaría permitir todos los orígenes para un dominio de nivel superior dado, como `*.laravel`:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: 'resources/js/app.js',
            refresh: true,
        }),
    ],
    server: {  // [tl! add]
        cors: {  // [tl! add]
            origin: [ // [tl! add]
                // Supports: SCHEME://DOMAIN.laravel[:PORT] [tl! add]
                /^https?:\/\/.*\.laravel(:\d+)?$/, //[tl! add]
            ], // [tl! add]
        }, // [tl! add]
    }, // [tl! add]
});
```

<a name="correcting-dev-server-urls"></a>
### Corrección de las URL del servidor de desarrollo

Algunos plugins dentro del ecosistema de Vite suponen que las URL que comienzan con una barra diagonal siempre apuntarán al servidor de desarrollo de Vite. Sin embargo, debido a la naturaleza de la integración con Laravel, este no es el caso.

Por ejemplo, el plugin `vite-imagetools` genera URL como las siguientes mientras Vite sirve tus recursos:

```html
<img src="/@imagetools/f0b2f404b13f052c604e632f2fb60381bf61a520">
```

El plugin `vite-imagetools` espera que Vite intercepte la URL de salida y que el plugin pueda entonces manejar todas las URL que comienzan con `/@imagetools`. Si estás usando plugins que esperan este comportamiento, deberás corregir las URL manualmente. Puedes hacerlo en tu archivo `vite.config.js` usando la opción `transformOnServe`.

En este ejemplo en particular, antepondremos la URL del servidor de desarrollo a todas las apariciones de `/@imagetools` dentro del código generado:

```js
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';
import { imagetools } from 'vite-imagetools';

export default defineConfig({
    plugins: [
        laravel({
            // ...
            transformOnServe: (code, devServerUrl) => code.replaceAll('/@imagetools', devServerUrl+'/@imagetools'),
        }),
        imagetools(),
    ],
});
```

Ahora, mientras Vite sirve los recursos, generará URL que apuntan al servidor de desarrollo de Vite:

```html
- <img src="/@imagetools/f0b2f404b13f052c604e632f2fb60381bf61a520"><!-- [tl! remove] -->
+ <img src="http://[::1]:5173/@imagetools/f0b2f404b13f052c604e632f2fb60381bf61a520"><!-- [tl! add] -->
```
