# Laravel Cashier (Stripe)

- [Introducción](#introduction)
- [Actualización de Cashier](#upgrading-cashier)
- [Instalación](#installation)
- [Configuración](#configuration)
    - [Modelo facturable](#billable-model)
    - [Claves de API](#api-keys)
    - [Configuración de moneda](#currency-configuration)
    - [Configuración de impuestos](#tax-configuration)
    - [Registro](#logging)
    - [Uso de modelos personalizados](#using-custom-models)
- [Inicio rápido](#quickstart)
    - [Venta de productos](#quickstart-selling-products)
    - [Venta de suscripciones](#quickstart-selling-subscriptions)
- [Clientes](#customers)
    - [Recuperación de clientes](#retrieving-customers)
    - [Creación de clientes](#creating-customers)
    - [Actualización de clientes](#updating-customers)
    - [Saldos](#balances)
    - [Identificadores fiscales](#tax-ids)
    - [Sincronización de datos del cliente con Stripe](#syncing-customer-data-with-stripe)
    - [Portal de facturación](#billing-portal)
- [Métodos de pago](#payment-methods)
    - [Almacenamiento de métodos de pago](#storing-payment-methods)
    - [Recuperación de métodos de pago](#retrieving-payment-methods)
    - [Presencia de métodos de pago](#payment-method-presence)
    - [Actualización del método de pago predeterminado](#updating-the-default-payment-method)
    - [Incorporación de métodos de pago](#adding-payment-methods)
    - [Eliminación de métodos de pago](#deleting-payment-methods)
- [Suscripciones](#subscriptions)
    - [Creación de suscripciones](#creating-subscriptions)
    - [Comprobación del estado de la suscripción](#checking-subscription-status)
    - [Cambio de precios](#changing-prices)
    - [Cantidad de la suscripción](#subscription-quantity)
    - [Suscripciones con varios productos](#subscriptions-with-multiple-products)
    - [Varias suscripciones](#multiple-subscriptions)
    - [Facturación según el uso](#usage-based-billing)
    - [Impuestos de la suscripción](#subscription-taxes)
    - [Fecha de anclaje de la suscripción](#subscription-anchor-date)
    - [Cancelación de suscripciones](#cancelling-subscriptions)
    - [Reanudación de suscripciones](#resuming-subscriptions)
- [Períodos de prueba de suscripciones](#subscription-trials)
    - [Con método de pago por adelantado](#with-payment-method-up-front)
    - [Sin método de pago por adelantado](#without-payment-method-up-front)
    - [Ampliación de períodos de prueba](#extending-trials)
- [Gestión de webhooks de Stripe](#handling-stripe-webhooks)
    - [Definición de controladores de eventos del webhook](#defining-webhook-event-handlers)
    - [Verificación de firmas del webhook](#verifying-webhook-signatures)
- [Cargos únicos](#single-charges)
    - [Cargo sencillo](#simple-charge)
    - [Cargo con factura](#charge-with-invoice)
    - [Creación de Payment Intents](#creating-payment-intents)
    - [Reembolso de cargos](#refunding-charges)
- [Facturas](#invoices)
    - [Recuperación de facturas](#retrieving-invoices)
    - [Facturas próximas](#upcoming-invoices)
    - [Vista previa de facturas de suscripción](#previewing-subscription-invoices)
    - [Generación de PDF de facturas](#generating-invoice-pdfs)
- [Checkout](#checkout)
    - [Checkouts de productos](#product-checkouts)
    - [Checkouts de cargo único](#single-charge-checkouts)
    - [Checkouts de suscripción](#subscription-checkouts)
    - [Recopilación de identificadores fiscales](#collecting-tax-ids)
    - [Checkouts de invitado](#guest-checkouts)
- [Gestión de pagos fallidos](#handling-failed-payments)
    - [Confirmación de pagos](#confirming-payments)
- [Autenticación reforzada del cliente (SCA)](#strong-customer-authentication)
    - [Pagos que requieren confirmación adicional](#payments-requiring-additional-confirmation)
    - [Notificaciones de pago fuera de sesión](#off-session-payment-notifications)
- [SDK de Stripe](#stripe-sdk)
- [Pruebas](#testing)

<a name="introduction"></a>
## Introducción

[Laravel Cashier Stripe](https://github.com/laravel/cashier-stripe) ofrece una interfaz expresiva y fluida para los servicios de facturación por suscripción de [Stripe](https://stripe.com). Se encarga de casi todo el código repetitivo de facturación por suscripción que temías tener que escribir. Además de la gestión básica de suscripciones, Cashier puede gestionar cupones, el cambio de suscripción, las "cantidades" de suscripción, los períodos de gracia tras la cancelación e incluso generar PDF de facturas.

<a name="upgrading-cashier"></a>
## Actualización de Cashier

Al actualizar a una nueva versión de Cashier, es importante que revises cuidadosamente [la guía de actualización](https://github.com/laravel/cashier-stripe/blob/16.x/UPGRADE.md).

> [!WARNING]
> Cashier usa la versión de la API de Stripe fijada por la versión instalada del SDK `stripe/stripe-php`. Por ejemplo, `stripe/stripe-php` 21.x usa la versión `2026-08-26.dahlia` de la API de Stripe. Dado que una nueva versión principal del SDK de Stripe suele apuntar a una nueva versión de la API de Stripe, debes revisar [el registro de cambios de la API de Stripe](https://docs.stripe.com/changelog) antes de actualizar `stripe/stripe-php` a una nueva versión principal.

<a name="installation"></a>
## Instalación

Primero, instala el paquete de Cashier para Stripe usando el gestor de paquetes Composer:

```shell
composer require laravel/cashier
```

Después de instalar el paquete, publica las migraciones de Cashier usando el comando Artisan `vendor:publish`:

```shell
php artisan vendor:publish --tag="cashier-migrations"
```

A continuación, ejecuta las migraciones de tu base de datos:

```shell
php artisan migrate
```

Las migraciones de Cashier agregarán varias columnas a tu tabla `users`. También crearán una nueva tabla `subscriptions` para almacenar todas las suscripciones de tu cliente y una tabla `subscription_items` para las suscripciones con varios precios.

Si lo deseas, también puedes publicar el archivo de configuración de Cashier usando el comando de Artisan `vendor:publish`:

```shell
php artisan vendor:publish --tag="cashier-config"
```

Por último, para asegurarte de que Cashier gestione correctamente todos los eventos de Stripe, recuerda [configurar la gestión de webhooks de Cashier](#handling-stripe-webhooks).

> [!WARNING]
> Stripe recomienda que cualquier columna usada para almacenar identificadores de Stripe sea sensible a mayúsculas y minúsculas. Por lo tanto, debes asegurarte de que la intercalación de la columna `stripe_id` esté establecida en `utf8_bin` cuando uses MySQL. Puedes encontrar más información al respecto en la [documentación de Stripe](https://stripe.com/docs/upgrades#what-changes-does-stripe-consider-to-be-backwards-compatible).

<a name="configuration"></a>
## Configuración

<a name="billable-model"></a>
### Modelo facturable

Antes de usar Cashier, agrega el trait `Billable` a la definición de tu modelo facturable. Normalmente, este será el modelo `App\Models\User`. Este trait proporciona varios métodos que te permiten realizar tareas habituales de facturación, como crear suscripciones, aplicar cupones y actualizar la información del método de pago:

```php
use Laravel\Cashier\Billable;

class User extends Authenticatable
{
    use Billable;
}
```

Cashier supone que tu modelo facturable será la clase `App\Models\User` que se incluye con Laravel. Si deseas cambiar esto, puedes especificar un modelo diferente mediante el método `useCustomerModel`. Normalmente, este método debe llamarse en el método `boot` de tu clase `AppServiceProvider`:

```php
use App\Models\Cashier\User;
use Laravel\Cashier\Cashier;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Cashier::useCustomerModel(User::class);
}
```

> [!WARNING]
> Si estás usando un modelo distinto del modelo `App\Models\User` suministrado por Laravel, tendrás que publicar y modificar las [migraciones de Cashier](#installation) proporcionadas para que coincidan con el nombre de tabla de tu modelo alternativo.

<a name="api-keys"></a>
### Claves de API

A continuación, debes configurar tus claves de API de Stripe en el archivo `.env` de tu aplicación. Puedes obtener tus claves de API de Stripe desde el panel de control de Stripe:

```ini
STRIPE_KEY=your-stripe-key
STRIPE_SECRET=your-stripe-secret
STRIPE_WEBHOOK_SECRET=your-stripe-webhook-secret
```

> [!WARNING]
> Debes asegurarte de que la variable de entorno `STRIPE_WEBHOOK_SECRET` esté definida en el archivo `.env` de tu aplicación, ya que esta variable se usa para garantizar que los webhooks entrantes provengan realmente de Stripe.

<a name="currency-configuration"></a>
### Configuración de moneda

La moneda predeterminada de Cashier es el dólar estadounidense (USD). Puedes cambiar la moneda predeterminada estableciendo la variable de entorno `CASHIER_CURRENCY` en el archivo `.env` de tu aplicación:

```ini
CASHIER_CURRENCY=eur
```

Además de configurar la moneda de Cashier, también puedes especificar una configuración regional que se usará al formatear los valores monetarios para mostrarlos en las facturas. Internamente, Cashier utiliza [la clase `NumberFormatter` de PHP](https://www.php.net/manual/en/class.numberformatter.php) para establecer la configuración regional de la moneda:

```ini
CASHIER_CURRENCY_LOCALE=nl_BE
```

> [!WARNING]
> Para usar configuraciones regionales distintas de `en`, asegúrate de que la extensión de PHP `ext-intl` esté instalada y configurada en tu servidor.

<a name="tax-configuration"></a>
### Configuración de impuestos

Gracias a [Stripe Tax](https://stripe.com/tax), es posible calcular automáticamente los impuestos de todas las facturas generadas por Stripe. Puedes activar el cálculo automático de impuestos invocando el método `calculateTaxes` en el método `boot` de la clase `App\Providers\AppServiceProvider` de tu aplicación:

```php
use Laravel\Cashier\Cashier;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Cashier::calculateTaxes();
}
```

Una vez activado el cálculo de impuestos, cualquier suscripción nueva y cualquier factura única que se genere recibirá el cálculo automático de impuestos.

Para que esta función funcione correctamente, los datos de facturación de tu cliente, como su nombre, dirección e identificador fiscal, deben sincronizarse con Stripe. Puedes lograrlo usando los métodos de [sincronización de datos del cliente](#syncing-customer-data-with-stripe) e [identificador fiscal](#tax-ids) que ofrece Cashier.

<a name="logging"></a>
### Registro

Cashier te permite especificar el canal de registro que se usará al registrar errores fatales de Stripe. Puedes especificar el canal de registro definiendo la variable de entorno `CASHIER_LOGGER` en el archivo `.env` de tu aplicación:

```ini
CASHIER_LOGGER=stack
```

Las excepciones generadas por las llamadas a la API de Stripe se registrarán a través del canal de registro predeterminado de tu aplicación.

<a name="using-custom-models"></a>
### Uso de modelos personalizados

Puedes extender los modelos que Cashier usa internamente definiendo tu propio modelo y extendiendo el modelo de Cashier correspondiente:

```php
use Laravel\Cashier\Subscription as CashierSubscription;

class Subscription extends CashierSubscription
{
    // ...
}
```

Después de definir tu modelo, puedes indicar a Cashier que use tu modelo personalizado mediante la clase `Laravel\Cashier\Cashier`. Normalmente, debes informar a Cashier sobre tus modelos personalizados en el método `boot` de la clase `App\Providers\AppServiceProvider` de tu aplicación:

```php
use App\Models\Cashier\Subscription;
use App\Models\Cashier\SubscriptionItem;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Cashier::useSubscriptionModel(Subscription::class);
    Cashier::useSubscriptionItemModel(SubscriptionItem::class);
}
```

<a name="quickstart"></a>
## Inicio rápido

<a name="quickstart-selling-products"></a>
### Venta de productos

> [!NOTE]
> Antes de utilizar Stripe Checkout, debes definir productos con precios fijos en tu panel de Stripe. Además, debes [configurar la gestión de webhooks de Cashier](#handling-stripe-webhooks).

Ofrecer facturación de productos y suscripciones a través de tu aplicación puede resultar intimidante. Sin embargo, gracias a Cashier y a [Stripe Checkout](https://stripe.com/payments/checkout), puedes crear integraciones de pago modernas y robustas con facilidad.

Para cobrar a los clientes productos sin recurrencia y de cargo único, utilizaremos Cashier para dirigirlos a Stripe Checkout, donde proporcionarán sus datos de pago y confirmarán su compra. Una vez realizado el pago mediante Checkout, el cliente será redirigido a una URL de éxito de tu elección dentro de tu aplicación:

```php
use Illuminate\Http\Request;

Route::get('/checkout', function (Request $request) {
    $stripePriceId = 'price_deluxe_album';

    $quantity = 1;

    return $request->user()->checkout([$stripePriceId => $quantity], [
        'success_url' => route('checkout-success'),
        'cancel_url' => route('checkout-cancel'),
    ]);
})->name('checkout');

Route::view('/checkout/success', 'checkout.success')->name('checkout-success');
Route::view('/checkout/cancel', 'checkout.cancel')->name('checkout-cancel');
```

Como puedes ver en el ejemplo anterior, utilizaremos el método `checkout` proporcionado por Cashier para redirigir al cliente a Stripe Checkout para un "identificador de precio" determinado. Al usar Stripe, los "precios" se refieren a [precios definidos para productos específicos](https://stripe.com/docs/products-prices/how-products-and-prices-work).

Si es necesario, el método `checkout` creará automáticamente un cliente en Stripe y conectará ese registro de cliente de Stripe con el usuario correspondiente en la base de datos de tu aplicación. Después de completar la sesión de checkout, el cliente será redirigido a una página dedicada de éxito o cancelación donde puedes mostrar un mensaje informativo al cliente.

<a name="providing-meta-data-to-stripe-checkout"></a>
#### Proporcionar metadatos a Stripe Checkout

Al vender productos, es habitual llevar un seguimiento de los pedidos completados y los productos comprados mediante los modelos `Cart` y `Order` definidos por tu propia aplicación. Al redirigir a los clientes a Stripe Checkout para completar una compra, es posible que necesites proporcionar un identificador de pedido existente para poder asociar la compra completada con el pedido correspondiente cuando el cliente sea redirigido de nuevo a tu aplicación.

Para lograrlo, puedes proporcionar un arreglo de `metadata` al método `checkout`. Imaginemos que se crea un `Order` pendiente dentro de nuestra aplicación cuando un usuario inicia el proceso de checkout. Recuerda que los modelos `Cart` y `Order` de este ejemplo son ilustrativos y no los proporciona Cashier. Puedes implementar estos conceptos libremente según las necesidades de tu propia aplicación:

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

    return $request->user()->checkout($order->price_ids, [
        'success_url' => route('checkout-success').'?session_id={CHECKOUT_SESSION_ID}',
        'cancel_url' => route('checkout-cancel'),
        'metadata' => ['order_id' => $order->id],
    ]);
})->name('checkout');
```

Como puedes ver en el ejemplo anterior, cuando un usuario inicia el proceso de checkout, proporcionaremos todos los identificadores de precio de Stripe asociados al carrito/pedido al método `checkout`. Por supuesto, tu aplicación es responsable de asociar estos elementos con el "carrito de compras" o el pedido a medida que un cliente los agrega. También proporcionamos el ID del pedido a la sesión de Stripe Checkout mediante el arreglo `metadata`. Por último, hemos agregado la variable de plantilla `CHECKOUT_SESSION_ID` a la ruta de éxito de Checkout. Cuando Stripe redirija a los clientes de nuevo a tu aplicación, esta variable de plantilla se completará automáticamente con el ID de la sesión de Checkout.

A continuación, construiremos la ruta de éxito de Checkout. Esta es la ruta a la que se redirigirá a los usuarios después de que su compra se haya completado mediante Stripe Checkout. Dentro de esta ruta, podemos recuperar el ID de la sesión de Stripe Checkout y la instancia asociada de Stripe Checkout para acceder a los metadatos que proporcionamos y actualizar el pedido de nuestro cliente en consecuencia:

```php
use App\Models\Order;
use Illuminate\Http\Request;
use Laravel\Cashier\Cashier;

Route::get('/checkout/success', function (Request $request) {
    $sessionId = $request->get('session_id');

    if ($sessionId === null) {
        return;
    }

    $session = Cashier::stripe()->checkout->sessions->retrieve($sessionId);

    if ($session->payment_status !== 'paid') {
        return;
    }

    $orderId = $session['metadata']['order_id'] ?? null;

    $order = Order::findOrFail($orderId);

    $order->update(['status' => 'completed']);

    return view('checkout-success', ['order' => $order]);
})->name('checkout-success');
```

Consulta la documentación de Stripe para obtener más información sobre los [datos contenidos en el objeto de sesión de Checkout](https://stripe.com/docs/api/checkout/sessions/object).

<a name="quickstart-selling-subscriptions"></a>
### Venta de suscripciones

> [!NOTE]
> Antes de utilizar Stripe Checkout, debes definir productos con precios fijos en tu panel de Stripe. Además, debes [configurar la gestión de webhooks de Cashier](#handling-stripe-webhooks).

Ofrecer facturación de productos y suscripciones a través de tu aplicación puede resultar intimidante. Sin embargo, gracias a Cashier y a [Stripe Checkout](https://stripe.com/payments/checkout), puedes crear integraciones de pago modernas y robustas con facilidad.

Para saber cómo vender suscripciones usando Cashier y Stripe Checkout, consideremos el sencillo escenario de un servicio de suscripción con un plan básico mensual (`price_basic_monthly`) y anual (`price_basic_yearly`). Estos dos precios podrían agruparse bajo un producto "Basic" (`pro_basic`) en nuestro panel de Stripe. Además, nuestro servicio de suscripción podría ofrecer un plan Expert como `pro_expert`.

Primero, veamos cómo un cliente puede suscribirse a nuestros servicios. Por supuesto, puedes imaginar que el cliente hará clic en un botón de "suscribirse" para el plan Basic en la página de precios de nuestra aplicación. Este botón o enlace debe dirigir al usuario a una ruta de Laravel que cree la sesión de Stripe Checkout para el plan que haya elegido:

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_basic_monthly')
        ->trialDays(5)
        ->allowPromotionCodes()
        ->checkout([
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

Como puedes ver en el ejemplo anterior, redirigiremos al cliente a una sesión de Stripe Checkout que le permitirá suscribirse a nuestro plan Basic. Después de completar el checkout o de una cancelación, el cliente será redirigido de nuevo a la URL que proporcionamos al método `checkout`. Para saber cuándo ha comenzado realmente su suscripción (dado que algunos métodos de pago tardan unos segundos en procesarse), también necesitaremos [configurar la gestión de webhooks de Cashier](#handling-stripe-webhooks).

Ahora que los clientes pueden iniciar suscripciones, necesitamos restringir ciertas partes de nuestra aplicación para que solo puedan acceder a ellas los usuarios suscritos. Por supuesto, siempre podemos determinar el estado actual de suscripción de un usuario mediante el método `subscribed` proporcionado por el trait `Billable` de Cashier:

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

Por comodidad, es posible que desees crear un [middleware](/docs/{{version}}/middleware) que determine si la solicitud entrante proviene de un usuario suscrito. Una vez definido este middleware, puedes asignarlo fácilmente a una ruta para evitar que los usuarios no suscritos accedan a ella:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class Subscribed
{
    /**
     * Manejar una solicitud entrante
     */
    public function handle(Request $request, Closure $next): Response
    {
        if (! $request->user()?->subscribed()) {
            // Redirigir al usuario a la página de facturación y pedirle que se suscriba
            return redirect('/billing');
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
#### Permitir que los clientes gestionen su plan de facturación

Por supuesto, los clientes pueden querer cambiar su plan de suscripción a otro producto o "nivel". La forma más fácil de permitirlo es dirigir a los clientes al [portal de facturación del cliente](https://stripe.com/docs/no-code/customer-portal) de Stripe, que proporciona una interfaz de usuario alojada que permite a los clientes descargar facturas, actualizar su método de pago y cambiar los planes de suscripción.

Primero, define un enlace o botón dentro de tu aplicación que dirija a los usuarios a una ruta de Laravel que utilizaremos para iniciar una sesión del portal de facturación:

```blade
<a href="{{ route('billing') }}">
    Billing
</a>
```

A continuación, definamos la ruta que inicia una sesión del portal de facturación del cliente de Stripe y redirige al usuario al portal. El método `redirectToBillingPortal` acepta la URL a la que los usuarios deben regresar al salir del portal:

```php
use Illuminate\Http\Request;

Route::get('/billing', function (Request $request) {
    return $request->user()->redirectToBillingPortal(route('dashboard'));
})->middleware(['auth'])->name('billing');
```

> [!NOTE]
> Mientras hayas configurado la gestión de webhooks de Cashier, Cashier mantendrá automáticamente sincronizadas las tablas de base de datos relacionadas con Cashier de tu aplicación inspeccionando los webhooks entrantes de Stripe. Por ejemplo, cuando un usuario cancela su suscripción mediante el portal de facturación del cliente de Stripe, Cashier recibirá el webhook correspondiente y marcará la suscripción como "cancelada" en la base de datos de tu aplicación.

<a name="customers"></a>
## Clientes

<a name="retrieving-customers"></a>
### Recuperación de clientes

Puedes recuperar un cliente por su ID de Stripe usando el método `Cashier::findBillable`. Este método devolverá una instancia del modelo facturable:

```php
use Laravel\Cashier\Cashier;

$user = Cashier::findBillable($stripeId);
```

<a name="creating-customers"></a>
### Creación de clientes

En ocasiones, es posible que desees crear un cliente de Stripe sin iniciar una suscripción. Puedes lograrlo usando el método `createAsStripeCustomer`:

```php
$stripeCustomer = $user->createAsStripeCustomer();
```

Una vez creado el cliente en Stripe, puedes iniciar una suscripción en una fecha posterior. Puedes proporcionar un arreglo opcional `$options` para pasar cualquier [parámetro adicional de creación de clientes compatible con la API de Stripe](https://stripe.com/docs/api/customers/create):

```php
$stripeCustomer = $user->createAsStripeCustomer($options);
```

Puedes usar el método `asStripeCustomer` si deseas devolver el objeto de cliente de Stripe para un modelo facturable:

```php
$stripeCustomer = $user->asStripeCustomer();
```

El método `createOrGetStripeCustomer` puede usarse si deseas recuperar el objeto de cliente de Stripe para un modelo facturable determinado pero no estás seguro de si el modelo facturable ya es un cliente en Stripe. Este método creará un nuevo cliente en Stripe si aún no existe:

```php
$stripeCustomer = $user->createOrGetStripeCustomer();
```

<a name="updating-customers"></a>
### Actualización de clientes

En ocasiones, es posible que desees actualizar directamente al cliente de Stripe con información adicional. Puedes lograrlo usando el método `updateStripeCustomer`. Este método acepta un arreglo de [opciones de actualización del cliente compatibles con la API de Stripe](https://stripe.com/docs/api/customers/update):

```php
$stripeCustomer = $user->updateStripeCustomer($options);
```

<a name="balances"></a>
### Saldos

Stripe te permite acreditar o debitar el "saldo" de un cliente. Más adelante, este saldo se acreditará o debitará en las nuevas facturas. Para consultar el saldo total del cliente, puedes usar el método `balance` disponible en tu modelo facturable. El método `balance` devolverá el saldo formateado como cadena en la moneda del cliente:

```php
$balance = $user->balance();
```

Para abonar el saldo de un cliente, puedes proporcionar un valor al método `creditBalance`. Si lo deseas, también puedes proporcionar una descripción:

```php
$user->creditBalance(500, 'Premium customer top-up.');
```

Proporcionar un valor al método `debitBalance` debitará el saldo del cliente:

```php
$user->debitBalance(300, 'Bad usage penalty.');
```

El método `applyBalance` creará nuevas transacciones de saldo del cliente. Puedes recuperar estos registros de transacciones usando el método `balanceTransactions`, que puede ser útil para proporcionar un registro de créditos y débitos para que el cliente lo revise:

```php
// Retrieve all transactions...
$transactions = $user->balanceTransactions();

foreach ($transactions as $transaction) {
    // Transaction amount...
    $amount = $transaction->amount(); // $2.31

    // Recuperar la factura relacionada cuando esté disponible
    $invoice = $transaction->invoice();
}
```

<a name="tax-ids"></a>
### Identificadores fiscales

Cashier ofrece una forma sencilla de gestionar los identificadores fiscales de un cliente. Por ejemplo, el método `taxIds` puede usarse para recuperar todos los [identificadores fiscales](https://stripe.com/docs/api/customer_tax_ids/object) asignados a un cliente como una colección:

```php
$taxIds = $user->taxIds();
```

También puedes recuperar un identificador fiscal específico para un cliente mediante su identificador:

```php
$taxId = $user->findTaxId('txi_belgium');
```

Puedes crear un nuevo identificador fiscal proporcionando un [tipo](https://stripe.com/docs/api/customer_tax_ids/object#tax_id_object-type) y un valor válidos al método `createTaxId`:

```php
$taxId = $user->createTaxId('eu_vat', 'BE0123456789');
```

El método `createTaxId` agregará inmediatamente el ID de IVA a la cuenta del cliente. [La verificación de los ID de IVA también la realiza Stripe](https://stripe.com/docs/invoicing/customer/tax-ids#validation); sin embargo, es un proceso asíncrono. Puedes recibir notificaciones de las actualizaciones de verificación suscribiéndote al evento de webhook `customer.tax_id.updated` e inspeccionando [el parámetro `verification` del ID de IVA](https://stripe.com/docs/api/customer_tax_ids/object#tax_id_object-verification). Para obtener más información sobre la gestión de webhooks, consulta la [documentación sobre la definición de controladores de webhooks](#handling-stripe-webhooks).

Puedes eliminar un identificador fiscal usando el método `deleteTaxId`:

```php
$user->deleteTaxId('txi_belgium');
```

<a name="syncing-customer-data-with-stripe"></a>
### Sincronización de datos del cliente con Stripe

Normalmente, cuando los usuarios de tu aplicación actualizan su nombre, dirección de correo electrónico u otra información que Stripe también almacena, debes informar a Stripe de las actualizaciones. Al hacerlo, la copia de la información en Stripe quedará sincronizada con la de tu aplicación.

Para automatizar esto, puedes definir un escuchador de eventos en tu modelo facturable que reaccione al evento `updated` del modelo. A continuación, dentro de tu escuchador de eventos, puedes invocar el método `syncStripeCustomerDetails` en el modelo:

```php
use App\Models\User;
use function Illuminate\Events\queueable;

/**
 * The "booted" method of the model.
 */
protected static function booted(): void
{
    static::updated(queueable(function (User $customer) {
        if ($customer->hasStripeId()) {
            $customer->syncStripeCustomerDetails();
        }
    }));
}
```

Ahora, cada vez que se actualice tu modelo de cliente, su información se sincronizará con Stripe. Por comodidad, Cashier sincronizará automáticamente la información de tu cliente con Stripe cuando el cliente se crea por primera vez.

Puedes personalizar las columnas usadas para sincronizar la información del cliente con Stripe sobrescribiendo varios métodos proporcionados por Cashier. Por ejemplo, puedes sobrescribir el método `stripeName` para personalizar el atributo que debe considerarse el "nombre" del cliente cuando Cashier sincroniza la información del cliente con Stripe:

```php
/**
 * Get the customer name that should be synced to Stripe.
 */
public function stripeName(): string|null
{
    return $this->company_name;
}
```

Del mismo modo, puedes sobrescribir los métodos `stripeEmail`, `stripePhone` (máximo de 20 caracteres), `stripeAddress` y `stripePreferredLocales`. Estos métodos sincronizarán la información con sus parámetros de cliente correspondientes al [actualizar el objeto de cliente de Stripe](https://stripe.com/docs/api/customers/update). Si deseas tener el control total sobre el proceso de sincronización de la información del cliente, puedes sobrescribir el método `syncStripeCustomerDetails`.

<a name="billing-portal"></a>
### Portal de facturación

Stripe ofrece [una forma sencilla de configurar un portal de facturación](https://stripe.com/docs/billing/subscriptions/customer-portal) para que tu cliente pueda gestionar su suscripción, sus métodos de pago y ver su historial de facturación. Puedes redirigir a tus usuarios al portal de facturación invocando el método `redirectToBillingPortal` en el modelo facturable desde un controlador o una ruta:

```php
use Illuminate\Http\Request;

Route::get('/billing-portal', function (Request $request) {
    return $request->user()->redirectToBillingPortal();
});
```

De forma predeterminada, cuando el usuario haya terminado de gestionar su suscripción, podrá regresar a la ruta `home` de tu aplicación mediante un enlace dentro del portal de facturación de Stripe. Puedes proporcionar una URL personalizada a la que el usuario debe regresar pasando la URL como argumento al método `redirectToBillingPortal`:

```php
use Illuminate\Http\Request;

Route::get('/billing-portal', function (Request $request) {
    return $request->user()->redirectToBillingPortal(route('billing'));
});
```

Si deseas generar la URL al portal de facturación sin generar una respuesta de redirección HTTP, puedes invocar el método `billingPortalUrl`:

```php
$url = $request->user()->billingPortalUrl(route('billing'));
```

<a name="payment-methods"></a>
## Métodos de pago

<a name="storing-payment-methods"></a>
### Almacenamiento de métodos de pago

Para crear suscripciones o realizar cargos "únicos" con Stripe, tu aplicación deberá recopilar de forma segura los datos de pago del cliente. El enfoque usado para lograrlo difiere según si planeas almacenar el método de pago para futuras suscripciones o procesar inmediatamente un cargo único, por lo que examinaremos ambas opciones a continuación.

El [Payment Element](https://stripe.com/docs/payments/payment-element) de Stripe puede usarse para admitir varios métodos de pago, como tarjetas, Apple Pay, Google Pay e iDEAL.

<a name="payment-element-for-subscriptions"></a>
#### Payment Element para suscripciones

Primero, crea un Setup Intent y pásalo a tu vista:

```php
return view('subscribe', [
    'intent' => $user->createSetupIntent()
]);
```

Monta el Payment Element usando el `client_secret` del Setup Intent:

```html
<div id="payment-element"></div>
<button id="submit">Subscribe</button>

<script src="https://js.stripe.com/v3/"></script>
<script>
    const stripe = Stripe('stripe-public-key');

    const elements = stripe.elements({
        clientSecret: '{{ $intent->client_secret }}'
    });

    const paymentElement = elements.create('payment');

    paymentElement.mount('#payment-element');

    document.getElementById('submit').addEventListener('click', async () => {
        const { error } = await stripe.confirmSetup({
            elements,
            confirmParams: {
                return_url: '{{ route("subscription.complete") }}',
            },
        });

        if (error) {
            // Mostrar "error.message" al usuario
        }
    });
</script>
```

Después de que Stripe redirija a tu `return_url`, el ID de `setup_intent` estará disponible como parámetro de cadena de consulta. Puedes usar este valor para recuperar el método de pago y crear la suscripción:

```php
use Illuminate\Http\Request;

Route::get('/subscription/complete', function (Request $request) {
    $setupIntent = $request->user()->findSetupIntent(
        $request->setup_intent
    );

    $paymentMethod = $setupIntent->payment_method;

    $request->user()
        ->newSubscription('default', 'price_xxx')
        ->create($paymentMethod);

    return redirect('/dashboard');
})->name('subscription.complete');
```

Si estás usando el Payment Element para actualizar el método de pago predeterminado de un cliente en lugar de crear una suscripción, puedes pasar el identificador del método de pago al método [`updateDefaultPaymentMethod`](#updating-the-default-payment-method).

<a name="payment-element-for-single-charges"></a>
#### Payment Element para cargos únicos

Para pagos únicos, crea un Payment Intent usando el método `pay` de Cashier. Normalmente, debes almacenar el ID del Payment Intent en el pedido correspondiente de tu aplicación para que el pedido pueda recuperarse después de que Stripe redirija al cliente de nuevo a tu aplicación. El siguiente ejemplo supone que tu aplicación tiene un modelo `Order` con las columnas `user_id`, `amount`, `status` y `stripe_payment_intent_id`:

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $amount = 1000;

    $payment = $request->user()->pay($amount);

    $order = Order::create([
        'user_id' => $request->user()->id,
        'amount' => $amount,
        'status' => 'pending',
        'stripe_payment_intent_id' => $payment->id,
    ]);

    return view('checkout', [
        'clientSecret' => $payment->client_secret,
        'order' => $order,
    ]);
});
```

A continuación, monta el Payment Element y confirma el pago:

```html
<div id="payment-element"></div>
<button id="submit">Pay Now</button>

<script src="https://js.stripe.com/v3/"></script>
<script>
    const stripe = Stripe('stripe-public-key');

    const elements = stripe.elements({
        clientSecret: '{{ $clientSecret }}'
    });

    const paymentElement = elements.create('payment');

    paymentElement.mount('#payment-element');

    document.getElementById('submit').addEventListener('click', async () => {
        const { error } = await stripe.confirmPayment({
            elements,
            confirmParams: {
                return_url: '{{ route("payment.complete") }}',
            },
        });

        if (error) {
            // Mostrar "error.message" al usuario
        }
    });
</script>
```

Después de la redirección, puedes usar el parámetro de cadena de consulta `payment_intent` para recuperar el pedido correspondiente y el Payment Intent. Antes de procesar el pedido, debes verificar que el pedido pertenece al cliente autenticado y que el Payment Intent pertenece al cliente autenticado y se ha completado correctamente:

```php
use App\Models\Order;
use Illuminate\Http\Request;

Route::get('/payment/complete', function (Request $request) {
    $order = Order::where('user_id', $request->user()->id)
        ->where('stripe_payment_intent_id', $request->payment_intent)
        ->firstOrFail();

    $paymentIntent = $request->user()
        ->stripe()
        ->paymentIntents
        ->retrieve($request->payment_intent);

    if ($paymentIntent->customer === $request->user()->stripe_id &&
        $paymentIntent->status === 'succeeded') {
        $order->update(['status' => 'paid']);

        // Fulfill the order...
    }

    return redirect('/dashboard');
})->name('payment.complete');
```

<a name="retrieving-payment-methods"></a>
### Recuperación de métodos de pago

El método `paymentMethods` en la instancia del modelo facturable devuelve una colección de instancias de `Laravel\Cashier\PaymentMethod`:

```php
$paymentMethods = $user->paymentMethods();
```

De forma predeterminada, este método devolverá métodos de pago de todos los tipos. Para recuperar métodos de pago de un tipo específico, puedes pasar el `type` como argumento al método:

```php
$paymentMethods = $user->paymentMethods('sepa_debit');
```

Para recuperar el método de pago predeterminado del cliente, puede usarse el método `defaultPaymentMethod`:

```php
$paymentMethod = $user->defaultPaymentMethod();
```

Puedes recuperar un método de pago específico adjunto al modelo facturable usando el método `findPaymentMethod`:

```php
$paymentMethod = $user->findPaymentMethod($paymentMethodId);
```

<a name="payment-method-presence"></a>
### Presencia de métodos de pago

Para determinar si un modelo facturable tiene un método de pago predeterminado adjunto a su cuenta, invoca el método `hasDefaultPaymentMethod`:

```php
if ($user->hasDefaultPaymentMethod()) {
    // ...
}
```

Puedes usar el método `hasPaymentMethod` para determinar si un modelo facturable tiene al menos un método de pago adjunto a su cuenta:

```php
if ($user->hasPaymentMethod()) {
    // ...
}
```

Este método determinará si el modelo facturable tiene algún método de pago. Para determinar si existe un método de pago de un tipo específico para el modelo, puedes pasar el `type` como argumento al método:

```php
if ($user->hasPaymentMethod('sepa_debit')) {
    // ...
}
```

<a name="updating-the-default-payment-method"></a>
### Actualización del método de pago predeterminado

El método `updateDefaultPaymentMethod` puede usarse para actualizar la información del método de pago predeterminado de un cliente. Este método acepta un identificador de método de pago de Stripe y asignará el nuevo método de pago como método de pago de facturación predeterminado:

```php
$user->updateDefaultPaymentMethod($paymentMethod);
```

Para sincronizar la información de tu método de pago predeterminado con la información del método de pago predeterminado del cliente en Stripe, puedes usar el método `updateDefaultPaymentMethodFromStripe`:

```php
$user->updateDefaultPaymentMethodFromStripe();
```

> [!WARNING]
> El método de pago predeterminado de un cliente solo puede usarse para facturas y para crear nuevas suscripciones. Debido a las limitaciones impuestas por Stripe, no puede usarse para cargos únicos.

<a name="adding-payment-methods"></a>
### Incorporación de métodos de pago

Para agregar un nuevo método de pago, puedes llamar al método `addPaymentMethod` en el modelo facturable, pasando el identificador del método de pago:

```php
$user->addPaymentMethod($paymentMethod);
```

> [!NOTE]
> Para saber cómo recuperar identificadores de métodos de pago, consulta la [documentación sobre el almacenamiento de métodos de pago](#storing-payment-methods).

<a name="deleting-payment-methods"></a>
### Eliminación de métodos de pago

Para eliminar un método de pago, puedes llamar al método `delete` en la instancia de `Laravel\Cashier\PaymentMethod` que desees eliminar:

```php
$paymentMethod->delete();
```

El método `deletePaymentMethod` eliminará un método de pago específico del modelo facturable:

```php
$user->deletePaymentMethod('pm_visa');
```

El método `deletePaymentMethods` eliminará toda la información de métodos de pago del modelo facturable:

```php
$user->deletePaymentMethods();
```

De forma predeterminada, este método eliminará métodos de pago de todos los tipos. Para eliminar métodos de pago de un tipo específico, puedes pasar el `type` como argumento al método:

```php
$user->deletePaymentMethods('sepa_debit');
```

> [!WARNING]
> Si un usuario tiene una suscripción activa, tu aplicación no debe permitirle eliminar su método de pago predeterminado.

<a name="subscriptions"></a>
## Suscripciones

Las suscripciones proporcionan una forma de configurar pagos recurrentes para tus clientes. Las suscripciones de Stripe gestionadas por Cashier admiten varios precios de suscripción, cantidades de suscripción, períodos de prueba y mucho más.

<a name="creating-subscriptions"></a>
### Creación de suscripciones

Para crear una suscripción, primero recupera una instancia de tu modelo facturable, que normalmente será una instancia de `App\Models\User`. Una vez recuperada la instancia del modelo, puedes usar el método `newSubscription` para crear la suscripción del modelo:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription(
        'default', 'price_monthly'
    )->create($request->paymentMethodId);

    // ...
});
```

El primer argumento pasado al método `newSubscription` debe ser el tipo interno de la suscripción. Si tu aplicación solo ofrece una única suscripción, podrías llamarlo `default` o `primary`. Este tipo de suscripción es solo para uso interno de la aplicación y no debe mostrarse a los usuarios. Además, no debe contener espacios y nunca debe cambiarse después de crear la suscripción. El segundo argumento es el precio específico al que se suscribe el usuario. Este valor debe corresponder al identificador del precio en Stripe.

El método `create`, que acepta [un identificador de método de pago de Stripe](#storing-payment-methods) o un objeto `PaymentMethod` de Stripe, iniciará la suscripción y también actualizará tu base de datos con el ID de cliente de Stripe del modelo facturable y otra información de facturación relevante.

> [!WARNING]
> Pasar un identificador de método de pago directamente al método de suscripción `create` también lo agregará automáticamente a los métodos de pago almacenados del usuario.

<a name="collecting-recurring-payments-via-invoice-emails"></a>
#### Cobro de pagos recurrentes mediante correos electrónicos de factura

En lugar de cobrar automáticamente los pagos recurrentes de un cliente, puedes indicar a Stripe que envíe por correo electrónico una factura al cliente cada vez que venza su pago recurrente. A continuación, el cliente podrá pagar manualmente la factura una vez que la reciba. El cliente no necesita proporcionar un método de pago por adelantado al cobrar pagos recurrentes mediante facturas:

```php
$user->newSubscription('default', 'price_monthly')->createAndSendInvoice();
```

El plazo que un cliente tiene para pagar su factura antes de que se cancele su suscripción se determina con la opción `days_until_due`. De forma predeterminada, es de 30 días; sin embargo, puedes proporcionar un valor específico para esta opción si lo deseas:

```php
$user->newSubscription('default', 'price_monthly')->createAndSendInvoice([], [
    'days_until_due' => 30
]);
```

<a name="subscription-quantities"></a>
#### Cantidades

Si deseas establecer una [cantidad](https://stripe.com/docs/billing/subscriptions/quantities) específica para el precio al crear la suscripción, debes invocar el método `quantity` en el constructor de la suscripción antes de crear la suscripción:

```php
$user->newSubscription('default', 'price_monthly')
    ->quantity(5)
    ->create($paymentMethod);
```

<a name="additional-details"></a>
#### Detalles adicionales

Si deseas especificar opciones adicionales de [cliente](https://stripe.com/docs/api/customers/create) o de [suscripción](https://stripe.com/docs/api/subscriptions/create) compatibles con Stripe, puedes hacerlo pasándolas como el segundo y tercer argumento al método `create`:

```php
$user->newSubscription('default', 'price_monthly')->create($paymentMethod, [
    'email' => $email,
], [
    'metadata' => ['note' => 'Some extra information.'],
]);
```

<a name="coupons"></a>
#### Cupones

Si deseas aplicar un cupón al crear la suscripción, puedes usar el método `withCoupon`:

```php
$user->newSubscription('default', 'price_monthly')
    ->withCoupon('code')
    ->create($paymentMethod);
```

O, si deseas aplicar un [código promocional de Stripe](https://stripe.com/docs/billing/subscriptions/discounts/codes), puedes usar el método `withPromotionCode`:

```php
$user->newSubscription('default', 'price_monthly')
    ->withPromotionCode('promo_code_id')
    ->create($paymentMethod);
```

El ID del código promocional proporcionado debe ser el ID de la API de Stripe asignado al código promocional y no el código promocional visible para el cliente. Si necesitas encontrar un ID de código promocional a partir de un código promocional visible para el cliente determinado, puedes usar el método `findPromotionCode`:

```php
// Find a promotion code ID by its customer facing code...
$promotionCode = $user->findPromotionCode('SUMMERSALE');

// Find an active promotion code ID by its customer facing code...
$promotionCode = $user->findActivePromotionCode('SUMMERSALE');
```

En el ejemplo anterior, el objeto `$promotionCode` devuelto es una instancia de `Laravel\Cashier\PromotionCode`. Esta clase decora un objeto `Stripe\PromotionCode` subyacente. Puedes recuperar el cupón relacionado con el código promocional invocando el método `coupon`:

```php
$coupon = $user->findPromotionCode('SUMMERSALE')->coupon();
```

La instancia del cupón te permite determinar el importe del descuento y si el cupón representa un descuento fijo o un descuento basado en porcentaje:

```php
if ($coupon->isPercentage()) {
    return $coupon->percentOff().'%'; // 21.5%
} else {
    return $coupon->amountOff(); // $5.99
}
```

También puedes recuperar los descuentos que están actualmente aplicados a un cliente o suscripción:

```php
$discount = $billable->discount();

$discount = $subscription->discount();
```

Las instancias de `Laravel\Cashier\Discount` devueltas decoran una instancia de objeto `Stripe\Discount` subyacente. Puedes recuperar el cupón relacionado con este descuento invocando el método `coupon`:

```php
$coupon = $subscription->discount()->coupon();
```

Si deseas aplicar un nuevo cupón o código promocional a un cliente o suscripción, puedes hacerlo mediante los métodos `applyCoupon` o `applyPromotionCode`:

```php
$billable->applyCoupon('coupon_id');
$billable->applyPromotionCode('promotion_code_id');

$subscription->applyCoupon('coupon_id');
$subscription->applyPromotionCode('promotion_code_id');
```

Recuerda que debes usar el ID de la API de Stripe asignado al código promocional y no el código promocional visible para el cliente. Solo puede aplicarse un cupón o código promocional a un cliente o suscripción en un momento dado.

Para obtener más información sobre este tema, consulta la documentación de Stripe sobre [cupones](https://stripe.com/docs/billing/subscriptions/coupons) y [códigos promocionales](https://stripe.com/docs/billing/subscriptions/coupons/codes).

<a name="adding-subscriptions"></a>
#### Incorporación de suscripciones

Si deseas agregar una suscripción a un cliente que ya tiene un método de pago predeterminado, puedes invocar el método `add` en el constructor de la suscripción:

```php
use App\Models\User;

$user = User::find(1);

$user->newSubscription('default', 'price_monthly')->add();
```

<a name="creating-subscriptions-from-the-stripe-dashboard"></a>
#### Creación de suscripciones desde el panel de Stripe

También puedes crear suscripciones desde el propio panel de Stripe. Al hacerlo, Cashier sincronizará las suscripciones recién agregadas y les asignará un tipo `default`. Para personalizar el tipo de suscripción asignado a las suscripciones creadas desde el panel, [define controladores de eventos del webhook](#defining-webhook-event-handlers).

Además, mediante el panel de Stripe solo puedes crear un tipo de suscripción. Si tu aplicación ofrece varias suscripciones que usan tipos diferentes, mediante el panel de Stripe solo puede agregarse un tipo de suscripción.

Por último, siempre debes asegurarte de agregar solo una suscripción activa por cada tipo de suscripción ofrecido por tu aplicación. Si un cliente tiene dos suscripciones `default`, Cashier solo usará la suscripción más reciente agregada, aunque ambas se sincronizarían con la base de datos de tu aplicación.

<a name="checking-subscription-status"></a>
### Comprobación del estado de la suscripción

Una vez que un cliente está suscrito a tu aplicación, puedes comprobar fácilmente el estado de su suscripción usando varios métodos prácticos. Primero, el método `subscribed` devuelve `true` si el cliente tiene una suscripción activa, incluso si la suscripción se encuentra actualmente dentro de su período de prueba. El método `subscribed` acepta el tipo de la suscripción como su primer argumento:

```php
if ($user->subscribed('default')) {
    // ...
}
```

El método `subscribed` también es un gran candidato para un [middleware de ruta](/docs/{{version}}/middleware), ya que te permite filtrar el acceso a rutas y controladores según el estado de suscripción del usuario:

```php
<?php

namespace App\Http\Middleware;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

class EnsureUserIsSubscribed
{
    /**
     * Manejar una solicitud entrante
     *
     * @param  \Closure(\Illuminate\Http\Request): (\Symfony\Component\HttpFoundation\Response)  $next
     */
    public function handle(Request $request, Closure $next): Response
    {
        if ($request->user() && ! $request->user()->subscribed('default')) {
            // Este usuario no es un cliente de pago
            return redirect('/billing');
        }

        return $next($request);
    }
}
```

Si deseas determinar si un usuario todavía se encuentra dentro de su período de prueba, puedes usar el método `onTrial`. Este método puede ser útil para determinar si debes mostrar una advertencia al usuario de que todavía está en su período de prueba:

```php
if ($user->subscription('default')->onTrial()) {
    // ...
}
```

El método `subscribedToProduct` puede usarse para determinar si el usuario está suscrito a un producto determinado basándose en un identificador de producto de Stripe determinado. En Stripe, los productos son colecciones de precios. En este ejemplo, determinaremos si la suscripción `default` del usuario está suscrita activamente al producto "premium" de la aplicación. El identificador de producto de Stripe proporcionado debe corresponder a uno de los identificadores de tus productos en el panel de Stripe:

```php
if ($user->subscribedToProduct('prod_premium', 'default')) {
    // ...
}
```

Al pasar un arreglo al método `subscribedToProduct`, puedes determinar si la suscripción `default` del usuario está suscrita activamente al producto "basic" o "premium" de la aplicación:

```php
if ($user->subscribedToProduct(['prod_basic', 'prod_premium'], 'default')) {
    // ...
}
```

El método `subscribedToPrice` puede usarse para determinar si la suscripción de un cliente corresponde a un ID de precio determinado:

```php
if ($user->subscribedToPrice('price_basic_monthly', 'default')) {
    // ...
}
```

El método `recurring` puede usarse para determinar si el usuario está actualmente suscrito y ya no se encuentra dentro de su período de prueba:

```php
if ($user->subscription('default')->recurring()) {
    // ...
}
```

> [!WARNING]
> Si un usuario tiene dos suscripciones con el mismo tipo, el método `subscription` siempre devolverá la suscripción más reciente. Por ejemplo, un usuario podría tener dos registros de suscripción con el tipo `default`; sin embargo, una de las suscripciones puede ser una suscripción antigua y vencida, mientras que la otra es la suscripción actual y activa. La suscripción más reciente siempre se devolverá, mientras que las suscripciones más antiguas se conservarán en la base de datos para su revisión histórica.

<a name="cancelled-subscription-status"></a>
#### Estado de suscripción cancelada

Para determinar si el usuario fue una vez un suscriptor activo pero ha cancelado su suscripción, puedes usar el método `canceled`:

```php
if ($user->subscription('default')->canceled()) {
    // ...
}
```

También puedes determinar si un usuario ha cancelado su suscripción pero todavía se encuentra en su "período de gracia" hasta que la suscripción expire por completo. Por ejemplo, si un usuario cancela una suscripción el 5 de marzo que originalmente estaba programada para vencer el 10 de marzo, el usuario se encuentra en su "período de gracia" hasta el 10 de marzo. Ten en cuenta que el método `subscribed` sigue devolviendo `true` durante este tiempo:

```php
if ($user->subscription('default')->onGracePeriod()) {
    // ...
}
```

Para determinar si el usuario ha cancelado su suscripción y ya no se encuentra dentro de su "período de gracia", puedes usar el método `ended`:

```php
if ($user->subscription('default')->ended()) {
    // ...
}
```

<a name="incomplete-and-past-due-status"></a>
#### Estado incompleto y vencido

Si una suscripción requiere una acción de pago secundaria después de su creación, la suscripción se marcará como `incomplete`. Los estados de suscripción se almacenan en la columna `stripe_status` de la tabla de la base de datos `subscriptions` de Cashier.

Del mismo modo, si se requiere una acción de pago secundaria al cambiar precios, la suscripción se marcará como `past_due`. Cuando tu suscripción se encuentra en cualquiera de estos estados, no estará activa hasta que el cliente haya confirmado su pago. Determinar si una suscripción tiene un pago incompleto puede lograrse usando el método `hasIncompletePayment` en el modelo facturable o en una instancia de suscripción:

```php
if ($user->hasIncompletePayment('default')) {
    // ...
}

if ($user->subscription('default')->hasIncompletePayment()) {
    // ...
}
```

Cuando una suscripción tiene un pago incompleto, debes dirigir al usuario a la página de confirmación de pago de Cashier, pasando el identificador `latestPayment`. Puedes usar el método `latestPayment` disponible en la instancia de suscripción para recuperar este identificador:

```html
<a href="{{ route('cashier.payment', $subscription->latestPayment()->id) }}">
    Please confirm your payment.
</a>
```

Si deseas que la suscripción siga considerándose activa cuando se encuentra en estado `past_due` o `incomplete`, puedes usar los métodos `keepPastDueSubscriptionsActive` y `keepIncompleteSubscriptionsActive` proporcionados por Cashier. Normalmente, estos métodos deben llamarse en el método `register` de tu `App\Providers\AppServiceProvider`:

```php
use Laravel\Cashier\Cashier;

/**
 * Registrar los servicios de la aplicación
 */
public function register(): void
{
    Cashier::keepPastDueSubscriptionsActive();
    Cashier::keepIncompleteSubscriptionsActive();
}
```

> [!WARNING]
> Cuando una suscripción se encuentra en estado `incomplete`, no puede cambiarse hasta que se confirme el pago. Por lo tanto, los métodos `swap` y `updateQuantity` lanzarán una excepción cuando la suscripción se encuentre en estado `incomplete`.

<a name="subscription-scopes"></a>
#### Ámbitos de suscripción

La mayoría de los estados de suscripción también están disponibles como ámbitos de consulta para que puedas consultar fácilmente tu base de datos en busca de suscripciones que se encuentren en un estado determinado:

```php
// Obtener todas las suscripciones activas
$subscriptions = Subscription::query()->active()->get();

// Get all of the canceled subscriptions for a user...
$subscriptions = $user->subscriptions()->canceled()->get();
```

A continuación se muestra una lista completa de los ámbitos disponibles:

```php
Subscription::query()->active();
Subscription::query()->canceled();
Subscription::query()->ended();
Subscription::query()->incomplete();
Subscription::query()->notCanceled();
Subscription::query()->notOnGracePeriod();
Subscription::query()->notOnTrial();
Subscription::query()->onGracePeriod();
Subscription::query()->onTrial();
Subscription::query()->pastDue();
Subscription::query()->recurring();
```

<a name="changing-prices"></a>
### Cambio de precios

Después de que un cliente se suscribe a tu aplicación, en ocasiones puede querer cambiar a un nuevo precio de suscripción. Para cambiar a un cliente a un nuevo precio, pasa el identificador del precio de Stripe al método `swap`. Al cambiar precios, se supone que el usuario desea reactivar su suscripción si esta había sido cancelada anteriormente. El identificador de precio proporcionado debe corresponder a un identificador de precio de Stripe disponible en el panel de Stripe:

```php
use App\Models\User;

$user = App\Models\User::find(1);

$user->subscription('default')->swap('price_yearly');
```

Si el cliente se encuentra en período de prueba, el período de prueba se mantendrá. Además, si existe una "cantidad" para la suscripción, esa cantidad también se mantendrá.

Si deseas cambiar los precios y cancelar cualquier período de prueba en el que el cliente se encuentre actualmente, puedes invocar el método `skipTrial`:

```php
$user->subscription('default')
    ->skipTrial()
    ->swap('price_yearly');
```

Si deseas cambiar los precios y facturar inmediatamente al cliente en lugar de esperar a su siguiente ciclo de facturación, puedes usar el método `swapAndInvoice`:

```php
$user = User::find(1);

$user->subscription('default')->swapAndInvoice('price_yearly');
```

<a name="prorations"></a>
#### Prorrateos

De forma predeterminada, Stripe prorratea los cargos al cambiar entre precios. El método `noProrate` puede usarse para actualizar el precio de la suscripción sin prorratear los cargos:

```php
$user->subscription('default')->noProrate()->swap('price_yearly');
```

Para obtener más información sobre el prorrateo de suscripciones, consulta la [documentación de Stripe](https://stripe.com/docs/billing/subscriptions/prorations).

> [!WARNING]
> Ejecutar el método `noProrate` antes del método `swapAndInvoice` no tendrá ningún efecto sobre el prorrateo. Siempre se emitirá una factura.

<a name="subscription-quantity"></a>
### Cantidad de la suscripción

En ocasiones, las suscripciones se ven afectadas por la "cantidad". Por ejemplo, una aplicación de gestión de proyectos podría cobrar $10 por mes por proyecto. Puedes usar los métodos `incrementQuantity` y `decrementQuantity` para incrementar o decrementar fácilmente la cantidad de tu suscripción:

```php
use App\Models\User;

$user = User::find(1);

$user->subscription('default')->incrementQuantity();

// Sumar cinco a la cantidad actual de la suscripción
$user->subscription('default')->incrementQuantity(5);

$user->subscription('default')->decrementQuantity();

// Subtract five from the subscription's current quantity...
$user->subscription('default')->decrementQuantity(5);
```

Alternativamente, puedes establecer una cantidad específica usando el método `updateQuantity`:

```php
$user->subscription('default')->updateQuantity(10);
```

El método `noProrate` puede usarse para actualizar la cantidad de la suscripción sin prorratear los cargos:

```php
$user->subscription('default')->noProrate()->updateQuantity(10);
```

Para obtener más información sobre las cantidades de suscripción, consulta la [documentación de Stripe](https://stripe.com/docs/subscriptions/quantities).

<a name="quantities-for-subscription-with-multiple-products"></a>
#### Cantidades para suscripciones con varios productos

Si tu suscripción es una [suscripción con varios productos](#subscriptions-with-multiple-products), debes pasar el ID del precio cuya cantidad deseas incrementar o decrementar como el segundo argumento a los métodos de incremento/decremento:

```php
$user->subscription('default')->incrementQuantity(1, 'price_chat');
```

<a name="subscriptions-with-multiple-products"></a>
### Suscripciones con varios productos

Las [suscripciones con varios productos](https://stripe.com/docs/billing/subscriptions/multiple-products) te permiten asignar varios productos de facturación a una única suscripción. Por ejemplo, imagina que estás creando una aplicación de "helpdesk" de servicio al cliente que tiene un precio base de suscripción de $10 por mes pero ofrece un producto complementario de chat en vivo por $15 adicionales por mes. La información de las suscripciones con varios productos se almacena en la tabla de base de datos `subscription_items` de Cashier.

Puedes especificar varios productos para una suscripción determinada pasando un arreglo de precios como el segundo argumento al método `newSubscription`:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default', [
        'price_monthly',
        'price_chat',
    ])->create($request->paymentMethodId);

    // ...
});
```

En el ejemplo anterior, el cliente tendrá dos precios adjuntos a su suscripción `default`. Ambos precios se cobrarán en sus respectivos intervalos de facturación. Si es necesario, puedes usar el método `quantity` para indicar una cantidad específica para cada precio:

```php
$user = User::find(1);

$user->newSubscription('default', ['price_monthly', 'price_chat'])
    ->quantity(5, 'price_chat')
    ->create($paymentMethod);
```

Si deseas agregar otro precio a una suscripción existente, puedes invocar el método `addPrice` de la suscripción:

```php
$user = User::find(1);

$user->subscription('default')->addPrice('price_chat');
```

El ejemplo anterior agregará el nuevo precio y se facturará al cliente en su siguiente ciclo de facturación. Si deseas facturar al cliente inmediatamente, puedes usar el método `addPriceAndInvoice`:

```php
$user->subscription('default')->addPriceAndInvoice('price_chat');
```

Si deseas agregar un precio con una cantidad específica, puedes pasar la cantidad como el segundo argumento de los métodos `addPrice` o `addPriceAndInvoice`:

```php
$user = User::find(1);

$user->subscription('default')->addPrice('price_chat', 5);
```

Puedes eliminar precios de las suscripciones usando el método `removePrice`:

```php
$user->subscription('default')->removePrice('price_chat');
```

> [!WARNING]
> No puedes eliminar el último precio de una suscripción. En su lugar, simplemente debes cancelar la suscripción.

<a name="swapping-prices"></a>
#### Cambio de precios

También puedes cambiar los precios adjuntos a una suscripción con varios productos. Por ejemplo, imagina que un cliente tiene una suscripción `price_basic` con un producto complementario `price_chat` y deseas actualizar al cliente del precio `price_basic` al precio `price_pro`:

```php
use App\Models\User;

$user = User::find(1);

$user->subscription('default')->swap(['price_pro', 'price_chat']);
```

Al ejecutar el ejemplo anterior, el elemento de suscripción subyacente con el `price_basic` se elimina y el que tiene el `price_chat` se conserva. Además, se crea un nuevo elemento de suscripción para el `price_pro`.

También puedes especificar opciones de elementos de suscripción pasando un arreglo de pares clave/valor al método `swap`. Por ejemplo, es posible que necesites especificar las cantidades de los precios de la suscripción:

```php
$user = User::find(1);

$user->subscription('default')->swap([
    'price_pro' => ['quantity' => 5],
    'price_chat'
]);
```

Si deseas cambiar un único precio en una suscripción, puedes hacerlo usando el método `swap` en el propio elemento de suscripción. Este enfoque es particularmente útil si deseas conservar todos los metadatos existentes en los demás precios de la suscripción:

```php
$user = User::find(1);

$user->subscription('default')
    ->findItemOrFail('price_basic')
    ->swap('price_pro');
```

<a name="proration"></a>
#### Prorrateo

De forma predeterminada, Stripe prorrateará los cargos al agregar o eliminar precios de una suscripción con varios productos. Si deseas hacer un ajuste de precio sin prorrateo, debes añadir el método `noProrate` a tu operación de precio:

```php
$user->subscription('default')->noProrate()->removePrice('price_chat');
```

<a name="swapping-quantities"></a>
#### Cantidades

Si deseas actualizar las cantidades en precios individuales de la suscripción, puedes hacerlo usando los [métodos de cantidad existentes](#subscription-quantity) pasando el ID del precio como argumento adicional al método:

```php
$user = User::find(1);

$user->subscription('default')->incrementQuantity(5, 'price_chat');

$user->subscription('default')->decrementQuantity(3, 'price_chat');

$user->subscription('default')->updateQuantity(10, 'price_chat');
```

> [!WARNING]
> Cuando una suscripción tiene varios precios, los atributos `stripe_price` y `quantity` en el modelo `Subscription` serán `null`. Para acceder a los atributos individuales del precio, debes usar la relación `items` disponible en el modelo `Subscription`.

<a name="subscription-items"></a>
#### Elementos de suscripción

Cuando una suscripción tiene varios precios, tendrá varios "elementos" de suscripción almacenados en la tabla `subscription_items` de tu base de datos. Puedes acceder a ellos mediante la relación `items` en la suscripción:

```php
use App\Models\User;

$user = User::find(1);

$subscriptionItem = $user->subscription('default')->items->first();

// Recuperar el precio y la cantidad de Stripe para un artículo específico
$stripePrice = $subscriptionItem->stripe_price;
$quantity = $subscriptionItem->quantity;
```

También puedes recuperar un precio específico usando el método `findItemOrFail`:

```php
$user = User::find(1);

$subscriptionItem = $user->subscription('default')->findItemOrFail('price_chat');
```

<a name="multiple-subscriptions"></a>
### Varias suscripciones

Stripe permite que tus clientes tengan varias suscripciones simultáneamente. Por ejemplo, podrías gestionar un gimnasio que ofrece una suscripción de natación y una suscripción de levantamiento de pesas, y cada suscripción puede tener precios diferentes. Por supuesto, los clientes deberían poder suscribirse a cualquiera de los planes o a ambos.

Cuando tu aplicación crea suscripciones, puedes proporcionar el tipo de la suscripción al método `newSubscription`. El tipo puede ser cualquier cadena que represente el tipo de suscripción que el usuario está iniciando:

```php
use Illuminate\Http\Request;

Route::post('/swimming/subscribe', function (Request $request) {
    $request->user()->newSubscription('swimming')
        ->price('price_swimming_monthly')
        ->create($request->paymentMethodId);

    // ...
});
```

En este ejemplo, iniciamos una suscripción mensual de natación para el cliente. Sin embargo, es posible que quiera cambiar a una suscripción anual más adelante. Al ajustar la suscripción del cliente, podemos simplemente cambiar el precio en la suscripción `swimming`:

```php
$user->subscription('swimming')->swap('price_swimming_yearly');
```

Por supuesto, también puedes cancelar la suscripción por completo:

```php
$user->subscription('swimming')->cancel();
```

<a name="usage-based-billing"></a>
### Facturación según el uso

La [facturación según el uso](https://stripe.com/docs/billing/subscriptions/metered-billing) te permite cobrar a los clientes según el uso que hagan de tu producto durante un ciclo de facturación. Por ejemplo, podrías cobrar a los clientes según el número de mensajes de texto o correos electrónicos que envíen por mes.

Para empezar a usar la facturación según el uso, primero deberás crear un nuevo producto en tu panel de Stripe con un [modelo de facturación según el uso](https://docs.stripe.com/billing/subscriptions/usage-based/implementation-guide) y un [medidor](https://docs.stripe.com/billing/subscriptions/usage-based/recording-usage#configure-meter). Después de crear el medidor, almacena el nombre del evento asociado y el ID del medidor, que necesitarás para informar y recuperar el uso. A continuación, usa el método `meteredPrice` para agregar el ID del precio medido a una suscripción del cliente:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default')
        ->meteredPrice('price_metered')
        ->create($request->paymentMethodId);

    // ...
});
```

También puedes iniciar una suscripción medida mediante [Stripe Checkout](#checkout):

```php
$checkout = Auth::user()
    ->newSubscription('default', [])
    ->meteredPrice('price_metered')
    ->checkout();

return view('your-checkout-view', [
    'checkout' => $checkout,
]);
```

<a name="reporting-usage"></a>
#### Informe del uso

A medida que tu cliente usa tu aplicación, informarás su uso a Stripe para que pueda facturarse con precisión. Para informar el uso de un evento medido, puedes usar el método `reportMeterEvent` en tu modelo `Billable`:

```php
$user = User::find(1);

$user->reportMeterEvent('emails-sent');
```

De forma predeterminada, se agrega una "cantidad de uso" de 1 al período de facturación. Alternativamente, puedes pasar una cantidad específica de "uso" para agregarla al uso del cliente durante el período de facturación:

```php
$user = User::find(1);

$user->reportMeterEvent('emails-sent', quantity: 15);
```

Para recuperar el resumen de eventos de un cliente para un medidor, puedes usar el método `meterEventSummaries` de una instancia de `Billable`:

```php
$user = User::find(1);

$meterUsage = $user->meterEventSummaries($meterId);

$meterUsage->first()->aggregated_value; // 10
```

Consulta la [documentación del objeto Meter Event Summary](https://docs.stripe.com/api/billing/meter-event_summary/object) de Stripe para obtener más información sobre los resúmenes de eventos del medidor.

Para [listar todos los medidores](https://docs.stripe.com/api/billing/meter/list), puedes usar el método `meters` de una instancia de `Billable`:

```php
$user = User::find(1);

$user->meters();
```

<a name="subscription-taxes"></a>
### Impuestos de la suscripción

> [!NOTE]
> En lugar de calcular las tasas impositivas manualmente, puedes [calcular automáticamente los impuestos usando Stripe Tax](#tax-configuration)

Para especificar las tasas impositivas que un usuario paga en una suscripción, debes implementar el método `taxRates` en tu modelo facturable y devolver un arreglo que contenga los ID de tasas impositivas de Stripe. Puedes definir estas tasas impositivas en [tu panel de Stripe](https://dashboard.stripe.com/test/tax-rates):

```php
/**
 * The tax rates that should apply to the customer's subscriptions.
 *
 * @return array<int, string>
 */
public function taxRates(): array
{
    return ['txr_id'];
}
```

El método `taxRates` te permite aplicar una tasa impositiva cliente por cliente, lo que puede ser útil para una base de usuarios que abarca varios países y tasas impositivas.

Si estás ofreciendo suscripciones con varios productos, puedes definir tasas impositivas diferentes para cada precio implementando un método `priceTaxRates` en tu modelo facturable:

```php
/**
 * The tax rates that should apply to the customer's subscriptions.
 *
 * @return array<string, array<int, string>>
 */
public function priceTaxRates(): array
{
    return [
        'price_monthly' => ['txr_id'],
    ];
}
```

> [!WARNING]
> El método `taxRates` solo se aplica a los cargos por suscripción. Si usas Cashier para hacer cargos "únicos", deberás especificar manualmente la tasa impositiva en ese momento.

<a name="syncing-tax-rates"></a>
#### Sincronización de tasas impositivas

Al cambiar los ID de tasas impositivas definidos en el código que devuelve el método `taxRates`, las configuraciones impositivas de cualquier suscripción existente del usuario permanecerán iguales. Si deseas actualizar el valor impositivo de las suscripciones existentes con los nuevos valores de `taxRates`, debes llamar al método `syncTaxRates` en la instancia de suscripción del usuario:

```php
$user->subscription('default')->syncTaxRates();
```

Esto también sincronizará cualquier tasa impositiva de elementos para una suscripción con varios productos. Si tu aplicación está ofreciendo suscripciones con varios productos, debes asegurarte de que tu modelo facturable implemente el método `priceTaxRates` [analizado anteriormente](#subscription-taxes).

<a name="tax-exemption"></a>
#### Exención fiscal

Cashier también ofrece los métodos `isNotTaxExempt`, `isTaxExempt` y `reverseChargeApplies` para determinar si el cliente está exento de impuestos. Estos métodos llamarán a la API de Stripe para determinar el estado de exención fiscal de un cliente:

```php
use App\Models\User;

$user = User::find(1);

$user->isTaxExempt();
$user->isNotTaxExempt();
$user->reverseChargeApplies();
```

> [!WARNING]
> Estos métodos también están disponibles en cualquier objeto `Laravel\Cashier\Invoice`. Sin embargo, cuando se invocan en un objeto `Invoice`, los métodos determinarán el estado de exención en el momento en que se creó la factura.

<a name="subscription-anchor-date"></a>
### Fecha de anclaje de la suscripción

De forma predeterminada, el anclaje del ciclo de facturación es la fecha en que se creó la suscripción o, si se usa un período de prueba, la fecha en que termina el período de prueba. Si deseas modificar la fecha de anclaje de la facturación, puedes usar el método `anchorBillingCycleOn`:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $anchor = Carbon::parse('first day of next month');

    $request->user()->newSubscription('default', 'price_monthly')
        ->anchorBillingCycleOn($anchor->startOfDay())
        ->create($request->paymentMethodId);

    // ...
});
```

Para obtener más información sobre la gestión de los ciclos de facturación de suscripciones, consulta la [documentación sobre el ciclo de facturación de Stripe](https://stripe.com/docs/billing/subscriptions/billing-cycle)

<a name="cancelling-subscriptions"></a>
### Cancelación de suscripciones

Para cancelar una suscripción, llama al método `cancel` en la suscripción del usuario:

```php
$user->subscription('default')->cancel();
```

Cuando se cancela una suscripción, Cashier establecerá automáticamente la columna `ends_at` en tu tabla de base de datos `subscriptions`. Esta columna se usa para saber cuándo el método `subscribed` debe empezar a devolver `false`.

Por ejemplo, si un cliente cancela una suscripción el 1 de marzo, pero la suscripción no estaba programada para terminar hasta el 5 de marzo, el método `subscribed` seguirá devolviendo `true` hasta el 5 de marzo. Esto se hace porque normalmente se permite a un usuario seguir usando una aplicación hasta el final de su ciclo de facturación.

Puedes determinar si un usuario ha cancelado su suscripción pero todavía se encuentra en su "período de gracia" usando el método `onGracePeriod`:

```php
if ($user->subscription('default')->onGracePeriod()) {
    // ...
}
```

Si deseas cancelar una suscripción inmediatamente, llama al método `cancelNow` en la suscripción del usuario:

```php
$user->subscription('default')->cancelNow();
```

Si deseas cancelar una suscripción inmediatamente y facturar el uso medido restante que no se haya facturado o los nuevos elementos de factura de prorrateo pendientes, llama al método `cancelNowAndInvoice` en la suscripción del usuario:

```php
$user->subscription('default')->cancelNowAndInvoice();
```

También puedes elegir cancelar la suscripción en un momento específico:

```php
$user->subscription('default')->cancelAt(
    now()->plus(days: 10)
);
```

Por último, siempre debes cancelar las suscripciones del usuario antes de eliminar el modelo de usuario asociado:

```php
$user->subscription('default')->cancelNow();

$user->delete();
```

<a name="resuming-subscriptions"></a>
### Reanudación de suscripciones

Si un cliente ha cancelado su suscripción y deseas reanudarla, puedes invocar el método `resume` en la suscripción. El cliente debe seguir dentro de su "período de gracia" para poder reanudar una suscripción:

```php
$user->subscription('default')->resume();
```

Si el cliente cancela una suscripción y luego reanuda esa suscripción antes de que expire por completo, no se le facturará inmediatamente. En su lugar, su suscripción se reactivará y se le facturará según el ciclo de facturación original.

<a name="subscription-trials"></a>
## Períodos de prueba de suscripciones

<a name="with-payment-method-up-front"></a>
### Con método de pago por adelantado

Si deseas ofrecer períodos de prueba a tus clientes recopilando aun así la información del método de pago por adelantado, debes usar el método `trialDays` al crear tus suscripciones:

```php
use Illuminate\Http\Request;

Route::post('/user/subscribe', function (Request $request) {
    $request->user()->newSubscription('default', 'price_monthly')
        ->trialDays(10)
        ->create($request->paymentMethodId);

    // ...
});
```

Este método establecerá la fecha de finalización del período de prueba en el registro de la suscripción dentro de la base de datos e indicará a Stripe que no comience a facturar al cliente hasta después de esa fecha. Al usar el método `trialDays`, Cashier sobrescribirá cualquier período de prueba predeterminado configurado para el precio en Stripe.

> [!WARNING]
> Si la suscripción del cliente no se cancela antes de la fecha de finalización del período de prueba, se le cobrará tan pronto como expire el período de prueba, por lo que debes asegurarte de notificar a tus usuarios su fecha de finalización del período de prueba.

El método `trialUntil` te permite proporcionar una instancia de `DateTime` que especifica cuándo debe terminar el período de prueba:

```php
use Illuminate\Support\Carbon;

$user->newSubscription('default', 'price_monthly')
    ->trialUntil(Carbon::now()->plus(days: 10))
    ->create($paymentMethod);
```

Puedes determinar si un usuario se encuentra dentro de su período de prueba usando el método `onTrial` de la instancia del usuario o el método `onTrial` de la instancia de la suscripción. Los dos ejemplos siguientes son equivalentes:

```php
if ($user->onTrial('default')) {
    // ...
}

if ($user->subscription('default')->onTrial()) {
    // ...
}
```

Puedes usar el método `endTrial` para finalizar inmediatamente una prueba de suscripción:

```php
$user->subscription('default')->endTrial();
```

Para determinar si una prueba existente ha expirado, puedes usar los métodos `hasExpiredTrial`:

```php
if ($user->hasExpiredTrial('default')) {
    // ...
}

if ($user->subscription('default')->hasExpiredTrial()) {
    // ...
}
```

<a name="defining-trial-days-in-stripe-cashier"></a>
#### Definición de días de prueba en Stripe / Cashier

Puedes elegir definir cuántos días de prueba reciben tus precios en el panel de Stripe o pasarlos siempre explícitamente usando Cashier. Si eliges definir los días de prueba de tu precio en Stripe, debes ser consciente de que las nuevas suscripciones, incluidas las nuevas suscripciones de un cliente que tuvo una suscripción en el pasado, siempre recibirán un período de prueba a menos que llames explícitamente al método `skipTrial()`.

<a name="without-payment-method-up-front"></a>
### Sin método de pago por adelantado

Si deseas ofrecer períodos de prueba sin recopilar la información del método de pago del usuario por adelantado, puedes establecer la columna `trial_ends_at` en el registro del usuario con tu fecha de finalización de prueba deseada. Normalmente, esto se hace durante el registro del usuario:

```php
use App\Models\User;

$user = User::create([
    // ...
    'trial_ends_at' => now()->plus(days: 10),
]);
```

> [!WARNING]
> Asegúrate de agregar un [cast de fecha](/docs/{{version}}/eloquent-mutators#date-casting) para el atributo `trial_ends_at` dentro de la definición de clase de tu modelo facturable.

Cashier se refiere a este tipo de prueba como una "prueba genérica", ya que no está adjunta a ninguna suscripción existente. El método `onTrial` en la instancia del modelo facturable devolverá `true` si la fecha actual no ha superado el valor de `trial_ends_at`:

```php
if ($user->onTrial()) {
    // User is within their trial period...
}
```

Una vez que estés listo para crear una suscripción real para el usuario, puedes usar el método `newSubscription` como de costumbre:

```php
$user = User::find(1);

$user->newSubscription('default', 'price_monthly')->create($paymentMethod);
```

Para recuperar la fecha de finalización de la prueba del usuario, puedes usar el método `trialEndsAt`. Este método devolverá una instancia de Carbon si un usuario está en prueba o `null` si no lo está. También puedes pasar un parámetro opcional de tipo de suscripción si deseas obtener la fecha de finalización de la prueba para una suscripción específica distinta de la predeterminada:

```php
if ($user->onTrial()) {
    $trialEndsAt = $user->trialEndsAt('main');
}
```

También puedes usar el método `onGenericTrial` si deseas saber específicamente que el usuario se encuentra dentro de su período de prueba "genérico" y aún no ha creado una suscripción real:

```php
if ($user->onGenericTrial()) {
    // User is within their "generic" trial period...
}
```

<a name="extending-trials"></a>
### Ampliación de períodos de prueba

El método `extendTrial` te permite ampliar el período de prueba de una suscripción después de que la suscripción haya sido creada. Si la prueba ya ha expirado y el cliente ya está siendo facturado por la suscripción, aun así puedes ofrecerle una prueba ampliada. El tiempo transcurrido dentro del período de prueba se deducirá de la siguiente factura del cliente:

```php
use App\Models\User;

$subscription = User::find(1)->subscription('default');

// End the trial 7 days from now...
$subscription->extendTrial(
    now()->plus(days: 7)
);

// Add an additional 5 days to the trial...
$subscription->extendTrial(
    $subscription->trial_ends_at->plus(days: 5)
);
```

<a name="handling-stripe-webhooks"></a>
## Gestión de webhooks de Stripe

> [!NOTE]
> Puedes usar [la CLI de Stripe](https://stripe.com/docs/stripe-cli) para ayudar a probar webhooks durante el desarrollo local.

Stripe puede notificar a tu aplicación diversos eventos mediante webhooks. De forma predeterminada, el proveedor de servicios de Cashier registra automáticamente una ruta que apunta al controlador de webhook de Cashier. Este controlador gestionará todas las solicitudes de webhook entrantes.

De forma predeterminada, el controlador de webhook de Cashier gestionará automáticamente las cancelaciones de suscripciones que tengan demasiados cargos fallidos (según lo definido por tus configuraciones de Stripe), las actualizaciones de clientes, las eliminaciones de clientes, las actualizaciones de suscripciones y los cambios de métodos de pago; sin embargo, como pronto descubriremos, puedes extender este controlador para gestionar cualquier evento de webhook de Stripe que desees.

Para asegurarte de que tu aplicación pueda gestionar webhooks de Stripe, asegúrate de configurar la URL del webhook en el panel de control de Stripe. De forma predeterminada, el controlador de webhook de Cashier responde a la ruta de URL `/stripe/webhook`. La lista completa de todos los webhooks que debes activar en el panel de control de Stripe es:

- `customer.subscription.created`
- `customer.subscription.updated`
- `customer.subscription.deleted`
- `customer.updated`
- `customer.deleted`
- `payment_method.automatically_updated`
- `invoice.payment_action_required`
- `invoice.payment_succeeded`

Por comodidad, Cashier incluye un comando de Artisan `cashier:webhook`. Este comando creará un webhook en Stripe que escucha todos los eventos requeridos por Cashier:

```shell
php artisan cashier:webhook
```

De forma predeterminada, el webhook creado apuntará a la URL definida por la variable de entorno `APP_URL` y la ruta `cashier.webhook` incluida con Cashier. Puedes proporcionar la opción `--url` al invocar el comando si deseas usar una URL diferente:

```shell
php artisan cashier:webhook --url "https://example.com/stripe/webhook"
```

El webhook creado usará la misma versión de la API de Stripe que Cashier, que está determinada por tu versión instalada de `stripe/stripe-php`. Si deseas usar una versión de Stripe diferente, puedes proporcionar la opción `--api-version`:

```shell
php artisan cashier:webhook --api-version="2019-12-03"
```

Después de su creación, el webhook estará activo inmediatamente. Si deseas crear el webhook pero mantenerlo desactivado hasta que estés listo, puedes proporcionar la opción `--disabled` al invocar el comando:

```shell
php artisan cashier:webhook --disabled
```

> [!WARNING]
> Asegúrate de proteger las solicitudes de webhook entrantes de Stripe con el middleware de [verificación de firma del webhook](#verifying-webhook-signatures) incluido con Cashier.

<a name="webhooks-csrf-protection"></a>
#### Webhooks y protección CSRF

Como los webhooks de Stripe necesitan omitir la [protección CSRF](/docs/{{version}}/csrf) de Laravel, debes asegurarte de que Laravel no intente validar el token CSRF para los webhooks entrantes de Stripe. Para lograrlo, debes excluir `stripe/*` de la protección CSRF en el archivo `bootstrap/app.php` de tu aplicación:

```php
->withMiddleware(function (Middleware $middleware): void {
    $middleware->preventRequestForgery(except: [
        'stripe/*',
    ]);
})
```

<a name="defining-webhook-event-handlers"></a>
### Definición de controladores de eventos del webhook

Cashier gestiona automáticamente las cancelaciones de suscripciones por cargos fallidos y otros eventos comunes de webhook de Stripe. Sin embargo, si tienes eventos adicionales de webhook que deseas gestionar, puedes hacerlo escuchando los siguientes eventos que Cashier despacha:

- `Laravel\Cashier\Events\WebhookReceived`
- `Laravel\Cashier\Events\WebhookHandled`

Ambos eventos contienen la carga completa del webhook de Stripe. Por ejemplo, si deseas gestionar el webhook `invoice.payment_succeeded`, puedes registrar un [escuchador](/docs/{{version}}/events#defining-listeners) que gestionará el evento:

```php
<?php

namespace App\Listeners;

use Laravel\Cashier\Events\WebhookReceived;

class StripeEventListener
{
    /**
     * Handle received Stripe webhooks.
     */
    public function handle(WebhookReceived $event): void
    {
        if ($event->payload['type'] === 'invoice.payment_succeeded') {
            // Handle the incoming event...
        }
    }
}
```

<a name="verifying-webhook-signatures"></a>
### Verificación de firmas del webhook

Para proteger tus webhooks, puedes usar [las firmas de webhook de Stripe](https://stripe.com/docs/webhooks/signatures). Por comodidad, Cashier incluye automáticamente un middleware que valida que la solicitud de webhook entrante de Stripe sea válida.

Para activar la verificación del webhook, asegúrate de que la variable de entorno `STRIPE_WEBHOOK_SECRET` esté establecida en el archivo `.env` de tu aplicación. El `secret` del webhook puede obtenerse desde el panel de tu cuenta de Stripe.

<a name="single-charges"></a>
## Cargos únicos

<a name="simple-charge"></a>
### Cargo sencillo

Si deseas hacer un cargo único a un cliente usando un identificador de método de pago, puedes usar el método `charge` en una instancia de modelo facturable. Si necesitas recopilar los datos de pago de un cliente antes de procesar un cargo único, consulta la documentación del [Payment Element para cargos únicos](#payment-element-for-single-charges):

```php
use Illuminate\Http\Request;

Route::post('/purchase', function (Request $request) {
    $payment = $request->user()->charge(
        100, $request->paymentMethodId
    );

    // ...
});
```

El método `charge` acepta un arreglo como su tercer argumento, lo que te permite pasar las opciones que desees a la creación subyacente del Payment Intent de Stripe. Puedes encontrar más información sobre las opciones disponibles al crear Payment Intents en la [documentación de Stripe](https://stripe.com/docs/api/payment_intents/create):

```php
$user->charge(100, $paymentMethod, [
    'custom_option' => $value,
]);
```

También puedes usar el método `charge` sin un cliente o usuario subyacente. Para lograrlo, invoca el método `charge` en una nueva instancia del modelo facturable de tu aplicación:

```php
use App\Models\User;

$payment = (new User)->charge(100, $paymentMethod);
```

El método `charge` lanzará una excepción si el cargo falla. Si el cargo tiene éxito, el método devolverá una instancia de `Laravel\Cashier\Payment`:

```php
try {
    $payment = $user->charge(100, $paymentMethod);
} catch (Exception $e) {
    // ...
}
```

> [!WARNING]
> El método `charge` acepta el importe del pago en la denominación más baja de la moneda usada por tu aplicación. Por ejemplo, si los clientes pagan en dólares estadounidenses, los importes deben especificarse en centavos.

<a name="charge-with-invoice"></a>
### Cargo con factura

En ocasiones, es posible que necesites hacer un cargo único y ofrecer una factura en PDF a tu cliente. El método `invoicePrice` te permite hacerlo. Por ejemplo, facturémosle a un cliente cinco camisetas nuevas:

```php
$user->invoicePrice('price_tshirt', 5);
```

La factura se cargará inmediatamente al método de pago predeterminado del usuario. El método `invoicePrice` también acepta un arreglo como su tercer argumento. Este arreglo contiene las opciones de facturación del elemento de factura. El cuarto argumento aceptado por el método también es un arreglo que debe contener las opciones de facturación de la factura en sí:

```php
$user->invoicePrice('price_tshirt', 5, [
    'discounts' => [
        ['coupon' => 'SUMMER21SALE']
    ],
], [
    'default_tax_rates' => ['txr_id'],
]);
```

De forma similar a `invoicePrice`, puedes usar el método `tabPrice` para crear un cargo único por varios elementos (hasta 250 elementos por factura) agregándolos a la "cuenta" del cliente y luego facturando al cliente. Por ejemplo, podríamos facturar a un cliente cinco camisetas y dos tazas:

```php
$user->tabPrice('price_tshirt', 5);
$user->tabPrice('price_mug', 2);
$user->invoice();
```

Alternativamente, puedes usar el método `invoiceFor` para hacer un cargo "único" contra el método de pago predeterminado del cliente:

```php
$user->invoiceFor('One Time Fee', 500);
```

Aunque el método `invoiceFor` está disponible para que lo uses, se recomienda que uses los métodos `invoicePrice` y `tabPrice` con precios predefinidos. Al hacerlo, tendrás acceso a mejores análisis y datos dentro de tu panel de Stripe sobre tus ventas por producto.

> [!WARNING]
> Los métodos `invoice`, `invoicePrice` e `invoiceFor` crearán una factura de Stripe que reintentará los cobros fallidos. Si no deseas que las facturas reintenten cargos fallidos, deberás cerrarlas usando la API de Stripe después del primer cargo fallido.

<a name="creating-payment-intents"></a>
### Creación de Payment Intents

Puedes crear un nuevo Payment Intent de Stripe invocando el método `pay` en una instancia de modelo facturable. Llamar a este método creará un Payment Intent encapsulado en una instancia de `Laravel\Cashier\Payment`:

```php
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $payment = $request->user()->pay(
        $request->get('amount')
    );

    return $payment->client_secret;
});
```

Después de crear el Payment Intent, puedes devolver el secreto de cliente al frontend de tu aplicación para que el usuario pueda completar el pago en su navegador. Para leer más sobre la creación de flujos de pago completos usando Payment Intents de Stripe, consulta la [documentación de Stripe](https://stripe.com/docs/payments/accept-a-payment?platform=web).

Al usar el método `pay`, los métodos de pago predeterminados activados en tu panel de Stripe estarán disponibles para el cliente. Alternativamente, si solo deseas permitir que se usen algunos métodos de pago específicos, puedes usar el método `payWith`:

```php
use Illuminate\Http\Request;

Route::post('/pay', function (Request $request) {
    $payment = $request->user()->payWith(
        $request->get('amount'), ['card', 'bancontact']
    );

    return $payment->client_secret;
});
```

> [!WARNING]
> Los métodos `pay` y `payWith` aceptan el importe del pago en la denominación más baja de la moneda usada por tu aplicación. Por ejemplo, si los clientes pagan en dólares estadounidenses, los importes deben especificarse en centavos.

<a name="refunding-charges"></a>
### Reembolso de cargos

Si necesitas reembolsar un pago de Stripe, puedes usar el método `refund`. Este método acepta el ID del Payment Intent de Stripe como su primer argumento:

```php
$payment = $user->charge(100, $paymentMethodId);

$user->refund($payment->id);
```

<a name="invoices"></a>
## Facturas

<a name="retrieving-invoices"></a>
### Recuperación de facturas

Puedes recuperar fácilmente un arreglo de las facturas de un modelo facturable usando el método `invoices`. El método `invoices` devuelve una colección de instancias de `Laravel\Cashier\Invoice`:

```php
$invoices = $user->invoices();
```

Si deseas incluir las facturas pendientes en los resultados, puedes usar el método `invoicesIncludingPending`:

```php
$invoices = $user->invoicesIncludingPending();
```

Puedes usar el método `findInvoice` para recuperar una factura específica por su ID:

```php
$invoice = $user->findInvoice($invoiceId);
```

<a name="displaying-invoice-information"></a>
#### Visualización de la información de la factura

Al enumerar las facturas del cliente, puedes usar los métodos de la factura para mostrar la información relevante de la factura. Por ejemplo, es posible que desees enumerar cada factura en una tabla, para que el usuario pueda descargar cualquiera de ellas fácilmente:

```blade
<table>
    @foreach ($invoices as $invoice)
        <tr>
            <td>{{ $invoice->date()->toFormattedDateString() }}</td>
            <td>{{ $invoice->total() }}</td>
            <td><a href="/user/invoice/{{ $invoice->id }}">Download</a></td>
        </tr>
    @endforeach
</table>
```

<a name="upcoming-invoices"></a>
### Facturas próximas

Para recuperar la factura próxima de un cliente, puedes usar el método `upcomingInvoice`:

```php
$invoice = $user->upcomingInvoice();
```

Del mismo modo, si el cliente tiene varias suscripciones, también puedes recuperar la factura próxima para una suscripción específica:

```php
$invoice = $user->subscription('default')->upcomingInvoice();
```

<a name="previewing-subscription-invoices"></a>
### Vista previa de facturas de suscripción

Usando el método `previewInvoice`, puedes obtener una vista previa de una factura antes de hacer cambios de precio. Esto te permitirá determinar cómo se verá la factura de tu cliente cuando se haga un cambio de precio determinado:

```php
$invoice = $user->subscription('default')->previewInvoice('price_yearly');
```

Puedes pasar un arreglo de precios al método `previewInvoice` para obtener una vista previa de facturas con varios precios nuevos:

```php
$invoice = $user->subscription('default')->previewInvoice(['price_yearly', 'price_metered']);
```

<a name="generating-invoice-pdfs"></a>
### Generación de PDF de facturas

Antes de generar PDF de facturas, debes usar Composer para instalar la biblioteca Dompdf, que es el renderizador de facturas predeterminado de Cashier:

```shell
composer require dompdf/dompdf
```

Desde una ruta o un controlador, puedes usar el método `downloadInvoice` para generar una descarga en PDF de una factura determinada. Este método generará automáticamente la respuesta HTTP adecuada necesaria para descargar la factura:

```php
use Illuminate\Http\Request;

Route::get('/user/invoice/{invoice}', function (Request $request, string $invoiceId) {
    return $request->user()->downloadInvoice($invoiceId);
});
```

De forma predeterminada, todos los datos de la factura se derivan de los datos del cliente y de la factura almacenados en Stripe. El nombre de archivo se basa en tu valor de configuración `app.name`. Sin embargo, puedes personalizar parte de estos datos proporcionando un arreglo como el segundo argumento al método `downloadInvoice`. Este arreglo te permite personalizar información como los datos de tu empresa y de tu producto:

```php
return $request->user()->downloadInvoice($invoiceId, [
    'vendor' => 'Your Company',
    'product' => 'Your Product',
    'street' => 'Main Str. 1',
    'location' => '2000 Antwerp, Belgium',
    'phone' => '+32 499 00 00 00',
    'email' => 'info@example.com',
    'url' => 'https://example.com',
    'vendorVat' => 'BE123456789',
]);
```

El método `downloadInvoice` también permite un nombre de archivo personalizado mediante su tercer argumento. Este nombre de archivo se completará automáticamente con el sufijo `.pdf`:

```php
return $request->user()->downloadInvoice($invoiceId, [], 'my-invoice');
```

<a name="custom-invoice-render"></a>
#### Renderizador de facturas personalizado

Cashier también hace posible usar un renderizador de facturas personalizado. De forma predeterminada, Cashier usa la implementación `DompdfInvoiceRenderer`, que utiliza la biblioteca de PHP [dompdf](https://github.com/dompdf/dompdf) para generar las facturas de Cashier. Sin embargo, puedes usar cualquier renderizador que desees implementando la interfaz `Laravel\Cashier\Contracts\InvoiceRenderer`. Por ejemplo, es posible que desees renderizar un PDF de factura usando una llamada a la API a un servicio externo de renderizado de PDF:

```php
use Illuminate\Support\Facades\Http;
use Laravel\Cashier\Contracts\InvoiceRenderer;
use Laravel\Cashier\Invoice;

class ApiInvoiceRenderer implements InvoiceRenderer
{
    /**
     * Renderizar la factura dada y devolver los bytes sin procesar del PDF
     */
    public function render(Invoice $invoice, array $data = [], array $options = []): string
    {
        $html = $invoice->view($data)->render();

        return Http::get('https://example.com/html-to-pdf', ['html' => $html])->get()->body();
    }
}
```

Una vez que hayas implementado el contrato del renderizador de facturas, debes actualizar el valor de configuración `cashier.invoices.renderer` en el archivo de configuración `config/cashier.php` de tu aplicación. Este valor de configuración debe establecerse en el nombre de clase de tu implementación personalizada del renderizador.

<a name="checkout"></a>
## Checkout

Cashier Stripe también ofrece compatibilidad con [Stripe Checkout](https://stripe.com/payments/checkout). Stripe Checkout elimina las complicaciones de implementar páginas personalizadas para aceptar pagos proporcionando una página de pago alojada y preconstruida.

La siguiente documentación contiene información sobre cómo empezar a usar Stripe Checkout con Cashier. Para obtener más información sobre Stripe Checkout, también deberías considerar revisar [la documentación propia de Stripe sobre Checkout](https://stripe.com/docs/payments/checkout).

<a name="product-checkouts"></a>
### Checkouts de productos

Puedes realizar un checkout para un producto existente creado en tu panel de Stripe usando el método `checkout` en un modelo facturable. El método `checkout` iniciará una nueva sesión de Stripe Checkout. De forma predeterminada, se requiere que pases un ID de precio de Stripe:

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout('price_tshirt');
});
```

Si es necesario, también puedes especificar una cantidad del producto:

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 15]);
});
```

Cuando un cliente visita esta ruta, será redirigido a la página de Checkout de Stripe. De forma predeterminada, cuando un usuario completa correctamente o cancela una compra, será redirigido a la ubicación de tu ruta `home`, pero puedes especificar URL de devolución de llamada personalizadas usando las opciones `success_url` y `cancel_url`:

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 1], [
        'success_url' => route('your-success-route'),
        'cancel_url' => route('your-cancel-route'),
    ]);
});
```

Al definir tu opción de checkout `success_url`, puedes indicar a Stripe que agregue el ID de sesión de checkout como parámetro de cadena de consulta al invocar tu URL. Para hacerlo, agrega la cadena literal `{CHECKOUT_SESSION_ID}` a la cadena de consulta de tu `success_url`. Stripe reemplazará este marcador con el ID real de la sesión de checkout:

```php
use Illuminate\Http\Request;
use Stripe\Checkout\Session;
use Stripe\Customer;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()->checkout(['price_tshirt' => 1], [
        'success_url' => route('checkout-success').'?session_id={CHECKOUT_SESSION_ID}',
        'cancel_url' => route('checkout-cancel'),
    ]);
});

Route::get('/checkout-success', function (Request $request) {
    $checkoutSession = $request->user()->stripe()->checkout->sessions->retrieve($request->get('session_id'));

    return view('checkout.success', ['checkoutSession' => $checkoutSession]);
})->name('checkout-success');
```

<a name="checkout-promotion-codes"></a>
#### Códigos promocionales

De forma predeterminada, Stripe Checkout no permite [códigos promocionales canjeables por el usuario](https://stripe.com/docs/billing/subscriptions/discounts/codes). Afortunadamente, hay una forma sencilla de activarlos para tu página de Checkout. Para hacerlo, puedes invocar el método `allowPromotionCodes`:

```php
use Illuminate\Http\Request;

Route::get('/product-checkout', function (Request $request) {
    return $request->user()
        ->allowPromotionCodes()
        ->checkout('price_tshirt');
});
```

<a name="single-charge-checkouts"></a>
### Checkouts de cargo único

También puedes realizar un cargo sencillo para un producto puntual que no haya sido creado en tu panel de Stripe. Para hacerlo, puedes usar el método `checkoutCharge` en un modelo facturable y pasarle un importe cobrable, un nombre de producto y una cantidad opcional. Cuando un cliente visita esta ruta, será redirigido a la página de Checkout de Stripe:

```php
use Illuminate\Http\Request;

Route::get('/charge-checkout', function (Request $request) {
    return $request->user()->checkoutCharge(1200, 'T-Shirt', 5);
});
```

> [!WARNING]
> Al usar el método `checkoutCharge`, Stripe siempre creará un nuevo producto y precio en tu panel de Stripe. Por lo tanto, recomendamos que crees los productos por adelantado en tu panel de Stripe y uses el método `checkout` en su lugar.

<a name="subscription-checkouts"></a>
### Checkouts de suscripción

> [!WARNING]
> Usar Stripe Checkout para suscripciones requiere activar el webhook `customer.subscription.created` en tu panel de Stripe. Este webhook creará el registro de la suscripción en tu base de datos y almacenará todos los elementos de suscripción relevantes.

También puedes usar Stripe Checkout para iniciar suscripciones. Después de definir tu suscripción con los métodos de constructor de suscripción de Cashier, puedes llamar al método `checkout `. Cuando un cliente visita esta ruta, será redirigido a la página de Checkout de Stripe:

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->checkout();
});
```

Al igual que con los checkouts de productos, puedes personalizar las URL de éxito y cancelación:

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->checkout([
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

Por supuesto, también puedes activar los códigos promocionales para los checkouts de suscripción:

```php
use Illuminate\Http\Request;

Route::get('/subscription-checkout', function (Request $request) {
    return $request->user()
        ->newSubscription('default', 'price_monthly')
        ->allowPromotionCodes()
        ->checkout();
});
```

> [!WARNING]
> Lamentablemente, Stripe Checkout no admite todas las opciones de facturación por suscripción al iniciar suscripciones. Usar el método `anchorBillingCycleOn` en el constructor de la suscripción, establecer el comportamiento de prorrateo o establecer el comportamiento de pago no tendrá ningún efecto durante las sesiones de Stripe Checkout. Consulta [la documentación de la API de sesión de Stripe Checkout](https://stripe.com/docs/api/checkout/sessions/create) para revisar qué parámetros están disponibles.

<a name="stripe-checkout-trial-periods"></a>
#### Stripe Checkout y períodos de prueba

Por supuesto, puedes definir un período de prueba al construir una suscripción que se completará usando Stripe Checkout:

```php
$checkout = Auth::user()->newSubscription('default', 'price_monthly')
    ->trialDays(3)
    ->checkout();
```

Sin embargo, el período de prueba debe ser de al menos 48 horas, que es la cantidad mínima de tiempo de prueba admitida por Stripe Checkout.

<a name="stripe-checkout-subscriptions-and-webhooks"></a>
#### Suscripciones y webhooks

Recuerda que Stripe y Cashier actualizan los estados de suscripción mediante webhooks, por lo que existe la posibilidad de que una suscripción aún no esté activa cuando el cliente regrese a la aplicación después de introducir su información de pago. Para gestionar este escenario, es posible que desees mostrar un mensaje informando al usuario de que su pago o suscripción está pendiente.

<a name="collecting-tax-ids"></a>
### Recopilación de identificadores fiscales

Checkout también admite recopilar el identificador fiscal de un cliente. Para activarlo en una sesión de checkout, invoca el método `collectTaxIds` al crear la sesión:

```php
$checkout = $user->collectTaxIds()->checkout('price_tshirt');
```

Cuando se invoca este método, una nueva casilla de verificación estará disponible para el cliente que le permitirá indicar si está comprando como empresa. Si es así, tendrá la oportunidad de proporcionar su número de identificador fiscal.

> [!NOTE]
> Si ya has configurado [la recopilación automática de impuestos](#tax-configuration) en el proveedor de servicios de tu aplicación, esta función se activará automáticamente y no será necesario invocar el método `collectTaxIds`.

<a name="guest-checkouts"></a>
### Checkouts de invitado

Usando el método `Checkout::guest`, puedes iniciar sesiones de checkout para invitados de tu aplicación que no tienen una "cuenta":

```php
use Illuminate\Http\Request;
use Laravel\Cashier\Checkout;

Route::get('/product-checkout', function (Request $request) {
    return Checkout::guest()->create('price_tshirt', [
        'success_url' => route('your-success-route'),
        'cancel_url' => route('your-cancel-route'),
    ]);
});
```

De forma similar a cuando se crean sesiones de checkout para usuarios existentes, puedes utilizar métodos adicionales disponibles en la instancia de `Laravel\Cashier\CheckoutBuilder` para personalizar la sesión de checkout de invitado:

```php
use Illuminate\Http\Request;
use Laravel\Cashier\Checkout;

Route::get('/product-checkout', function (Request $request) {
    return Checkout::guest()
        ->withPromotionCode('promo-code')
        ->create('price_tshirt', [
            'success_url' => route('your-success-route'),
            'cancel_url' => route('your-cancel-route'),
        ]);
});
```

Después de completar un checkout de invitado, Stripe puede despachar un evento de webhook `checkout.session.completed`, así que asegúrate de [configurar tu webhook de Stripe](https://dashboard.stripe.com/webhooks) para que realmente envíe este evento a tu aplicación. Una vez activado el webhook dentro del panel de Stripe, puedes [gestionarlo con Cashier](#handling-stripe-webhooks). El objeto contenido en la carga del webhook será un [objeto de checkout](https://stripe.com/docs/api/checkout/sessions/object) que puedes inspeccionar para procesar el pedido de tu cliente.

<a name="handling-failed-payments"></a>
## Gestión de pagos fallidos

En ocasiones, los pagos de suscripciones o de cargos únicos pueden fallar. Cuando esto sucede, Cashier lanzará una excepción `Laravel\Cashier\Exceptions\IncompletePayment` que te informará de que esto ha sucedido. Después de capturar esta excepción, tienes dos opciones sobre cómo proceder.

Primero, podrías redirigir a tu cliente a la página dedicada de confirmación de pago incluida con Cashier. Esta página ya tiene una ruta con nombre asociada registrada mediante el proveedor de servicios de Cashier. Por lo tanto, puedes capturar la excepción `IncompletePayment` y redirigir al usuario a la página de confirmación de pago:

```php
use Laravel\Cashier\Exceptions\IncompletePayment;

try {
    $subscription = $user->newSubscription('default', 'price_monthly')
        ->create($paymentMethod);
} catch (IncompletePayment $exception) {
    return redirect()->route(
        'cashier.payment',
        [$exception->payment->id, 'redirect' => route('home')]
    );
}
```

En la página de confirmación de pago, se pedirá al cliente que introduzca de nuevo la información de su tarjeta de crédito y realice cualquier acción adicional requerida por Stripe, como la confirmación "3D Secure". Después de confirmar su pago, el usuario será redirigido a la URL proporcionada por el parámetro `redirect` especificado anteriormente. Al producirse la redirección, se agregarán a la URL las variables de cadena de consulta `message` (cadena) y `success` (entero). La página de pago actualmente admite los siguientes tipos de métodos de pago:

<div class="content-list" markdown="1">

- Tarjetas de crédito
- Alipay
- Bancontact
- BECS Direct Debit
- EPS
- Giropay
- iDEAL
- SEPA Direct Debit

</div>

Alternativamente, podrías permitir que Stripe gestione la confirmación de pago por ti. En este caso, en lugar de redirigir a la página de confirmación de pago, puedes [configurar los correos electrónicos automáticos de facturación de Stripe](https://dashboard.stripe.com/account/billing/automatic) en tu panel de Stripe. Sin embargo, si se captura una excepción `IncompletePayment`, aun así debes informar al usuario de que recibirá un correo electrónico con nuevas instrucciones de confirmación de pago.

Las excepciones de pago pueden lanzarse para los siguientes métodos: `charge`, `invoiceFor` e `invoice` en modelos que usan el trait `Billable`. Al interactuar con suscripciones, el método `create` en el `SubscriptionBuilder`, y los métodos `incrementAndInvoice` y `swapAndInvoice` en los modelos `Subscription` y `SubscriptionItem` pueden lanzar excepciones de pago incompleto.

Determinar si una suscripción existente tiene un pago incompleto puede lograrse usando el método `hasIncompletePayment` en el modelo facturable o en una instancia de suscripción:

```php
if ($user->hasIncompletePayment('default')) {
    // ...
}

if ($user->subscription('default')->hasIncompletePayment()) {
    // ...
}
```

Puedes deducir el estado específico de un pago incompleto inspeccionando la propiedad `payment` en la instancia de la excepción:

```php
use Laravel\Cashier\Exceptions\IncompletePayment;

try {
    $user->charge(1000, 'pm_card_threeDSecure2Required');
} catch (IncompletePayment $exception) {
    // Get the payment intent status...
    $exception->payment->status;

    // Comprobar condiciones específicas
    if ($exception->payment->requiresPaymentMethod()) {
        // ...
    } elseif ($exception->payment->requiresConfirmation()) {
        // ...
    }
}
```

<a name="confirming-payments"></a>
### Confirmación de pagos

Algunos métodos de pago requieren datos adicionales para confirmar pagos. Por ejemplo, los métodos de pago SEPA requieren datos adicionales de "mandato" durante el proceso de pago. Puedes proporcionar estos datos a Cashier usando el método `withPaymentConfirmationOptions`:

```php
$subscription->withPaymentConfirmationOptions([
    'mandate_data' => '...',
])->swap('price_xxx');
```

Puedes consultar la [documentación de la API de Stripe](https://stripe.com/docs/api/payment_intents/confirm) para revisar todas las opciones aceptadas al confirmar pagos.

<a name="strong-customer-authentication"></a>
## Autenticación reforzada del cliente

Si tu negocio o uno de tus clientes tiene su sede en Europa, deberás cumplir con las regulaciones de Autenticación Reforzada del Cliente (SCA) de la UE. Estas regulaciones fueron impuestas en septiembre de 2019 por la Unión Europea para prevenir el fraude en los pagos. Afortunadamente, Stripe y Cashier están preparados para crear aplicaciones compatibles con SCA.

> [!NOTE]
> Antes de empezar, revisa [la guía de Stripe sobre PSD2 y SCA](https://stripe.com/guides/strong-customer-authentication) así como su [documentación sobre las nuevas API de SCA](https://stripe.com/docs/strong-customer-authentication).

<a name="payments-requiring-additional-confirmation"></a>
### Pagos que requieren confirmación adicional

Las regulaciones SCA a menudo requieren una verificación adicional para confirmar y procesar un pago. Cuando esto sucede, Cashier lanzará una excepción `Laravel\Cashier\Exceptions\IncompletePayment` que te informará de que se necesita una verificación adicional. Puedes encontrar más información sobre cómo gestionar estas excepciones en la documentación sobre [gestión de pagos fallidos](#handling-failed-payments).

Las pantallas de confirmación de pago presentadas por Stripe o Cashier pueden adaptarse al flujo de pago de un banco o emisor de tarjetas específico y pueden incluir una confirmación adicional de la tarjeta, un pequeño cargo temporal, una autenticación en un dispositivo separado u otras formas de verificación.

<a name="incomplete-and-past-due-state"></a>
#### Estado incompleto y vencido

Cuando un pago necesita una confirmación adicional, la suscripción permanecerá en estado `incomplete` o `past_due` según lo indicado por su columna de la base de datos `stripe_status`. Cashier activará automáticamente la suscripción del cliente tan pronto como se complete la confirmación del pago y tu aplicación sea notificada por Stripe mediante webhook de su finalización.

Para obtener más información sobre los estados `incomplete` y `past_due`, consulta [nuestra documentación adicional sobre estos estados](#incomplete-and-past-due-status).

<a name="off-session-payment-notifications"></a>
### Notificaciones de pago fuera de sesión

Como las regulaciones SCA requieren que los clientes verifiquen ocasionalmente sus datos de pago incluso mientras su suscripción está activa, Cashier puede enviar una notificación al cliente cuando se requiere una confirmación de pago fuera de sesión. Por ejemplo, esto puede ocurrir cuando una suscripción se está renovando. La notificación de pago de Cashier puede activarse estableciendo la variable de entorno `CASHIER_PAYMENT_NOTIFICATION` en una clase de notificación. De forma predeterminada, esta notificación está desactivada. Por supuesto, Cashier incluye una clase de notificación que puedes usar para este fin, pero eres libre de proporcionar tu propia clase de notificación si lo deseas:

```ini
CASHIER_PAYMENT_NOTIFICATION=Laravel\Cashier\Notifications\ConfirmPayment
```

Para asegurarte de que las notificaciones de confirmación de pago fuera de sesión se entreguen, verifica que [los webhooks de Stripe estén configurados](#handling-stripe-webhooks) para tu aplicación y que el webhook `invoice.payment_action_required` esté activado en tu panel de Stripe. Además, tu modelo `Billable` también debería usar el trait `Illuminate\Notifications\Notifiable` de Laravel.

> [!WARNING]
> Las notificaciones se enviarán incluso cuando los clientes estén realizando manualmente un pago que requiere confirmación adicional. Lamentablemente, Stripe no tiene forma de saber que el pago se hizo manualmente o "fuera de sesión". Pero, un cliente simplemente verá un mensaje de "Pago correcto" si visita la página de pago después de haber confirmado ya su pago. No se permitirá que un cliente confirme accidentalmente el mismo pago dos veces y sufra un segundo cargo accidental.

<a name="stripe-sdk"></a>
## SDK de Stripe

Muchos de los objetos de Cashier encapsulan objetos del SDK de Stripe. Si deseas interactuar directamente con los objetos de Stripe, puedes recuperarlos cómodamente usando el método `asStripe`:

```php
$stripeSubscription = $subscription->asStripeSubscription();

$stripeSubscription->application_fee_percent = 5;

$stripeSubscription->save();
```

También puedes usar el método `updateStripeSubscription` para actualizar directamente una suscripción de Stripe:

```php
$subscription->updateStripeSubscription(['application_fee_percent' => 5]);
```

Puedes invocar el método `stripe` en la clase `Cashier` si deseas usar directamente el cliente `Stripe\StripeClient`. Por ejemplo, podrías usar este método para acceder a la instancia de `StripeClient` y recuperar una lista de precios de tu cuenta de Stripe:

```php
use Laravel\Cashier\Cashier;

$prices = Cashier::stripe()->prices->all();
```

<a name="testing"></a>
## Pruebas

Al probar una aplicación que usa Cashier, puedes simular las solicitudes HTTP reales a la API de Stripe; sin embargo, esto requiere que reimplementes parcialmente el comportamiento propio de Cashier. Por lo tanto, recomendamos permitir que tus pruebas accedan a la API real de Stripe. Aunque esto es más lento, proporciona más confianza de que tu aplicación funciona como se espera y cualquier prueba lenta puede colocarse dentro de su propio grupo de pruebas de Pest/PHPUnit.

Al realizar pruebas, recuerda que el propio Cashier ya tiene una excelente suite de pruebas, por lo que solo debes centrarte en probar el flujo de suscripción y pago de tu propia aplicación y no cada comportamiento subyacente de Cashier.

Para empezar, agrega la versión de **prueba** de tu secreto de Stripe a tu archivo `phpunit.xml`:

```xml
<env name="STRIPE_SECRET" value="sk_test_<your-key>"/>
```

Ahora, cada vez que interactúes con Cashier durante las pruebas, enviará solicitudes reales a la API a tu entorno de pruebas de Stripe. Por comodidad, debes completar previamente tu cuenta de pruebas de Stripe con suscripciones/precios que puedas usar durante las pruebas.

> [!NOTE]
> Para probar una variedad de escenarios de facturación, como denegaciones y fallos de tarjetas de crédito, puedes usar la amplia gama de [números y tokens de tarjeta de prueba](https://stripe.com/docs/testing) proporcionados por Stripe.
