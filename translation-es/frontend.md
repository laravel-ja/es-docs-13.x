# Frontend

- [Introducción](#introduction)
- [Uso de PHP](#using-php)
    - [PHP y Blade](#php-and-blade)
    - [Livewire](#livewire)
    - [Kits de inicio](#php-starter-kits)
- [Uso de React, Svelte o Vue](#using-react-svelte-or-vue)
    - [Inertia](#inertia)
    - [Kits de inicio](#inertia-starter-kits)
- [Agrupación de recursos](#bundling-assets)

<a name="introduction"></a>
## Introducción

Laravel es un framework de backend que proporciona todas las funciones que necesitas para crear aplicaciones web modernas, como [enrutamiento](/docs/{{version}}/routing), [validación](/docs/{{version}}/validation), [caché](/docs/{{version}}/cache), [colas](/docs/{{version}}/queues), [almacenamiento de archivos](/docs/{{version}}/filesystem) y más. Sin embargo, creemos que es importante ofrecer a los desarrolladores una experiencia full-stack atractiva, que incluya enfoques potentes para crear el frontend de tu aplicación.

Hay dos formas principales de abordar el desarrollo del frontend al crear una aplicación con Laravel, y la elección del enfoque depende de si prefieres crear tu frontend aprovechando PHP o usando frameworks de JavaScript como React, Svelte y Vue. A continuación analizaremos ambas opciones para que puedas tomar una decisión informada sobre el mejor enfoque para el desarrollo del frontend de tu aplicación.

<a name="using-php"></a>
## Uso de PHP

<a name="php-and-blade"></a>
### PHP y Blade

Anteriormente, la mayoría de las aplicaciones PHP renderizaban HTML en el navegador usando plantillas HTML simples intercaladas con sentencias `echo` de PHP que muestran los datos obtenidos de una base de datos durante la solicitud:

```blade
<div>
    <?php foreach ($users as $user): ?>
        Hello, <?php echo $user->name; ?> <br />
    <?php endforeach; ?>
</div>
```

En Laravel, este enfoque para renderizar HTML sigue siendo posible usando [vistas](/docs/{{version}}/views) y [Blade](/docs/{{version}}/blade). Blade es un lenguaje de plantillas extremadamente ligero que proporciona una sintaxis breve y práctica para mostrar datos, iterar sobre datos y más:

```blade
<div>
    @foreach ($users as $user)
        Hello, {{ $user->name }} <br />
    @endforeach
</div>
```

Al crear aplicaciones de esta forma, los envíos de formularios y otras interacciones con la página suelen recibir un documento HTML completamente nuevo desde el servidor y el navegador vuelve a renderizar toda la página. Incluso hoy, muchas aplicaciones pueden ser perfectamente adecuadas para construir sus frontends de esta manera usando plantillas Blade sencillas.

<a name="growing-expectations"></a>
#### Expectativas crecientes

Sin embargo, a medida que las expectativas de los usuarios respecto a las aplicaciones web han madurado, muchos desarrolladores han descubierto la necesidad de crear frontends más dinámicos con interacciones que se sientan más pulidas. En vista de ello, algunos desarrolladores eligen comenzar a crear el frontend de su aplicación usando frameworks de JavaScript como React, Svelte y Vue.

Otros, que prefieren seguir usando el lenguaje de backend con el que se sienten cómodos, han desarrollado soluciones que permiten crear interfaces de usuario de aplicaciones web modernas y, al mismo tiempo, seguir utilizando principalmente el lenguaje de backend de su elección. Por ejemplo, en el ecosistema de [Rails](https://rubyonrails.org/), esto ha impulsado la creación de bibliotecas como [Turbo](https://turbo.hotwired.dev/) [Hotwire](https://hotwired.dev/), y [Stimulus](https://stimulus.hotwired.dev/).

Dentro del ecosistema de Laravel, la necesidad de crear frontends modernos y dinámicos utilizando principalmente PHP ha dado lugar a la creación de [Laravel Livewire](https://livewire.laravel.com) y [Alpine.js](https://alpinejs.dev/).

<a name="livewire"></a>
### Livewire

[Laravel Livewire](https://livewire.laravel.com) es un framework para crear frontends impulsados por Laravel que se sienten dinámicos, modernos y vivos, igual que los frontends creados con frameworks modernos de JavaScript como React, Svelte y Vue.

Cuando uses Livewire, crearás "componentes" de Livewire que renderizan una parte discreta de tu UI y exponen métodos y datos que se pueden invocar e interactuar con ellos desde el frontend de tu aplicación. Por ejemplo, un componente sencillo de "Contador" podría verse así:

```php
<?php

use Livewire\Component;

new class extends Component
{
    public $count = 0;

    public function increment()
    {
        $this->count++;
    }
};
?>

<div>
    <button wire:click="increment">+</button>
    <h1>{{ $count }}</h1>
</div>

```

Como puedes ver, Livewire te permite escribir nuevos atributos HTML como `wire:click` que conectan el frontend y el backend de tu aplicación de Laravel. Además, puedes renderizar el estado actual de tu componente usando expresiones Blade sencillas.

Para muchos, Livewire ha revolucionado el desarrollo del frontend con Laravel, ya que les permite permanecer en la comodidad de Laravel mientras construyen aplicaciones web modernas y dinámicas. Por lo general, los desarrolladores que usan Livewire también utilizarán [Alpine.js](https://alpinejs.dev/) para "espolvorear" JavaScript sobre su frontend solo donde sea necesario, por ejemplo, para renderizar una ventana de diálogo.

Si eres nuevo en Laravel, te recomendamos familiarizarte con el uso básico de [vistas](/docs/{{version}}/views) y [Blade](/docs/{{version}}/blade). Luego, consulta la [documentación oficial de Laravel Livewire](https://livewire.laravel.com/docs) para aprender a llevar tu aplicación al siguiente nivel con componentes interactivos de Livewire.

<a name="php-starter-kits"></a>
### Kits de inicio

Si deseas crear tu frontend usando PHP y Livewire, puedes aprovechar nuestro [kit de inicio de Livewire](/docs/{{version}}/starter-kits) para impulsar el desarrollo de tu aplicación desde el principio.

<a name="using-react-svelte-or-vue"></a>
## Uso de React, Svelte o Vue

Aunque es posible crear frontends modernos usando Laravel y Livewire, muchos desarrolladores aún prefieren aprovechar la potencia de un framework de JavaScript como React, Svelte o Vue. Esto permite a los desarrolladores aprovechar el rico ecosistema de paquetes y herramientas de JavaScript disponibles a través de NPM.

Sin embargo, sin herramientas adicionales, combinar Laravel con React, Svelte o Vue nos dejaría necesitando resolver una variedad de problemas complicados, como el enrutamiento del lado del cliente, la hidratación de datos y la autenticación. El enrutamiento del lado del cliente suele simplificarse usando frameworks de React / Svelte / Vue con opiniones bien definidas como [Next](https://nextjs.org/) y [Nuxt](https://nuxt.com/); sin embargo, la hidratación de datos y la autenticación siguen siendo problemas complicados y engorrosos de resolver al combinar un framework de backend como Laravel con estos frameworks de frontend.

Además, los desarrolladores deben mantener dos repositorios de código separados, y a menudo necesitan coordinar el mantenimiento, las versiones y las implementaciones en ambos repositorios. Aunque estos problemas no son insuperables, no creemos que sea una forma productiva ni agradable de desarrollar aplicaciones.

<a name="inertia"></a>
### Inertia

Afortunadamente, Laravel ofrece lo mejor de ambos mundos. [Inertia](https://inertiajs.com) tiende un puente entre tu aplicación de Laravel y tu frontend moderno de React, Svelte o Vue, y te permite crear frontends modernos y completos usando React, Svelte o Vue aprovechando al mismo tiempo las rutas y los controladores de Laravel para el enrutamiento, la hidratación de datos y la autenticación — todo dentro de un único repositorio de código. Con este enfoque, puedes disfrutar de toda la potencia de Laravel y de React / Svelte / Vue sin limitar las capacidades de ninguna de las dos herramientas.

Después de instalar Inertia en tu aplicación de Laravel, escribirás rutas y controladores como de costumbre. Sin embargo, en lugar de devolver una plantilla Blade desde tu controlador, devolverás una página de Inertia:

```php
<?php

namespace App\Http\Controllers;

use App\Models\User;
use Inertia\Inertia;
use Inertia\Response;

class UserController extends Controller
{
    /**
     * Show the profile for a given user.
     */
    public function show(string $id): Response
    {
        return Inertia::render('users/show', [
            'user' => User::findOrFail($id)
        ]);
    }
}
```

Una página de Inertia corresponde a un componente de React, Svelte o Vue, que normalmente se almacena en el directorio `resources/js/pages` de tu aplicación. Los datos proporcionados a la página mediante el método `Inertia::render` se usarán para hidratar las "props" del componente de la página:

```jsx
import Layout from '@/layouts/authenticated';
import { Head } from '@inertiajs/react';

export default function Show({ user }) {
    return (
        <Layout>
            <Head title="Welcome" />
            <h1>Welcome</h1>
            <p>Hello {user.name}, welcome to Inertia.</p>
        </Layout>
    )
}
```

Como puedes ver, Inertia te permite aprovechar toda la potencia de React, Svelte o Vue al crear tu frontend, y al mismo tiempo proporciona un puente ligero entre tu backend impulsado por Laravel y tu frontend impulsado por JavaScript.

#### Renderizado del lado del servidor

Si te preocupa adentrarte en Inertia porque tu aplicación requiere renderizado del lado del servidor, no te preocupes. Inertia ofrece [compatibilidad con el renderizado del lado del servidor](https://inertiajs.com/server-side-rendering). Y, cuando despliegues tu aplicación a través de [Laravel Cloud](https://cloud.laravel.com) o [Laravel Forge](https://forge.laravel.com), te resultará muy sencillo asegurarte de que el proceso de renderizado del lado del servidor de Inertia siempre esté en ejecución.

<a name="inertia-starter-kits"></a>
### Kits de inicio

Si deseas crear tu frontend usando Inertia y React / Svelte / Vue, puedes aprovechar nuestros [kits de inicio de aplicaciones de React, Svelte o Vue](/docs/{{version}}/starter-kits) para impulsar el desarrollo de tu aplicación desde el principio. Todos estos kits de inicio crean la estructura del flujo de autenticación del backend y del frontend de tu aplicación usando Inertia, React / Svelte / Vue, [Tailwind](https://tailwindcss.com) y [Vite](https://vitejs.dev), para que puedas empezar a crear tu próxima gran idea.

<a name="bundling-assets"></a>
## Agrupación de recursos

Independientemente de si eliges desarrollar tu frontend usando Blade y Livewire o React / Svelte / Vue e Inertia, probablemente necesitarás agrupar el CSS de tu aplicación en recursos listos para producción. Por supuesto, si eliges crear el frontend de tu aplicación con React, Svelte o Vue, también necesitarás agrupar tus componentes en recursos de JavaScript listos para el navegador.

De forma predeterminada, Laravel utiliza [Vite](https://vitejs.dev) para agrupar tus recursos. Vite proporciona tiempos de compilación ultrarrápidos y un reemplazo de módulos en caliente (HMR) casi instantáneo durante el desarrollo local. En todas las aplicaciones nuevas de Laravel, incluidas las que usan nuestros [kits de inicio](/docs/{{version}}/starter-kits), encontrarás un archivo `vite.config.js` que carga nuestro ligero plugin de Laravel para Vite, que hace que usar Vite con aplicaciones de Laravel sea un placer.

La forma más rápida de empezar con Laravel y Vite es comenzar el desarrollo de tu aplicación usando [nuestros kits de inicio de aplicaciones](/docs/{{version}}/starter-kits), que impulsan tu aplicación proporcionando la estructura de autenticación del frontend y del backend.

> [!NOTE]
> Para obtener documentación más detallada sobre el uso de Vite con Laravel, consulta nuestra [documentación dedicada sobre la agrupación y compilación de tus recursos](/docs/{{version}}/vite).
