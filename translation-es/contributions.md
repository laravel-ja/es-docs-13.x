# Guía de contribución

- [Informes de error](#bug-reports)
- [Preguntas de soporte](#support-questions)
- [¿Qué rama?](#which-branch)
- [Archivos compilados](#compiled-assets)
- [Contribuciones generadas por IA](#ai-generated-contributions)
- [Vulnerabilidades de seguridad](#security-vulnerabilities)
- [Estilo de codificación](#coding-style)
    - [PHPDoc](#phpdoc)
    - [StyleCI](#styleci)
- [Código de conducta](#code-of-conduct)

<a name="bug-reports"></a>
## Informes de error

Para fomentar una colaboración activa, Laravel recomienda encarecidamente las solicitudes de incorporación de cambios (pull requests) que resuelvan problemas, no los issues de GitHub. Los issues de GitHub están deshabilitados en la mayoría de nuestros paquetes oficiales.

Si descubre un problema, cree una solicitud de incorporación de cambios (pull request) que lo resuelva. Su solicitud de incorporación de cambios debe contener un título y una descripción clara del problema y su solución. También debe incluir la mayor cantidad posible de información relevante y un ejemplo de código que demuestre el problema. El objetivo de una solicitud de incorporación de cambios es facilitarle —a usted y a los demás— comprender el problema y verificar la solución.

Si no sabe cómo corregir el problema, describa el issue a un agente de codificación y utilícelo para intentar crear una solicitud de incorporación de cambios (pull request).

Las solicitudes de incorporación de cambios (pull requests) solo se revisarán cuando estén marcadas como "ready for review" (no en el estado "draft") y se hayan superado todas las pruebas de las nuevas características. Las solicitudes de incorporación de cambios (pull requests) que sigan inactivas en estado "draft" se cerrarán después de unos días.

El código fuente de Laravel se gestiona en GitHub, y hay repositorios para cada uno de los proyectos de Laravel:

<div class="content-list" markdown="1">

- [Laravel AI SDK](https://github.com/laravel/ai)
- [Laravel Application](https://github.com/laravel/laravel)
- [Laravel Art](https://github.com/laravel/art)
- [Laravel Boost](https://github.com/laravel/boost)
- [Laravel Documentation](https://github.com/laravel/docs)
- [Laravel Dusk](https://github.com/laravel/dusk)
- [Laravel Cashier Stripe](https://github.com/laravel/cashier)
- [Laravel Cashier Paddle](https://github.com/laravel/cashier-paddle)
- [Laravel Echo](https://github.com/laravel/echo)
- [Laravel Envoy](https://github.com/laravel/envoy)
- [Laravel Folio](https://github.com/laravel/folio)
- [Laravel Framework](https://github.com/laravel/framework)
- [Laravel Horizon](https://github.com/laravel/horizon)
- [Laravel Passport](https://github.com/laravel/passport)
- [Laravel Pennant](https://github.com/laravel/pennant)
- [Laravel Pint](https://github.com/laravel/pint)
- [Laravel Prompts](https://github.com/laravel/prompts)
- [Laravel Reverb](https://github.com/laravel/reverb)
- [Laravel Sail](https://github.com/laravel/sail)
- [Laravel Sanctum](https://github.com/laravel/sanctum)
- [Laravel Scout](https://github.com/laravel/scout)
- [Laravel Socialite](https://github.com/laravel/socialite)
- [Laravel Telescope](https://github.com/laravel/telescope)
- [Laravel Starter Kits (Maestro)](https://github.com/laravel/maestro)

</div>

<a name="support-questions"></a>
## Preguntas de soporte

Los sistemas de seguimiento de incidencias de GitHub de Laravel no están pensados para proporcionar ayuda o soporte de Laravel. En su lugar, utilice uno de los siguientes canales:

<div class="content-list" markdown="1">

- [GitHub Discussions](https://github.com/laravel/framework/discussions)
- [Laracasts Forums](https://laracasts.com/discuss)
- [Laravel.io Forums](https://laravel.io/forum)
- [StackOverflow](https://stackoverflow.com/questions/tagged/laravel)
- [Larachat](https://larachat.co)
- [IRC](https://web.libera.chat/?nick=artisan&channels=#laravel)

</div>

<a name="which-branch"></a>
## ¿Qué rama?

**Todas** las correcciones de errores deben enviarse a la versión más reciente que admite correcciones de errores (actualmente `13.x`). Las correcciones de errores **nunca** deben enviarse a la rama `master` a menos que corrijan características que existan solo en la próxima versión.

Las características **menores** que sean **totalmente compatibles con versiones anteriores a la versión actual** pueden enviarse a la rama estable más reciente (actualmente `13.x`).

Las nuevas características **mayores** o las características con cambios incompatibles siempre deben enviarse a la rama `master`, que contiene la próxima versión.

<a name="compiled-assets"></a>
## Archivos compilados

Si envía un cambio que afectará a un archivo compilado, como la mayoría de los archivos de `resources/css` o `resources/js` del repositorio `laravel/laravel`, no incluya los archivos compilados en el commit. Debido a su gran tamaño, un mantenedor no puede revisarlos de forma realista. Esto podría aprovecharse como una forma de inyectar código malicioso en Laravel. Para evitarlo de manera defensiva, todos los archivos compilados serán generados e incluidos en el repositorio por los mantenedores de Laravel.

<a name="ai-generated-contributions"></a>
## Contribuciones generadas por IA

Agradecemos todas las solicitudes de incorporación de cambios (pull requests) que se envían a Laravel. Sin embargo, no se aceptan contribuciones sustanciales generadas principalmente por IA que no hayan sido revisadas y evaluadas cuidadosamente por una persona.

Si decide utilizar herramientas de IA para ayudar con contribuciones grandes o complejas al framework, el código resultante **debe** ser revisado, probado y comprendido minuciosamente por usted antes de enviarlo.

Las descripciones de las solicitudes de incorporación de cambios (pull requests) **deben** ser escritas íntegramente por el colaborador. Las solicitudes de incorporación de cambios (pull requests) con descripciones generadas por IA se cerrarán.

**No se tolerará la apertura masiva de issues o solicitudes de incorporación de cambios (pull requests) totalmente generadas por IA.** Dichas solicitudes de incorporación de cambios (pull requests) se cerrarán sin revisión, y el usuario que contribuye puede perder el acceso al repositorio.

Recomendamos a los colaboradores familiarizarse con el código existente, involucrarse en la comunidad y enviar solicitudes de incorporación de cambios (pull requests) que reflejen su comprensión del problema que resuelven y una reflexión cuidadosa al respecto.

<a name="security-vulnerabilities"></a>
## Vulnerabilidades de seguridad

Si descubre una vulnerabilidad de seguridad en Laravel, envíe un correo electrónico a nuestro equipo de seguridad en <a href="mailto:security@laravel.com">security@laravel.com</a>. Todas las vulnerabilidades de seguridad serán atendidas con prontitud.

<a name="coding-style"></a>
## Estilo de codificación

Laravel sigue el estándar de codificación [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md) y el estándar de carga automática [PSR-4](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md).

<a name="phpdoc"></a>
### PHPDoc

A continuación se muestra un ejemplo de un bloque de documentación válido de Laravel. Tenga en cuenta que la etiqueta `@param` va seguida de dos espacios, el tipo del argumento, dos espacios más y, finalmente, el nombre de la variable:

```php
/**
 * Register a binding with the container.
 *
 * @param  string|array  $abstract
 * @param  \Closure|string|null  $concrete
 * @param  bool  $shared
 * @return void
 *
 * @throws \Exception
 */
public function bind($abstract, $concrete = null, $shared = false)
{
    // ...
}
```

Cuando los atributos `@param` o `@return` son redundantes debido al uso de tipos nativos, se pueden eliminar:

```php
/**
 * Execute the job.
 * [tl! remove]
 * @return void [tl! remove]
 */
public function handle(AudioProcessor $processor): void
{
    // ...
}
```

Sin embargo, cuando el tipo nativo es genérico, indique el tipo genérico mediante los atributos `@param` o `@return`:

```php
/**
 * Get the attachments for the message.
 * [tl! add]
 * @return array<int, \Illuminate\Mail\Mailables\Attachment> [tl! add]
 */
public function attachments(): array
{
    return [
        Attachment::fromStorage('/path/to/file'),
    ];
}
```

<a name="styleci"></a>
### StyleCI

¡No se preocupe si su estilo de código no es perfecto! [StyleCI](https://styleci.io/) fusionará automáticamente cualquier corrección de estilo en el repositorio de Laravel después de que se fusionen las solicitudes de incorporación de cambios (pull requests). Esto nos permite centrarnos en el contenido de la contribución y no en el estilo del código.

<a name="code-of-conduct"></a>
## Código de conducta

El código de conducta de Laravel se deriva del código de conducta de Ruby. Cualquier infracción del código de conducta puede notificarse a Taylor Otwell (taylor@laravel.com):

<div class="content-list" markdown="1">

- Los participantes serán tolerantes con los puntos de vista opuestos.
- Los participantes deben garantizar que su lenguaje y sus acciones estén libres de ataques personales y comentarios personales despectivos.
- Al interpretar las palabras y acciones de los demás, los participantes siempre deben asumir buenas intenciones.
- El comportamiento que razonablemente pueda considerarse acoso no será tolerado.

</div>
