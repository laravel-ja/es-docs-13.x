# IA: Primeros pasos

- [Introducción](#ai-introduction)
- [Agregar IA a una aplicación existente](#adding-ai-to-an-existing-application)
- [Crear un nuevo agente](#building-a-new-agent)

<a name="ai-introduction"></a>
## Introducción

Laravel ofrece paquetes propios para incorporar IA en sus aplicaciones, ya sea que agregue una única funcionalidad de IA a una aplicación existente o construya un agente independiente desde cero. Cada paquete se encarga de una parte del trabajo, y puede utilizarlos por separado o en conjunto:

<div class="content-list" markdown="1">

- [Laravel AI SDK](/docs/{{version}}/ai-sdk) proporciona una API unificada para proveedores de IA como OpenAI, Anthropic y Gemini. Utilícela para crear agentes y sus herramientas, generar imágenes, transcribir audio, crear embeddings y mucho más.
- [Laravel Converse](/docs/{{version}}/converse) conecta sus agentes con Slack, Telegram, GitHub, Microsoft Teams y el chat web en las páginas propias de su aplicación.
- [Laravel MCP](/docs/{{version}}/mcp) permite que clientes de IA como ChatGPT y Claude interactúen con su aplicación, y permite que sus agentes invoquen herramientas en servidores MCP externos.
- [Laravel Boost](/docs/{{version}}/boost) proporciona a agentes de codificación como Claude Code y Cursor las directrices, la documentación y las herramientas de Laravel para que escriban código de Laravel preciso.

</div>

El punto de partida depende de si está agregando IA a una aplicación existente o creando un nuevo agente.

<a name="adding-ai-to-an-existing-application"></a>
## Agregar IA a una aplicación existente

Comience con el [AI SDK](/docs/{{version}}/ai-sdk) cuando desee agregar IA a una aplicación existente de Laravel. Le proporciona todo lo necesario para llamar a modelos desde su código PHP, ya sea que esté resumiendo documentos, clasificando tickets de soporte o respondiendo preguntas con sus propios datos.

Cuando desee que los usuarios conversen con sus agentes en Slack, Telegram, GitHub, Microsoft Teams o en un widget de chat en sus propias páginas, agregue [Laravel Converse](/docs/{{version}}/converse). Converse es opcional, por lo que puede instalarlo siempre que necesite integraciones de chat.

Para permitir que clientes de IA como ChatGPT y Claude lean los datos de su aplicación o realicen acciones en nombre de sus usuarios, agregue [Laravel MCP](/docs/{{version}}/mcp). Le permite exponer partes de su aplicación como herramientas, recursos e indicaciones que los clientes MCP pueden invocar. También funciona en la dirección contraria: sus agentes pueden [conectarse a servidores MCP externos](/docs/{{version}}/mcp#client), como GitHub o Linear, y utilizar las herramientas que proporcionan esos servidores.

<a name="building-a-new-agent"></a>
## Crear un nuevo agente

Si está creando un nuevo agente, comience con [Agent Kit](/docs/{{version}}/agent-kit). Agent Kit es un kit de inicio de Laravel que incluye el AI SDK, Converse, Laravel MCP y Laravel Boost instalados y configurados en conjunto. La memoria de la conversación, el enrutamiento de webhooks y el procesamiento en cola ya están configurados, por lo que puede crear una aplicación con un solo comando y comenzar a escribir su agente de inmediato.

Agent Kit no incluye un frontend web ni autenticación de usuario. Si desea que los usuarios conversen con su agente en las páginas propias de su aplicación, comience desde uno de los [kits de inicio](/docs/{{version}}/starter-kits) completos de Laravel y agregue en su lugar el AI SDK y Converse.
