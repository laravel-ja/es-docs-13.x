# Kits de inicio

- [Introducción](#introduction)
- [Crear una aplicación con un kit de inicio](#creating-an-application)
- [Kits de inicio disponibles](#available-starter-kits)
    - [React](#react)
    - [Svelte](#svelte)
    - [Vue](#vue)
    - [Livewire](#livewire)
    - [Agent Kit](#agent-kit)
- [Personalización del kit de inicio](#starter-kit-customization)
    - [React](#react-customization)
    - [Svelte](#svelte-customization)
    - [Vue](#vue-customization)
    - [Livewire](#livewire-customization)
- [Autenticación](#authentication)
    - [Habilitación y deshabilitación de funciones](#enabling-and-disabling-features)
    - [Personalización de la creación de usuarios y el restablecimiento de contraseña](#customizing-actions)
    - [Autenticación en dos factores](#two-factor-authentication)
    - [Claves de acceso](#passkeys)
    - [Limitación de tasa](#rate-limiting)
- [Equipos](#teams)
- [Autenticación con WorkOS AuthKit](#workos)
    - [Configuración de su kit de inicio de WorkOS](#configuring-your-workos-starter-kit)
- [Inertia SSR](#inertia-ssr)
- [Kits de inicio mantenidos por la comunidad](#community-maintained-starter-kits)
- [Preguntas frecuentes](#faqs)

<a name="introduction"></a>
## Introducción

Para ayudarle a empezar rápidamente a construir su nueva aplicación de Laravel, nos complace ofrecerle [kits de inicio de aplicaciones](https://laravel.com/starter-kits). Estos kits de inicio le permiten empezar rápidamente a construir su próxima aplicación de Laravel e incluyen las rutas, los controladores y las vistas que necesita para registrar y autenticar a los usuarios de su aplicación. Los kits de inicio utilizan [Laravel Fortify](/docs/{{version}}/fortify) para ofrecer la autenticación.

Aunque puede utilizar estos kits de inicio, no son obligatorios. Puede construir su propia aplicación desde cero instalando simplemente una copia nueva de Laravel. En cualquier caso, ¡sabemos que construirá algo increíble!

<a name="creating-an-application"></a>
## Creación de una aplicación con un kit de inicio

Para crear una nueva aplicación de Laravel utilizando uno de nuestros kits de inicio, primero debe [instalar PHP y la CLI de Laravel](/docs/{{version}}/installation#installing-php). Si ya tiene PHP y Composer instalados, puede instalar la CLI de Laravel directamente:

```shell tab=macOS / Linux
curl -fsSL https://laravel.com/install.sh | sh
```

```powershell tab=Windows PowerShell
powershell -ExecutionPolicy Bypass -c "irm https://laravel.com/install.ps1 | iex"
```

A continuación, cree una nueva aplicación de Laravel utilizando la CLI de Laravel. La CLI le solicitará que seleccione su lenguaje y el kit de inicio que prefiera:

```shell
laravel new my-app
```

Después de crear su aplicación de Laravel, solo necesita instalar sus dependencias de frontend mediante NPM e iniciar el servidor de desarrollo de Laravel:

```shell
cd my-app
npm install && npm run build
composer run dev
```

Una vez que haya iniciado el servidor de desarrollo de Laravel, su aplicación estará accesible en su navegador web en [http://localhost:8000](http://localhost:8000).

<a name="available-starter-kits"></a>
## Kits de inicio disponibles

<a name="react"></a>
### React

Nuestro kit de inicio de React ofrece un punto de partida sólido y moderno para construir aplicaciones de Laravel con un frontend de React utilizando [Inertia](https://inertiajs.com).

Inertia le permite construir aplicaciones modernas de React de una sola página utilizando el enrutamiento clásico del lado del servidor y controladores. Esto le permite disfrutar de la potencia del frontend de React combinada con la increíble productividad del backend de Laravel y la compilación ultrarrápida de Vite.

El kit de inicio de React utiliza React 19, TypeScript, Tailwind y la biblioteca de componentes [shadcn/ui](https://ui.shadcn.com).

<a name="svelte"></a>
### Svelte

Nuestro kit de inicio de Svelte ofrece un punto de partida sólido y moderno para construir aplicaciones de Laravel con un frontend de Svelte utilizando [Inertia](https://inertiajs.com).

Inertia le permite construir aplicaciones modernas de Svelte de una sola página utilizando el enrutamiento clásico del lado del servidor y controladores. Esto le permite disfrutar de la potencia del frontend de Svelte combinada con la increíble productividad del backend de Laravel y la compilación ultrarrápida de Vite.

El kit de inicio de Svelte utiliza Svelte 5, TypeScript, Tailwind y la biblioteca de componentes [shadcn-svelte](https://www.shadcn-svelte.com/).

<a name="vue"></a>
### Vue

Nuestro kit de inicio de Vue ofrece un excelente punto de partida para construir aplicaciones de Laravel con un frontend de Vue utilizando [Inertia](https://inertiajs.com).

Inertia le permite construir aplicaciones modernas de Vue de una sola página utilizando el enrutamiento clásico del lado del servidor y controladores. Esto le permite disfrutar de la potencia del frontend de Vue combinada con la increíble productividad del backend de Laravel y la compilación ultrarrápida de Vite.

El kit de inicio de Vue utiliza la API Composition de Vue, TypeScript, Tailwind y la biblioteca de componentes [shadcn-vue](https://www.shadcn-vue.com/).

<a name="livewire"></a>
### Livewire

Nuestro kit de inicio de Livewire ofrece el punto de partida perfecto para construir aplicaciones de Laravel con un frontend de [Laravel Livewire](https://livewire.laravel.com).

Livewire es una forma potente de construir interfaces de usuario dinámicas y reactivas en el frontend utilizando solo PHP. Es una excelente opción para equipos que utilizan principalmente plantillas Blade y buscan una alternativa más sencilla a los frameworks SPA basados en JavaScript como React, Svelte y Vue.

El kit de inicio de Livewire utiliza Livewire, Tailwind y la biblioteca de componentes [Flux UI](https://fluxui.dev).

<a name="agent-kit"></a>
### Agent Kit

[Agent Kit](/docs/{{version}}/agent-kit) es un kit de inicio para crear agentes de IA que funcionan en Slack, Telegram y GitHub. A diferencia de los demás kits de inicio, no incluye un frontend web ni autenticación de usuarios. Puede crear una aplicación Agent Kit utilizando Composer:

```shell
composer create-project laravel/agent-kit my-agent
```

<a name="starter-kit-customization"></a>
## Personalización del kit de inicio

<a name="react-customization"></a>
### React

Nuestro kit de inicio de React está construido con Inertia 3, React 19, Tailwind 4 y [shadcn/ui](https://ui.shadcn.com). Como ocurre con todos nuestros kits de inicio, todo el código del backend y del frontend existe dentro de su aplicación para permitir una personalización completa.

La mayor parte del código del frontend se encuentra en el directorio `resources/js`. Puede modificar cualquier parte del código para personalizar la apariencia y el comportamiento de su aplicación:

```text
resources/js/
├── components/    # Reusable React components
├── hooks/         # React hooks
├── layouts/       # Application layouts
├── lib/           # Funciones de utilidad y configuración
├── pages/         # Page components
└── types/         # TypeScript definitions
```

Para publicar componentes adicionales de shadcn, primero [busque el componente que desea publicar](https://ui.shadcn.com). A continuación, publique el componente utilizando `npx`:

```shell
npx shadcn@latest add switch
```

En este ejemplo, el comando publicará el componente Switch en `resources/js/components/ui/switch.tsx`. Una vez que el componente se haya publicado, puede utilizarlo en cualquiera de sus páginas:

```jsx
import { Switch } from "@/components/ui/switch"

const MyPage = () => {
  return (
    <div>
      <Switch />
    </div>
  );
};

export default MyPage;
```

<a name="react-available-layouts"></a>
#### Diseños disponibles

El kit de inicio de React incluye dos diseños principales diferentes para elegir: un diseño «sidebar» y un diseño «header». El diseño «sidebar» es el predeterminado, pero puede cambiar al diseño «header» modificando el diseño que se importa en la parte superior del archivo `resources/js/layouts/app-layout.tsx` de su aplicación:

```js
import AppLayoutTemplate from '@/layouts/app/app-sidebar-layout'; // [tl! remove]
import AppLayoutTemplate from '@/layouts/app/app-header-layout'; // [tl! add]
```

<a name="react-sidebar-variants"></a>
#### Variantes de la barra lateral

El diseño de la barra lateral incluye tres variantes diferentes: la variante predeterminada de la barra lateral, la variante «inset» y la variante «floating». Puede elegir la variante que más le guste modificando el componente `resources/js/components/app-sidebar.tsx`:

```text
<Sidebar collapsible="icon" variant="sidebar"> [tl! remove]
<Sidebar collapsible="icon" variant="inset"> [tl! add]
```

<a name="react-authentication-page-layout-variants"></a>
#### Variantes de diseño de las páginas de autenticación

Las páginas de autenticación incluidas en el kit de inicio de React, como la página de inicio de sesión y la página de registro, también ofrecen tres variantes de diseño diferentes: «simple», «card» y «split».

Para cambiar su diseño de autenticación, modifique el diseño que se importa en la parte superior del archivo `resources/js/layouts/auth-layout.tsx` de su aplicación:

```js
import AuthLayoutTemplate from '@/layouts/auth/auth-simple-layout'; // [tl! remove]
import AuthLayoutTemplate from '@/layouts/auth/auth-split-layout'; // [tl! add]
```

<a name="svelte-customization"></a>
### Svelte

Nuestro kit de inicio de Svelte está construido con Inertia 3, Svelte 5, Tailwind y [shadcn-svelte](https://www.shadcn-svelte.com/). Como ocurre con todos nuestros kits de inicio, todo el código del backend y del frontend existe dentro de su aplicación para permitir una personalización completa.

La mayor parte del código del frontend se encuentra en el directorio `resources/js`. Puede modificar cualquier parte del código para personalizar la apariencia y el comportamiento de su aplicación:

```text
resources/js/
├── components/    # Reusable Svelte components
├── layouts/       # Application layouts
├── lib/           # Funciones de utilidad y configuración y módulos de runas de Svelte
├── pages/         # Page components
└── types/         # TypeScript definitions
```

Para publicar componentes adicionales de shadcn-svelte, primero [busque el componente que desea publicar](https://www.shadcn-svelte.com). A continuación, publique el componente utilizando `npx`:

```shell
npx shadcn-svelte@latest add switch
```

En este ejemplo, el comando publicará el componente Switch en `resources/js/components/ui/switch/switch.svelte`. Una vez que el componente se haya publicado, puede utilizarlo en cualquiera de sus páginas:

```svelte
<script lang="ts">
    import { Switch } from '@/components/ui/switch'
</script>

<div>
    <Switch />
</div>
```

<a name="svelte-available-layouts"></a>
#### Diseños disponibles

El kit de inicio de Svelte incluye dos diseños principales diferentes para elegir: un diseño «sidebar» y un diseño «header». El diseño «sidebar» es el predeterminado, pero puede cambiar al diseño «header» modificando el diseño que se importa en la parte superior del archivo `resources/js/layouts/AppLayout.svelte` de su aplicación:

```js
import AppLayout from '@/layouts/app/AppSidebarLayout.svelte'; // [tl! remove]
import AppLayout from '@/layouts/app/AppHeaderLayout.svelte'; // [tl! add]
```

<a name="svelte-sidebar-variants"></a>
#### Variantes de la barra lateral

El diseño de la barra lateral incluye tres variantes diferentes: la variante predeterminada de la barra lateral, la variante «inset» y la variante «floating». Puede elegir la variante que más le guste modificando el componente `resources/js/components/AppSidebar.svelte`:

```text
<Sidebar collapsible="icon" variant="sidebar"> [tl! remove]
<Sidebar collapsible="icon" variant="inset"> [tl! add]
```

<a name="svelte-authentication-page-layout-variants"></a>
#### Variantes de diseño de las páginas de autenticación

Las páginas de autenticación incluidas en el kit de inicio de Svelte, como la página de inicio de sesión y la página de registro, también ofrecen tres variantes de diseño diferentes: «simple», «card» y «split».

Para cambiar su diseño de autenticación, modifique el diseño que se importa en la parte superior del archivo `resources/js/layouts/AuthLayout.svelte` de su aplicación:

```js
import AuthLayout from '@/layouts/auth/AuthSimpleLayout.svelte'; // [tl! remove]
import AuthLayout from '@/layouts/auth/AuthSplitLayout.svelte'; // [tl! add]
```

<a name="vue-customization"></a>
### Vue

Nuestro kit de inicio de Vue está construido con Inertia 3, la API Composition de Vue 3, Tailwind y [shadcn-vue](https://www.shadcn-vue.com/). Como ocurre con todos nuestros kits de inicio, todo el código del backend y del frontend existe dentro de su aplicación para permitir una personalización completa.

La mayor parte del código del frontend se encuentra en el directorio `resources/js`. Puede modificar cualquier parte del código para personalizar la apariencia y el comportamiento de su aplicación:

```text
resources/js/
├── components/    # Reusable Vue components
├── composables/   # Vue composables / hooks
├── layouts/       # Application layouts
├── lib/           # Funciones de utilidad y configuración
├── pages/         # Page components
└── types/         # TypeScript definitions
```

Para publicar componentes adicionales de shadcn-vue, primero [busque el componente que desea publicar](https://www.shadcn-vue.com). A continuación, publique el componente utilizando `npx`:

```shell
npx shadcn-vue@latest add switch
```

En este ejemplo, el comando publicará el componente Switch en `resources/js/components/ui/Switch.vue`. Una vez que el componente se haya publicado, puede utilizarlo en cualquiera de sus páginas:

```vue
<script setup lang="ts">
import { Switch } from '@/components/ui/switch'
</script>

<template>
    <div>
        <Switch />
    </div>
</template>
```

<a name="vue-available-layouts"></a>
#### Diseños disponibles

El kit de inicio de Vue incluye dos diseños principales diferentes para elegir: un diseño «sidebar» y un diseño «header». El diseño «sidebar» es el predeterminado, pero puede cambiar al diseño «header» modificando el diseño que se importa en la parte superior del archivo `resources/js/layouts/AppLayout.vue` de su aplicación:

```js
import AppLayout from '@/layouts/app/AppSidebarLayout.vue'; // [tl! remove]
import AppLayout from '@/layouts/app/AppHeaderLayout.vue'; // [tl! add]
```

<a name="vue-sidebar-variants"></a>
#### Variantes de la barra lateral

El diseño de la barra lateral incluye tres variantes diferentes: la variante predeterminada de la barra lateral, la variante «inset» y la variante «floating». Puede elegir la variante que más le guste modificando el componente `resources/js/components/AppSidebar.vue`:

```text
<Sidebar collapsible="icon" variant="sidebar"> [tl! remove]
<Sidebar collapsible="icon" variant="inset"> [tl! add]
```

<a name="vue-authentication-page-layout-variants"></a>
#### Variantes de diseño de las páginas de autenticación

Las páginas de autenticación incluidas en el kit de inicio de Vue, como la página de inicio de sesión y la página de registro, también ofrecen tres variantes de diseño diferentes: «simple», «card» y «split».

Para cambiar su diseño de autenticación, modifique el diseño que se importa en la parte superior del archivo `resources/js/layouts/AuthLayout.vue` de su aplicación:

```js
import AuthLayout from '@/layouts/auth/AuthSimpleLayout.vue'; // [tl! remove]
import AuthLayout from '@/layouts/auth/AuthSplitLayout.vue'; // [tl! add]
```

<a name="livewire-customization"></a>
### Livewire

Nuestro kit de inicio de Livewire está construido con Livewire 4, Tailwind y [Flux UI](https://fluxui.dev/). Como ocurre con todos nuestros kits de inicio, todo el código del backend y del frontend existe dentro de su aplicación para permitir una personalización completa.

La mayor parte del código del frontend se encuentra en el directorio `resources/views`. Puede modificar cualquier parte del código para personalizar la apariencia y el comportamiento de su aplicación:

```text
resources/views
├── components            # Reusable components
├── flux                  # Customized Flux components
├── layouts               # Application layouts
├── pages                 # Livewire pages
├── partials              # Reusable Blade partials
├── dashboard.blade.php   # Panel de usuario autenticado
├── welcome.blade.php     # Guest user welcome page
```

<a name="livewire-available-layouts"></a>
#### Diseños disponibles

El kit de inicio de Livewire incluye dos diseños principales diferentes para elegir: un diseño «sidebar» y un diseño «header». El diseño «sidebar» es el predeterminado, pero puede cambiar al diseño «header» modificando el diseño que se utiliza en el archivo `resources/views/layouts/app.blade.php` de su aplicación. Además, debe agregar el atributo `container` al componente principal de Flux:

```blade
<x-layouts::app.header>
    <flux:main container>
        {{ $slot }}
    </flux:main>
</x-layouts::app.header>
```

<a name="livewire-authentication-page-layout-variants"></a>
#### Variantes de diseño de las páginas de autenticación

Las páginas de autenticación incluidas en el kit de inicio de Livewire, como la página de inicio de sesión y la página de registro, también ofrecen tres variantes de diseño diferentes: «simple», «card» y «split».

Para cambiar su diseño de autenticación, modifique el diseño que utiliza el archivo `resources/views/layouts/auth.blade.php` de su aplicación:

```blade
<x-layouts::auth.split>
    {{ $slot }}
</x-layouts::auth.split>
```

<a name="authentication"></a>
## Autenticación

Todos los kits de inicio utilizan [Laravel Fortify](/docs/{{version}}/fortify) para gestionar la autenticación. Fortify proporciona las rutas, los controladores y la lógica necesarios para el inicio de sesión, el registro, el restablecimiento de contraseña, la verificación del correo electrónico y más.

Fortify registra automáticamente las siguientes rutas de autenticación según las funciones que estén habilitadas en el archivo de configuración `config/fortify.php` de su aplicación:

<div class="overflow-auto">

| Ruta | Método | Descripción |
| ---------------------------------- | ------ | ----------------------------------- |
| `/login` | `GET` | Mostrar el formulario de inicio de sesión |
| `/login` | `POST` | Autenticar al usuario |
| `/logout` | `POST` | Cerrar la sesión del usuario |
| `/register` | `GET` | Mostrar el formulario de registro |
| `/register` | `POST` | Crear un nuevo usuario |
| `/forgot-password` | `GET` | Mostrar el formulario de solicitud de restablecimiento de contraseña |
| `/forgot-password` | `POST` | Enviar el enlace de restablecimiento de contraseña |
| `/reset-password/{token}` | `GET` | Mostrar el formulario de restablecimiento de contraseña |
| `/reset-password` | `POST` | Actualizar la contraseña |
| `/email/verify` | `GET` | Mostrar el aviso de verificación del correo electrónico |
| `/email/verify/{id}/{hash}` | `GET` | Verificar la dirección de correo electrónico |
| `/email/verification-notification` | `POST` | Reenviar el correo electrónico de verificación |
| `/user/confirm-password` | `GET` | Mostrar el formulario de confirmación de la contraseña |
| `/user/confirm-password` | `POST` | Confirmar la contraseña |
| `/two-factor-challenge` | `GET` | Mostrar el formulario de desafío 2FA |
| `/two-factor-challenge` | `POST` | Verificar el código 2FA |

</div>

El comando Artisan `php artisan route:list` se puede utilizar para mostrar todas las rutas de su aplicación.

<a name="enabling-and-disabling-features"></a>
### Habilitación y deshabilitación de funciones

Puede controlar qué funciones de Fortify están habilitadas en el archivo de configuración `config/fortify.php` de su aplicación:

```php
use Laravel\Fortify\Features;

'features' => [
    Features::registration(),
    Features::resetPasswords(),
    Features::emailVerification(),
    Features::twoFactorAuthentication([
        'confirm' => true,
        'confirmPassword' => true,
    ]),
    Features::passkeys([
        'confirmPassword' => true,
    ]),
],
```

Para deshabilitar una función, comente o elimine esa entrada de función del arreglo `features`. Por ejemplo, elimine `Features::registration()` para deshabilitar el registro público.

Cuando utilice los kits de inicio de [React](#react), [Svelte](#svelte) o [Vue](#vue), también deberá eliminar cualquier referencia a las rutas de la función deshabilitada en el código de su frontend. Por ejemplo, si deshabilita la verificación del correo electrónico, deberá eliminar las importaciones y las referencias a las rutas `verification` en sus componentes de React, Svelte o Vue. Esto es necesario porque estos kits de inicio utilizan Wayfinder para el enrutamiento con seguridad de tipos, que genera las definiciones de rutas en tiempo de compilación. Si hace referencia a rutas que ya no existen, su aplicación no podrá compilarse.

<a name="customizing-actions"></a>
### Personalización de la creación de usuarios y el restablecimiento de contraseña

Cuando un usuario se registra o restablece su contraseña, Fortify invoca las clases de acción ubicadas en el directorio `app/Actions/Fortify` de su aplicación:

<div class="overflow-auto">

| Archivo | Descripción |
| ----------------------------- | ------------------------------------- |
| `CreateNewUser.php` | Valida y crea nuevos usuarios |
| `ResetUserPassword.php` | Valida y actualiza las contraseñas de los usuarios |
| `PasswordValidationRules.php` | Define las reglas de validación de contraseñas |

</div>

Por ejemplo, para personalizar la lógica de registro de su aplicación, debe editar la acción `CreateNewUser`:

```php
public function create(array $input): User
{
    Validator::make($input, [
        'name' => ['required', 'string', 'max:255'],
        'email' => ['required', 'email', 'max:255', 'unique:users'],
        'phone' => ['required', 'string', 'max:20'], // [tl! add]
        'password' => $this->passwordRules(),
    ])->validate();

    return User::create([
        'name' => $input['name'],
        'email' => $input['email'],
        'phone' => $input['phone'], // [tl! add]
        'password' => Hash::make($input['password']),
    ]);
}
```

<a name="two-factor-authentication"></a>
### Autenticación en dos factores

Los kits de inicio incluyen autenticación en dos factores (2FA) integrada, lo que permite a los usuarios proteger sus cuentas utilizando cualquier aplicación autenticadora compatible con TOTP. La autenticación en dos factores está habilitada de forma predeterminada mediante `Features::twoFactorAuthentication()` en el archivo de configuración `config/fortify.php` de su aplicación.

La opción `confirm` requiere que los usuarios verifiquen un código antes de que la autenticación en dos factores esté completamente habilitada, mientras que `confirmPassword` requiere la confirmación de la contraseña antes de habilitar o deshabilitar la autenticación en dos factores. Para obtener más información, consulte la [documentación sobre la autenticación en dos factores de Fortify](/docs/{{version}}/fortify#two-factor-authentication).

<a name="passkeys"></a>
### Claves de acceso

Los kits de inicio incluyen compatibilidad integrada con claves de acceso, lo que permite a los usuarios iniciar sesión con Face ID, Touch ID, Windows Hello o una clave de seguridad de hardware en lugar de una contraseña. Las claves de acceso están habilitadas de forma predeterminada mediante `Features::passkeys()` en el archivo de configuración `config/fortify.php` de su aplicación.

La opción `confirmPassword` requiere la confirmación de la contraseña antes de que un usuario registre o elimine una clave de acceso. Para obtener más detalles, consulte la [documentación sobre las claves de acceso de Fortify](/docs/{{version}}/fortify#passkeys).

<a name="rate-limiting"></a>
### Limitación de tasa

La limitación de tasa evita que los ataques de fuerza bruta y los intentos repetidos de inicio de sesión saturen sus endpoints de autenticación. Puede personalizar el comportamiento de limitación de tasa de Fortify en el `FortifyServiceProvider` de su aplicación:

```php
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Cache\RateLimiting\Limit;

RateLimiter::for('login', function ($request) {
    return Limit::perMinute(5)->by($request->email.$request->ip());
});
```

<a name="teams"></a>
## Equipos

Los kits de inicio de React, Svelte, Vue y Livewire también se pueden generar con soporte para equipos. Cuando la función de equipos está habilitada, cada usuario pertenece a uno o más equipos y tiene un equipo actual. Durante el registro, los nuevos usuarios reciben automáticamente un equipo personal. Los kits de inicio también incluyen pantallas de gestión de equipos para crear equipos, cambiar entre equipos, invitar a miembros y actualizar los detalles del equipo.

Cuando una ruta está restringida al equipo actual, el slug del equipo actual se incluye en la URL. Por ejemplo, la ruta del panel se convierte en `/{current_team}/dashboard`, mientras que las páginas de gestión de equipos utilizan rutas como `settings/teams/{team}`. Cuando se utilizan los parámetros de ruta `{current_team}` y `{team}`, los kits de inicio se aseguran automáticamente de que el usuario autenticado pertenece al equipo solicitado antes de permitir el acceso a la ruta.

Para que la generación de URL que tiene en cuenta el equipo sea más cómoda, los kits de inicio registran valores predeterminados de URL para el equipo actual del usuario autenticado. Esto permite que las llamadas a funciones auxiliares como `route('dashboard')` incluyan automáticamente el slug del equipo actual. Cuando un usuario inicia sesión, se registra o cambia de equipo, los kits de inicio actualizan el equipo actual y renuevan estos valores predeterminados de URL para que los enlaces generados sigan utilizando el contexto de equipo correcto.

Al crear o renombrar un equipo, los kits de inicio también impiden que los usuarios elijan nombres reservados que podrían producir segmentos de ruta inseguros o en conflicto. Por ejemplo, no se pueden utilizar nombres que entren en conflicto con prefijos de ruta como `settings`, `login` o `dashboard`.

<a name="workos"></a>
## Autenticación con WorkOS AuthKit

De forma predeterminada, los kits de inicio de React, Svelte, Vue y Livewire utilizan el sistema de autenticación integrado de Laravel para ofrecer inicio de sesión, registro, restablecimiento de contraseña, verificación del correo electrónico y más. Además, también ofrecemos una variante de cada kit de inicio con tecnología de [WorkOS AuthKit](https://authkit.com) que ofrece:

<div class="content-list" markdown="1">

- Autenticación social (Google, Microsoft, GitHub y Apple)
- Autenticación con claves de acceso
- «Magic Auth» por correo electrónico
- SSO

</div>

Al utilizar WorkOS como proveedor de autenticación, [se requiere una cuenta de WorkOS](https://workos.com). WorkOS ofrece autenticación gratuita para aplicaciones con hasta 1 millón de usuarios activos mensuales.

Para utilizar WorkOS AuthKit como proveedor de autenticación de su aplicación, seleccione la opción de WorkOS al crear su nueva aplicación basada en un kit de inicio mediante `laravel new`.

<a name="configuring-your-workos-starter-kit"></a>
### Configuración de su kit de inicio de WorkOS

Después de crear una nueva aplicación con un kit de inicio con tecnología de WorkOS, debe establecer las variables de entorno `WORKOS_CLIENT_ID`, `WORKOS_API_KEY` y `WORKOS_REDIRECT_URL` en el archivo `.env` de su aplicación. Estas variables deben coincidir con los valores proporcionados en el panel de WorkOS para su aplicación:

```ini
WORKOS_CLIENT_ID=your-client-id
WORKOS_API_KEY=your-api-key
WORKOS_REDIRECT_URL="${APP_URL}/authenticate"
```

Además, debe configurar la URL de la página de inicio de la aplicación en su panel de WorkOS. Esta es la URL a la que se redirigirá a los usuarios después de cerrar sesión en su aplicación.

<a name="configuring-authkit-authentication-methods"></a>
#### Configuración de los métodos de autenticación de AuthKit

Cuando utilice un kit de inicio con tecnología de WorkOS, le recomendamos que deshabilite la autenticación con «Email + Password» en la configuración de WorkOS AuthKit de su aplicación, de modo que los usuarios solo se autentiquen mediante proveedores de autenticación social, claves de acceso, «Magic Auth» y SSO. Esto permite que su aplicación evite por completo gestionar las contraseñas de los usuarios.

<a name="configuring-authkit-session-timeouts"></a>
#### Configuración de los tiempos de espera de la sesión en AuthKit

Además, le recomendamos que configure el tiempo de espera por inactividad de la sesión de WorkOS AuthKit para que coincida con el umbral de tiempo de espera de la sesión configurado en su aplicación de Laravel, que suele ser de dos horas.

<a name="inertia-ssr"></a>
### Inertia SSR

Los kits de inicio de React, Svelte y Vue son compatibles con las capacidades de [renderización del lado del servidor](https://inertiajs.com/server-side-rendering) de Inertia. Para compilar un paquete compatible con Inertia SSR para su aplicación, ejecute el comando `build:ssr`:

```shell
npm run build:ssr
```

Por comodidad, también está disponible un comando `composer dev:ssr`. Este comando iniciará el servidor de desarrollo de Laravel y el servidor Inertia SSR después de compilar un paquete compatible con SSR para su aplicación, lo que le permitirá probar su aplicación localmente utilizando el motor de renderización del lado del servidor de Inertia:

```shell
composer dev:ssr
```

<a name="community-maintained-starter-kits"></a>
### Kits de inicio mantenidos por la comunidad

Al crear una nueva aplicación de Laravel utilizando el instalador de Laravel, puede indicar a la opción `--using` cualquier kit de inicio mantenido por la comunidad disponible en Packagist:

```shell
laravel new my-app --using=example/starter-kit
```

<a name="creating-starter-kits"></a>
#### Creación de kits de inicio

Para asegurarse de que su kit de inicio esté disponible para otros, deberá publicarlo en [Packagist](https://packagist.org). Su kit de inicio debe definir sus variables de entorno requeridas en su archivo `.env.example`, y cualquier comando necesario posterior a la instalación debe aparecer en el arreglo `post-create-project-cmd` del archivo `composer.json` de su kit de inicio.

<a name="faqs"></a>
### Preguntas frecuentes

<a name="faq-upgrade"></a>
#### ¿Cómo actualizo?

Cada kit de inicio le ofrece un sólido punto de partida para su próxima aplicación. Como el código es completamente suyo, puede ajustar, personalizar y construir su aplicación exactamente como la imagina. Sin embargo, no es necesario actualizar el propio kit de inicio.

<a name="faq-enable-email-verification"></a>
#### ¿Cómo habilito la verificación del correo electrónico?

La verificación del correo electrónico se puede agregar descomentando la importación de `MustVerifyEmail` en el modelo `App/Models/User.php` de su aplicación y asegurándose de que el modelo implemente la interfaz `MustVerifyEmail`:

```php
<?php

namespace App\Models;

use Illuminate\Contracts\Auth\MustVerifyEmail;
// ...

class User extends Authenticatable implements MustVerifyEmail
{
    // ...
}
```

Después del registro, los usuarios recibirán un correo electrónico de verificación. Para restringir el acceso a determinadas rutas hasta que se verifique la dirección de correo electrónico del usuario, agregue el middleware `verified` a las rutas:

```php
Route::middleware(['auth', 'verified'])->group(function () {
    Route::get('dashboard', function () {
        return Inertia::render('dashboard');
    })->name('dashboard');
});
```

> [!NOTE]
> La verificación del correo electrónico no es obligatoria cuando se utiliza la variante de [WorkOS](#workos) de los kits de inicio.

<a name="faq-modify-email-template"></a>
#### ¿Cómo modifico la plantilla de correo electrónico predeterminada?

Puede que desee personalizar la plantilla de correo electrónico predeterminada para alinearla mejor con la marca de su aplicación. Para modificar esta plantilla, debe publicar las vistas de correo electrónico en su aplicación con el siguiente comando:

```shell
php artisan vendor:publish --tag=laravel-mail
```

Esto generará varios archivos en `resources/views/vendor/mail`. Puede modificar cualquiera de estos archivos, así como el archivo `resources/views/vendor/mail/themes/default.css`, para cambiar el aspecto de la plantilla de correo electrónico predeterminada.
