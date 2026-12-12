# MongoDB

- [Introducción](#introduction)
- [Instalación](#installation)
    - [Controlador de MongoDB](#mongodb-driver)
    - [Iniciar un servidor de MongoDB](#starting-a-mongodb-server)
    - [Instalar el paquete Laravel MongoDB](#install-the-laravel-mongodb-package)
- [Configuración](#configuration)
- [Características](#features)

<a name="introduction"></a>
## Introducción

[MongoDB](https://www.mongodb.com/resources/products/fundamentals/why-use-mongodb) es una de las bases de datos NoSQL orientadas a documentos más populares, apreciada por su capacidad para gestionar un gran volumen de escrituras (útil para analítica o IoT) y por su alta disponibilidad (es fácil configurar conjuntos de réplicas con conmutación por error automática). También permite particionar la base de datos para escalar horizontalmente y cuenta con un potente lenguaje de consultas para realizar agregaciones, búsquedas de texto o consultas geoespaciales.

En lugar de almacenar los datos en tablas de filas o columnas como las bases de datos SQL, cada registro en una base de datos MongoDB es un documento descrito en BSON, una representación binaria de los datos. Las aplicaciones pueden luego recuperar esta información en formato JSON. Admite una amplia variedad de tipos de datos, incluidos documentos, arreglos, documentos incrustados y datos binarios.

Antes de usar MongoDB con Laravel, recomendamos instalar y usar el paquete `mongodb/laravel-mongodb` mediante Composer. El paquete `laravel-mongodb` es mantenido oficialmente por MongoDB y, aunque MongoDB cuenta con soporte nativo en PHP mediante el controlador de MongoDB, el paquete [Laravel MongoDB](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/) ofrece una integración más completa con Eloquent y otras características de Laravel:

```shell
composer require mongodb/laravel-mongodb
```

<a name="installation"></a>
## Instalación

<a name="mongodb-driver"></a>
### Controlador de MongoDB

Para conectarse a una base de datos MongoDB, se requiere la extensión `mongodb` de PHP. Si estás desarrollando localmente con [Laravel Herd](https://herd.laravel.com) o instalaste PHP mediante `php.new`, ya tienes esta extensión instalada en tu sistema. Sin embargo, si necesitas instalar la extensión manualmente, puedes hacerlo mediante PECL:

```shell
pecl install mongodb
```

Como alternativa, puedes instalar la extensión utilizando [PIE](https://github.com/php/pie), el instalador oficial de extensiones de PHP:

```shell
pie install mongodb/mongodb-extension
```

Para obtener más información sobre la instalación de la extensión de MongoDB para PHP, consulta las [instrucciones de instalación de la extensión de MongoDB para PHP](https://www.php.net/manual/en/mongodb.installation.php).

<a name="starting-a-mongodb-server"></a>
### Iniciar un servidor de MongoDB

MongoDB Community Server puede utilizarse para ejecutar MongoDB localmente y está disponible para su instalación en Windows, macOS, Linux o como contenedor de Docker. Para saber cómo instalar MongoDB, consulta la [guía oficial de instalación de MongoDB Community](https://docs.mongodb.com/manual/administration/install-community/).

La cadena de conexión del servidor de MongoDB puede configurarse en tu archivo `.env`:

```ini
MONGODB_URI="mongodb://localhost:27017"
MONGODB_DATABASE="laravel_app"
```

Para alojar MongoDB en la nube, considera utilizar [MongoDB Atlas](https://www.mongodb.com/cloud/atlas).
Para acceder localmente desde tu aplicación a un clúster de MongoDB Atlas, deberás [agregar tu propia dirección IP a la lista de acceso IP del proyecto](https://www.mongodb.com/docs/atlas/security/add-ip-address-to-list/) en la configuración de red del clúster.

La cadena de conexión de MongoDB Atlas también puede configurarse en tu archivo `.env`:

```ini
MONGODB_URI="mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<dbname>?retryWrites=true&w=majority"
MONGODB_DATABASE="laravel_app"
```

<a name="install-the-laravel-mongodb-package"></a>
### Instalar el paquete Laravel MongoDB

Por último, utiliza Composer para instalar el paquete Laravel MongoDB:

```shell
composer require mongodb/laravel-mongodb
```

> [!NOTE]
> Esta instalación del paquete fallará si la extensión `mongodb` de PHP no está instalada. La configuración de PHP puede diferir entre la CLI y el servidor web, así que asegúrate de que la extensión esté habilitada en ambas configuraciones.

<a name="configuration"></a>
## Configuración

Puedes configurar tu conexión a MongoDB mediante el archivo de configuración `config/database.php` de tu aplicación. Dentro de este archivo, agrega una conexión `mongodb` que utilice el controlador `mongodb`:

```php
'connections' => [
    'mongodb' => [
        'driver' => 'mongodb',
        'dsn' => env('MONGODB_URI', 'mongodb://localhost:27017'),
        'database' => env('MONGODB_DATABASE', 'laravel_app'),
    ],
],
```

<a name="features"></a>
## Características

Una vez que tu configuración esté completa, puedes usar el paquete `mongodb` y la conexión a la base de datos en tu aplicación para aprovechar diversas características potentes:

- [Uso de Eloquent](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/eloquent-models/), los modelos pueden almacenarse en colecciones de MongoDB. Además de las características estándar de Eloquent, el paquete Laravel MongoDB ofrece características adicionales como las relaciones incrustadas. El paquete también ofrece acceso directo al controlador de MongoDB, que puede utilizarse para ejecutar operaciones como consultas sin procesar y canalizaciones de agregación.
- [Escribir consultas complejas](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/query-builder/) utilizando el constructor de consultas.
- [Búsqueda por similitud / búsqueda vectorial](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/fundamentals/vector-search/) utilizando incrustaciones vectoriales y el método Eloquent `vectorSearch`.
- El [controlador de caché](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/cache/) `mongodb` está optimizado para utilizar características de MongoDB como los índices TTL para borrar automáticamente las entradas de caché expiradas.
- [Despachar y procesar trabajos en cola](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/queues/) con el controlador de cola `mongodb`.
- [Almacenar archivos en GridFS](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/filesystems/), mediante el [Adaptador GridFS para Flysystem](https://flysystem.thephpleague.com/docs/adapter/gridfs/).
- [Búsqueda de texto completo](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/scout/) utilizando el motor Scout `mongodb`.
- La mayoría de los paquetes de terceros que utilizan una conexión a la base de datos o Eloquent pueden utilizarse con MongoDB.

Para seguir aprendiendo a utilizar MongoDB y Laravel, consulta la [guía de inicio rápido](https://www.mongodb.com/docs/drivers/php/laravel-mongodb/current/quick-start/) de MongoDB.
