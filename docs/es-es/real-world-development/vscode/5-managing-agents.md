---
title: "Ejercicio 5 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Agentes personalizados][previous-lesson] |
|:--|

Cuando activas el modo agente de GitHub Copilot, este trabaja de forma autónoma: explora la base de código, propone cambios, edita archivos y ejecuta comandos. Como ese trabajo se produce en tu equipo en tiempo real, Copilot Chat en VS Code te ofrece una vista continua de cada llamada a una herramienta y de cada modificación de archivo a medida que se produce. Puedes revisar cada comparación en línea, aceptar o rechazar cambios individuales y dirigir la conversación con prompts de seguimiento para perfeccionar o ampliar el trabajo sin salir del editor.

En este ejercicio:

- supervisarás el trabajo del agente de accesibilidad en tiempo real;
- revisarás y aceptarás las modificaciones propuestas en los archivos;
- dirigirás al agente durante la sesión para añadir un control de modo claro junto al modo de alto contraste.

## Escenario

El agente personalizado de accesibilidad utilizado en el [Ejercicio 4][previous-lesson] está implementando el modo de alto contraste. Mientras el trabajo está en curso, el equipo de diseño ha solicitado una función adicional: también quiere un control de modo claro para las personas que encuentran demasiado oscuro el tema predeterminado. En lugar de iniciar una conversación nueva desde cero, dirigirás la sesión existente para ampliar el trabajo.

## Supervisar el progreso de Copilot

La vista de Copilot Chat muestra cada paso que da el agente: archivos que explora, comandos que ejecuta y modificaciones que propone. Cada modificación de archivo aparece en línea en el chat con una comparación y controles **Keep** / **Undo**.

1. Vuelve a la vista de Copilot Chat del ejercicio 4.
2. Mientras el agente trabaja, desplázate por el chat para observar cada llamada a una herramienta. Verás lecturas de archivos, modificaciones y cualquier comando de terminal que solicite ejecutar.
3. Cuando el agente propone una modificación en un archivo, la comparación aparece en línea:
    - Selecciona **Keep** para aceptar el cambio.
    - Selecciona **Undo** para revertir el cambio y permitir que el agente realice otra pasada.
4. También puedes abrir el indicador **Files changed** en la parte superior del chat para ver el conjunto completo de archivos que el agente ha modificado durante esta sesión.

> [!NOTE]
> Si una llamada a una herramienta solicita permiso (por ejemplo, para ejecutar un comando de terminal), el agente se pausará y mostrará un prompt **Allow**. Aprueba únicamente los comandos con los que te sientas cómodo.

5. Espera a que el agente termine de implementar el modo de alto contraste. Deberías ver un mensaje final que resuma los cambios realizados.

## Dirigir al agente para añadir el modo claro

Ahora que el modo de alto contraste está implementado, ampliarás la misma conversación para añadir un control de modo claro. Como continuarás en la misma sesión de chat, el agente conservará todo el contexto de su trabajo anterior, incluidos los componentes que ha modificado, el enfoque de estilos utilizado y el patrón de almacenamiento local configurado.

1. En el campo de entrada de Copilot Chat, envía el siguiente prompt de seguimiento:

    ```plaintext
    ¡Buen trabajo! Ahora añade un control de modo claro junto al control de alto contraste. El modo claro debe seguir el mismo patrón: conservarse mediante el almacenamiento local y estar disponible en la misma zona de la interfaz de usuario. La persona usuaria debe poder activar el modo de alto contraste y el modo claro de forma independiente.
    ```

2. El agente retomará el trabajo desde el punto en el que lo dejó, explorará los cambios que ya realizó y propondrá incorporaciones para el modo claro.
3. Revisa cada modificación nueva a medida que aparezca, igual que hiciste con el modo de alto contraste. Utiliza **Keep** o **Undo** en cada comparación.
4. Si el agente adopta una dirección que no deseas, por ejemplo, si intenta refactorizar la interfaz de los controles de una manera que no te conviene, puedes detenerlo con el botón **Stop** situado junto al campo de entrada del chat y enviar después un mensaje aclaratorio.

> [!TIP]
> Dirigir una sesión en curso es más rápido que empezar de nuevo. Utiliza prompts de seguimiento para solicitar ajustes («simplify the CSS — use CSS variables instead of duplicating selectors»), corregir el rumbo («don't add a third toggle, integrate light mode into the existing settings panel») o ampliar el alcance («also add keyboard shortcuts for both toggles»).

## Revisar el conjunto de trabajo

Antes de confirmar el trabajo, haz una revisión rápida de todo lo que el agente ha modificado.

1. Abre la vista **Source Control** en VS Code.
2. Revisa la lista completa de archivos modificados. Deberías ver cambios en los componentes de Astro, los estilos y las pruebas relacionadas.
3. Abre algunos archivos modificados y examina las comparaciones. Confirma que se reflejan los patrones de accesibilidad del agente personalizado: atributos ARIA, navegación con teclado, HTML semántico y persistencia mediante almacenamiento local.
4. Cuando estés satisfecho, prepara los cambios y confírmalos desde el panel **Source Control**. Los publicarás en [la siguiente lección][next-lesson].

## Resumen y siguientes pasos

Has utilizado el modo agente de Copilot Chat para supervisar y dirigir una sesión en curso: has revisado cada modificación de archivo a medida que aparecía, has aceptado o rechazado cambios y has enviado prompts de seguimiento para ampliar el trabajo sin perder el contexto.

En esta lección has explorado:

- cómo supervisar el trabajo de un agente en tiempo real;
- cómo aceptar o rechazar modificaciones individuales de archivos;
- cómo dirigir una sesión en curso con prompts de seguimiento.

En la [siguiente lección][next-lesson] publicarás el trabajo de accesibilidad como solicitud de incorporación de cambios y revisarás los cambios producidos por el agente personalizado local a lo largo de este laboratorio.

## Recursos

- [Copilot Chat en VS Code][copilot-chat-vscode]
- [Usar el modo agente][agent-mode]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
