# Laravel Converse

- [Introducción](#introduction)
- [Instalación](#installation)
- [Configuración](#configuration)
    - [Webhooks](#webhooks)
    - [Colas](#queues)
    - [Límites de velocidad](#rate-limits)
    - [Base de datos, caché y almacenamiento](#database-and-cache)
- [Plataformas](#platforms)
    - [Slack](#slack)
    - [Telegram](#telegram)
    - [GitHub](#github)
    - [Microsoft Teams](#microsoft-teams)
- [Definición de bots](#defining-bots)
    - [Chat desde la terminal](#chatting-from-the-terminal)
    - [Agrupamiento de mensajes con debounce](#debouncing-messages)
    - [Middleware](#middleware)
- [Agentes de IA](#ai-agents)
    - [Bots de agente](#agent-bots)
    - [Herramientas del agente](#agent-tools)
    - [Aprobaciones de herramientas](#tool-approvals)
    - [Turnos programados](#scheduled-turns)
    - [Indicaciones a los agentes](#prompting-agents)
- [Controladores](#handlers)
    - [Creación de controladores](#creating-handlers)
    - [Eventos del bot](#bot-events)
    - [Vinculación de cuentas de plataformas](#linking-platform-accounts)
    - [Suscripciones](#subscriptions)
    - [Mensajes agrupados](#batched-messages)
    - [Combinación de agentes y controladores](#combining-agents-and-handlers)
- [Hilos](#threads)
    - [Envío de mensajes](#sending-messages)
    - [Edición, eliminación y reacciones](#editing-deleting-and-reacting)
    - [Indicadores de escritura](#typing-indicators)
    - [Metadatos del hilo](#thread-metadata)
    - [Historial de mensajes](#message-history)
    - [Canales y mensajes directos](#channels-and-direct-messages)
    - [Capacidades](#capabilities)
- [Tarjetas](#cards)
    - [Gestión de clics en botones](#handling-button-clicks)
    - [Menús](#menus)
    - [Botones de enlace](#link-buttons)
    - [Cargas útiles sin procesar de la plataforma](#raw-platform-payloads)
- [Archivos adjuntos](#attachments)
- [Chat web](#web-chat)
    - [Renderización del chat](#rendering-the-chat)
    - [Ejecución de turnos web](#running-web-turns)
    - [Paginación de mensajes](#paginating-messages)
    - [Inicio de nuevos hilos](#starting-new-threads)
    - [Envío de mensajes desde el navegador](#sending-messages-from-the-browser)
    - [Envío de archivos desde el navegador](#sending-files-from-the-browser)
    - [Aprobación de herramientas en el navegador](#approving-tools-in-the-browser)
    - [Reacción al chat](#reacting-to-the-chat)
    - [Gestión de errores](#handling-errors)
    - [Identificación de usuarios web](#identifying-web-users)
    - [Permitir invitados](#allowing-guests)
    - [Creación de su propio chat](#building-your-own-chat)
- [Drivers personalizados](#custom-drivers)
- [Poda de hilos](#pruning-threads)
- [Pruebas](#testing)
    - [Pruebas de chats web](#testing-web-chats)

<a name="introduction"></a>
## Introducción

[Laravel Converse](https://github.com/laravel/converse) le ofrece una API unificada para crear bots de chat que se comunican a través de Slack, Telegram, GitHub, Microsoft Teams y las páginas web de su propia aplicación. Usted escribe su bot una vez y Converse gestiona los webhooks, los hilos y los formatos de mensaje de cada plataforma.

Por ejemplo, podría crear un bot de soporte que responda preguntas en los canales de Slack de su equipo, responda a nuevos problemas de GitHub y converse con los clientes en la página de ayuda de su aplicación. Converse también se integra con el [Laravel AI SDK](/docs/{{version}}/ai-sdk), de modo que un agente de IA puede responder a los mensajes de su bot mientras Converse gestiona la memoria de la conversación, los indicadores de escritura, las [herramientas](#agent-tools) y las [aprobaciones de herramientas](#tool-approvals).

Si está iniciando un nuevo proyecto de agente desde cero, consulte [Agent Kit](/docs/{{version}}/agent-kit), que incluye Converse y el AI SDK ya configurados.

<a name="installation"></a>
## Instalación

Converse requiere PHP 8.4 o superior. Instálelo en su aplicación con Composer:

```shell
composer require laravel/converse
```

A continuación, ejecute el comando de Artisan `converse:install`:

```shell
php artisan converse:install
```

Este comando publica `config/converse.php`, `routes/bot.php` y las migraciones de Converse y del AI SDK. También genera un agente `Assistant` en `app/Ai/Agents`, lo registra como el bot `assistant` y ofrece ejecutar las migraciones de su base de datos.

Durante la instalación, el comando pregunta si planea crear un chat web. Si responde que sí, registra el bot `assistant` en la conexión `web` y, en una aplicación Inertia que usa Vue o React, genera la página de chat descrita en la [guía de chat web](#web-chat). Si responde que no, `assistant` queda sin conexiones de plataforma hasta que las añada en `routes/bot.php`. Puede omitir esta pregunta pasando `--without-web`.

El agente `Assistant` usa el proveedor predeterminado del AI SDK, así que añada las credenciales de su proveedor, como `OPENAI_API_KEY`, a `.env`. Para configurar otro proveedor, consulte la [guía de configuración del AI SDK](/docs/{{version}}/ai-sdk#configuration).

Una vez instalado Converse, pruebe el bot `assistant` directamente en su terminal con `php artisan converse:chat assistant`. Para obtener más información sobre las opciones del chat de terminal, consulte [chat desde la terminal](#chatting-from-the-terminal).

> [!WARNING]
> Converse procesa los mensajes de las plataformas de chat y los chats web en su cola, por lo que sus bots solo responden mientras se está ejecutando un [trabajador de cola](/docs/{{version}}/queues#running-the-queue-worker).

<a name="configuration"></a>
## Configuración

Converse guarda su configuración en `config/converse.php`. Su arreglo `connections` asocia cada driver con las credenciales de una sola cuenta de plataforma y comienza con una conexión para cada plataforma compatible:

```php
'connections' => [
    'slack' => [
        'driver' => 'slack',
        'bot_token' => env('SLACK_BOT_TOKEN'),
        'webhook_secret' => env('SLACK_WEBHOOK_SECRET'),
    ],

    'telegram' => [
        'driver' => 'telegram',
        'bot_token' => env('TELEGRAM_BOT_TOKEN'),
        'bot_username' => env('TELEGRAM_BOT_USERNAME'),
        'webhook_secret' => env('TELEGRAM_WEBHOOK_SECRET'),
    ],

    'github' => [
        'driver' => 'github',
        'app_id' => env('GITHUB_APP_ID'),
        'private_key' => env('GITHUB_PRIVATE_KEY'),
        'webhook_secret' => env('GITHUB_WEBHOOK_SECRET'),
    ],

    'teams' => [
        'driver' => 'teams',
        'client_id' => env('TEAMS_CLIENT_ID'),
        'client_secret' => env('TEAMS_CLIENT_SECRET'),
        'tenant_id' => env('TEAMS_TENANT_ID'),
    ],

    'web' => [
        'driver' => 'web',
        // ...
    ],
],
```

Dado que cada conexión representa una cuenta, puede definir varias conexiones con el mismo driver, como dos conexiones de Slack para espacios de trabajo de Slack independientes. Para conocer las opciones de la conexión `web`, consulte [ejecución de turnos web](#running-web-turns).

<a name="webhooks"></a>
### Webhooks

Cada bot recibe webhooks para sus conexiones en esta URL:

```text
{APP_URL}/converse/{bot}/{connection}
```

Por ejemplo, un bot llamado `support` recibe webhooks de Slack en `/converse/support/slack`. Converse verifica y confirma cada webhook entrante de inmediato y después procesa el evento en su cola.

Un bot acepta webhooks solo para las conexiones [registradas en ese bot](#defining-bots) en `routes/bot.php`. Converse devuelve un código de estado `404` para los webhooks enviados a cualquier conexión no registrada, incluida una solicitud de verificación de una plataforma. Registre el bot en su conexión antes de configurar la plataforma.

<a name="queues"></a>
### Colas

Converse usa la conexión de cola y el nombre de cola predeterminados de su aplicación, a menos que los sobrescriba con `CONVERSE_QUEUE_CONNECTION` y `CONVERSE_QUEUE_NAME`:

```ini
CONVERSE_QUEUE_CONNECTION=redis
CONVERSE_QUEUE_NAME=converse
```

De forma predeterminada, los trabajos en cola que responden a los mensajes de sus bots agotan el tiempo tras 60 segundos. Si sus agentes llaman a varias herramientas lentas, aumente el límite con `CONVERSE_TURN_TIMEOUT`, manteniendo el valor [`retry_after`](/docs/{{version}}/queues#job-expiration) de su conexión de cola por encima del tiempo de espera:

```ini
CONVERSE_TURN_TIMEOUT=180
```

Este tiempo de espera también se aplica a los turnos de chat web, como se explica en [ejecución de turnos web](#running-web-turns).

<a name="rate-limits"></a>
### Límites de velocidad

Cuando Slack, Telegram, GitHub o Microsoft Teams limita la velocidad de una solicitud a la API, Converse espera la duración que pide la plataforma antes de reintentar. Para esperas cortas, de hasta 5 segundos de forma predeterminada, Converse pausa el trabajo y reintenta la solicitud en el acto. Puede ajustar ese umbral añadiendo `rate_limit_wait` al arreglo `turns` en `config/converse.php`:

```php
'turns' => [
    // ...
    'rate_limit_wait' => 10,
],
```

Para esperas más largas, Converse libera el trabajo de nuevo en su [cola](#queues) para que se ejecute otra vez cuando expire la espera, y también libera en la cola las acciones, reacciones y comandos limitados por velocidad. Cada trabajo obtiene hasta 3 intentos de forma predeterminada, lo que puede cambiar con `max_attempts` en el arreglo `turns`. Cuando se agotan los intentos, Converse descarta el turno sin enviar un mensaje de fallo. Dado que los drivers de cola `sync`, `deferred` y `background` no pueden retrasar trabajos, un trabajo limitado por velocidad en esos drivers falla de inmediato y Converse vuelve a procesar sus mensajes cuando llega el siguiente mensaje.

Un controlador reintentado se ejecuta desde el principio, por lo que reenvía cualquier mensaje que haya enviado antes de alcanzar el límite de velocidad. Para un bot de agente, Converse guarda en caché la respuesta terminada y la envía en el siguiente intento sin volver a solicitar nada al agente, a menos que haya llegado un mensaje nuevo mientras tanto.

Fuera de un turno, como en sus propios trabajos en cola, una solicitud limitada por velocidad lanza `RateLimitedException`. Llame a su método `retryAfter` para obtener el número de segundos que debe esperar:

```php
use Laravel\Converse\Exceptions\RateLimitedException;

try {
    $thread->send('Your deployment finished.');
} catch (RateLimitedException $exception) {
    $this->release($exception->retryAfter());
}
```

<a name="database-and-cache"></a>
### Base de datos, caché y almacenamiento

Converse almacena los hilos y los mensajes en la conexión de base de datos predeterminada de su aplicación y usa su almacén de caché predeterminado para bloquear cada hilo mientras un bot lo responde. El almacén de caché debe admitir [bloqueos atómicos](/docs/{{version}}/cache#atomic-locks) y, si ejecuta trabajadores de cola en varios servidores, cada trabajador debe compartir el mismo almacén de caché. Establezca `CONVERSE_DB_CONNECTION` y `CONVERSE_CACHE_STORE` para elegir otra conexión de base de datos o almacén de caché:

```ini
CONVERSE_DB_CONNECTION=pgsql
CONVERSE_CACHE_STORE=redis
```

Converse guarda los [archivos que envían los usuarios](#attachments) en el disco del sistema de archivos predeterminado de su aplicación. Dado que un trabajador de cola almacena cada archivo mientras procesa el mensaje y su servidor web puede servirlo después al navegador, ambos procesos deben poder acceder al mismo disco. Cuando sus trabajadores de cola se ejecutan en servidores separados de su servidor web, como en [Laravel Cloud](https://cloud.laravel.com), almacene los archivos adjuntos en almacenamiento de objetos, como un bucket de S3.

<a name="platforms"></a>
## Plataformas

Converse incluye drivers para Slack, Telegram, GitHub y Microsoft Teams. Cada plataforma requiere sus propias credenciales y envía webhooks a una URL HTTPS pública, como su dominio de [Laravel Cloud](https://cloud.laravel.com) o un túnel de [Laravel Herd](https://herd.laravel.com), [Expose](https://expose.dev) o [Ngrok](https://ngrok.com/).

Ejecute el comando de Artisan `converse:setup` para conectar una plataforma y escribir sus credenciales en su archivo `.env` local. Si la URL del webhook apunta a un entorno desplegado, copie también esas variables en su entorno de producción. Puede volver a ejecutar `converse:setup` cuando cambie su URL y pasar `--bot` cuando varios bots compartan una conexión.

<a name="slack"></a>
### Slack

La forma más rápida de conectar un bot de Slack es `converse:setup`. Asegúrese primero de haber [registrado su bot en la conexión `slack`](#webhooks) y después ejecute:

```shell
php artisan converse:setup slack
```

El comando crea la aplicación de Slack con un token de configuración de aplicación que puede generar en **Your App Configuration Tokens** en [api.slack.com/apps](https://api.slack.com/apps). Converse no guarda ese token. Después de instalar la aplicación y pegar su token de bot, el comando escribe `SLACK_BOT_TOKEN` y `SLACK_WEBHOOK_SECRET` en `.env` y apunta la aplicación a su URL de webhook, que Slack verifica de inmediato.

<a name="configuring-slack-manually"></a>
#### Configuración manual de Slack

Si prefiere crear usted mismo la aplicación de Slack, asegúrese de que su aplicación sea accesible en una URL HTTPS pública y de que su bot esté [registrado en la conexión `slack`](#webhooks) primero, porque Slack envía una solicitud de verificación en cuanto crea la aplicación. Mientras desarrolla en local, exponga su aplicación con un túnel como [Cloudflare Tunnel](https://developers.cloudflare.com/tunnel/), [Expose](https://expose.dev) o [Ngrok](https://ngrok.com/).

Abra [api.slack.com/apps](https://api.slack.com/apps), haga clic en **Create New App**, elija **From a manifest** y seleccione su espacio de trabajo. Pegue el manifiesto siguiente, sustituyendo `support` por el nombre de su bot y cada URL por la [URL de webhook](#webhooks) de su bot:

```json
{
    "display_information": {
        "name": "support"
    },
    "features": {
        "app_home": {
            "home_tab_enabled": false,
            "messages_tab_enabled": true,
            "messages_tab_read_only_enabled": false
        },
        "bot_user": {
            "display_name": "support",
            "always_online": true
        },
        "agent_view": {
            "agent_description": "Answers questions from the support team."
        },
        "slash_commands": [
            {
                "command": "/support",
                "url": "https://example.com/converse/support/slack",
                "description": "Talk to the support bot",
                "should_escape": false
            }
        ]
    },
    "oauth_config": {
        "scopes": {
            "bot": [
                "app_mentions:read",
                "assistant:write",
                "channels:history",
                "channels:read",
                "chat:write",
                "chat:write.public",
                "commands",
                "files:read",
                "files:write",
                "groups:history",
                "groups:read",
                "im:history",
                "im:read",
                "im:write",
                "mpim:history",
                "mpim:read",
                "reactions:read",
                "reactions:write",
                "users:read"
            ]
        },
        "pkce_enabled": false
    },
    "settings": {
        "event_subscriptions": {
            "request_url": "https://example.com/converse/support/slack",
            "bot_events": [
                "app_mention",
                "message.channels",
                "message.groups",
                "message.im",
                "message.mpim",
                "reaction_added",
                "reaction_removed"
            ]
        },
        "interactivity": {
            "is_enabled": true,
            "request_url": "https://example.com/converse/support/slack"
        },
        "org_deploy_enabled": false,
        "socket_mode_enabled": false,
        "token_rotation_enabled": false,
        "is_mcp_enabled": false
    }
}
```

Una vez que cree la aplicación de Slack, Slack advertirá de que la URL de solicitud aún no está verificada. Es lo esperado, porque Converse rechaza la solicitud de verificación de Slack hasta que configure el secreto de firma.

Instale la aplicación de Slack en su espacio de trabajo y después copie el «Bot User OAuth Token» de **Install App** y el «Signing Secret» de **Basic Information** en sus variables de entorno:

```ini
SLACK_BOT_TOKEN=xoxb-your-bot-token
SLACK_WEBHOOK_SECRET=your-signing-secret
```

Vuelva a desplegar su aplicación y después haga clic en **Click here to verify** en la advertencia de la página **App Manifest**. Slack reenvía el desafío de verificación y Converse confirma el endpoint.

A continuación, invite al bot a cada canal que deba leer enviando `/invite @support` en cada canal. El bot recibe mensajes directos sin invitación. Reinstale la aplicación de Slack en su espacio de trabajo siempre que cambie sus ámbitos.

Su bot responde al comando de barra inclinada `/support` del manifiesto solo cuando su [controlador](#creating-handlers) implementa `HandlesCommands`, porque los bots de agente no responden por sí solos a los comandos de barra inclinada. Si no necesita comandos de barra inclinada, elimine el bloque `slash_commands` del manifiesto.

<a name="telegram"></a>
### Telegram

La forma más rápida de conectar un bot de Telegram es `converse:setup`. Asegúrese primero de haber [registrado su bot en la conexión `telegram`](#webhooks) y después ejecute:

```shell
php artisan converse:setup telegram
```

El comando le guía para crear el bot con [@BotFather](https://t.me/botfather), escribe `TELEGRAM_BOT_TOKEN`, `TELEGRAM_BOT_USERNAME` y `TELEGRAM_WEBHOOK_SECRET` en `.env` y registra la URL de webhook de su bot en Telegram.

<a name="configuring-telegram-manually"></a>
#### Configuración manual de Telegram

Si prefiere configurar usted mismo el bot, envíe `/newbot` a [@BotFather](https://t.me/botfather). Añada el token del bot, su nombre de usuario sin la `@` y un secreto de webhook aleatorio a `.env`. Telegram permite letras, números, guiones bajos y guiones en el secreto:

```ini
TELEGRAM_BOT_TOKEN=123456789:your-bot-token
TELEGRAM_BOT_USERNAME=support_bot
TELEGRAM_WEBHOOK_SECRET=your-random-secret
```

A continuación, registre la URL de webhook y el secreto del bot en Telegram, sustituyendo su token de bot, URL de webhook y secreto:

```shell
curl -X POST "https://api.telegram.org/bot<your-bot-token>/setWebhook" \
    -d "url=https://example.com/converse/support/telegram" \
    -d "secret_token=<your-webhook-secret>" \
    -d "allowed_updates=[\"message\",\"edited_message\",\"channel_post\",\"edited_channel_post\",\"callback_query\",\"message_reaction\"]"
```

De forma predeterminada, el modo de privacidad de Telegram limita un bot a los mensajes de grupo dirigidos directamente a él, como comandos y respuestas al bot. Para recibir todos los mensajes de un grupo, envíe `/setprivacy` a BotFather, elija «Disable» y después elimine el bot de cada grupo y vuelva a añadirlo. Telegram también entrega eventos de reacción solo a los bots que son administradores del grupo.

En Telegram, cada chat es un canal. En un grupo con temas habilitados, cada tema es su propio hilo. En caso contrario, todo el chat es un único hilo.

<a name="github"></a>
### GitHub

En GitHub, un repositorio es un canal, cada problema o solicitud de incorporación es un hilo y cada comentario es un mensaje. Su bot publica comentarios como una aplicación de GitHub.

La forma más rápida de conectar un bot de GitHub es `converse:setup`. Asegúrese primero de haber [registrado su bot en la conexión `github`](#webhooks) y después ejecute:

```shell
php artisan converse:setup github
```

El comando abre una página de GitHub precargada con los permisos, eventos y URL de webhook que su bot necesita. Una vez que confirme en GitHub, el comando escribe `GITHUB_APP_ID`, `GITHUB_PRIVATE_KEY`, `GITHUB_WEBHOOK_SECRET`, `GITHUB_CLIENT_ID` y `GITHUB_CLIENT_SECRET` en `.env` e imprime un enlace para instalar la aplicación.

<a name="configuring-github-manually"></a>
#### Configuración manual de GitHub

Si prefiere crear usted mismo la aplicación de GitHub, abra **Settings > Developer settings > GitHub Apps** para su usuario u organización, haga clic en **New GitHub App** y configure estos ajustes:

<div class="content-list" markdown="1">

- **URL de webhook**: la [URL de webhook](#webhooks) de su bot, como `https://example.com/converse/support/github`.
- **Secreto de webhook**: una cadena aleatoria que Converse usa para verificar cada webhook.
- **Permisos del repositorio**: «Read and write» para **Issues** y **Pull requests**, y «Read-only» para **Metadata**.
- **Suscripción a eventos**: **Issues**, **Issue comment**, **Pull request** y **Pull request review comment**.
- **¿Dónde puede instalarse esta aplicación de GitHub?**: «Any account» si la aplicación debe atender cuentas distintas de la suya.

</div>

Una vez que cree la aplicación, copie su «App ID» y haga clic en **Generate a private key**. Instale la aplicación en los repositorios que atiende su bot y después añada el App ID, la clave privada y el secreto de webhook a `.env`. Envuelva la clave entre comillas dobles para que pueda ocupar varias líneas, o pase una URL `file://` que apunte al archivo de la clave:

```ini
GITHUB_APP_ID=123456
GITHUB_WEBHOOK_SECRET=your-random-secret
GITHUB_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----
MIIEpAIBAAKCAQEA...
-----END RSA PRIVATE KEY-----"

# Or...
GITHUB_PRIVATE_KEY=file:///path/to/your-app.private-key.pem
```

Para repositorios alojados en GitHub Enterprise Server, añada una opción `base_url` con la URL de la API de su instancia a la conexión `github` en `config/converse.php`:

```php
'github' => [
    'driver' => 'github',
    // ...
    'base_url' => 'https://github.example.com/api/v3',
],
```

<a name="github-platform-differences"></a>
#### Diferencias de la plataforma GitHub

El cuerpo de un problema o solicitud de incorporación es el primer mensaje de su hilo. Los comentarios de la pestaña **Files changed** de una solicitud de incorporación forman hilos separados, así que la respuesta de su bot aparece bajo el comentario de revisión al que responde. Converse trata tanto `@{slug}` como `@{slug}[bot]` como menciones, donde `{slug}` es el slug de su aplicación de GitHub.

GitHub representa los comentarios como GitHub Flavored Markdown. Converse publica cadenas simples como texto literal, así que los caracteres de Markdown se escapan y los identificadores `@` no notifican a nadie. Para dar formato a un comentario o mencionar a un usuario, envíe una instancia de [`Markdown`](#sending-messages). Converse también representa las [tarjetas](#cards) como Markdown y convierte los botones de enlace en enlaces y otros controles en etiquetas en negrita.

Dado que GitHub no admite botones interactivos, las solicitudes de [aprobación de herramientas](#tool-approvals) piden al usuario que responda con una palabra como `approve` o `reject`. La respuesta puede mencionar al bot, como en `@support approve`.

En GitHub, el método `id` del [usuario](#bot-events) de un evento devuelve el inicio de sesión de GitHub del autor, como `taylorotwell`.

Su bot puede añadir y eliminar las ocho reacciones que admite GitHub, que corresponden a estos casos del enum `Emoji`: `ThumbsUp`, `ThumbsDown`, `Laugh`, `Thinking`, `Heart`, `Party`, `Rocket` y `Eyes`. GitHub no entrega eventos de reacción a su bot y, aunque su bot puede editar el cuerpo de un problema o solicitud de incorporación, no puede eliminarlo. Para comprobar qué otras funciones admite GitHub, consulte la tabla de [capacidades](#capabilities).

<a name="microsoft-teams"></a>
### Microsoft Teams

En Microsoft Teams, un chat personal con su bot es un mensaje directo y un chat de grupo es un canal con un único hilo. En un canal de Teams, cada publicación y sus respuestas forman un hilo, así que su bot responde en la cadena de respuestas donde se le mencionó.

La forma más rápida de conectar un bot de Teams es `converse:setup`. Asegúrese primero de haber [registrado su bot en la conexión `teams`](#webhooks) y después ejecute:

```shell
php artisan converse:setup teams
```

Necesitará una cuenta de Microsoft 365 que pueda subir aplicaciones personalizadas de Teams. El comando no puede establecer el endpoint de mensajería del bot por usted, así que muestra su URL de webhook y le guía para crear el bot en el [Teams Developer Portal](https://dev.teams.microsoft.com/bots). Una vez que pegue el ID del bot, el secreto de cliente y el ID de inquilino, el comando los comprueba con Microsoft Entra y escribe `TEAMS_CLIENT_ID`, `TEAMS_CLIENT_SECRET` y `TEAMS_TENANT_ID` en `.env`.

<a name="configuring-microsoft-teams-manually"></a>
#### Configuración manual de Microsoft Teams

Si prefiere configurar usted mismo el bot, abra **Tools > Bot management** en el [Teams Developer Portal](https://dev.teams.microsoft.com/bots) y cree un bot nuevo. En **Configure**, elija **HTTPS endpoint** e introduzca la [URL de webhook](#webhooks) de su bot, como `https://example.com/converse/support/teams`. En **Client secrets**, añada un secreto y copie su valor. Después añada el ID del bot, el secreto y el ID de inquilino de Microsoft Entra a `.env`:

```ini
TEAMS_CLIENT_ID=00000000-0000-0000-0000-000000000000
TEAMS_CLIENT_SECRET=your-client-secret
TEAMS_TENANT_ID=00000000-0000-0000-0000-000000000000
```

Para enviar mensajes al bot, añádalo a una aplicación de Teams en **Apps > App features > Bot** en el Developer Portal y elija **Preview in Teams**.

> [!WARNING]
> Cuando `TEAMS_TENANT_ID` está vacío, el bot es multiinquilino y acepta mensajes de cualquier organización de Microsoft 365 que lo instale. Establezca el ID de inquilino para limitar el bot a su propia organización.

<a name="microsoft-teams-platform-differences"></a>
#### Diferencias de la plataforma Microsoft Teams

De forma predeterminada, Teams envía a su bot solo los mensajes de canal y de chat de grupo que lo mencionan. Converse elimina la mención del propio bot del texto del mensaje y convierte las menciones de otras personas en `@Name`.

En Teams, el método `id` del [usuario](#bot-events) de un evento devuelve el ID de objeto de Microsoft Entra de la persona, o su ID de usuario de Teams cuando Teams no envía uno. Converse publica cadenas simples como texto plano. Para dar formato a un mensaje o mencionar a un usuario, envíe una instancia de [`Markdown`](#sending-messages).

Converse representa las [tarjetas](#cards) como Adaptive Cards, así que los botones, los menús y las [aprobaciones de herramientas](#tool-approvals) funcionan igual que en Slack. Los bots de Teams no pueden añadir reacciones ni enviar mensajes efímeros, y Converse no descarga los archivos que los usuarios envían en Teams. Para comprobar qué otras funciones admite Teams, consulte la tabla de [capacidades](#capabilities).

<a name="github-installation-tokens"></a>
#### Tokens de instalación de GitHub

A veces otro cliente de GitHub, como el servidor MCP de GitHub, debe actuar como su bot. En lugar de firmar usted mismo un token de aplicación de GitHub, puede pedir al driver de GitHub un token de acceso de instalación con el método `installationToken`. Dado que `Converse::connection` puede devolver cualquier driver, compruebe que sea `GithubDriver` antes de llamarlo:

```php
use Laravel\Converse\Drivers\Github\GithubDriver;
use Laravel\Converse\Facades\Converse;

$github = Converse::connection('github');

if ($github instanceof GithubDriver) {
    $token = $github->installationToken('laravel/converse');
}
```

De forma predeterminada, el token solo puede acceder al repositorio que nombre, lo que lo hace seguro para entregarlo a las herramientas de un agente. Si el cliente necesita todos los repositorios que atiende la instalación de su aplicación de GitHub, establezca el argumento `scoped` en `false`. Converse devuelve entonces el mismo token que usa para sus propias solicitudes de GitHub:

```php
$token = $github->installationToken('laravel/converse', scoped: false);
```

Los tokens de instalación de GitHub caducan tras una hora. Converse guarda cada token en caché y lo reemplaza antes de que caduque, así que debe llamar a `installationToken` cada vez que necesite un token en lugar de guardar usted mismo el valor.

<a name="defining-bots"></a>
## Definición de bots

Usted registra los bots en `routes/bot.php` con la fachada `Converse`. Ejecutar `converse:install` ya registra allí el bot `assistant`:

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connections([
        'web',
        // 'slack',
        // 'telegram',
    ]);
```

Cada bot tiene un nombre, una o más [conexiones](#configuration) y un agente de IA o un controlador que responde a los mensajes entrantes:

<div class="content-list" markdown="1">

- Un **bot de agente** responde a los mensajes con un [agente de IA](#ai-agents) y se registra con `Converse::agent`. Elija un bot de agente para conversaciones abiertas, como responder preguntas de soporte.
- Un **bot controlador** responde a los mensajes con una clase de [controlador](#handlers) en PHP que usted escribe y se registra con `Converse::bot`. Elija un bot controlador para comandos y flujos predecibles, como ejecutar un despliegue cuando alguien escribe `/deploy`.

</div>

Un bot de agente también puede combinarse con un controlador para eventos específicos como los comandos de barra inclinada. Para saber cómo funcionan juntos, consulte [combinación de agentes y controladores](#combining-agents-and-handlers).

Genere un agente con `php artisan make:bot SupportAgent --agent`, o un controlador con `php artisan make:bot DeployBot`. Para saber cómo personalizar cada clase, consulte [bots de agente](#agent-bots) y [creación de controladores](#creating-handlers). Regístrelos en `routes/bot.php` usando `connection` para uno o más nombres de conexión, o `connections` para un arreglo:

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\DeployBot;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack', 'telegram');

Converse::bot('deploy', DeployBot::class)
    ->connection('slack');
```

Cada vez que un bot responde a mensajes nuevos en un hilo se denomina «turno». Converse ejecuta como máximo un turno por hilo a la vez.

Para inspeccionar cada bot registrado y sus conexiones, ejecute el comando de Artisan `converse:list`:

```shell
php artisan converse:list
```

<a name="chatting-from-the-terminal"></a>
### Chat desde la terminal

Mientras crea un bot, puede chatear con él en local en su terminal usando `converse:chat`:

```shell
php artisan converse:chat support
```

Para chatear como uno de los usuarios de su aplicación, pase el ID del usuario a `--user`. Converse carga el usuario a través del guard configurado en la conexión `web` del bot, o el guard predeterminado de su aplicación, y lo procesa con su [resolutor de usuarios](#identifying-web-users) si ha definido uno. El método `user` de cada evento del bot devuelve ese usuario, y un bot de agente lo recibe como su [`$participant`](#agent-bots), igual que en la conexión `web`:

```shell
php artisan converse:chat support --user=1
```

El chat de terminal se ejecuta de forma sincrónica en su shell, así que no necesita una plataforma de chat, un despliegue ni un trabajador de cola. Para los bots de agente, también imprime cada llamada a herramienta que hace el agente.

Cada línea que escribe llega como un mensaje directo. Si un controlador implementa `HandlesMentions` sin implementar `HandlesDirectMessages` ni `HandlesMessages`, Converse entrega los mensajes de terminal a `handleMention`, así que el controlador generado por `make:bot` los responde listo para usar.

Las líneas que comienzan con `/` llegan como comandos de barra inclinada, excepto los comandos integrados del chat de terminal, que puede listar escribiendo `/help`. Escriba `exit` o pulse Escape para salir del chat. El comando imprime el ID del hilo para que pueda reanudar la conversación más tarde con `--thread`. Al reanudar una conversación de usuario, pase el mismo ID de `--user` con el que empezó.

Puede omitir el nombre del bot cuando su aplicación define solo un bot. También puede pasar un mensaje como segundo argumento para enviar una sola indicación, imprimir la respuesta y salir:

```shell
php artisan converse:chat support "Where is my order?"
```

<a name="debouncing-messages"></a>
### Agrupamiento de mensajes con debounce

Las personas suelen enviar varios mensajes cortos seguidos en lugar de un solo párrafo. Llame a `debounce` para esperar unos segundos después de que llega un mensaje antes de iniciar un turno, para que Converse agrupe los mensajes siguientes en el mismo turno:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->debounce(3);
```

Para aplicar un retraso de debounce predeterminado a cada bot, establezca `CONVERSE_TURN_DEBOUNCE` en `.env`.

<a name="middleware"></a>
### Middleware

El middleware le permite inspeccionar, transformar o descartar eventos entrantes del bot antes de que su bot los procese. Genere una clase de middleware en `app/Bots/Middleware` con `make:bot-middleware`:

```shell
php artisan make:bot-middleware EnsureUserIsEmployee
```

Llame a `$next($event)` para pasar el evento a su bot, o devuelva `null` para descartarlo:

```php
<?php

namespace App\Bots\Middleware;

use Closure;
use Laravel\Converse\Contracts\BotEvent;

class EnsureUserIsEmployee
{
    /**
     * Handle an incoming bot event.
     */
    public function handle(BotEvent $event, Closure $next): mixed
    {
        if (! in_array($event->user()->id(), config('services.slack.employees', []))) {
            return null;
        }

        return $next($event);
    }
}
```

Adjunte middleware a un bot en `routes/bot.php` con `middleware`, que acepta nombres de clase, closures e instancias de middleware:

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\Middleware\EnsureUserIsEmployee;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->middleware(EnsureUserIsEmployee::class);
```

Por ejemplo, para restringir un bot a los mensajes directos, pase una closure que descarte cualquier otro evento:

```php
use App\Ai\Agents\SupportAgent;
use Closure;
use Laravel\Converse\Contracts\BotEvent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->middleware(function (BotEvent $event, Closure $next) {
        return $event->isDirectMessage() ? $next($event) : null;
    });
```

Cuando Converse [agrupa](#batched-messages) los mensajes que llegan a mitad de un turno en el siguiente turno, su middleware se ejecuta una vez por cada mensaje del lote. Un mensaje que su middleware descarta queda fuera del turno, y el mensaje más reciente que pasa es el que lo impulsa.

El middleware también se ejecuta en los turnos [programados](#scheduled-turns) e [indicados](#prompting-agents), donde el usuario es anónimo, así que el `EnsureUserIsEmployee` anterior los descartaría. Compruebe `$event->isScheduled()` si quiere permitir el paso de esos turnos.

<a name="ai-agents"></a>
## Agentes de IA

Cualquier agente creado con el [Laravel AI SDK](/docs/{{version}}/ai-sdk) puede responder a los mensajes de un bot. Converse instala el AI SDK como dependencia y `converse:install` publica las migraciones que los agentes necesitan para almacenar el historial de la conversación.

<a name="agent-bots"></a>
### Bots de agente

Un agente que responde a los mensajes de un bot debe usar el trait [`RemembersConversations`](/docs/{{version}}/ai-sdk#remembering-conversations) del AI SDK para conservar los mensajes anteriores de cada hilo en su historial de conversación. Ejecutar `make:bot` con `--agent` genera un agente con ese trait ya aplicado, o puede generar uno con el comando `make:agent` del AI SDK y añadir el trait usted mismo:

```shell
php artisan make:bot SupportAgent --agent
```

Una vez registrado con `Converse::agent`, el agente responde a las menciones, los mensajes directos y los mensajes en hilos suscritos, y Converse muestra un indicador de escritura mientras trabaja. A diferencia de un bot controlador, un bot de agente no espera a que termine un turno en curso: si llega un mensaje nuevo a mitad de un turno, Converse detiene el turno actual e inicia uno nuevo con cada mensaje en espera. Detener un turno no deshará el trabajo que una herramienta ya haya ejecutado.

En Slack, Telegram y `converse:chat`, los bots de agente no responden a los comandos de barra inclinada. Para gestionar comandos de barra inclinada, [combine el agente con un controlador](#combining-agents-and-handlers) que implemente `HandlesCommands`. En la conexión `web`, un mensaje que comienza con `/` se trata como comando de barra inclinada solo cuando el controlador del bot implementa `HandlesCommands`. En caso contrario, llega al agente como un mensaje normal.

De forma predeterminada, un bot de agente se suscribe a cada hilo donde alguien lo menciona, así que las respuestas siguientes no necesitan otra mención. Llame a `unsubscribeFromMentions` en `routes/bot.php` para exigir una mención en cada mensaje:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->unsubscribeFromMentions();
```

Si necesita elegir en tiempo de ejecución qué agente procesa un turno, pase una closure a `Converse::agent`. Converse pasa el `Thread` actual a la closure:

```php
use App\Ai\Agents\ConciergeAgent;
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;

Converse::agent('support', fn (Thread $thread) => $thread->isDirectMessage()
    ? new ConciergeAgent
    : new SupportAgent
)->connection('slack');
```

Su closure también puede declarar un parámetro `$message` para recibir el `BotEvent` más reciente, por ejemplo para pasar el remitente a su agente. En los turnos programados e [indicados](#prompting-agents), ese usuario es anónimo:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Contracts\BotEvent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', fn (BotEvent $message) => new SupportAgent($message->user()))
    ->connection('slack');
```

En la [conexión `web`](#web-chat), o al [chatear desde la terminal](#chatting-from-the-terminal) con `--user`, su closure también puede declarar un parámetro `$participant` para recibir al propietario del chat. Normalmente se trata del usuario autenticado de su aplicación, así que puede pasárselo a su agente y a sus herramientas para acotar las consultas a sus propios registros:

```php
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', fn (?User $participant) => new Assistant($participant))
    ->connection('web');
```

> [!WARNING]
> Los turnos web se ejecutan en su cola, donde ningún usuario está autenticado, así que `auth()->user()` devuelve `null` dentro de su agente y sus herramientas. Pase `$participant` a su agente en su lugar. `$participant` es `null` para los [invitados](#allowing-guests) y en otras conexiones, a menos que chatee desde la terminal con `--user`.

<a name="agent-tools"></a>
### Herramientas del agente

Converse proporciona a cada bot de agente herramientas integradas para interactuar con el hilo actual. Con estas herramientas, un agente puede leer el historial del hilo, buscar usuarios y canales, descargar archivos adjuntos, añadir y eliminar reacciones y gestionar suscripciones a hilos. Las herramientas se agrupan por capacidad:

<div class="overflow-auto">

| Grupo | Herramientas | Habilitado de forma predeterminada |
| --- | --- | --- |
| `threadContext` | `ListMessages`, `ListUsers`, `GetUser`, `GetChannel`, `DownloadAttachment` | Sí |
| `reactions` | `AddReaction`, `RemoveReaction` | Sí |
| `subscriptions` | `Subscribe`, `Unsubscribe` | Sí |
| `messaging` | `SendMessage`, `EditMessage`, `DeleteMessage`, `UpdateStatus` | No |
| `cards` | `SendCard`, `EditCard` | No |

</div>

Converse registra solo las herramientas admitidas en el hilo actual. Por ejemplo, las herramientas de reacción se registran solo cuando la plataforma admite [reacciones](#capabilities), y `ListUsers`, `GetChannel`, `Subscribe` y `Unsubscribe` no se registran en mensajes directos. Dado que un chat web tiene un solo usuario y ningún canal, los agentes en la conexión `web` no reciben ninguna de las herramientas predeterminadas.

Para deshabilitar herramientas predeterminadas concretas para un bot de agente, llame a `withoutTools` en `routes/bot.php`:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Ai\Tools\Subscribe;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->withoutTools([Subscribe::class]);
```

Los grupos `messaging` y `cards` están deshabilitados de forma predeterminada. Para habilitarlos, devuélvalos desde el método `tools` de su agente usando `Converse::tools()`:

```php
use Laravel\Converse\Facades\Converse;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Converse::tools()->messaging(),
        ...Converse::tools()->cards(),
    ];
}
```

Las herramientas `cards` permiten a un agente enviar [tarjetas](#cards) interactivas con botones. Al hacer clic en uno de esos botones se inicia un nuevo turno para el agente. Para gestionar los clics en botones con su propio código PHP en su lugar, [combine el agente con un controlador](#combining-agents-and-handlers) que implemente [`HandlesActions`](#handling-button-clicks). Converse sigue gestionando automáticamente los botones de aprobación de herramientas.

En Slack, también puede devolver `SendEphemeralMessage` desde el método `tools` de su agente para enviar una respuesta visible solo para el usuario que inició el turno. A diferencia de las herramientas agrupadas, `SendEphemeralMessage` [requiere aprobación](#tool-approvals) de forma predeterminada. Llame a `withoutApproval` si el agente debe enviar mensajes efímeros sin preguntar:

```php
use Laravel\Converse\Ai\Tools\Slack\SendEphemeralMessage;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        (new SendEphemeralMessage)->withoutApproval(),
    ];
}
```

Sus propias [herramientas del AI SDK](/docs/{{version}}/ai-sdk#tools) se ejecutan junto con las herramientas de Converse. Para registrar una herramienta personalizada de forma condicional según el hilo, añada un método `shouldRegister` a la herramienta. Converse pasa el `Thread` actual, inyecta cualquier otra dependencia con type-hint desde el [contenedor de servicios](/docs/{{version}}/container) y registra la herramienta solo cuando el método devuelve `true`:

```php
use Laravel\Converse\Enums\Capability;
use Laravel\Converse\Thread;

/**
 * Determine if the tool should be registered for the given thread.
 */
public function shouldRegister(Thread $thread): bool
{
    return $thread->supports(Capability::EditMessage);
}
```

Converse llama a `shouldRegister` solo cuando un bot está respondiendo a un hilo. Si solicita al agente directamente, como en `(new SupportAgent)->prompt('...')`, su herramienta personalizada siempre se registra, mientras que los grupos devueltos por `Converse::tools()` quedan vacíos porque requieren un hilo activo.

<a name="using-the-current-thread-in-tools"></a>
#### Uso del hilo actual en las herramientas

Sus herramientas personalizadas también pueden actuar sobre el hilo actual, como enviar una tarjeta. Resuelva `Laravel\Converse\ThreadContext` desde el [contenedor de servicios](/docs/{{version}}/container) y llame a su método `thread`, que devuelve `null` cuando solicita al agente directamente fuera de un bot:

```php
use App\Models\Order;
use Laravel\Ai\Tools\Request;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Text;
use Laravel\Converse\ThreadContext;
use Stringable;

/**
 * Execute the tool.
 */
public function handle(Request $request): Stringable|string
{
    $thread = app(ThreadContext::class)->thread();

    if ($thread === null) {
        return 'This tool may only be used in a chat.';
    }

    $order = Order::findOrFail($request['order_id']);

    $thread->send(
        Card::make("Order #{$order->id}")
            ->withChildren(Text::make("**Total:** {$order->total}"))
            ->withFallback("Order #{$order->id}"),
    );

    return 'The order card was sent.';
}
```

<a name="tool-approvals"></a>
### Aprobaciones de herramientas

Cada vez que un bot de agente llama a una herramienta que [requiere aprobación](/docs/{{version}}/ai-sdk#human-tool-approval), Converse pausa el turno y envía una tarjeta con los botones **Approve** y **Reject**. Una vez que el usuario responde, Converse reanuda el turno. Sus propias herramientas que requieren aprobación funcionan automáticamente sin configuración adicional.

> [!NOTE]
> Las aprobaciones de herramientas requieren un agente que use el trait `RemembersConversations`.

Los grupos de herramientas integrados de Converse no requieren aprobación de forma predeterminada. Para exigir aprobación para herramientas concretas, pase sus nombres de clase a `requireApproval` en el grupo de herramientas:

```php
use Laravel\Converse\Ai\Tools\SendMessage;
use Laravel\Converse\Facades\Converse;

/**
 * Get the tools available to the agent.
 *
 * @return Tool[]
 */
public function tools(): iterable
{
    return [
        ...Converse::tools()->messaging()->requireApproval(SendMessage::class),
    ];
}
```

Llamar a `requireApproval` sin argumentos exige aprobación para cada herramienta de ese grupo que la admita. Las herramientas `threadContext` y `UpdateStatus` nunca requieren aprobación.

Solo el usuario cuyo mensaje inició el turno puede responder a la solicitud de aprobación. En los turnos [programados](#scheduled-turns) e [indicados](#prompting-agents), donde ningún usuario inició el turno, cualquiera en el hilo puede responder.

Los usuarios pueden responder haciendo clic en un botón o respondiendo con una sola palabra como `yes`, `approve`, `no` o `reject`. En plataformas sin botones, como [GitHub](#github-platform-differences), responder con texto es la única opción.

La tarjeta de aprobación muestra todos los argumentos de la herramienta completos. Si los argumentos son demasiado grandes para que la plataforma los muestre, Converse se niega a ejecutar la herramienta y notifica al usuario en el hilo de que la solicitud era demasiado grande para revisarla.

En las plataformas de chat, las aprobaciones pendientes caducan al cabo de una hora de forma predeterminada. Para cambiar esa duración, añada `approval_ttl` en segundos al arreglo `turns` en `config/converse.php`:

```php
'turns' => [
    // ...
    'approval_ttl' => 7200,
],
```

Converse despacha los [eventos](/docs/{{version}}/events) `ApprovalRequested` y `ApprovalResolved` en las plataformas de chat a medida que se solicitan y se deciden las aprobaciones. Registre oyentes en el método `boot` de `AppServiceProvider` para auditar o registrar cada decisión:

```php
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;
use Laravel\Converse\Events\ApprovalResolved;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Event::listen(function (ApprovalResolved $event) {
        Log::info('Tool approval resolved.', ['approved' => $event->isApproved()]);
    });
}
```

En la conexión `web`, el navegador representa y envía las solicitudes de aprobación en su lugar, y Converse despacha `WebApprovalRequested` y `WebApprovalResolved`. Para gestionar las aprobaciones en su frontend, consulte [aprobación de herramientas en el navegador](#approving-tools-in-the-browser).

<a name="scheduled-turns"></a>
### Turnos programados

Un bot de agente puede ejecutarse según una programación mediante el [planificador de tareas](/docs/{{version}}/scheduling) de Laravel. En `routes/bot.php`, llame a `schedule` con una indicación y un nombre de programación opcional, llame a `in` para elegir un destino y encadene cualquier [método de frecuencia del planificador](/docs/{{version}}/scheduling#schedule-frequency-options):

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->connection('slack')
    ->schedule('Summarize yesterday and flag anything unusual.', 'daily-summary')
    ->in('slack', '#general')
    ->weekdays()
    ->dailyAt('09:00');
```

El segundo argumento opcional nombra la programación para que pueda activarla con `converse:schedule:run`. Dado que el nombre predeterminado es el nombre del bot, asigne a cada programación un nombre único cuando un bot defina más de una.

El método `in` acepta un ID o nombre de canal como `#general` y, en Slack, también acepta un nombre de usuario como `@taylor` para enviar un mensaje directo. Puede encadenar `in` varias veces para dirigirse a varios destinos, después de llamar a `connection`.

Si el agente decide que no hay nada que informar, por ejemplo cuando se le pidió publicar despliegues fallidos y ninguno falló, Converse no envía ningún mensaje. Cuando el agente sí publica, los usuarios pueden responder en ese hilo sin mencionar al bot.

Las programaciones usan la zona horaria de su aplicación de forma predeterminada. Establezca `CONVERSE_SCHEDULES_TIMEZONE` en `.env` para cambiar el valor predeterminado de cada programación, o encadene `timezone` a una sola programación:

```php
->weekdays()
->dailyAt('09:00')
->timezone('Europe/Lisbon');
```

Para deshabilitar todos los turnos programados, por ejemplo en su máquina local, establezca `CONVERSE_SCHEDULES_ENABLED=false` en `.env`.

Liste cada programación registrada con `converse:schedule:list`, o despache una de inmediato a su cola con `converse:schedule:run`:

```shell
php artisan converse:schedule:list

php artisan converse:schedule:run support daily-summary
```

> [!NOTE]
> Los turnos programados requieren tanto un [planificador](/docs/{{version}}/scheduling#running-the-scheduler) en ejecución como un trabajador de cola.

<a name="prompting-agents"></a>
### Indicaciones a los agentes

Cuando un evento en su aplicación debe activar un turno de agente, como un despliegue fallido dentro de un oyente de eventos o un trabajo en cola, llame a `prompt` en un hilo obtenido del bot de agente. Igual que los turnos programados, el turno indicado se ejecuta en su cola:

```php
use Laravel\Converse\Facades\Converse;

Converse::bot('support')
    ->thread('slack', '#deployments')
    ->prompt("Deployment {$deployment->id} failed. Find out why and tell the team.");
```

Pase un argumento `key` para que la indicación sea idempotente. Converse ignora cualquier indicación posterior con la misma clave en el mismo hilo, lo que evita que un trabajo reintentado active turnos duplicados:

```php
->prompt('Summarize the incident.', key: "incident-{$incident->id}");
```

A diferencia de un mensaje entrante de un usuario, un turno indicado espera a que termine cualquier turno activo en el hilo en lugar de interrumpirlo. Igual que en los turnos programados, Converse no publica nada si el agente decide que no hay nada que informar.

<a name="handlers"></a>
## Controladores

Los bots controladores responden a los mensajes con su propio código PHP en lugar de con un agente de IA. Por ejemplo, un bot controlador podría activar un despliegue cuando alguien ejecuta `/deploy`, o publicar una tarjeta interactiva cuando un pedido necesita revisión.

<a name="creating-handlers"></a>
### Creación de controladores

Genere un controlador nuevo en `app/Bots` usando el comando de Artisan `make:bot`:

```shell
php artisan make:bot DeployBot
```

Converse resuelve los controladores a través del [contenedor de servicios](/docs/{{version}}/container), así que puede anotar con type-hint cualquier dependencia en el constructor. Implemente el contrato para cada tipo de evento que su controlador debe recibir:

```php
<?php

namespace App\Bots;

use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Contracts\HandlesMentions;

class DeployBot implements HandlesMentions
{
    /**
     * Handle a message that mentions the bot.
     */
    public function handleMention(Message $message): void
    {
        $message->thread()->send('Hello, '.($message->user()->name() ?? 'there').'!');
    }
}
```

Converse proporciona estos contratos de controlador en `Laravel\Converse\Contracts`, en el orden en que Converse los comprueba:

<div class="overflow-auto">

| Contrato | Método | Recibe |
| --- | --- | --- |
| `HandlesDirectMessages` | `handleDirectMessage` | Mensajes enviados directamente al bot. |
| `HandlesSubscribedMessages` | `handleSubscribedMessage` | Mensajes en [hilos suscritos](#subscriptions). |
| `HandlesMentions` | `handleMention` | Mensajes que mencionan al bot. |
| `HandlesMessages` | `handleMessage` | Cualquier otro mensaje. |
| `HandlesMessageUpdates` | `handleMessageUpdate` | Mensajes editados. |
| `HandlesMessageDeletions` | `handleMessageDeletion` | Mensajes eliminados. |
| `HandlesCommands` | `handleCommand` | Comandos de barra inclinada. |
| `HandlesActions` | `handleAction` | Clics en botones y selecciones de menú. |
| `HandlesReactions` | `handleReaction` | Reacciones con emoji. |
| `HandlesFallback` | `handleFallback` | Cualquier evento que ningún otro método gestione. |

</div>

Converse llama solo al primer método coincidente de esta tabla, aunque un mensaje coincida con varios contratos, y siempre ignora los eventos activados por su propio bot.

El controlador generado por `make:bot` implementa solo `HandlesMentions`. En el [chat de terminal](#chatting-from-the-terminal) y el [chat web](#web-chat), donde cada mensaje es un mensaje directo, Converse enruta esos mensajes a `handleMention` para que el controlador generado funcione listo para usar.

<a name="bot-events"></a>
### Eventos del bot

Cada método de controlador recibe un evento de `Laravel\Converse\BotEvents`, como el evento `Message` pasado a `handleMention`. Cada evento proporciona un método `thread` que devuelve el [`Thread`](#threads) del evento:

<div class="overflow-auto">

| Evento | Métodos |
| --- | --- |
| `Message` | `id`, `text`, `user`, `sentAt`, `isMention`, `isDirectMessage`, `isEdited`, `isScheduled`, `attachments`, `batch`, `others`, `addReaction`, `removeReaction` |
| `Command` | `name`, `text`, `user` |
| `Action` | `actionId`, `value`, `messageId`, `user` |
| `Reaction` | `emoji`, `is`, `isAdded`, `messageId`, `user` |
| `MessageUpdated` | `message` |
| `MessageDeleted` | `messageId`, `deletedAt` |

</div>

El método `user` de un evento devuelve una instancia de `Laravel\Converse\User` con los métodos `id`, `name`, `username`, `isBot` e `isAnonymous`. `name` y `username` devuelven `null` cuando la plataforma no los proporciona, y `isAnonymous` devuelve `true` para invitados y turnos programados.

En un evento `Command`, `name` devuelve el nombre del comando sin la barra inclinada inicial:

```php
use App\Jobs\DeployApplication;
use Laravel\Converse\BotEvents\Command;

/**
 * Handle a slash command.
 */
public function handleCommand(Command $command): void
{
    match ($command->name()) {
        'deploy' => DeployApplication::dispatch($command->thread()),
        default => $command->thread()->send("Unknown command [/{$command->name()}]."),
    };
}
```

Dado que cada plataforma nombra los emoji de forma distinta, compare las reacciones con los casos del enum `Emoji` usando `is`:

```php
use Laravel\Converse\BotEvents\Reaction;
use Laravel\Converse\Enums\Emoji;

/**
 * Handle an emoji reaction.
 */
public function handleReaction(Reaction $reaction): void
{
    if ($reaction->is(Emoji::ThumbsUp) && $reaction->isAdded()) {
        // ...
    }
}
```

<a name="linking-platform-accounts"></a>
### Vinculación de cuentas de plataformas

Cada plataforma asigna su propio ID de usuario, como `U0123456789` en Slack, así que la misma persona tiene un ID distinto en cada plataforma. Converse puede vincular cada cuenta de plataforma a uno de los usuarios de su aplicación. Primero, publique y ejecute la migración que almacena las vinculaciones:

```shell
php artisan vendor:publish --tag=converse-account-migrations

php artisan migrate
```

La migración almacena el usuario de la aplicación en una columna `morphs`. Si sus usuarios tienen claves UUID o ULID, cámbiela a `uuidMorphs` o `ulidMorphs` en la migración publicada antes de migrar.

Una vez vinculada una cuenta de plataforma, el método `account` de un [evento del bot](#bot-events) devuelve el usuario de la aplicación propietario de esa cuenta, o `null` si nadie ha vinculado aún la cuenta:

```php
public function handleMessage(Message $message): void
{
    $user = $message->account();

    // ...
}
```

Dado que una closure de bot de agente puede aceptar tanto el [`$participant`](#agent-bots) del chat web como el `$message` entrante, una definición de bot puede resolver el usuario de la aplicación en cada conexión:

```php
use App\Ai\Agents\SupportAgent;
use App\Models\User;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', fn (?User $participant, Message $message) => new SupportAgent(
    $participant ?? $message->account(),
))->connection('web', 'slack', 'telegram');
```

<a name="requiring-linked-accounts"></a>
#### Exigencia de cuentas vinculadas

Para responder solo a las personas que han vinculado su cuenta, añada el [middleware](#middleware) `RequireLinkedAccount` a su bot:

```php
use Laravel\Converse\Accounts\RequireLinkedAccount;

Converse::agent('support', SupportAgent::class)
    ->connection('slack', 'telegram', 'github')
    ->middleware(RequireLinkedAccount::class);
```

El middleware descarta los eventos de personas sin una cuenta vinculada y les envía un enlace en su lugar. Cualquiera que abra el enlace se convierte en propietario de la cuenta de la plataforma, así que el middleware solo lo envía donde solo puede verlo el remitente: en el mensaje directo desde el que escribió el usuario, como mensaje efímero en Slack o por mensaje directo en Telegram. Cuando el bot no puede escribir primero a un usuario de Telegram, le pide que envíe un mensaje directo. Hasta que el usuario vincule, el bot sigue ofreciendo el mismo enlace. Los eventos de otros bots y de canales de Telegram no pueden vincularse, así que el middleware los descarta sin enviar un enlace. El middleware no se aplica al chat web ni a la terminal, donde la [configuración de guard e invitados de la conexión](#web-chat) decide quién puede chatear, y el método `account` devuelve `null` allí.

El enlace abre una página de confirmación en su aplicación, detrás del middleware `web` y `auth`. Igual que [Laravel Fortify](/docs/{{version}}/fortify), Converse no incluye esta página, así que debe indicar a Converse cómo representarla usando el método `linkAccountView`, normalmente en el método `boot` del `AppServiceProvider` de su aplicación. La closure recibe un `PendingLink` que describe la cuenta de la plataforma:

```php
use Laravel\Converse\Accounts\PendingLink;
use Laravel\Converse\Facades\Converse;

Converse::linkAccountView(fn (PendingLink $link) => view('accounts.link', [
    'platform' => $link->platform(),
    'handle' => $link->user()->username() ?? $link->user()->id(),
    'action' => $link->url(),
]));
```

La página debe pedir al usuario con sesión iniciada que confirme y enviar una solicitud `POST` a la `url` del enlace. Alguien puede enviar a un usuario su propio enlace y pedirle que lo abra, y confirmar permitiría que la cuenta de chat de esa persona actuara como el usuario. Así que la página debe nombrar la plataforma y el identificador de la cuenta, e indicar al usuario que continúe solo si pidió el enlace al bot. Los nombres para mostrar pueden ser falsos, así que muestre el identificador en lugar del nombre:

```blade
<form method="POST" action="{{ $action }}">
    @csrf

    <p>Connect the {{ $platform }} account <strong>{{ $handle }}</strong> to your account?</p>

    <p>Only continue if you asked the bot for this link yourself.</p>

    <button type="submit">Connect</button>
</form>
```

Una vez que el usuario confirma, Converse vincula la cuenta, despacha el evento `Laravel\Converse\Events\AccountLinked` y redirige el navegador a `/`, dejando el nombre de la conexión en la sesión como `converse.linked`. El bot entonces informa al usuario de que la cuenta está conectada y responde al mensaje que el usuario envió antes de vincular, para que no necesite enviarlo de nuevo. Puede cambiar la ruta de redirección, el middleware que protege estas rutas y cuántos segundos permanece válido un enlace en la sección `accounts` del archivo de configuración `config/converse.php`.

En GitHub, cada comentario es público, así que el bot publica en su lugar un enlace que inicia sesión del usuario con GitHub. Iniciar sesión demuestra quién es el propietario de la cuenta de GitHub, así que un desconocido que abre el enlace solo puede vincular su propia cuenta. Para admitirlo, añada el ID de cliente y el secreto de cliente de la aplicación de GitHub a su archivo `.env` y añada `https://example.com/converse/accounts/github/callback` como URL de devolución de llamada de la aplicación. El comando `converse:setup` hace ambas cosas por usted cuando crea la aplicación. Para una aplicación que ya existe, genere un secreto de cliente y añada la URL de devolución de llamada en los ajustes de la aplicación en GitHub, y si ha publicado el archivo de configuración `config/converse.php`, añada las opciones `client_id` y `client_secret` a su conexión `github`:

```ini
GITHUB_CLIENT_ID=Iv1.0123456789abcdef
GITHUB_CLIENT_SECRET=your-client-secret
```

Los inicios de sesión de GitHub pueden cambiar, y un usuario nuevo puede tomar más tarde un inicio de sesión que otra persona abandonó. Por ello, Converse vincula cada cuenta de GitHub por su ID numérico, que lee del webhook de cada comentario, así que un enlace nunca sigue a un inicio de sesión hasta un propietario nuevo.

<a name="linking-accounts-from-your-application"></a>
#### Vinculación de cuentas desde su aplicación

Los usuarios también pueden iniciar la vinculación desde su aplicación, por ejemplo desde una página de ajustes. El método `linkCode` crea un código de corta duración para el usuario y la conexión dados:

```php
use Laravel\Converse\Facades\Converse;

$code = Converse::linkCode($request->user(), 'telegram');

$code->code(); // link-...
$code->url();  // https://t.me/your_bot?start=link-...
```

Cuando un usuario envía el código a su bot en un mensaje directo, Converse vincula su cuenta de plataforma a su usuario y responde que la cuenta está conectada. Cualquiera que envíe el código primero quedará vinculado, así que debe mostrarlo solo al usuario con sesión iniciada. Cada código funciona una vez, y un código publicado en un canal o grupo que el bot puede leer deja de funcionar de inmediato. Un código nunca mueve una cuenta de plataforma ya vinculada a un usuario distinto, así que ese usuario debe desvincularla primero. En Telegram, el método `url` devuelve un enlace que abre un chat con su bot y envía el código para el usuario. En GitHub, devuelve la URL que inicia sesión del usuario con GitHub. En Slack, `url` devuelve `null`, así que debe mostrar el código y pedir al usuario que lo envíe a su bot en un mensaje directo.

Para vincular, buscar o desvincular usted mismo una cuenta, use los métodos `linkAccount`, `linkedAccount` y `unlinkAccount`. Cada vínculo se almacena como un modelo `Laravel\Converse\Models\LinkedAccount`, así que puede añadir una relación a su modelo `User` para listar o eliminar los vínculos de un usuario:

```php
use Illuminate\Database\Eloquent\Relations\MorphMany;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Models\LinkedAccount;

Converse::linkAccount('slack', 'U0123456789', $user);

Converse::linkedAccount('slack', 'U0123456789'); // App\Models\User

Converse::unlinkAccount('slack', 'U0123456789');

/**
 * Get the user's linked chat accounts.
 */
public function linkedAccounts(): MorphMany
{
    return $this->morphMany(LinkedAccount::class, 'account');
}
```

<a name="subscriptions"></a>
### Suscripciones

Llame a `subscribe` en un hilo cuando su controlador deba recibir cada mensaje siguiente en ese hilo sin necesitar otra mención. Converse enruta los mensajes posteriores en hilos suscritos a `handleSubscribedMessage`:

```php
use Laravel\Converse\BotEvents\Message;

/**
 * Handle a message that mentions the bot.
 */
public function handleMention(Message $message): void
{
    $message->thread()->subscribe();
}
```

Llame a `unsubscribe` para dejar de escuchar el hilo, o a `isSubscribed` para comprobar si el bot está suscrito actualmente.

<a name="batched-messages"></a>
### Mensajes agrupados

Los mensajes que llegan mientras un bot controlador está a mitad de un turno o [agrupándose por debounce](#debouncing-messages) esperan hasta el siguiente turno, y Converse pasa el mensaje más reciente a su controlador. Llame a `batch` para recorrer cada mensaje del turno del más antiguo al más reciente:

```php
foreach ($message->batch() as $turnMessage) {
    // ...
}
```

Llame a `others` para obtener esos mismos mensajes excluyendo el mensaje más reciente.

<a name="combining-agents-and-handlers"></a>
### Combinación de agentes y controladores

A veces querrá que un agente de IA gestione la conversación abierta mientras su propio código PHP gestiona eventos específicos como comandos de barra inclinada o clics en botones. Pase una clase de controlador a `handler` en su bot de agente en `routes/bot.php`:

```php
use App\Ai\Agents\SupportAgent;
use App\Bots\SupportBot;
use Laravel\Converse\Facades\Converse;

Converse::agent('support', SupportAgent::class)
    ->handler(SupportBot::class)
    ->connection('slack');
```

Su controlador recibe cada tipo de evento cubierto por los contratos que implementa. El agente sigue recibiendo todas las menciones restantes, los mensajes directos, los mensajes en hilos suscritos e hilos iniciados por el bot, los clics en botones y los turnos [programados](#scheduled-turns) o [indicados](#prompting-agents). Si su controlador implementa `HandlesFallback`, `handleFallback` recibe solo los eventos que ni el controlador ni el agente reclaman.

Tenga en cuenta que `HandlesMessages` atrapa cada mensaje no reclamado por otro contrato de controlador, incluidas las menciones y los mensajes directos. Si su controlador implementa `HandlesMessages`, el agente responderá solo a clics en botones y a turnos programados o indicados.

<a name="threads"></a>
## Hilos

Un `Laravel\Converse\Thread` representa un hilo de conversación en una plataforma, como un hilo de Slack o un problema de GitHub. Dentro de una herramienta de IA, acceda al hilo activo a través del [contexto del hilo](#using-the-current-thread-in-tools).

Para publicar fuera de un turno, por ejemplo desde un trabajo en cola, obtenga un hilo con `thread` en cualquier bot. Pase el nombre de la conexión, un ID o nombre de canal y un ID de hilo opcional. Sin un ID de hilo, Converse publica directamente en el canal, lo que GitHub no admite:

```php
use Laravel\Converse\Facades\Converse;

$channel = Converse::bot('support')->thread('slack', '#support');

$thread = Converse::bot('support')->thread('slack', '#support', '1712345678.000100');

$issue = Converse::bot('support')->thread('github', 'laravel/converse', '42');
```

`Converse::bot` devuelve cualquier bot registrado, sea un bot de agente o un bot controlador. Igual que `in` en un [turno programado](#scheduled-turns), `thread` resuelve nombres de canal como `#support` a su ID de plataforma.

Para responder más tarde a un hilo, por ejemplo cuando termina un trabajo de larga duración, almacene los valores `connection`, `channel()->id()` e `id` del hilo y páseselos de vuelta a `thread`:

```php
$order->update([
    'chat_connection' => $thread->connection(),
    'chat_channel' => $thread->channel()->id(),
    'chat_thread' => $thread->id(),
]);

Converse::bot('support')
    ->thread($order->chat_connection, $order->chat_channel, $order->chat_thread)
    ->send('Your order has shipped.');
```

<a name="sending-messages"></a>
### Envío de mensajes

Llame a `send` con una cadena, una instancia de `Markdown` o una [tarjeta](#cards). Devuelve una instancia de `SentMessage`:

```php
use Laravel\Converse\Markdown;

$thread->send('Deployment complete.');

$thread->send(Markdown::make('**Deployed**. See the [release notes](https://example.com).'));
```

Para mencionar a un usuario, interpole `$thread->mention($user)` dentro de un mensaje `Markdown`:

```php
$thread->send(Markdown::make('Reviewed by '.$thread->mention($message->user())));
```

Llame a `sendEphemeral` para enviar un mensaje visible solo para el usuario que activó el evento. En plataformas sin mensajes efímeros, Converse envía en su lugar un mensaje directo al usuario y, dentro de un mensaje directo, envía una respuesta normal. Fuera de un turno, pase el destinatario como segundo argumento:

```php
$message->thread()->sendEphemeral('Only you can see this message.');

$thread->sendEphemeral('Only you can see this message.', $userId);
```

Dado que GitHub no admite mensajes efímeros ni mensajes directos, `sendEphemeral` lanza `UnsupportedCapabilityException` en GitHub.

<a name="editing-deleting-and-reacting"></a>
### Edición, eliminación y reacciones

Puede editar, eliminar y reaccionar al `SentMessage` devuelto por `send`:

```php
use Laravel\Converse\Enums\Emoji;

$sent = $thread->send('Working on it...');

$sent->edit('All done!');
$sent->addReaction(Emoji::ThumbsUp);
$sent->removeReaction(Emoji::ThumbsUp);
$sent->delete();
```

También puede reaccionar directamente a un `Message` entrante en un controlador, por ejemplo para confirmar que su bot lo recibió:

```php
$message->addReaction(Emoji::Eyes);
```

Cuando solo tenga el ID de un mensaje, como `$action->messageId()` de un evento `Action` o `Reaction`, llame a `edit`, `delete`, `addReaction` o `removeReaction` en el hilo:

```php
$thread->edit($messageId, 'All done!');

$thread->addReaction($messageId, Emoji::ThumbsUp);
```

Junto con los casos del enum `Emoji`, los métodos de reacción aceptan un carácter emoji o un código corto como `'👀'` o `'eyes'`. Cada plataforma limita qué reacciones pueden usar los bots. `ThumbsUp`, `ThumbsDown`, `Heart`, `Party` y `Eyes` funcionan en Slack, Telegram y GitHub.

> [!NOTE]
> Telegram permite una reacción por mensaje desde su bot, así que añadir una reacción nueva reemplaza la anterior.

<a name="typing-indicators"></a>
### Indicadores de escritura

Llame a `updateStatus` para mostrar el indicador de escritura de la plataforma y a `clearStatus` para ocultarlo. Slack y `converse:chat` también muestran el texto de estado que pase, con «is thinking...» como valor predeterminado cuando se omite. Slack muestra el texto de estado solo dentro de hilos, Telegram y Teams ignoran el texto, y en plataformas sin indicadores de escritura como GitHub, ambos métodos no hacen nada:

```php
$thread->updateStatus('Searching the docs...');

$thread->clearStatus();
```

<a name="thread-metadata"></a>
### Metadatos del hilo

Cada hilo puede persistir metadatos clave-valor en su base de datos para que su bot conserve estado entre turnos:

```php
$thread->putMeta('step', 'awaiting-order-number');

$step = $thread->meta('step', 'start');

$thread->forgetMeta('step');
```

Pase un valor predeterminado como segundo argumento a `meta` cuando la clave aún no exista.

<a name="message-history"></a>
### Historial de mensajes

Llame a `messages` para recuperar hasta 500 mensajes del hilo, del más reciente al más antiguo. Pase el ID del mensaje más antiguo que haya leído como `cursor` para paginar hacia atrás. En plataformas sin una API de historial, como Telegram y Teams, Converse devuelve en su lugar los mensajes almacenados en su base de datos para ese hilo:

```php
foreach ($thread->messages(limit: 20) as $message) {
    // ...
}

$older = $thread->messages(limit: 20, cursor: $message->id());
```

Llame a `users` para listar los participantes humanos del hilo, excluyendo los bots, y a `attachments` para listar cada archivo adjunto que Converse haya almacenado para el hilo. Llame a `getUser` para buscar los detalles de un usuario, lo que devuelve `null` en plataformas que no admiten búsquedas de usuarios:

```php
$user = $thread->getUser($userId);
```

<a name="channels-and-direct-messages"></a>
### Canales y mensajes directos

Para publicar en el canal principal en lugar de responder dentro del hilo, llame a `forChannel`, que devuelve un `Thread` dirigido al propio canal. Dado que cada comentario de GitHub vive en un problema o solicitud de incorporación, los hilos de canal no están disponibles en GitHub:

```php
$thread->forChannel()->send('Deployment v2.0 is live.');
```

Llame a `channel` para obtener una instancia de `Channel` con los métodos `id`, `name`, `memberCount` e `isDirectMessage`. Cualquier campo que la plataforma no proporcione es `null`.

Para iniciar un mensaje directo con un usuario, llame a `directMessage` en el bot:

```php
use Laravel\Converse\Facades\Converse;

Converse::bot('support')
    ->directMessage('slack', $userId)
    ->send('Your export is ready.');
```

En Telegram, su bot solo puede enviar un mensaje directo a un usuario que ya haya iniciado un chat con él.

<a name="capabilities"></a>
### Capacidades

Cada plataforma admite un conjunto distinto de funciones. Converse lanza `UnsupportedCapabilityException` si edita, elimina, reacciona, envía un archivo adjunto o un mensaje efímero, o abre un mensaje directo en una plataforma que no lo admite. Compruebe la compatibilidad por adelantado con `supports` y el enum `Capability`:

```php
use Laravel\Converse\Enums\Capability;

if ($thread->supports(Capability::EditMessage)) {
    $sent->edit('Updated.');
}
```

Esta tabla muestra qué plataformas admiten los casos más comunes del enum `Capability`:

<div class="overflow-auto">

| Capacidad | Slack | Telegram | GitHub | Teams |
| --- | --- | --- | --- | --- |
| `EditMessage` | Sí | Sí | Sí | Sí |
| `DeleteMessage` | Sí | Sí | Sí | Sí |
| `AddReaction` | Sí | Sí | Sí | No |
| `RemoveReaction` | Sí | Sí | Sí | No |
| `UpdateStatus` | Sí | Sí | No | Sí |
| `SendAttachment` | Sí | Sí | No | No |
| `DownloadAttachment` | Sí | Sí | No | No |
| `SendEphemeralMessage` | Sí | No | No | No |
| `OpenDirectMessage` | Sí | Sí | No | No |
| `ListMessages` | Sí | No | Sí | No |
| `GetUser` | Sí | No | Sí | No |
| `GetChannel` | Sí | Sí | Sí | No |

</div>

<a name="cards"></a>
## Tarjetas

Las tarjetas son mensajes estructurados que cada driver representa de forma nativa. Slack recibe bloques de Block Kit, Telegram recibe texto con formato y un teclado en línea, GitHub recibe GitHub Flavored Markdown y Microsoft Teams recibe Adaptive Cards. En la conexión `web`, las tarjetas representan solo su texto alternativo sin botones ni menús:

```php
use Laravel\Converse\Cards\Actions;
use Laravel\Converse\Cards\Button;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Field;
use Laravel\Converse\Cards\Fields;
use Laravel\Converse\Cards\Text;

$thread->send(
    Card::make('Refund request')
        ->withChildren(
            Text::make('**Order #1042** on the _Pro_ plan'),
            Fields::make(Field::make('Amount', '$49.00')),
            Actions::make(
                Button::make('approve-refund')
                    ->withLabel('Approve')
                    ->withValue('1042')
                    ->primary(),
                Button::make('deny-refund')
                    ->withLabel('Deny')
                    ->withValue('1042')
                    ->danger(),
            ),
        )
        ->withFallback('Refund request for order #1042'),
);
```

Slack muestra el texto alternativo en las notificaciones, mientras que otras plataformas lo usan cuando una tarjeta no tiene contenido visible. Si omite el texto alternativo, Converse recurre al título de la tarjeta. El espacio de nombres `Laravel\Converse\Cards` proporciona estos elementos:

<div class="overflow-auto">

| Elemento | Descripción |
| --- | --- |
| `Text` | Un bloque de texto Markdown. |
| `Image` | Una imagen con texto alternativo opcional. |
| `Fields` y `Field` | Pares de etiquetas y valores. |
| `Table` | Encabezados, filas y una leyenda opcional. |
| `Section` | Un grupo de elementos. |
| `Divider` | Un separador. |
| `Link` | Un enlace. |
| `Actions` | Una fila de controles. |
| `Button` | Un botón que envía una acción a su bot. |
| `LinkButton` | Un botón que abre una URL. |
| `Select` y `RadioSelect` | Un menú de opciones. |

</div>

Las tarjetas y sus elementos son inmutables. Los métodos como `withLabel` y `primary` devuelven una instancia nueva, así que encadénelos o asigne la instancia devuelta a una variable.

Converse lanza `InvalidCardException` cuando una tarjeta supera los límites de la plataforma, como más de 25 controles en una fila `Actions` o más de 100 opciones en un `Select`.

<a name="handling-button-clicks"></a>
### Gestión de clics en botones

Cuando un usuario hace clic en un `Button`, Converse pasa un evento `Action` al método `handleAction` de su controlador, siempre que su controlador implemente `HandlesActions`. Llame a `actionId` para leer el ID del botón y a `value` para leer su valor. Normalmente editará la tarjeta tras gestionar el clic para que los botones no puedan volver a hacerse clic:

```php
use App\Models\Order;
use Laravel\Converse\BotEvents\Action;

/**
 * Handle a button click or menu selection.
 */
public function handleAction(Action $action): void
{
    if ($action->actionId() !== 'approve-refund') {
        return;
    }

    Order::findOrFail($action->value())->refund();

    if ($action->messageId() !== null) {
        $action->thread()->edit($action->messageId(), "Refund for order #{$action->value()} approved.");
    }
}
```

Para reenviar los clics a otra aplicación en lugar de gestionarlos en su bot, llame a `withCallbackUrl` con una URL HTTPS pública. Converse publica cada clic desde un trabajo en cola, y encadenar `once` hace que se entregue solo el primer clic:

```php
use Laravel\Converse\Cards\Button;

Button::make('approve-refund')
    ->withLabel('Approve')
    ->withCallbackUrl('https://example.com/webhooks/refunds')
    ->once();
```

Cada solicitud de devolución de llamada envía un cuerpo JSON con `type`, `actionId`, `value`, `user`, `threadId`, `messageId` y `deliveryId`. El valor `deliveryId`, que también aparece en el encabezado `Converse-Delivery`, permanece idéntico entre reintentos para que pueda deduplicar las entregas.

Converse guarda en caché los botones de devolución de llamada durante 30 días. Después del primer clic en un botón `once`, o una vez que un botón caduca, los clics vuelven a su bot como eventos `Action` normales, así que `handleAction` debe ignorar los ID de acción que no espera.

Converse firma cada solicitud de devolución de llamada usando `CONVERSE_CALLBACKS_SIGNING_SECRET`, que debe establecerse en un secreto aleatorio dedicado. Enviar un botón de devolución de llamada sin este secreto lanza `InvalidActionCallbackException`. Si la aplicación receptora también usa Converse, adjunte el middleware `converse.signed` al endpoint. `converse.signed` responde con `403` cuando la firma no es válida, la marca de tiempo está a más de cinco minutos o se reproduce un nonce. Defina la ruta en `routes/api.php`, o exímala de la protección CSRF, porque Converse no envía un token CSRF:

```php
use Illuminate\Support\Facades\Route;

Route::post('/webhooks/refunds', function () {
    // ...
})->middleware('converse.signed');
```

Pase un número de segundos como parámetro del middleware para ajustar o ampliar la ventana de marca de tiempo:

```php
->middleware('converse.signed:60');
```

Si la aplicación receptora no usa Converse, almacene el secreto compartido en un valor de configuración como `services.converse.signing_secret` y verifique usted mismo `Converse-Signature`. El encabezado contiene `v1=` seguido del hash HMAC SHA-256 de `Converse-Timestamp`, `Converse-Nonce` y el cuerpo sin procesar de la solicitud unidos por puntos. Rechace las solicitudes cuyo `Converse-Timestamp` sea demasiado antiguo:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::post('/webhooks/refunds', function (Request $request) {
    $payload = $request->header('Converse-Timestamp').'.'.$request->header('Converse-Nonce').'.'.$request->getContent();

    $signature = 'v1='.hash_hmac('sha256', $payload, config('services.converse.signing_secret'));

    abort_unless(hash_equals($signature, (string) $request->header('Converse-Signature')), 403);
    abort_unless(abs(time() - (int) $request->header('Converse-Timestamp')) <= 300, 403);

    // ...
});
```

<a name="menus"></a>
### Menús

Los elementos `Select` y `RadioSelect` también envían un evento `Action` cuando un usuario elige una opción. `actionId` devuelve el ID del menú y `value` devuelve el valor de la opción seleccionada:

```php
use Laravel\Converse\Cards\Actions;
use Laravel\Converse\Cards\Select;

Actions::make(
    Select::make('priority')
        ->withPlaceholder('Choose a priority')
        ->option('High', 'high')
        ->option('Low', 'low'),
);
```

Slack representa `Select` como un menú desplegable y `RadioSelect` como botones de opción. Telegram representa cada opción como un botón, Teams representa `Select` como desplegable y `RadioSelect` como botones de opción con un botón de envío, y GitHub representa las opciones como texto.

<a name="link-buttons"></a>
### Botones de enlace

Use `LinkButton` cuando un botón debe abrir una URL directamente en el navegador del usuario en lugar de enviar un evento `Action` a su bot:

```php
use Laravel\Converse\Cards\LinkButton;

LinkButton::make('View the order', 'https://example.com/orders/1042');
```

<a name="raw-platform-payloads"></a>
### Cargas útiles sin procesar de la plataforma

Cuando necesite un formato específico de plataforma más allá de lo que proporciona `Card`, pase el nombre del driver y la carga útil sin procesar a `withRaw`. Las demás plataformas siguen representando la tarjeta estándar:

```php
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Cards\Text;

Card::make('Release notes')
    ->withChildren(Text::make('Version 2.0 has shipped.'))
    ->withRaw('slack', ['blocks' => [
        ['type' => 'section', 'text' => ['type' => 'mrkdwn', 'text' => '*Version 2.0* has shipped.']],
    ]]);
```

Para GitHub, ponga el Markdown del comentario en la clave `body` de la carga útil sin procesar:

```php
->withRaw('github', ['body' => "> [!TIP]\n> **Version 2.0** has shipped."]);
```

Para Microsoft Teams, pase la propia Adaptive Card como carga útil sin procesar:

```php
->withRaw('teams', [
    'type' => 'AdaptiveCard',
    'version' => '1.5',
    'body' => [['type' => 'TextBlock', 'text' => '**Version 2.0** has shipped.', 'wrap' => true]],
]);
```

<a name="attachments"></a>
## Archivos adjuntos

Antes de pasar un mensaje a su bot, Converse descarga y almacena cada archivo adjunto en el disco de archivos adjuntos configurado. Lea los archivos almacenados con `$message->attachments()`:

```php
foreach ($message->attachments() as $attachment) {
    $name = $attachment->name();
    $mimeType = $attachment->mimeType();
    $contents = $attachment->contents();

    $attachment->store('exports/'.$name);
}
```

De forma predeterminada, Converse acepta hasta 5 archivos por mensaje, hasta 10 MB cada uno, restringidos a imágenes, PDF, texto plano y archivos CSV. Converse verifica el tipo MIME de cada archivo a partir de su contenido en lugar de su nombre de archivo. Ajuste estos límites en `attachments` en `config/converse.php`, donde `mime_types` acepta comodines como `image/*`. Los mismos límites se aplican a las subidas en la [conexión `web`](#web-chat), que rechaza los mensajes que superan esos límites con una respuesta `422`.

Los archivos que no superan estas comprobaciones no se almacenan. Inspeccione los archivos omitidos con `unavailableAttachments` y lea por qué se rechazó cada uno con `unavailable`:

```php
foreach ($message->unavailableAttachments() as $attachment) {
    $message->thread()->send(
        "I skipped {$attachment->name()}: {$attachment->unavailable()}."
    );
}
```

GitHub no envía archivos adjuntos a los bots, así que `attachments` siempre devuelve una colección vacía en GitHub.

> [!WARNING]
> Dado que los usuarios suben estos archivos, Converse se niega a almacenarlos en un disco público. Cuando sus trabajadores de cola se ejecutan en servidores separados de su servidor web, use [almacenamiento de objetos](#database-and-cache) como S3 para que ambos procesos puedan acceder a los archivos.

Para enviar un archivo desde su bot, pase una instancia de `Attachment` y una leyenda opcional a `sendAttachment`:

```php
use Laravel\Converse\Attachment;

$thread->sendAttachment(Attachment::fromStorage('reports/summary.pdf'), "This month's summary.");

$thread->sendAttachment(Attachment::fromPath(storage_path('app/exports/orders.csv')));

$thread->sendAttachment(Attachment::fromContents($csv, 'export.csv', 'text/csv'));
```

<a name="web-chat"></a>
## Chat web

Converse también puede impulsar un chat directamente dentro de las páginas web de su aplicación. Un chat web combina un bot registrado en la conexión `web` con el componente `Chat` de `@laravel/converse-react` o `@laravel/converse-vue`.

Responder que sí a la indicación de chat web durante `converse:install` genera todo por usted: registra `assistant` en la conexión `web`, publica la migración del chat web, publica una página de chat y sus componentes, añade las rutas `/chat` y ofrece instalar y compilar el paquete frontend.

El instalador publica la página de chat en `resources/js/pages` y sus componentes en `resources/js/components/converse`, donde puede personalizarlos libremente. Volver a ejecutar `converse:install` nunca sobrescribe los archivos publicados, a menos que pase `--force`.

<a name="rendering-the-chat"></a>
### Renderización del chat

Para conectar el chat web manualmente, empiece publicando y ejecutando la migración del chat web, que crea las tablas que almacenan cada turno web y sus eventos:

```shell
php artisan vendor:publish --tag=converse-web-migrations

php artisan migrate
```

A continuación, registre su bot en la conexión `web` en `routes/bot.php`:

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connection('web');
```

Cualquier agente en la conexión `web` debe usar el trait `RemembersConversations` del AI SDK, porque Converse lee la transcripción de mensajes del navegador desde la conversación almacenada del agente.

Los bots controladores también funcionan en la conexión `web`. Cada mensaje web llega como un mensaje directo, y un controlador que no implementa ni `HandlesDirectMessages` ni `HandlesMessages` los recibe en `handleMention`.

La conexión `web` registra rutas para enviar mensajes, transmitir eventos, descargar archivos adjuntos y cancelar turnos. Esas rutas aplican cada middleware enumerado en `middleware` en `config/converse.php`, con `['web']` como valor predeterminado. Su [middleware de bot](#middleware) también se ejecuta en los turnos web.

A continuación, pase las props del chat a su página de Inertia con `Converse::chat`. Esas props incluyen el hilo más reciente del usuario autenticado con el bot y las URL de los endpoints del bot. Proteja la ruta de la página con el middleware `auth` para que un usuario con sesión iniciada sea el propietario del chat. A menos que [permita invitados](#allowing-guests), llamar a `Converse::chat` sin un usuario autenticado lanza `AuthenticationException` y las rutas del bot responden con `401`:

```php
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Laravel\Converse\Facades\Converse;

Route::get('/chat', function () {
    return Inertia::render('Chat', [
        'chat' => Converse::chat('assistant'),
    ]);
})->middleware('auth')->name('chat');
```

Instale el paquete frontend para su framework:

```shell tab=React
npm install @laravel/converse-react
```

```shell tab=Vue
npm install @laravel/converse-vue
```

Por último, represente el componente `Chat` con la prop `chat` desde su página. Su render prop o slot expone los `messages` del hilo, un `composer` para el borrador del usuario e `isAwaitingContent`. Llamar a `composer.submit` envía y borra el borrador, mientras que `composer.clear` lo vacía sin enviarlo. `isAwaitingContent` devuelve `true` mientras una respuesta ha comenzado sin contenido aún, así que puede mostrar un indicador «Thinking...»:

```tsx tab=React
import { Chat } from "@laravel/converse-react";
import type { ChatPayload } from "@laravel/converse-react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    return (
        <Chat chat={chat}>
            {({ messages, composer, isAwaitingContent }) => (
                <>
                    {messages.map((message) => (
                        <div key={message.key}>
                            <strong>{message.role}</strong>
                            <p>{isAwaitingContent(message) ? "Thinking..." : message.content}</p>
                        </div>
                    ))}

                    <form
                        onSubmit={(event) => {
                            event.preventDefault();
                            composer.submit();
                        }}
                    >
                        <input
                            value={composer.draft}
                            onChange={(event) => composer.setDraft(event.target.value)}
                        />

                        <button type="submit">Send</button>
                    </form>
                </>
            )}
        </Chat>
    );
}
```

```vue tab=Vue
<script setup lang="ts">
import { Chat } from "@laravel/converse-vue";
import type { ChatPayload } from "@laravel/converse-vue";

defineProps<{ chat: ChatPayload }>();
</script>

<template>
    <Chat :chat v-slot="{ messages, composer, isAwaitingContent }">
        <div v-for="message in messages" :key="message.key">
            <strong>{{ message.role }}</strong>
            <p>{{ isAwaitingContent(message) ? "Thinking..." : message.content }}</p>
        </div>

        <form @submit.prevent="composer.submit()">
            <input v-model="composer.draft" />

            <button type="submit">Send</button>
        </form>
    </Chat>
</template>
```

La propiedad `content` de cada mensaje contiene su texto completo. Cuando un turno incluye llamadas a herramientas o razonamiento, represente en su lugar `message.parts` para mostrar cada pieza en el orden en que llegó. A diferencia de `isAwaitingContent`, `isAwaitingNextPart` también devuelve `true` después de que termina una llamada a herramienta mientras el modelo prepara su siguiente parte, así que puede mantener visible un indicador «Thinking...» bajo las partes hasta que se reanude la respuesta.

Las herramientas ejecutadas por el propio proveedor de IA, como `WebSearch` o `WebFetch`, aparecen como una única parte `provider-tool` por llamada. `toolName` contiene el nombre de la herramienta, `state` pasa de `running` a `complete` o `error`, y `data` lleva los detalles más recientes del proveedor, como la consulta de búsqueda.

El arreglo `citations` de cada mensaje enumera cada fuente citada una vez. Cada entrada proporciona `title`, `url` y `host`, como `laravel.com`, para que pueda mostrar las citas bajo la respuesta.

Para desplazar cada indicación nueva a la parte superior de la transcripción a medida que llega la respuesta, consulte [desplazamiento de la transcripción](#scrolling-the-transcript).

El valor `status` del chat sigue el estado actual: `ready`, `submitted`, `streaming`, `resuming` o `error`. Por ejemplo, muestre un mensaje de estado mientras `status` es `submitted` o `streaming`:

```tsx tab=React
<Chat chat={chat}>
    {({ messages, composer, status }) => (
        <>
            {/* ... */}

            {(status === "submitted" || status === "streaming") && <p>Answering...</p>}
        </>
    )}
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, composer, status }">
    <!-- ... -->

    <p v-if="status === 'submitted' || status === 'streaming'">Answering...</p>
</Chat>
```

Dado que los mensajes enviados a mitad de un turno se [ponen en cola automáticamente](#sending-messages-from-the-browser), no necesita deshabilitar la entrada mientras el bot responde.

El `id` de un mensaje se actualiza al ID persistido de la base de datos una vez que termina el turno, mientras que `key` permanece constante. Clave siempre los mensajes representados por `message.key` para que React o Vue no los vuelva a montar al final de un turno.

Converse transmite Markdown al navegador en lugar de HTML. Mientras una respuesta se está transmitiendo, su Markdown puede estar temporalmente incompleto, como un enlace sin cerrar. Pase `message.content` a `renderStreamingMarkdown`, que escapa la entrada insegura y devuelve HTML seguro para `dangerouslySetInnerHTML` en React o `v-html` en Vue:

```tsx tab=React
import { renderStreamingMarkdown } from "@laravel/converse-react";

{messages.map((message) => (
    <div
        key={message.key}
        dangerouslySetInnerHTML={{ __html: renderStreamingMarkdown(message.content) }}
    />
))}
```

```vue tab=Vue
<script setup lang="ts">
import { renderStreamingMarkdown } from "@laravel/converse-vue";
</script>

<template>
    <div
        v-for="message in messages"
        :key="message.key"
        v-html="renderStreamingMarkdown(message.content)"
    />
</template>
```

<a name="scrolling-the-transcript"></a>
#### Desplazamiento de la transcripción

Como la mayoría de las interfaces de chat con IA, `Chat` puede desplazar cada indicación nueva del usuario a la parte superior de la transcripción y anclarla allí mientras la respuesta llega debajo. El usuario lee la respuesta desde su primera línea en lugar de perseguir el final de la pantalla.

Para habilitar este comportamiento, adjunte `composer.container` como el `ref` en su elemento de transcripción desplazable, añada `promptAttribute` a cada elemento de mensaje del usuario y coloque un elemento vacío con `composer.spacerStyle` al final de la transcripción. El espaciador crea espacio suficiente en la parte inferior para que la indicación más reciente se desplace a la parte superior.

Dado que el contenedor de la transcripción se desplaza en lugar de la página, los chats de página completa colocan el contenedor desplazable encima del formulario en una columna flex que llena el viewport. El chat generado por `converse:install` ya usa este diseño:

```tsx tab=React
import { promptAttribute } from "@laravel/converse-react";

<div className="flex h-dvh flex-col">
    <div ref={composer.container} className="flex min-h-0 flex-1 flex-col gap-6 overflow-y-auto">
        {messages.map((message) => (
            <div key={message.key} {...(message.role === "user" ? { [promptAttribute]: "" } : {})}>
                {message.content}
            </div>
        ))}

        <div style={composer.spacerStyle} />
    </div>

    <form>{/* ... */}</form>
</div>
```

```vue tab=Vue
<script setup lang="ts">
import { promptAttribute } from "@laravel/converse-vue";
</script>

<template>
    <div class="flex h-dvh flex-col">
        <div :ref="composer.container" class="flex min-h-0 flex-1 flex-col gap-6 overflow-y-auto">
            <div
                v-for="message in messages"
                :key="message.key"
                v-bind="message.role === 'user' ? { [promptAttribute]: '' } : {}"
            >
                {{ message.content }}
            </div>

            <div :style="composer.spacerStyle" />
        </div>

        <form><!-- ... --></form>
    </div>
</template>
```

Dentro de un diseño que representa un encabezado, como el diseño de aplicación de un kit de inicio, dimensione la columna para llenar el espacio bajo el encabezado en lugar del viewport completo.

De forma predeterminada, `Chat` ancla cada indicación nueva 24 píxeles por debajo de la parte superior del contenedor desplazable. Cambie ese desplazamiento con `scroll-padding-top` en el elemento desplazable. Dado que `Chat` lee la propiedad para cada indicación nueva, el desplazamiento puede responder a puntos de ruptura:

```tsx tab=React
<div ref={composer.container} className="overflow-y-auto scroll-pt-6 md:scroll-pt-12">
```

```vue tab=Vue
<div :ref="composer.container" class="overflow-y-auto scroll-pt-6 md:scroll-pt-12">
```

También puede pasar un número de píxeles a la prop `anchorOffset` en `Chat`, que sobrescribe la propiedad CSS:

```tsx tab=React
<Chat chat={chat} anchorOffset={48}>
```

```vue tab=Vue
<Chat :chat :anchor-offset="48">
```

Use `scroll-padding-top` o `anchorOffset`, y deje al menos ese espacio entre mensajes para que el mensaje anterior quede fuera de la vista. La utilidad `gap-6` anterior coincide con el desplazamiento predeterminado de 24 píxeles.

Para deshabilitar por completo el anclaje de indicaciones, como en un chat compacto de barra lateral, pase `false` a la prop `anchorPrompts` en `Chat`.

<a name="running-web-turns"></a>
### Ejecución de turnos web

La conexión `web` se configura en `config/converse.php`:

```php
'web' => [
    'driver' => 'web',
    'middleware' => ['web'],
    'guard' => env('CONVERSE_WEB_GUARD'),
    'guests' => env('CONVERSE_WEB_GUESTS', false),
    'transport' => env('CONVERSE_WEB_TRANSPORT', 'stream'),
],
```

De forma predeterminada, Converse despacha cada turno web a su cola, así que debe estar ejecutándose un [trabajador de cola](/docs/{{version}}/queues#running-the-queue-worker). Cada turno puede ejecutarse hasta `CONVERSE_TURN_TIMEOUT` segundos, a menos que lo sobrescriba por conexión con `run_timeout`.

> [!WARNING]
> El valor [`retry_after`](/docs/{{version}}/queues#job-expiration) de su conexión de cola debe ser mayor que este tiempo de espera. En caso contrario, Converse lanza una excepción cuando un usuario envía un mensaje.

Cuando su aplicación usa el driver de cola `sync`, Converse ejecuta el turno después de enviar la respuesta HTTP, así que no se requiere ningún trabajador de cola. Eso no funciona bajo `php artisan serve`, porque el servidor integrado de PHP no puede terminar una respuesta pronto. En local, use en su lugar [Laravel Herd](https://herd.laravel.com). El tiempo de espera del turno no se aplica a los turnos que se ejecutan tras la respuesta.

<a name="streaming-and-polling"></a>
#### Transmisión y sondeo

De forma predeterminada, el navegador lee los eventos de cada turno mediante un flujo de eventos enviados por el servidor, manteniendo abierto un trabajador de PHP mientras se ejecuta el turno. Para evitar ocupar trabajadores de PHP durante turnos largos, cambie al sondeo con `CONVERSE_WEB_TRANSPORT`:

```ini
CONVERSE_WEB_TRANSPORT=poll
```

Con el sondeo, el navegador comprueba si hay eventos nuevos cada 2 segundos, o cada `poll_interval` segundos si está configurado en la conexión, así que las respuestas llegan en fragmentos cortos en lugar de token a token. También puede establecer el transporte para un solo bot en `routes/bot.php` con `poll` o `stream`, pasando un intervalo opcional en segundos:

```php
use App\Ai\Agents\Assistant;
use Laravel\Converse\Facades\Converse;

Converse::agent('assistant', Assistant::class)
    ->connection('web')
    ->poll(5);
```

Converse limita cada usuario a seguir el flujo de un hilo 10 veces por minuto para que un visitante no pueda ocupar trabajadores reabriendo flujos repetidamente. Las solicitudes de sondeo y de recuperación no están limitadas por velocidad. Para ajustar este límite, defina el [limitador de velocidad](/docs/{{version}}/routing#rate-limiting) `converse-stream` en el método `boot` de `AppServiceProvider`:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('converse-stream', function (Request $request) {
    return $request->boolean('follow', true)
        ? Limit::perMinute(5)->by(($request->user()?->id ?: $request->ip()).'|'.$request->route('thread'))
        : Limit::none();
});
```

Su limitador se ejecuta en cada solicitud de flujo, así que devuelva `Limit::none()` para las solicitudes de recuperación donde `follow` es `false`.

<a name="limiting-turns"></a>
#### Limitación de turnos

Dado que cada turno puede llamar a su proveedor de IA, Converse limita cada usuario a 10 turnos por minuto por bot en todos sus hilos. Dado que un [invitado](#allowing-guests) podría iniciar una sesión nueva para restablecer su contador por sesión, Converse también limita todos los invitados que comparten una dirección IP a 30 turnos por minuto por bot. Las solicitudes rechazadas, como duplicados o mensajes enviados mientras un hilo está bloqueado, no cuentan para este límite. Para personalizar el límite, defina el [limitador de velocidad](/docs/{{version}}/routing#rate-limiting) `converse-send` en el método `boot` de `AppServiceProvider`:

```php
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\RateLimiter;

RateLimiter::for('converse-send', function (Request $request) {
    return Limit::perMinute(30)->by(($request->user()?->id ?: $request->ip()).'|'.$request->route('bot'));
});
```

Clavear el límite por usuario y bot da a cada bot una cuota independiente. Si su conexión `web` usa un [`guard`](#identifying-web-users) personalizado, lea el usuario desde ese guard, como `$request->user('admin')`. Devuelva `Limit::none()` para deshabilitar la limitación de velocidad de turnos. Dado que Converse comprueba el límite antes de que un turno produzca una respuesta, `converse-send` no admite límites `after`.

También puede devolver varios límites juntos. Por ejemplo, combine un límite por minuto para detener ráfagas con un límite diario para acotar el gasto de IA por usuario:

```php
RateLimiter::for('converse-send', function (Request $request) {
    $key = ($request->user()?->id ?: $request->ip()).'|'.$request->route('bot');

    return [
        Limit::perMinute(10)->by($key),
        Limit::perDay(200)->by($key),
    ];
});
```

Cuando un usuario supera el límite, Converse responde con `429`. El chat establece [`errorCode`](#handling-errors) en `rate_limited` y rellena `error` con cuántos segundos debe esperar. `Chat` vuelve a poner automáticamente en cola ese mensaje junto con cualquier mensaje enviado mientras espera, y después los envía cuando termina el enfriamiento. `waitingUntil` contiene la marca de tiempo final en milisegundos desde la época, y `waitingSeconds` lleva la cuenta atrás cada segundo para que pueda mostrar una cuenta atrás en directo:

```tsx tab=React
{waitingSeconds !== null && <p>Sending again in {waitingSeconds}s.</p>}
```

```vue tab=Vue
<p v-if="waitingSeconds !== null">Sending again in {{ waitingSeconds }}s.</p>
```

Converse también limita cada usuario a 3 turnos simultáneos en ejecución por bot en todos sus hilos, respondiendo con `429` y el código de error `concurrent_turn_limit` más allá de ese límite. Cambie el límite con `concurrent_turns` en su conexión `web` en `config/converse.php`:

```php
'web' => [
    'driver' => 'web',
    // ...
    'concurrent_turns' => 5,
],
```

Establezca `concurrent_turns` en `0` para permitir turnos simultáneos ilimitados. No añada el middleware `throttle` de Laravel al arreglo `middleware` de la conexión `web`, porque también limitaría las solicitudes de flujo, cancelación y descarga de archivos.

<a name="paginating-messages"></a>
### Paginación de mensajes

En una aplicación [Inertia](https://inertiajs.com), `Converse::chat` carga los 50 mensajes más recientes como una prop de desplazamiento de Inertia. Cambie el tamaño de página con `perPage`:

```php
'chat' => Converse::chat('assistant')->perPage(20),
```

Para cargar mensajes más antiguos a medida que el usuario se desplaza hacia arriba, extienda `infiniteScrollProps` sobre el componente `InfiniteScroll` de Inertia, envolviendo solo los mensajes dentro de él:

```tsx tab=React
import { InfiniteScroll } from "@inertiajs/react";

<Chat chat={chat}>
    {({ messages, infiniteScrollProps }) => (
        <InfiniteScroll {...infiniteScrollProps!}>
            {messages.map((message) => (
                <article key={message.key}>{message.content}</article>
            ))}
        </InfiniteScroll>
    )}
</Chat>
```

```vue tab=Vue
<script setup lang="ts">
import { InfiniteScroll } from "@inertiajs/vue3";
</script>

<template>
    <Chat :chat v-slot="{ messages, infiniteScrollProps }">
        <InfiniteScroll v-bind="infiniteScrollProps!">
            <article v-for="message in messages" :key="message.key">
                {{ message.content }}
            </article>
        </InfiniteScroll>
    </Chat>
</template>
```

Fuera de Inertia, `infiniteScrollProps` es `null` y las props del chat incluyen solo la página más reciente de mensajes. Dado que el objeto `ChatProps` devuelto por `Converse::chat` implementa `Arrayable` y `Jsonable`, también puede pasarlo a una vista Blade o devolverlo como JSON desde una ruta.

<a name="starting-new-threads"></a>
### Inicio de nuevos hilos

Pase `new: true` a `Converse::chat` para iniciar un hilo nuevo en lugar de reanudar el más reciente del usuario. Para crear un botón «New conversation», añada una ruta POST que deje `new_conversation` en la sesión y redirija de vuelta al chat, y después reenvíe esa marca de sesión a `Converse::chat`:

```php
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;
use Inertia\Inertia;
use Laravel\Converse\Facades\Converse;

Route::get('/chat', function (Request $request) {
    return Inertia::render('Chat', [
        'chat' => Converse::chat('assistant', new: $request->session()->has('new_conversation')),
    ]);
})->middleware('auth')->name('chat');

Route::post('/chat/new', function () {
    return to_route('chat')->with('new_conversation', true);
})->middleware('auth')->name('chat.new');
```

Dado que el valor destellado dura una solicitud, la redirección abre un único hilo nuevo. Una vez que el usuario envía un mensaje en él, recargar la página reanuda ese hilo nuevo.

En páginas de Inertia, envuelva el botón en el componente `Form` de Inertia y restablezca `chat.messages` al enviar. En caso contrario, `InfiniteScroll` conserva su estado de desplazamiento entre visitas a la misma página y muestra mensajes más antiguos del hilo anterior:

```tsx tab=React
import { Form } from "@inertiajs/react";

<Form action="/chat/new" method="post" options={{ reset: ["chat.messages"] }}>
    <button type="submit">New conversation</button>
</Form>
```

```vue tab=Vue
<script setup lang="ts">
import { Form } from "@inertiajs/vue3";
</script>

<template>
    <Form action="/chat/new" method="post" :options="{ reset: ['chat.messages'] }">
        <button type="submit">New conversation</button>
    </Form>
</template>
```

<a name="sending-messages-from-the-browser"></a>
### Envío de mensajes desde el navegador

Además de usar `composer`, puede enviar un mensaje mediante programación con la función `send` del chat. De forma predeterminada, los mensajes enviados mientras se ejecuta un turno esperan en el navegador hasta que ese turno termina. `queued` expone esos mensajes pendientes, y recargar la página los descarta porque viven solo en la memoria del navegador.

Controle cómo se comportan los mensajes a mitad de turno con la prop `queue` en `Chat`:

<div class="content-list" markdown="1">

- `queue`: Mantener el mensaje hasta que termine el turno actual. Es el valor predeterminado.
- `drop`: Descartar el mensaje.
- `interrupt`: Detener el turno actual y enviar el mensaje nuevo.

</div>

Por ejemplo, para interrumpir una respuesta en curso siempre que el usuario envíe un mensaje nuevo:

```tsx tab=React
<Chat chat={chat} queue="interrupt">
```

```vue tab=Vue
<Chat :chat queue="interrupt">
```

`send` se resuelve en `false` cuando un mensaje se descarta. Los turnos interrumpidos se detienen en el siguiente evento transmitido, aunque su proveedor de IA sigue cobrando los tokens ya generados.

Para permitir a los usuarios detener una respuesta manualmente, llame a `cancel`. Cualquier respuesta parcial ya transmitida permanece visible en pantalla.

Un chat web lee las actualizaciones del servidor solo mientras se ejecuta un turno, así que los mensajes enviados desde otra pestaña del navegador o dispositivo aparecen normalmente en el siguiente envío o recarga. Para obtener actualizaciones antes, llame a `sync` mediante una referencia en `Chat`, por ejemplo cuando llega un [evento de radiodifusión](/docs/{{version}}/broadcasting):

```tsx tab=React
import { Chat, type ChatPayload, type ChatRef } from "@laravel/converse-react";
import { useRef } from "react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    const conversation = useRef<ChatRef>(null);

    function onThreadChanged() {
        conversation.current?.sync();
    }

    return <Chat chat={chat} ref={conversation}>{/* ... */}</Chat>;
}
```

```vue tab=Vue
<script setup lang="ts">
import { Chat, type ChatPayload } from "@laravel/converse-vue";
import { useTemplateRef } from "vue";

defineProps<{ chat: ChatPayload }>();

const conversation = useTemplateRef("conversation");

function onThreadChanged() {
    conversation.value?.sync();
}
</script>

<template>
    <Chat ref="conversation" :chat>
        <!-- ... -->
    </Chat>
</template>
```

Converse despacha `WebTurnAccepted` y `WebTurnFinished` a medida que los turnos comienzan y terminan. Ambos eventos exponen `thread` y `owner`, así que puede radiodifundir un ping ligero en el canal privado del propietario sin enviar ninguna carga útil, dado que `sync` obtiene los eventos nuevos directamente del flujo del hilo:

```php
use App\Models\User;
use Illuminate\Support\Facades\Broadcast;
use Illuminate\Support\Facades\Event;
use Laravel\Converse\Events\WebTurnAccepted;
use Laravel\Converse\Events\WebTurnFinished;

Event::listen(function (WebTurnAccepted|WebTurnFinished $event) {
    $owner = $event->owner();

    if ($owner instanceof User) {
        Broadcast::private("App.Models.User.{$owner->id}")->as('ChatUpdated')->send();
    }
});
```

Escuche `.ChatUpdated` con Laravel Echo en su página y llame a `onThreadChanged`. Dado que `$event->owner()` devuelve `null` para invitados, este ejemplo solo radiodifunde a usuarios con sesión iniciada.

En `WebTurnAccepted`, `isFirstTurn()` devuelve `true` para el primer mensaje de un hilo completamente nuevo, lo que es útil cuando quiere actualizar una lista de barra lateral de conversaciones.

<a name="sending-files-from-the-browser"></a>
### Envío de archivos desde el navegador

El composer puede adjuntar archivos junto con un borrador de mensaje. Llame a `composer.addFiles` cuando el usuario elija o pegue archivos, a `composer.removeFile` para desadjuntar uno, y lea `composer.files` para representar los archivos adjuntos pendientes. Enviar el composer envía los archivos adjuntos con el borrador:

```tsx tab=React
<form
    onSubmit={(event) => {
        event.preventDefault();
        composer.submit();
    }}
>
    <input
        type="file"
        multiple
        accept={composer.accept}
        onChange={(event) => {
            composer.addFiles(event.target.files ?? []);
            event.target.value = "";
        }}
    />

    {composer.files.map((file, index) => (
        <button
            key={`${file.name}-${index}`}
            type="button"
            onClick={() => composer.removeFile(file)}
        >
            Remove {file.name}
        </button>
    ))}

    <input
        value={composer.draft}
        onChange={(event) => composer.setDraft(event.target.value)}
    />

    <button type="submit">Send</button>
</form>
```

```vue tab=Vue
<script setup lang="ts">
function pickedFiles(event: Event): File[] {
    const input = event.target as HTMLInputElement;
    const files = Array.from(input.files ?? []);

    input.value = "";

    return files;
}
</script>

<template>
    <form @submit.prevent="composer.submit()">
        <input
            type="file"
            multiple
            :accept="composer.accept"
            @change="composer.addFiles(pickedFiles($event))"
        />

        <button
            v-for="(file, index) in composer.files"
            :key="`${file.name}-${index}`"
            type="button"
            @click="composer.removeFile(file)"
        >
            Remove {{ file.name }}
        </button>

        <input v-model="composer.draft" />

        <button type="submit">Send</button>
    </form>
</template>
```

Borrar el campo de archivo tras cada selección permite al usuario elegir el mismo archivo de nuevo.

`composer.accept` proporciona los tipos MIME permitidos para el atributo `accept` del campo de archivo. El composer también valida los archivos frente a sus [límites de archivos adjuntos](#attachments) a medida que se añaden, para que los archivos no válidos se detecten antes de la subida, enumerando los archivos rechazados y sus motivos en `composer.rejectedFiles`:

```tsx tab=React
{composer.rejectedFiles.map(({ file, reason }, index) => (
    <p key={`${file.name}-${index}`}>
        {file.name}: {reason}
    </p>
))}
```

```vue tab=Vue
<p
    v-for="({ file, reason }, index) in composer.rejectedFiles"
    :key="`${file.name}-${index}`"
>
    {{ file.name }}: {{ reason }}
</p>
```

Dado que los navegadores infieren los tipos MIME solo a partir de los nombres de archivo, el composer permite que archivos de texto y archivos sin un tipo MIME informado pasen al servidor, donde Converse inspecciona el contenido de los archivos.

También puede pasar archivos directamente a `send`, y un mensaje puede contener archivos sin texto:

```ts
send("Here is the receipt.", { files: [file] });
```

Los archivos adjuntos aparecen de inmediato en el mensaje del usuario como partes `file`. Su propiedad `url` contiene una URL de objeto del navegador para los archivos recién enviados y una URL de descarga firmada para los archivos almacenados. Las URL firmadas solo son accesibles para el propietario del hilo y caducan al cabo de un día de forma predeterminada, o tras `url_ttl` segundos en el arreglo `attachments` de `config/converse.php`. Los navegadores muestran imágenes, audio y video en línea y descargan otros tipos de archivo.

Converse guarda las subidas del navegador en su disco de archivos adjuntos junto con los [archivos adjuntos de otras plataformas](#attachments). Los controladores los leen mediante `$message->attachments()`, y los [agentes](#ai-agents) los reciben como adjuntos de indicación. Dado que su trabajador de cola escribe cada archivo mientras su servidor web lo devuelve al navegador, configure [almacenamiento de objetos](#database-and-cache) como S3 cuando se ejecuten en servidores separados.

El servidor también aplica sus [límites de archivos adjuntos](#attachments), rechazando subidas no válidas con una respuesta `422`. `validationErrors` enumera errores por archivo en `files.0`, `files.1`, etc., y errores de toda la subida, como superar el número de archivos, en `files`. Dado que solo los mensajes normales pueden llevar archivos, adjuntar archivos a una [respuesta de aprobación](#approving-tools-in-the-browser) o un comando de barra inclinada también falla en la validación con una respuesta `422`.

El navegador envía los mensajes con archivos como solicitudes multipart. PHP descarta los archivos mayores que `upload_max_filesize`, mientras que `post_max_size` de PHP y el límite de cuerpo de su servidor web, como `client_max_body_size` de Nginx, rechazan las solicitudes sobredimensionadas con `413`. Asegúrese de que esos límites del servidor sean al menos tan grandes como el tamaño máximo de archivo y mensaje que permita en `config/converse.php`.

<a name="approving-tools-in-the-browser"></a>
### Aprobación de herramientas en el navegador

Cuando un agente se pausa para una [aprobación de herramienta](#tool-approvals), el estado de su mensaje pasa a `awaiting_approval` y `message.approvals` enumera cada llamada a herramienta en espera. Represente las aprobaciones pendientes en ese mensaje y conecte los botones **Approve** y **Reject** a `approve` y `reject`:

```tsx tab=React
<Chat chat={chat}>
    {({ messages, can, approve, reject, streaming }) =>
        messages.map((message) => (
            <article key={message.key}>
                <p>{message.content}</p>

                {can.approve &&
                    message.approvals.map((approval) => (
                        <div key={approval.id}>
                            <p>{approval.tool}</p>
                            {approval.reason && <p>{approval.reason}</p>}

                            <button disabled={streaming} onClick={() => approve(approval.id)}>
                                Approve
                            </button>

                            <button disabled={streaming} onClick={() => reject(approval.id)}>
                                Reject
                            </button>
                        </div>
                    ))}
            </article>
        ))
    }
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, can, approve, reject, streaming }">
    <article v-for="message in messages" :key="message.key">
        <p>{{ message.content }}</p>

        <template v-if="can.approve">
            <div v-for="approval in message.approvals" :key="approval.id">
                <p>{{ approval.tool }}</p>
                <p v-if="approval.reason">{{ approval.reason }}</p>

                <button :disabled="streaming" @click="approve(approval.id)">Approve</button>
                <button :disabled="streaming" @click="reject(approval.id)">Reject</button>
            </div>
        </template>
    </article>
</Chat>
```

Dado que los bots controladores nunca se pausan para una aprobación de herramienta, `can.approve` es `false` para los bots controladores.

El valor `pendingApprovals` del chat también expone las aprobaciones del mensaje en espera más reciente, así que puede representar una indicación de aprobación fuera de la transcripción, como encima del formulario de mensajes.

Cuando un turno se pausa en varias llamadas a herramienta a la vez, `approve` y `reject` recopilan cada decisión en `decisions` indexada por ID de aprobación y envían todas las decisiones juntas una vez que cada llamada a herramienta tiene una respuesta. Use `decisions` para mostrar qué elementos ya ha respondido el usuario:

```tsx tab=React
{decisions[approval.id] && <p>Waiting for the other approvals...</p>}
```

```vue tab=Vue
<p v-if="decisions[approval.id]">Waiting for the other approvals...</p>
```

Para enviar cada decisión en una sola llamada, pase un mapa de ID de aprobación a `respond`:

```ts
await respond({
    "call-1": { action: "approve" },
    "call-2": { action: "reject" },
});
```

Converse despacha `WebApprovalRequested` cuando un turno web se pausa para aprobación y `WebApprovalResolved` cuando el navegador envía sus decisiones. Ambos eventos exponen `thread` y `approvals`, y `WebApprovalResolved` proporciona `decisionFor` para inspeccionar la decisión de una aprobación concreta.

<a name="reacting-to-the-chat"></a>
### Reacción al chat

La devolución de llamada `onToolResult` en `Chat` se dispara en cuanto una llamada a herramienta devuelve su resultado. Cuando una herramienta de un agente modifica datos de la aplicación, use `onToolResult` para actualizar las props de Inertia afectadas:

```tsx tab=React
<Chat chat={chat} onToolResult={() => router.reload({ only: ["todos"] })}>
```

```vue tab=Vue
<Chat :chat :on-tool-result="() => router.reload({ only: ['todos'] })">
```

La devolución de llamada recibe la parte de la llamada a herramienta con `toolName`, `input`, `output`, `errorText` y `state`, que es `complete`, `error` o `denied`. Para las herramientas que requieren [aprobación](#approving-tools-in-the-browser), `onToolResult` se ejecuta después de que el usuario resuelva la aprobación.

La devolución de llamada `onFinish` recibe el mensaje del bot al final de cada turno. Dado que pausar para aprobación también termina el turno actual, `message.status` puede ser `awaiting_approval`:

```tsx tab=React
<Chat chat={chat} onFinish={(message) => console.log(message.content)}>
```

```vue tab=Vue
<Chat :chat :on-finish="(message) => console.log(message.content)">
```

Ambas devoluciones de llamada también se disparan para turnos enviados desde otra pestaña o dispositivo una vez que el chat los lee, como tras llamar a [`sync`](#sending-messages-from-the-browser). Si una pestaña se reconecta después de que esos eventos fueran [podados](#pruning-threads), el chat se pone al día desde la transcripción almacenada sin invocar ninguna de las dos devoluciones de llamada.

Para integraciones de nivel inferior, `onEvent` recibe cada evento AG-UI sin procesar a medida que llega.

<a name="handling-errors"></a>
### Gestión de errores

Cuando una solicitud falla, el mensaje del usuario permanece en pantalla y `error` contiene el mensaje de error. Llame a `retry` para reenviar la solicitud fallida o a `clearError` para descartarla. Dado que los bots controladores no reproducen turnos fallidos, compruebe `can.retry` antes de representar un botón de reintento:

```tsx tab=React
<Chat chat={chat}>
    {({ messages, composer, error, can, retry, clearError }) => (
        <>
            {/* ... */}

            {error && (
                <div>
                    <p>{error}</p>

                    {can.retry && <button onClick={() => retry()}>Retry</button>}

                    <button onClick={() => clearError()}>Dismiss</button>
                </div>
            )}
        </>
    )}
</Chat>
```

```vue tab=Vue
<Chat :chat v-slot="{ messages, composer, error, can, retry, clearError }">
    <!-- ... -->

    <div v-if="error">
        <p>{{ error }}</p>

        <button v-if="can.retry" @click="retry()">Retry</button>

        <button @click="clearError()">Dismiss</button>
    </div>
</Chat>
```

Junto con `error`, `errorCode` proporciona un código legible por máquina como `approval_mismatch` cuando un usuario responde a una aprobación que ya no está pendiente. Cuando el servidor rechaza una solicitud con `422`, como una subida que supera sus [límites de archivos adjuntos](#attachments), `validationErrors` contiene los errores indexados por nombre de campo. Llamar a `clearError` restablece los tres valores.

Para ejecutar efectos secundarios siempre que una solicitud falle, pase una devolución de llamada `onError` a `Chat`:

```tsx tab=React
<Chat chat={chat} onError={(error) => console.error(error)}>
```

```vue tab=Vue
<Chat :chat :on-error="(error) => console.error(error)">
```

<a name="identifying-web-users"></a>
### Identificación de usuarios web

De forma predeterminada, Converse asocia cada chat web con el usuario que inició sesión en el guard de autenticación predeterminado de su aplicación. Para usar otro guard, como un guard de panel de administración, establezca `guard` en la conexión `web` en `config/converse.php` y proteja la ruta de su página de chat con middleware coincidente como `auth:admin`:

```php
'guard' => 'admin',
```

Si un chat web debe limitarse a algo distinto del modelo `User`, como un `TeamMember`, registre una closure con `Converse::resolveUsersUsing` en el método `boot` de `AppServiceProvider`. La closure recibe la `Request` entrante y el nombre de la conexión web:

```php
use App\Models\TeamMember;
use Illuminate\Http\Request;
use Laravel\Converse\Facades\Converse;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Converse::resolveUsersUsing(function (Request $request, string $connection): ?TeamMember {
        return $request->user()?->currentTeamMember;
    });
}
```

Su resolutor debe devolver un modelo Eloquent o un objeto con una propiedad `id`, y debe devolver solo un participante como el que la solicitud actual está autorizada a chatear. Una vez registrado un resolutor, Converse ignora la opción `guard` de la conexión, así que lea el usuario desde el guard que necesite dentro de la closure, como `$request->user('admin')`.

Su resolutor también se ejecuta durante el [chat de terminal](#chatting-from-the-terminal) con `--user`. En ese caso, Converse pasa el nombre de la conexión de terminal y una solicitud cuyo método `user` devuelve el usuario cargado desde ese guard.

En la conexión `web`, el método `user` de cada evento del bot devuelve un `Laravel\Converse\User` construido desde la clave y el atributo `name` del modelo resuelto. Para personalizar esos campos, defina `toConverseUser` en su modelo `User` o en el modelo devuelto por su resolutor:

```php
use Laravel\Converse\User as ConverseUser;

/**
 * Get the Converse representation of the user.
 */
public function toConverseUser(): ConverseUser
{
    return new ConverseUser(
        id: (string) $this->getKey(),
        name: $this->name,
        username: $this->email,
    );
}
```

<a name="allowing-guests"></a>
### Permitir invitados

De forma predeterminada, Converse bloquea las solicitudes de chat web de visitantes que no han iniciado sesión. Para permitir invitados en la conexión `web`, establezca `guests` en `true` en `config/converse.php` o establezca `CONVERSE_WEB_GUESTS=true` en `.env`:

```php
'guests' => true,
```

Dado que los chats de invitados ejecutan su agente para cualquier visitante, Converse aplica automáticamente el [limitador de velocidad `converse-send`](#limiting-turns) a 10 turnos por minuto por sesión y 30 turnos por minuto por dirección IP. Puede ajustar esos límites en `converse-send` o reducir `concurrent_turns` en la conexión.

Elimine el middleware `auth` y `verified` de la ruta de su página de chat para que los invitados puedan cargar la página. Converse limita los hilos de cada invitado a su sesión, y el método `user` de cada evento del bot devuelve un usuario anónimo.

Para permitir invitados en un solo bot sin abrir toda la conexión, llame a `allowGuests` en `routes/bot.php`. Esto tiene precedencia sobre la opción `guests` de la conexión:

```php
use App\Ai\Agents\SalesAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('sales', SalesAgent::class)
    ->connection('web')
    ->allowGuests();
```

Pase `false` para bloquear invitados en un bot concreto aunque la conexión los permita:

```php
use App\Ai\Agents\BillingAgent;
use Laravel\Converse\Facades\Converse;

Converse::agent('billing', BillingAgent::class)
    ->connection('web')
    ->allowGuests(false);
```

Dado que cada conexión web registra rutas y opciones por separado, también puede definir una conexión `guest` dedicada con límites más estrictos, como menos turnos simultáneos, mientras los usuarios con sesión iniciada permanecen en `web`:

```php
'guest' => [
    'driver' => 'web',
    'middleware' => ['web'],
    'guests' => true,
    'concurrent_turns' => 1,
],
```

Registre su bot en ambas conexiones en `routes/bot.php` y pase `connection: 'guest'` a `Converse::chat` en páginas públicas:

```php
Converse::agent('sales', SalesAgent::class)
    ->connection('web', 'guest');
```

```php
'chat' => Converse::chat('sales', connection: 'guest'),
```

<a name="building-your-own-chat"></a>
### Creación de su propio chat

El componente `Chat` es la forma recomendada de representar el chat web. Por debajo, envuelve el hook `useChat` en React y el composable en Vue, que exponen el mismo estado y acciones del chat sin representar marcado. Llame a `useChat` directamente cuando quiera control total sobre la estructura de su componente, conectando usted mismo el composer y el [desplazamiento de la transcripción](#scrolling-the-transcript):

```tsx tab=React
import { useChat, type ChatPayload } from "@laravel/converse-react";

export default function ChatPage({ chat }: { chat: ChatPayload }) {
    const { messages, send, status } = useChat(chat);

    // ...
}
```

```vue tab=Vue
<script setup lang="ts">
import { useChat, type ChatPayload } from "@laravel/converse-vue";

const props = defineProps<{ chat: ChatPayload }>();

const { messages, send, status } = useChat(() => props.chat);
</script>
```

En Vue, pase la carga útil del chat como un getter para que las recargas parciales de Inertia y las páginas de mensajes más antiguas actualicen la transcripción de forma reactiva. Para explorar cada opción que acepta `useChat`, consulte el [README del paquete de React](https://github.com/laravel/converse/tree/1.x/packages/react#readme) o el [README del paquete de Vue](https://github.com/laravel/converse/tree/1.x/packages/vue#readme).

<a name="custom-drivers"></a>
## Drivers personalizados

Para integrar otra plataforma de chat, registre un driver personalizado con `Converse::extend` en el método `boot` de `AppServiceProvider`:

```php
use App\Bots\Drivers\DiscordDriver;
use Laravel\Converse\Facades\Converse;

/**
 * Inicializar los servicios de la aplicación
 */
public function boot(): void
{
    Converse::extend('discord', fn ($app, array $config) => new DiscordDriver($config));
}
```

Después configure una conexión con ese driver en `config/converse.php`:

```php
'connections' => [
    'discord' => [
        'driver' => 'discord',
        'bot_token' => env('DISCORD_BOT_TOKEN'),
    ],
],
```

Extienda `Laravel\Converse\Drivers\Driver` e implemente `events`, que convierte una carga útil de webhook entrante en eventos del bot, y `sendMessage`. Para aceptar webhooks, también implemente `ReceivesWebhooks` y verifique la autenticidad de la solicitud en `verify`:

```php
<?php

namespace App\Bots\Drivers;

use Illuminate\Http\Request;
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Contracts\Drivers\ReceivesWebhooks;
use Laravel\Converse\Drivers\Driver;
use Laravel\Converse\Markdown;
use Laravel\Converse\SentMessage;
use Laravel\Converse\Thread;

class DiscordDriver extends Driver implements ReceivesWebhooks
{
    /**
     * Determinar si el webhook entrante es auténtico
     */
    public function verify(Request $request): bool
    {
        // ...
    }

    /**
     * Convertir la carga útil del webhook en eventos de bot
     */
    public function events(array $payload): iterable
    {
        // ...
    }

    /**
     * Enviar un mensaje al hilo indicado
     */
    public function sendMessage(Thread $thread, Card|Markdown|string $content): SentMessage
    {
        // ...
    }
}
```

La configuración de conexión del driver está disponible en `$this->config`.

En `events`, produzca un evento del bot por cada mensaje entrante. Adjunte el ID de mensaje de la plataforma con `withId` y el ID de evento con `withEventId` para que Converse pueda deduplicar webhooks repetidos, y pase `isSelf: true` en `User` para los mensajes enviados por el propio bot para que Converse los ignore:

```php
use DateTimeImmutable;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

/**
 * Convert the webhook payload into bot events.
 */
public function events(array $payload): iterable
{
    $author = $payload['author'];

    yield Message::make(
        new Thread($this->connection(), $payload['channel_id']),
        $payload['content'],
        new User($author['id'], name: $author['username'], isSelf: $author['id'] === $this->config['bot_id']),
        new DateTimeImmutable($payload['timestamp']),
    )->withId($payload['id'])->withEventId($payload['event_id']);
}
```

Implemente las interfaces correspondientes en `Laravel\Converse\Contracts\Drivers` para cada función que admita su plataforma. Cada interfaz habilita su [capacidad](#capabilities) coincidente, como `SupportsEditMessages` habilitando `Capability::EditMessage`. Dos interfaces adicionales personalizan el comportamiento de webhooks y agentes:

<div class="content-list" markdown="1">

- `SupportsCreateInlineResponses`: Devolver una respuesta HTTP inmediata desde `createInlineResponse` para webhooks que requieran una, como un desafío de verificación de plataforma.
- `SuppliesAgentHistory`: Indicar a Converse que los agentes ya reciben su historial de mensajes en otro lugar, como desde conversaciones almacenadas, para que Converse no registre la herramienta `ListMessages`.

</div>

También puede implementar `ProvidesSetup` para que `php artisan converse:setup` pueda configurar su plataforma de forma interactiva. Su método `setup` recibe un asistente `Laravel\Converse\Setup` y puede usar [Laravel Prompts](/docs/{{version}}/prompts) para recopilar credenciales:

```php
use Laravel\Converse\Setup;

use function Laravel\Prompts\password;

/**
 * Connect the platform to the bot.
 */
public function setup(Setup $setup): void
{
    $token = password('Bot token', required: true);

    $setup->writeEnvironment([
        'bot_token' => $token,
        'webhook_secret' => $setup->webhookSecret(),
    ]);

    // Register $setup->webhookUrl() with the platform using $token...
}
```

`$setup->webhookUrl()` solicita la URL pública de su aplicación y devuelve la URL de webhook del bot. `$setup->webhookSecret()` devuelve el secreto configurado o genera uno aleatorio nuevo. `$setup->writeEnvironment()` escribe cada valor cambiado en `.env` usando el nombre de conexión y la clave, como `DISCORD_BOT_TOKEN`, y actualiza el arreglo de configuración en tiempo de ejecución, aunque la instancia actual del driver conserva su `$this->config` original.

<a name="pruning-threads"></a>
## Poda de hilos

Converse conserva los hilos y los eventos del chat web durante `CONVERSE_STORAGE_RETENTION` días, con 60 como valor predeterminado. Cualquier hilo sin una suscripción activa y sin actividad durante ese número de días pasa a ser elegible para poda junto con sus mensajes y archivos adjuntos almacenados. Converse no poda las conversaciones separadas almacenadas por el AI SDK.

Tanto `Thread` como `ThreadEvent` son [modelos Eloquent podables](/docs/{{version}}/eloquent#pruning-models). Dado que `model:prune` descubre modelos solo bajo `app/Models`, pase explícitamente los modelos de Converse cuando programe la poda en `routes/console.php`. Si su aplicación no usa [chat web](#web-chat), pase solo `Thread::class`:

```php
use Illuminate\Support\Facades\Schedule;
use Laravel\Converse\Models\Thread;
use Laravel\Converse\Models\ThreadEvent;

Schedule::command('model:prune', [
    '--model' => [ThreadEvent::class, Thread::class],
])->daily();
```

<a name="testing"></a>
## Pruebas

En su conjunto de pruebas, no querrá que los bots golpeen las API reales de Slack o Telegram. Llame a `Converse::fake()` para capturar los mensajes salientes en memoria, despache un evento entrante con `Converse::incoming()` y haga afirmaciones sobre el fake.

Dado que Converse persiste los mensajes entrantes en su base de datos y ejecuta turnos en su cola, use `RefreshDatabase` y el driver de cola `sync` en sus pruebas:

```php tab=Pest
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

test('the bot replies to a mention', function () {
    $fake = Converse::fake();

    Converse::incoming('deploy', Message::make(
        new Thread('slack', 'C0123456789'),
        'Hello @deploy',
        new User('U0000001', name: 'Jane'),
        now()->toDateTimeImmutable(),
    )->withMention());

    $fake->assertSent('Hello, Jane!');
});
```

```php tab=PHPUnit
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

public function test_the_bot_replies_to_a_mention(): void
{
    $fake = Converse::fake();

    Converse::incoming('deploy', Message::make(
        new Thread('slack', 'C0123456789'),
        'Hello @deploy',
        new User('U0000001', name: 'Jane'),
        now()->toDateTimeImmutable(),
    )->withMention());

    $fake->assertSent('Hello, Jane!');
}
```

El bot ya debe estar registrado en la conexión del evento. Las afirmaciones de cadena coinciden con cualquier mensaje registrado que contenga el texto dado, las tarjetas coinciden con su texto alternativo, los archivos adjuntos coinciden con su leyenda o nombre de archivo cuando no hay leyenda, y los mensajes efímeros se registran como mensajes enviados. El fake proporciona estas afirmaciones:

```php
use Laravel\Converse\Enums\Emoji;

// Assert a message was sent...
$fake->assertSent('Hello, Jane!');
$fake->assertSentCount(1);
$fake->assertNothingSent();

// Assert a message was edited or deleted...
$fake->assertEdited('approved');
$fake->assertDeleted();

// Afirmar que se agregó o eliminó una reacción
$fake->assertReactionAdded(Emoji::Eyes);
$fake->assertReactionRemoved(Emoji::Eyes);

// Afirmar que se envió un adjunto o un mensaje directo
$fake->assertAttachmentSent();
$fake->assertDirectMessageSent('slack', 'U0000001');

// Afirmar que se mostró un estado de indicador de escritura
$fake->assertStatus('Searching the docs...');

// Afirmar que se solicitó o resolvió una aprobación de herramienta
$fake->assertApprovalRequested();
$fake->assertApprovalRequested('SendMessage');
$fake->assertApprovalResolved(approved: true);
```

La mayoría de las afirmaciones también tienen equivalentes negados, incluidos `assertNotSent`, `assertNotEdited`, `assertNotDeleted`, `assertReactionNotAdded`, `assertAttachmentNotSent` y `assertNoApprovalRequested`.

Para afirmaciones más finas, pase una closure a `assertSent`, `assertNotSent`, `assertEdited`, `assertNotEdited`, `assertAttachmentSent`, `assertAttachmentNotSent` o `assertDirectMessageSent`. La closure recibe el contenido del mensaje, que puede ser una cadena, `Markdown` o `Card`, junto con el `Thread` destino:

```php
use Laravel\Converse\Cards\Card;
use Laravel\Converse\Thread;

$fake->assertSent(function (mixed $content, Thread $thread) {
    return $content instanceof Card && $thread->channel()->id() === 'C0123456789';
});
```

Para probar un bot de agente sin llamar a su proveedor de IA, [simule el agente](/docs/{{version}}/ai-sdk#testing-agents) antes de enviar el evento:

```php
use App\Ai\Agents\SupportAgent;
use Laravel\Converse\BotEvents\Message;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

SupportAgent::fake(['Hello, Jane!']);

$fake = Converse::fake();

Converse::incoming('support', Message::make(
    new Thread('slack', 'C0123456789'),
    'Hello @support',
    new User('U0000001', name: 'Jane'),
    now()->toDateTimeImmutable(),
)->withMention());

$fake->assertSent('Hello, Jane!');
```

Para probar un clic en botón, envíe un evento `Action` a un bot cuyo controlador implemente `HandlesActions`, como `SupportBot` del [ejemplo de agente y controlador combinados](#combining-agents-and-handlers):

```php
use Laravel\Converse\BotEvents\Action;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\Thread;
use Laravel\Converse\User;

Converse::incoming('support', new Action(
    new Thread('slack', 'C0123456789'),
    'approve-refund',
    new User('U0000001', name: 'Jane'),
    value: '1042',
    messageId: '1712345678.000100',
));

$fake->assertEdited('approved');
```

Cuando las herramientas de un agente buscan usuarios o descargan archivos adjuntos, rellene el fake con `withUsers` y `withAttachmentContents`. `withUsers` y `withChannels` también proporcionan los destinos `@user` y `#channel` resueltos por los [turnos programados](#scheduled-turns):

```php
use Laravel\Converse\Channel;
use Laravel\Converse\Facades\Converse;
use Laravel\Converse\User;

$fake = Converse::fake()
    ->withUsers(new User('U0000001', name: 'Jane', username: 'jane'))
    ->withChannels(new Channel('C0123456789', '#support'))
    ->withAttachmentContents('F0000001', 'Invoice contents');
```

<a name="testing-web-chats"></a>
### Pruebas de chats web

Dado que un [chat web](#web-chat) recibe mensajes mediante HTTP, pruébelo publicando en la ruta `web` del bot como un usuario autenticado y leyendo los mensajes resultantes desde `Converse::chat`:

```php tab=Pest
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

test('the assistant answers in the web chat', function () {
    Assistant::fake(['Hello, Jane!']);

    $this->actingAs(User::factory()->create());

    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'Hello']],
    ])->assertAccepted();

    $messages = collect(Converse::chat('assistant')->toArray()['messages']);

    expect($messages->firstWhere('role', 'assistant')['content'])->toBe('Hello, Jane!');
});
```

```php tab=PHPUnit
use App\Ai\Agents\Assistant;
use App\Models\User;
use Laravel\Converse\Facades\Converse;

public function test_the_assistant_answers_in_the_web_chat(): void
{
    Assistant::fake(['Hello, Jane!']);

    $this->actingAs(User::factory()->create());

    $this->postJson('/converse/assistant/web', [
        'messages' => [['id' => 'message-1', 'role' => 'user', 'content' => 'Hello']],
    ])->assertAccepted();

    $messages = collect(Converse::chat('assistant')->toArray()['messages']);

    $this->assertSame('Hello, Jane!', $messages->firstWhere('role', 'assistant')['content']);
}
```

Con el driver de cola `sync`, el turno termina antes de que la solicitud HTTP regrese.
