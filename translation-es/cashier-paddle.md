# Laravel Cashier (Paddle)

- [Introducción](#introduction)
- [Actualización de Cashier](#upgrading-cashier)
- [Instalación](#installation)
    - [Paddle Sandbox](#paddle-sandbox)
- [Configuración](#configuration)
    - [Modelo Billable](#billable-model)
    - [Claves de API](#api-keys)
    - [Paddle JS](#paddle-js)
    - [Configuración de moneda](#currency-configuration)
    - [Reemplazo de modelos predeterminados](#overriding-default-models)
- [Inicio rápido](#quickstart)
    - [Venta de productos](#quickstart-selling-products)
    - [Venta de suscripciones](#quickstart-selling-subscriptions)
- [Sesiones de pago](#checkout-sessions)
    - [Pago superpuesto](#overlay-checkout)
    - [Pago en línea](#inline-checkout)
    - [Pagos de invitados](#guest-checkouts)
- [Vistas previas de precios](#price-previews)
    - [Vistas previas de precios para clientes](#customer-price-previews)
    - [Descuentos](#price-discounts)
- [Clientes](#customers)
    - [Valores predeterminados del cliente](#customer-defaults)
    - [Recuperación de clientes](#retrieving-customers)
    - [Creación de clientes](#creating-customers)
- [Suscripciones](#subscriptions)
    - [Creación de suscripciones](#creating-subscriptions)
    - [Comprobación del estado de la suscripción](#checking-subscription-status)
    - [Cargos únicos de suscripción](#subscription-single-charges)
    - [Actualización de la información de pago](#updating-payment-information)
    - [Cambio de planes](#changing-plans)
    - [Cantidad de la suscripción](#subscription-quantity)
    - [Suscripciones con múltiples productos](#subscriptions-with-multiple-products)
    - [Suscripciones múltiples](#multiple-subscriptions)
    - [Pausa de suscripciones](#pausing-subscriptions)
    - [Cancelación de suscripciones](#canceling-subscriptions)
- [Periodos de prueba de suscripción](#subscription-trials)
    - [Con método de pago por adelantado](#with-payment-method-up-front)
    - [Sin método de pago por adelantado](#without-payment-method-up-front)
    - [Extender o activar un periodo de prueba](#extend-or-activate-a-trial)
- [Gestión de webhooks de Paddle](#handling-paddle-webhooks)
    - [Definición de manejadores de eventos de webhook](#defining-webhook-event-handlers)
    - [Verificación de firmas de webhook](#verifying-webhook-signatures)
- [Cargos únicos](#single-charges)
    - [Cobro por productos](#charging-for-products)
    - [Reembolso de transacciones](#refunding-transactions)
    - [Abono de transacciones](#crediting-transactions)
- [Transacciones](#transactions)
    - [Pagos pasados y próximos](#past-and-upcoming-payments)
- [Pruebas](#testing)

<a name="introduction"></a>
## Introducción

> [!WARNING]
> Esta documentación corresponde a la integración de Cashier Paddle 2.x con Paddle Billing. Si todavía utilizas Paddle Classic, debes utilizar [Cashier Paddle 1.x](https://github.com/laravel/cashier-paddle/tree/1.x).

[Laravel Cashier Paddle](https://github.com/laravel/cashier-paddle) proporciona una interfaz expresiva y fluida para los servicios de facturación por suscripción de [Paddle](https://paddle.com). Gestiona casi todo el código repetitivo de facturación por suscripción que temes tener que escribir. Además de la gestión básica de suscripciones, Cashier puede gestionar: el intercambio de suscripciones, las "cantidades" de suscripción, la pausa de suscripciones, los periodos de gracia por cancelación y mucho más.

Antes de adentrarte en Cashier Paddle, te recomendamos revisar también las [guías de conceptos](https://developer.paddle.com/concepts/overview) y la [documentación de la API](https://developer.paddle.com/api-reference/overview) de Paddle.

<a name="upgrading-cashier"></a>
## Actualización de Cashier

Al actualizar a una nueva versión de Cashier, es importante que revises detenidamente [la guía de actualización](https://github.com/laravel/cashier-paddle/blob/master/UPGRADE.md).

<a name="installation"></a>
## Instalación

Primero, instala el paquete de Cashier para Paddle utilizando el gestor de paquetes Composer:

```shell
composer require laravel/cashier-paddle
```

A continuación, debes publicar los archivos de migración de Cashier utilizando el comando de Artisan `vendor:publish`:

```shell
php artisan vendor:publish --tag="cashier-migrations"
```

Después, debes ejecutar las migraciones de base de datos de tu aplicación. Las migraciones de Cashier crearán una nueva tabla `customers`. Además, se crearán nuevas tablas `subscriptions` y `subscription_items` para almacenar todas las suscripciones de tu cliente. Por último, se creará una nueva tabla `transactions` para almacenar todas las transacciones de Paddle asociadas a tus clientes:

```shell
php artisan migrate
```

> [!WARNING]
> Para asegurarte de que Cashier gestione correctamente todos los eventos de Paddle, recuerda [configurar la gestión de webhooks de Cashier](#handling-paddle-webhooks).

<a name="paddle-sandbox"></a>
### Paddle Sandbox

Durante el desarrollo local y en entornos de prueba (staging), debes [registrar una cuenta de Paddle Sandbox](https://sandbox-login.paddle.com/signup). Esta cuenta te dará un entorno aislado para probar y desarrollar tus aplicaciones sin realizar pagos reales. Puedes utilizar los [números de tarjeta de prueba](https://developer.paddle.com/concepts/payment-methods/credit-debit-card#test-payment-method) de Paddle para simular distintos escenarios de pago.

Cuando utilices el entorno Paddle Sandbox, debes establecer la variable de entorno `PADDLE_SANDBOX` en `true` dentro del archivo `.env` de tu aplicación:

```ini
PADDLE_SANDBOX=true
```

Una vez que hayas terminado de desarrollar tu aplicación, puedes [solicitar una cuenta de proveedor de Paddle](https://paddle.com). Antes de que tu aplicación pase a producción, Paddle deberá aprobar el dominio de tu aplicación.

<a name="configuration"></a>
## Configuración

<a name="billable-model"></a>
### Modelo Billable

Antes de utilizar Cashier, debes añadir el trait `Billable` a la definición del modelo de usuario. Este trait proporciona varios métodos que te permiten realizar tareas comunes de facturación, como crear suscripciones y actualizar la información del método de pago:

```php
use Laravel\Paddle\Billable;

class User extends Authenticatable
{
    use Billable;
}
```

Si tienes entidades facturables que no son usuarios, también puedes añadir el trait a esas clases:

```php
use Illuminate\Database\Eloquent\Model;
use Laravel\Paddle\Billable;

class Team extends Model
{
    use Billable;
}
```

<a name="api-keys"></a>
### Claves de API

A continuación, debes configurar tus claves de Paddle en el archivo `.env` de tu aplicación. Puedes recuperar tus claves de API de Paddle desde el panel de control de Paddle:

```ini
PADDLE_CLIENT_SIDE_TOKEN=your-paddle-client-side-token
PADDLE_API_KEY=your-paddle-api-key
PADDLE_RETAIN_KEY=your-paddle-retain-key
PADDLE_WEBHOOK_SECRET="your-paddle-webhook-secret"
PADDLE_SANDBOX=true
```

La variable de entorno `PADDLE_SANDBOX` debe establecerse en `true` cuando utilizas [el entorno Sandbox de Paddle](#paddle-sandbox). La variable `PADDLE_SANDBOX` debe establecerse en `false` si vas a desplegar tu aplicación en producción y utilizas el entorno de proveedor activo de Paddle.

La clave `PADDLE_RETAIN_KEY` es opcional y solo debe establecerse si utilizas Paddle con [Retain](https://developer.paddle.com/concepts/retain/overview).

<a name="paddle-js"></a>
### Paddle JS

Paddle utiliza su propia biblioteca de JavaScript para iniciar el widget de pago de Paddle. Puedes cargar la biblioteca de JavaScript colocando la directiva de Blade `@paddleJS` justo antes de la etiqueta de cierre `</head>` del diseño de tu aplicación:

```blade
<head>
    ...

    @paddleJS
</head>
```

<a name="currency-configuration"></a>
### Configuración de moneda

Puedes especificar una configuración regional que se utilizará al formatear los valores monetarios para mostrarlos en las facturas. Internamente, Cashier utiliza [la clase `NumberFormatter` de PHP](https://www.php.net/manual/en/class.numberformatter.php) para establecer la configuración regional de la moneda:

```ini
CASHIER_CURRENCY_LOCALE=nl_BE
```

> [!WARNING]
> Para poder utilizar configuraciones regionales distintas de `en`, asegúrate de que la extensión de PHP `ext-intl` esté instalada y configurada en tu servidor.

<a name="overriding-default-models"></a>
### Reemplazo de modelos predeterminados

Puedes extender libremente los modelos utilizados internamente por Cashier definiendo tu propio modelo y extendiendo el modelo de Cashier correspondiente:

```php
use Laravel\Paddle\Subscription as CashierSubscription;

class Subscription extends CashierSubscription
{
    // ...
}
```

Después de definir tu modelo, puedes indicarle a Cashier que utilice tu modelo personalizado mediante la clase `Laravel\Paddle\Cashier`. Normalmente, debes informar a Cashier sobre tus modelos personalizados en el método `boot` de la clase `App\Providers\AppServiceProvider` de tu aplicación:

```php
use App\Models\Cashier\Subscription;
use App\Models\Cashier\Transaction;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Cashier::useSubscriptionModel(Subscription::class);
    Cashier::useTransactionModel(Transaction::class);
}
```

<a name="quickstart"></a>
## Inicio rápido

<a name="quickstart-selling-products"></a>
### Venta de productos

> [!NOTE]
> Antes de utilizar Paddle Checkout, debes definir productos con precios fijos en tu panel de Paddle. Además, debes [configurar la gestión de webhooks de Paddle](#handling-paddle-webhooks).

Ofrecer la facturación de productos y suscripciones a través de tu aplicación puede resultar intimidante. Sin embargo, gracias a Cashier y al [Checkout Overlay de Paddle](https://developer.paddle.com/concepts/sell/overlay-checkout), puedes crear fácilmente integraciones de pago modernas y robustas.

Para cobrar a los clientes productos de cargo único y no recurrentes, utilizaremos Cashier para cobrarles mediante el Checkout Overlay de Paddle, donde proporcionarán sus datos de pago y confirmarán su compra. Una vez realizado el pago mediante el Checkout Overlay, el cliente será redirigido a una URL de éxito de tu elección dentro de tu aplicación:

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $request->user()->checkout('pri_deluxe_album')
        ->returnTo(route('dashboard'));

    return view('buy', ['checkout' => $checkout]);
})->name('checkout');
```

Como puedes ver en el ejemplo anterior, utilizaremos el método `checkout` proporcionado por Cashier para crear un objeto de pago que presente al cliente el Checkout Overlay de Paddle para un determinado "identificador de precio". Cuando utilizas Paddle, los "precios" hacen referencia a [precios definidos para productos específicos](https://developer.paddle.com/build/products/create-products-prices).

Si es necesario, el método `checkout` creará automáticamente un cliente en Paddle y conectará ese registro de cliente de Paddle con el usuario correspondiente en la base de datos de tu aplicación. Después de completar la sesión de pago, el cliente será redirigido a una página de éxito dedicada donde puedes mostrarle un mensaje informativo.

En la vista `buy`, incluiremos un botón para mostrar el Checkout Overlay. El componente de Blade `paddle-button` se incluye con Cashier Paddle; sin embargo, también puedes [representar manualmente un pago superpuesto](#manually-rendering-an-overlay-checkout):

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Buy Product
</x-paddle-button>
```

<a name="providing-meta-data-to-paddle-checkout"></a>
#### Proporcionar metadatos a Paddle Checkout

Al vender productos, es habitual llevar un registro de los pedidos completados y los productos adquiridos mediante los modelos `Cart` y `Order` definidos por tu propia aplicación. Cuando redirijas a los clientes al Checkout Overlay de Paddle para completar una compra, es posible que necesites proporcionar un identificador de pedido existente para poder asociar la compra completada con el pedido correspondiente cuando el cliente sea redirigido de nuevo a tu aplicación.

Para lograrlo, puedes proporcionar un arreglo de datos personalizados al método `checkout`. Imaginemos que se crea un `Order` pendiente dentro de nuestra aplicación cuando un usuario comienza el proceso de pago. Recuerda que los modelos `Cart` y `Order` de este ejemplo son ilustrativos y no los proporciona Cashier. Puedes implementar estos conceptos libremente según las necesidades de tu propia aplicación:

```php
use App\Models\Cart;
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/cart/{cart}/checkout', function (Request $request, Cart $cart) {
    $order = Order::create([
        'cart_id' => $cart->id,
        'price_ids' => $cart->price_ids,
        'status' => 'incomplete',
    ]);

    $checkout = $request->user()->checkout($order->price_ids)
        ->customData(['order_id' => $order->id]);

    return view('billing', ['checkout' => $checkout]);
})->name('checkout');
```

Como puedes ver en el ejemplo anterior, cuando un usuario comienza el proceso de pago, proporcionaremos todos los identificadores de precios de Paddle asociados al carrito o al pedido al método `checkout`. Por supuesto, tu aplicación es responsable de asociar estos elementos con el "carrito de compras" o el pedido a medida que un cliente los añade. También proporcionamos el ID del pedido al Checkout Overlay de Paddle mediante el método `customData`.

Por supuesto, probablemente querrás marcar el pedido como "completo" una vez que el cliente haya finalizado el proceso de pago. Para lograrlo, puedes escuchar los webhooks enviados por Paddle y generados mediante eventos por Cashier para almacenar la información del pedido en tu base de datos.

Para empezar, escucha el evento `TransactionCompleted` enviado por Cashier. Normalmente, debes registrar el oyente de eventos en el método `boot` de `AppServiceProvider` de tu aplicación:

```php
use App\Listeners\CompleteOrder;
use Illuminate\Support\Facades\Event;
use Laravel\Paddle\Events\TransactionCompleted;

/**
 * Bootstrap any application services.
 */
public function boot(): void
{
    Event::listen(TransactionCompleted::class, CompleteOrder::class);
}
```

En este ejemplo, el oyente `CompleteOrder` podría verse así:

```php
namespace App\Listeners;

use App\Models\Order;
use Laravel\Paddle\Cashier;
use Laravel\Paddle\Events\TransactionCompleted;

class CompleteOrder
{
    /**
     * Handle the incoming Cashier webhook event.
     */
    public function handle(TransactionCompleted $event): void
    {
        $orderId = $event->payload['data']['custom_data']['order_id'] ?? null;

        $order = Order::findOrFail($orderId);

        $order->update(['status' => 'completed']);
    }
}
```

Consulta la documentación de Paddle para obtener más información sobre los [datos contenidos en el evento `transaction.completed`](https://developer.paddle.com/webhooks/transactions/transaction-completed).

<a name="quickstart-selling-subscriptions"></a>
### Venta de suscripciones

> [!NOTE]
> Antes de utilizar Paddle Checkout, debes definir productos con precios fijos en tu panel de Paddle. Además, debes [configurar la gestión de webhooks de Paddle](#handling-paddle-webhooks).

Ofrecer la facturación de productos y suscripciones a través de tu aplicación puede resultar intimidante. Sin embargo, gracias a Cashier y al [Checkout Overlay de Paddle](https://developer.paddle.com/concepts/sell/overlay-checkout), puedes crear fácilmente integraciones de pago modernas y robustas.

Para aprender a vender suscripciones utilizando Cashier y el Checkout Overlay de Paddle, consideremos el sencillo escenario de un servicio de suscripción con un plan básico mensual (`price_basic_monthly`) y anual (`price_basic_yearly`). Estos dos precios podrían agruparse bajo un producto "Basic" (`pro_basic`) en nuestro panel de Paddle. Además, nuestro servicio de suscripción podría ofrecer un plan "Expert" como `pro_expert`.

Primero, veamos cómo un cliente puede suscribirse a nuestros servicios. Por supuesto, puedes imaginar que el cliente podría hacer clic en un botón de "suscribirse" para el plan Basic en la página de precios de nuestra aplicación. Este botón invocará un Checkout Overlay de Paddle para el plan elegido. Para empezar, iniciemos una sesión de pago mediante el método `checkout`:

```php
use Illuminate\Http\Request;

Route::get('/subscribe', function (Request $request) {
    $checkout = $request->user()->checkout('price_basic_monthly')
        ->returnTo(route('dashboard'));

    return view('subscribe', ['checkout' => $checkout]);
})->name('subscribe');
```

En la vista `subscribe`, incluiremos un botón para mostrar el Checkout Overlay. El componente de Blade `paddle-button` se incluye con Cashier Paddle; sin embargo, también puedes [representar manualmente un pago superpuesto](#manually-rendering-an-overlay-checkout):

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Subscribe
</x-paddle-button>
```

Ahora, cuando se haga clic en el botón Suscribirse, el cliente podrá introducir sus datos de pago e iniciar su suscripción. Para saber cuándo ha comenzado realmente su suscripción (ya que algunos métodos de pago requieren unos segundos para procesarse), también debes [configurar la gestión de webhooks de Cashier](#handling-paddle-webhooks).

Ahora que los clientes pueden iniciar suscripciones, necesitamos restringir ciertas partes de nuestra aplicación para que solo los usuarios suscritos puedan acceder a ellas. Por supuesto, siempre podemos determinar el estado actual de suscripción de un usuario mediante el método `subscribed` proporcionado por el trait `Billable` de Cashier:

```blade
@if ($user->subscribed())
    <p>You are subscribed.</p>
@endif
```

Incluso podemos determinar fácilmente si un usuario está suscrito a un producto o precio específico:

```blade
@if ($user->subscribedToProduct('pro_basic'))
    <p>You are subscribed to our Basic product.</p>
@endif

@if ($user->subscribedToPrice('price_basic_monthly'))
    <p>You are subscribed to our monthly Basic plan.</p>
@endif
```

<a name="quickstart-building-a-subscribed-middleware"></a>
#### Creación de un middleware de suscripción

Para mayor comodidad, es posible que desees crear un [middleware](/docs/{{version}}/middleware) que determine si la solicitud entrante procede de un usuario suscrito. Una vez definido este middleware, puedes asignarlo fácilmente a una ruta para evitar que los usuarios no suscritos accedan a ella:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class Subscribed
{
    /**
     * Handle an incoming request.
     */
    public function handle(Request $request, Closure $next): Response
    {
        if (! $request->user()?->subscribed()) {
            // Redirect user to billing page and ask them to subscribe...
            return redirect('/subscribe');
        }

        return $next($request);
    }
}
```

Una vez definido el middleware, puedes asignarlo a una ruta:

```php
use App\Http\Middleware\Subscribed;

Route::get('/dashboard', function () {
    // ...
})->middleware([Subscribed::class]);
```

<a name="quickstart-allowing-customers-to-manage-their-billing-plan"></a>
#### Permitir a los clientes gestionar su plan de facturación

Por supuesto, los clientes pueden querer cambiar su plan de suscripción a otro producto o "nivel". En nuestro ejemplo anterior, querríamos permitir que el cliente cambie su plan de una suscripción mensual a una suscripción anual. Para ello tendrás que implementar algo como un botón que conduzca a la siguiente ruta:

```php
use Illuminate\Http\Request;

Route::put('/subscription/{price}/swap', function (Request $request, $price) {
    $user->subscription()->swap($price); // With "$price" being "price_basic_yearly" for this example.

    return redirect()->route('dashboard');
})->name('subscription.swap');
```

Además de intercambiar planes, también tendrás que permitir a tus clientes cancelar su suscripción. Al igual que al intercambiar planes, proporciona un botón que conduzca a la siguiente ruta:

```php
use Illuminate\Http\Request;

Route::put('/subscription/cancel', function (Request $request, $price) {
    $user->subscription()->cancel();

    return redirect()->route('dashboard');
})->name('subscription.cancel');
```

Y ahora tu suscripción se cancelará al final de su periodo de facturación.

> [!NOTE]
> Siempre que hayas configurado la gestión de webhooks de Cashier, Cashier mantendrá automáticamente sincronizadas las tablas de base de datos relacionadas con Cashier de tu aplicación inspeccionando los webhooks entrantes de Paddle. Por ejemplo, cuando cancelas la suscripción de un cliente mediante el panel de Paddle, Cashier recibirá el webhook correspondiente y marcará la suscripción como "cancelada" en la base de datos de tu aplicación.

<a name="checkout-sessions"></a>
## Sesiones de pago

La mayoría de las operaciones para cobrar a los clientes se realizan mediante "pagos" a través del [widget Checkout Overlay](https://developer.paddle.com/build/checkout/build-overlay-checkout) de Paddle o utilizando el [pago en línea](https://developer.paddle.com/build/checkout/build-branded-inline-checkout).

Antes de procesar los pagos mediante Paddle, debes definir el [enlace de pago predeterminado](https://developer.paddle.com/build/transactions/default-payment-link#set-default-link) de tu aplicación en el panel de configuración de pago de Paddle.

<a name="overlay-checkout"></a>
### Pago superpuesto

Antes de mostrar el widget Checkout Overlay, debes generar una sesión de pago utilizando Cashier. Una sesión de pago informará al widget de pago de la operación de facturación que debe realizarse:

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

Cashier incluye un [componente de Blade](/docs/{{version}}/blade#components) `paddle-button`. Puedes pasar la sesión de pago a este componente como una "propiedad" (prop). Entonces, cuando se haga clic en este botón, se mostrará el widget de pago de Paddle:

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Subscribe
</x-paddle-button>
```

De forma predeterminada, esto mostrará el widget utilizando el estilo predeterminado de Paddle. Puedes personalizar el widget añadiendo [atributos compatibles con Paddle](https://developer.paddle.com/paddlejs/html-data-attributes) como el atributo `data-theme='light'` al componente:

```html
<x-paddle-button :checkout="$checkout" class="px-8 py-4" data-theme="light">
    Subscribe
</x-paddle-button>
```

El widget de pago de Paddle es asíncrono. Una vez que el usuario crea una suscripción dentro del widget, Paddle enviará un webhook a tu aplicación para que puedas actualizar correctamente el estado de la suscripción en la base de datos de tu aplicación. Por tanto, es importante que [configures correctamente los webhooks](#handling-paddle-webhooks) para tener en cuenta los cambios de estado procedentes de Paddle.

> [!WARNING]
> Después de un cambio de estado de la suscripción, el retraso para recibir el webhook correspondiente suele ser mínimo, pero debes tenerlo en cuenta en tu aplicación considerando que la suscripción de tu usuario podría no estar disponible inmediatamente después de completar el pago.

<a name="manually-rendering-an-overlay-checkout"></a>
#### Representación manual de un pago superpuesto

También puedes representar manualmente un pago superpuesto sin utilizar los componentes de Blade integrados de Laravel. Para empezar, genera la sesión de pago [como se demuestra en los ejemplos anteriores](#overlay-checkout):

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

A continuación, puedes utilizar Paddle.js para inicializar el pago. En este ejemplo, crearemos un enlace al que se le asigna la clase `paddle_button`. Paddle.js detectará esta clase y mostrará el pago superpuesto cuando se haga clic en el enlace:

```blade
<?php
$items = $checkout->getItems();
$customer = $checkout->getCustomer();
$custom = $checkout->getCustomData();
?>

<a
    href='#!'
    class='paddle_button'
    data-items='{!! json_encode($items) !!}'
    @if ($customer) data-customer-id='{{ $customer->paddle_id }}' @endif
    @if ($custom) data-custom-data='{{ json_encode($custom) }}' @endif
    @if ($returnUrl = $checkout->getReturnUrl()) data-success-url='{{ $returnUrl }}' @endif
>
    Buy Product
</a>
```

<a name="inline-checkout"></a>
### Pago en línea

Si no quieres utilizar el widget de pago en estilo "superpuesto" de Paddle, Paddle también ofrece la opción de mostrar el widget en línea. Aunque este enfoque no te permite ajustar ninguno de los campos HTML del pago, te permite incrustar el widget dentro de tu aplicación.

Para que te resulte fácil empezar con el pago en línea, Cashier incluye un componente de Blade `paddle-checkout`. Para empezar, debes [generar una sesión de pago](#overlay-checkout):

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

Después, puedes pasar la sesión de pago al atributo `checkout` del componente:

```blade
<x-paddle-checkout :checkout="$checkout" class="w-full" />
```

Para ajustar la altura del componente de pago en línea, puedes pasar el atributo `height` al componente de Blade:

```blade
<x-paddle-checkout :checkout="$checkout" class="w-full" height="500" />
```

Consulta la [guía de pago en línea](https://developer.paddle.com/build/checkout/build-branded-inline-checkout) de Paddle y los [ajustes de pago disponibles](https://developer.paddle.com/build/checkout/set-up-checkout-default-settings) para obtener más detalles sobre las opciones de personalización del pago en línea.

<a name="manually-rendering-an-inline-checkout"></a>
#### Representación manual de un pago en línea

También puedes representar manualmente un pago en línea sin utilizar los componentes de Blade integrados de Laravel. Para empezar, genera la sesión de pago [como se demuestra en los ejemplos anteriores](#inline-checkout):

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $user->checkout('pri_34567')
        ->returnTo(route('dashboard'));

    return view('billing', ['checkout' => $checkout]);
});
```

A continuación, puedes utilizar Paddle.js para inicializar el pago. En este ejemplo, lo demostraremos utilizando [Alpine.js](https://github.com/alpinejs/alpine); sin embargo, puedes modificar libremente este ejemplo para tu propio stack de frontend:

```blade
<?php
$options = $checkout->options();

$options['settings']['frameTarget'] = 'paddle-checkout';
$options['settings']['frameInitialHeight'] = 366;
?>

<div class="paddle-checkout" x-data="{}" x-init="
    Paddle.Checkout.open(@json($options));
">
</div>
```

<a name="guest-checkouts"></a>
### Pagos de invitados

A veces, es posible que necesites crear una sesión de pago para usuarios que no necesitan una cuenta en tu aplicación. Para hacerlo, puedes utilizar el método `guest`:

```php
use Illuminate\Http\Request;
use Laravel\Paddle\Checkout;

Route::get('/buy', function (Request $request) {
    $checkout = Checkout::guest(['pri_34567'])
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

Después, puedes proporcionar la sesión de pago a los componentes de Blade [botón de Paddle](#overlay-checkout) o [pago en línea](#inline-checkout).

<a name="price-previews"></a>
## Vistas previas de precios

Paddle te permite personalizar los precios por moneda, lo que esencialmente te permite configurar precios diferentes para distintos países. Cashier Paddle te permite recuperar todos estos precios utilizando el método `previewPrices`. Este método acepta los ID de precio para los que deseas recuperar precios:

```php
use Laravel\Paddle\Cashier;

$prices = Cashier::previewPrices(['pri_123', 'pri_456']);
```

La moneda se determinará en función de la dirección IP de la solicitud; sin embargo, opcionalmente puedes proporcionar un país específico para recuperar precios:

```php
use Laravel\Paddle\Cashier;

$prices = Cashier::previewPrices(['pri_123', 'pri_456'], ['address' => [
    'country_code' => 'BE',
    'postal_code' => '1234',
]]);
```

Después de recuperar los precios, puedes mostrarlos como desees:

```blade
<ul>
    @foreach ($prices as $price)
        <li>{{ $price->product['name'] }} - {{ $price->total() }}</li>
    @endforeach
</ul>
```

También puedes mostrar el precio subtotal y el importe del impuesto por separado:

```blade
<ul>
    @foreach ($prices as $price)
        <li>{{ $price->product['name'] }} - {{ $price->subtotal() }} (+ {{ $price->tax() }} tax)</li>
    @endforeach
</ul>
```

Para obtener más información, [consulta la documentación de la API de Paddle sobre las vistas previas de precios](https://developer.paddle.com/api-reference/pricing-preview/preview-prices).

<a name="customer-price-previews"></a>
### Vistas previas de precios para clientes

Si un usuario ya es cliente y te gustaría mostrar los precios que se le aplican, puedes hacerlo recuperando los precios directamente desde la instancia del cliente:

```php
use App\Models\User;

$prices = User::find(1)->previewPrices(['pri_123', 'pri_456']);
```

Internamente, Cashier utilizará el ID de cliente del usuario para recuperar los precios en su moneda. Por ejemplo, un usuario que vive en Estados Unidos verá precios en dólares estadounidenses, mientras que un usuario en Bélgica verá precios en euros. Si no se encuentra una moneda coincidente, se utilizará la moneda predeterminada del producto. Puedes personalizar todos los precios de un producto o plan de suscripción en el panel de control de Paddle.

<a name="price-discounts"></a>
### Descuentos

También puedes optar por mostrar los precios después de un descuento. Al llamar al método `previewPrices`, proporcionas el ID del descuento mediante la opción `discount_id`:

```php
use Laravel\Paddle\Cashier;

$prices = Cashier::previewPrices(['pri_123', 'pri_456'], [
    'discount_id' => 'dsc_123'
]);
```

A continuación, muestra los precios calculados:

```blade
<ul>
    @foreach ($prices as $price)
        <li>{{ $price->product['name'] }} - {{ $price->total() }}</li>
    @endforeach
</ul>
```

<a name="customers"></a>
## Clientes

<a name="customer-defaults"></a>
### Valores predeterminados del cliente

Cashier te permite definir algunos valores predeterminados útiles para tus clientes al crear sesiones de pago. Establecer estos valores predeterminados te permite rellenar previamente la dirección de correo electrónico y el nombre de un cliente para que pueda pasar inmediatamente a la parte de pago del widget de pago. Puedes establecer estos valores predeterminados sobrescribiendo los siguientes métodos en tu modelo facturable:

```php
/**
 * Get the customer's name to associate with Paddle.
 */
public function paddleName(): string|null
{
    return $this->name;
}

/**
 * Get the customer's email address to associate with Paddle.
 */
public function paddleEmail(): string|null
{
    return $this->email;
}
```

Estos valores predeterminados se utilizarán para cada acción en Cashier que genere una [sesión de pago](#checkout-sessions).

<a name="retrieving-customers"></a>
### Recuperación de clientes

Puedes recuperar un cliente por su ID de cliente de Paddle utilizando el método `Cashier::findBillable`. Este método devolverá una instancia del modelo facturable:

```php
use Laravel\Paddle\Cashier;

$user = Cashier::findBillable($customerId);
```

<a name="creating-customers"></a>
### Creación de clientes

En ocasiones, es posible que desees crear un cliente de Paddle sin iniciar una suscripción. Puedes lograrlo utilizando el método `createAsCustomer`:

```php
$customer = $user->createAsCustomer();
```

Se devuelve una instancia de `Laravel\Paddle\Customer`. Una vez creado el cliente en Paddle, puedes iniciar una suscripción en una fecha posterior. Puedes proporcionar un arreglo opcional `$options` para pasar cualquier [parámetro adicional de creación de cliente compatible con la API de Paddle](https://developer.paddle.com/api-reference/customers/create-customer):

```php
$customer = $user->createAsCustomer($options);
```

<a name="subscriptions"></a>
## Suscripciones

<a name="creating-subscriptions"></a>
### Creación de suscripciones

Para crear una suscripción, primero recupera una instancia de tu modelo facturable desde tu base de datos, que normalmente será una instancia de `App\Models\User`. Una vez que hayas recuperado la instancia del modelo, puedes utilizar el método `subscribe` para crear la sesión de pago del modelo:

```php
use Illuminate\Http\Request;

Route::get('/user/subscribe', function (Request $request) {
    $checkout = $request->user()->subscribe($premium = 'pri_123', 'default')
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

El primer argumento proporcionado al método `subscribe` es el precio específico al que se está suscribiendo el usuario. Este valor debe corresponderse con el identificador del precio en Paddle. El método `returnTo` acepta una URL a la que tu usuario será redirigido después de completar correctamente el pago. El segundo argumento pasado al método `subscribe` debe ser el "tipo" interno de la suscripción. Si tu aplicación solo ofrece una única suscripción, podrías llamarlo `default` o `primary`. Este tipo de suscripción es solo para uso interno de la aplicación y no está pensado para mostrarse a los usuarios. Además, no debe contener espacios y nunca debe cambiarse después de crear la suscripción.

También puedes proporcionar un arreglo de metadatos personalizados sobre la suscripción utilizando el método `customData`:

```php
$checkout = $request->user()->subscribe($premium = 'pri_123', 'default')
    ->customData(['key' => 'value'])
    ->returnTo(route('home'));
```

Una vez creada una sesión de pago de suscripción, la sesión de pago puede proporcionarse al [componente de Blade](#overlay-checkout) `paddle-button` incluido con Cashier Paddle:

```blade
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Subscribe
</x-paddle-button>
```

Después de que el usuario haya finalizado su pago, Paddle enviará un webhook `subscription_created`. Cashier recibirá este webhook y configurará la suscripción para tu cliente. Para asegurarte de que tu aplicación reciba y gestione correctamente todos los webhooks, asegúrate de haber [configurado correctamente la gestión de webhooks](#handling-paddle-webhooks).

<a name="checking-subscription-status"></a>
### Comprobación del estado de la suscripción

Una vez que un usuario está suscrito a tu aplicación, puedes comprobar su estado de suscripción utilizando distintos métodos convenientes. Primero, el método `subscribed` devuelve `true` si el usuario tiene una suscripción válida, incluso si la suscripción se encuentra actualmente dentro de su periodo de prueba:

```php
if ($user->subscribed()) {
    // ...
}
```

Si tu aplicación ofrece múltiples suscripciones, puedes especificar la suscripción al invocar el método `subscribed`:

```php
if ($user->subscribed('default')) {
    // ...
}
```

El método `subscribed` también es un gran candidato para un [middleware de ruta](/docs/{{version}}/middleware), lo que te permite filtrar el acceso a rutas y controladores en función del estado de suscripción del usuario:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureUserIsSubscribed
{
    /**
     * Handle an incoming request.
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        if ($request->user() && ! $request->user()->subscribed()) {
            // This user is not a paying customer...
            return redirect('/billing');
        }

        return $next($request);
    }
}
```

Si deseas determinar si un usuario sigue dentro de su periodo de prueba, puedes utilizar el método `onTrial`. Este método puede ser útil para determinar si debes mostrarle al usuario una advertencia de que todavía está en su periodo de prueba:

```php
if ($user->subscription()->onTrial()) {
    // ...
}
```

El método `subscribedToPrice` puede utilizarse para determinar si el usuario está suscrito a un plan determinado en función de un ID de precio de Paddle determinado. En este ejemplo, determinaremos si la suscripción `default` del usuario está suscrita activamente al precio mensual:

```php
if ($user->subscribedToPrice($monthly = 'pri_123', 'default')) {
    // ...
}
```

El método `recurring` puede utilizarse para determinar si el usuario tiene actualmente una suscripción activa y ya no está dentro de su periodo de prueba ni en un periodo de gracia:

```php
if ($user->subscription()->recurring()) {
    // ...
}
```

<a name="canceled-subscription-status"></a>
#### Estado de suscripción cancelada

Para determinar si el usuario fue una vez suscriptor activo pero ha cancelado su suscripción, puedes utilizar el método `canceled`:

```php
if ($user->subscription()->canceled()) {
    // ...
}
```

También puedes determinar si un usuario ha cancelado su suscripción, pero todavía está en su "periodo de gracia" hasta que la suscripción expire por completo. Por ejemplo, si un usuario cancela una suscripción el 5 de marzo que originalmente estaba previsto que expirara el 10 de marzo, el usuario está en su "periodo de gracia" hasta el 10 de marzo. Además, el método `subscribed` seguirá devolviendo `true` durante este tiempo:

```php
if ($user->subscription()->onGracePeriod()) {
    // ...
}
```

<a name="past-due-status"></a>
#### Estado de pago vencido

Si un pago falla para una suscripción, se marcará como `past_due`. Cuando tu suscripción está en este estado, no estará activa hasta que el cliente haya actualizado su información de pago. Puedes determinar si una suscripción está vencida utilizando el método `pastDue` en la instancia de la suscripción:

```php
if ($user->subscription()->pastDue()) {
    // ...
}
```

Cuando una suscripción está vencida, debes indicar al usuario que [actualice su información de pago](#updating-payment-information).

Si deseas que las suscripciones sigan considerándose válidas cuando están en estado `past_due`, puedes utilizar el método `keepPastDueSubscriptionsActive` proporcionado por Cashier. Normalmente, este método debe llamarse en el método `register` de tu `AppServiceProvider`:

```php
use Laravel\Paddle\Cashier;

/**
 * Register any application services.
 */
public function register(): void
{
    Cashier::keepPastDueSubscriptionsActive();
}
```

> [!WARNING]
> Cuando una suscripción está en estado `past_due` no puede cambiarse hasta que se haya actualizado la información de pago. Por tanto, los métodos `swap` y `updateQuantity` lanzarán una excepción cuando la suscripción esté en estado `past_due`.

<a name="subscription-scopes"></a>
#### Alcances de suscripción

La mayoría de los estados de suscripción también están disponibles como alcances de consulta para que puedas consultar fácilmente tu base de datos en busca de suscripciones que se encuentren en un estado determinado:

```php
// Get all valid subscriptions...
$subscriptions = Subscription::query()->valid()->get();

// Get all of the canceled subscriptions for a user...
$subscriptions = $user->subscriptions()->canceled()->get();
```

A continuación se muestra una lista completa de los alcances disponibles:

```php
Subscription::query()->valid();
Subscription::query()->onTrial();
Subscription::query()->expiredTrial();
Subscription::query()->notOnTrial();
Subscription::query()->active();
Subscription::query()->recurring();
Subscription::query()->pastDue();
Subscription::query()->paused();
Subscription::query()->notPaused();
Subscription::query()->onPausedGracePeriod();
Subscription::query()->notOnPausedGracePeriod();
Subscription::query()->canceled();
Subscription::query()->notCanceled();
Subscription::query()->onGracePeriod();
Subscription::query()->notOnGracePeriod();
```

<a name="subscription-single-charges"></a>
### Cargos únicos de suscripción

Los cargos únicos de suscripción te permiten cobrar a los suscriptores un cargo único además de sus suscripciones. Debes proporcionar uno o varios ID de precio al invocar el método `charge`:

```php
// Charge a single price...
$response = $user->subscription()->charge('pri_123');

// Charge multiple prices at once...
$response = $user->subscription()->charge(['pri_123', 'pri_456']);
```

El método `charge` no cobrará realmente al cliente hasta el siguiente intervalo de facturación de su suscripción. Si deseas cobrar al cliente inmediatamente, puedes utilizar el método `chargeAndInvoice` en su lugar:

```php
$response = $user->subscription()->chargeAndInvoice('pri_123');
```

<a name="updating-payment-information"></a>
### Actualización de la información de pago

Paddle siempre guarda un método de pago por suscripción. Si quieres actualizar el método de pago predeterminado de una suscripción, debes redirigir a tu cliente a la página de actualización de método de pago alojada por Paddle utilizando el método `redirectToUpdatePaymentMethod` en el modelo de suscripción:

```php
use Illuminate\Http\Request;

Route::get('/update-payment-method', function (Request $request) {
    $user = $request->user();

    return $user->subscription()->redirectToUpdatePaymentMethod();
});
```

Cuando un usuario haya terminado de actualizar su información, Paddle enviará un webhook `subscription_updated` y los detalles de la suscripción se actualizarán en la base de datos de tu aplicación.

<a name="changing-plans"></a>
### Cambio de planes

Después de que un usuario se haya suscrito a tu aplicación, es posible que en ocasiones desee cambiar a un nuevo plan de suscripción. Para actualizar el plan de suscripción de un usuario, debes pasar el identificador del precio de Paddle al método `swap` de la suscripción:

```php
use App\Models\User;

$user = User::find(1);

$user->subscription()->swap($premium = 'pri_456');
```

Si deseas intercambiar planes y facturar inmediatamente al usuario en lugar de esperar a su siguiente ciclo de facturación, puedes utilizar el método `swapAndInvoice`:

```php
$user = User::find(1);

$user->subscription()->swapAndInvoice($premium = 'pri_456');
```

<a name="prorations"></a>
#### Prorrateos

De forma predeterminada, Paddle prorratea los cargos al intercambiar planes. El método `noProrate` puede utilizarse para actualizar las suscripciones sin prorratear los cargos:

```php
$user->subscription('default')->noProrate()->swap($premium = 'pri_456');
```

Si deseas desactivar el prorrateo y facturar a los clientes inmediatamente, puedes utilizar el método `swapAndInvoice` en combinación con `noProrate`:

```php
$user->subscription('default')->noProrate()->swapAndInvoice($premium = 'pri_456');
```

O, para no cobrar a tu cliente por un cambio de suscripción, puedes utilizar el método `doNotBill`:

```php
$user->subscription('default')->doNotBill()->swap($premium = 'pri_456');
```

Para obtener más información sobre las políticas de prorrateo de Paddle, consulta la [documentación sobre el prorrateo](https://developer.paddle.com/concepts/subscriptions/proration) de Paddle.

<a name="subscription-quantity"></a>
### Cantidad de la suscripción

A veces, las suscripciones se ven afectadas por la "cantidad". Por ejemplo, una aplicación de gestión de proyectos podría cobrar 10 dólares al mes por proyecto. Para incrementar o decrementar fácilmente la cantidad de tu suscripción, utiliza los métodos `incrementQuantity` y `decrementQuantity`:

```php
$user = User::find(1);

$user->subscription()->incrementQuantity();

// Add five to the subscription's current quantity...
$user->subscription()->incrementQuantity(5);

$user->subscription()->decrementQuantity();

// Subtract five from the subscription's current quantity...
$user->subscription()->decrementQuantity(5);
```

Como alternativa, puedes establecer una cantidad específica utilizando el método `updateQuantity`:

```php
$user->subscription()->updateQuantity(10);
```

El método `noProrate` puede utilizarse para actualizar la cantidad de la suscripción sin prorratear los cargos:

```php
$user->subscription()->noProrate()->updateQuantity(10);
```

<a name="quantities-for-subscription-with-multiple-products"></a>
#### Cantidades para suscripciones con múltiples productos

Si tu suscripción es una [suscripción con múltiples productos](#subscriptions-with-multiple-products), debes pasar el ID del precio cuya cantidad deseas incrementar o decrementar como segundo argumento a los métodos de incremento / decremento:

```php
$user->subscription()->incrementQuantity(1, 'price_chat');
```

<a name="subscriptions-with-multiple-products"></a>
### Suscripciones con múltiples productos

La [suscripción con múltiples productos](https://developer.paddle.com/build/subscriptions/add-remove-products-prices-addons) te permite asignar múltiples productos facturables a una única suscripción. Por ejemplo, imagina que estás creando una aplicación de "helpdesk" (mesa de ayuda) de servicio al cliente que tiene un precio base de suscripción de 10 dólares al mes, pero ofrece un producto complementario de chat en vivo por 15 dólares adicionales al mes.

Al crear sesiones de pago de suscripción, puedes especificar múltiples productos para una suscripción determinada pasando un arreglo de precios como primer argumento al método `subscribe`:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $checkout = $request->user()->subscribe([
        'price_monthly',
        'price_chat',
    ]);

    return view('billing', ['checkout' => $checkout]);
});
```

En el ejemplo anterior, el cliente tendrá dos precios asociados a su suscripción `default`. Ambos precios se cobrarán en sus respectivos intervalos de facturación. Si es necesario, puedes pasar un arreglo asociativo de pares clave / valor para indicar una cantidad específica para cada precio:

```php
$user = User::find(1);

$checkout = $user->subscribe(['price_monthly', 'price_chat' => 5]);
```

Si deseas añadir otro precio a una suscripción existente, debes utilizar el método `swap` de la suscripción. Al invocar el método `swap`, también debes incluir los precios y cantidades actuales de la suscripción:

```php
$user = User::find(1);

$user->subscription()->swap(['price_chat', 'price_original' => 2]);
```

El ejemplo anterior añadirá el nuevo precio, pero el cliente no será cobrado por él hasta su siguiente ciclo de facturación. Si deseas cobrar al cliente inmediatamente, puedes utilizar el método `swapAndInvoice`:

```php
$user->subscription()->swapAndInvoice(['price_chat', 'price_original' => 2]);
```

Puedes eliminar precios de las suscripciones utilizando el método `swap` y omitiendo el precio que deseas eliminar:

```php
$user->subscription()->swap(['price_original' => 2]);
```

> [!WARNING]
> No puedes eliminar el último precio de una suscripción. En su lugar, simplemente debes cancelar la suscripción.

<a name="multiple-subscriptions"></a>
### Suscripciones múltiples

Paddle permite a tus clientes tener múltiples suscripciones simultáneamente. Por ejemplo, puedes gestionar un gimnasio que ofrece una suscripción de natación y una suscripción de levantamiento de pesas, y cada suscripción puede tener precios diferentes. Por supuesto, los clientes deberían poder suscribirse a uno o a ambos planes.

Cuando tu aplicación crea suscripciones, puedes proporcionar el tipo de la suscripción al método `subscribe` como segundo argumento. El tipo puede ser cualquier cadena que represente el tipo de suscripción que el usuario está iniciando:

```php
use Illuminate\Http\Request;

Route::post('/swimming/subscribe', function (Request $request) {
    $checkout = $request->user()->subscribe($swimmingMonthly = 'pri_123', 'swimming');

    return view('billing', ['checkout' => $checkout]);
});
```

En este ejemplo, iniciamos una suscripción mensual de natación para el cliente. Sin embargo, es posible que desee intercambiarla por una suscripción anual en un momento posterior. Al ajustar la suscripción del cliente, podemos simplemente intercambiar el precio en la suscripción `swimming`:

```php
$user->subscription('swimming')->swap($swimmingYearly = 'pri_456');
```

Por supuesto, también puedes cancelar la suscripción por completo:

```php
$user->subscription('swimming')->cancel();
```

<a name="pausing-subscriptions"></a>
### Pausa de suscripciones

Para pausar una suscripción, llama al método `pause` en la suscripción del usuario:

```php
$user->subscription()->pause();
```

Cuando una suscripción está pausada, Cashier establecerá automáticamente la columna `paused_at` en tu base de datos. Esta columna se utiliza para determinar cuándo el método `paused` debe empezar a devolver `true`. Por ejemplo, si un cliente pausa una suscripción el 1 de marzo, pero la suscripción no estaba programada para renovarse hasta el 5 de marzo, el método `paused` seguirá devolviendo `false` hasta el 5 de marzo. Esto se debe a que normalmente se permite a un usuario seguir utilizando una aplicación hasta el final de su ciclo de facturación.

De forma predeterminada, la pausa se produce en el siguiente intervalo de facturación para que el cliente pueda utilizar el resto del periodo que ya pagó. Si quieres pausar una suscripción inmediatamente, puedes utilizar el método `pauseNow`:

```php
$user->subscription()->pauseNow();
```

Utilizando el método `pauseUntil`, puedes pausar la suscripción hasta un momento específico:

```php
$user->subscription()->pauseUntil(now()->plus(months: 1));
```

O puedes utilizar el método `pauseNowUntil` para pausar la suscripción inmediatamente hasta un momento determinado:

```php
$user->subscription()->pauseNowUntil(now()->plus(months: 1));
```

Puedes determinar si un usuario ha pausado su suscripción pero todavía está en su "periodo de gracia" utilizando el método `onPausedGracePeriod`:

```php
if ($user->subscription()->onPausedGracePeriod()) {
    // ...
}
```

Para reanudar una suscripción pausada, puedes invocar el método `resume` en la suscripción:

```php
$user->subscription()->resume();
```

> [!WARNING]
> Una suscripción no puede modificarse mientras está pausada. Si quieres intercambiarla por un plan diferente o actualizar las cantidades, primero debes reanudar la suscripción.

<a name="canceling-subscriptions"></a>
### Cancelación de suscripciones

Para cancelar una suscripción, llama al método `cancel` en la suscripción del usuario:

```php
$user->subscription()->cancel();
```

Cuando se cancela una suscripción, Cashier establecerá automáticamente la columna `ends_at` en tu base de datos. Esta columna se utiliza para determinar cuándo el método `subscribed` debe empezar a devolver `false`. Por ejemplo, si un cliente cancela una suscripción el 1 de marzo, pero la suscripción no estaba programada para terminar hasta el 5 de marzo, el método `subscribed` seguirá devolviendo `true` hasta el 5 de marzo. Esto se hace porque normalmente se permite a un usuario seguir utilizando una aplicación hasta el final de su ciclo de facturación.

Puedes determinar si un usuario ha cancelado su suscripción pero todavía está en su "periodo de gracia" utilizando el método `onGracePeriod`:

```php
if ($user->subscription()->onGracePeriod()) {
    // ...
}
```

Si deseas cancelar una suscripción inmediatamente, puedes llamar al método `cancelNow` en la suscripción:

```php
$user->subscription()->cancelNow();
```

Para evitar que una suscripción en su periodo de gracia se cancele, puedes invocar el método `stopCancelation`:

```php
$user->subscription()->stopCancelation();
```

> [!WARNING]
> Las suscripciones de Paddle no pueden reanudarse después de la cancelación. Si tu cliente desea reanudar su suscripción, tendrá que crear una nueva suscripción.

<a name="subscription-trials"></a>
## Periodos de prueba de suscripción

<a name="with-payment-method-up-front"></a>
### Con método de pago por adelantado

Si deseas ofrecer periodos de prueba a tus clientes recopilando aún la información del método de pago por adelantado, debes establecer un tiempo de prueba en el panel de Paddle en el precio al que se está suscribiendo tu cliente. Después, inicia la sesión de pago como de costumbre:

```php
use Illuminate\Http\Request;

Route::get('/user/subscribe', function (Request $request) {
    $checkout = $request->user()
        ->subscribe('pri_monthly')
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

Cuando tu aplicación reciba el evento `subscription_created`, Cashier establecerá la fecha de finalización del periodo de prueba en el registro de la suscripción dentro de la base de datos de tu aplicación, además de indicar a Paddle que no comience a cobrar al cliente hasta después de esa fecha.

> [!WARNING]
> Si la suscripción del cliente no se cancela antes de la fecha de finalización del periodo de prueba, se le cobrará tan pronto como expire el periodo de prueba, por lo que debes asegurarte de notificar a tus usuarios su fecha de finalización del periodo de prueba.

Puedes determinar si el usuario está dentro de su periodo de prueba utilizando el método `onTrial` de la instancia del usuario:

```php
if ($user->onTrial()) {
    // ...
}
```

Para determinar si un periodo de prueba existente ha expirado, puedes utilizar los métodos `hasExpiredTrial`:

```php
if ($user->hasExpiredTrial()) {
    // ...
}
```

Para determinar si un usuario está en periodo de prueba para un tipo de suscripción específico, puedes proporcionar el tipo a los métodos `onTrial` o `hasExpiredTrial`:

```php
if ($user->onTrial('default')) {
    // ...
}

if ($user->hasExpiredTrial('default')) {
    // ...
}
```

<a name="without-payment-method-up-front"></a>
### Sin método de pago por adelantado

Si deseas ofrecer periodos de prueba sin recopilar la información del método de pago del usuario por adelantado, puedes establecer la columna `trial_ends_at` en el registro de cliente adjunto a tu usuario con la fecha de finalización del periodo de prueba deseada. Esto suele hacerse durante el registro del usuario:

```php
use App\Models\User;

$user = User::create([
    // ...
]);

$user->createAsCustomer([
    'trial_ends_at' => now()->plus(days: 10)
]);
```

Cashier se refiere a este tipo de prueba como "prueba genérica", ya que no está asociada a ninguna suscripción existente. El método `onTrial` en la instancia `User` devolverá `true` si la fecha actual no ha pasado el valor de `trial_ends_at`:

```php
if ($user->onTrial()) {
    // User is within their trial period...
}
```

Una vez que estés listo para crear una suscripción real para el usuario, puedes utilizar el método `subscribe` como de costumbre:

```php
use Illuminate\Http\Request;

Route::get('/user/subscribe', function (Request $request) {
    $checkout = $request->user()
        ->subscribe('pri_monthly')
        ->returnTo(route('home'));

    return view('billing', ['checkout' => $checkout]);
});
```

Para recuperar la fecha de finalización del periodo de prueba del usuario, puedes utilizar el método `trialEndsAt`. Este método devolverá una instancia de fecha de Carbon si un usuario está en un periodo de prueba o `null` si no lo está. También puedes pasar un parámetro opcional de tipo de suscripción si deseas obtener la fecha de finalización del periodo de prueba para una suscripción específica distinta de la predeterminada:

```php
if ($user->onTrial('default')) {
    $trialEndsAt = $user->trialEndsAt();
}
```

Puedes utilizar el método `onGenericTrial` si deseas saber específicamente que el usuario está dentro de su periodo de prueba "genérica" y todavía no ha creado una suscripción real:

```php
if ($user->onGenericTrial()) {
    // User is within their "generic" trial period...
}
```

<a name="extend-or-activate-a-trial"></a>
### Extender o activar un periodo de prueba

Puedes extender un periodo de prueba existente en una suscripción invocando el método `extendTrial` y especificando el momento en que debe terminar el periodo de prueba:

```php
$user->subscription()->extendTrial(now()->plus(days: 5));
```

O puedes activar inmediatamente una suscripción finalizando su periodo de prueba llamando al método `activate` en la suscripción:

```php
$user->subscription()->activate();
```

<a name="handling-paddle-webhooks"></a>
## Gestión de webhooks de Paddle

Paddle puede notificar a tu aplicación de diversos eventos mediante webhooks. De forma predeterminada, el proveedor de servicios de Cashier registra una ruta que apunta al controlador de webhook de Cashier. Este controlador gestionará todas las solicitudes de webhook entrantes.

De forma predeterminada, este controlador gestionará automáticamente la cancelación de suscripciones con demasiados cargos fallidos, las actualizaciones de suscripciones y los cambios de método de pago; sin embargo, como pronto descubriremos, puedes extender este controlador para gestionar cualquier evento de webhook de Paddle que desees.

Para asegurarte de que tu aplicación pueda gestionar los webhooks de Paddle, asegúrate de [configurar la URL del webhook en el panel de control de Paddle](https://vendors.paddle.com/notifications-v2). De forma predeterminada, el controlador de webhook de Cashier responde a la ruta de URL `/paddle/webhook`. La lista completa de todos los webhooks que debes habilitar en el panel de control de Paddle es:

- Cliente actualizado
- Transacción completada
- Transacción actualizada
- Suscripción creada
- Suscripción actualizada
- Suscripción pausada
- Suscripción cancelada

> [!WARNING]
> Asegúrate de proteger las solicitudes entrantes con el middleware de [verificación de firma de webhook](/docs/{{version}}/cashier-paddle#verifying-webhook-signatures) incluido con Cashier.

<a name="webhooks-csrf-protection"></a>
#### Webhooks y protección CSRF

Dado que los webhooks de Paddle necesitan omitir la [protección CSRF](/docs/{{version}}/csrf) de Laravel, debes asegurarte de que Laravel no intente verificar el token CSRF para los webhooks entrantes de Paddle. Para lograrlo, debes excluir `paddle/*` de la protección CSRF en el archivo `bootstrap/app.php` de tu aplicación:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'paddle/*',
    ]);
})
```

<a name="webhooks-local-development"></a>
#### Webhooks y desarrollo local

Para que Paddle pueda enviar webhooks a tu aplicación durante el desarrollo local, tendrás que exponer tu aplicación mediante un servicio para compartir sitios como [Ngrok](https://ngrok.com/) o [Expose](https://expose.dev/docs/introduction). Si estás desarrollando tu aplicación localmente utilizando [Laravel Sail](/docs/{{version}}/sail), puedes utilizar el [comando para compartir sitios](/docs/{{version}}/sail#sharing-your-site) de Sail.

<a name="defining-webhook-event-handlers"></a>
### Definición de manejadores de eventos de webhook

Cashier gestiona automáticamente la cancelación de suscripciones por cargos fallidos y otros webhooks comunes de Paddle. Sin embargo, si tienes eventos de webhook adicionales que deseas gestionar, puedes hacerlo escuchando los siguientes eventos enviados por Cashier:

- `Laravel\Paddle\Events\WebhookReceived`
- `Laravel\Paddle\Events\WebhookHandled`

Ambos eventos contienen la carga útil completa del webhook de Paddle. Por ejemplo, si deseas gestionar el webhook `transaction.billed`, puedes registrar un [oyente](/docs/{{version}}/events#defining-listeners) que gestione el evento:

```php
<?php

namespace App\Listeners;

use Laravel\Paddle\Events\WebhookReceived;

class PaddleEventListener
{
    /**
     * Handle received Paddle webhooks.
     */
    public function handle(WebhookReceived $event): void
    {
        if ($event->payload['event_type'] === 'transaction.billed') {
            // Handle the incoming event...
        }
    }
}
```

Cashier también emite eventos dedicados al tipo del webhook recibido. Además de la carga útil completa procedente de Paddle, también contienen los modelos relevantes que se utilizaron para procesar el webhook, como el modelo facturable, la suscripción o el recibo:

<div class="content-list" markdown="1">

- `Laravel\Paddle\Events\CustomerUpdated`
- `Laravel\Paddle\Events\TransactionCompleted`
- `Laravel\Paddle\Events\TransactionUpdated`
- `Laravel\Paddle\Events\SubscriptionCreated`
- `Laravel\Paddle\Events\SubscriptionUpdated`
- `Laravel\Paddle\Events\SubscriptionPaused`
- `Laravel\Paddle\Events\SubscriptionCanceled`

</div>

También puedes sobrescribir la ruta de webhook predeterminada e integrada definiendo la variable de entorno `CASHIER_WEBHOOK` en el archivo `.env` de tu aplicación. Este valor debe ser la URL completa de tu ruta de webhook y necesita coincidir con la URL establecida en tu panel de control de Paddle:

```ini
CASHIER_WEBHOOK=https://example.com/my-paddle-webhook-url
```

<a name="verifying-webhook-signatures"></a>
### Verificación de firmas de webhook

Para proteger tus webhooks, puedes utilizar [las firmas de webhook de Paddle](https://developer.paddle.com/webhooks/signature-verification). Para mayor comodidad, Cashier incluye automáticamente un middleware que valida que la solicitud de webhook entrante de Paddle sea válida.

Para habilitar la verificación de webhook, asegúrate de que la variable de entorno `PADDLE_WEBHOOK_SECRET` esté definida en el archivo `.env` de tu aplicación. El secreto del webhook puede recuperarse desde el panel de tu cuenta de Paddle.

<a name="single-charges"></a>
## Cargos únicos

<a name="charging-for-products"></a>
### Cobro por productos

Si deseas iniciar una compra de producto para un cliente, puedes utilizar el método `checkout` en una instancia de modelo facturable para generar una sesión de pago para la compra. El método `checkout` acepta uno o varios ID de precio. Si es necesario, puede utilizarse un arreglo asociativo para proporcionar la cantidad del producto que se está comprando:

```php
use Illuminate\Http\Request;

Route::get('/buy', function (Request $request) {
    $checkout = $request->user()->checkout(['pri_tshirt', 'pri_socks' => 5]);

    return view('buy', ['checkout' => $checkout]);
});
```

Después de generar la sesión de pago, puedes utilizar el [componente de Blade](#overlay-checkout) `paddle-button` proporcionado por Cashier para permitir que el usuario vea el widget de pago de Paddle y complete la compra:

```blade
<x-paddle-button :checkout="$checkout" class="px-8 py-4">
    Buy
</x-paddle-button>
```

Una sesión de pago tiene un método `customData`, que te permite pasar cualquier dato personalizado que desees a la creación de la transacción subyacente. Consulta [la documentación de Paddle](https://developer.paddle.com/build/transactions/custom-data) para obtener más información sobre las opciones disponibles al pasar datos personalizados:

```php
$checkout = $user->checkout('pri_tshirt')
    ->customData([
        'custom_option' => $value,
    ]);
```

<a name="refunding-transactions"></a>
### Reembolso de transacciones

Reembolsar transacciones devolverá el importe reembolsado al método de pago de tu cliente que se utilizó en el momento de la compra. Si necesitas reembolsar una compra de Paddle, puedes utilizar el método `refund` en un modelo `Cashier\Paddle\Transaction`. Este método acepta un motivo como primer argumento, uno o varios ID de precio a reembolsar con importes opcionales como un arreglo asociativo. Puedes recuperar las transacciones de un modelo facturable determinado utilizando el método `transactions`.

Por ejemplo, imaginemos que queremos reembolsar una transacción específica para los precios `pri_123` y `pri_456`. Queremos reembolsar por completo `pri_123`, pero solo reembolsar dos dólares por `pri_456`:

```php
use App\Models\User;

$user = User::find(1);

$transaction = $user->transactions()->first();

$response = $transaction->refund('Accidental charge', [
    'pri_123', // Fully refund this price...
    'pri_456' => 200, // Only partially refund this price...
]);
```

El ejemplo anterior reembolsa elementos de línea específicos de una transacción. Si quieres reembolsar la transacción completa, simplemente proporciona un motivo:

```php
$response = $transaction->refund('Accidental charge');
```

Para obtener más información sobre los reembolsos, consulta [la documentación de Paddle sobre reembolsos](https://developer.paddle.com/build/transactions/create-transaction-adjustments).

> [!WARNING]
> Los reembolsos siempre deben ser aprobados por Paddle antes de procesarse por completo.

<a name="crediting-transactions"></a>
### Abono de transacciones

Al igual que el reembolso, también puedes abonar transacciones. Abonar transacciones añadirá los fondos al saldo del cliente para que puedan utilizarse en compras futuras. Las transacciones solo pueden abonarse para transacciones cobradas manualmente y no para transacciones cobradas automáticamente (como las suscripciones), ya que Paddle gestiona automáticamente los créditos de suscripción:

```php
$transaction = $user->transactions()->first();

// Credit a specific line item fully...
$response = $transaction->credit('Compensation', 'pri_123');
```

Para obtener más información, [consulta la documentación de Paddle sobre el abono](https://developer.paddle.com/build/transactions/create-transaction-adjustments).

> [!WARNING]
> Los créditos solo pueden aplicarse a transacciones cobradas manualmente. Las transacciones cobradas automáticamente las abona Paddle.

<a name="transactions"></a>
## Transacciones

Puedes recuperar fácilmente un arreglo con las transacciones de un modelo facturable mediante la propiedad `transactions`:

```php
use App\Models\User;

$user = User::find(1);

$transactions = $user->transactions;
```

Las transacciones representan pagos por tus productos y compras y van acompañadas de facturas. Solo las transacciones completadas se almacenan en la base de datos de tu aplicación.

Al enumerar las transacciones de un cliente, puedes utilizar los métodos de la instancia de transacción para mostrar la información de pago relevante. Por ejemplo, es posible que desees enumerar cada transacción en una tabla, lo que permita al usuario descargar fácilmente cualquiera de las facturas:

```html
<table>
    @foreach ($transactions as $transaction)
        <tr>
            <td>{{ $transaction->billed_at->toFormattedDateString() }}</td>
            <td>{{ $transaction->total() }}</td>
            <td>{{ $transaction->tax() }}</td>
            <td><a href="{{ route('download-invoice', $transaction->id) }}" target="_blank">Download</a></td>
        </tr>
    @endforeach
</table>
```

La ruta `download-invoice` puede verse así:

```php
use Illuminate\Http\Request;
use Laravel\Paddle\Transaction;

Route::get('/download-invoice/{transaction}', function (Request $request, Transaction $transaction) {
    return $transaction->redirectToInvoicePdf();
})->name('download-invoice');
```

<a name="past-and-upcoming-payments"></a>
### Pagos pasados y próximos

Puedes utilizar los métodos `lastPayment` y `nextPayment` para recuperar y mostrar los pagos pasados o próximos de un cliente para suscripciones recurrentes:

```php
use App\Models\User;

$user = User::find(1);

$subscription = $user->subscription();

$lastPayment = $subscription->lastPayment();
$nextPayment = $subscription->nextPayment();
```

Ambos métodos devolverán una instancia de `Laravel\Paddle\Payment`; sin embargo, `lastPayment` devolverá `null` cuando las transacciones todavía no se hayan sincronizado mediante webhooks, mientras que `nextPayment` devolverá `null` cuando haya finalizado el ciclo de facturación (como cuando se ha cancelado una suscripción):

```blade
Next payment: {{ $nextPayment->amount() }} due on {{ $nextPayment->date()->format('d/m/Y') }}
```

<a name="testing"></a>
## Pruebas

Durante las pruebas, debes probar manualmente tu flujo de facturación para asegurarte de que tu integración funciona como se espera.

Para pruebas automatizadas, incluidas las ejecutadas dentro de un entorno de CI, puedes utilizar [el cliente HTTP de Laravel](/docs/{{version}}/http-client#testing) para simular las llamadas HTTP realizadas a Paddle. Aunque esto no prueba las respuestas reales de Paddle, sí proporciona una forma de probar tu aplicación sin llamar realmente a la API de Paddle.
