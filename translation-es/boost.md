# Laravel Boost

- [Introducción](#introduction)
- [Instalación](#installation)
    - [Configuración de tus agentes](#set-up-your-agents)
    - [Mantener actualizados los recursos de Boost](#keeping-boost-resources-updated)
- [Servidor MCP](#mcp-server)
    - [Herramientas MCP disponibles](#available-mcp-tools)
    - [Registro manual del servidor MCP](#manually-registering-the-mcp-server)
- [Guías de IA](#ai-guidelines)
    - [Guías de IA disponibles](#available-ai-guidelines)
    - [Agregar guías de IA personalizadas](#adding-custom-ai-guidelines)
    - [Reemplazar las guías de IA de Boost](#overriding-boost-ai-guidelines)
    - [Guías de IA de paquetes de terceros](#third-party-package-ai-guidelines)
- [Habilidades de agente](#agent-skills)
    - [Habilidades disponibles](#available-skills)
    - [Habilidades personalizadas](#custom-skills)
    - [Reemplazar habilidades](#overriding-skills)
    - [Habilidades de paquetes de terceros](#third-party-package-skills)
- [Guías frente a habilidades](#guidelines-vs-skills)
- [Reglas del proyecto](#project-rules)
    - [Registrar reglas](#recording-rules)
    - [Inferir las convenciones de tu aplicación](#inferring-your-applications-conventions)
    - [Deshabilitar las reglas del proyecto](#disabling-project-rules)
- [API de documentación](#documentation-api)
- [Extender Boost](#extending-boost)
    - [Agregar compatibilidad con otros IDE / agentes de IA](#adding-support-for-other-ides-ai-agents)

<a name="introduction"></a>
## Introducción

Laravel Boost acelera el desarrollo asistido por IA al proporcionar las guías esenciales y las habilidades de agente que ayudan a los agentes de IA a escribir aplicaciones de Laravel de alta calidad que cumplen las prácticas recomendadas de Laravel.

Boost también proporciona una potente API de documentación del ecosistema de Laravel que combina una herramienta MCP integrada con una amplia base de conocimiento con más de 17,000 fragmentos de información específica de Laravel, todo ello mejorado con capacidades de búsqueda semántica mediante embeddings para obtener resultados precisos y con reconocimiento del contexto. Boost instruye a agentes de IA como Claude Code y Cursor para que utilicen esta API con el fin de conocer las funciones más recientes de Laravel y las prácticas recomendadas.

<a name="installation"></a>
## Instalación

Laravel Boost se puede instalar mediante Composer:

```shell
composer require laravel/boost --dev
```

A continuación, instala el servidor MCP y las guías de codificación:

```shell
php artisan boost:install
```

El comando `boost:install` generará los archivos de guías y habilidades de agente correspondientes para los agentes de codificación que seleccionaste durante el proceso de instalación. Si ya existe un archivo de guía como `CLAUDE.md` o `AGENTS.md`, Boost solo reemplaza el contenido dentro de su bloque `<laravel-boost-guidelines>`, por lo que todo lo que hayas escrito fuera de ese bloque se conserva.

Una vez instalado Laravel Boost, ya estás listo para empezar a codificar con Cursor, Claude Code o el agente de IA que prefieras.

> [!NOTE]
> Siéntete libre de agregar el archivo de configuración MCP generado (`.mcp.json`), los archivos de guía (`CLAUDE.md`, `AGENTS.md`, `junie/`, etc.), y el archivo de configuración `boost.json` al `.gitignore` de tu aplicación, ya que estos archivos se regeneran automáticamente al ejecutar `boost:install` y `boost:update`.

<a name="set-up-your-agents"></a>
### Configuración de tus agentes

```text tab=Cursor
1. Open the command palette (`Cmd+Shift+P` or `Ctrl+Shift+P`)
2. Press `enter` on "/open MCP Settings"
3. Turn the toggle on for `laravel-boost`
```

```text tab=Claude Code
Claude Code support is typically enabled automatically. If you find it isn't, open a shell in the project's directory and run the following command:

claude mcp add -s local -t stdio laravel-boost php artisan boost:mcp
```

```text tab=Codex
Codex support is typically enabled automatically. If you find it isn't, open a shell in the project's directory and run the following command:

codex mcp add laravel-boost -- php "artisan" "boost:mcp"
```

```text tab=GitHub Copilot (VS Code)
1. Open the command palette (`Cmd+Shift+P` or `Ctrl+Shift+P`)
2. Press `enter` on "MCP: List Servers"
3. Arrow to `laravel-boost` and press `enter`
4. Choose "Start server"
```

```text tab=Junie
1. Press `shift` twice to open the command palette
2. Search "MCP Settings" and press `enter`
3. Check the box next to `laravel-boost`
4. Click "Apply" at the bottom right
```

<a name="keeping-boost-resources-updated"></a>
### Mantener actualizados los recursos de Boost

Es posible que quieras actualizar periódicamente tus recursos locales de Boost (guías de IA y habilidades) para asegurarte de que reflejan las versiones más recientes de los paquetes del ecosistema de Laravel que tienes instalados. Para ello, puedes utilizar el comando de Artisan `boost:update`.

```shell
php artisan boost:update
```

También puedes automatizar este proceso agregándolo a tus scripts "post-update-cmd" de Composer:

```json
{
  "scripts": {
    "post-update-cmd": [
      "@php artisan boost:update --ansi"
    ]
  }
}
```

De forma predeterminada, el comando `boost:update` también examinará tu aplicación en busca de paquetes recién instalados y te ofrecerá publicar sus guías y habilidades correspondientes. Esta pregunta se omite cuando el comando se ejecuta de forma no interactiva, por ejemplo, desde un script de Composer. Si quieres que Boost actualice únicamente los recursos de Boost existentes ya publicados dentro de tu aplicación, puedes usar la opción `--no-discover`:

```shell
php artisan boost:update --no-discover
```

<a name="mcp-server"></a>
## Servidor MCP

Laravel Boost proporciona un servidor MCP (Model Context Protocol) que expone herramientas para que los agentes de IA interactúen con tu aplicación de Laravel. Estas herramientas permiten a los agentes inspeccionar la estructura de tu aplicación, consultar la base de datos, ejecutar código y más.

<a name="available-mcp-tools"></a>
### Herramientas MCP disponibles

<div class="overflow-auto">

| Nombre                 | Notas                                                                                                       |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| Información de la aplicación     | Leer las versiones de PHP y Laravel, el motor de base de datos, la lista de paquetes del ecosistema con sus versiones y los modelos de Eloquent |
| Registros del navegador         | Leer registros y errores del navegador                                                                       |
| Conexiones de base de datos | Inspeccionar las conexiones de base de datos disponibles, incluida la conexión predeterminada                                    |
| Consulta de base de datos       | Ejecutar una consulta en la base de datos                                                                        |
| Esquema de la base de datos      | Leer el esquema de la base de datos                                                                                    |
| Obtener URL absoluta     | Convertir URI de rutas relativas en absolutas para que los agentes generen URL válidas                                        |
| Último error           | Leer el último error de los archivos de registro de la aplicación                                                        |
| Leer entradas del registro     | Leer las últimas N entradas del registro                                                                                 |
| Registrar regla          | Registrar una [regla del proyecto](#project-rules) duradera en `.ai/rules` para que los agentes futuros la hereden                |
| Buscar documentación          | Consultar el servicio de API de documentación alojado de Laravel para recuperar documentación según los paquetes instalados    |

</div>

<a name="manually-registering-the-mcp-server"></a>
### Registro manual del servidor MCP

A veces puede que necesites registrar manualmente el servidor MCP de Laravel Boost en el editor que prefieras. Debes registrar el servidor MCP con los siguientes datos:

<table>
<tr><td><strong>Command</strong></td><td><code>php</code></td></tr>
<tr><td><strong>Args</strong></td><td><code>artisan boost:mcp</code></td></tr>
</table>

Ejemplo de JSON:

```json
{
    "mcpServers": {
        "laravel-boost": {
            "command": "php",
            "args": ["artisan", "boost:mcp"]
        }
    }
}
```

<a name="ai-guidelines"></a>
## Guías de IA

Las guías de IA son archivos de instrucciones combinables que se cargan por anticipado para proporcionar a los agentes de IA el contexto esencial sobre los paquetes del ecosistema de Laravel. Estas guías contienen convenciones principales, prácticas recomendadas y patrones específicos del framework que ayudan a los agentes a generar código coherente y de alta calidad.

<a name="available-ai-guidelines"></a>
### Guías de IA disponibles

Laravel Boost incluye guías de IA para los siguientes paquetes y frameworks. Las guías `core` proporcionan consejos genéricos y generalizados a la IA para el paquete indicado, aplicables a todas las versiones.

<div class="overflow-auto">

| Paquete           | Versiones compatibles     |
| ----------------- | ---------------------- |
| Core & Boost      | core                   |
| Laravel Framework | core, 10.x, 11.x, 12.x, 13.x |
| Livewire          | core, 2.x, 3.x, 4.x    |
| Flux UI           | core, free, pro        |
| Folio             | core                   |
| Herd              | core                   |
| Inertia Laravel   | core, 1.x, 2.x, 3.x    |
| Inertia React     | core, 1.x, 2.x, 3.x    |
| Inertia Vue       | core, 1.x, 2.x, 3.x    |
| Inertia Svelte    | core, 1.x, 2.x, 3.x    |
| MCP               | core                   |
| Pennant           | core                   |
| Pest              | core, 3.x, 4.x         |
| PHPUnit           | core                   |
| Pint              | core                   |
| Sail              | core                   |
| Tailwind CSS      | core, 3.x, 4.x         |
| Livewire Volt     | core                   |
| Wayfinder         | core                   |
| Aplicación de pruebas     | condicional            |

</div>

> **Nota:** Para mantener tus guías de IA actualizadas, consulta la sección [Mantener actualizados los recursos de Boost](#keeping-boost-resources-updated).

<a name="adding-custom-ai-guidelines"></a>
### Agregar guías de IA personalizadas

Para ampliar Laravel Boost con tus propias guías de IA personalizadas, agrega archivos `.blade.php` o `.md` al directorio `.ai/guidelines/*` de tu aplicación. Estos archivos se incluirán automáticamente con las guías de Laravel Boost cuando ejecutes `boost:install`.

<a name="overriding-boost-ai-guidelines"></a>
### Reemplazar las guías de IA de Boost

Puedes reemplazar las guías de IA integradas de Boost creando tus propias guías personalizadas con rutas de archivo coincidentes. Cuando creas una guía personalizada que coincide con la ruta de una guía existente de Boost, Boost utilizará tu versión personalizada en lugar de la integrada.

Por ejemplo, para reemplazar las guías "Inertia React v2 Form Guidance" de Boost, crea un archivo en `.ai/guidelines/inertia-react/2/forms.blade.php`. Cuando ejecutes `boost:install`, Boost incluirá tu guía personalizada en lugar de la predeterminada.

<a name="third-party-package-ai-guidelines"></a>
### Guías de IA de paquetes de terceros

Si mantienes un paquete de terceros y quieres que Boost incluya guías de IA para él, puedes hacerlo agregando un archivo `resources/boost/guidelines/core.blade.php` a tu paquete. Cuando los usuarios de tu paquete ejecuten `php artisan boost:install`, Boost cargará automáticamente tus guías.

Las guías de IA deben proporcionar una breve descripción de lo que hace tu paquete, describir cualquier estructura de archivos o convenciones necesarias y explicar cómo crear o utilizar sus funciones principales (con comandos de ejemplo o fragmentos de código). Mantenlas concisas, accionables y centradas en las prácticas recomendadas para que la IA pueda generar código correcto para tus usuarios. He aquí un ejemplo:

```markdown
## Package Name

This package provides [brief description of functionality].

### Features

- Feature 1: [clear & short description].
- Feature 2: [clear & short description]. Example usage:

@verbatim
<code-snippet name="How to use Feature 2" lang="php">
$result = PackageName::featureTwo($param1, $param2);
</code-snippet>
@endverbatim
```

<a name="agent-skills"></a>
## Habilidades de agente

Las [Habilidades de agente](https://agentskills.io/home) son módulos de conocimiento ligeros y específicos que los agentes pueden activar bajo demanda cuando trabajan en dominios concretos. A diferencia de las guías, que se cargan por anticipado, las habilidades permiten cargar patrones detallados y prácticas recomendadas solo cuando son relevantes, lo que reduce la sobrecarga de contexto y mejora la relevancia del código generado por IA.

Cuando ejecutes `boost:install` y selecciones las habilidades como función, las habilidades se instalarán automáticamente en función de los paquetes detectados en tu `composer.json`. Por ejemplo, si tu proyecto incluye `livewire/livewire`, la habilidad `livewire-development` se instalará automáticamente. Las habilidades incluidas con Boost, como `infer-conventions`, se instalan independientemente de los paquetes que tengas.

<a name="available-skills"></a>
### Habilidades disponibles

<div class="overflow-auto">

| Habilidad                      | Paquete        |
| -------------------------- | -------------- |
| fluxui-development         | Flux UI        |
| folio-routing              | Folio          |
| infer-conventions          | Boost          |
| inertia-react-development  | Inertia React  |
| inertia-svelte-development | Inertia Svelte |
| inertia-vue-development    | Inertia Vue    |
| livewire-development       | Livewire       |
| mcp-development            | MCP            |
| pennant-development        | Pennant        |
| pest-testing               | Pest           |
| tailwindcss-development    | Tailwind CSS   |
| volt-development           | Volt           |
| wayfinder-development      | Wayfinder      |

</div>

> **Nota:** Para mantener tus habilidades actualizadas, consulta la sección [Mantener actualizados los recursos de Boost](#keeping-boost-resources-updated).

<a name="custom-skills"></a>
### Habilidades personalizadas

Para crear tus propias habilidades personalizadas, agrega un archivo `SKILL.md` al directorio `.ai/skills/{skill-name}/` de tu aplicación. Cuando ejecutes `boost:update`, tus habilidades personalizadas se instalarán junto con las habilidades integradas de Boost.

Por ejemplo, para crear una habilidad personalizada para la lógica de dominio de tu aplicación:

```
.ai/skills/creating-invoices/SKILL.md
```

<a name="overriding-skills"></a>
### Reemplazar habilidades

Puedes reemplazar las habilidades integradas de Boost creando tus propias habilidades personalizadas con nombres coincidentes. Cuando creas una habilidad personalizada que coincide con el nombre de una habilidad existente de Boost, Boost utilizará tu versión personalizada en lugar de la integrada.

Por ejemplo, para reemplazar la habilidad `livewire-development` de Boost, crea un archivo en `.ai/skills/livewire-development/SKILL.md`. Cuando ejecutes `boost:update`, Boost incluirá tu habilidad personalizada en lugar de la predeterminada.

<a name="third-party-package-skills"></a>
### Habilidades de paquetes de terceros

Si mantienes un paquete de terceros y quieres que Boost incluya habilidades para él, puedes hacerlo agregando un archivo `resources/boost/skills/{skill-name}/SKILL.md` a tu paquete. Cuando los usuarios de tu paquete ejecuten `php artisan boost:install`, Boost instalará automáticamente tus habilidades según la preferencia del usuario.

Las habilidades de Boost admiten el [formato Agent Skills](https://agentskills.io/what-are-skills) y deben estructurarse como una carpeta que contiene un archivo `SKILL.md` con frontmatter YAML e instrucciones en Markdown. El archivo `SKILL.md` debe incluir el frontmatter obligatorio (`name` y `description`) y puede incluir opcionalmente scripts, plantillas y materiales de referencia.

Las habilidades deben describir cualquier estructura de archivos o convenciones necesarias y explicar cómo crear o utilizar sus funciones principales (con comandos de ejemplo o fragmentos de código). Mantenlas concisas, accionables y centradas en las prácticas recomendadas para que la IA pueda generar código correcto para tus usuarios:

```markdown
---
name: package-name-development
description: Build and work with PackageName features, including components and workflows.
---

# Package Name Development

## When to use this skill
Use this skill when working with PackageName features...

## Features

- Feature 1: [clear & short description].
- Feature 2: [clear & short description]. Example usage:

$result = PackageName::featureTwo($param1, $param2);
```

<a name="guidelines-vs-skills"></a>
## Guías frente a habilidades

Laravel Boost proporciona dos formas distintas de dar contexto a los agentes de IA sobre tu aplicación: **guías** y **habilidades**.

Las **guías** se cargan por anticipado cuando el agente de IA se inicia, y proporcionan el contexto esencial sobre las convenciones y prácticas recomendadas de Laravel que se aplican de forma general a todo tu código.

Las **habilidades** se activan bajo demanda cuando se trabaja en tareas concretas y contienen patrones detallados para dominios particulares (como componentes de Livewire o pruebas de Pest). Cargar las habilidades solo cuando son relevantes reduce la sobrecarga de contexto y mejora la calidad del código.

<div class="overflow-auto">

| Aspecto      | Guías                        | Habilidades                           |
| ----------- | --------------------------------- | -------------------------------- |
| **Carga**  | Por anticipado, siempre presente           | Bajo demanda, cuando es relevante         |
| **Alcance**   | Amplio, fundamental               | Concentrado, específico por tarea           |
| **Propósito** | Convenciones principales y prácticas recomendadas | Patrones de implementación detallados |

</div>

Tanto las guías como las habilidades describen el ecosistema de Laravel. Para capturar las convenciones de tu propia aplicación, debes utilizar las [reglas del proyecto](#project-rules).

<a name="project-rules"></a>
## Reglas del proyecto

Aunque las guías y las habilidades enseñan a los agentes cómo escribir Laravel, las reglas del proyecto les enseñan cómo escribir tu aplicación. Una regla es cualquier cosa que tendrías que volver a explicar en cada sesión nueva:

<div class="content-list" markdown="1">

- Decisiones tomadas a lo largo del camino por ti, tus agentes o tus compañeros de equipo.
- Guías de estilo y preferencias que es difícil conseguir que un agente siga.
- Trampas y restricciones que no se pueden inferir del código circundante.

</div>

Las reglas se almacenan como archivos Markdown dentro del directorio `.ai/rules` de tu aplicación y deben incluirse en el control de versiones. A diferencia de la memoria propia de un agente, que es personal y está limitada a la sesión, tus reglas se comparten con tu equipo y con cada agente que trabaje en tu aplicación.

Cada archivo de reglas declara los globs de archivos a los que se aplica dentro de su frontmatter:

```markdown
---
paths:
  - app/Http/Controllers/**
---

# Http Controllers

## Extend BaseController for tenant scoping

All controllers must extend `App\Http\Controllers\BaseController`, which applies the
current tenant's query scope. Extending Laravel's base controller directly will leak
data across tenants.
```

Además, Boost mantiene un archivo `.ai/rules/index.md` que asigna globs a sus archivos de reglas. Se instruye a los agentes para que consulten este índice antes de planificar o editar cualquier archivo, de modo que una regla solo se cargue cuando es relevante:

```markdown
# Project Rules Index

Before planning or editing, find the row whose globs match the file's path and read that rule file.

| Applies to | Rule file |
| --- | --- |
| app/Http/Controllers/** | .ai/rules/controllers.md |
| app/Models/** | .ai/rules/models.md |
```

> [!NOTE]
> A diferencia de `.mcp.json` y los archivos de guía generados, el directorio `.ai/rules` debe incluirse en el control de versiones para que tus reglas se compartan con tu equipo.

<a name="recording-rules"></a>
### Registrar reglas

Para registrar una regla, simplemente puedes pedirle a tu agente que la recuerde:

```text
Remember that all money values are stored as integer cents, never as floats.
```

El agente invocará la herramienta MCP `record-rule` de Boost con un `glob`, un `title` breve y una `note`. Boost archivará entonces la regla en el área coincidente, creando el archivo de reglas si es necesario, y actualizará el índice.

Siempre debes registrar las reglas utilizando la herramienta `record-rule` en lugar de crear archivos de reglas manualmente. Boost regenera `.ai/rules/index.md` como parte del registro de una regla, y los agentes dependen de ese índice para descubrir qué reglas se aplican al archivo en el que están trabajando. Un archivo de reglas agregado manualmente no se descubrirá hasta que el índice se regenere la próxima vez.

<a name="inferring-your-applications-conventions"></a>
### Inferir las convenciones de tu aplicación

Registrar reglas de una en una funciona bien en adelante; sin embargo, una aplicación existente ya contiene años de convenciones. La habilidad `infer-conventions` pondrá en marcha tus reglas a partir del código que ya hayas escrito. Para empezar, pide a tu agente que utilice la habilidad:

```text
Use the infer-conventions skill
```

La habilidad examinará tu aplicación a través de una lista de comprobación de dimensiones de convenciones de Laravel, incluidas validación, controladores, autorización, modelos, arquitectura, pruebas, frontend, base de datos y consola, seguida de una pasada abierta para patrones como clases base, traits compartidos y estructuras de módulos.

La habilidad documenta lo que tu código hace realmente, en lugar de lo que debería hacer. Registra solo convenciones bien respaldadas y no predeterminadas, omite los valores predeterminados del framework y cualquier cosa que Pint o Rector ya apliquen, e informa de patrones realmente mixtos en lugar de registrarlos. Antes de escribir cualquier regla, la habilidad presentará cada convención descubierta, junto con su evidencia de respaldo, para tu aprobación. Si quieres que la habilidad registre todas las convenciones descubiertas sin confirmación, puedes decirle "yolo".

<a name="disabling-project-rules"></a>
### Deshabilitar las reglas del proyecto

Las reglas del proyecto están habilitadas de forma predeterminada. Para deshabilitarlas por completo, define la siguiente variable de entorno. Esto elimina la herramienta MCP `record-rule` e impide que Boost administre el directorio `.ai/rules`:

```ini
BOOST_RULES_ENABLED=false
```

<a name="documentation-api"></a>
## API de documentación

Laravel Boost incluye una API de documentación que proporciona a los agentes de IA acceso a una amplia base de conocimiento con más de 17,000 fragmentos de información específica de Laravel. La API utiliza búsqueda semántica con embeddings para ofrecer resultados precisos y con reconocimiento del contexto.

La herramienta MCP `Search Docs` permite a los agentes consultar el servicio de API de documentación alojado de Laravel para recuperar documentación según tus paquetes instalados. Las guías de IA y las habilidades de Boost instruirán automáticamente a tu agente de codificación para que utilice esta API.

<div class="overflow-auto">

| Paquete           | Versiones compatibles |
| ----------------- | ------------------ |
| Laravel Framework | 10.x, 11.x, 12.x, 13.x |
| Filament          | 2.x, 3.x, 4.x, 5.x |
| Flux UI           | 2.x Free, 2.x Pro  |
| Inertia           | 1.x, 2.x           |
| Livewire          | 1.x, 2.x, 3.x, 4.x |
| Nova              | 4.x, 5.x           |
| Pest              | 3.x, 4.x           |
| Tailwind CSS      | 3.x, 4.x           |

</div>

<a name="extending-boost"></a>
## Extender Boost

Boost funciona desde el primer momento con muchos IDE y agentes de IA populares. Si tu herramienta de codificación aún no es compatible, puedes crear tu propio agente e integrarlo con Boost.

<a name="adding-support-for-other-ides-ai-agents"></a>
### Agregar compatibilidad con otros IDE / agentes de IA

Para agregar compatibilidad con un nuevo IDE o agente de IA, crea una clase que extienda `Laravel\Boost\Install\Agents\Agent` e implementa uno o más de los siguientes contratos según lo que necesites:

- `Laravel\Boost\Contracts\SupportsGuidelines` - Agrega compatibilidad con las guías de IA.
- `Laravel\Boost\Contracts\SupportsMcp` - Agrega compatibilidad con MCP.
- `Laravel\Boost\Contracts\SupportsSkills` - Agrega compatibilidad con las habilidades de agente.

<a name="writing-the-agent"></a>
#### Escribir el agente

```php
<?php

declare(strict_types=1);

namespace App;

use Laravel\Boost\Contracts\SupportsGuidelines;
use Laravel\Boost\Contracts\SupportsMcp;
use Laravel\Boost\Contracts\SupportsSkills;
use Laravel\Boost\Install\Agents\Agent;

class CustomAgent extends Agent implements SupportsGuidelines, SupportsMcp, SupportsSkills
{
    // Your implementation...
}
```

Para ver un ejemplo de implementación, consulta [ClaudeCode.php](https://github.com/laravel/boost/blob/main/src/Install/Agents/ClaudeCode.php).

<a name="registering-the-agent"></a>
#### Registrar el agente

Registra tu agente personalizado en el método `boot` de `App\Providers\AppServiceProvider` de tu aplicación:

```php
use Laravel\Boost\Boost;

public function boot(): void
{
    Boost::registerAgent('customagent', CustomAgent::class);
}
```

Una vez registrado, tu agente estará disponible para seleccionarlo al ejecutar `php artisan boost:install`.
