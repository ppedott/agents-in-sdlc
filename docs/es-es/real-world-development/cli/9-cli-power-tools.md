---
title: "Lección 9 - Comandos de barra en GitHub Copilot CLI"
description: "Explora los comandos de barra para gestionar el contexto, seleccionar modelos, compartir sesiones y delegar opcionalmente a la nube."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como ocurre con cualquier buena herramienta de línea de comandos, GitHub Copilot CLI incluye numerosos comandos de barra para interactuar con ella. Estos comandos ofrecen funciones avanzadas, información interna y opciones de configuración adicionales. Ya has utilizado comandos como `/diff`, `/mcp`, `/skills`, `/agent` y `/pr`. Exploremos algunos más útiles.

En esta lección:

- utilizarás `/context` y `/compact` para explorar cómo Copilot gestiona el contexto de la conversación;
- utilizarás `/model` para explorar los modelos disponibles;
- aprenderás cómo `/share` puede exportar o compartir una sesión;
- explorarás comandos opcionales para trabajo paralelo, árboles de trabajo y delegación al agente en la nube.

## Escenario

Ya has completado el flujo principal de la CLI. Ahora veremos algunas funciones adicionales: gestionar el contexto, cambiar de modelo, compartir sesiones y, opcionalmente, delegar trabajo al [agente en la nube de Copilot][about-cloud-agent].

## Explorar el contexto de Copilot CLI

Cuando trabajas en tareas mayores o más complejas, puedes alcanzar el tamaño máximo de la ventana de contexto del modelo. Copilot CLI compacta automáticamente la conversación cuando es necesario y tú puedes inspeccionar o compactar su contenido con comandos de barra.

1. Vuelve al codespace e inicia Copilot CLI desde la raíz del repositorio si todavía no está abierto.
2. Introduce:

   ```plaintext
   /context
   ```

3. Observa el modelo, el uso actual de tokens y cómo se divide el contexto entre las instrucciones del sistema, las herramientas, los mensajes y el espacio libre.
4. Compacta la conversación:

   ```plaintext
   /compact
   ```

5. Introduce `/context` de nuevo y compara el resultado. Puede que no haya cambios drásticos si la conversación ya es corta.

> [!NOTE]
> Copilot CLI compacta automáticamente el contexto a medida que se llena la ventana. Utiliza `/compact` cuando quieras elegir el momento. Utiliza `/clear` o `/new` al cambiar a una tarea diferente y quieras una conversación nueva.

## Elegir el modelo

Los distintos modelos tienen distintas ventajas y las personas desarrolladoras tienen distintas preferencias. Copilot CLI permite listar y seleccionar el modelo que quieres utilizar.

1. Introduce:

   ```plaintext
   /model
   ```

2. Explora los modelos disponibles y la información de uso.
3. Conserva el modelo actual, selecciona otro o pulsa <kbd>Esc</kbd> para cerrar la lista.

## Compartir una sesión

Trabajar en equipo y compartir los conocimientos ayuda a mejorar el uso de las herramientas de inteligencia artificial por parte de todos. El comando `/share` puede exportar una sesión a un archivo Markdown o HTML, crear un enlace compartible o publicar un gist de GitHub.

1. Introduce `/help` y revisa las opciones de `/share` disponibles en la versión que tienes instalada.
2. Si quieres compartir esta sesión, elige el destino que mejor se adapte a tus necesidades, como `/share file` para una exportación local a Markdown.
3. Revisa el contenido exportado antes de enviarlo a otra persona o publicarlo. Las exportaciones de sesiones pueden incluir prompts, respuestas y detalles del proyecto.

Publicar un enlace o gist es opcional. No publiques contenido del repositorio o de la conversación que tu equipo no tenga intención de compartir.

## Opcional: ampliar el trabajo o delegar

El taller principal está terminado. Copilot CLI también proporciona comandos para tareas mayores:

- `/fleet` puede dividir subtareas independientes entre subagentes y ejecutarlas en paralelo;
- `/worktree` puede crear un árbol de trabajo de Git aislado para una tarea independiente;
- `/delegate` puede enviar una tarea al agente en la nube de Copilot, que trabaja de forma asincrónica y puede abrir una solicitud de incorporación de cambios.

Estos comandos son opcionales porque pueden crear árboles de trabajo adicionales o trabajo remoto. Antes de probarlos, comienza una tarea nueva y bien acotada y revisa el resultado mediante tu flujo de trabajo habitual. Si quieres profundizar en el trabajo asincrónico con agentes, continúa con el [taller del agente en la nube][cloud-workshop].

## Resumen y siguientes pasos

Utilizar comandos de barra en Copilot CLI permite configurarlo, compartir sesiones y ver qué ocurre detrás de las escenas. En esta lección:

- has utilizado `/context` y `/compact` para explorar cómo Copilot gestiona el contexto de la conversación;
- has utilizado `/model` para explorar los modelos disponibles;
- has aprendido cómo `/share` puede exportar o compartir una sesión;
- has explorado comandos opcionales para trabajo paralelo, árboles de trabajo y delegación al agente en la nube.

¡Hay más comandos de barra disponibles y mucho más por explorar con Copilot CLI! Cerremos nuestro recorrido [revisando lo aprendido][next-lesson] y viendo algunos siguientes pasos para continuar aprendiendo.

## Recursos

- [Referencia de comandos de Copilot CLI][cli-reference]
- [Gestión del contexto en Copilot CLI][context-management]
- [Información sobre el agente en la nube de Copilot][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
