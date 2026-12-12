# Laravel Pint

- [Introducción](#introduction)
- [Instalación](#installation)
- [Ejecución de Pint](#running-pint)
- [Configuración de Pint](#configuring-pint)
    - [Preajustes](#presets)
    - [Reglas](#rules)
    - [Exclusión de archivos / carpetas](#excluding-files-or-folders)
- [Integración continua](#continuous-integration)
    - [GitHub Actions](#running-tests-on-github-actions)

<a name="introduction"></a>
## Introducción

[Laravel Pint](https://github.com/laravel/pint) es un corrector de estilo de código PHP con opinión definida para minimalistas. Pint se basa en [PHP CS Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer) y facilita mantener un estilo de código limpio y coherente.

Pint se instala automáticamente con todas las aplicaciones nuevas de Laravel, por lo que puedes empezar a usarlo de inmediato. De forma predeterminada, Pint no requiere ninguna configuración y corregirá los problemas de estilo de código en tu código siguiendo el estilo de codificación con opinión definida de Laravel.

<a name="installation"></a>
## Instalación

Pint se incluye en las versiones recientes del framework Laravel, por lo que normalmente no es necesaria la instalación. Sin embargo, en aplicaciones más antiguas, puedes instalar Laravel Pint con Composer:

```shell
composer require laravel/pint --dev
```

<a name="running-pint"></a>
## Ejecución de Pint

Puedes indicar a Pint que corrija los problemas de estilo de código invocando el binario `pint` disponible en el directorio `vendor/bin` de tu proyecto:

```shell
./vendor/bin/pint
```

Si deseas que Pint se ejecute en modo paralelo (experimental) para mejorar el rendimiento, puedes usar la opción `--parallel`:

```shell
./vendor/bin/pint --parallel
```

El modo paralelo también te permite especificar el número máximo de procesos que se ejecutarán mediante la opción `--max-processes`. Si no se proporciona esta opción, Pint utilizará todos los núcleos disponibles en tu máquina:

```shell
./vendor/bin/pint --parallel --max-processes=4
```

También puedes ejecutar Pint en archivos o directorios específicos:

```shell
./vendor/bin/pint app/Models

./vendor/bin/pint app/Models/User.php
```

De forma predeterminada, Pint no formatea las plantillas Blade. Si deseas formatear también tus archivos `.blade.php`, puedes usar la opción `--blade`, que activa la regla [`Pint/laravel_blade`](#laravel-blade) para la ejecución actual sin modificar tu archivo `pint.json`:

```shell
./vendor/bin/pint --blade
```

Pint mostrará una lista exhaustiva de todos los archivos que actualiza. Puedes ver aún más detalles sobre los cambios de Pint proporcionando la opción `-v` al invocarlo:

```shell
./vendor/bin/pint -v
```

Si deseas que Pint simplemente inspeccione tu código en busca de errores de estilo sin cambiar realmente los archivos, puedes usar la opción `--test`. Pint devolverá un código de salida distinto de cero si se encuentra algún error de estilo de código:

```shell
./vendor/bin/pint --test
```

Si deseas que Pint solo modifique los archivos que, según Git, difieren de la rama proporcionada, puedes usar la opción `--diff=[branch]`. Esto puede utilizarse de manera eficaz en tu entorno de CI (como GitHub Actions) para ahorrar tiempo inspeccionando solo los archivos nuevos o modificados:

```shell
./vendor/bin/pint --diff=main
```

Si deseas que Pint solo modifique los archivos que tienen cambios no confirmados según Git, puedes usar la opción `--dirty`:

```shell
./vendor/bin/pint --dirty
```

Si deseas que Pint corrija cualquier archivo con errores de estilo de código, pero que también salga con un código de salida distinto de cero si se corrigió algún error, puedes usar la opción `--repair`:

```shell
./vendor/bin/pint --repair
```

<a name="configuring-pint"></a>
## Configuración de Pint

Como se mencionó anteriormente, Pint no requiere ninguna configuración. Sin embargo, si deseas personalizar los preajustes, las reglas o las carpetas inspeccionadas, puedes hacerlo creando un archivo `pint.json` en el directorio raíz de tu proyecto:

```json
{
    "preset": "laravel"
}
```

Además, si deseas usar un `pint.json` de un directorio específico, puedes proporcionar la opción `--config` al invocar Pint:

```shell
./vendor/bin/pint --config vendor/my-company/coding-style/pint.json
```

<a name="presets"></a>
### Preajustes

Los preajustes definen un conjunto de reglas que pueden utilizarse para corregir los problemas de estilo de código en tu código. De forma predeterminada, Pint usa el preajuste `laravel`, que corrige los problemas siguiendo el estilo de codificación con opinión definida de Laravel. Sin embargo, puedes especificar un preajuste diferente proporcionando la opción `--preset` a Pint:

```shell
./vendor/bin/pint --preset psr12
```

Si lo deseas, también puedes establecer el preajuste en el archivo `pint.json` de tu proyecto:

```json
{
    "preset": "psr12"
}
```

Los preajustes que admite actualmente Pint son: `laravel`, `per`, `psr12`, `symfony` y `empty`.

<a name="rules"></a>
### Reglas

Las reglas son directrices de estilo que Pint utilizará para corregir los problemas de estilo de código en tu código. Como se mencionó anteriormente, los preajustes son grupos predefinidos de reglas que deberían ser perfectos para la mayoría de los proyectos PHP, por lo que normalmente no necesitarás preocuparte por las reglas individuales que contienen.

Sin embargo, si lo deseas, puedes activar o desactivar reglas específicas en tu archivo `pint.json` o usar el preajuste `empty` y definir las reglas desde cero:

```json
{
    "preset": "laravel",
    "rules": {
        "simplified_null_return": true,
        "array_indentation": false,
        "new_with_parentheses": {
            "anonymous_class": true,
            "named_class": true
        }
    }
}
```

Pint se basa en [PHP CS Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer). Por lo tanto, puedes usar cualquiera de sus reglas para corregir los problemas de estilo de código en tu proyecto: [PHP CS Fixer Configurator](https://mlocati.github.io/php-cs-fixer-configurator).

<a name="custom-rules"></a>
#### Reglas personalizadas

Además de las reglas de PHP CS Fixer, Pint proporciona reglas personalizadas con el prefijo `Pint/`. Estas reglas no están activadas de forma predeterminada, pero puedes activarlas en tu archivo `pint.json`.

<a name="laravel-blade"></a>
##### `Pint/laravel_blade`

Esta regla formatea tus plantillas Blade, aplicando una sangría, un espaciado y un formato de atributos coherentes a tus archivos `.blade.php`. De forma predeterminada, Pint no formatea los archivos Blade, por lo que debes activar esta regla en tu archivo `pint.json` si deseas usarla:

```json
{
    "preset": "laravel",
    "rules": {
        "Pint/laravel_blade": true
    }
}
```

Una vez activada, Pint formateará tus plantillas Blade además de tus archivos PHP cada vez que se ejecute:

```shell
./vendor/bin/pint
```

Alternativamente, si deseas activar esta regla para una sola ejecución sin modificar tu archivo `pint.json`, puedes usar la opción `--blade`:

```shell
./vendor/bin/pint --blade
```

Internamente, esta regla utiliza [Prettier](https://prettier.io) junto con los complementos `prettier-plugin-blade` y `prettier-plugin-tailwindcss`, por lo que [Node.js](https://nodejs.org) debe estar instalado en tu máquina. La primera vez que ejecutes Pint con esta regla activada, Pint detectará cualquier dependencia de Prettier que falte y te pedirá que la instales.

> [!NOTE]
> Esta regla omite automáticamente los archivos que normalmente dependen de su propio formato, como las directrices de [Laravel Boost](https://github.com/laravel/boost) y las vistas de correo electrónico ubicadas en los directorios `resources/views/emails` y `resources/views/mail`.

<a name="phpdoc-type-annotations-only"></a>
##### `Pint/phpdoc_type_annotations_only`

Esta regla elimina todos los comentarios y la prosa de los bloques de documentación de tu código, conservando solo las líneas que contienen anotaciones `@` como `@param`, `@return`, `@var`, `@phpstan-type`, etc:

```php
/**
 * Get the posts for the user. [tl! remove]
 * [tl! remove]
 * @return HasMany<Post, $this>
 */
public function posts(): HasMany
```

Los comentarios de una línea y los comentarios de bloque sin anotaciones `@` se eliminan por completo. Si deseas conservar un comentario específico, puedes anteponerle `@note`, `@warning` o `@todo`:

```php
// @note This comment will be preserved.
```

Para activar esta regla, añádela a tu archivo `pint.json`:

```json
{
    "preset": "laravel",
    "rules": {
        "Pint/phpdoc_type_annotations_only": true
    }
}
```

> [!NOTE]
> Esta regla omite automáticamente los archivos del directorio `config`, ya que los archivos de configuración suelen depender de los comentarios para su documentación.

<a name="excluding-files-or-folders"></a>
### Exclusión de archivos / carpetas

De forma predeterminada, Pint inspeccionará todos los archivos `.php` de tu proyecto excepto los del directorio `vendor`. Si deseas excluir más carpetas, puedes hacerlo con la opción de configuración `exclude`:

```json
{
    "exclude": [
        "my-specific/folder"
    ]
}
```

Si deseas excluir todos los archivos que contengan un patrón de nombre determinado, puedes hacerlo con la opción de configuración `notName`:

```json
{
    "notName": [
        "*-my-file.php"
    ]
}
```

Si deseas excluir un archivo proporcionando una ruta exacta al archivo, puedes hacerlo con la opción de configuración `notPath`:

```json
{
    "notPath": [
        "path/to/excluded-file.php"
    ]
}
```

<a name="continuous-integration"></a>
## Integración continua

<a name="running-tests-on-github-actions"></a>
### GitHub Actions

Para automatizar el linting de tu proyecto con Laravel Pint, puedes configurar [GitHub Actions](https://github.com/features/actions) para que ejecute Pint cada vez que se envíe código nuevo a GitHub. Primero, asegúrate de conceder los permisos de "Read and write permissions" a los flujos de trabajo en GitHub en **Settings > Actions > General > Workflow permissions**. Luego, crea un archivo `.github/workflows/lint.yml` con el siguiente contenido:

```yaml
name: Fix Code Style

on: [push]

jobs:
  lint:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: true
      matrix:
        php: [8.4]

    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Setup PHP
        uses: shivammathur/setup-php@v2
        with:
          php-version: ${{ matrix.php }}
          tools: pint

      - name: Run Pint
        run: pint

      - name: Commit linted files
        uses: stefanzweifel/git-auto-commit-action@v6
```
