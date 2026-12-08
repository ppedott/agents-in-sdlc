---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los dos últimos ejercicios has pedido al agente en la nube de Copilot que asumiera tres tareas independientes centradas en mejorar la experiencia de usuario y añadir funcionalidad. Aunque el agente en la nube está diseñado para funcionar de forma asincrónica y autónoma, supervisar estas tareas sigue siendo importante.

Dispones de numerosas herramientas para gestionar las tareas asignadas al agente en la nube, incluida la [página de agentes][agents-page] de GitHub.com. Desde este Mission control puedes ver todas las tareas de agentes con solicitudes de incorporación de cambios abiertas. Puedes explorar las operaciones realizadas e incluso dirigir una sesión en curso para orientarla.

En esta lección podrás:

- explorar la página de agentes para supervisar las tareas del agente en la nube;
- dirigir una sesión en curso para solicitar funcionalidad adicional.

## Escenario

Después de asignar al agente la creación de un modo de alto contraste, el equipo se dio cuenta de que sería un buen momento para añadir también un modo claro. Dado que ya se estaba trabajando en actualizar el estilo del sitio y añadir controles de alternancia, parecía lógico incluir esta funcionalidad. Quieres orientar el trabajo del agente para asegurarte de que añada un modo claro además del modo de alto contraste.

## Revisar las tareas del agente en la nube de Copilot

Veamos el estado actual de todas las tareas asignadas al agente en la nube de Copilot.

1. Ve a la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa la lista de tareas, tanto en el panel principal como en el panel izquierdo. Deberías ver las tareas que has asignado a Copilot, entre las que se incluyen:
    - Actualizar la documentación de tu base de código.
    - Generar API para modificar juegos.
    - Añadir un modo de alto contraste al sitio web.
3. Selecciona una de las tareas en ejecución. Revisa las tareas realizadas por Copilot. Pueden incluir:
    - Obtener el código del repositorio.
    - Crear el entorno de trabajo de Copilot.
    - Configurar servidores MCP.
    - Ejecutar diversos pasos para completar la tarea asignada.

> [!NOTE]
> Los pasos exactos variarán según el estado del trabajo de Copilot y el enfoque que haya adoptado.

4. Observa también el panel de solicitudes de incorporación de cambios que aparece en el lateral derecho. Te permite consultar la solicitud de incorporación de cambios y los archivos modificados para realizar una supervisión adicional.

## Dirigir al agente en la nube

Ahora que has visto las tareas activas, pidamos a Copilot que incluya el control de alternancia del modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con la adición del modo de alto contraste. El título exacto variará según el nombre utilizado por Copilot y el estado actual del trabajo.

    ![Sesión de accesibilidad en Mission control](../../../_images/ex6-accessibility-session.png)

2. Observa la sesión durante unos minutos, hasta que indique que ha completado la configuración y comenzado a trabajar. Lo sabrás al empezar a ver mensajes similares a los siguientes.
3. En el cuadro de diálogo **Steer active session while Copilot is working**, añade el siguiente prompt:

    ```plaintext
    Mientras trabajamos en un modo de alto contraste, añadamos también un modo claro. También debe haber un control para este modo, de manera que los usuarios puedan seleccionar el modo de visualización que prefieran.
    ```

    ![Captura de la tarea del agente en la nube en la página de agentes, con el cuadro de diálogo Steer active session while Copilot is working resaltado](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot reconoce el prompt y lo incorpora a su flujo de trabajo.

## Dejar que Copilot haga su trabajo

Igual que antes, Copilot empezará a trabajar en la tarea actualizada. Incorporará la nueva solicitud a su flujo de trabajo cuando termine el paso concreto en el que estaba trabajando al recibir el mensaje.

Al igual que en ocasiones anteriores, este proceso tardará varios minutos, así que puedes hacer una pausa y reflexionar sobre todo lo que has aprendido y explorado hasta ahora.

## Resumen y siguientes pasos

Esta lección ha explorado la página de agentes de Copilot, tu centro principal para supervisar y orientar las tareas del agente en la nube de GitHub Copilot. Desde este Mission control puedes seguir todas las tareas activas y completadas, revisar el trabajo realizado e incluso redirigir tareas en curso para ajustar su ámbito o proporcionar indicaciones adicionales.

Has explorado estos conceptos:

- has explorado Mission control y la página de agentes para supervisar las tareas del agente en la nube;
- has redirigido una sesión en curso para solicitar funcionalidad adicional.

Mientras Copilot termina de trabajar en las funciones de accesibilidad, podemos centrar nuestra atención en [iterar sobre las solicitudes de incorporación de cambios creadas por Copilot][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Información sobre agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
