# Desarrollo asistido por IA

 - [Introducción](#introduction)
     - [¿Por qué Laravel para el desarrollo con IA?](#why-laravel-for-ai-development)
 - [Laravel Boost](#laravel-boost)
     - [Instalación](#installation)
     - [Herramientas disponibles](#available-tools)
     - [Guías de IA](#ai-guidelines)
     - [Agent Skills](#agent-skills)
     - [Búsqueda de documentación](#documentation-search)
     - [Integración de agentes](#agents-integration)

<a name="introduction"></a>
## Introducción

Laravel está en una posición única para ser el mejor framework para el desarrollo asistido por IA y por agentes. El auge de los agentes de codificación con IA como [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [OpenCode](https://opencode.ai), [Cursor](https://cursor.com) y [GitHub Copilot](https://github.com/features/copilot) ha transformado la forma en que los desarrolladores escriben código. Estas herramientas pueden generar características completas, depurar problemas complejos y refactorizar código a una velocidad sin precedentes, pero su eficacia depende en gran medida de qué tan bien entienden tu base de código.

<a name="why-laravel-for-ai-development"></a>
### ¿Por qué Laravel para el desarrollo con IA?

Las convenciones sólidas de Laravel y su estructura bien definida lo convierten en un framework ideal para el desarrollo asistido por IA. Cuando le pides a un agente de IA que agregue un controlador, sabe exactamente dónde colocarlo. Cuando necesitas una migración nueva, las convenciones de nombres y las ubicaciones de los archivos son predecibles. Esta consistencia elimina las conjeturas que suelen dificultar a las herramientas de IA en frameworks más flexibles.

Más allá de la organización de archivos, la sintaxis expresiva y la documentación completa de Laravel dan a los agentes de IA el contexto que necesitan para generar código preciso e idiomático. Características como las relaciones de Eloquent, las solicitudes de formulario y el middleware siguen patrones que los agentes pueden entender y replicar de forma fiable. El resultado es código generado por IA que parece haber sido escrito por un desarrollador de Laravel experimentado, y no concatenado a partir de fragmentos genéricos de PHP.

<a name="laravel-boost"></a>
## Laravel Boost

[Laravel Boost](https://github.com/laravel/boost) tiende un puente entre los agentes de codificación con IA y tu aplicación Laravel. Boost es un servidor MCP (Model Context Protocol) equipado con más de 15 herramientas especializadas que ofrecen a los agentes de IA una visión detallada de la estructura, la base de datos, las rutas y otros aspectos de tu aplicación. Cuando instalas Boost, tu agente de IA se transforma de un asistente de código de propósito general en un experto en Laravel que entiende tu aplicación específica.

Boost ofrece tres capacidades principales: un conjunto de herramientas MCP para inspeccionar e interactuar con tu aplicación, guías de IA componibles creadas específicamente para el ecosistema Laravel y una potente API de documentación que contiene más de 17.000 piezas de conocimiento específico de Laravel.

<a name="installation"></a>
### Instalación

Boost puede instalarse en aplicaciones Laravel 10, 11, 12 y 13 que ejecuten PHP 8.1 o superior. Para empezar, instala Boost como dependencia de desarrollo:

```shell
composer require laravel/boost --dev
```

Una vez instalado, ejecuta el instalador interactivo:

```shell
php artisan boost:install
```

El instalador detectará automáticamente tu IDE y tus agentes de IA, lo que te permitirá seleccionar las integraciones que tengan sentido para tu proyecto. Boost generará los archivos de configuración necesarios, como `.mcp.json` para editores compatibles con MCP y archivos de guías para el contexto de IA.

> [!NOTE]
> Los archivos de configuración generados como `.mcp.json`, `CLAUDE.md` y `boost.json` pueden añadirse de forma segura a tu `.gitignore` si prefieres que cada desarrollador configure su propio entorno.

<a name="available-tools"></a>
### Herramientas disponibles

Boost expone un conjunto completo de herramientas a los agentes de IA a través del Model Context Protocol. Estas herramientas permiten a los agentes comprender a fondo tu aplicación Laravel e interactuar con ella:

<div class="content-list" markdown="1">

- **Inspección de la aplicación** - Consulta tus versiones de PHP y Laravel, enumera los paquetes instalados e inspecciona la configuración y las variables de entorno de tu aplicación.
- **Herramientas de base de datos** - Inspecciona el esquema de tu base de datos, ejecuta consultas de solo lectura y entiende la estructura de tus datos sin salir de la conversación.
- **Inspección de rutas** - Enumera todas las rutas registradas con su middleware, controladores y parámetros.
- **Comandos Artisan** - Descubre los comandos de Artisan disponibles y sus argumentos, lo que permite a los agentes sugerir y ejecutar los comandos adecuados para tu tarea.
- **Análisis de registros** - Lee y analiza los archivos de registro de tu aplicación para ayudar a depurar problemas.
- **Registros del navegador** - Accede a los registros y errores de la consola del navegador al desarrollar con las herramientas de frontend de Laravel.
- **Integración con Tinker** - Ejecuta código PHP en el contexto de tu aplicación mediante Laravel Tinker, lo que permite a los agentes probar hipótesis y verificar el comportamiento.
- **Búsqueda de documentación** - Busca en la documentación del ecosistema Laravel con resultados adaptados a tus versiones de paquetes instaladas.

</div>

<a name="ai-guidelines"></a>
### Guías de IA

Boost incluye un conjunto completo de guías de IA creadas específicamente para el ecosistema Laravel. Estas guías enseñan a los agentes de IA a escribir código Laravel idiomático, seguir las convenciones del framework y evitar errores comunes. Las guías son componibles y tienen en cuenta la versión, por lo que los agentes reciben instrucciones adecuadas para las versiones exactas de los paquetes que utilizas.

Las guías están disponibles para Laravel mismo y para más de 16 paquetes del ecosistema Laravel, incluidos:

<div class="content-list" markdown="1">

- Livewire (2.x, 3.x y 4.x)
- Inertia.js (React, Svelte y variantes de Vue)
- Tailwind CSS (3.x y 4.x)
- Filament (3.x y 4.x)
- PHPUnit
- Pest PHP
- Laravel Pint
- Y muchos más

</div>

Cuando ejecutas `boost:install`, Boost detecta automáticamente qué paquetes utiliza tu aplicación y ensambla las guías pertinentes en los archivos de contexto de IA de tu proyecto.

<a name="agent-skills"></a>
### Agent Skills

[Agent Skills](https://agentskills.io/home) son módulos de conocimiento ligeros y específicos que los agentes pueden activar bajo demanda al trabajar en dominios concretos. A diferencia de las guías, que se cargan por adelantado, las habilidades permiten cargar patrones detallados y prácticas recomendadas solo cuando son relevantes, lo que reduce la sobrecarga de contexto y mejora la relevancia del código generado por IA.

Las habilidades están disponibles para paquetes populares de Laravel como Livewire, Inertia, Tailwind CSS, Pest y más. Cuando ejecutas `boost:install` y seleccionas las habilidades como una característica, estas se instalan automáticamente en función de los paquetes detectados en tu `composer.json`.

<a name="documentation-search"></a>
### Búsqueda de documentación

Boost incluye una potente API de documentación que da a los agentes de IA acceso a más de 17.000 piezas de documentación del ecosistema Laravel. A diferencia de las búsquedas web genéricas, esta documentación está indexada, vectorizada y filtrada para coincidir exactamente con tus versiones de paquetes.

Cuando un agente necesita entender cómo funciona una característica, puede buscar en la API de documentación de Boost y recibir información precisa y específica de la versión. Esto elimina el problema común de que los agentes de IA sugieran métodos obsoletos o sintaxis de versiones anteriores del framework.

<a name="agents-integration"></a>
### Integración de agentes

Boost se integra con IDE populares y herramientas de IA que admiten el Model Context Protocol. Para obtener instrucciones detalladas de configuración de Cursor, Claude Code, Codex, Gemini CLI, GitHub Copilot y Junie, consulta la sección [Configura tus agentes](/docs/{{version}}/boost#set-up-your-agents) de la documentación de Boost.
