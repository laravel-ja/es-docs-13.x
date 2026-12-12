# Laravel Mix

- [Introducción](#introduction)

<a name="introduction"></a>
## Introducción

> [!WARNING]
> Laravel Mix es un paquete heredado que ya no se mantiene activamente. [Vite](/docs/{{version}}/vite) puede usarse como una alternativa moderna.

[Laravel Mix](https://github.com/laravel-mix/laravel-mix), un paquete desarrollado por Jeffrey Way, creador de [Laracasts](https://laracasts.com), ofrece una API fluida para definir pasos de compilación de [webpack](https://webpack.js.org) para tu aplicación Laravel utilizando varios preprocesadores comunes de CSS y JavaScript.

En otras palabras, Mix facilita enormemente compilar y minificar los archivos CSS y JavaScript de tu aplicación. Mediante un sencillo encadenamiento de métodos, puedes definir con fluidez tu pipeline de activos. Por ejemplo:

```js
mix.js('resources/js/app.js', 'public/js')
    .postCss('resources/css/app.css', 'public/css');
```

Si alguna vez te ha resultado confuso y abrumador empezar con webpack y la compilación de recursos, te encantará Laravel Mix. Sin embargo, no es obligatorio utilizarlo al desarrollar tu aplicación; puedes usar libremente cualquier herramienta de canalización de recursos que desees, o incluso ninguna.

> [!NOTE]
> Vite ha reemplazado a Laravel Mix en las nuevas instalaciones de Laravel. Para ver la documentación de Mix, visita el sitio web oficial de [Laravel Mix](https://laravel-mix.com/). Si deseas cambiar a Vite, consulta nuestra [guía de migración a Vite](https://github.com/laravel/vite-plugin/blob/main/UPGRADE.md#migrating-from-laravel-mix-to-vite).
