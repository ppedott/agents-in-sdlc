---
title: "Ejercicio 3 - Probar la funcionalidad con el servidor MCP de Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lección anterior: Modo agente][previous-lesson] · [Siguiente lección: Agentes personalizados →][next-lesson]

Acabas de crear la función de filtrado con el modo agente. Antes de abrir una solicitud de incorporación de cambios, debes confirmar que realmente funciona en el navegador. En lugar de recorrer la aplicación tú mismo, conectarás el **servidor MCP de Playwright** y dejarás que Copilot controle un navegador real para probar la función. Después publicarás la rama y abrirás la solicitud de incorporación de cambios.

En este ejercicio:

- aprenderás qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían Copilot con nuevas herramientas;
- añadirás el servidor MCP de Playwright a tu espacio de trabajo;
- pedirás a Copilot que lo utilice para probar manualmente la función de filtrado en un navegador;
- publicarás la rama y abrirás una solicitud de incorporación de cambios con el trabajo de filtrado.

## ¿Qué es Model Context Protocol (MCP)?

El modo agente adquiere mucha más potencia cuando puede acceder a recursos fuera del editor. Model Context Protocol (MCP) es la forma en que Copilot lo consigue: es un estándar que permite al agente comunicarse con herramientas y servicios externos.

![Diagrama que muestra el funcionamiento interno del modo agente y cómo interactúa con el contexto, los modelos de lenguaje grandes y las herramientas, incluidas las proporcionadas por servidores MCP y extensiones de VS Code](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) proporciona a los agentes de inteligencia artificial una forma de comunicarse con herramientas y servicios externos. Al utilizar MCP, los agentes pueden comunicarse con herramientas y servicios externos en tiempo real. Esto les permite acceder a información actualizada (mediante recursos) y realizar acciones en tu nombre (mediante herramientas).

Estas herramientas y recursos se utilizan a través de un servidor MCP, que actúa como puente entre el agente de inteligencia artificial y las herramientas y servicios externos. El servidor MCP se encarga de gestionar la comunicación entre el agente de inteligencia artificial y las herramientas externas (como API existentes o herramientas locales, como paquetes NPM). Cada servidor MCP representa un conjunto distinto de herramientas y recursos a los que puede acceder el agente de inteligencia artificial.

Algunos servidores MCP populares son:

- **[Servidor MCP de GitHub](https://github.com/github/github-mcp-server)**: proporciona acceso a un conjunto de API para gestionar tus repositorios de GitHub. Permite al agente de inteligencia artificial realizar acciones como crear repositorios, actualizar los existentes y gestionar incidencias y solicitudes de incorporación de cambios.
- **[Servidor MCP de Playwright](https://github.com/microsoft/playwright-mcp)**: proporciona capacidades de automatización del navegador mediante Playwright. Permite al agente de inteligencia artificial realizar acciones como navegar a páginas web, rellenar formularios y seleccionar botones.

Hay muchos otros servidores MCP disponibles que proporcionan acceso a diferentes herramientas y recursos. GitHub mantiene un [registro MCP](https://github.com/mcp) para mejorar la detección y las contribuciones al ecosistema.

> [!CAUTION]
> En cuanto a seguridad, trata los servidores MCP como cualquier otra dependencia del proyecto. Antes de utilizar un servidor MCP, revisa cuidadosamente su código fuente, verifica la identidad del editor y considera las implicaciones de seguridad. Utiliza únicamente servidores MCP en los que confíes y ten cuidado al conceder acceso a recursos u operaciones sensibles.

## Revisar la configuración de MCP

El archivo `.vscode/mcp.json` configura los servidores MCP disponibles en este espacio de trabajo de VS Code.

1. Abre `.vscode/mcp.json` en el codespace.
2. Deberías ver un servidor `github` configurado:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        }
      }
    }
    ```

Esta entrada `github` se incluye con la plantilla del proyecto, motivo por el que Copilot pudo leer el backlog de incidencias en el ejercicio anterior. Utiliza el [servidor MCP remoto de GitHub][remote-github-mcp-server], así que no tienes que instalar nada localmente: VS Code se conecta mediante HTTP y te autenticas con GitHub la primera vez que Copilot utiliza una de sus herramientas.

## Añadir el servidor MCP de Playwright

Ahora añadirás un segundo servidor. El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador que puede controlar, exactamente lo que necesitas para probar la funcionalidad.

1. En `.vscode/mcp.json`, añade una entrada `playwright` junto a `github` para que el archivo tenga este aspecto:

    ```json
    {
      "servers": {
        "github": {
          "type": "http",
          "url": "https://api.githubcopilot.com/mcp/"
        },
        "playwright": {
          "command": "npx",
          "args": ["@playwright/mcp@latest", "--headless"]
        }
      }
    }
    ```

2. Guarda el archivo.

A diferencia del servidor remoto `github`, `playwright` es un servidor **local**: VS Code lo inicia en tu equipo ejecutando `npx @playwright/mcp@latest`. El indicador `--headless` indica a Playwright que ejecute el navegador sin una ventana visible, lo que resulta necesario dentro de un codespace, ya que no hay un escritorio en el que mostrarlo.

> [!NOTE]
> El proyecto Tailspin Toys ya utiliza Playwright para las pruebas de extremo a extremo, así que el navegador que necesita Playwright debería estar instalado. Si Copilot indica posteriormente que falta un navegador, pídele que ejecute `npx playwright install chromium` y vuelve a intentarlo.

## Iniciar y confiar en el servidor

VS Code inicia los servidores MCP **bajo demanda**: la primera vez que Copilot necesita las herramientas de un servidor, VS Code lo inicia y te pide que confirmes que confías en él.

1. En `.vscode/mcp.json`, aparece una acción **Start** encima de la entrada `playwright`. Selecciónala para iniciar el servidor ahora y confirmar que la configuración es correcta.
2. Si VS Code te pide que confirmes que confías en el servidor, revisa la configuración y elige confiar en él para que el servidor pueda iniciarse.

Iniciar el servidor manualmente es opcional: si omites este paso, VS Code iniciará el servidor (y te pedirá que confíes en él) la primera vez que Copilot necesite sus herramientas en el siguiente paso.

## Probar la función de filtrado

El [servidor MCP de Playwright][playwright-mcp-server] proporciona a Copilot un navegador real que puede controlar. En lugar de recorrer tú mismo la aplicación para comprobar el trabajo, el agente puede abrir una página, navegar, aplicar filtros y comunicarte el resultado y, después, resumir lo observado. Es la forma más rápida de confirmar que una función se comporta como esperas sin salir de la conversación.

Internamente, el servidor MCP de Playwright utiliza el [árbol de accesibilidad][playwright-mcp-server] de la página en lugar de capturas de pantalla. Esto significa que el agente razona sobre elementos estructurados y con etiquetas (botones, enlaces, elementos de lista) del mismo modo que lo hace la tecnología de asistencia. Por ello, una comprobación funcional rápida también sirve como una revisión ligera de accesibilidad.

Con el servidor conectado y la aplicación en ejecución, pide a Copilot que pruebe la función de filtrado que acabas de crear:

```text
Con el servidor MCP de Playwright, abre un navegador en la aplicación que se ejecuta en http://localhost:4321 y verifica la nueva función de filtrado de juegos:

1. Ve a la página de juegos y anota cuántos juegos aparecen.
2. Aplica un filtro de categoría y confirma que la lista se actualice para mostrar solo los juegos de esa categoría.
3. Borra el filtro y aplica un filtro de editorial; confirma que la lista se actualice para mostrar los juegos de esa editorial.
4. Combina un filtro de categoría y otro de editorial y confirma que los resultados respeten ambos.

Informa de lo que observes en cada paso y señala cualquier comportamiento que no sea el esperado.
```

Copilot iniciará un navegador mediante el servidor MCP de Playwright, seguirá cada paso y te comunicará sus resultados. Contrasta el resumen con los criterios de aceptación de la incidencia. Si parece haber algún problema, plantea preguntas de seguimiento o devuelve el trabajo para que se corrija el código antes de abrir la solicitud de incorporación de cambios.

> [!NOTE]
> La aplicación debe estar ejecutándose en `http://localhost:4321` para realizar esta prueba. Si has detenido el servidor de desarrollo, reinícialo antes de enviar el prompt. La primera vez que Copilot utilice el servidor MCP de Playwright puede necesitar descargar un navegador. Si indica que falta un navegador, pídele que ejecute `npx playwright install chromium` y vuelve a intentarlo.

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## Publicar la rama y crear una solicitud de incorporación de cambios

Ahora que has confirmado que la función funciona, puedes abrir una solicitud de incorporación de cambios (PR) para que el equipo la revise. El primer paso consiste en publicar la rama `filtering-vscode`.

1. Ve al panel **Source Control** del codespace y revisa los cambios realizados por Copilot.
2. Prepara los cambios seleccionando el icono **+**.
3. Genera un mensaje de confirmación mediante el botón **Sparkle**.

   ![Captura del panel Source Control que muestra los cambios realizados](../../../_images/ex3-source-control-changes.png)

4. Selecciona **Publish** para enviar la rama a tu repositorio.

## Crear la solicitud de incorporación de cambios

Hay varias formas de crear una solicitud de incorporación de cambios, incluida la interfaz de github.com y la interfaz de línea de comandos (CLI) de GitHub. Pero como ya estás trabajando con GitHub Copilot, ¡podemos dejar que sea él quien cree la solicitud de incorporación de cambios! Puede encontrar la incidencia correspondiente y crear la solicitud de incorporación de cambios vinculada a ella.

1. Ve al panel de Copilot Chat y selecciona **New Chat** para iniciar una sesión nueva.
2. Asegúrate de que esté seleccionado **Agent** en el selector de agentes para que Copilot pueda utilizar las herramientas de GitHub.
3. Pide a Copilot que cree una solicitud de incorporación de cambios:

   ```plaintext
   Encuentra en el repositorio la incidencia relacionada con el filtrado por categoría y editorial. Crea una solicitud de incorporación de cambios nueva para la rama actual y vincúlala con la incidencia correcta.
   ```

4. Si es necesario, selecciona **Continue** para permitir que Copilot realice las tareas necesarias para recopilar información y ejecutar operaciones. La primera vez que utilice una herramienta de GitHub, es posible que se te pida que te autentiques con GitHub. Sigue las indicaciones para permitirlo.
5. Observa cómo Copilot busca las incidencias, encuentra la correcta y crea la solicitud de incorporación de cambios.
6. Selecciona el enlace generado por Copilot para revisar la solicitud de incorporación de cambios, pero **todavía no la combines**.

## Resumen y siguientes pasos

¡Enhorabuena! En este ejercicio:

- has aprendido qué es Model Context Protocol (MCP) y cómo los servidores MCP amplían Copilot con nuevas herramientas;
- has añadido el servidor MCP de Playwright a tu espacio de trabajo;
- lo has utilizado para probar manualmente la función de filtrado en un navegador antes de publicar el trabajo;
- has publicado la rama y abierto una solicitud de incorporación de cambios para el trabajo de filtrado.

Has utilizado un servidor MCP para *probar* una función, pero MCP es solo una forma de ampliar Copilot. A continuación, [crearemos un agente personalizado][next-lesson] para optimizar tareas centradas, como las revisiones de accesibilidad.

## Recursos

- [Qué es MCP y por qué todo el mundo habla de ello][mcp-blog-post]
- [Servidor MCP de Microsoft Playwright][playwright-mcp-server]
- [Servidor MCP de GitHub][github-mcp-server]
- [Registro MCP de GitHub][mcp-registry]
- [Servidores MCP en VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
