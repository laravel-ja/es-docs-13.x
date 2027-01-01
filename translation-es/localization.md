# Localización

- [Introducción](#introduction)
    - [Publicación de los archivos de idioma](#publishing-the-language-files)
    - [Configuración regional](#configuring-the-locale)
    - [Idioma de pluralización](#pluralization-language)
- [Definición de cadenas de traducción](#defining-translation-strings)
    - [Uso de claves cortas](#using-short-keys)
    - [Uso de cadenas de traducción como claves](#using-translation-strings-as-keys)
- [Recuperación de cadenas de traducción](#retrieving-translation-strings)
    - [Reemplazo de parámetros en cadenas de traducción](#replacing-parameters-in-translation-strings)
    - [Pluralización](#pluralization)
- [Sobrescritura de archivos de idioma de paquetes](#overriding-package-language-files)

<a name="introduction"></a>
## Introducción

> [!NOTE]
> De forma predeterminada, el esqueleto de la aplicación de Laravel no incluye el directorio `lang`. Si se desean personalizar los archivos de idioma de Laravel, se pueden publicar mediante el comando Artisan `lang:publish`.

Las funciones de localización de Laravel proporcionan una forma práctica de recuperar cadenas en varios idiomas, lo que permite admitir fácilmente varios idiomas dentro de la aplicación.

Laravel proporciona dos formas de administrar las cadenas de traducción. Primero, las cadenas de idioma se pueden almacenar en archivos dentro del directorio `lang` de la aplicación. Dentro de este directorio puede haber subdirectorios para cada idioma admitido por la aplicación. Este es el enfoque que utiliza Laravel para administrar las cadenas de traducción de funciones integradas de Laravel, como los mensajes de error de validación:

```text
/lang
    /en
        messages.php
    /es
        messages.php
```

O bien, las cadenas de traducción se pueden definir dentro de archivos JSON que se colocan dentro del directorio `lang`. Con este enfoque, cada idioma admitido por la aplicación tendría un archivo JSON correspondiente dentro de este directorio. Este enfoque se recomienda para aplicaciones que tienen una gran cantidad de cadenas traducibles:

```text
/lang
    en.json
    es.json
```

En esta documentación se analiza cada enfoque para administrar las cadenas de traducción.

<a name="publishing-the-language-files"></a>
### Publicación de los archivos de idioma

De forma predeterminada, el esqueleto de la aplicación de Laravel no incluye el directorio `lang`. Si se desean personalizar los archivos de idioma de Laravel o crear archivos propios, se debe generar el directorio `lang` mediante el comando de Artisan `lang:publish`. El comando `lang:publish` creará el directorio `lang` en la aplicación y publicará el conjunto predeterminado de archivos de idioma que usa Laravel:

```shell
php artisan lang:publish
```

<a name="configuring-the-locale"></a>
### Configuración regional

El idioma predeterminado de la aplicación se almacena en la opción de configuración `locale` del archivo de configuración `config/app.php`, que normalmente se establece mediante la variable de entorno `APP_LOCALE`. Este valor se puede modificar libremente para adaptarlo a las necesidades de la aplicación.

También se puede configurar un "idioma de reserva", que se utilizará cuando el idioma predeterminado no contenga una determinada cadena de traducción. Al igual que el idioma predeterminado, el idioma de reserva también se configura en el archivo de configuración `config/app.php`, y su valor normalmente se establece mediante la variable de entorno `APP_FALLBACK_LOCALE`.

El idioma predeterminado para una sola solicitud HTTP se puede modificar en tiempo de ejecución mediante el método `setLocale` proporcionado por la fachada `App`:

```php
use Illuminate\Support\Facades\App;

Route::get('/greeting/{locale}', function (string $locale) {
    if (! in_array($locale, ['en', 'es', 'fr'])) {
        abort(400);
    }

    App::setLocale($locale);

    // ...
});
```

<a name="determining-the-current-locale"></a>
#### Determinar la configuración regional actual

Los métodos `currentLocale` e `isLocale` de la fachada `App` se pueden utilizar para determinar la configuración regional actual o comprobar si la configuración regional tiene un valor determinado:

```php
use Illuminate\Support\Facades\App;

$locale = App::currentLocale();

if (App::isLocale('en')) {
    // ...
}
```

<a name="pluralization-language"></a>
### Idioma de pluralización

<style>
.code-list-no-flex-break code {
    display: contents !important;
}
</style>

<div class="code-list-no-flex-break">

Se puede indicar al "pluralizador" de Laravel, que Eloquent y otras partes del framework utilizan para convertir cadenas en singular en cadenas en plural, que utilice un idioma distinto del inglés. Esto se puede lograr invocando el método `useLanguage` dentro del método `boot` de uno de los proveedores de servicios de la aplicación. Los idiomas admitidos actualmente por el pluralizador son: `french`, `norwegian-bokmal`, `portuguese`, `spanish` y `turkish`:

</div>

```php
use Illuminate\Support\Pluralizer;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Pluralizer::useLanguage('spanish');

    // ...
}
```

> [!WARNING]
> Si se personaliza el idioma del pluralizador, se deben definir explícitamente los [nombres de tabla](/docs/{{version}}/eloquent#table-names) del modelo de Eloquent.

<a name="defining-translation-strings"></a>
## Definición de cadenas de traducción

<a name="using-short-keys"></a>
### Uso de claves cortas

Normalmente, las cadenas de traducción se almacenan en archivos dentro del directorio `lang`. Dentro de este directorio debe haber un subdirectorio para cada idioma admitido por la aplicación. Este es el enfoque que utiliza Laravel para administrar las cadenas de traducción de funciones integradas de Laravel, como los mensajes de error de validación:

```text
/lang
    /en
        messages.php
    /es
        messages.php
```

Todos los archivos de idioma devuelven un arreglo de cadenas con claves. Por ejemplo:

```php
<?php

// lang/en/messages.php

return [
    'welcome' => 'Welcome to our application!',
];
```

> [!WARNING]
> Para los idiomas que difieren por territorio, los directorios de idioma se deben nombrar según la norma ISO 15897. Por ejemplo, "en_GB" se debe usar para el inglés británico en lugar de "en-gb".

<a name="using-translation-strings-as-keys"></a>
### Uso de cadenas de traducción como claves

Para aplicaciones con una gran cantidad de cadenas traducibles, definir cada cadena con una "clave corta" puede resultar confuso al hacer referencia a las claves en las vistas, y resulta engorroso inventar continuamente claves para cada cadena de traducción admitida por la aplicación.

Por este motivo, Laravel también proporciona compatibilidad para definir cadenas de traducción utilizando como clave la traducción "predeterminada" de la cadena. Los archivos de idioma que utilizan cadenas de traducción como claves se almacenan como archivos JSON en el directorio `lang`. Por ejemplo, si la aplicación tiene una traducción al español, se debe crear un archivo `lang/es.json`:

```json
{
    "I love programming.": "Me encanta programar."
}
```

#### Conflictos entre claves y archivos

No se deben definir claves de cadenas de traducción que entren en conflicto con otros nombres de archivo de traducción. Por ejemplo, traducir `__('Action')` para la configuración regional "NL" mientras existe un archivo `nl/action.php` pero no existe un archivo `nl.json` hará que el traductor devuelva todo el contenido de `nl/action.php`.

<a name="retrieving-translation-strings"></a>
## Recuperación de cadenas de traducción

Las cadenas de traducción se pueden recuperar de los archivos de idioma mediante la función auxiliar `__`. Si se utilizan "claves cortas" para definir las cadenas de traducción, se deben pasar el archivo que contiene la clave y la propia clave a la función `__` utilizando la sintaxis de "puntos". Por ejemplo, se puede recuperar la cadena de traducción `welcome` del archivo de idioma `lang/en/messages.php`:

```php
echo __('messages.welcome');
```

Si la cadena de traducción especificada no existe, la función `__` devolverá la clave de la cadena de traducción. Así, utilizando el ejemplo anterior, la función `__` devolvería `messages.welcome` si la cadena de traducción no existiera.

Si se utilizan las [cadenas de traducción predeterminadas como claves de traducción](#using-translation-strings-as-keys), se debe pasar la traducción predeterminada de la cadena a la función `__`;

```php
echo __('I love programming.');
```

Nuevamente, si la cadena de traducción no existe, la función `__` devolverá la clave de la cadena de traducción que se le haya pasado.

Si se utiliza el [motor de plantillas Blade](/docs/{{version}}/blade), se puede usar la sintaxis de salida `{{ }}` para mostrar la cadena de traducción:

```blade
{{ __('messages.welcome') }}
```

<a name="replacing-parameters-in-translation-strings"></a>
### Reemplazo de parámetros en cadenas de traducción

Si se desea, se pueden definir marcadores de posición en las cadenas de traducción. Todos los marcadores de posición llevan el prefijo `:`. Por ejemplo, se puede definir un mensaje de bienvenida con un nombre de marcador de posición:

```php
'welcome' => 'Welcome, :name',
```

Para reemplazar los marcadores de posición al recuperar una cadena de traducción, se puede pasar un arreglo de reemplazos como segundo argumento a la función `__`:

```php
echo __('messages.welcome', ['name' => 'dayle']);
```

Si el marcador de posición contiene todas las letras en mayúscula, o solo tiene la primera letra en mayúscula, el valor traducido se escribirá en mayúscula en consecuencia:

```php
'welcome' => 'Welcome, :NAME', // Welcome, DAYLE
'goodbye' => 'Goodbye, :Name', // Goodbye, Dayle
```

> [!WARNING]
> La función `__` no escapa la cadena de traducción ni sus valores de reemplazo. Al mostrar una cadena de traducción en una plantilla Blade, se debe usar la sintaxis de eco `{{ }}` para que la salida se escape. Las directivas Blade `@lang` y `@choice` muestran la cadena de traducción sin escaparla, como la sintaxis `{!! !!}`, por lo que se deben escapar manualmente los valores de reemplazo proporcionados por el usuario: `@lang('messages.welcome', ['name' => e($user->name)])`.

<a name="object-replacement-formatting"></a>
#### Formato de reemplazo de objetos

Si se intenta proporcionar un objeto como marcador de posición de traducción, se invocará el método `__toString` del objeto. El método [__toString](https://www.php.net/manual/en/language.oop5.magic.php#object.tostring) es uno de los "métodos mágicos" integrados de PHP. Sin embargo, a veces no se tiene control sobre el método `__toString` de una clase determinada, como cuando la clase con la que se interactúa pertenece a una biblioteca de terceros.

En estos casos, Laravel permite registrar un formateador personalizado para ese tipo de objeto en particular. Para lograrlo, se debe invocar el método `stringable` del traductor. El método `stringable` acepta un closure, que debe declarar el tipo de objeto responsable de formatear. Normalmente, el método `stringable` se debe invocar dentro del método `boot` de la clase `AppServiceProvider` de la aplicación:

```php
use Illuminate\Support\Facades\Lang;
use Money\Money;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Lang::stringable(function (Money $money) {
        return $money->formatTo('en_GB');
    });
}
```

<a name="pluralization"></a>
### Pluralización

La pluralización es un problema complejo, ya que los distintos idiomas tienen diversas reglas complejas de pluralización; sin embargo, Laravel puede ayudar a traducir las cadenas de forma diferente según las reglas de pluralización que se definan. Utilizando un carácter `|`, se pueden distinguir las formas en singular y en plural de una cadena:

```php
'apples' => 'There is one apple|There are many apples',
```

Por supuesto, la pluralización también se admite al utilizar [cadenas de traducción como claves](#using-translation-strings-as-keys):

```json
{
    "There is one apple|There are many apples": "Hay una manzana|Hay muchas manzanas"
}
```

Incluso se pueden crear reglas de pluralización más complejas que especifiquen cadenas de traducción para varios rangos de valores:

```php
'apples' => '{0} There are none|[1,19] There are some|[20,*] There are many',
```

Después de definir una cadena de traducción con opciones de pluralización, se puede utilizar la función `trans_choice` para recuperar la cadena correspondiente a un "conteo" determinado. En este ejemplo, como el conteo es mayor que uno, se devuelve la forma en plural de la cadena de traducción:

```php
echo trans_choice('messages.apples', 10);
```

También se pueden definir atributos de marcador de posición en las cadenas de pluralización. Estos marcadores de posición se pueden reemplazar pasando una matriz como tercer argumento a la función `trans_choice`:

```php
'minutes_ago' => '{1} :value minute ago|[2,*] :value minutes ago',

echo trans_choice('time.minutes_ago', 5, ['value' => 5]);
```

Si se desea mostrar el valor entero que se pasó a la función `trans_choice`, se puede utilizar el marcador de posición integrado `:count`:

```php
'apples' => '{0} There are none|{1} There is one|[2,*] There are :count',
```

<a name="overriding-package-language-files"></a>
## Sobrescritura de archivos de idioma de paquetes

Algunos paquetes pueden incluir sus propios archivos de idioma. En lugar de modificar los archivos principales del paquete para ajustar estas líneas, se pueden sobrescribir colocando archivos en el directorio `lang/vendor/{package}/{locale}`.

Así, por ejemplo, si se necesita sobrescribir las cadenas de traducción al inglés en `messages.php` para un paquete llamado `skyrim/hearthfire`, se debe colocar un archivo de idioma en: `lang/vendor/hearthfire/en/messages.php`. Dentro de este archivo solo se deben definir las cadenas de traducción que se deseen sobrescribir. Las cadenas de traducción que no se sobrescriban seguirán cargándose desde los archivos de idioma originales del paquete.
