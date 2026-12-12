# Ciclo de vida de la solicitud

- [Introducción](#introduction)
- [Resumen del ciclo de vida](#lifecycle-overview)
    - [Primeros pasos](#first-steps)
    - [Kernels HTTP / de consola](#http-console-kernels)
    - [Proveedores de servicios](#service-providers)
    - [Enrutamiento](#routing)
    - [Finalización](#finishing-up)
- [Enfoque en los proveedores de servicios](#focus-on-service-providers)

<a name="introduction"></a>
## Introducción

Cuando utilizas cualquier herramienta en el "mundo real", te sientes más seguro si comprendes cómo funciona esa herramienta. El desarrollo de aplicaciones no es diferente. Cuando comprendes cómo funcionan tus herramientas de desarrollo, te sientes más cómodo y seguro al utilizarlas.

El objetivo de este documento es ofrecerte un buen resumen general de alto nivel sobre cómo funciona el framework Laravel. Al conocer mejor el framework en general, todo parece menos "mágico" y tendrás más confianza al crear tus aplicaciones. Si no comprendes todos los términos de inmediato, ¡no te desanimes! Solo trata de captar una idea básica de lo que está ocurriendo, y tu conocimiento crecerá a medida que explores otras secciones de la documentación.

<a name="lifecycle-overview"></a>
## Resumen del ciclo de vida

<a name="first-steps"></a>
### Primeros pasos

El punto de entrada de todas las solicitudes a una aplicación Laravel es el archivo `public/index.php`. Todas las solicitudes son dirigidas a este archivo por la configuración de tu servidor web (Apache / Nginx). El archivo `index.php` no contiene mucho código. Más bien, es un punto de partida para cargar el resto del framework.

El archivo `index.php` carga la definición del autoloader generada por Composer y luego recupera una instancia de la aplicación Laravel desde `bootstrap/app.php`. La primera acción que realiza Laravel es crear una instancia de la aplicación / [contenedor de servicios](/docs/{{version}}/container).

<a name="http-console-kernels"></a>
### Kernels HTTP / de consola

A continuación, la solicitud entrante se envía al kernel HTTP o al kernel de consola, utilizando los métodos `handleRequest` o `handleCommand` de la instancia de la aplicación, según el tipo de solicitud que ingresa a la aplicación. Estos dos kernels sirven como el punto central a través del cual fluyen todas las solicitudes. Por ahora, centrémonos solo en el kernel HTTP, que es una instancia de `Illuminate\Foundation\Http\Kernel`.

El kernel HTTP define un arreglo de `bootstrappers` que se ejecutarán antes de que se procese la solicitud. Estos bootstrappers configuran el manejo de errores, configuran el registro, [detectan el entorno de la aplicación](/docs/{{version}}/configuration#environment-configuration) y realizan otras tareas que deben llevarse a cabo antes de que la solicitud se maneje realmente. Normalmente, estas clases gestionan la configuración interna de Laravel, de la cual no necesitas preocuparte.

El kernel HTTP también es responsable de pasar la solicitud a través de la pila de middleware de la aplicación. Estos middleware se encargan de leer y escribir la [sesión HTTP](/docs/{{version}}/session), determinar si la aplicación está en modo de mantenimiento, [verificar el token CSRF](/docs/{{version}}/csrf) y más. Hablaremos más sobre esto pronto.

La firma del método `handle` del kernel HTTP es bastante simple: recibe un `Request` y devuelve un `Response`. Piensa en el kernel como una gran caja negra que representa toda tu aplicación. Aliméntalo con solicitudes HTTP y devolverá respuestas HTTP.

<a name="service-providers"></a>
### Proveedores de servicios

Una de las acciones de inicialización del kernel más importantes es cargar los [proveedores de servicios](/docs/{{version}}/providers) de tu aplicación. Los proveedores de servicios son responsables de inicializar todos los diversos componentes del framework, como los componentes de base de datos, cola, validación y enrutamiento.

Laravel iterará a través de esta lista de proveedores e instanciará cada uno de ellos. Después de instanciar los proveedores, se llamará al método `register` en todos los proveedores. Luego, una vez que todos los proveedores se hayan registrado, se llamará al método `boot` en cada proveedor. Esto se debe a que los proveedores de servicios pueden depender de que cada enlace del contenedor esté registrado y disponible cuando se ejecute su método `boot`.

Esencialmente, cada característica principal que ofrece Laravel es inicializada y configurada por un proveedor de servicios. Dado que inicializan y configuran tantas características que ofrece el framework, los proveedores de servicios son el aspecto más importante de todo el proceso de inicialización de Laravel.

Aunque el framework utiliza internamente decenas de proveedores de servicios, también tienes la opción de crear los tuyos. Puedes encontrar una lista de los proveedores de servicios definidos por el usuario o de terceros que utiliza tu aplicación en el archivo `bootstrap/providers.php`.

<a name="routing"></a>
### Enrutamiento

Una vez que la aplicación se ha inicializado y se han registrado todos los proveedores de servicios, el `Request` se entregará al enrutador para su despacho. El enrutador despachará la solicitud a una ruta o controlador, además de ejecutar cualquier middleware específico de la ruta.

El middleware proporciona un mecanismo conveniente para filtrar o examinar las solicitudes HTTP que ingresan a tu aplicación. Por ejemplo, Laravel incluye un middleware que verifica si el usuario de tu aplicación está autenticado. Si el usuario no está autenticado, el middleware redirigirá al usuario a la pantalla de inicio de sesión. Sin embargo, si el usuario está autenticado, el middleware permitirá que la solicitud continúe avanzando dentro de la aplicación. Algunos middleware se asignan a todas las rutas dentro de la aplicación, como `PreventRequestsDuringMaintenance`, mientras que otros solo se asignan a rutas o grupos de rutas específicos. Puedes aprender más sobre el middleware leyendo la [documentación completa de middleware](/docs/{{version}}/middleware).

Si la solicitud pasa a través de todo el middleware asignado a la ruta coincidente, se ejecutará el método de la ruta o del controlador y la respuesta devuelta por el método de la ruta o del controlador se enviará de vuelta a través de la cadena de middleware de la ruta.

<a name="finishing-up"></a>
### Finalización

Una vez que el método de la ruta o del controlador devuelve una respuesta, la respuesta viajará de vuelta hacia afuera a través del middleware de la ruta, dando a la aplicación la oportunidad de modificar o examinar la respuesta saliente.

Finalmente, una vez que la respuesta vuelve a través del middleware, el método `handle` del kernel HTTP devuelve el objeto de respuesta a `handleRequest` de la instancia de la aplicación, y este método llama al método `send` en la respuesta devuelta. El método `send` envía el contenido de la respuesta al navegador web del usuario. ¡Ahora hemos completado nuestro recorrido por todo el ciclo de vida de la solicitud de Laravel!

<a name="focus-on-service-providers"></a>
## Enfoque en los proveedores de servicios

Los proveedores de servicios son realmente la clave para inicializar una aplicación Laravel. Se crea la instancia de la aplicación, se registran los proveedores de servicios y la solicitud se entrega a la aplicación inicializada. ¡Es realmente así de simple!

Tener un conocimiento sólido de cómo se construye e inicializa una aplicación Laravel a través de los proveedores de servicios es muy valioso. Los proveedores de servicios definidos por el usuario de tu aplicación se almacenan en el directorio `app/Providers`.

De forma predeterminada, `AppServiceProvider` está bastante vacío. Este proveedor es un excelente lugar para agregar la inicialización propia de tu aplicación y los enlaces del contenedor de servicios. Para aplicaciones grandes, es posible que desees crear varios proveedores de servicios, cada uno con una inicialización más granular para servicios específicos utilizados por tu aplicación.
